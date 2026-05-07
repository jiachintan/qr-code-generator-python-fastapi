# QR Code Generator
FastAPI dynamic QR code generator with editable short URLs, redirect tracking, and QR code image delivery.

Summary
A FastAPI-based QR code generator that creates short, tokenized redirect URLs and serves QR codes as PNG. Each scan is tracked, and the destination URL can be updated after creation. Soft-deleted links return 410 Gone.

Key Features
Dynamic QR codes backed by server-side redirect tokens
SHA-256 + nonce + Base62 token generation
302 temporary redirects for every scan
Scan analytics and daily breakdown
Editable target URL and expiration
QR code PNG generation via /api/qr/{token}/image

## Guided Track Setup

**Prerequisite:** Python 3.10 or higher

```bash
cd scaffold
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```
### Run and Verify

```bash
uvicorn app.main:app --reload
```
API docs available at http://localhost:8000/docs


### Run and Verify

```bash
uvicorn app.main:app --reload
```

Then run the verification tests from `PROMPT.md`.

## Challenges

- Build a simple frontend (input URL → display QR code image)
- Add rate limiting to the create endpoint
- Add expiration support with automatic 410 responses
