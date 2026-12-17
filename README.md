# AI-Powered Logistics Assistant

Ask about logistics and shipment data in plain language — no SQL knowledge needed.

> **Status:** Project overview and architecture. The code is being prepared for this repository. This project is **not live** and is not claimed as a production deployment.

---

## Problem

Logistics and shipment information lives in structured data, but getting an answer usually means knowing the database schema and writing SQL. That slows down simple questions like “Where is this shipment?” or “Which deliveries are delayed?”

## What I Built

An assistant that lets users ask about logistics and shipment information in natural language. An LLM interprets the question, the matching records are retrieved from structured data with SQL, and the result is presented back as a readable answer.

## How It Works

```text
User question (plain language)
        │
        ▼
LLM understands intent
        │  interprets the question into a data request
        ▼
SQL retrieval
        │  matching logistics records are fetched
        ▼
Readable answer
           results presented in natural language
        │
        ▼
FastAPI service (containerized with Docker)
```

1. **Ask in plain language** — “Where is this shipment?” with no query syntax needed.
2. **LLM understands intent** — the question is interpreted into a structured data request.
3. **SQL retrieval** — matching logistics and shipment records are fetched from the data.
4. **Readable answer** — results are presented back in natural language.
5. **API & packaging** — FastAPI serves the assistant, and Docker packages it for consistent runs.

## Tech Stack

| Area | Tools |
|---|---|
| Language | Python |
| AI | LLMs, natural language, LLM workflows, prompt engineering |
| Data | SQL |
| API | FastAPI |
| Packaging | Docker |

## Repository Status

- ✅ Project overview and architecture documented here
- 🚧 Source code is being prepared and will be added to this repository
- ❌ Not live — there is no public deployment of this project yet

## Author

**Anil Polipalli** — AI Engineer | Generative AI, RAG & LLM Applications

- 🌐 Portfolio: https://anilkumarpolipalli24.github.io/portfolio/
- 💼 LinkedIn: https://www.linkedin.com/in/anil-polipalli-4b3701442/
- ✉️ Email: anilpolipalli02@gmail.com
