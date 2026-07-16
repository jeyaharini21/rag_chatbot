# rag_chatbot
Project Overview

This project is a Retrieval-Augmented Generation (RAG) chatbot that answers user questions based on the content of uploaded documents. Instead of relying only on the LLM's knowledge, the chatbot retrieves relevant document chunks from a vector database and uses them as context to generate accurate responses.

🚀 Features
Upload and process PDF documents
Automatic document chunking
Generate embeddings using HuggingFace Embeddings
Store embeddings in ChromaDB
Semantic similarity search
Context-aware question answering
Local LLM using Ollama (Llama 3)
Modular and object-oriented architecture

🛠️ Technologies Used
Python
LangChain
Ollama
Llama 3
ChromaDB
HuggingFace Embeddings
PyMuPDF
Recursive Character Text Splitter

🧠 RAG Pipeline
User Question
      │
      ▼
Generate Query Embedding
      │
      ▼
Search ChromaDB
      │
      ▼
Retrieve Relevant Chunks
      │
      ▼
Build Prompt
      │
      ▼
Llama 3 (Ollama)
      │
      ▼
Final Response


🔮 Future Improvements
Streamlit web interface
Support for multiple document formats
Chat history and memory
Source citation for retrieved answers
Hybrid search (keyword + semantic)
Docker deployment
Cloud deployment
