# RAGify: A Modular Retrieval-Augmented Generation Framework

RAGify is a modular, extensible framework for building Retrieval-Augmented Generation (RAG) applications in Python. It provides a clean architecture for document ingestion, vector storage, embedding generation, and evaluation, making it easy to prototype and deploy RAG-based solutions for search, question answering, and knowledge retrieval tasks.

## Features

- **FastAPI-based API** for document upload, health checks, and querying
- **Pluggable vector store** and embedding backends
- **Document processing pipeline** for efficient ingestion
- **RAG chain orchestration** for combining retrieval and generation
- **Evaluation tools** for RAG pipelines (RAGAS integration)
- **Configurable and extensible** core modules
- **Built-in logging and utilities**

## Project Structure

```
app/
  api/           # API routes and schemas
  core/          # Core logic: embeddings, vector store, RAG chain, etc.
  utils/         # Utilities and logging
  config.py      # Configuration settings
  main.py        # FastAPI app entrypoint
lru_cache_example.py  # Example: LRU cache usage
requirements.txt      # Python dependencies
simple_example_router.py # Example FastAPI router
```

## Getting Started

### 1. Install dependencies

```bash
pip install -r requirements.txt
```

### 2. Run the API server

```bash
uvicorn app.main:app --reload
```

### 3. Example Usage
- Upload documents via `/documents` endpoint
- Query the RAG pipeline via `/query` endpoint
- Check health at `/health`

### 4. Customization
- Add new vector store or embedding backends in `app/core/`
- Extend API routes in `app/api/routes/`
- Adjust configuration in `app/config.py`

## Contributing
Pull requests and issues are welcome! Please open an issue to discuss your ideas or report bugs.

## License
MIT License
