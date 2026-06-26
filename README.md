# Multimodal RAG Assistant

A modern, responsive Retrieval-Augmented Generation (RAG) assistant that lets you query information from your documents.

## Features
*   **FastAPI Backend**: Lightweight, high-performance API serving the model.
*   **Vector Database**: Uses Qdrant for fast similarity search.
*   **LLM Inference**: Powered by Groq and Google Gemini embeddings.
*   **Premium UI**: A stunning Glassmorphism web interface with dark mode and micro-animations.

## Getting Started

### Prerequisites
Make sure you have Python 3.11+ installed. Set up your `.env` file with the required API keys:
```env
QDRANT_URL=your_qdrant_url
QDRANT_API_KEY=your_qdrant_api_key
GROQ_API_KEY=your_groq_api_key
GEMINI_API_KEY=your_gemini_api_key
```

### Installation

1. Install dependencies:
```bash
pip install -r requirements.txt
```

2. Run the application:
```bash
python main.py
```
Or using uvicorn directly:
```bash
uvicorn main:app --reload
```

3. Open your browser and navigate to `http://127.0.0.1:8000`

### Docker

You can also run this application using Docker:

```bash
docker build -t rag-assistant .
docker run -p 8000:8000 rag-assistant
```
