# Evaluation-Agentic-RAG

## Description

This project implements an **Agentic Retrieval-Augmented Generation (Agentic RAG)** system using **LangChain**, **LangGraph**, **FAISS**, and **Ollama**.

The objective is to build an intelligent agent capable of answering questions based exclusively on a collection of PDF documents.

---

## Features

* PDF document loading and preprocessing
* Text chunking
* Embedding generation using HuggingFace models
* Vector database creation with FAISS
* Semantic retrieval
* Local LLM integration with Ollama
* LangGraph workflow construction
* State management
* Memory management with MemorySaver
* Graph visualization
* Evaluation using 10 simple questions and 10 complex questions

---

## Project Structure

```text
Evaluation-Agentic/
│
├── docs/
│   ├── RAG_docs.pdf
│   ├── ML_docs.pdf
│   └── Agentic-AI-with-LangChain-and-LangGraph-docs.pdf
│
├── evaluation_agentic.ipynb
│
└── README.md
```

---

## Technologies Used

* Python 3.14
* LangChain
* LangGraph
* Ollama
* HuggingFace Embeddings
* FAISS
* PyPDFLoader
* Jupyter Notebook

---

## LLM Model

```python
llama3.2:3b
```

---

## Evaluation

The system was evaluated using:

* 10 simple questions
* 10 complex questions

The evaluation focuses on:

* Answer quality
* Relevance of retrieved documents
* Response time

---

## Author

**Najlaa Nacif**

Master BDCC – Ingénierie Informatique, Big Data et Cloud Computing

Academic Year: 2025–2026
