# enterprise-document-intelligence-rag
# Enterprise Document Intelligence AI
> RAG-powered system for natural language querying of complex PDF documents using LangChain and ChromaDB

---

## Overview
This project builds a **Retrieval-Augmented Generation (RAG)** pipeline that allows users to query complex enterprise PDF documents using plain English. Instead of manually searching through lengthy documents, users can ask questions and get accurate, context-aware answers instantly.

This system is particularly useful for large organizations dealing with contracts, reports, manuals, and policy documents.

---

## Results
| Metric | Score |
|--------|-------|
| Retrieval Accuracy | **85%+** |
| Query Type | Natural Language |
| Document Type | Complex PDFs |

---

## Tech Stack
- **Language:** Python
- **LLM Framework:** LangChain
- **Vector Database:** ChromaDB
- **AI Model:** OpenAI API (GPT)
- **Chunking Strategy:** Recursive Text Splitting
- **Search Method:** Semantic Search

---

## How It Works

### 1. Document Ingestion
- PDF documents are loaded and parsed
- Text is extracted and cleaned for processing

### 2. Chunking
- Uses **recursive chunking** to split documents into optimal segments
- Preserves context across chunk boundaries for better retrieval

### 3. Embedding & Storage
- Text chunks are converted into vector embeddings
- Stored in **ChromaDB** vector database for fast similarity search

### 4. Query & Retrieval
- User submits a natural language question
- System performs **semantic search** to find the most relevant chunks
- Retrieved context is passed to the LLM for answer generation

### 5. Response Generation
- LangChain orchestrates the retrieval + generation pipeline
- OpenAI API generates accurate, context-grounded answers

---

## Architecture
```
User Query
    ↓
Semantic Search (ChromaDB)
    ↓
Relevant Chunks Retrieved
    ↓
LangChain Prompt Construction
    ↓
OpenAI API (LLM)
    ↓
Accurate Answer
```

---

## Project Structure
```
enterprise-doc-intelligence/
│
├── data/               # Sample PDF documents
├── ingestion/          # PDF loading and text extraction
├── chunking/           # Recursive chunking logic
├── embeddings/         # Vector embedding generation
├── retrieval/          # ChromaDB semantic search
├── pipeline/           # LangChain RAG pipeline
└── README.md
```

---

## Key Learnings
- Practical implementation of RAG architecture
- Vector database management with ChromaDB
- Prompt engineering for enterprise document Q&A
- Optimizing chunking strategies for retrieval accuracy

---

## Author
**Kavyasree Kamasani**  
MS in Data Science — Montclair State University  
📧 kavyasreereddy.k@gmail.com  
🔗 [LinkedIn](https://linkedin.com/in/kamasanikavyasree45)
