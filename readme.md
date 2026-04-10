# 🧠 RAG Chatbot with LangChain, LangGraph & Hugging Face

## 📌 Project Overview

This project is a **Retrieval-Augmented Generation (RAG) chatbot** that allows users to upload documents (like PDFs) and ask questions based on their content.

It combines:

* **LangChain** → for document processing, embeddings, and chaining
* **LangGraph** → for structured, multi-step workflow orchestration
* **Hugging Face Transformers** → for running LLMs locally (no API dependency)

---

## 🚀 Features

* 📄 Load and process PDF documents
* 🔍 Semantic search using embeddings
* 🤖 Answer questions using context-aware LLM
* 🔗 Modular workflow using LangGraph
* 💻 Fully local (no external API required)

---

## 🏗️ Architecture

```
User Query
     ↓
[Retriever Node] → Fetch relevant chunks from vector DB
     ↓
[LLM Node] → Generate answer using context
     ↓
Final Response
```

---

## ⚙️ Tech Stack

* Python 3.11
* LangChain (v0.2.x)
* LangGraph
* Hugging Face Transformers
* FAISS (Vector Database)
* Sentence Transformers (Embeddings)

---

## 🛠️ Local Setup

### 1. Clone the repository

```bash
git clone <your-repo-url>
cd rag_chatbot
```

---

### 2. Create virtual environment

```bash
python -m venv venv
source venv/bin/activate   # Mac/Linux
```

---

### 3. Install dependencies

```bash
pip install \
langchain==0.2.14 \
langchain-core==0.2.32 \
langchain-text-splitters==0.2.2 \
langchain-community==0.2.10 \
langsmith==0.1.75 \
langgraph==0.0.55 \
transformers==4.41.2 \
sentence-transformers==2.7.0 \
huggingface_hub==0.23.0 \
faiss-cpu \
pypdf \
duckduckgo-search
```

---

### 4. Run the project

```bash
python app.py
```

---

## 🤖 Model Setup (Local LLM)

This project uses Hugging Face models locally via Transformers.

Example:

```python
from transformers import pipeline
from langchain_community.llms import HuggingFacePipeline

pipe = pipeline(
    "text2text-generation",
    model="google/flan-t5-base",
    max_new_tokens=100
)

llm = HuggingFacePipeline(pipeline=pipe)
```

⚠️ First run will download the model (~1GB)

---

## 📂 Project Structure

```
rag_chatbot/
│
├── app.py              # Main application
├── requirements.txt   # Dependencies
├── data/              # Input documents
├── src/
│   ├── rag.py         # RAG pipeline logic
│   ├── graph.py       # LangGraph workflow
│   └── utils.py       # Helper functions
```

---

## 🔍 How It Works

1. Load documents (PDFs)
2. Split into chunks
3. Convert into embeddings
4. Store in FAISS vector DB
5. Retrieve relevant chunks for a query
6. Pass context to LLM
7. Generate final answer

---

## ⚠️ Notes

* Use **Python 3.10–3.12** (not 3.14)
* Do not mix LangChain v0.x with v1.x packages
* Avoid `HuggingFaceHub` (deprecated API)

---

## 🚀 Future Improvements

* Add Streamlit UI
* Add memory (chat history)
* Multi-document support
* Deploy on Hugging Face Spaces

---

## 🤝 Contributing

Feel free to fork and improve the project.

