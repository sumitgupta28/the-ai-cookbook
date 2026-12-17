# CLAUDE.md

Repository guidance for development of The AI Cookbook.

## Repository layout

```text
ai-cookbook-backend/      # FastAPI backend (port 8000)
ai-cookbook-frontend/     # React 18 frontend
docker-compose.yaml       # PostgreSQL/pgvector, backend, and frontend
```

The backend and frontend use Anthropic for chat generation. PostgreSQL with
pgvector stores application data and embeddings.

## Python backend

Run commands from `ai-cookbook-backend/`.

```bash
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install -r requirements.txt
ANTHROPIC_API_KEY=... python3 -m uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
python3 -m pytest
```

The API listens on port 8000. Start PostgreSQL with `docker compose up pgvector -d`
from the repository root. Settings are defined in `app/config.py`; the chat
provider is restricted to `anthropic`.

## React frontend

Run commands from `ai-cookbook-frontend/`.

```bash
npm start
npm test
npm run build
```

The app listens on port 3000 and targets `http://localhost:8000` by default.
Set `REACT_APP_API_BASE_URL` to override the backend URL.

## Docker Compose

From the repository root:

```bash
ANTHROPIC_API_KEY=... docker compose up --build

# Start only PostgreSQL/pgvector for local development
docker compose up pgvector -d
```

Copy `.env.example` to `.env` to configure environment variables.

## Backend architecture

```text
app/
├── config.py                 # Pydantic environment settings
├── main.py                   # FastAPI application and lifespan setup
├── providers/                # Chat provider protocol and Anthropic provider
├── routers/                  # Chat, RAG, memory, document, product, tool, and analysis routes
├── services/                 # RAG, ingestion, embeddings, memory, and product logic
├── models/ and repositories/ # SQLAlchemy persistence layer
└── vector/                   # pgvector access helpers
```

Alembic migrations under `alembic/versions/` maintain the PostgreSQL schema.
Embeddings are local and provider-independent, with a 384-dimensional vector
contract.

## API endpoints

- `GET /ai/chat/string` — direct chat
- `GET /rag/ai/chat/string/client` — RAG chat
- `GET /rag/memory/ai/chat/string/client` — RAG chat with conversation memory
- `POST /rag/memory/ai/chat/json/client` — JSON response for memory chat
- `DELETE /rag/memory/ai/chat/conversation/{conversation_id}` — clear a conversation
- `GET /rag/memory/conversations` — list conversations
- `GET /rag/memory/conversations/{conversation_id}/messages` — read conversation messages
- `GET /documents`, `POST /documents/upload`, `DELETE /documents/{document_id}` — document management
- `GET /documents/verify` and `/documents/verify/search` — vector-store status and search
- `GET /products`, `POST /products/upload`, `GET /products/search`, `DELETE /products/{product_id}` — product catalog
- `GET /tool/ai/chat/string` — tool-augmented chat
- `GET /structured/extract` — structured entity extraction
- `POST /chunking/analyze` — compare chunking strategies without persisting the upload

## Data model

PostgreSQL stores document metadata in `document_metadata`, document embeddings
in `vector_store`, conversation turns in `conversation_messages`, product
records in `product`, and product embeddings in `product_vector_store`.
Document and product deletion must remove both relational and corresponding
vector data. Database changes belong in Alembic migrations.

## RAG defaults

The default settings are `mode=soft`, `topK=5`, and
`similarityThreshold=0.0`. `soft` mode can use general model knowledge when
retrieval yields no context; `strict` mode requires relevant document context.
