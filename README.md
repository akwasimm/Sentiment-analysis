 # AI Sentiments Analysis System 

A full-stack AI-driven sentiment-analysis system. It includes a FastAPI backend, a Streamlit frontend, and PostgreSQL persistence (Neon-compatible). This README is a polished, accurate guide for running, configuring, and publishing the project.

---

## Quick summary
- Backend: FastAPI with endpoints: `/api/register`, `/api/login`, `/api/analyze` ([backend/main.py](backend/main.py)).
- Frontend: Streamlit dashboard and auth UI ([frontend/app.py](frontend/app.py), [frontend/auth_system.py](frontend/auth_system.py)).
- DB: PostgreSQL (Neon) used for users, logs and history.
- NLP: `vaderSentiment` (VADER) and `textblob` with heuristic aspect/emotion/sarcasm extraction.

## Repository layout
- [backend](backend): FastAPI app, `nlp_engine.py`, `database.py`, `requirements.txt`.
- [frontend](frontend): Streamlit UI modules and `assets/`.
- `Dockerfile`: builds an image that runs the FastAPI backend.

---

## Prerequisites
- Python 3.9+
- pip
- (Optional) Docker
- A PostgreSQL database (Neon or any hosted Postgres). Ensure you have a connection URL.

---

## Secrets & configuration

- The backend and frontend expect a PostgreSQL connection string. Examples in code reference `DB_URL` in [backend/database.py](backend/database.py) and [backend/main.py](backend/main.py).
- Create `frontend/.streamlit/secrets.toml` with:

```toml
DB_URL = "postgresql://<user>:<password>@<host>/<db>"
SENDER_EMAIL = "youremail@example.com"
APP_PASSWORD = "your_smtp_app_password"
```
---

## Local development — setup

1. Create and activate a virtual environment (Windows PowerShell):

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

2. Install dependencies:

```powershell
pip install -r backend/requirements.txt
```

3. Add secrets file `frontend/.streamlit/secrets.toml` as shown above.

4. Initialize DB (optional): the backend and frontend contain `init_db()` helpers that create tables on first run. You can also call `backend/database.py`'s `init_db()` manually:

```powershell
python -c "from backend.database import init_db; init_db()"
```

---

## Run the services

Run the backend (from repository root):

```powershell
cd backend
uvicorn main:app --reload --host 0.0.0.0 --port 7860
```

API base: `http://localhost:7860`

Run the frontend (from repository root):

```powershell
cd frontend
streamlit run app.py --server.port 8501
```

Frontend base: `http://localhost:8501`

Notes:
- The backend endpoints are implemented in [backend/main.py](backend/main.py).
- The frontend uses `st.secrets` to read `DB_URL`, `SENDER_EMAIL`, and `APP_PASSWORD`.

---

## API (examples)

- POST `/api/analyze` — JSON body: `{ "text": "...", "username": "optional" }`
  - Returns `sentiment`, `score`, `emotion`, `aspects`, `sarcasm`, and `latency`.

- POST `/api/register` — register a new user (see [backend/main.py](backend/main.py)).
- POST `/api/login` — login endpoint.

---

## Docker

Build image:

```bash
docker build -t neuro-sentiment-app .
```

Run container (expose backend port 7860; pass DB_URL via env):

```bash
docker run -p 7860:7860 -e DB_URL="postgresql://..." neuro-sentiment-app
```

Notes:
- The `Dockerfile` runs `uvicorn backend.main:app` (serves backend). To containerize the Streamlit frontend you can add a separate image or modify the Dockerfile.
- I can add a `docker-compose.yml` to run backend + frontend + Postgres locally if you want.

---

## What I fixed / improved in this README
- Rewrote the document for clear sections and consistent Markdown headings.
- Added explicit `secrets.toml` template and an init DB example command.
- Clarified which directory to run commands from and which ports are used.
- Removed duplicated and inconsistent content and combined feature list and tech stack into concise sections.

---

## Quick commands

```bash
# Install
pip install -r backend/requirements.txt

# Run backend
cd backend && uvicorn main:app --reload --port 7860

# Run frontend
cd frontend && streamlit run app.py --server.port 8501

# Build Docker image
docker build -t neuro-sentiment-app .
```

---

## Publishing to GitHub

```bash
git add .
git commit -m "chore: polished README"
git push
```

If you need the initial remote setup, I can add the exact commands.

---

If you'd like, I can now:
- add `frontend/.streamlit/secrets.toml` (template), or
- create `docker-compose.yml` to run frontend + backend + Postgres locally.

Tell me which of those you'd like me to add and I'll create them.
