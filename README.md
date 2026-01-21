# Document Question Answering using RAG

This project implements a document-based question answering system using a
Retrieval-Augmented Generation (RAG) approach.

The system retrieves relevant sections from a PDF document and uses them as
context to generate grounded answers, rather than relying solely on a language
model’s internal knowledge.

---

## Project Overview

The pipeline consists of the following steps:

1. Load the PDF  
2. Preprocess and chunk the extracted text  
3. Generate embeddings for text chunks  
4. Create a FAISS vector index  
5. Perform semantic search for relevant chunks  
6. Generate answers using the retrieved context  

---

## Tech Stack

- Python  
- OpenAI API (Embeddings + Chat Completion)  
- FAISS  
- Jupyter Notebook  

---

## Design Choices

- Minimal text preprocessing to preserve technical content  
- Explicit separation between retrieval and generation  
- No high-level RAG frameworks used, to keep the pipeline transparent and inspectable  

---

## Limitations

- Designed for small to medium-sized documents  
- No evaluation metrics included  
- No user interface or API layer  

This project focuses on understanding the core building blocks of retrieval-based
LLM systems rather than production deployment.

---

## How to Run

1. Install dependencies
   ```bash
   pip install -r requirements.txt

2. Set the OpenAI API key
export OPENAI_API_KEY=your_api_key

3. Open and run demo.ipynb


