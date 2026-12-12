# Docker Practice

A hands-on progression through core Docker concepts. Each module isolates one idea and builds on the previous one, taking you from a bare FastAPI app all the way to a production-style multi-service RAG system.

---

## Table of Contents

- [Prerequisites](#prerequisites)
- [Repo Overview](#repo-overview)
- [Module 0 — Hello API (no Docker)](#module-0--hello-api-no-docker)
- [Module 1 — First Dockerfile](#module-1--first-dockerfile)
- [Module 2 — Layer Caching](#module-2--layer-caching)
- [Module 3 — Volumes](#module-3--volumes)
- [Module 4 — Multi-Stage Builds](#module-4--multi-stage-builds)
- [Module 5 — Docker Compose](#module-5--docker-compose)
- [Module 6 — Telecom RAG System](#module-6--telecom-rag-system)
- [Learning Path](#learning-path)

---

## Prerequisites

| Tool | Why |
|---|---|
| [Docker Desktop](https://www.docker.com/products/docker-desktop/) | Required from Module 1 onwards |
| Python 3.12+ | Module 0 local run; Module 6 ticket seeding script |
| [Groq API key](https://console.groq.com/) | Module 6 only — drives the LLM |

---

## Repo Overview

```
docker-practice/
├── 0-Hello-api/            # Bare FastAPI app, no Docker
├── 1-hello-api-docker/     # Basic Dockerfile, naive layer order
├── 2-layer-caching/        # Optimised Dockerfile layer order
├── 3-volumes/              # Persistent file storage with named volumes
├── 4-multi-stage-builds/   # Separate build/runtime stages, tests at build time
├── 5-docker-compose/       # FastAPI + Redis wired with Compose
└── 6-telecom-rag/          # Three-service RAG system
```

---

## Module 0 — Hello API (no Docker)

**Concept:** The baseline FastAPI app you will containerise in the next module. No Docker involved yet.

```
0-Hello-api/
├── Main.py           # FastAPI application
└── requirement.txt   # Python dependencies
```

### `Main.py`

A two-endpoint FastAPI app:

| Endpoint | Response |
|---|---|
| `GET /` | `{"message": "Hello!! I am new to Docker and Tech in!"}` |
| `GET /health` | `{"status": "ok"}` |

### `requirement.txt`

```
fastapi==0.118.0
uvicorn==0.37.0
```

Pins the two packages needed to run the app. `fastapi` is the web framework; `uvicorn` is the ASGI server that runs it.

### Run locally

```bash
cd 0-Hello-api
pip install -r requirement.txt
uvicorn Main:app --reload --port 8000
```

Visit `http://localhost:8000/docs` for the auto-generated Swagger UI.

---

## Module 1 — First Dockerfile

**Concept:** Wrapping an app in a Docker image for the first time.

```
1-hello-api-docker/
├── Dockerfile        # First attempt at containerising the app
├── main.py           # Same FastAPI app as Module 0
└── requirements.txt  # Same dependencies
```

### `Dockerfile`

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY . .                            # copies everything — code AND requirements together

RUN pip install -r requirements.txt

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

- `FROM python:3.12-slim` — starts from a minimal Python 3.12 base image.
- `WORKDIR /app` — sets the working directory inside the container.
- `COPY . .` — copies all project files into the container before `pip install`. This is intentionally naive: any code change invalidates the pip cache layer and re-installs everything from scratch. Module 2 fixes this.
- `RUN pip install -r requirements.txt` — installs dependencies.
- `CMD` — the default command that runs when the container starts.

### `main.py` and `requirements.txt`

Identical to Module 0.

### Docker commands

```bash
# Build the image and tag it hello-api:v1
cd 1-hello-api-docker
docker build -t hello-api:v1 .

# Run the container, mapping host port 8000 to container port 8000
docker run -p 8000:8000 hello-api:v1
```

**What runs inside the container (`CMD`):**
```
uvicorn main:app --host 0.0.0.0 --port 8000
```
Starts the Uvicorn ASGI server, binding to all interfaces on port 8000 so the app is reachable from outside the container.

---

## Module 2 — Layer Caching

**Concept:** Docker caches each layer of an image. If a layer's inputs haven't changed, Docker reuses the cached result instead of re-running that step. The order of `COPY` and `RUN` instructions controls how much of the cache gets reused on each build.

```
2-layer-caching/
├── Dockerfile        # Optimised layer order
├── main.py           # Same FastAPI app
└── requirements.txt  # Same dependencies
```

### `Dockerfile`

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .             # copy deps first — this layer rarely changes

RUN pip install -r requirements.txt # cache hit unless requirements.txt changes

COPY . .                            # code changes only invalidate from here downward

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

The only change from Module 1 is that `requirements.txt` is copied and installed before the application code is copied. Now editing `main.py` does not force a `pip install` re-run.

**Try it:** build once, make a small change to `main.py`, then build again. The `pip install` step will show `CACHED` and the build finishes in seconds instead of minutes.

### `main.py` and `requirements.txt`

Same app and same dependencies as Module 0 and 1.

### Docker commands

```bash
# Build the image and tag it hello-api:cached
cd 2-layer-caching
docker build -t hello-api:cached .

# Run the container, mapping host port 8000 to container port 8000
docker run -p 8000:8000 hello-api:cached
```

**What runs inside the container (`CMD`):**
```
uvicorn main:app --host 0.0.0.0 --port 8000
```
Same as Module 1. The only difference is the Dockerfile layer order, not the runtime behaviour.

---

## Module 3 — Volumes

**Concept:** A container's filesystem is ephemeral — data written inside it disappears when the container is removed. Docker volumes are storage managed outside the container lifecycle, so data persists across restarts and re-creations.

```
3-volumes/
├── Dockerfile        # Same layer-cached Dockerfile as Module 2
├── main.py           # Adds a /count endpoint that writes to a file
└── requirements.txt  # Same dependencies
```

### `main.py`

Adds a `/count` endpoint on top of the existing `/` and `/health` routes:

| Endpoint | What it does |
|---|---|
| `GET /` | Returns a hello message |
| `GET /health` | Returns `{"status": "ok"}` |
| `GET /count` | Reads a counter from `data/count.txt`, increments it, writes it back, returns the new value |

The data directory is controlled by the `DATA_DIR` environment variable (defaults to `data/`). The counter file path becomes `$DATA_DIR/count.txt`.

### `Dockerfile`

Identical structure to Module 2 — the same layer-cached pattern. No changes needed here; the volume is attached at `docker run` time, not inside the Dockerfile.

### `requirements.txt`

```
fastapi==0.118.0
uvicorn==0.37.0
```

Same as previous modules.

### Build and run

**Without a volume** — counter resets every time the container stops:

```bash
cd 3-volumes
docker build -t hello-api:volumes .
docker run -p 8000:8000 hello-api:volumes
```

**With a named volume** — counter survives container restarts:

```bash
docker run -p 8000:8000 -v api-data:/app/data hello-api:volumes
```

`-v api-data:/app/data` tells Docker to mount the named volume `api-data` at `/app/data` inside the container. Docker creates the volume automatically if it doesn't exist. Stop and restart the container — the `/count` value continues from where it left off.

### Docker commands

```bash
# Build the image and tag it hello-api:volumes
cd 3-volumes
docker build -t hello-api:volumes .

# Run WITHOUT a volume — counter resets every time the container stops
docker run -p 8000:8000 hello-api:volumes

# Run WITH a named volume — counter persists across restarts
docker run -p 8000:8000 -v api-data:/app/data hello-api:volumes

# Inspect the volume to confirm data is being written
docker volume inspect api-data
```

**What runs inside the container (`CMD`):**
```
uvicorn main:app --host 0.0.0.0 --port 8000
```
Same server command as previous modules. The volume is mounted at runtime — it has no effect on the `CMD`.

---

## Module 4 — Multi-Stage Builds

**Concept:** A multi-stage Dockerfile uses multiple `FROM` statements. Each stage produces an intermediate image. You can copy specific artifacts from one stage into the next, leaving behind dev tools, test runners, and build caches. The final image contains only what's needed to run the app.

```
4-multi-stage-builds/
├── Dockerfile            # Two-stage build: builder → runtime
├── main.py               # Same app as Module 3
├── test_main.py          # pytest tests that run inside the builder stage
├── requirements.txt      # Production dependencies (fastapi, uvicorn)
└── requirements-dev.txt  # Dev-only dependencies (pytest, httpx)
```

### `Dockerfile`

```dockerfile
# Stage 1: builder
FROM python:3.12-slim AS builder
WORKDIR /app
COPY requirements.txt .
RUN pip install --prefix=/install --no-cache-dir -r requirements.txt
COPY requirements-dev.txt .
RUN pip install --no-cache-dir -r requirements-dev.txt
COPY . .
RUN PYTHONPATH=/install/lib/python3.12/site-packages pytest test_main.py -v

# Stage 2: runtime
FROM python:3.12-slim AS runtime
WORKDIR /app
COPY --from=builder /install /usr/local   # copy only the prod packages
COPY main.py .                            # copy only the app file
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

**builder stage:** installs both production and dev packages, copies all files, then runs `pytest`. If any test fails, `docker build` exits with an error — no image is produced.

**runtime stage:** starts from a clean `python:3.12-slim`, copies only the installed production packages and `main.py`. `pytest`, `httpx`, the test file, and everything else from the builder are discarded, keeping the final image small.

### `requirements.txt`

```
fastapi==0.118.0
uvicorn==0.37.0
```

Production packages only. These are installed with `--prefix=/install` in the builder so they can be copied cleanly into the runtime stage.

### `requirements-dev.txt`

```
pytest==8.3.5
httpx==0.28.1
```

Dev-only. `pytest` is the test runner; `httpx` is required by FastAPI's `TestClient`. Neither ends up in the final image.

### `test_main.py`

Two tests that run inside the builder stage at image build time:

```python
def test_root():    # GET / → 200, body == {"message": "Hello from inside a container!"}
def test_health():  # GET /health → 200, body == {"status": "ok"}
```

If either assertion fails, the build stops and the runtime image is never created.

### `main.py`

Same app as Module 3 (includes `/`, `/health`, and `/count`).

### Docker commands

```bash
# Build the image — pytest runs automatically inside the builder stage
# The build fails here if any test fails; no image is produced
cd 4-multi-stage-builds
docker build -t hello-api:multistage .

# Run the container, mapping host port 8000 to container port 8000
docker run -p 8000:8000 hello-api:multistage
```

**What runs inside the container (`CMD`):**
```
uvicorn main:app --host 0.0.0.0 --port 8000
```
Only the runtime stage's `CMD` matters here — the builder stage has no `CMD` because it is never run directly. The runtime image ships only `main.py` and the production packages; `pytest`, `httpx`, and `test_main.py` are not present.

---

## Module 5 — Docker Compose

**Concept:** Most real applications need more than one container. Docker Compose lets you define, wire, and start a multi-container stack from a single `compose.yaml` file. Services communicate using their service names as hostnames — Docker's internal DNS resolves them automatically.

```
5-docker-compose/
├── compose.yaml      # Defines the api and redis services
├── Dockerfile        # Multi-stage build using uv for dependency management
├── main.py           # FastAPI app — /count now stores its counter in Redis
├── pyproject.toml    # Project metadata and dependency declarations
├── uv.lock           # Locked dependency tree (generated by uv)
├── .python-version   # Pins Python 3.12 for uv
└── .dockerignore     # Files excluded from the Docker build context
```

### `compose.yaml`

```yaml
name: hello-api

services:
  redis:
    image: redis:7-alpine
    command: redis-server --appendonly yes   # enables write-ahead logging for durability
    volumes:
      - redis-data:/data

  api:
    build: .
    ports:
      - "${API_PORT:-8000}:8000"
    environment:
      - REDIS_HOST=redis                     # "redis" resolves to the redis container
    depends_on:
      - redis

volumes:
  redis-data:
```

- `redis` runs the official Redis 7 Alpine image. `--appendonly yes` makes Redis persist its data to disk so the counter survives Redis restarts.
- `api` is built from the local `Dockerfile`. It listens on port 8000 inside the container, mapped to `API_PORT` on the host (defaults to 8000).
- `depends_on` ensures Redis starts before the API container.
- `redis-data` is a named volume mounted at `/data` inside Redis, which is where Redis writes its AOF (append-only file).

### `Dockerfile`

```dockerfile
FROM python:3.12-slim AS builder

COPY --from=ghcr.io/astral-sh/uv:0.13.6 /uv /usr/local/bin/uv

WORKDIR /app
ENV UV_PROJECT_ENVIRONMENT=/opt/venv

COPY pyproject.toml uv.lock ./
RUN uv sync --frozen --no-dev --no-install-project   # install deps from lockfile

COPY . .
ENV PATH="/opt/venv/bin:$PATH"

EXPOSE 8000
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

Uses [uv](https://github.com/astral-sh/uv) instead of `pip` for fast, reproducible installs. `--frozen` enforces the lockfile exactly. `pyproject.toml` and `uv.lock` are copied before the app code so dependency installation is cached separately from code changes.

### `main.py`

Replaces the file-based counter from Module 3 with a Redis-backed one:

| Endpoint | What it does |
|---|---|
| `GET /` | Returns a hello message |
| `GET /health` | Returns `{"status": "ok"}` |
| `GET /count` | Calls `INCR hits` on Redis and returns the new value |

Redis connection is configured via `REDIS_HOST` (defaults to `localhost`) and `REDIS_PORT` (defaults to `6379`). If Redis is unreachable, `/count` returns HTTP 503.

### `pyproject.toml`

Declares the project and its three dependencies:

```
fastapi>=0.115
uvicorn>=0.30
redis>=5.0
```

### `uv.lock`

The fully-resolved dependency tree generated by `uv`. Guarantees every build installs the exact same versions. Committed to source control. Never edit by hand — run `uv lock` to regenerate.

### `.python-version`

Contains `3.12`. Used by `uv` to select the right Python interpreter.

### `.dockerignore`

Excludes `.venv`, `__pycache__`, `*.pyc`, `.git`, `.env`, `compose.yaml`, `Dockerfile`, and `.dockerignore` from the build context. Keeps the context small and prevents local environment files from leaking into the image.

### Docker commands

```bash
# Start the full stack (builds the api image, pulls redis:7-alpine)
cd 5-docker-compose
docker compose up --build

# Start in detached mode (runs in the background)
docker compose up --build -d

# Override the host port (default is 8000)
API_PORT=9000 docker compose up --build

# View running containers and their status
docker compose ps

# Tail logs from both services
docker compose logs -f

# Stop containers but keep the redis-data volume (counter preserved)
docker compose down

# Stop containers AND delete the volume (counter resets to 0)
docker compose down -v
```

**What runs inside each container (`CMD`):**

| Service | CMD |
|---|---|
| `api` | `uvicorn main:app --host 0.0.0.0 --port 8000` |
| `redis` | `redis-server --appendonly yes` (overrides the image default via `command:` in compose.yaml) |

The `api` CMD starts the FastAPI hit-counter. The `redis` command enables append-only persistence so the counter survives Redis restarts.

---

## Module 6 — Telecom RAG System

**Concept:** A production-style Retrieval-Augmented Generation pipeline split across three containers. Each service has a single responsibility and communicates with the others over Docker's internal network.

```
6-telecom-rag/
├── compose.yaml              # CPU stack: embeddings + chroma + rag-app
├── compose.gpu.yaml          # Override that swaps embeddings to a CUDA build
├── make_tickets.py           # Script to seed the local SQLite ticket database
├── .gitignore                # Ignores .env, *.db, .venv, __pycache__
│
├── embedding-service/        # Service 1: HTTP embedding API
│   ├── Dockerfile            # CPU build — downloads model at build time
│   ├── Dockerfile.gpu        # GPU build — uses pytorch/pytorch CUDA base image
│   ├── main.py               # FastAPI app exposing /embed and /health
│   ├── pyproject.toml        # Dependencies: fastapi, uvicorn, sentence-transformers, torch (CPU)
│   ├── uv.lock               # Locked dependency tree
│   ├── .python-version       # Pins Python 3.12
│   └── .dockerignore         # Excludes .venv, __pycache__, secrets, build files
│
└── rag-app/                  # Service 2 (Streamlit UI) + Service 3 (ChromaDB) are defined in compose.yaml
    ├── Dockerfile            # Builds the Streamlit + LangChain app
    ├── pyproject.toml        # Dependencies: langchain stack, chromadb, streamlit, groq, etc.
    ├── uv.lock               # Locked dependency tree
    ├── .python-version       # Pins Python 3.11
    ├── .env.example          # Template for required secrets
    ├── .dockerignore         # Excludes .venv, __pycache__, secrets, build files
    ├── Data/
    │   ├── faq.csv           # FAQ question/answer pairs used as a knowledge source
    │   ├── telecom_guide.pdf # PDF guide chunked and stored as a knowledge source
    │   └── tickets.db        # SQLite database of support tickets (created by make_tickets.py)
    └── src/
        ├── app.py            # Streamlit chat UI
        ├── main.py           # CLI entry point (interactive terminal chatbot)
        ├── rag_chain.py      # Builds the LangChain RAG chain (retriever → prompt → LLM → parser)
        ├── retriever.py      # Merged retriever across faq, tickets, and guides collections
        ├── remote_embeddings.py  # LangChain Embeddings subclass that calls the embedding service over HTTP
        └── ingest/
            ├── tickets.py    # Ingests resolved tickets from tickets.db into ChromaDB
            ├── faq.py        # Ingests faq.csv into ChromaDB
            └── pdf.py        # Loads, chunks, and ingests telecom_guide.pdf into ChromaDB
```

### Architecture

```
User
 │
 ▼
┌──────────────────────────────────────────┐
│  rag-app  (Streamlit · port 8501)         │
│  LangChain RAG chain                      │
│  LLM: Groq API (openai/gpt-oss-120b)      │
└──────────┬───────────────────┬────────────┘
           │                   │
           ▼                   ▼
┌──────────────────┐  ┌────────────────────┐
│   embeddings     │  │      chroma        │
│   FastAPI        │  │  ChromaDB          │
│   all-MiniLM-L6  │  │  vector store      │
│   port 8001      │  │  port 8000         │
└──────────────────┘  └────────────────────┘
```

### Services

| Service | Image | Memory | Port | Role |
|---|---|---|---|---|
| `embeddings` | `telecom-embedding:cpu` | 3 GB | 8001 (internal) | Embeds text via `all-MiniLM-L6-v2` |
| `chroma` | `chromadb/chroma:latest` | — | 8000 (internal) | Stores and retrieves embedding vectors |
| `rag-app` | `telecom-rag-app:v1` | 2 GB | 8501 (exposed) | Streamlit UI + RAG chain |

---

### `compose.yaml`

Wires all three services:

- `embeddings` is built from `./embedding-service`. The `chroma-data` volume persists vector data between restarts.
- `chroma` runs the official ChromaDB image with a named volume at `/chroma/chroma`.
- `rag-app` is built from `./rag-app`. It reads `GROQ_API_KEY` from `./rag-app/.env` and receives `EMBEDDING_SERVICE_URL`, `CHROMA_HOST`, and `CHROMA_PORT` as environment variables. `depends_on` ensures embeddings and chroma start first.

### `compose.gpu.yaml`

A Compose override file. When merged with `compose.yaml`, it replaces the `embeddings` service with the CUDA build: uses `Dockerfile.gpu`, sets `DEVICE=cuda`, raises the memory limit to 6 GB, and requests all available NVIDIA GPUs via the `deploy.resources` block.

### `make_tickets.py`

A one-time setup script run on the host (not inside a container). Creates `rag-app/data/tickets.db` (SQLite) and inserts four sample support tickets:

| Issue | Category | Status |
|---|---|---|
| SIM not detected | Device | resolved |
| Roaming charge while bundle active | Billing | resolved |
| Cannot enable Wi-Fi calling | Network | resolved |
| Slow mobile data in the evening | Network | open |

Only `resolved` tickets are ingested into ChromaDB (the ingest script filters by status).

### `.gitignore`

Ignores `.env` (secrets), `*.db` (the SQLite file created by `make_tickets.py`), `.venv/`, and `__pycache__/`.

---

### `embedding-service/`

#### `main.py`

FastAPI app with two endpoints:

| Endpoint | What it does |
|---|---|
| `GET /health` | Returns `{"status": "ok", "model": "<name>", "device": "<cpu/cuda>"}` |
| `POST /embed` | Accepts `{"texts": [...]}`, returns `{"embeddings": [[...], ...], "dim": N}` |

The `SentenceTransformer` model is loaded once at startup and reused for every request. The model name and device are configurable via `EMBED_MODEL` and `DEVICE` environment variables.

#### `Dockerfile` (CPU)

- Base: `python:3.12-slim`
- Copies `uv` from its official image for fast, cached dependency installs
- Downloads the `all-MiniLM-L6-v2` model weights from Hugging Face at build time (cached in `/models`), so the container starts immediately without a first-request download delay
- Installs dependencies from `uv.lock` with `--mount=type=cache` for layer caching
- Serves on port 8001

#### `Dockerfile.gpu`

- Base: `pytorch/pytorch:2.14.1-cuda12.6-cudnn9-runtime` (~2.5 GB vs ~200 MB for CPU)
- Same model pre-download step
- Creates a venv with `--system-site-packages` so the container's PyTorch CUDA build is reused; installs the remaining packages without reinstalling torch
- Sets `DEVICE=cuda` by default

#### `pyproject.toml`

```
fastapi>=0.115
uvicorn>=0.30
sentence-transformers>=3.0
torch>=2.4   (CPU-only index configured under [tool.uv.sources])
```

The `[tool.uv.sources]` section points `torch` to `https://download.pytorch.org/whl/cpu`, pulling the ~200 MB CPU wheel instead of the ~2.5 GB CUDA wheel for the CPU build.

---

### `rag-app/`

#### `src/app.py`

The Streamlit chat UI. Key behaviours:
- Loads `GROQ_API_KEY` from `.env` via `python-dotenv`
- Calls `build_chain()` once at startup and caches it with `@st.cache_resource`
- Sidebar shows eight pre-written sample questions as clickable buttons
- Chat input or sidebar button click triggers `chain.stream(question)`, streaming the LLM response token by token
- A "Clear conversation" button in the sidebar resets the message history

#### `src/main.py`

A terminal CLI alternative to the Streamlit UI. Runs a `while True` loop, reads a question from stdin, streams the RAG chain's response to stdout. Exit with `quit`, `exit`, or `q`.

#### `src/rag_chain.py`

Builds and returns a LangChain LCEL chain:

```
retriever (merged across faq + tickets + guides)
  → _format_docs (formats docs with [SOURCE] headers)
  → ChatPromptTemplate (system prompt + human question)
  → ChatGroq (openai/gpt-oss-120b, temperature=0)
  → StrOutputParser
```

The system prompt instructs the LLM to answer only from the retrieved context and to direct the customer to call 611 or use the MyTelecom app if the context is insufficient.

#### `src/retriever.py`

Builds a merged retriever by connecting to ChromaDB over HTTP (`CHROMA_HOST`, `CHROMA_PORT`) and querying three collections in parallel:

| Collection | k (top results) | Source |
|---|---|---|
| `faq` | 3 | FAQ entries from `faq.csv` |
| `tickets` | 3 | Resolved support tickets from `tickets.db` |
| `guides` | 3 | Chunked pages from `telecom_guide.pdf` |

Returns a combined list of up to 9 documents for each query. Uses `RemoteEmbeddings` to embed the query via the embedding service container.

#### `src/remote_embeddings.py`

A LangChain `Embeddings` subclass that delegates embedding to the `embeddings` container rather than loading a model locally. Calls `POST /embed` on the embedding service over HTTP. Implements both `embed_documents` (batched) and `embed_query`. Configured via the `EMBEDDING_SERVICE_URL` environment variable (defaults to `http://localhost:8001`).

#### `src/ingest/tickets.py`

Reads all `resolved` tickets from `rag-app/Data/tickets.db`, formats each as a LangChain `Document` (`Issue / Description / Resolution`), embeds them via `RemoteEmbeddings`, and stores them in the `tickets` collection in ChromaDB.

Run after the stack is up:
```bash
docker compose run --rm rag-app python -m src.ingest.tickets
```

#### `src/ingest/faq.py`

Reads `rag-app/Data/faq.csv` (columns: `id`, `question`, `answer`, `category`), formats each row as `Q: ...\nA: ...`, and stores it in the `faq` collection in ChromaDB.

Run after the stack is up:
```bash
docker compose run --rm rag-app python -m src.ingest.faq
```

#### `src/ingest/pdf.py`

Loads `rag-app/Data/telecom_guide.pdf` using `PyPDFLoader`, splits it into chunks of 600 characters with 100-character overlap using `RecursiveCharacterTextSplitter`, and stores the chunks in the `guides` collection in ChromaDB.

Run after the stack is up:
```bash
docker compose run --rm rag-app python -m src.ingest.pdf
```

#### `Data/faq.csv`

A CSV of frequently asked questions and answers used as one of the three RAG knowledge sources. Columns: `id`, `question`, `answer`, `category`.

#### `Data/telecom_guide.pdf`

A telecom support guide (17 KB) used as the PDF knowledge source. Chunked at ingest time.

#### `Data/tickets.db`

SQLite database created by `make_tickets.py`. Contains the `tickets` table. Gitignored — regenerate with `python make_tickets.py` if missing.

#### `Dockerfile`

```dockerfile
FROM python:3.12-slim
# copies uv, installs deps from uv.lock, copies source
CMD ["streamlit", "run", "src/app.py", "--server.address=0.0.0.0", "--server.port=8501", "--server.headless=true"]
```

Runs Streamlit in headless mode (no browser auto-open) bound to all interfaces.

#### `.env.example`

```
GROQ_API_KEY=your_groq_api_key_here
```

Copy to `.env` and fill in your key before starting the stack.

---

### Setup and run (Module 6)

**1. Seed the ticket database**

```bash
cd 6-telecom-rag
python make_tickets.py
```

Creates `rag-app/Data/tickets.db` with the four sample tickets.

**2. Create your `.env` file**

```bash
cp rag-app/.env.example rag-app/.env
# edit rag-app/.env and set GROQ_API_KEY
```

**3. Start the stack (CPU)**

```bash
cd 6-telecom-rag
docker compose up --build

# Start in detached mode
docker compose up --build -d

# Tail logs from all three services
docker compose logs -f

# Tail logs from a single service
docker compose logs -f embeddings
docker compose logs -f rag-app
```

**4. Ingest knowledge sources into ChromaDB**

Run each ingest script once after the stack is up. Run them in this order:

```bash
docker compose run --rm rag-app python -m src.ingest.tickets
docker compose run --rm rag-app python -m src.ingest.faq
docker compose run --rm rag-app python -m src.ingest.pdf
```

**5. Open the app**

Go to `http://localhost:8501`. Click a question in the sidebar or type your own.

**Start with GPU**

```bash
docker compose -f compose.yaml -f compose.gpu.yaml up --build
```

The CUDA image is ~2.5 GB vs ~200 MB for CPU, so the first build takes longer.

**Stop and clean up**

```bash
docker compose down        # stop containers, keep chroma-data volume
docker compose down -v     # also delete stored vectors (requires re-ingestion)
```

**What runs inside each container (`CMD`):**

| Service | CMD |
|---|---|
| `embeddings` | `uvicorn main:app --host 0.0.0.0 --port 8001` |
| `chroma` | Defined internally by the `chromadb/chroma` image — starts the ChromaDB HTTP server on port 8000 |
| `rag-app` | `streamlit run src/app.py --server.address=0.0.0.0 --server.port=8501 --server.headless=true` |

The embedding service starts Uvicorn on port 8001. The rag-app starts Streamlit in headless mode (no browser auto-open) on port 8501, bound to all interfaces so it's reachable from the host.

---

## Learning Path

| Module | Concept introduced |
|---|---|
| 0 | Python app without Docker |
| 1 | Writing your first Dockerfile |
| 2 | Layer caching and instruction order |
| 3 | Volumes and persistent data |
| 4 | Multi-stage builds and build-time testing |
| 5 | Docker Compose and multi-container networking |
| 6 | Real-world multi-service architecture with RAG |
