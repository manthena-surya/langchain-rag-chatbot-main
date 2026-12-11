# langchain-rag-chatbot-main
ai project

# PDF RAG Chatbot

A Retrieval-Augmented Generation (RAG) chatbot built with LangChain, Streamlit, Google Gemini, HuggingFace embeddings, and ChromaDB. It allows users to ask questions about PDF documents and receive AI-generated answers based on the document content.

## Features

- Chat with PDF documents.
- Extract and split PDF text into chunks.
- Generate embeddings using HuggingFace.
- Store and retrieve document embeddings using ChromaDB.
- Generate answers using Google Gemini.
- Interactive chat interface built with Streamlit.
- Maintain chat history during a session.
- Rebuild the knowledge base when documents change.

## Technologies Used

- Python
- LangChain
- Streamlit
- Google Gemini
- HuggingFace Sentence Transformers
- ChromaDB
- PyPDF
- uv

## Project Structure

```text
langchain-rag-chatbot/
├── app.py
├── rag.py
├── documents/
├── chroma_db/
├── .env
├── .gitignore
├── README.md
├── pyproject.toml
└── uv.lock
```

## Requirements

- Python 3.10 or newer
- uv package manager
- Google Gemini API key
- One or more text-based PDF documents

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/langchain-rag-chatbot.git
cd langchain-rag-chatbot
```

### 2. Install Dependencies

```bash
uv sync
```

### 3. Configure Environment Variables

Create a `.env` file:

```env
GOOGLE_API_KEY=your_google_gemini_api_key
MODEL_NAME=gemini-2.5-flash
```

### 4. Add PDF Documents

Place PDF files inside the `documents` folder.

### 5. Build the Knowledge Base

```bash
uv run python rag.py
```

### 6. Start the Application

```bash
uv run streamlit run app.py
```

Open http://localhost:8501

## How It Works

1. Document Loading: PDFs are loaded using PyPDFLoader.
2. Text Splitting: Documents are split using RecursiveCharacterTextSplitter.
3. Embedding Generation: HuggingFace generates vector embeddings.
4. Vector Storage: ChromaDB stores embeddings locally.
5. Retrieval: Relevant chunks are retrieved for user questions.
6. Answer Generation: Google Gemini generates answers using retrieved context.
7. User Interface: Streamlit displays the conversation.

## Configuration

- Chunk size: 1000 characters
- Chunk overlap: 150 characters
- Retrieved chunks per question: 4
- Embedding model: sentence-transformers/all-MiniLM-L6-v2
- Default LLM: gemini-2.5-flash

## Troubleshooting

- Google API Key Error: Check your `.env` file.
- No PDF Files Found: Add PDFs to the documents folder.
- Knowledge Base Not Found: Run `uv run python rag.py`.
- PDF Parsing Error: Ensure the PDF is readable.
- Port Already in Use: Run `uv run streamlit run app.py --server.port 8502`.

## Security

- Never upload your `.env` file to GitHub.
- Never publish your API key.
- Do not commit private or confidential documents.

## Future Improvements

- Upload PDF files directly through Streamlit.
- Display source documents and page numbers.
- Support multiple document collections.
- Improve document indexing.
- Add user authentication.

## License

This project is available for learning and educational purposes. Add a license file if you intend to distribute it publicly.
