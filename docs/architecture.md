# TrackPulse — Architecture

This document describes the system architecture of **TrackPulse** across its three major versions.

| Version | Stack                                     | Analysis engine                               | Deployment model                 |
| ------- | ----------------------------------------- | --------------------------------------------- | -------------------------------- |
| **v1**  | Next.js frontend + Python/FastAPI backend | Local ML (silero-vad, demucs, faster-whisper) | Monorepo: `next/` + `node/`      |
| **v2**  | Same as v1, production-hardened           | Same local ML stack                           | Redis queue, workers, R2 storage |
| **v3**  | Next.js 16 only                           | Google Gemini 2.5 Flash                       | Single Next.js app + API route   |

---

## Table of Contents

1. [TrackPulse v1](#trackpulse-v1)
2. [TrackPulse v2](#trackpulse-v2)
3. [TrackPulse v3](#trackpulse-v3)
4. [Cross-Version Comparison](#cross-version-comparison)
5. [Evolution Rationale](#evolution-rationale)

---

## TrackPulse v1

### Overview

v1 is a split monorepo: a **Next.js** frontend (`next/`) and a **Python FastAPI** backend (`node/`). Audio analysis runs entirely on local ML models — no external AI APIs.

### High-Level Architecture

![TrackPulse v1 system architecture](../architecture/architecture-system-v1.svg)

_v1 keeps the UI, API, queue, and local ML worker as separate responsibilities._

```
┌─────────────────────────────────────────────────────────────┐
│  Browser (Next.js)                                          │
│  UploadZone → POST /api/upload → redirect /results/[jobId]  │
│  Results page polls GET /api/results/{jobId} every ~2s      │
└───────────────────────────┬─────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│  FastAPI (node/main.py)                                     │
│  - Validate ZIP, extract WAVs                               │
│  - Persist tracks via storage adapter                       │
│  - Create job + enqueue                                     │
│  - Serve poll responses from job store                      │
└───────────────────────────┬─────────────────────────────────┘
                            │
              ┌─────────────┴─────────────┐
              ▼                           ▼
     ┌─────────────────┐         ┌─────────────────┐
     │ Queue adapter   │         │ Storage adapter │
     │ (in-memory /    │         │ (local FS)      │
     │  early Redis)   │         └─────────────────┘
     └────────┬────────┘
              ▼
     ┌─────────────────┐
     │ Worker process  │
     │ orchestrator →  │
     │ vocal + explicit│
     └─────────────────┘
```

### Directory Layout

```
TrackPulse v1/
├── next/                          # Frontend
│   ├── src/
│   │   ├── app/
│   │   │   ├── page.tsx           # Home / upload
│   │   │   ├── layout.tsx
│   │   │   └── results/[jobId]/page.tsx
│   │   ├── components/
│   │   │   ├── UploadZone.tsx
│   │   │   ├── TrackCard.tsx
│   │   │   ├── ProgressBar.tsx
│   │   │   ├── InfoCards.tsx
│   │   │   ├── ThemeProvider.tsx
│   │   │   ├── ThemeToggle.tsx
│   │   │   └── ui/                # shadcn primitives
│   │   ├── hooks/
│   │   │   └── useElapsed.ts
│   │   └── lib/
│   │       ├── api.ts             # Typed fetch helpers
│   │       └── utils.ts
│   └── package.json
└── node/                          # Backend
    ├── adapters/
    │   ├── queue/
    │   └── storage/
    ├── api/routes/
    ├── models/
    ├── workers/                   # (orchestrator, vocal, explicit)
    ├── main.py
    └── venv/                      # Python deps (boto3, av, etc.)
```

### Request Lifecycle (v1)

1. **Upload** — User drops a ZIP of WAVs. Frontend `POST`s to backend.
2. **Extract & enqueue** — API extracts `.wav` files, stores them, creates a job, returns `job_id`.
3. **Process** — Worker runs per-track pipeline (VAD → optional demucs → Whisper).
4. **Poll** — Frontend polls results; track cards update as statuses move `pending → processing → done`.

### ML Pipeline (v1)

Same core pipeline later refined in v2 (see below): silero-vad fast path, demucs fallback, faster-whisper for language + explicit words.

### Key Design Choices (v1)

- **Adapter pattern** for storage and queue (swap implementations without changing business logic).
- **Job-based async processing** so the API stays responsive.
- **Client polling** (no WebSockets) for simplicity.

---

## TrackPulse v2

### Overview

v2 keeps the v1 split (Next.js + FastAPI) but hardens it for multi-user production:

- Redis-backed job queue and job state
- Standalone worker process(es)
- Swappable storage (local FS or Cloudflare R2)
- Explicit analysis modes: **Fast / Steady / Deep** (Whisper model size)
- Parallel track processing with concurrency limits

### High-Level Architecture

![TrackPulse v2 system architecture](../architecture/architecture-system-v2.svg)

_v2 adds Redis-backed job state, horizontally scalable workers, and swappable storage._

```
┌──────────────────────────────────────────────────────────────────────┐
│  Client (Next.js)                                                    │
│  UploadZone (mode: Fast / Steady / Deep)                             │
│  POST /api/upload  →  redirect /results/{jobId}                      │
│  GET  /api/results/{jobId}  (poll every 2s)                          │
└───────────────────────────────┬──────────────────────────────────────┘
                                │
                                ▼
┌──────────────────────────────────────────────────────────────────────┐
│  FastAPI Server (node/main.py)                                       │
│  - Validate ZIP (in memory)                                          │
│  - Save WAVs via storage adapter                                     │
│  - Create Job in Redis, enqueue message                              │
│  - Return { job_id, total, mode } immediately                        │
│  - Poll endpoint reads job state from Redis                          │
└───────────────────────────────┬──────────────────────────────────────┘
                                │
                                ▼
                     ┌─────────────────────┐
                     │  Redis              │
                     │  - Job queue        │
                     │  - Job state + TTL  │
                     └──────────┬──────────┘
                                │
              ┌─────────────────┼─────────────────┐
              ▼                 ▼                 ▼
        ┌──────────┐      ┌──────────┐      ┌──────────┐
        │ Worker 1 │      │ Worker 2 │      │ Worker N │
        │ demucs + │      │          │      │          │
        │ Whisper  │      │          │      │          │
        └────┬─────┘      └────┬─────┘      └────┬─────┘
             │                 │                 │
             └─────────────────┼─────────────────┘
                               ▼
                     ┌─────────────────────┐
                     │  Storage            │
                     │  local FS or R2     │
                     └─────────────────────┘
```

### Directory Layout (v2)

```
trackpulse/
├── node/                              # Backend
│   ├── main.py                        # FastAPI (upload + poll)
│   ├── worker.py                      # Standalone consumer
│   ├── store.py                       # Redis-backed job store
│   ├── config.py                      # Pydantic Settings
│   ├── api/routes/
│   │   ├── upload.py
│   │   └── results.py
│   ├── workers/
│   │   ├── orchestrator.py            # Per-track pipeline
│   │   ├── vocal_fallback.py          # Demucs
│   │   └── explicit_worker.py         # faster-whisper + wordlist
│   ├── adapters/
│   │   ├── storage/   (local.py, r2.py)
│   │   └── queue/     (redis.py)
│   └── models/        (job.py, track.py)
└── next/                              # Frontend (same family as v1)
    └── src/
        ├── app/                       # page + results/[jobId]
        ├── components/
        ├── hooks/
        └── lib/
```

### Analysis Modes

| Mode      | Whisper model | Typical latency / track | Intended use          |
| --------- | ------------- | ----------------------- | --------------------- |
| ⚡ Fast   | `base`        | ~30s                    | English, quick triage |
| 🧿 Steady | `small`       | 1–2 min                 | Balanced              |
| 🔬 Deep   | `large-v3`    | 5–10 min                | Multilingual accuracy |

Mode is chosen in the UI and sent with the upload; the worker configures Whisper accordingly.

### ML Pipeline (v2) — Detailed

```
WAV file
  │
  ▼
Stage 1: silero-vad (full track, ~5s)
  ├── speech ratio > 0.01  → has voice → skip to Whisper
  └── no speech
        │
        ▼
Stage 2: demucs (6 × 10s windows, early stop)
  ├── vocal energy > threshold in any window → has voice
  └── all windows silent → no voice
  │
  ▼ (if voice)
Stage 3: faster-whisper (full track)
  ├── transcript + language
  └── hallucination filter (>60% bigram repetition → discard)
  │
  ▼
Cross-check matrix
  ├── VAD/demucs=voice + Whisper=text   → Vocal, run explicit check
  ├── VAD/demucs=voice + Whisper=empty  → Vocal (unsupported language)
  ├── VAD/demucs=silent + Whisper=text  → trust Whisper (edge)
  └── both empty                        → Instrumental
  │
  ▼ (if transcript)
Explicit detection
  ├── ALWAYS_EXPLICIT hit               → Explicit
  ├── ≥2 CONTEXT_SENSITIVE hits         → Explicit
  └── else                              → Clean
```

### Environment Variables (v2)

| Variable                | Options           | Default                    |
| ----------------------- | ----------------- | -------------------------- |
| `STORAGE_ADAPTER`       | `local`, `r2`     | `local`                    |
| `QUEUE_ADAPTER`         | `redis`           | `redis`                    |
| `REDIS_URL`             | connection string | `redis://localhost:6379/0` |
| `WHISPER_MODEL`         | `tiny`…`large-v3` | `base`                     |
| `MAX_CONCURRENT_TRACKS` | integer           | `3`                        |
| `JOB_TTL`               | seconds           | `3600`                     |

### Production Deployment (v2)

| Component     | Platform              | Role                         |
| ------------- | --------------------- | ---------------------------- |
| Frontend      | Vercel                | Next.js                      |
| API           | Railway               | FastAPI (upload + poll only) |
| Workers       | Railway (N instances) | ML inference                 |
| Queue + state | Upstash Redis         | Jobs                         |
| Files         | Cloudflare R2         | WAV storage                  |

### Multi-User Scaling

- Each upload enqueues independently.
- Workers compete for jobs (FIFO).
- Scale horizontally by adding worker processes.
- API remains lightweight (no ML in the request path).

### Per-Track Result Shape (v1 / v2)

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

### API Endpoints (v2)

| Method | Path                    | Description                            |
| ------ | ----------------------- | -------------------------------------- |
| `POST` | `/api/upload`           | ZIP + mode → `{ job_id, total, mode }` |
| `GET`  | `/api/results/{job_id}` | Job status + per-track results         |
| `GET`  | `/api/health`           | Health check                           |

---

## TrackPulse v3

![TrackPulse v3 system architecture](../architecture/architecture-system-v3.svg)

_v3 collapses the request path into one Next.js app that streams per-track results from Gemini._

### Overview

v3 collapses the stack into a **single Next.js 16 application**. There is no separate Python service, Redis, or local ML. Each track is analyzed by **Google Gemini 2.5 Flash** via a streaming API route.

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│  Browser                                                    │
│  UploadZone → FormData ZIP → POST /api/analyze              │
│  useAnalysis() consumes NDJSON stream                       │
│  TrackCards render as events arrive                         │
└───────────────────────────┬─────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│  Next.js API Route  POST /api/analyze                       │
│  - JSZip: extract .wav in memory                            │
│  - For each WAV:                                            │
│      emit progress → analyzeTrack() → emit result           │
│  - Stream NDJSON (start / progress / result / done)         │
└───────────────────────────┬─────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│  Google Gemini 2.5 Flash                                    │
│  Multimodal: audio/wav bytes + structured prompt            │
│  Returns JSON: vocal, confidence, language, explicit, words │
└─────────────────────────────────────────────────────────────┘
```

### Directory Layout (v3)

```
TrackPulse v3/
├── src/
│   ├── app/
│   │   ├── layout.tsx              # Play font, ThemeProvider, Footer
│   │   ├── page.tsx                # Home: upload + live results
│   │   ├── globals.css
│   │   └── api/
│   │       └── analyze/
│   │           └── route.ts        # ZIP → NDJSON stream
│   ├── components/
│   │   ├── UploadZone.tsx
│   │   ├── TrackCard.tsx
│   │   ├── ProgressBar.tsx
│   │   ├── InfoCards.tsx
│   │   ├── ThemeProvider.tsx
│   │   ├── ThemeToggle.tsx
│   │   ├── Footer.tsx
│   │   └── ui/                     # badge, button, card, progress
│   ├── hooks/
│   │   ├── useAnalysis.ts          # Upload + stream state machine
│   │   └── useElapsed.ts
│   └── lib/
│       ├── gemini.ts               # Gemini 2.5 Flash client
│       ├── types.ts                # TrackResult, StreamEvent
│       └── utils.ts
├── public/uiux/icons/
├── components.json
├── package.json
└── tsconfig.json
```

### Request Lifecycle (v3)

1. **Upload** — User selects ZIP; `useAnalysis` sends `POST /api/analyze`.
2. **Extract** — Route loads ZIP with JSZip, filters `.wav` (ignores `__MACOSX`, non-WAV).
3. **Stream start** — Emits `{ type: "start", total, filenames }`.
4. **Per track** — Emits `progress`, calls Gemini, emits `result` (or error-shaped track).
5. **Done** — Emits `{ type: "done" }`; client sets status to `done`.

### Stream Event Protocol (NDJSON)

| Event      | Payload                       | Meaning              |
| ---------- | ----------------------------- | -------------------- |
| `start`    | `total`, `filenames`          | Batch size and names |
| `progress` | `index`, `filename`, `status` | Track started        |
| `result`   | `index`, `track`              | Analysis complete    |
| `error`    | `message`                     | Global error         |
| `done`     | —                             | Stream finished      |

### Gemini Analysis Contract

Prompt forces a single JSON object:

```json
{
  "vocal": boolean,
  "confidence": number,
  "language": string | null,
  "explicit": boolean,
  "words_found": string[]
}
```

Implementation details:

- Audio sent as `inlineData` (`mimeType: audio/wav`, base64).
- `responseMimeType: application/json`.
- One retry on 429 / 500 / 503 with 2s backoff.
- Confidence clamped to `[0, 1]`; language only kept when `vocal === true`.

### Frontend State Machine (`useAnalysis`)

```
idle → uploading → analyzing → done
                 ↘ error
```

- AbortController cancels in-flight work on reset.
- Tracks array is initialized on `start` and patched on `progress` / `result`.

### Environment

| Variable         | Required | Description          |
| ---------------- | -------- | -------------------- |
| `GEMINI_API_KEY` | Yes      | Google AI Studio key |

### API Surface (v3)

| Method | Path           | Description                           |
| ------ | -------------- | ------------------------------------- |
| `POST` | `/api/analyze` | ZIP upload → NDJSON stream of results |

`maxDuration = 300` (seconds) for long batches.

### Per-Track Result Shape (v3)

Identical shape to v1/v2 for UI compatibility:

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

### UI Component Tree (v3)

```
RootLayout (Play + Geist Mono)
└── ThemeProvider
    ├── Header (ThemeToggle)
    ├── HomePage
    │   ├── UploadZone
    │   ├── InfoCards
    │   ├── ProgressBar
    │   ├── Summary row
    │   └── TrackCard[]
    └── Footer
```

---

## Cross-Version Comparison

| Concern          | v1                  | v2                        | v3                             |
| ---------------- | ------------------- | ------------------------- | ------------------------------ |
| Frontend         | Next.js             | Next.js                   | Next.js 16 + React 19          |
| Backend          | FastAPI             | FastAPI + workers         | Next.js Route Handler only     |
| Queue            | Early / simple      | Redis required            | None (request-scoped)          |
| Storage          | Local (adapters)    | Local or R2               | In-memory (ZIP only)           |
| Vocal detection  | silero-vad + demucs | Same, tuned               | Gemini multimodal              |
| STT / language   | faster-whisper      | Same + modes              | Gemini                         |
| Explicit words   | Local wordlists     | Same two-tier lists       | Gemini judgment                |
| Progress UX      | Poll every 2s       | Poll every 2s             | NDJSON stream                  |
| Multi-user       | Limited             | Horizontal workers        | Bounded by API + Gemini quotas |
| GPU / heavy deps | Yes (Python ML)     | Yes                       | No                             |
| External AI cost | $0 (local)          | $0 (local)                | Gemini usage                   |
| Ops complexity   | Medium              | High (Redis, workers, R2) | Low                            |

---

## Evolution Rationale

1. **v1** — Prove the product: local ML, adapter pattern, job model, real-time UI.
2. **v2** — Productionize: durable queue, multiple workers, cloud storage, analysis modes, clearer pipeline.
3. **v3** — Simplify for speed of delivery and ops: one deployable unit, Gemini for multimodal understanding, streaming results without Redis or Python workers.

Shared product invariants across versions:

- Input: ZIP of WAV tracks
- Outputs: vocal vs instrumental, language (when vocal), explicit flag + words
- Live feedback while processing
- Dark / light theme

---

_Document generated from TrackPulse v1, v2, and v3 source trees and READMEs._
