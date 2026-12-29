# ARAIA — Portfolio Diversification Under Macroeconomic Stress

A full-stack risk analytics platform that answers one question: **when correlations converge in a crisis, how much of your diversification is real — and what single reallocation would help most?**

Most portfolio tools measure diversification in calm markets. That is exactly when it looks best. ARAIA re-prices a portfolio inside a simulated macroeconomic stress scenario, finds the correlation cluster carrying the most concentrated risk, retrieves behavioural diversifiers with FAISS vector search, and proposes a bounded reallocation — then *measures* the resulting change in stressed drawdown rather than asserting it.

Every number in the API is computed deterministically. The language model is an explainability layer on top; it never calculates risk and never chooses allocations.

**Live app:** https://d25kw1rc4w7fmu.cloudfront.net/

---

## Table of contents

- [Architecture](#architecture)
- [How the analysis works](#how-the-analysis-works)
- [API](#api)
- [Running locally](#running-locally)
- [Configuration](#configuration)
- [Deployment](#deployment)
- [Project layout](#project-layout)

---

## Architecture

```
                React + Vite frontend
           (Landing / Login / Signup / Dashboard)
                          │  JSON over HTTPS
                          ▼
                   FastAPI (main.py)
      POST /api/portfolio      /api/auth/signup | login | me (JWT)
      GET  /api/health
                          │
     ┌──────────┬─────────┼───────────┬──────────────┐
     ▼          ▼         ▼           ▼              ▼
 data_service correlation stress    risk /        recommendation
 yfinance +   + clustering service  diversification (FAISS search)
 retries      (Ward/SciPy) (Cholesky) VaR, CVaR, ENB
                                                     │
                                                     ▼
                                     ai_service: RAG (FAISS + MiniLM)
                                     → Groq LLM, explanation only
```

## How the analysis works

1. **Data** — price history is pulled with yfinance (with retries) for every holding.
2. **Correlation & clustering** — the correlation matrix is grouped with Ward hierarchical clustering (SciPy) to find which holdings move together.
3. **Stress** — the portfolio is re-priced inside a simulated macroeconomic stress scenario using Cholesky-based correlated shocks.
4. **Risk & diversification** — VaR, CVaR and the effective number of bets (ENB) are computed for the portfolio before and after stress.
5. **Recommendation** — FAISS vector search retrieves behavioural diversifiers for the most concentrated cluster, and a bounded reallocation is proposed. The change in stressed drawdown is measured, not assumed.
6. **Explanation** — a RAG layer (FAISS + MiniLM embeddings → Groq LLM) explains the result in plain language. It never computes numbers.

## API

| Method | Path | Purpose |
|---|---|---|
| POST | `/api/portfolio` | Analyse a portfolio: stress test, risk metrics, recommendation |
| POST | `/api/auth/signup` | Create an account |
| POST | `/api/auth/login` | Sign in and receive a JWT |
| GET | `/api/auth/me` | Current user (JWT required) |
| GET | `/api/health` | Health check |

A sample input file is in `frontend/public/test_portfolio.csv`.

## Running locally

**Backend**

```bash
pip install -r requirements.txt
python main.py
```

**Frontend**

```bash
cd frontend
npm install
npm run dev
```

**Docker** — the multi-stage `Dockerfile` builds the React frontend and serves it with the FastAPI backend:

```bash
docker build -t araia .
docker run -p 8000:8000 --env-file .env araia
```

## Configuration

| Variable | Used for |
|---|---|
| `GROQ_API_KEY`, `GROQ_MODEL` | LLM explanations |
| `SECRET_KEY` | Signing JWTs |
| `USERS_DB_FILE` | Path of the local user store |
| `ALLOWED_ORIGINS` | CORS origins |
| `PORT` | Backend port |
| `VITE_API_URL` | Backend URL for the frontend |

## Deployment

The live app uses a split AWS setup: the React frontend on **S3 + CloudFront** and the FastAPI backend on **EC2**. Step-by-step instructions are in [AWS_DEPLOYMENT.md](AWS_DEPLOYMENT.md).

## Project layout

```
main.py              FastAPI app, routers, health check
api/                 Portfolio and auth routes
models/              Pydantic models
services/            data, correlation, clustering, stress, risk,
                     diversification, recommendation, RAG and AI services
frontend/            React + Vite app (Landing, Login, Signup, Dashboard)
Dockerfile           Multi-stage build (frontend + backend)
AWS_DEPLOYMENT.md    S3 + CloudFront + EC2 guide
```
