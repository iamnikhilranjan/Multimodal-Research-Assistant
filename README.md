# 🔬 Multimodal RAG Research Assistant

## 🧠 What This Does

A production-grade multi-source RAG system that lets you
research and discuss content from 5 different source types
— all in one unified chat interface.

1. **Problem** — Researchers and analysts waste hours
   switching between PDFs, YouTube, GitHub, and papers
   trying to find and connect information manually
2. **Solution** — Single RAG assistant that ingests any
   source, embeds it into a vector store, and lets you
   ask questions across all sources simultaneously
3. **For** — GenAI / RAG Engineer / LLM Developer hiring
   managers looking for real multi-source RAG proof

---

## 📂 Sources Supported

| Source Type | What You Can Do | How It Works |
|-------------|----------------|-------------|
| 📄 PDF Documents | Upload and chat with any PDF | PyPDF2 extraction → chunking → embedding |
| 🎥 YouTube Videos | Ask questions about any video | Transcript extraction → RAG pipeline |
| 🐙 GitHub Repos | Explore and discuss any codebase | Repo cloning → code parsing → embedding |
| 📚 Research Papers | Find and discuss arxiv papers | PDF/URL ingestion → RAG retrieval |
| 🌐 Any Topic | General research with cited answers | Web-augmented retrieval |

---

## 🏗️ Architecture
```
User Query + Source Input
        ↓
Source Router
  → Detects source type: PDF / YouTube / GitHub / Web
  → Routes to correct ingestion pipeline
        ↓
Document Ingestion
  ├── PDF    → PyPDF2 → raw text extraction
  ├── YouTube → youtube-transcript-api → transcript
  ├── GitHub  → GitPython → code file parsing
  └── Web    → requests + BeautifulSoup → content
        ↓
Text Chunking
  → RecursiveCharacterTextSplitter
  → Chunk size: 1000 tokens
  → Overlap: 200 tokens
        ↓
Embedding Generation
  → HuggingFace sentence-transformers
  → all-MiniLM-L6-v2 model
  → Dense vector per chunk
        ↓
Vector Store (FAISS)
  → Index all chunk embeddings
  → Persist for session reuse
        ↓
RAG Retrieval
  → User query embedded
  → Top-k similar chunks retrieved (k=5)
  # Multimodal RAG Research Assistant

  A simple assistant to research and chat with content from PDFs, YouTube, GitHub repos, research papers, and websites—all in one place.

  ## Features
  - Ingests and indexes PDFs, YouTube videos, GitHub repos, arXiv papers, and web pages
  - Lets you ask questions across all sources in a unified chat
  - Uses vector search (FAISS) and LLMs for retrieval-augmented generation (RAG)
  - Streamlit-based UI

  ## Quick Start
  1. **Clone the repo:**
     ```bash
     git clone https://github.com/Ashutosh-AIBOT/multimodal-rag-research-assistant.git
     cd multimodal-rag-research-assistant
     ```
  2. **Install dependencies:**
     ```bash
     python -m venv venv
     source venv/bin/activate
     pip install -r requirements.txt
     ```
  3. **Set up environment variables:**
     - Copy `.env.example` to `.env` and add your API keys
  4. **Run the app:**
     ```bash
     streamlit run app.py
     ```

  ## Tech Stack
  - Python 3.11, FAISS, HuggingFace Transformers, PyPDF2, youtube-transcript-api, GitPython, Streamlit

  