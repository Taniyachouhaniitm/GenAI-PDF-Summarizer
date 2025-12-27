# GenAI PDF Summarizer

A **Generative AI-powered PDF Summarizer** that extracts text from PDFs, splits it into manageable chunks, and summarizes the content using **Google Gemini LLM**. The project exposes a **FastAPI** endpoint to make summarization fast, scalable, and production-ready.

---

## Features

- Upload any PDF and receive a concise summary
- Chunking with overlap to preserve context for LLM
- Uses **Gemini 1.5 Flash LLM** for high-quality summaries
- Modular architecture for scalability
- Can be extended to include Question-Answering and section-wise summaries

---

## Tech Stack

- **Backend:** Python, FastAPI
- **PDF Handling:** PyPDF2 (PdfReader)
- **LLM / GenAI:** Google Gemini API
- **Text Splitting:** LangChain RecursiveCharacterTextSplitter
- **Environment Management:** python-dotenv
- **Server:** Uvicorn ASGI

---
