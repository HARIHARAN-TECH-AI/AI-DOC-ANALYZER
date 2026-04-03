# AI-Powered Document Analysis API

## Description

A FastAPI-based REST API that extracts and analyzes content from PDF, DOCX, and Image files. It uses **Tesseract OCR** for text extraction and **OpenRouter API (Mixtral-8x7B)** for AI-powered summarization, named entity recognition, and sentiment analysis.

---

## Tech Stack

- **Language/Framework:** Python 3.12 / FastAPI
- **Server:** Uvicorn
- **Key Libraries:**
  - `pytesseract` — OCR for images and scanned PDFs
  - `pdf2image` — Convert PDF pages to images
  - `python-docx` — Extract text from DOCX files
  - `Pillow` — Image processing
  - `pydantic` — Request/response validation
  - `python-dotenv` — Environment variable management
- **LLM/AI Model:** `mistralai/mixtral-8x7b-instruct` via **OpenRouter API**

---

## Setup Instructions

### 1. Clone the repository
bash
git clone <your-repo-url>
cd AI-DOCUMENT-ANALYZER
```

### 2. Create and activate virtual environment
bash
python3 -m venv venv
source venv/bin/activate

### 3. Install dependencies
```bash
pip install fastapi uvicorn python-dotenv pytesseract pdf2image pillow python-docx requests pydantic
```

### 4. Install system dependencies (Tesseract & Poppler)
```bash
sudo apt update
sudo apt install tesseract-ocr poppler-utils -y
```

### 5. Set environment variables
Create a `.env` file in the `src/` directory:
```env
OPENROUTER_API_KEY=your_openrouter_api_key_here
API_KEY=your_custom_api_key_here
```

### 6. Run the application
```bash
cd AI-DOCUMENT-ANALYZER
venv/bin/uvicorn src.main:app --host 0.0.0.0 --port 5000
```

---

## API Endpoints

### Health Check
```
GET /health
```
Returns API status.

### Analyze Document
```
POST /api/document-analyze
Header: x-api-key: <your_api_key>
```
```json
{
  "fileName": "document.pdf",
  "fileType": "pdf",
  "fileBase64": "<base64_encoded_string>"
}




Accepts a list of document objects and returns results for all.

---

## Approach

### Data Extraction Strategy

#### 1. Text Extraction (by file type)

- **PDF** — Each page is converted to an image using `pdf2image`, then OCR is applied via `pytesseract` to extract text. This handles both native and scanned PDFs.

- **DOCX** — Paragraphs are read directly using `python-docx` without needing OCR.

- **Images (PNG/JPG/JPEG)** — `pytesseract` performs OCR directly on the image to extract text.

---

#### 2. AI Analysis via OpenRouter (Mixtral-8x7B)

Once text is extracted, it is sent to the OpenRouter API with a structured prompt that asks the model to return:

- **Summary** — A concise 2–3 sentence overview of the document content.

- **Named Entities** — Extracted structured data including:
  - `names` — People mentioned in the document  
  - `dates` — Date references  
  - `organizations` — Company or institution names  
  - `amounts` — Monetary or numerical values  

- **Sentiment** — Overall tone classified as `Positive`, `Negative`, or `Neutral`.

---

#### 3. Response Validation

- The model response is parsed as JSON using regex matching.  
- Entities are validated to ensure all required fields exist and are properly typed.  
- Sentiment is checked against allowed values and defaults to `Neutral` if unexpected.  

---

#### 4. Security

- All endpoints are protected with an `x-api-key` header check.  
- File type and filename extension are validated before processing.  