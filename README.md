# AI Document Processor

Upload an invoice PDF and get the important data back as clean JSON or CSV: invoice number, dates, vendor, customer, currency, subtotal, tax, total and every line item.

![Screenshot](docs/screenshot.png)

## Features

- **AI extraction:** an LLM (Gemini or OpenAI) reads any invoice layout and returns structured data
- **Offline fallback:** a rule-based extractor works with no API key, and takes over automatically if the AI call fails
- **Validation:** checks that line items add up to the subtotal and shows a warning if they don't
- **Web interface:** drag-and-drop upload, results table, download as JSON or CSV
- **REST API:** `POST /api/extract`, with interactive docs at `/docs`
- **Production basics:** file type and size checks, clear error messages, Docker image, automated tests

## Tech stack

Python · FastAPI · pdfplumber · OpenAI-compatible LLM API (Gemini / OpenAI) · Pydantic · Docker · Pytest

## How it works

```
PDF upload ──► pdfplumber (text) ──► LLM_API_KEY set? ──yes──► LLM returns JSON ──┐
                                            │                                    ├──► validate ──► JSON / CSV / UI
                                            └──no / AI error──► regex rules ─────┘
```

## Run locally

```bash
git clone https://github.com/Ruba9099/ai-document-processor.git
cd ai-document-processor
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt

cp .env.example .env             # Windows: copy .env.example .env
# optional: put your Gemini or OpenAI key in .env for AI mode

uvicorn app.main:app --reload
```

Open http://localhost:8000 and upload one of the sample invoices from `samples/`.

## Run with Docker

```bash
docker build -t ai-document-processor .
docker run -p 8000:8000 --env-file .env ai-document-processor
```

## API

```bash
curl -F "file=@samples/invoice_textile.pdf" http://localhost:8000/api/extract
```

Example response:

```json
{
  "filename": "invoice_textile.pdf",
  "pages": 1,
  "method": "ai",
  "data": {
    "invoice_number": "INV-2026-0142",
    "invoice_date": "2026-11-28",
    "due_date": "2026-12-28",
    "vendor_name": "Al-Noor Textile Mills",
    "customer_name": "Crescent Garments Ltd",
    "currency": "PKR",
    "subtotal": 346000.0,
    "tax": 62280.0,
    "total_amount": 408280.0,
    "line_items": [
      { "description": "Cotton Yarn 30s", "quantity": 500, "unit_price": 420.0, "amount": 210000.0 }
    ]
  },
  "warnings": []
}
```

## Tests

```bash
pytest -q
```

## Project structure

```
app/
  main.py         FastAPI routes and upload checks
  extractor.py    PDF reading, AI extraction, rule-based fallback, validation
  schemas.py      Pydantic models for the response
  static/         Web interface
samples/          Sample invoice PDFs
scripts/          Script that generates the sample invoices
tests/            API and extraction tests
```

## Roadmap

- OCR for scanned PDFs and photos
- Batch upload and export to Excel
- Save results to MySQL and push to accounting software

## License

MIT
