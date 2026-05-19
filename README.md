# FlowForge — AI Workflow Automation Platform

A full-stack platform for building, executing, and monitoring AI-powered automation workflows through a **visual drag-and-drop graph editor**. Connect LLM calls, semantic search, HTTP requests, and database operations into composable pipelines — no code required.

---

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│              React + TypeScript Frontend                     │
│   Visual workflow editor · Drag-and-drop canvas · Zustand   │
└───────────────────────────┬─────────────────────────────────┘
                            │ REST API + JWT
┌───────────────────────────▼─────────────────────────────────┐
│                  FastAPI Backend                             │
│         Auth · Workflow execution engine · Node handlers    │
└──────┬──────────────┬──────────────┬────────────────────────┘
       │              │              │
┌──────▼──────┐ ┌─────▼──────┐ ┌────▼──────────────────────┐
│  LangChain  │ │   FAISS    │ │      PostgreSQL            │
│  + Qwen LLM │ │  Vector    │ │  Users · Workflows · Runs  │
│             │ │  Search    │ │  Nodes · Edges · Vectors   │
└─────────────┘ └────────────┘ └───────────────────────────┘
```

---

## Key Features

- **Visual workflow editor** — drag-and-drop canvas to build, connect, and configure nodes
- **4 node types** — LLM Call, HTTP Request, FAISS Semantic Search, DB Write
- **Workflow execution engine** — topological sorting, cycle detection, async node execution
- **Vector collections** — upload PDF/DOCX/TXT, create embeddings, semantic search for RAG pipelines
- **Execution history** — per-run logs with node-level debugging and status tracking
- **JWT authentication** — secure registration, login, user-scoped workflows and data
- **Multi-user isolation** — each user's workflows, runs, and vector collections are fully isolated
- **Docker ready** — containerized for one-command deployment

---

## Tech Stack

| Layer | Technology |
|---|---|
| **Frontend** | React 19, TypeScript, Tailwind CSS, Zustand, Axios, React Router |
| **Backend** | FastAPI, Python 3.12, async SQLAlchemy, Alembic |
| **Database** | PostgreSQL 15+ |
| **AI / LLM** | LangChain, Qwen 0.6B (via Ollama) |
| **Vector Search** | FAISS, sentence-transformers |
| **Auth** | JWT, bcrypt |
| **Infrastructure** | Docker, docker-compose |

---

## Project Structure

```
ai-workflow-automation-system/
├── backend/
│   ├── app/
│   │   ├── api/routes/          # Auth, workflows, nodes, edges, execution, vectors
│   │   ├── core/                # Config, security, dependencies
│   │   ├── db/                  # Database connection + base models
│   │   ├── models/              # SQLAlchemy models (7 tables)
│   │   ├── schemas/             # Pydantic request/response schemas
│   │   ├── services/            # Business logic layer
│   │   ├── node_handlers/       # LLM, HTTP, FAISS, DB node executors
│   │   ├── utils/               # Graph utilities, logger
│   │   └── main.py              # FastAPI app entry point
│   ├── alembic/                 # Database migrations
│   ├── scripts/                 # DB init and setup scripts
│   ├── tests/                   # Auth, workflow, execution tests
│   └── requirements.txt
└── frontend/
    ├── src/
    │   ├── api/                 # Axios API clients
    │   ├── components/
    │   │   ├── editor/          # Canvas, NodeCard, EdgeLine, NodeSidebar
    │   │   ├── execution/       # Execution run modal
    │   │   ├── layout/          # Navbar, Sidebar
    │   │   ├── vectors/         # Collection management modals
    │   │   └── common/          # Button, Input, Modal, Loader
    │   ├── pages/               # Dashboard, WorkflowEditor, VectorCollections, Auth
    │   ├── store/               # Zustand stores (auth, editor, workflow, execution)
    │   └── router/
    ├── index.html
    └── vite.config.ts
```

---

## Getting Started

### Prerequisites

- Python 3.12+
- Node.js 20+
- PostgreSQL 15+
- Docker (optional)

### 1. Backend Setup

```bash
cd backend
python -m venv venv
# Windows
venv\Scripts\activate
# Mac/Linux
source venv/bin/activate

pip install -r requirements.txt

# Create the database
createdb ai_workflow_builder

# Configure environment
cp .env.example .env
# Edit .env with your DB credentials and secret key

# Run migrations
alembic upgrade head

# Start backend
uvicorn app.main:app --reload
```

Backend at **http://localhost:8000** · API docs at **http://localhost:8000/docs**

### 2. Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

Frontend at **http://localhost:5173**

### 3. Docker (Full Stack)

```bash
docker build -t flowforge .
docker run -p 8000:8000 \
  -e DATABASE_URL=postgresql+asyncpg://user:pass@host/db \
  -e SECRET_KEY=your-secret-key \
  flowforge
```

---

## Environment Variables

### Backend (`backend/.env`)

| Variable | Description |
|---|---|
| `DATABASE_URL` | PostgreSQL connection string (asyncpg) |
| `SECRET_KEY` | JWT signing secret |
| `ALGORITHM` | JWT algorithm (default: HS256) |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | Token TTL |

### Frontend (`frontend/.env`)

| Variable | Description |
|---|---|
| `VITE_API_URL` | Backend API base URL |

---

## API Reference

### Authentication
```
POST /api/auth/register    Register new user
POST /api/auth/login       Login, receive JWT
GET  /api/auth/me          Current user info
```

### Workflows
```
GET    /api/workflows              List workflows
POST   /api/workflows              Create workflow
GET    /api/workflows/{id}         Get workflow
PUT    /api/workflows/{id}         Update workflow
DELETE /api/workflows/{id}         Delete workflow
POST   /api/workflows/{id}/execute Execute workflow
GET    /api/workflows/{id}/runs    Execution history
```

### Nodes & Edges
```
GET/POST/PUT/DELETE  /api/workflows/{id}/nodes/{node_id}
GET/POST/DELETE      /api/workflows/{id}/edges/{edge_id}
```

### Vector Collections
```
GET    /api/vectors/collections                  List collections
POST   /api/vectors/collections                  Create collection
POST   /api/vectors/collections/{name}/documents Add documents
POST   /api/vectors/collections/{name}/upload    Upload files (PDF, DOCX, TXT)
POST   /api/vectors/collections/{name}/search    Semantic search
DELETE /api/vectors/collections/{name}           Delete collection
```

---

## Example Workflow: RAG Pipeline

```
User Query Input
      ↓
FAISS Search  →  retrieve relevant document chunks
      ↓
LLM Call      →  generate answer with retrieved context
      ↓
HTTP Request  →  post result to external webhook
      ↓
DB Write      →  log interaction to PostgreSQL
```

---

## Database Schema

| Table | Description |
|---|---|
| `users` | Accounts with hashed passwords |
| `workflows` | Workflow definitions per user |
| `nodes` | Individual steps with type and config |
| `edges` | Directed connections between nodes |
| `workflow_runs` | Execution instances with status |
| `node_executions` | Per-node run logs |
| `vector_collections` | FAISS index metadata |

---

## License

MIT License — free to use, modify, and distribute.
