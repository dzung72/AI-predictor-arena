# SCOPE.md

## Project Timeline

**Start Date:** July 13, 2026  
**Target Ship Date:** August 23, 2026

---

# Product Goal

A web service where five frontier AI models (Claude, OpenAI, DeepSeek, TBD) independently predict Premier League matches.

Each prediction is permanently recorded in the database before kickoff and cannot be modified afterward.

After the match finishes, the system automatically imports the official result and updates a leaderboard showing which AI model has the highest prediction accuracy.

---

# In Scope (v1)

## 1. League Coverage

- Premier League only

---

## 2. AI Prediction System

Five AI models predict every match.

Each prediction contains:

- Full-time score (90 minutes)
- Win / Draw / Lose prediction
- Confidence rate (%)

---

## 3. AI Model Execution

- Call all five models in parallel using async execution
- Handle individual model failures
- If one model times out, the remaining models still complete and save their predictions

---

## 4. Prediction Integrity

- Every prediction is logged before kickoff
- Predictions are permanently stored
- Predictions cannot be modified after being recorded

---

## 5. Match Results

- Import official match results after the game finishes
- Automatically update evaluation data

---

## 6. AI Leaderboard

Rank AI models based on:

- Correct Home / Draw / Away predictions
- Prediction accuracy percentage

---

## 7. Public Deployment

- Deploy publicly on the Internet
- Service runs continuously without requiring a personal laptop

---

# Out of Scope (v1)

The following features are intentionally excluded:

- ❌ Other leagues
- ❌ Other betting markets
- ❌ User accounts and authentication
- ❌ Trying to make AI predictions more accurate
- ❌ Endless prompt engineering to squeeze out additional accuracy percentage
- ❌ Beautiful frontend/UI
- ❌ Microservices architecture
- ❌ Perfect data pipeline
- ❌ Anything built only "to try and learn"
- ❌ Public building on X / Threads / Facebook / Instagram / Reddit / LinkedIn
- ❌ Automated pipeline for sharing posts across social platforms

---

# Locked Decisions

## AI Provider

- Use 3–5 models through OpenRouter

---

## Testing Strategy

- During development and testing:
  - Use free models
  - Use equivalent models for comparison

---

## Data Source

Upcoming Premier League fixtures:

- football-data.org v4
- Free tier:
  - 10 requests/minute

---

## Technology Stack

- Python
- FastAPI / RESTAPI
- PostgreSQL
- Docker
- GitHub Actions

---

# Definition of Done

The sprint is complete when a stranger can:

## 1. Access the Application

- Open a public URL

---

## 2. View AI Rankings

See:

- Leaderboard of five AI models
- Prediction performance comparison

---

## 3. View Match Predictions

See upcoming Premier League matches with predictions from each AI model.

---

## 4. Verify Prediction Integrity

Understand that:

> Every prediction displayed on this website is recorded in the database before kickoff and cannot be modified.

---

## 5. Understand the Evaluation Process

Understand that:

> Five AI models independently make predictions. After the match finishes, the official result is imported and each model's prediction accuracy is updated.