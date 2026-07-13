# SCOPE.md

**The contract. Frozen Jul 13, 2026. Ship Aug 23, 2026.**

Anything not on the IN list is out. Anything I want to add goes to `LATER.md`, not into this file.

---

## THE ONE SENTENCE

> Take the model I already built, put it behind an API, log its predictions **before** kickoff, publish **how wrong** it was, and put it on the internet by Aug 23.

This is a **software engineering** project. The model is the payload, not the point.

---

## IN SCOPE (v1)

- Premier League only
- Home / Draw / Away probabilities
- Predictions logged **before kickoff**, immutably, enforced at the database level
- Results ingested after matches finish
- Predictions scored against outcomes (Brier score, log loss, calibration bins)
- One public calibration page (plain HTML)
- Deployed to the public internet, running without my laptop open

## OUT OF SCOPE (v1) — resist these

- ❌ Other leagues
- ❌ Other markets (over/under, correct score, BTTS)
- ❌ User accounts, auth, rate limiting
- ❌ **ANY model improvements** ← most likely killer
- ❌ A pretty frontend
- ❌ Microservices
- ❌ A perfect data pipeline
- ❌ Anything I "just want to try"

---

## THE INVARIANT

`predictions.created_at < matches.kickoff_utc`

Enforced in the database, not in application code. An attempt to overwrite or backdate a prediction must **fail loudly**.

This is a correctness guarantee, not a feature. It is the thing I defend under questioning.

---

## DECISIONS MADE UP FRONT

| Decision | Answer |
|---|---|
| Model version frozen at | `v1.0` — Jul 14, 2026 |
| Data source (upcoming fixtures) | football-data.org v4, free tier (10 req/min) |
| Data source (historical results) | football-data.co.uk CSVs |
| Stack | Python, FastAPI, PostgreSQL, Docker, GitHub Actions |
| Host | `___` |
| Monthly hosting budget | `$___` |
| Deploy deadline (non-negotiable) | **Mon Aug 10, 2026** |
| Fallback if data pipeline overruns Jul 27 | Hardcode a CSV. Move on. |

---

## DEFINITION OF DONE

The sprint is finished when a stranger can:

1. Open a public URL,
2. See the calibration curve, the Brier score, and the worst misses,
3. Read this sentence and know it is true:

> *"Every prediction on this site was written to the database before kickoff and cannot be modified. Here is the calibration curve. Here is where the model is wrong."*

---

## SIGNED

Committed `___` (date). Not reopened until Aug 23.

*The model is frozen. I am a software engineer now.*