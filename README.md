# DevOps CI Lab

Minimal Flask REST API for practicing automated quality checks before CI/CD.
Use Python 3.10 or later.

## Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements-dev.txt
```

Install only `requirements.txt` if development tools are not needed.
Direct dependencies are pinned; transitive dependencies are not locked.

## Run locally

```bash
python -m flask --app app run
```

| Method | Endpoint | Status | JSON |
| --- | --- | --- | --- |
| GET | `/` | 200 | `{"message":"Hello DevOps"}` |
| GET | `/health` | 200 | `{"status":"ok"}` |
| GET | `/version` | 200 | `{"version":"1.0.0"}` |
| GET | `/unknown` | 404 | Flask default error response |

## Quality checks

```bash
python -m pytest -v
python -m ruff check .
```

The tests use Flask's test client, so no running HTTP server is required.
