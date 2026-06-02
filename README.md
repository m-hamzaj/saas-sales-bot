# 🤖 SaaS Sales Assistant — RAG Chatbot

An AI-powered sales assistant that answers customer questions by retrieving information from product documentation using RAG (Retrieval-Augmented Generation).

## 📌 What it does
Instead of hardcoding answers, this bot reads your SaaS product docs, stores them in a vector database and uses an LLM to generate accurate answers based on retrieved context.

## 🛠️ Tech Stack
- **LangChain** — RAG pipeline
- **ChromaDB** — Vector database
- **Groq LLaMA 3.3** — Language model
- **Sentence Transformers** — Embeddings
- **Streamlit** — Chat UI
- **Python** — Backend

## 🚀 How it works
1. Product documents are loaded and split into chunks
2. Chunks are embedded and stored in ChromaDB
3. User asks a question
4. System retrieves the most relevant chunks
5. LLM generates an answer based on retrieved context

## 💼 Real Business Use Case
- SaaS companies use this to automate customer support
- Sales teams use it as a 24/7 product knowledge assistant
- Reduces manual support effort and response time

## ⚙️ Setup

### 1. Clone the repo
git clone https://github.com/m-hamzaj/saas-sales-bot.git
cd saas-sales-bot

### 2. Create virtual environment
python -m venv venv
venv\Scripts\activate

### 3. Install dependencies
pip install langchain langchain-community chromadb streamlit groq langchain-groq sentence-transformers langchain-text-splitters

### 4. Add your Groq API key
Create a .env file:
GROQ_API_KEY=your_groq_api_key_here

### 5. Ingest documents
python ingest.py

### 6. Run the app
streamlit run app.py

## 📁 Project Structure
saas-sales-bot/
├── docs/           → Product documents
├── db/             → ChromaDB vector store
├── app.py          → Streamlit chat UI
├── ingest.py       → Document ingestion pipeline
└── .env            → API keys

## 🌐 Live Demo
👉 https://saas-sales-bot-oaebxe5p29iyrlmu7rzoxg.streamlit.app

## 👤 Built by Muhammad Hamza Javaid
github.com/m-hamzaj
