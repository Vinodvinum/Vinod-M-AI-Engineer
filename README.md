# AI-Assisted Material Inward Intelligence

A focused proof-of-concept exploring an electronics-manufacturing material-inward workflow: capture an incoming label, extract structured information, match it to internal material data, validate it against purchase-order context, and create a traceable digital material record.

> This is an independent PoC aligned with the publicly visible manufacturing material-inward / traceability problem space. It is not Mysoreminds' internal implementation and does not use customer data.

## Scope

Image upload -> preprocessing -> OCR -> field extraction -> normalization -> material matching -> PO validation -> confidence -> human review -> UID -> traceability record.

## Stack

- Streamlit: operator UI
- FastAPI: backend API
- OpenCV: image preprocessing
- Tesseract OCR adapter: image OCR when available
- Rule-based extraction + RapidFuzz: deterministic extraction/matching for PoC reliability
- SQLAlchemy: persistence layer
- SQLite by default; PostgreSQL-ready via `DATABASE_URL`

## Run locally

```bash
python -m venv .venv
# Windows PowerShell
.venv\\Scripts\\Activate.ps1
# macOS/Linux
# source .venv/bin/activate
pip install -r requirements.txt
```

Start the API:

```bash
uvicorn app.main:app --reload --port 8000
```

Start the UI in another terminal:

```bash
streamlit run app/ui/streamlit_app.py
```

## API

- `GET /health`
- `POST /demo/seed`
- `POST /inward/process`
- `GET /materials`
- `GET /purchase-orders`
- `GET /receipts`
- `GET /receipts/{uid}`

## Engineering principles

- AI/OCR produces candidate information; it does not silently override manufacturing master data.
- Business validation is deterministic and auditable.
- Low-confidence or ambiguous cases are routed to human review.
- Demo data is synthetic.
- No real ERP/MES, machine, PLC, or customer integration is claimed.
