# HNG Stage 1 — Personal API

A minimal REST API built with FastAPI and deployed on Ubuntu/Nginx.

## Run Locally

```bash
python3 -m venv venv
source venv/bin/activate
pip install fastapi uvicorn
uvicorn main:app --reload
```

## Endpoints

| Endpoint | Response |
|----------|----------|
| GET / | {"message": "API is running"} |
| GET /health | {"message": "healthy"} |
| GET /me | {"name": "...", "email": "...", "github": "..."} |

## Live URL

https://emmanuelawolu.duckdns.org
