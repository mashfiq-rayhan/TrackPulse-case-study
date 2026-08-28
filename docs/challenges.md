# TrackPulse — Challenges

This document is the **problem log** for TrackPulse v1, v2, and v3. Architecture is in [`architecture.md`](./architecture.md); why a given fix was chosen is in [`engineering-decisions.md`](./engineering-decisions.md).

The product looks simple (vocal / language / explicit). The difficulty is that **music is a hostile input** for speech tools, **batches are long-running**, and the stated v2 bar was *“100% correct for every track”* (`goal.md`) — a bar no shipped version actually hits.

---

## Domain challenges (all versions)

These do not belong to one stack. Every version fights them; only the failure mode changes.

### C1. “Vocal” is not “has lyrics Whisper can type”

Speech VAD and ASR are trained on **talk**. Catalogs contain:

- sung vowels with vibrato and reverb
- rap over dense 808s
- vocal chops, pitched ad-libs, vocoders
- spoken-word beds under pads
- crowd noise, FX, and “ah / oh” hooks with no words

A track can be **vocal with an empty transcript** (unsupported language, wordless singing) or **instrumental with a hallucinated transcript** (Whisper invents speech on rain, vinyl crackle, or pads).

**v1 response:** silero-vad (first 60s) × Whisper cross-check matrix.  
**v2 response:** full-track VAD + demucs windows when VAD is negative.  
**v3 response:** Gemini hears the mix as audio, not as “speech vs not.”

None of these is 100%. InfoCards in every version warn that classification can be wrong.

---

### C2. Language ID on singing is weakly supervised

Whisper language detection is calibrated on **speech**. Sung Hindi, Punjabi, Yoruba, and African regional languages are called out in v1/v2 cautions as misclassification risks. Language is only shown when confidence exceeds **50%** (v1/v2 README).

v3 still returns ISO 639-1 from Gemini and **drops language if `vocal` is false**, but the UI no longer has a confidence gate — a different error (confidently wrong code).

---

### C3. Explicit content is not a solved NLP problem

Three stacked failures:

1. **ASR must hear the word** (singing, slang, non-English, bleeps, ad-libs).
2. **Matching must not Scunthorpe** (`ass` in `class`, `cock` in `cockpit`, `Scunthorpe`).
3. **Policy is cultural** — “explicit” includes slurs, sex, and graphic violence in v3’s prompt, but v1/v2 lists are English-centric.

v1/v2 InfoCards state it plainly: *explicit detection relies on speech-to-text; non-English explicit content may not be detected.*  
v3 claims multilingual flagging, at the cost of **non-deterministic** hits and no golden list.

---

### C4. Batches vs HTTP

A 15-track ZIP is minutes (v1/v2 Deep: **120+ min** in the performance table). Browser uploads, serverless timeouts, and “is it frozen?” UX are first-class problems, not polish.

Shared mitigations: in-memory ZIP extract, progressive TrackCards, elapsed timers, per-track error isolation (one bad WAV must not kill the job).

---

### C5. Input is messier than the contract

The contract is “ZIP of WAV.” Reality:

- MacOS `__MACOSX` junk (explicitly filtered in v3; implied in v1/v2 extract)
- nested folders (`filename.split("/").pop()`)
- MP3/FLAC silently ignored — users think the app is broken
- v2 README mentions RAR/folders; extractors still expect ZIP
- 500MB+ archives (v1/v2 caution) blow RAM because the ZIP is never streamed to disk

---

## TrackPulse v1 — local ML, first production shape

v1 had to prove the product **without paid APIs** and without blocking the API process on Whisper.

### V1-1. Whisper hallucinations on non-speech

**Symptom.** Ocean, beds, and FX transcribe as “thank you thank you…” or invented lyrics → false **vocal** and false **explicit**.

**Mitigation.** Discard transcripts with **> 60% bigram repetition** before the VAD × Whisper matrix. Cross-check: VAD silent + Whisper empty → instrumental.

**Residual.** Non-repetitive hallucinations still look like real lyrics. First-60s VAD never sees a vocal that starts later.

---

### V1-2. silero-vad misses singing and processed voice

**Symptom.** Clear vocal track labeled instrumental because VAD’s speech prior does not fire on melody or chops.

**Mitigation.** If VAD is silent but Whisper has text, **trust Whisper** (“may be singing VAD missed”).

**Residual.** Wordless or non-English singing can be empty on both sides → false instrumental. This is the main reason v2 added demucs.

---

### V1-3. PyTorch / CTranslate2 vs asyncio

**Symptom.** Parallel Whisper in the event loop deadlocks or OOMs.

**Mitigation.** `MAX_CONCURRENT_TRACKS = 3`; VAD may overlap; **Whisper sequential**; CPU work in thread pools so poll/health still answer.

**Residual.** One worker’s throughput is capped. Scale-out is “run more `worker.py` processes,” which multiplies RAM (model weights × N).

---

### V1-4. Fast vs Deep is a product trap

**Symptom.** Deep (`large-v3`) is the accuracy story (~95%+) and also **~10–20 min/track**, **~120+ min for 15 tracks**. Users pick Deep, then assume the app hung.

**Mitigation.** Mode toggle *before* upload; performance table; caution *“avoid Deep, it takes long time.”*

**Residual.** No cancel-in-worker UX beyond leaving the results page (job still runs until TTL). No ETA, only elapsed time.

---

### V1-5. English lexicon vs the actual catalog

**Symptom.** African / regional languages misclassified; non-English profanity invisible.

**Mitigation.** Document it. Two-tier lists (`ALWAYS_EXPLICIT` vs 2+ `CONTEXT_SENSITIVE`) to cut English false positives.

**Residual.** Substring matching still Scunthorpes until v2 tests exist. No phoneme or translation path.

---

### V1-6. Four-vendor local DX and prod topology

**Symptom.** Dev needs Redis + API + worker + Next (four terminals). Prod is Vercel + Railway API + Railway workers + Upstash + R2. CORS, `NEXT_PUBLIC_API_URL`, stuck jobs in Redis.

**Mitigation.** Adapters (`STORAGE_ADAPTER`, `QUEUE_ADAPTER`); `JOB_TTL` 1h; `/api/health`; in-memory queue for tests.

**Residual.** “Is Redis empty?” is an ops ritual (`FLUSHALL` in v2 docs). API and workers can drift if one is restarted without the other.

---

### V1-7. Polling is simple and slightly wrong

**Symptom.** Up to ~2s lag; wasted Redis reads; no push if a track finishes in 200ms.

**Mitigation.** Immediate first fetch + 2s interval; stop on `completed|failed` or unmount.

**Residual.** Shareable `/results/[jobId]` dies after TTL with no explanation beyond a fetch error. No reconnect story distinct from “poll harder.”

---

### V1-8. ZIP in RAM, WAVs on disk

**Symptom.** Extract is fast and never writes the archive, but every WAV is then stored (local or R2) for the worker. Large catalogs: upload time + storage + worker download.

**Mitigation.** R2 chosen for **no egress fees**. API does not run ML.

**Residual.** Worker still needs a round trip to object storage. Nothing in v1 streams WAV bytes from the upload request into inference.

---

## TrackPulse v2 — chasing “100% correct”

v2 keeps the v1 topology and **adds weight** where v1 was wrong. New challenges are mostly *accuracy infrastructure* and *heavier workers*.

### V2-1. The 100% goal is not an engineering target

**Symptom.** `goal.md` demands perfect vocal / explicit / language on every track. Real models disagree with each other.

**Mitigation.** Do not pretend: `needs_review` + `review_reasons` + per-signal confidences (`vocal_confidence`, `language_confidence`, `explicit_confidence`). Amber Review badge on TrackCard.

**Residual.** There is no human review *queue* — only a flag. Operators still have to listen. The goal remains unmet by construction.

---

### V2-2. demucs is correct and expensive

**Symptom.** VAD-negative vocals (chops, processed voice) need source separation. Full-track demucs is slower than Whisper Fast.

**Mitigation.** Run demucs **only if silero finds nothing**. Sample **6 × 10s windows**, **early-stop** on vocal energy > 0.005.

**New failures.**

- A 3s vocal tag outside the six windows → still instrumental.
- Worker image now includes demucs (RAM, install time, Windows/Linux path pain — venv in the dump is huge).
- Average job time stays close to v1 **only** when most tracks are obviously speech; instrumental-heavy ZIPs get much slower.

---

### V2-3. Full-track VAD vs first 60s

**Symptom.** v1 missed late vocals.

**Mitigation.** silero on the **whole file** (~5s).

**New cost.** 5s × N tracks before any Whisper. Still not a substitute for demucs on non-speech-like voice.

---

### V2-4. Steady mode is a compromise that needs explaining

**Symptom.** Two modes trained users that Fast = junk and Deep = truth.

**Mitigation.** Insert Steady (`small`, ~90–93%, 1–2 min/track). Keep discouraging Deep in copy.

**Residual.** Three models may all need to be loadable. Switching sizes per job is a cold-start hit. Users still pick Deep for “serious” catalogs.

---

### V2-5. Schema drift vs v1 UI

**Symptom.** Extra fields (`needs_review`, split confidences) must not break old cards.

**Mitigation.** Additive JSON; TrackCard only *uses* the new fields when present.

**Residual.** v3 **drops** the extra fields — review UX does not survive the rewrite.

---

### V2-6. Evaluating music models without leaking audio

**Symptom.** You cannot unit-test “is this vocal?” with strings. You also cannot commit a label catalog of licensed tracks casually.

**Mitigation.** `node/tests/golden/ground_truth.json` + `eval_accuracy.py`. Fixtures live beside the JSON; `_` keys are examples only. Scunthorpe regression is a **named** fixture.

**Residual.** Eval is slow (real Whisper/demucs). Golden set size is the real accuracy claim; the README percentages (85–95%) are not wired to this file in the dump. Empty fixtures mean the harness exists more as intent than as CI.

---

### V2-7. Redis is no longer optional

**Symptom.** v1 advertised a memory queue for tests. v2 README treats Redis as required. Stuck jobs after crashes.

**Mitigation.** Document `docker exec … FLUSHALL`. `JOB_TTL`. Separate worker process so a bad model run does not kill upload.

**Residual.** Multi-worker FIFO is fair but not preemptive — a Deep job blocks Fast jobs behind it unless more workers exist. No priority queue.

---

### V2-8. Copy vs implementation gaps

**Symptom.** README says ZIP, RAR, or folder; UI `accept=".zip"` and rejects non-zip in `UploadZone`. Explicit result JSON in the README omits `needs_review` even though `api.ts` has it.

**Residual.** Support burden: users try RAR because the README said so. Case-study honesty requires treating README as **intent**, frontend as **contract**.

---

## TrackPulse v3 — fewer moving parts, new failure classes

v3 deletes Python, Redis, R2, and modes. Challenges shift from **ops/ML plumbing** to **API, privacy, and durability**.

### V3-1. The job is the HTTP request

**Symptom.** No `jobId`, no Redis, no refresh. Close the tab or a proxy timeout and the work is gone.

**Mitigation.** NDJSON so the UI still feels live; `AbortController` on reset; per-track errors do not abort the stream.

**Residual.** Not bookmarkable. Not multi-user in the v2 sense. `maxDuration = 300` — a 10+ track batch (InfoCards: “may take a few minutes”) can **die at 5 minutes** on serverless hosts even if Gemini is fine.

---

### V3-2. Sequential Gemini vs quota

**Symptom.** Parallel calls would finish faster and 429 more. Audio-in-base64 is large.

**Mitigation.** `for` loop, one track at a time; **one retry** on 429/500/503 with 2s sleep; clamp/validate JSON fields; track-level `error` status.

**Residual.** No retry budget beyond 2 attempts. No exponential backoff. No token/cost cap in code. A 20-track ZIP is 20 billed multimodal calls, fully serial — wall clock ≈ sum of Gemini latencies, bounded by `maxDuration`.

---

### V3-3. Prompt JSON is not a schema

**Symptom.** Models drift: missing keys, `language: "English"` instead of `"en"`, `vocal: "yes"`.

**Mitigation.** `responseMimeType: application/json`; runtime typeof checks; language kept only if `vocal === true`; confidence clamped to `[0, 1]`.

**Residual.** No Zod parse in `gemini.ts`. Invalid JSON after a “successful” call becomes a thrown parse error → track `error`. Explicit `words_found` can be creative spelling that never matches a policy list.

---

### V3-4. Privacy and residency

**Symptom.** v1/v2 selling point was **100% local, no paid APIs**. v3 sends every WAV to Google.

**Mitigation.** Key is server-side (`GEMINI_API_KEY`); audio is not written to R2; nothing is stored after the response.

**Residual.** Unacceptable for some catalogs (unreleased music, client NDAs). No “offline mode” toggle. This is the largest product reversal in the three versions.

---

### V3-5. Accuracy is now untestable in-repo

**Symptom.** Golden fixtures and Scunthorpe tests do not apply to an LLM judge. v3 InfoCards: *AI-powered and may occasionally misclassify* — weaker than v2’s numeric table.

**Mitigation.** None in-tree. Stream continues on per-track failure so a flaky call does not waste the rest of the ZIP.

**Residual.** Regressions are anecdotal. `needs_review` was removed, so uncertain tracks look as final as certain ones (single `confidence` only).

---

### V3-6. Memory without object storage

**Symptom.** Whole ZIP as `arrayBuffer`, each WAV as `Buffer` then **base64** (≈33% larger) in the Gemini payload. Peak RAM ≈ ZIP + current WAV + base64.

**Mitigation.** Never persist; GC after each track in principle (loop scoped).

**Residual.** A few long 24-bit WAVs can still OOM a serverless instance. No chunking / downsampling before send. No duration or sample-rate guard.

---

### V3-7. Lost v2 product affordances

**Symptom.** No Fast/Steady/Deep (cannot trade money/latency). No Review badge. No job URL to paste to a colleague. No worker scale-out when Gemini is slow.

**Mitigation.** Simpler UX; Footer and single-page flow; multilingual explicit via the model.

**Residual.** Power users from v2 cannot express “I will wait 2 hours for 95%.” Everyone gets Flash, including when Flash is wrong.

---

### V3-8. Platform timeout vs music length

**Symptom.** `maxDuration = 300` is a Next.js/host hint, not a Gemini SLA. A single long track can consume most of the budget; later tracks error or the stream is cut.

**Mitigation.** Sequential processing at least yields **partial** NDJSON (`start` + some `result`s) if the client is still connected.

**Residual.** No checkpoint. Retrying the ZIP re-bills tracks that already succeeded.

---

## Challenge migration matrix

| Challenge | v1 | v2 | v3 |
|-----------|----|----|----|
| Hallucinated speech | Bigram filter + VAD matrix | Same + demucs on VAD-negative | Gemini audio understanding; new hallucination class (wrong JSON / invented words) |
| Missed singing / chops | Trust Whisper if text | demucs 6-window fallback | Prompt (“singing, rapping, chanting”) |
| Late vocals | **Miss** (first 60s VAD) | Full-track VAD | Full clip in one call |
| Non-English explicit | Documented gap | Same + golden English tests | Prompted multilingual; untested |
| Scunthorpe | Inherent in substring lists | Named golden regression | Not guarded |
| “100% correct” | Implicit | Explicit goal + `needs_review` | Abandoned; caution copy only |
| Long jobs | Redis + poll + TTL | Same; Deep even longer | 300s request cap; no durable job |
| Multi-user fairness | FIFO workers | Same; Deep can convoy | Shared Gemini quota |
| DX / ops | 4 processes, 4 vendors | Redis required, heavier image | `npm run dev` + API key |
| Cost | Worker RAM/CPU | Higher (demucs) | Per-track API bill |
| Privacy | Audio on worker | Same | Audio to Google |
| Eval | Informal | Golden JSON + eval script | None |
| Input formats | WAV-in-ZIP only | README overclaims RAR/folder | WAV-in-ZIP only, `__MACOSX` skip |
| UI honesty | Performance table + Deep warning | Same + Review badge | Shorter caution; no table |

---

## What actually hurt (priority, looking back)

1. **Wrong instrumental on processed vocals** — v1’s core ML miss; v2’s reason to exist; v3’s bet that a multimodal LLM generalizes.
2. **Deep mode as a foot-gun** — socialized in InfoCards because the architecture allowed users to request a 2-hour job in one click.
3. **Explicit = English string match** — catalog reality was multilingual; v3 fixed coverage and lost determinism.
4. **Durable async vs serverless** — v1/v2 paid Redis to outlive HTTP; v3 walked back into timeout physics (`maxDuration`).
5. **Un-evaluable quality** — v2 started a golden set; v3 shipped without it, so “better” is not measurable in-repo.

---

## Challenges that are still open

Regardless of version:

- No first-class **human listen queue** (v2 only badges).
- No **partial retry** (re-run failed filenames only).
- No **streaming decode** of ZIP (RAM bound).
- No **MP3/FLAC** path (silent ignore is a support bug).
- No **shared result link** that outlives a process without Redis (v3) or TTL (v1/v2).
- No published **confusion matrix** against a frozen fixture set large enough to justify the 85–95% marketing numbers.

A later version that wants to close these would need v2’s eval + review flags, v3’s deploy simplicity, and v1’s adapter boundary so private catalogs can stay off-cloud.

---

*Grounded in v1/v2/v3 READMEs and InfoCards, v2 `goal.md` and `ground_truth.json`, v1/v2 `api.ts`, v3 `route.ts` / `gemini.ts` / `useAnalysis.ts`.*
