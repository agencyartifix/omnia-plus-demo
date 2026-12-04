# OMNIA+ Demo Interface

Interactive paper-demo UI for OMNIA+.

## Local

```bash
# frontend
cd frontend && npm ci && npm run dev

# backend (optional live mode)
python scripts/run_backend_server.py --host 127.0.0.1 --port 8000
```

## Vercel

Static demo build (`VITE_DEMO_MODE=static`). Root `vercel.json` builds `frontend/` and serves `/paper-demo`.

