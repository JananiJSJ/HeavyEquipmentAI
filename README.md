# Heavy Equipment Fault-Code Assistant

An AI-powered troubleshooting assistant that helps heavy equipment technicians understand fault codes, investigate machine issues and find relevant diagnostic procedures from PDF service manuals.

Built using **Flutter, Python, FastAPI, PostgreSQL, pgvector, Qwen LLM and Retrieval-Augmented Generation (RAG).**

## Overview

Heavy equipment technicians often need to search through lengthy service manuals to identify fault codes, understand machine symptoms and locate troubleshooting procedures.

This project simplifies that process using AI-powered document retrieval and question answering.

Technicians can ask questions in natural language and receive answers grounded in ingested service manuals, with references to the source document and page number.

## Key Features

- **PDF Manual Processing:** Extracts text and tables from PDF service manuals.
- **Document Chunking:** Splits extracted content into searchable sections.
- **Semantic Search:** Uses embeddings and PostgreSQL with pgvector to retrieve relevant information.
- **AI-powered Question Answering:** Uses Qwen LLM to generate responses based on retrieved manual content.
- **Source References:** Provides document names and page numbers for retrieved evidence.
- **Evidence-based Responses:** Indicates when available manuals do not contain sufficient supporting information.
- **Flutter Interface:** Provides a chat-based interface for technicians.

## Architecture

```text
                 Technician
                      |
                      v
               Flutter Frontend
                      |
                      v
                  FastAPI
                      |
             +--------+--------+
             |                 |
             v                 v
       PostgreSQL          Qwen LLM
        + pgvector       (Inference)
             |
             v
       Manual Retrieval
             |
             v
       Relevant Context
             |
             v
        AI Answer
             |
             v
         Flutter UI
```

## Technology Stack

| Component | Technology |
|---|---|
| Frontend | Flutter, Dart |
| Backend | Python, FastAPI |
| Database | PostgreSQL |
| Vector Search | pgvector |
| PDF Processing | PyMuPDF, pdfplumber |
| Embeddings | Sentence Transformers |
| LLM | Qwen |
| API Communication | REST API |
| Containerisation | Docker |

## Project Structure

```text
HeavyEquipmentAI/
│
├── backend/
│   ├── app/
│   │   ├── services/
│   │   │   ├── chunking.py
│   │   │   ├── database.py
│   │   │   ├── embedding_service.py
│   │   │   ├── llm_service.py
│   │   │   ├── pdf_parser.py
│   │   │   ├── rag_service.py
│   │   │   └── vector_search.py
│   │   └── main.py
│   └── requirements.txt
│
└── frontend/
    ├── lib/
    │   ├── core/
    │   ├── app.dart
    │   ├── chat_screen.dart
    │   ├── chat_message.dart
    │   └── chat_service.dart
    └── pubspec.yaml
```

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Backend welcome endpoint |
| GET | `/health` | Health check |
| POST | `/api/manuals/parse` | Upload and parse a PDF |
| POST | `/api/manuals/{document_id}/ingest` | Ingest parsed manual content |
| POST | `/api/search` | Search relevant manual sections |
| POST | `/api/ask` | Ask a question using RAG |

## Getting Started

### Prerequisites

- Python 3.10+
- Flutter SDK
- Docker Desktop
- PostgreSQL with pgvector
- Qwen model access through a configured inference runtime or API

### 1. Clone the repository

```bash
git clone https://github.com/JananiJSJ/HeavyEquipmentAI.git

cd HeavyEquipmentAI
```

### 2. Start PostgreSQL with pgvector

Run a PostgreSQL container with the pgvector extension and configure the database credentials.

Create the required database and enable the vector extension:

```sql
CREATE EXTENSION IF NOT EXISTS vector;
```

### 3. Configure the backend

```bash
cd backend

python -m venv .venv
```

Activate the environment on Windows:

```powershell
.venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Configure your environment variables in a `.env` file using the variable names expected by the backend configuration.

Add your database connection details and Qwen inference configuration. Never commit this file.

### 4. Run FastAPI

```bash
uvicorn app.main:app --reload
```

API documentation:

```text
http://127.0.0.1:8000/docs
```

### 5. Run the Flutter frontend

Open another terminal:

```bash
cd frontend

flutter pub get

flutter run -d chrome
```

Make sure the backend and configured Qwen inference service are running before testing the chat interface.

## Current Development Status

| Feature | Status |
|---|---|
| FastAPI backend | Implemented |
| PDF parsing | Implemented |
| Text chunking | Implemented |
| Embedding generation | Implemented |
| PostgreSQL + pgvector integration | Implemented |
| Semantic retrieval | Implemented |
| Qwen LLM integration | Integration in progress |
| Source reference support | Implemented |
| Flutter chat interface | Implemented |
| Chat history persistence | Planned |
| Functional settings | Planned |
| Improved manual management UI | Planned |

## Future Improvements

- Persistent chat history and conversation management.
- Functional application settings.
- Manual upload and management through the Flutter interface.
- Improved PDF table extraction.
- More robust fault-code and torque-value retrieval.
- Better source citations and diagnostic workflows.

## Important Disclaimer

This project is an experimental AI-assisted troubleshooting tool. It is not an official OEM diagnostic system.

AI-generated responses must be verified against the applicable manufacturer service documentation. The system should not replace professional inspection or manufacturer-approved repair procedures.

## Author

**Janani Lakshminarayanan**

GitHub: [JananiJSJ](https://github.com/JananiJSJ)

Project Repository: [HeavyEquipmentAI](https://github.com/JananiJSJ/HeavyEquipmentAI)

Developed as a practical project exploring Generative AI, Retrieval-Augmented Generation, vector databases and AI-powered engineering applications.
