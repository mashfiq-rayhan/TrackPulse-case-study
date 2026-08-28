# TrackPulse — Engineering Decisions

This document records **why** TrackPulse was built the way it was across **v1**, **v2**, and **v3**. Architecture (what exists) lives in [`architecture.md`](./architecture.md). This file is the decision log: context, alternatives, trade-offs, and what changed later.

Product invariant across all versions:

> Classify each WAV as **vocal vs instrumental**, detect **language** when there is voice, and flag **explicit content** — with live per-track feedback.

The product goal in v2 (`goal.md`) was stated as *“100% correct result for every track.”* That constraint drove several v2 decisions (review flags, golden tests, demucs fallback). v3 later accepted that 100% is not achievable with a single model and optimized for **ops simplicity and multilingual coverage** instead.

---

## How to read this

Each decision uses a short ADR shape:

| Field | Meaning |
|-------|---------|
| **Context** | Constraint or problem at the time |
| **Decision** | What shipped |
| **Alternatives** | Options that were rejected (or deferred) |
| **Consequences** | Cost, complexity, failure modes |
| **Evolution** | What later versions changed |

Decisions that stayed stable are listed once under **Shared**. Version-specific decisions follow.

---

## Shared decisions (all versions)

### S1. WAV-in-ZIP as the only input contract

**Context.** Catalogs arrive as batches of stems/tracks, not one file at a time. Supporting every container (MP3, FLAC, RAR, folders) explodes decode surface area.

**Decision.** Accept a **ZIP of `.wav` files**. Non-WAV entries and `__MACOSX` junk are ignored. The ZIP is unzipped **in memory**; the archive itself is never written to disk.

**Alternatives.** Direct multi-file upload; folder picker; transcode MP3/FLAC on ingest; RAR support (mentioned in v2 copy, not implemented in the Next extractors).

**Consequences.** Simple, deterministic decode (PCM WAV). Users must convert first. Large ZIPs still sit in RAM for the duration of extract.

**Evolution.** Unchanged in v1–v3. v1/v2 persist extracted WAVs to a storage adapter; v3 never persists — bytes go straight to Gemini.

---

### S2. Stable per-track result schema

**Context.** Frontend cards, polling, and later streaming all need one shape.

**Decision.** Keep a stable JSON contract:

```json
{
  "filename": "track_01.wav",
  "status": "pending | processing | done | error",
  "vocal": true,
  "confidence": 0.87,
  "language": "en",
  "explicit": true,
  "words_found": ["damn", "fuck"]
}
```

Language is an **ISO 639-1** code; the UI maps it with `Intl.DisplayNames` so the backend never ships a language-name table.

**Alternatives.** Return full language names from the server; return a transcript; return timestamps.

**Consequences.** UI stays version-compatible. Transcripts are **not** exposed (privacy + payload size). v2 *extends* the schema (see D8) without breaking the core fields.

---

### S3. Progressive UI, not a blocking spinner

**Context.** A 15-track batch can take minutes (v1/v2) or tens of seconds (v3). Waiting for the whole job feels broken.

**Decision.** Show a **TrackCard per file** as soon as names are known. Cards move `pending → processing → done|error`. Overall progress is `completed / total`. Per-track and job timers use `useElapsed`.

**Alternatives.** Single spinner until the job finishes; WebSocket push; SSE from the start.

**Consequences.** Users see value after the first track. Implementation differs: **HTTP poll** in v1/v2, **NDJSON stream** in v3.

---

### S4. Frontend stack: Next.js + shadcn/ui + next-themes

**Context.** Need a small, polished UI with dark mode, not a design system from scratch.

**Decision.** Next.js App Router, shadcn/Radix primitives (`Button`, `Card`, `Badge`, `Progress`), Lucide icons, Play + Geist Mono fonts, `next-themes` with preference persisted.

**Alternatives.** SPA (Vite) only; Material UI; custom CSS.

**Consequences.** Fast UI iteration. v1/v2 still need a separate Python API because Next cannot host silero/demucs/whisper. v3 can finally **collapse** onto Next because Gemini is an HTTP API.

---

### S5. Explicit output is a flag + word list, not a transcript dump

**Context.** Reviewers need to know *why* a track is explicit without reading a full ASR dump.

**Decision.** `explicit: boolean` plus `words_found: string[]`. Instrumental tracks force `explicit = false` and an empty list.

**Alternatives.** Return the full transcript; severity scores; timestamped hits.

**Consequences.** Small payloads, easy to render. False positives/negatives are harder to debug without a transcript (v2 golden tests and `needs_review` exist partly because of this).

---

## TrackPulse v1 — prove the product locally

v1 established the **split monorepo** (`next/` + `node/`), **local ML**, and **job/worker** model. Vocal detection is **silero-vad on the first 60s**, cross-checked with Whisper. Modes are **Fast (`base`) / Deep (`large-v3`)**.

### D1. Python FastAPI for ML, Next.js for UI (not one process)

**Context.** The ML libraries that actually work for this problem (silero-vad, faster-whisper / CTranslate2, later demucs) are Python. The UI team wanted React.

**Decision.** Two processes:

- FastAPI: upload, extract, enqueue, poll.
- Next.js: upload UX and results page.
- Workers: separate Python process so the API never loads models.

**Alternatives.** All-Python (Jinja/HTMX); all-Node (onnxruntime-node, whisper.cpp); run inference inside the FastAPI request.

**Consequences.** Clear scaling split (API is cheap; workers are heavy). Local DX needs four terminals (Redis, API, worker, Next). CORS and `NEXT_PUBLIC_API_URL` become part of the contract.

**Evolution.** Kept in v2. Abandoned in v3 once Gemini removed the Python dependency.

---

### D2. 100% local inference — no paid speech APIs

**Context.** Audio catalogs are sensitive. Per-minute cloud ASR (Whisper API, Google STT) would dominate cost and send audio off-box.

**Decision.**

| Task | Library | Why |
|------|---------|-----|
| Voice present? | silero-vad | Language-agnostic, ~2s on 60s of audio |
| Transcript + language | faster-whisper (CTranslate2, int8) | Local, no GPU required for `base` |
| Explicit | in-process `set` lookup | Deterministic, no extra model |

**Alternatives.** OpenAI Audio API; cloud STT; a single end-to-end classifier.

**Consequences.** $0 inference, data stays on the worker. Accuracy is bounded by Whisper’s language coverage and VAD’s blindness to processed vocals. Model weights and RAM become deploy constraints (Railway workers, not Vercel).

**Evolution.** v2 adds demucs as a **conditional** second stage. v3 replaces the whole stack with Gemini.

---

### D3. Adapter pattern for storage and queue

**Context.** Local disk is fine for development; production needs object storage and a real queue. Hard-coding Redis/S3 in route handlers would freeze the design.

**Decision.** Interfaces + env switch:

- `STORAGE_ADAPTER=local|r2` — `local.py` vs Cloudflare R2 (`boto3`, S3-compatible).
- `QUEUE_ADAPTER=redis` — Redis required in prod; **in-memory queue** exists for tests (`adapters/queue/memory.py` in v1).
- Config via env (`REDIS_URL`, R2 credentials), not code.

**Alternatives.** Only local FS; SQL jobs table; SQS/Celery from day one.

**Consequences.** Production cutover is an env change. Adapters must stay thin (bytes in/out, job ids). v1 already pulled `boto3` into the venv even when running local.

**Evolution.** v2 keeps the same knobs. v3 deletes adapters — there is nothing to store or queue.

---

### D4. Redis as both job queue and job state

**Context.** Analysis is longer than an HTTP timeout. Multiple users must not block each other. Jobs should survive API restarts.

**Decision.**

1. `POST /api/upload` extracts WAVs, writes a `Job` (`pending`) to Redis, **enqueues a message**, returns `{ job_id, total, mode }` immediately.
2. `worker.py` blocks on `dequeue()`, sets `processing`, updates per-track results, then `completed|failed`.
3. `GET /api/results/{job_id}` is a pure Redis read.
4. `JOB_TTL` default **3600s** so Redis does not grow forever.

**Alternatives.** Process inside the request; Celery/RQ; Postgres as the source of truth; WebSockets from the worker.

**Consequences.** API stays ML-free (deployable as a small Railway service). Workers scale horizontally (FIFO). Clients must **poll**. Job URLs (`/results/[jobId]`) are bookmarkable for the TTL window. Redis is a hard dependency (Docker locally, Upstash in prod).

**Evolution.** v2 unchanged in shape. v3 drops Redis: the HTTP response *is* the job.

---

### D5. Poll every 2s instead of WebSockets / SSE

**Context.** Need live cards without operating a push channel across Vercel (frontend) and Railway (API).

**Decision.** Results page polls `GET /api/results/{jobId}` every **2000ms** until `completed` or `failed`. Immediate first fetch, then interval. Stop on unmount.

**Alternatives.** SSE from FastAPI; WebSocket; long-poll; Next.js server actions.

**Consequences.** Trivial to implement and cache. Worst-case UI lag is ~2s. Extra Redis reads are cheap. Does not work well if you want token-level transcript streaming (never a requirement).

**Evolution.** v3 switches to **NDJSON** because the analyzer and the HTTP handler are the same process.

---

### D6. Fast vs Deep as a user-visible Whisper size knob

**Context.** `large-v3` is much more accurate on non-English singing and costs ~10× wall time. Defaulting everyone to Deep makes the product feel broken.

**Decision.** UI toggle **before** upload. Mode is sent as form field `mode` and stored on the job.

| Mode | Model | Intent |
|------|-------|--------|
| Fast | `base` | ~30s/track, English-first |
| Deep | `large-v3` | ~5 min/track, multilingual |

**Alternatives.** Always `small`; auto-detect language then pick a model; server-only env `WHISPER_MODEL` with no UI.

**Consequences.** Honest latency. Users can shoot themselves in the foot with Deep on a 50-track ZIP (InfoCards warn). Worker must load/switch models per job or keep multiple in memory.

**Evolution.** v2 inserts **Steady (`small`)** as the missing middle. v3 has no modes — one Gemini model.

---

### D7. Two-stage vocal decision: VAD × Whisper cross-check

**Context.** Whisper **hallucinates speech** on ocean/noise/beds. VAD **misses singing** and non-speech-like vocals. Either alone is wrong.

**Decision.** silero-vad on the **first 60 seconds** (voice ratio > 0.01). Then Whisper on the full track. Combine:

| VAD | Whisper | Result |
|-----|---------|--------|
| voice | text | Vocal, run explicit check |
| voice | empty | Vocal (unsupported language) |
| silent | text | Trust Whisper (singing VAD missed) |
| silent | empty | Instrumental |

Hallucinated transcripts (> **60% bigram repetition**, e.g. “thank you thank you…”) are discarded before this matrix.

**Alternatives.** Classifier on spectrograms; always run demucs; trust Whisper language probability only.

**Consequences.** Cheap fast path. **Blind spot:** processed vocals, chops, and voice that starts after 60s. That gap is why v2 exists.

**Evolution.** v2: full-track VAD + demucs fallback. v3: Gemini hears the whole clip.

---

### D8. Two-tier explicit lexicon + substring match

**Context.** ASR concatenates tokens (`fuckin`, `f*ck`, punctuation). Whole-word match misses compounds. Naive substring match hits **Scunthorpe** (`ass` in `class`, `cock` in `cockpit`).

**Decision.**

- `ALWAYS_EXPLICIT` — one hit flags the track.
- `CONTEXT_SENSITIVE` — flag only if **two or more** appear (reduces single-word false positives).
- Substring scan on the normalized transcript.
- No transcript returned to the client.

**Alternatives.** Whole-word regex only; LLM moderation; phoneme matching; language-specific lists.

**Consequences.** Deterministic and fast. English-centric. Non-English profanity is mostly invisible (called out in InfoCards). Scunthorpe still happens unless tests guard it (v2 golden fixture `_example__scunthorpe_regression_01.wav`).

**Evolution.** v2 keeps the lists and adds golden tests. v3 deletes the lists — Gemini judges across languages, at the cost of non-determinism.

---

### D9. Concurrency: 3 tracks, Whisper not fully parallel

**Context.** A job is N independent WAVs. Naive `asyncio.gather` of PyTorch/CTranslate2 deadlocks or OOMs.

**Decision.** `MAX_CONCURRENT_TRACKS=3` (semaphore). silero-vad is cheap and parallel. **Whisper runs sequentially** (v1 README: “to avoid PyTorch deadlocks”). CPU work is offloaded to **thread pool executors** so the asyncio loop can still serve health/poll.

**Alternatives.** One track at a time; processPool; one worker process per track.

**Consequences.** Predictable RAM. Throughput scales by **adding worker processes**, not by raising the semaphore blindly.

**Evolution.** v2 same cap, with demucs only on the VAD-negative path so average job time stays close to v1 Fast.

---

### D10. Deploy split: Vercel + Railway + Upstash + R2

**Context.** Next.js wants Vercel. Python ML does not run on the Vercel serverless CPU/time budget.

**Decision.**

| Piece | Where | Why |
|-------|-------|-----|
| Frontend | Vercel | CDN, App Router |
| FastAPI | Railway | Long-lived, no ML |
| Workers | Railway × N | RAM/CPU for models |
| Queue + state | Upstash Redis | Serverless Redis, TTL |
| WAVs | Cloudflare R2 | S3 API, **no egress fees** |

API never loads Whisper. CORS allowlist is `API_CORS_ORIGINS`.

**Alternatives.** Single fat VM; GPU cloud; Fly.io machines.

**Consequences.** Independent scaling (~$5/mo per worker called out in the README). Operationally four vendors. v3’s main motivation is to **delete this diagram**.

---

## TrackPulse v2 — accuracy under a “100% correct” goal

v2 is v1 production-hardened **and** accuracy-hardened. Same split stack. New ML path, new UX for uncertainty, new eval harness.

### D11. Demucs as a VAD fallback, not a default

**Context.** `goal.md`: *if absolute 0 voice then instrumental*. silero-vad misses **processed vocals, chops, and some singing**. Running Facebook demucs on every full mix is too slow.

**Decision.** Two-stage with **early stop**:

1. silero-vad on the **full track** (~5s) — not first-60s.
2. Only if VAD is negative: demucs on **6 × 10s windows** spread across the timeline. First window with vocal energy > 0.005 → vocal, **stop**.
3. Still cross-check with Whisper.

**Alternatives.** Always demucs; MDX-Net; a learned vocal/instrumental classifier; human-in-the-loop for every negative.

**Consequences.** Instrumental confirmation is expensive only when VAD is unsure. Workers now depend on demucs (heavier image). Windowing can still miss a 3-second vocal tag outside the six slices — accepted vs full-track demucs.

---

### D12. Three analysis modes (insert Steady)

**Context.** Users treated Deep as “the accurate one” and then waited hours. Fast was too weak for Hindi/Punjabi/Yoruba catalogs.

**Decision.** Add **Steady = Whisper `small`** (~1–2 min/track, ~90–93% as published in InfoCards).

| Mode | Model | 15 tracks (claimed) | Accuracy (claimed) |
|------|-------|---------------------|--------------------|
| Fast | `base` | ~4 min | ~85–90% |
| Steady | `small` | ~10–15 min | ~90–93% |
| Deep | `large-v3` | ~120+ min | ~95%+ |

UI copy actively **discourages Deep** (“avoid Deep, it takes long time”).

**Alternatives.** Auto mode; only Steady.

**Consequences.** Product-honest latency. Mode is stored on the job and shown on the progress bar and summary.

---

### D13. Per-signal confidence + `needs_review`

**Context.** The 100% goal is not achievable. Shipping a boolean with a single `confidence` hid disagreement between VAD, demucs, and Whisper.

**Decision.** Extend `TrackResult` (frontend `api.ts`):

- `vocal_confidence`, `language_confidence`, `explicit_confidence`
- `needs_review: boolean`
- `review_reasons: string[]`

TrackCard shows an amber **Review** badge; tooltip is the joined reasons.

**Alternatives.** Only log uncertainty server-side; force a human queue.

**Consequences.** Operators can filter the dangerous tail instead of pretending the model is certain. Schema is no longer identical to v1 (v3 **reverts** to the small schema).

---

### D14. Golden tests and the Scunthorpe regression

**Context.** Lexicon + substring matching silently regresses. “100%” requires a **human-labeled** fixture set, not vibes.

**Decision.** `node/tests/golden/ground_truth.json` + `eval_accuracy.py`. Each WAV in `fixtures/` is hand-listened. Keys starting with `_` are ignored (examples in-repo). Explicit `words_found` must match the worker’s sets exactly.

The Scunthorpe example (`class` / `cockpit` / `assassin` / place names) must **not** flag explicit.

**Alternatives.** Only unit-test the matcher with strings; no audio fixtures.

**Consequences.** Eval is slow (real Whisper). Fixtures are the source of truth for product arguments. v3 has **no** equivalent harness in-tree.

---

### D15. Pydantic Settings and a thinner API surface

**Context.** v1 config was already env-driven; v2 makes it explicit (`config.py` as Pydantic Settings) and drops the in-memory queue from the advertised architecture (Redis is required).

**Decision.** Redis-only queue in the v2 README. API routes stay `upload` + `results` + `health`. Worker is the only process allowed to import demucs/whisper.

**Consequences.** Local setup **must** include Docker Redis (`FLUSHALL` documented for stuck jobs). Dev/test without Redis is harder than v1’s memory adapter.

---

## TrackPulse v3 — collapse the stack onto Gemini

v3 is a **deliberate subtraction**. One Next.js 16 app. No Python, Redis, R2, workers, or modes.

### D16. Replace local ML with Gemini 2.5 Flash (one call per track)

**Context.** v1/v2 ops (GPU-less but RAM-heavy workers, demucs, three Whisper sizes, English-centric lexicon) fought the real catalogs: mixed languages, singing, processed vocals. Gemini is multimodal natively.

**Decision.** `analyzeTrack(wavBytes, filename)` sends `audio/wav` as `inlineData` plus a **single JSON-only prompt** that returns the same product fields. `responseMimeType: application/json`. Language is kept only if `vocal === true`. Confidence is clamped to `[0, 1]`.

**Alternatives.** Keep v2 and add Gemini as a Deep-mode fallback; Whisper API; Gemini for explicit only.

**Consequences.**

- **Gain:** multilingual explicit, no GPU, no wordlists, one deployable.
- **Loss:** paid API, audio leaves the box, non-deterministic, no golden-test story, quota/429s.
- **Retry:** one retry on 429/500/503 with 2s backoff; otherwise the track is `status: "error"` and the batch continues.

---

### D17. NDJSON stream from the App Router instead of Redis + poll

**Context.** With no durable job store, a `jobId` URL cannot be refreshed. The analyzer lives in the same Node process as the HTTP handler.

**Decision.** `POST /api/analyze` returns `Content-Type: application/x-ndjson`. Events: `start` → `progress` → `result` (or error-shaped track) → `done`. `useAnalysis` is a client state machine (`idle → uploading → analyzing → done|error`) with `AbortController`. Results render **on the home page**; there is no `/results/[jobId]`.

`maxDuration = 300` so a batch can run up to 5 minutes on the host.

**Alternatives.** Still enqueue to Redis; SSE named events; wait for all tracks then one JSON.

**Consequences.** Live UX without infra. Refresh **loses** the job. Sequential `for` loop (one Gemini call at a time) keeps the stream ordered and avoids bursting quota. Not multi-user in the v2 sense — concurrency is “however many HTTP requests the host and Gemini allow.”

---

### D18. JSZip in the route, never persist audio

**Context.** R2 existed because workers needed a path. Gemini needs bytes in the request.

**Decision.** `JSZip.loadAsync` on the upload buffer. Filter `.wav`, skip directories and `__MACOSX`. Pass `Buffer` into `analyzeTrack`. Nothing hits disk.

**Alternatives.** Write to `/tmp`; client-side unzip and send WAVs one-by-one (would multiply round trips and expose the API key if done from the browser).

**Consequences.** Simpler security story (no object-store ACL). Memory scales with ZIP size × longest track. Server-only `GEMINI_API_KEY`.

---

### D19. Drop analysis modes and the two-tier lexicon

**Context.** Modes existed to trade Whisper size vs time. Gemini Flash is one model. Lexicons fail off-English.

**Decision.** No Fast/Steady/Deep toggle. Prompt rules cover singing, rap, spoken word, chanting, slurs, sexual content, graphic violence. Instrumental ⇒ `explicit false`.

**Consequences.** Simpler UX. No user-facing latency SLA. Explicit detection quality is “whatever Gemini does” — cannot unit-test a set membership. v2’s Scunthorpe guard is gone unless reintroduced as prompt text (it is not).

---

### D20. Keep the visual language, drop the job URL

**Context.** Users already know TrackCards, badges, timers, dark mode.

**Decision.** Reuse UploadZone / TrackCard / ProgressBar / InfoCards / ThemeToggle. Add Footer. Put the entire flow on `/`. Reset = abort + clear state.

**Consequences.** Fast rewrite. Shareable result links disappear (acceptable: no TTL store). InfoCards drop the performance table (no modes).

---

## Decision matrix (v1 → v2 → v3)

| Decision | v1 | v2 | v3 |
|----------|----|----|----|
| Process split | Next + FastAPI + worker | Same | Next only |
| Inference | Local silero + Whisper | + demucs fallback | Gemini 2.5 Flash |
| Where audio lives | Storage adapter (disk/R2) | Same | RAM for the request |
| Job coordination | Redis queue + state | Same (Redis required) | None (HTTP stream) |
| Live updates | Poll 2s | Poll 2s | NDJSON |
| Result URL | `/results/[jobId]` | Same | In-page only |
| Modes | Fast / Deep | Fast / Steady / Deep | None |
| Vocal path | VAD first 60s × Whisper | Full VAD → demucs windows × Whisper | One multimodal call |
| Explicit | Two-tier wordlist | Same + golden tests | Prompted LLM |
| Uncertainty UX | Single `confidence` | Per-signal + `needs_review` | Single `confidence` |
| Eval | Informal | `ground_truth.json` | None in-tree |
| Cost model | Compute (workers) | Compute (heavier) | Gemini tokens |
| Privacy | Audio stays on worker | Same | Audio sent to Google |
| Multi-user | FIFO workers | Same | Host + API quota |

---

## Principles that survived all three versions

1. **Batch in, per-track out.** Never block the UI on the last file.
2. **Instrumental means no voice, not “no lyrics we could transcribe.”** v1 encoded this in the cross-check; v2 in demucs; v3 in the prompt (“purely instrumental or sound effects”).
3. **Do not ship transcripts** to the browser.
4. **ZIP is an envelope, not a source of truth** — only WAV entries count.
5. **Adapters or nothing.** v1/v2 isolate Redis/R2; v3 isolates Gemini in `lib/gemini.ts` so the route only streams.

---

## Principles that were reversed

| v1/v2 principle | Why it reversed in v3 |
|-----------------|------------------------|
| Zero paid APIs | Ops + multilingual accuracy cost more than tokens |
| Durable jobs | Not worth Redis if analysis fits in one HTTP request |
| User-picked model size | One hosted model |
| Deterministic explicit lists | Lists do not generalize across languages |
| Bookmarkable `jobId` | No store to bookmark |

---

## If this were decided again

A reasonable fourth iteration would **compose** the surviving ideas rather than pick a camp:

- Keep v3’s single Next deploy and streaming UX.
- Keep v2’s **golden fixtures** and `needs_review` (Gemini still disagrees with itself).
- Keep v1’s **adapter boundary** so Gemini can be swapped for a local Whisper worker without rewriting the UI.
- Do **not** bring back Deep-as-default; if a local path returns, expose it as an explicit “offline / private” mode, not as “more accurate.”

That hybrid is out of scope for the three shipped versions; it is the through-line of the decisions above.

---

*Grounded in TrackPulse v1/v2/v3 READMEs, `goal.md`, frontend `api.ts` / `gemini.ts` / `useAnalysis.ts`, and `node/tests/golden/ground_truth.json`.*
