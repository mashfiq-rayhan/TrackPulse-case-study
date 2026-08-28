# TrackPulse — Case Study

**Live:** [https://trackpulse-ai.vercel.app](https://trackpulse-ai.vercel.app/)

**AI-powered audio intelligence** that classifies **vocal vs. instrumental** content, detects **language**, and flags **explicit words** in WAV tracks — delivered with live per-track feedback.

This case study covers three shipped versions of the same product:

| Version | Stack                      | Analysis                              | Why it exists                    |
| ------- | -------------------------- | ------------------------------------- | -------------------------------- |
| **v1**  | Next.js + FastAPI + worker | Local ML (silero-vad, faster-whisper) | Prove the product offline        |
| **v2**  | Same + Redis, R2, modes    | Local ML + demucs fallback            | Production multi-user + accuracy |
| **v3**  | Next.js 16 only            | Google Gemini 2.5 Flash               | Collapse ops onto one deployable |

**Product invariant (all versions):** ZIP of WAVs in → per-track `vocal`, `language`, `explicit`, `words_found` out → progressive UI while the batch runs.

---

## Table of contents

1. [Problem](#problem)
2. [Solution overview](#solution-overview)
3. [Version timeline](#version-timeline)
4. [Architecture at a glance](#architecture-at-a-glance)
5. [Results & trade-offs](#results--trade-offs)
6. [Challenges](#challenges)
7. [Engineering decisions](#engineering-decisions)
8. [Repository layout](#repository-layout)
9. [How to read this case study](#how-to-read-this-case-study)
10. [Author](#author)

---

## Problem

Music catalogs are a hostile input for tools built on **speech**:

- Sung and processed vocals defeat speech VAD
- Whisper hallucinates lyrics on pads, rain, and FX
- Language ID is weak on singing (Hindi, Punjabi, Yoruba, …)
- Explicit detection fails on non-English slang and Scunthorpe false positives
- A 15-track ZIP can take **minutes to hours**, so HTTP timeouts and “is it frozen?” UX matter as much as the model

Operators need a batch tool that answers, for every track:

1. Is there a **human voice**?
2. If yes, **what language**?
3. Are the lyrics **explicit**?

Without waiting for the last file before seeing the first result.

---

## Solution overview

### Shared product surface

- **Input:** ZIP containing `.wav` files (non-WAV and `__MACOSX` ignored)
- **Output (stable JSON):**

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

- **UX:** Upload zone → progress bar → live TrackCards (language / Vocal|Instrumental / Explicit|Clean) → summary counts → dark/light theme

![TrackPulse upload home screen](./screenshots/Home.png)
![TrackPulse upload analyzing screen](./screenshots/analyzing.png)
![TrackPulse upload complete screen](./screenshots/complete.png)

_The shared upload surface accepts a ZIP of WAV tracks and explains the per-track signals before analysis begins._

### Three implementation strategies

```
v1 / v2                          v3
────────                         ──
Browser ──poll──► FastAPI        Browser ──NDJSON──► Next route
                     │                                    │
                  Redis queue                      Gemini 2.5 Flash
                     │
                  Worker(s)
                  silero → demucs? → Whisper → wordlist
```

The version-specific system diagrams are shown in the [architecture narrative](./docs/architecture.md):

- [v1 architecture diagram](./architecture/architecture-system-v1.svg)
- [v2 architecture diagram](./architecture/architecture-system-v2.svg)
- [v3 architecture diagram](./architecture/architecture-system-v3.svg)

---

## Version timeline

### TrackPulse v1 — prove it locally

- Split monorepo: `next/` (UI) + `node/` (FastAPI + workers)
- **100% local inference** — no paid speech APIs
- Job model: upload returns `job_id`; worker updates Redis; client polls every 2s
- Adapter pattern for storage and queue
- Vocal path: silero-vad × Whisper cross-check; explicit via two-tier English wordlist

### TrackPulse v2 — production + accuracy

- Redis **required** for queue and durable job state
- Horizontal **workers** (FIFO); `MAX_CONCURRENT_TRACKS` (default 3)
- Storage: local FS or **Cloudflare R2**
- UI modes: **⚡ Fast** (`base`) / **🧿 Steady** (`small`) / **🔬 Deep** (`large-v3`)
- **demucs** fallback when VAD is negative (6 × 10s windows, early stop)
- Full-track VAD (fixes late vocals missed by v1’s first-60s window)
- Uncertainty UX in the design line: review flags / richer confidences (see challenges & decisions)
- Deploy map: **Vercel + Railway + Upstash + R2**

### TrackPulse v3 — one app, multimodal API

- Single **Next.js 16** app (React 19, shadcn/ui)
- `POST /api/analyze` → JSZip in memory → **Gemini 2.5 Flash** per track → **NDJSON** stream
- No Python, Redis, R2, or analysis modes
- Same TrackCard language; flow lives on `/` (no bookmarkable `jobId`)
- Privacy trade-off: audio is sent to Google; ops trade-off: one env var (`GEMINI_API_KEY`)

---

## Architecture at a glance

Diagrams (dark mode):

| File                                                                                   | Version                  |
| -------------------------------------------------------------------------------------- | ------------------------ |
| [`architecture/architecture-system-v1.svg`](./architecture/architecture-system-v1.svg) | v1 system                |
| [`architecture/architecture-system-v2.svg`](./architecture/architecture-system-v2.svg) | v2 system + multi-worker |
| [`architecture/architecture-system-v3.svg`](./architecture/architecture-system-v3.svg) | v3 Gemini stream         |

Full narrative: **[`docs/architecture.md`](./docs/architecture.md)**

### v2 production topology (representative)

| Component           | Platform      |
| ------------------- | ------------- |
| Frontend            | Vercel        |
| API (upload + poll) | Railway       |
| Workers × N         | Railway       |
| Queue + job state   | Upstash Redis |
| WAV storage         | Cloudflare R2 |

### v2 ML pipeline (short)

```
WAV → silero-vad (~5s)
        ├─ voice → faster-whisper → explicit wordlist
        └─ silent → demucs (6 windows) → if voice → Whisper → explicit
                                        else → instrumental
```

### v3 stream protocol

| Event      | Meaning                     |
| ---------- | --------------------------- |
| `start`    | `total` + `filenames`       |
| `progress` | track started               |
| `result`   | `TrackResult` for one index |
| `error`    | global failure              |
| `done`     | stream finished             |

---

## Results & trade-offs

Full write-up: **[`docs/results.md`](./docs/results.md)**

### Design-target latency (local CPU, ~3–5 min tracks)

| Mode (v2)     | Model          | ~Per track |
| ------------- | -------------- | ---------- |
| Fast          | Whisper `base` | ~30s       |
| Steady        | `small`        | ~1–2 min   |
| Deep          | `large-v3`     | ~5–10 min  |
| VAD-only path | silero         | ~5s        |

v3 latency is dominated by sequential Gemini calls; route `maxDuration = 300`s.

### When to prefer which version

| Need                                               | Prefer      |
| -------------------------------------------------- | ----------- |
| Offline / no API spend / audio stays on your box   | **v1 / v2** |
| Many users, long jobs, scale workers               | **v2**      |
| Fastest ship, low ops, strong multilingual hearing | **v3**      |
| Tunable Fast / Steady / Deep                       | **v2**      |
| Minimal infra (no Redis, no Python)                | **v3**      |

### What stayed true in all three

- Batch in, **per-track** out
- Instrumental = **no voice**, not “no lyrics we could type”
- **No full transcript** in the browser
- ZIP is only an envelope — **WAV entries** count

### What reversed in v3

| v1/v2                    | v3                    |
| ------------------------ | --------------------- |
| Zero paid APIs           | Gemini usage          |
| Durable Redis jobs       | Request-scoped stream |
| User-picked Whisper size | Single Flash path     |
| Deterministic wordlists  | LLM judgment          |
| `/results/[jobId]`       | In-page only          |

---

## Challenges

Full problem log: **[`docs/challenges.md`](./docs/challenges.md)**

Highlights:

| #   | Challenge                           | How versions responded                    |
| --- | ----------------------------------- | ----------------------------------------- |
| C1  | “Vocal” ≠ “Whisper can type lyrics” | v1 matrix → v2 demucs → v3 multimodal     |
| C2  | Language ID on singing              | 50% gate (v1/v2); Gemini ISO codes (v3)   |
| C3  | Explicit ≠ solved NLP               | English lists vs multilingual LLM         |
| C4  | Long batches vs HTTP                | Redis + poll vs 300s stream               |
| C5  | Messy ZIPs                          | `__MACOSX`, nested paths, non-WAV silence |

Open gaps across the line: human listen queue, partial retry, MP3/FLAC path, published confusion matrix on a frozen fixture set.

---

## Engineering decisions

ADR-style log: **[`docs/engineering-decisions.md`](./docs/engineering-decisions.md)**

Examples of decisions that shaped the product:

| ID  | Decision                            | Version |
| --- | ----------------------------------- | ------- |
| S1  | WAV-in-ZIP only, unzip in memory    | All     |
| D1  | Python FastAPI for ML, Next for UI  | v1–v2   |
| D2  | 100% local inference                | v1–v2   |
| D4  | Redis as queue **and** job state    | v1–v2   |
| D5  | Poll every 2s (not WebSockets)      | v1–v2   |
| D11 | demucs only if VAD negative         | v2      |
| D16 | Replace stack with Gemini 2.5 Flash | v3      |
| D17 | NDJSON from App Router              | v3      |

A sensible **v4** through-line called out in the decisions doc: v3 deploy + stream, v2 golden/`needs_review`, v1 adapter boundary for an offline path.

---

## Repository layout

```
TrackPulse-case-study/
├── architecture/
│   ├── architecture-system-v1.svg    # Dark-mode system diagram
│   ├── architecture-system-v2.svg
│   └── architecture-system-v3.svg
├── docs/
│   ├── architecture.md               # Full architecture narrative
│   ├── challenges.md                 # Problem log (domain + per version)
│   ├── engineering-decisions.md      # ADR-style decision log
│   └── results.md                    # Outcomes, metrics, comparisons
├── screenshots/                      # (optional UI captures)
└── Readme.md                         # This file
```

Source trees for the apps themselves live outside this folder (TrackPulse v1 / v2 / v3 monorepos). This case study is the **cross-version narrative**, not a runnable app.

---

## How to read this case study

| If you want…                              | Start here                                                         |
| ----------------------------------------- | ------------------------------------------------------------------ |
| Big picture in 5 minutes                  | This README + the three SVGs                                       |
| Boxes, arrows, env vars, APIs             | [`docs/architecture.md`](./docs/architecture.md)                   |
| What went wrong and residual risk         | [`docs/challenges.md`](./docs/challenges.md)                       |
| Why a design was chosen                   | [`docs/engineering-decisions.md`](./docs/engineering-decisions.md) |
| What shipped and when to use each version | [`docs/results.md`](./docs/results.md)                             |

Suggested reading order for reviewers: **README → architecture SVGs → results → challenges → engineering decisions**.

---

## Author

**Mashfiq Rayhan Ovi** — Software Engineer

- Email: mashfiq.rayhan.ovi@gmail.com
- GitHub: [github.com/mashfiq-rayhan](https://github.com/mashfiq-rayhan)
- LinkedIn: [linkedin.com/in/mashfiq-rayhan](https://www.linkedin.com/in/mashfiq-rayhan/)

---

_TrackPulse case study · v1 · v2 · v3 — local ML to multimodal streaming_
