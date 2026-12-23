# repo-01

A small Flask web service that provides JSON responses.

## Run locally

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

The application listens on `http://localhost:8000`. The `/health` endpoint
returns `{"status":"ok"}`.

## Run with Docker

```bash
docker build -t repo-01 .
docker run --rm -p 8000:8000 repo-01
```
