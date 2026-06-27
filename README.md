# Intelligent Document Question Answering System
### Using RAG and Large Language Models

---

## Project Overview

This project allows users to upload a PDF document and ask questions based on its content. It uses **RAG (Retrieval Augmented Generation)** architecture — extracting text, chunking it, generating embeddings, storing them in a FAISS vector database, and using a local LLM (Llama3 via Ollama) to produce accurate, context-aware answers.

---

## Author

| Field        | Details                    |
|--------------|----------------------------|
| Name         | sejal sukande              |
| Date         | 09/05/2026                 |

---

## Tech Stack

| Technology           | Purpose                              |
|----------------------|--------------------------------------|
| Python               | Core programming language            |
| Streamlit            | Interactive web UI                   |
| PyPDF2               | PDF text extraction                  |
| Sentence Transformers| Generating text embeddings           |
| FAISS                | Vector database for similarity search|
| Ollama + Llama3      | Local LLM for answer generation      |
| NumPy                | Numerical operations on embeddings   |
| Requests             | HTTP calls to Ollama API             |

---

## Project Flow

```
PDF Upload
    ↓
Extract Text from PDF
    ↓
Split Text into Chunks
    ↓
Convert Chunks into Embeddings
    ↓
Store Embeddings in FAISS Vector Database
    ↓
User Asks Question
    ↓
Convert Question into Embedding
    ↓
Search Similar Chunks
    ↓
Prepare Context
    ↓
Send Context + Question to LLM
    ↓
Generate Final Answer
```

---

## Setup & Installation

### 1. Clone the Repository
```bash
git clone https://github.com/your-username/Document_Q-A_System.git
cd Document_Q-A_System
```

### 2. Install Dependencies
```bash
pip install -r requirements.txt
```

### 3. Install & Start Ollama
Download Ollama from [https://ollama.com](https://ollama.com), then run:
```bash
ollama run llama3
```
Keep this running in a separate terminal.

### 4. Run the App
```bash
streamlit run 86_Marvellous_Intelligent_Document_Question_Answering_System.py
```

### 5. Use the App
- Open the browser at `http://localhost:8501`
- Upload any PDF document
- Type your question and get an AI-powered answer!

---

## Concepts Covered

- **PDF Processing** — Extracting readable text using PyPDF2
- **Text Chunking** — Splitting large text into overlapping chunks (500 chars, 100 overlap)
- **Embeddings** — Converting text to numerical vectors using `all-MiniLM-L6-v2`
- **Vector Database** — FAISS for fast similarity search
- **Semantic Search** — Finding relevant chunks matching the user's question
- **RAG** — Retrieval Augmented Generation pipeline
- **LLM** — Llama3 running locally via Ollama
- **Prompt Engineering** — Structured prompts combining context + question

---

## Project Structure

```
Document_Q&A_System/
│
├── 86_Marvellous_Intelligent_Document_Question_Answering_System.py   # Main app
├── requirements.txt                                                   # Dependencies
├── .gitignore                                                         # Git ignore rules
└── README.md                                                          # This file
```

---

## Notes

- Ollama must be running locally before starting the app
- The FAISS index is built in memory — it resets on each new PDF upload
- Works best with text-based PDFs (scanned/image PDFs may not extract well)

---

## License

This project was developed for educational purposes 