# Chat-with-doc-RAG-app

A web application that enables users to chat with any documentation or article using AI-powered retrieval-augmented generation (RAG). Paste a URL and ask questions about the document content interactively.

## Main Technologies Used

- **Python** (Flask): Backend server and API endpoints
- **JavaScript**: Frontend interactivity
- **HTML/CSS**: Web interface
- **Qdrant**: Vector database for storing document chunks and embeddings
- **SentenceTransformer (all-MiniLM-L6-v2)**: Embedding model for semantic search
- **BeautifulSoup**: HTML parsing and text extraction from URLs
- **Groq (AI Model)**: Generates answers from relevant document chunks
- **Docker**: Used for running Qdrant locally

## Features

- Paste any documentation/article URL and process its content
- Semantic chunking and storage in a vector database
- Ask questions about the processed document
- Retrieve answers using AI and relevant document chunks
- Chat history and session management

## Prerequisites

- Python 3.8+
- Docker (for Qdrant vector DB)
- Node.js (for frontend modifications, if needed)

## Installation

1. **Clone the repository:**
    ```bash
    git clone https://github.com/vishal-nagarro/Chat-with-doc-RAG-app.git
    cd Chat-with-doc-RAG-app
    ```

2. **Set up Python environment:**
    ```bash
    python -m venv venv
    source venv/bin/activate  # or venv\Scripts\activate on Windows
    pip install -r requirements.txt
    ```

3. **Start Qdrant vector database using Docker:**
    ```bash
    docker run -p 6333:6333 -p 6334:6334 qdrant/qdrant
    ```

4. **Configure environment variables:**
    - Copy `.env.example` to `.env` and set required keys (if present).

5. **Run the Flask application:**
    ```bash
    python app.py
    ```
    The server will be available at `http://localhost:5000`.

## Usage

1. Open your browser and navigate to `http://localhost:5000`.
2. Paste the URL of the documentation/article you want to chat with.
3. Click "Process URL" to fetch and index the content.
4. Type your questions about the document in the chat box and get answers powered by AI.
5. Previous sessions will be listed and can be restored at any time.

## Project Structure

- `app.py` — Main Flask backend
- `static/` — Frontend JavaScript, CSS
- `templates/` — HTML templates
- `vector_store.py` — Handles Qdrant operations
- `document_processor.py` — Extracts and chunks document content
- `chat_service.py` — AI answer generation
- `database.py` — Session and chat history management

## License

MIT (or specify as appropriate)

## Acknowledgments

- [Qdrant Vector DB](https://qdrant.tech/)
- [SentenceTransformers](https://www.sbert.net/)
- [Groq](https://groq.com/)
