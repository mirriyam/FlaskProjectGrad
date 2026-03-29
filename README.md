# AI-Powered Question Generation System

A web-based educational platform that automatically generates exam questions from PDF textbooks using a Large Language Model (LLaMA 3.1).

---

## Features

- Upload PDF textbooks and extract text automatically
- Generate questions using LLaMA 3.1 via Ollama
- Supports Multiple Choice, True/False, and Short Answer question types
- Filter by question type and select specific page ranges
- Real-time progress tracking during generation
- Export questions in DOCX or TXT format
- Model performance evaluated using BLEU, ROUGE, and Cosine Similarity metrics

---

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | Python, Flask |
| Frontend | HTML, CSS, JavaScript |
| LLM | LLaMA 3.1 via Ollama |
| PDF Processing | pdfplumber (custom pipeline) |
| Database | SQLite |

---

## Project Structure

```
FlaskProjectGrad/
├── app.py                 # Main Flask application and API routes
├── pdf_processor.py       # Custom PDF text extraction pipeline
├── question_generator.py  # LLM-based question generation logic
├── text_splitter.py       # Text segmentation and chunking
├── db_manager.py          # Database management
├── static/                # CSS and JavaScript assets
└── templates/             # HTML templates
```

---

## Installation and Setup

### Prerequisites
- Python 3.9+
- Ollama installed and running
- LLaMA 3.1 model pulled via Ollama

### Steps

```bash
# Clone the repository
git clone https://github.com/mirriyam/FlaskProjectGrad.git
cd FlaskProjectGrad

# Install dependencies
pip install flask pdfplumber tabulate python-docx

# Pull the model
ollama pull llama3.1

# Run the application
python app.py
```

Open your browser and go to `http://localhost:5000`

---

## How It Works

1. Upload a PDF textbook through the web interface
2. Select the page range and question types
3. The system extracts and processes the text using a custom pdfplumber pipeline
4. The text is chunked and sent to LLaMA 3.1 for question generation
5. Download the generated questions as DOCX or TXT

---

## About

Developed as a graduation project at the University of Jordan, Computer Engineering Department.
