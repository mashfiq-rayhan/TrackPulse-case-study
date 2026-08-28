# TrackPulse — Results

This document summarizes outcomes across **TrackPulse v1**, **v2**, and **v3**: what each version delivered, measured or design-target performance, feature coverage, and trade-offs. Metrics marked _design target_ come from the system design and README performance guides (local ML path timings assume typical 3–5 minute WAV tracks on CPU).

---

## 1. Executive summary

| Dimension         | v1                                              | v2                                             | v3                                   |
| ----------------- | ----------------------------------------------- | ---------------------------------------------- | ------------------------------------ |
| **Primary goal**  | End-to-end vocal / language / explicit pipeline | Multi-user scale + modes + production adapters | Simplify ops via cloud multimodal AI |
| **Inference**     | Local (silero-vad, Demucs, faster-whisper)      | Same, with Fast / Steady / Deep modes          | Gemini 2.5 Flash (API)               |
| **Queue / state** | Redis job store                                 | Redis queue + state, multi-worker              | None (in-request NDJSON stream)      |
| **Upload UX**     | ZIP → job page, poll 2s                         | Same + mode toggle                             | ZIP → live stream on same page       |
| **GPU required**  | No (CPU / int8 Whisper)                         | No                                             | No (serverless / edge-friendly)      |
| **Paid APIs**     | None for inference                              | None for inference                             | Gemini API key required              |

All three versions produce the same **per-track result shape**:

```json
{
  "filename": "track_01.wav",
  "status": "done",
  "vocal": true,
  "confidence": 0.87,
  "language": "en",
  "explicit": true,
  "words_found": ["damn", "fuck"]
}
```

---

## 2. Feature coverage matrix

| Capability                         |              v1               |             v2             |              v3              |
| ---------------------------------- | :---------------------------: | :------------------------: | :--------------------------: |
| ZIP of WAV upload                  |              ✅               |             ✅             |              ✅              |
| Non-WAV ignored                    |              ✅               |             ✅             |              ✅              |
| Vocal vs instrumental              |      ✅ silero + Demucs       |     ✅ silero + Demucs     |          ✅ Gemini           |
| Language detection (ISO 639-1)     |          ✅ Whisper           |         ✅ Whisper         |          ✅ Gemini           |
| Explicit word flagging             |     ✅ Two-tier wordlist      |    ✅ Two-tier wordlist    |  ✅ Gemini + `words_found`   |
| Live progress UI                   |            ✅ Poll            |          ✅ Poll           |       ✅ NDJSON stream       |
| Per-track + overall timers         |              ✅               |             ✅             |              ✅              |
| Dark / light theme                 |              ✅               |             ✅             |              ✅              |
| Analysis modes (speed/accuracy)    | Partial (env `WHISPER_MODEL`) | ✅ Fast / Steady / Deep UI |     ❌ Single model path     |
| Multi-user concurrent jobs         |           ✅ Redis            |    ✅ Redis + N workers    | Limited by route concurrency |
| Storage adapter (local / R2)       |              ✅               |             ✅             |    ❌ (ephemeral request)    |
| Queue adapter (Redis)              |              ✅               |             ✅             |              ❌              |
| Hallucination filter on transcript |              ✅               |             ✅             |       N/A (model-side)       |
| Retry on rate limit / 5xx          |               —               |             —              |     ✅ (429 / 500 / 503)     |

---

## 3. Version results

### 3.1 TrackPulse v1

**What shipped**

- Next.js frontend with upload zone, results page (`/results/[jobId]`), progress bar, track cards, theme toggle.
- FastAPI API: `POST /api/upload`, `GET /api/results/{job_id}`, health check.
- Redis-backed job state; worker process runs local ML.
- Two-stage vocal detection (silero-vad full-track scan → Demucs 6-window fallback) and faster-whisper for language + explicit scanning.

**Pipeline outcomes (design)**

| Stage          | Behavior                                                 | Typical cost                             |
| -------------- | -------------------------------------------------------- | ---------------------------------------- |
| silero-vad     | Full track; speech ratio threshold                       | ~5s / track                              |
| Demucs         | Only if VAD finds no speech; 6 × 10s windows, early stop | Variable (often avoided on clear vocals) |
| faster-whisper | If vocal; transcript + language                          | Depends on model size                    |
| Explicit check | Always-explicit set + context-sensitive (≥2)             | Negligible CPU                           |

**Architectural results**

- Upload returns immediately with `job_id`; API stays thin (no ML in the request path).
- Results stream into the UI via 2s polling without blocking the client.
- Jobs expire after `JOB_TTL` (default 3600s), limiting Redis growth.
- Swappable storage/queue adapters prepare the path for R2 and managed Redis without code rewrites.

**Limitations observed in design**

- Single worker process under concurrent users becomes a bottleneck unless more workers are started manually.
- Whisper model fixed via env; no first-class UI mode switch yet.
- Local inference time dominates wall-clock for large batches.

---

### 3.2 TrackPulse v2

**What shipped (relative to v1)**

- **Fast / Steady / Deep** modes exposed in the UI and passed with upload (`base` / `small` / `large-v3`).
- Explicit multi-worker story: multiple `worker.py` processes share one Redis queue (FIFO).
- Production deployment map: Vercel (frontend), Railway (API + workers), Upstash Redis, Cloudflare R2.
- Documented cross-check matrix between VAD/Demucs and Whisper to reduce false instrumental / false vocal labels.
- Configurable `MAX_CONCURRENT_TRACKS` (default 3) per worker.

**Performance targets (per track, local CPU)**

| Mode      | Whisper model | Design target                  |
| --------- | ------------- | ------------------------------ |
| ⚡ Fast   | `base`        | ~30s / track (English-leaning) |
| 🧿 Steady | `small`       | ~1–2 min / track               |
| 🔬 Deep   | `large-v3`    | ~5–10 min / track              |

VAD fast-path (~5s) still short-circuits Demucs when speech is obvious, so average batch time is often better than worst-case Deep.

**Concurrency result**

```
Users A…N → API → Redis queue ← Worker 1 … Worker N
```

- Each upload is an independent job; workers scale horizontally without changing the frontend or API contract.
- Parallelism inside a job is capped by `MAX_CONCURRENT_TRACKS` so a single large ZIP does not starve the machine.

**Quality controls**

- Hallucination filter: discard transcripts with >60% bigram repetition.
- Explicit: immediate flag on always-explicit terms; context tier requires 2+ hits.
- Language shown when Whisper confidence is meaningful; full language names via `Intl.DisplayNames` in the UI.

**Operational results**

- Job state survives API/worker restarts (Redis).
- Storage can move from local disk to R2 with `STORAGE_ADAPTER=r2` only.
- Fresh-start path: `FLUSHALL` on Redis clears stale jobs during development.

---

### 3.3 TrackPulse v3

**What shipped**

- Single Next.js 16 app (React 19, shadcn/ui): no Python backend, no Redis, no local ML stack.
- `POST /api/analyze` unzips with JSZip, analyzes each WAV via **Gemini 2.5 Flash**, streams **NDJSON** events (`start` → `progress` → `result` → `done`).
- Same UI concepts: upload zone, progress, track cards, summary counts, dark mode, timers — all on one page (no separate job route).
- Retry logic for transient Gemini errors (429 / 500 / 503).

**Results vs local pipeline**

| Aspect                 | Outcome                                                                                   |
| ---------------------- | ----------------------------------------------------------------------------------------- |
| **Ops complexity**     | Strongly reduced: one deployable unit, one env var (`GEMINI_API_KEY`)                     |
| **Hardware**           | No GPU/CPU model downloads; fits serverless-style hosts                                   |
| **Latency model**      | Dominated by Gemini round-trips; sequential per track in the route (`maxDuration = 300`)  |
| **Accuracy**           | Multimodal model handles diverse languages and production/processed vocals without Demucs |
| **Explicit detection** | Model-reported phrases in `words_found`; not a fixed offline wordlist                     |
| **Cost**               | Usage-based API cost vs fixed local compute                                               |
| **Privacy**            | Audio leaves the environment (sent to Gemini)                                             |

**Stream behavior (UX result)**

- Users see cards flip from pending → processing → done as each line arrives; no 2s poll loop.
- Failed tracks still emit a `result` with `status: "error"` so the batch does not abort.

**Trade-offs accepted**

- No multi-mode Whisper knobs; one model path.
- No durable job store — refresh loses in-flight stream unless re-uploaded.
- Large batches (10+ tracks) are cautioned in the UI as taking “a few minutes.”

---

## 4. Comparative results

### 4.1 When each version wins

| Scenario                                                              | Prefer      |
| --------------------------------------------------------------------- | ----------- |
| Offline / air-gapped, no API spend                                    | **v1 / v2** |
| Many concurrent users, long jobs, scale workers                       | **v2**      |
| Fastest path to production UI + good multilingual audio understanding | **v3**      |
| Strict data residency (audio must not leave VPC)                      | **v1 / v2** |
| Minimal infra (no Redis, no Python workers)                           | **v3**      |
| Tunable speed vs accuracy (Fast / Steady / Deep)                      | **v2**      |

### 4.2 End-to-end flow comparison

```
v1 / v2:
  ZIP → API (extract + enqueue) → Redis → Worker(s) [VAD → Demucs? → Whisper → explicit]
      → Redis state ← Client polls every 2s → TrackCards

v3:
  ZIP → /api/analyze (extract) → for each WAV: Gemini → NDJSON line → Client renders live
```

### 4.3 Reliability mechanisms

| Mechanism                                  |   v1    |                 v2                  |       v3        |
| ------------------------------------------ | :-----: | :---------------------------------: | :-------------: |
| Job TTL / auto-expiry                      |   ✅    |                 ✅                  |        —        |
| Worker crash recovery (re-queue / restart) | Partial | Better (multi-worker + Redis state) |       N/A       |
| Per-track error isolation                  |   ✅    |                 ✅                  |       ✅        |
| Model / API retry                          |    —    |                  —                  |       ✅        |
| Hallucination filter                       |   ✅    |                 ✅                  | Model-dependent |

---

## 5. UI / product results (shared)

Across versions the product surface consistently delivers:

1. **Clear upload affordance** — drag-and-drop ZIP, size preview, analyze CTA.
2. **Progress transparency** — overall bar (completed / total), per-track spinners and elapsed time.
3. **Scannable results** — badges for language, Vocal / Instrumental, Explicit / Clean, confidence %.
4. **Summary row** on completion — totals for vocal, instrumental, explicit.
5. **Theme persistence** — dark/light via `next-themes`.

### Product evidence

The upload screen establishes the ZIP-based workflow before a job starts:

![TrackPulse upload screen](../screenshots/Home.png)

During analysis, the results page exposes completed count, elapsed time, and individual track progress:

![TrackPulse analysis in progress](../screenshots/analyzing.png)

The completed state shows the final per-track labels and the review signal for uncertain output:

![TrackPulse completed results](../screenshots/complete.png)

v2 additionally surfaces the active analysis mode in processing and summary states. v3 consolidates everything onto the home page with a “New Analysis” reset after completion.

---

## 6. Metrics snapshot (design targets)

| Metric                   | v1 / v2 (local)        | v3 (Gemini)           |
| ------------------------ | ---------------------- | --------------------- |
| VAD-only vocal decision  | ~5s / track            | N/A                   |
| Fast mode (Whisper base) | ~30s / track           | —                     |
| Steady mode (small)      | ~1–2 min / track       | —                     |
| Deep mode (large-v3)     | ~5–10 min / track      | —                     |
| Parallel tracks / worker | up to 3 (configurable) | sequential in route   |
| Client update cadence    | 2s poll                | event-driven stream   |
| Job retention            | `JOB_TTL` (default 1h) | request lifetime only |
| Max route duration (v3)  | —                      | 300s                  |

_Replace design targets with measured averages (p50 / p95) from your hardware or Gemini region when running formal benchmarks._

---

## 7. Conclusions

1. **v1** proved the full local ML product loop: upload → async job → progressive results with vocal, language, and explicit signals.
2. **v2** productized that loop for concurrent users and tunable accuracy, with clear production topology (Vercel + Railway + Upstash + R2) and adapter boundaries.
3. **v3** showed that a single multimodal API can replace the multi-model worker stack for many use cases, cutting operational surface area at the cost of external dependency and sequential API latency.

Recommended next measurements for a published case study:

- Wall-clock time vs track length and mode (v2) or batch size (v3).
- Vocal / instrumental precision-recall on a labeled set (all versions).
- Explicit detection precision vs human review (wordlist vs Gemini).
- Cost per track (local electricity vs Gemini billing).
- Failure rates under Redis flush, worker kill, and Gemini 429 bursts.

---

_TrackPulse case study · results across v1, v2, and v3_
