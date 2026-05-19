# 🔍 Semantic Vector Search Pipeline

> **Intent-aware enterprise search replacing keyword matching with dense embeddings**

[![Python](https://img.shields.io/badge/Python-3.10-3776AB?style=flat-square&logo=python)](https://python.org)
[![FAISS](https://img.shields.io/badge/FAISS-Vector_Search-00A4EF?style=flat-square)](https://faiss.ai)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.104-009688?style=flat-square&logo=fastapi)](https://fastapi.tiangolo.com)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-316192?style=flat-square&logo=postgresql)](https://postgresql.org)
[![AWS](https://img.shields.io/badge/AWS-SageMaker-232F3E?style=flat-square&logo=amazon-aws)](https://aws.amazon.com)

---

## 📌 Overview

A **production semantic search system** that replaces traditional keyword-based search with dense vector embeddings and intent-aware retrieval. Built for J.C. Penney's internal knowledge bases and product discovery, this system understands what users *mean*, not just what they *type*.

---

## 🏗️ Architecture

```
User Query
    │
    ▼
┌────────────────────┐
│  Query Encoder     │  ← Sentence Transformers / OpenAI Embeddings
│  (Dense Vector)    │
└────────┬───────────┘
         │
    ┌────┴──────┐
    ▼           ▼
┌────────┐  ┌──────────────────┐
│ FAISS  │  │  Keyword Filter  │   ← Hybrid Search
│ Index  │  │  (BM25 / SQL)    │
└────┬───┘  └────────┬─────────┘
     │               │
     └──────┬─────────┘
            │  Merged Results
            ▼
┌─────────────────────┐
│   Cross-Encoder     │   ← Reranking for precision
│   Reranker          │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│   LLM Synthesis     │   ← Optional: generate answer from top results
│   (OpenAI / Azure)  │
└──────────┬──────────┘
           │
           ▼
      API Response
```

---

## ✨ Key Features

- **Dense Retrieval** — Sentence Transformer embeddings capture semantic meaning beyond keywords
- **Hybrid Search** — Combines vector similarity with BM25 keyword scoring for best-of-both precision
- **Cross-Encoder Reranking** — Second-pass reranking for top-K results using a cross-encoder model
- **Real-time Indexing** — New documents added to FAISS index without full rebuild
- **Multi-modal Sources** — Searches across product data, policy documents, and knowledge bases simultaneously
- **FastAPI Service** — Sub-100ms query response with caching layer

---

## 🛠️ Tech Stack

| Component | Technology |
|---|---|
| Embeddings | Sentence Transformers, OpenAI Embeddings |
| Vector Store | FAISS |
| Keyword Search | BM25, PostgreSQL Full-Text Search |
| Reranking | Cross-Encoder (Hugging Face) |
| API | FastAPI |
| Databases | PostgreSQL, MongoDB |
| Storage | AWS S3 |
| Languages | Python, SQL |

---

## 📁 Project Structure

```
project-semantic-search/
│
├── src/
│   ├── embeddings/
│   │   ├── encoder.py               # Sentence Transformer encoding
│   │   └── openai_embeddings.py     # OpenAI embedding fallback
│   │
│   ├── indexing/
│   │   ├── faiss_index.py           # FAISS index build & update
│   │   └── incremental_update.py    # Real-time index updates
│   │
│   ├── search/
│   │   ├── dense_retriever.py       # Vector similarity search
│   │   ├── sparse_retriever.py      # BM25 keyword search
│   │   ├── hybrid_merger.py         # Score fusion (RRF)
│   │   └── reranker.py              # Cross-encoder reranking
│   │
│   ├── api/
│   │   ├── main.py                  # FastAPI app
│   │   └── search_routes.py         # Search endpoints
│   │
│   └── eval/
│       ├── metrics.py               # NDCG, MRR, Precision@K
│       └── eval_pipeline.py         # Automated evaluation
│
├── notebooks/
│   ├── 01_embedding_exploration.ipynb
│   ├── 02_faiss_benchmarking.ipynb
│   └── 03_retrieval_evaluation.ipynb
│
├── tests/
├── docker/
├── requirements.txt
└── README.md
```

---

## 📊 Results & Impact

- ✅ Eliminated irrelevant keyword-match results — intent-aware retrieval
- ✅ Hybrid search outperforms either dense or sparse alone by significant margin
- ✅ Sub-100ms query latency with FAISS IVF indexing
- ✅ Scales to millions of documents with negligible accuracy degradation
- ✅ Reranking improved precision@5 measurably over first-pass retrieval

---

## 👤 Author

**Santhosh Vishwanadula** — Senior AI/ML Engineer

- 🌐 [Portfolio](https://santhoshvishwanadula7-lgtm.github.io)
- 💼 [LinkedIn](https://www.linkedin.com/in/santhoshvishwanadula)
- 📧 santhoshvishwanadula7@gmail.com

> *Note: This repository documents the architecture and approach. Source code is proprietary to J.C. Penney.*
