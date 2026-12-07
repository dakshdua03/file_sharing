# Secure File Sharing MVP (Slice 6)

FastAPI + SQLite + Web Dashboard implementation covering:
- **AES-256-GCM** file encryption with tamper detection (`crypto.py`)
- **RSA-2048 (OAEP)** user keypairs and envelope key wrapping (`crypto.py`)
- **Time-restricted access** (`expires_at`) and **immediate revocation** (`POST /revoke`)
- **IPFS CID addressing** (`ipfs.py`, local CID cache + optional `PINATA_JWT` remote pinning)
- **SHA-256 hash-chained audit log** (`db.py`, `/audit/logs`, `/audit/verify`)
- **Single-page Web Dashboard** (`templates/index.html`)

## Setup & Run

From the **project root** (`/home/dakshdua/UOH/Project`):

```bash
.venv/bin/python -m uvicorn --app-dir mvp main:app --reload --port 8000
```

Or if your terminal is already inside `mvp/`:

```bash
../.venv/bin/python -m uvicorn main:app --reload --port 8000
```

Open in your browser:
- Web Dashboard: `http://127.0.0.1:8000/`
- Swagger API Docs: `http://127.0.0.1:8000/docs`

## Run Tests

Offline crypto tests:
```bash
../.venv/bin/python test_slice2.py
../.venv/bin/python test_slice3.py
```

Live API tests (in a second terminal while `uvicorn` is running):
```bash
python3 demo_runner.py
python3 test_slice4.py
python3 test_slice5.py
```

See the root [README.md](../README.md) for the full architecture, command reference, and verified audit chain logs.
