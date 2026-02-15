# 📄 OCR RAG PDF Bot

An end-to-end **Retrieval-Augmented Generation (RAG)** system that enables
AI-powered question answering over a **scanned PDF document**.

This project demonstrates a **real-world document intelligence pipeline** built using:

* OCR for text extraction
* Semantic chunking for retrieval
* Vector embeddings for similarity search
* Chroma vector database for storage
* LLM-powered reasoning for question answering

---

## 🚀 Features

* 🔍 Extracts text from **scanned PDFs using Tesseract OCR**
* ✂️ Splits text into **semantic chunks** for efficient retrieval
* 🧠 Generates **vector embeddings** using Sentence Transformers
* 🗄️ Stores embeddings in **Chroma Vector Database**
* 🤖 Performs **context-aware Q&A** using an LLM-based RAG pipeline


---

## 🏗️ Architecture

```
Scanned PDF
   ↓
OCR Text Extraction
   ↓
Text Chunking
   ↓
Embeddings Generation
   ↓
Chroma Vector Database
   ↓
Retriever + LLM
   ↓
Answer Generation
```

---

## 📂 Project Structure

```
ocr_rag_pdf_bot/
│
├── notebook.ipynb        # Main Colab / experimentation notebook
├── requirements.txt      # Python dependencies
├── README.md             # Project documentation
└── .gitignore            # Excludes secrets, PDFs, vector DB, caches
```

---

## ⚙️ Setup & Run

### 1️⃣ Install dependencies

```bash
pip install -r requirements.txt
```

### 2️⃣ Run the notebook

Open the notebook in **Google Colab** or locally in Jupyter and execute all cells.

---

## 💡 Example Query

> **“What subjects are covered in this question paper?”**

The system retrieves **relevant context from the PDF**
and generates a **grounded, context-aware answer**.

---

## 🧠 Tech Stack

* **Python**
* **LangChain**
* **Tesseract OCR**
* **Sentence-Transformers**
* **ChromaDB**
* **Gemini LLM**

---

## 📌 Use Cases

* Educational question-paper assistants
* Legal / medical document search
* Enterprise knowledge base Q&A
* Research paper exploration tools

---

---

## 👤 Author

**Punnayan Saha**
GitHub: https://github.com/punnayansaha07

---

## ⭐ If you found this useful

Give the repo a **star** — it helps visibility and motivates further development.