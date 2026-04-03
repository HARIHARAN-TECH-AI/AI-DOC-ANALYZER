# 🧠 AI-Powered Document Analysis API

> A production-ready REST API that extracts text from PDF, DOCX, and image files, then uses a large language model to deliver summaries, named entities, and sentiment analysis — all behind a secure API key.

---
## Overview

The **AI-Powered Document Analysis API** accepts documents as Base64-encoded strings and returns structured AI-generated insights including:

- A concise **summary** of the document
- **Named entities** (people, dates, organizations, monetary amounts)
- **Sentiment classification** (Positive / Negative / Neutral)

It is built with **FastAPI** and uses **Tesseract OCR** for text extraction from scanned PDFs and images, and the **OpenRouter API** (Mixtral-8x7B) for AI-driven analysis.

---

## Features

- **Multi-format support** — PDF, DOCX, PNG, JPG, JPEG
- **OCR capability** — Handles scanned documents and image-based PDFs
- **AI analysis** — Summarization, NER, and sentiment via Mixtral-8x7B
- **Input validation** — File type, extension, and payload validation
- **Secure** — All endpoints protected by an API key header

---

## Tech Stack

| Category | Technology |
|---|---|
| Language | Python 3.12 |
| Framework | FastAPI |
| Server | Uvicorn |
| OCR | Tesseract (via `pytesseract`) |
| PDF Processing | `pdf2image` + Poppler |
| DOCX Processing | `python-docx` |
| Image Processing | `Pillow` |
| AI Model | `mistralai/mixtral-8x7b-instruct` |
| AI Provider | OpenRouter API |
| Validation | Pydantic |
| Config | `python-dotenv` |

---

## Project Structure

```
AI-DOCUMENT-ANALYZER/
├── src/
│   ├── main.py              # FastAPI app entry point, route definitions
│   └── .env.example         # Environment variables (not committed to git)
├── requirements.txt
└── README.md
```

---

## Setup Instructions

### Prerequisites

- Python 3.12+
- `pip`
- `apt` (Ubuntu/Debian) or equivalent for system dependencies

---

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/AI-DOCUMENT-ANALYZER.git
cd AI-DOCUMENT-ANALYZER
```

### 2. Create and Activate a Virtual Environment

```bash
python3 -m venv venv
source venv/bin/activate        # Linux / macOS
# venv\Scripts\activate         # Windows
```

### 3. Install Python Dependencies

```bash
pip install fastapi uvicorn python-dotenv pytesseract pdf2image pillow python-docx requests pydantic
```

Or if you have a `requirements.txt`:

```bash
pip install -r requirements.txt
```

### 4. Install System Dependencies

Tesseract (OCR engine) and Poppler (PDF renderer) must be installed at the OS level:

```bash
sudo apt update
sudo apt install tesseract-ocr poppler-utils -y
```

Verify they are available:

```bash
tesseract --version
pdftoppm -v
```

### 5. Configure Environment Variables

Create a `.env` file inside the `src/` directory:

```
src/.env
```

```env
OPENROUTER_API_KEY=your_openrouter_api_key_here
API_KEY=your_custom_api_key_here
```

> **Note:** Never commit `.env` to version control. Add it to `.gitignore`.

---

## Environment Variables

| Variable | Description | Required |
|---|---|---|
| `OPENROUTER_API_KEY` | API key for the OpenRouter LLM service | Yes |
| `API_KEY` | Custom key used to authenticate requests to this API | Yes |

---

## Running the Application

```bash
cd AI-DOCUMENT-ANALYZER
venv/bin/uvicorn src.main:app --host 0.0.0.0 --port 5000 --reload
```

The API will be available at:

```
http://localhost:5000
```

Interactive documentation (Swagger UI) is available at:

```
http://localhost:5000/docs
```

---

## API Reference

### Health Check

```
GET /health
```

**Response:**

```json
{
  "status": "ok"
}
```

---

### Analyze Document(s)

```
POST /api/document-analyze
```

**Headers:**

| Header | Value |
|---|---|
| `Content-Type` | `application/json` |
| `x-api-key` | Your configured API key |

**Request Body:**

Send a JSON array of document objects:

```json

  {
    "fileName": "invoice.pdf",
    "fileType": "pdf",
    "fileBase64": "<base64_encoded_string>"
  }

```

| Field | Type | Description |
|---|---|---|
| `fileName` | string | Original file name including extension |
| `fileType` | string | One of: `pdf`, `docx`, `png`, `jpg`, `jpeg` |
| `fileBase64` | string | Base64-encoded content of the file |

**Response:**

```json
[
  {
    "fileName": "invoice.pdf",
    "summary": "This document is a commercial invoice from Acme Corp to Global Traders dated March 2025, totaling $12,400 for software licensing services.",
    "entities": {
      "names": ["John Smith", "Sarah Lee"],
      "dates": ["March 15, 2025", "April 1, 2025"],
      "organizations": ["Acme Corp", "Global Traders"],
      "amounts": ["$12,400", "$6,200"]
    },
    "sentiment": "Neutral"
  }
]
```

**Error Responses:**

| Status Code | Reason |
|---|---|
| `401 Unauthorized` | Missing or invalid `x-api-key` header |
| `400 Bad Request` | Invalid file type, extension mismatch, or malformed Base64 |
| `422 Unprocessable Entity` | Missing required fields in the request body |
| `500 Internal Server Error` | Extraction or AI analysis failure |

---

## How It Works

### Step 1 — Text Extraction

Depending on the `fileType`, the API uses a different extraction strategy:

| File Type | Method |
|---|---|
| **PDF** | Each page is rendered to an image using `pdf2image` (backed by Poppler), then Tesseract OCR reads the text. This supports both native-text and scanned PDFs. |
| **DOCX** | Paragraphs are read directly from the XML structure using `python-docx`. No OCR is needed. |
| **PNG / JPG / JPEG** | The image is decoded from Base64, loaded with Pillow, and passed directly to Tesseract for OCR. |

### Step 2 — AI Analysis

The extracted text is sent to the **OpenRouter API** using the `mistralai/mixtral-8x7b-instruct` model.

A structured prompt instructs the model to return a JSON object containing:

- **`summary`** — A 2–3 sentence overview of the document
- **`entities`** — Structured extraction of:
  - `names` — People or personal names
  - `dates` — Any date references in the document
  - `organizations` — Company or institution names
  - `amounts` — Monetary values or significant numerical figures
- **`sentiment`** — One of `Positive`, `Negative`, or `Neutral`

### Step 3 — Response Parsing and Validation

1. The raw model response is parsed using a regex to locate the JSON block.
2. Each entity field is validated to confirm it is a list of strings.
3. Sentiment is checked against the allowed values; defaults to `Neutral` if unexpected.
4. The cleaned and validated result is returned to the client.

---

## Error Handling

| Scenario | Behavior |
|---|---|
| Invalid API key | 401 response with error message |
| Unsupported file type | 400 response before any processing occurs |
| OCR produces empty text | Returns a response with empty entities and neutral sentiment |
| AI model returns malformed JSON | Regex fallback attempts to extract JSON; returns partial results if possible |
| OpenRouter API failure | 500 response with error detail |

---

## Security

- All API endpoints require a valid `x-api-key` header. Requests without it are rejected immediately.
- File type is validated against an allowlist (`pdf`, `docx`, `png`, `jpg`, `jpeg`).
- The file name extension is checked to match the declared `fileType`.
- No files are written to disk; all processing happens in memory.
- The `OPENROUTER_API_KEY` and `API_KEY` are loaded from environment variables and never exposed in responses.

---
