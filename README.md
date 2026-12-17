# The AI Cookbook

A full-stack AI chatbot application demonstrating Retrieval-Augmented Generation (RAG), conversation memory, semantic search, function-calling tools, structured output extraction, and document chunking. The application uses a React frontend, a FastAPI backend, and PostgreSQL with pgvector.

## Features

| Tab | What it does |
|---|---|
| 💬 **Chat** | Direct LLM chat with no document context |
| 🗄️ **Vector Search** | Inspect vector-store health and search indexed chunks |
| 🔍 **RAG Chat** | Chat augmented with uploaded documents and configurable retrieval |
| 🧠 **RAG + Memory** | RAG chat with persistent conversation history |
| 📄 **Documents** | Upload, inspect, and delete PDF, DOCX, and TXT documents |
| 🔧 **Tool Agent** | Chat with calculator, date/time, and weather tools |
| 📊 **Structured Output** | Extract people, organizations, locations, dates, and topics as JSON |
| 🛍️ **Product Search** | Upload an XLSX catalog and search products semantically |
| 🧪 **Chunking Lab** | Compare document chunking strategies without storing uploaded files |

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | FastAPI, Python 3.12, Anthropic SDK |
| Frontend | React 18, Create React App, Axios, Tailwind CSS |
| Database | PostgreSQL 17 with pgvector |
| Embeddings | Local 384-dimensional embeddings |
| Migrations | Alembic |

## Prerequisites

- Docker and Docker Compose (for the full stack or PostgreSQL)
- Python 3.12+ (for local backend development)
- Node.js 18+ (for local frontend development)
- An Anthropic API key

## Quick Start

### Full stack with Docker Compose

```bash
cp .env.example .env
ANTHROPIC_API_KEY=sk-ant-... docker compose up --build
```

Open [http://localhost:3000](http://localhost:3000). The API listens on port 8000.

### Local development

Start PostgreSQL/pgvector:

```bash
docker compose up pgvector -d
```

Start the backend from `ai-cookbook-backend/`:

```bash
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install -r requirements.txt
ANTHROPIC_API_KEY=sk-ant-... python3 -m uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

Start the frontend from `ai-cookbook-frontend/`:

```bash
npm install
npm start
```

The frontend defaults to the API at `http://localhost:8000`. Set
`REACT_APP_API_BASE_URL` to use a different backend URL.

The local embedding model is downloaded on first use and cached for subsequent runs.

## Environment Variables

Copy `.env.example` to `.env` and set the values you need.

| Variable | Required | Default | Description |
|---|---|---|---|
| `ANTHROPIC_API_KEY` | For chat features | — | Anthropic API key |
| `REACT_APP_API_BASE_URL` | No | `http://localhost:8000` | Backend URL used by the frontend |
| `AI_CHAT_PROVIDER` | No | `anthropic` | Chat provider; only `anthropic` is supported |

Docker Compose configures the database connection for the backend. See
[the backend README](ai-cookbook-backend/README.md) for all backend settings.

## API Reference

Base URL: `http://localhost:8000`

| Feature | Method | Path |
|---|---|---|
| Direct chat | GET | `/ai/chat/string` |
| RAG chat | GET | `/rag/ai/chat/string/client` |
| RAG + Memory chat | GET | `/rag/memory/ai/chat/string/client` |
| RAG + Memory chat (JSON) | POST | `/rag/memory/ai/chat/json/client` |
| List conversations | GET | `/rag/memory/conversations` |
| Conversation messages | GET | `/rag/memory/conversations/{conversation_id}/messages` |
| Delete conversation | DELETE | `/rag/memory/ai/chat/conversation/{conversation_id}` |
| Upload document | POST | `/documents/upload` |
| List documents | GET | `/documents` |
| Delete document | DELETE | `/documents/{document_id}` |
| Vector-store health | GET | `/documents/verify` |
| Document similarity search | GET | `/documents/verify/search` |
| Upload product catalog | POST | `/products/upload` |
| List products | GET | `/products` |
| Semantic product search | GET | `/products/search` |
| Delete product | DELETE | `/products/{product_id}` |
| Tool-augmented chat | GET | `/tool/ai/chat/string` |
| Structured extraction | GET | `/structured/extract` |
| Chunking analysis | POST | `/chunking/analyze` |

RAG endpoints support `topK`, `similarityThreshold`, `mode`, `temperature`, and
`maxTokens` parameters. The memory endpoint also requires a browser-generated
`conversationId`.

## Database

PostgreSQL 17 with the `pgvector` extension is required. The backend applies
Alembic migrations during startup:

| Migration | What it creates |
|---|---|
| `0001_init_schema` | `vector_store`, `document_metadata`, and vector index |
| `0002_add_conversation_memory` | `conversation_messages` and its index |
| `0003_add_product_catalog` | `product`, `product_vector_store`, and indexes |

## Project Structure

```text
the-ai-cookbook/
├── ai-cookbook-backend/       # FastAPI app, migrations, tests, and Dockerfile
├── ai-cookbook-frontend/      # React UI
├── tools/                     # Sample data and developer utilities
├── docker-compose.yaml        # PostgreSQL, API, and frontend services
├── chatbot_requirement.md     # Functional and operational requirements
└── CLAUDE.md                  # Repository development guide
```

## Running Tests

```bash
# Backend
cd ai-cookbook-backend
python3 -m pytest

# Frontend
cd ai-cookbook-frontend
npm test
npm run build
```

## Sample Product Data

A sample product catalog is provided as `sample_products.xlsx`. Regenerate it with:

```bash
pip install -r tools/requirements.txt
python3 tools/generate_products.py
```

The XLSX header contract is:
`ProductID | Name | Category | Brand | Description | Price | ImageUrl | Rating | StockCount`

## Deployment

See [AWS Deployment Strategy.md](AWS%20Deployment%20Strategy.md) for the planned
FastAPI, PostgreSQL, and React deployment architecture.

## Contributing

1. Fork the repository and create a feature branch from `main`.
2. Open a pull request; the Claude PR Reviewer bot provides an automated review.
3. Run the backend tests and frontend tests/build before requesting review.

For implementation details, see [CLAUDE.md](CLAUDE.md).
