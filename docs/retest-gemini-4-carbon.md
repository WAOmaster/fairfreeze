# Retest: Case Agent and drafting on Gemini 4 Carbon

Google retires `gemini-4-argon` on 15 Dec 2026 and redirects it to `gemini-4-carbon` (same price and API, but Carbon can think longer and answer slower on hard prompts). This branch names Carbon directly, gives the REASON tier 180 s before falling back (was 100 s), and sets thinking to medium for the Case Agent and low for drafting.

## Before you deploy
1. In Cloud Run, check the service's env vars. If `GEMINI_REASON_MODELS` is set, it overrides the code default: change `gemini-4-argon` to `gemini-4-carbon` there too, or remove it.
2. Check that `gemini-4-carbon` is offered on Vertex AI in the service's `GOOGLE_CLOUD_LOCATION`. Google's notice was for the Gemini API and AI Studio. If Carbon isn't there, every case falls back to `gemini-3.8-flash` without an error.
3. Run locally first: `GEMINI_API_KEY=... uvicorn main:app`, then the steps below against `localhost:8080`.

## What to run
Use the three sample cases (an inbound mule case, an outbound scam case, and the Thai case for the non-English memo). For each: review the evidence, press Investigate and draft, and record the following.

| Check | Pass |
|---|---|
| Model that answered (the `model` field in the drafts, and the logs) | `gemini-4-carbon`, not the flash fallback |
| Case Agent time, press to result | Under 180 s; note the time for each case |
| Tool calls | At least 4, at most 12; includes the request check and country rules |
| Assessment | Cites rule ids, recommends rather than decides, no em-dashes |
| Drafts (memo and letter) | Valid JSON, numbers match the engine's facts, memo in the right language |
| Tipping-off rule | Mule case has an empty customer letter |
| Logs | No `agent gemini-4-carbon failed` or `no structured result` lines |

## If it is too slow
- Set `GEMINI_AGENT_THINKING=low` and rerun.
- Or set `GEMINI_REASON_MODELS=gemini-4-neon,gemini-3.8-flash` (faster and cheaper per Google, $3 / $15 per 1M tokens).
- Cloud Run runs the agent as a background task after the request returns. If CPU is only allocated during requests, a longer run can stall; check that the service has CPU always allocated.
