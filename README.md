# Multimodal RAG

A document intelligence system for contracts, invoices, policies and manuals. It ingests PDFs, including scans and pages whose numbers exist only in a chart, extracts and validates their fields, and answers questions about them with page-level citations.

Simple questions go to hybrid search with re-ranking and linked-document expansion. Questions that need counting, comparison or several documents go to an agent with a fixed set of tools, including read-only SQL. The agent can propose an action, such as disputing an invoice, but only a person can approve it.

The Python package and command line tool are called `docintel`. The same code runs on one machine with no API key, or on AWS.

## Contents

- [Features](#features)
- [Architecture](#architecture)
- [Getting started](#getting-started)
- [Usage](#usage)
- [Configuration](#configuration)
- [Evaluation](#evaluation)
- [Deploying to AWS](#deploying-to-aws)
- [Operations](#operations)
- [Security](#security)
- [Development](#development)

## Features

| Area | What it does |
|---|---|
| Multimodal ingestion | Reads the PDF text layer, uses OCR for scanned pages, and sends charts and photos inside a page to a vision model or LlamaParse |
| Structured extraction | Classifies each document and fills a typed schema: invoice, contract, amendment or policy |
| Validation | Checks invoice arithmetic, dates and required fields in code, and routes failures to a review screen |
| Document graph | Links amendments to contracts, invoices to contracts, and new policies to the ones they replace |
| Retrieval | Eight interchangeable strategies, from plain vector search to corrective RAG |
| Agentic RAG | A LangGraph router and a step-limited agent with six tools, including validated text-to-SQL |
| Grounded answers | Verifies every citation and flags numbers that do not appear in the cited sources |
| Multi-tenancy | Isolates companies with PostgreSQL row-level security |
| Operations | Per-request traces, cost tracking, rate limits, a daily budget, a semantic cache and optional Langfuse export |

## Architecture

### Overview

Ingestion and question answering are separate paths that share one database. Ingestion is slow and bursty, so it runs behind a queue. Question answering is interactive and streams its response.

```mermaid
flowchart LR
    U([Upload]) --> ST[(Object store)] --> Q[[Job queue]] --> W[Worker<br/>parse, extract, embed, link] --> DB[(PostgreSQL<br/>text, vectors, fields, links)]
    A([Question]) --> G[Auth, rate limit<br/>and cache] --> R{Router}
    R -->|lookup| S[Retrieve<br/>and re-rank]
    R -->|analysis| AG[Agent<br/>with tools]
    DB --> S
    DB --> AG
    S --> C[Check citations<br/>and numbers] --> O([Answer])
    AG --> C
    AG -.->|proposes an action| H([Human approval])
```

Every call to a language model, in either path, goes through one gateway.

| Component | Location | Responsibility |
|---|---|---|
| Web app and API | `api/`, `static/` | FastAPI routes, server-sent events and a single-page UI |
| Document service | `ingestion/service.py` | Upload links, deduplication by SHA-256, listing and deletion |
| Worker | `ingestion/worker.py` | Takes jobs from the queue and decides between retry and failure |
| Pipeline | `ingestion/pipeline.py` | Runs the ingestion stages for one document |
| Retriever | `retrieval/` | Vector search, keyword search, fusion, re-ranking and link expansion |
| Assistant | `assistant.py` | Entry point for every question: validation, cache, routing and tracing |
| Agent | `agents/` | LangGraph workflow, tools and SQL validation |
| Model gateway | `models/gateway.py` | The only path to a language model: retries, fallback, budget and cost |
| Composition root | `container.py` | Reads the settings and chooses every concrete implementation |

### Ports and adapters

Business code depends on the protocols in `ports.py`. `container.py` selects the implementations from configuration, so changing infrastructure does not change the pipeline, the retriever or the agent.

| Port | Setting | Local default | Alternatives |
|---|---|---|---|
| Object store | `STORAGE` | `local` (folder) | `s3` |
| Job queue | `QUEUE` | `postgres` (table) | `sqs` |
| OCR for scanned pages | `OCR` | `tesseract` | `textract`, `llamaparse` |
| Reader for charts and photos | `FIGURES` | `off` | `model`, `llamaparse` |
| Embeddings | `EMBEDDER` | `fastembed` (bge-small-en-v1.5) | `openai`, `bedrock`, `hash` (tests) |
| Re-ranker | `RERANKER` | `cross-encoder` (MiniLM) | `llm`, `none` |
| Language model | `MODEL` | `offline` (rules) | Any LangChain provider: OpenAI, Anthropic, Bedrock, Ollama |

The database is PostgreSQL 17 with pgvector locally and Aurora PostgreSQL on AWS.

### Ingestion pipeline

1. **Upload.** The client registers a file with its name, size and SHA-256, and receives a signed link that is valid for five minutes and for that file only. Uploading the same file twice returns the existing document.
2. **Parse.** The text layer is used when a page has one. Headings and tables are rebuilt as Markdown. A page without text goes to OCR. Pictures that cover 8% to 90% of a page are cropped and sent to the figure reader, and the result is inserted where the picture stands. Near-white and tiny text is removed and reported, because it is a common way to hide instructions for a model.
3. **Understand.** A model classifies the document and fills the schema for its type. Code then scores each field by evidence: 1.0 if the value is printed in the document, 0.9 if any page was read from an image, and 0.3 if it cannot be found.
4. **Chunk and embed.** Chunks follow section headings, never split a table and never cross a page. Each one starts with a line that identifies its document, such as *Contract between Halvern Robotics and Calder Freight, effective 2025-03-01*.
5. **Save and link.** Chunks, vectors, fields and links are replaced in one transaction, so reprocessing a document is safe.

Each stage starts only from an allowed state:

```mermaid
stateDiagram-v2
    [*] --> uploading
    uploading --> queued: file arrived
    queued --> parsing
    parsing --> understanding
    understanding --> indexing
    indexing --> ready
    indexing --> needs_review: a check failed
    needs_review --> ready: reviewer approved
    parsing --> failed
    understanding --> failed
    indexing --> failed
    failed --> queued: reprocess
    ready --> queued: reprocess
```

Documents in `needs_review` are searchable while they wait.

**Failure handling.** A damaged, locked or oversized file fails immediately with a reason. Temporary errors are retried after 5 and 10 seconds, for three attempts in total. A received job is hidden rather than deleted, so if a worker dies, another one picks the job up after two minutes (six on AWS). Attempts are counted when a job is received, so a file that crashes the worker also runs out of attempts.

### Retrieval

The default strategy is `advanced`:

1. Run vector search (HNSW, cosine) and keyword search (PostgreSQL full text, GIN).
2. Merge both lists with reciprocal rank fusion and keep 20 candidates.
3. Boost documents from suppliers named in the question, and exclude superseded policies.
4. Re-rank the candidates against the question and keep the best five.
5. For every contract found, follow the document graph and add the closest passages from its amendments.

| Strategy | Method |
|---|---|
| `naive` | Fixed-size chunks and vector search only. The baseline |
| `hybrid` | Vector and keyword search with rank fusion |
| `rerank` | `hybrid`, then a second model reorders the candidates |
| `multi_query` | Rephrases the question several ways and fuses the results |
| `hyde` | Searches with a generated hypothetical answer |
| `advanced` | `rerank` plus supplier and version filters and linked amendments |
| `corrective` | `advanced`, then grades the sources and searches again if they are weak |
| `long_context` | Skips search and sends the library to the model, up to 400,000 characters |

The document graph is stored in the PostgreSQL table `links`, with three relations: `amends`, `replaces` and `billed_under`. There is no separate graph database.

**Planned: BM25.** Keyword results are currently ranked with PostgreSQL's `ts_rank_cd`, which gives rare terms no extra weight. BM25 ranking will be implemented in a future branch. The change is limited to the keyword search step (`Search.by_words` in `retrieval/search.py`) and its index, because rank fusion combines positions rather than scores.

### Routing and the agent

```mermaid
flowchart LR
    S([Question]) --> R{Route}
    R -->|lookup| L[Retrieve and answer] --> E([Answer])
    R -->|analysis| T[Think]
    T -->|tool call| A[Act] --> T
    T -->|done or step limit| C[Check numbers] --> E
```

The router sends questions that are answered in one or two places to a single search. Everything else goes to the agent, which loses access to its tools after `AGENT_MAX_STEPS` and must answer with what it has.

| Tool | Purpose |
|---|---|
| `search_documents` | Search contracts, policies and manuals |
| `find_invoices` | Get invoices with their lines, totals and validation issues |
| `contract_terms` | Get terms and prices as they stood on a date, with amendments applied |
| `query_records` | Run one read-only `SELECT` to count, sum, rank or compare |
| `calculate` | Evaluate arithmetic |
| `propose_action` | Request approval to dispute or approve an invoice |

Tools are bound to the signed-in user when they are created, so the model has no parameter for choosing a tenant.

**SQL safety.** Model-written SQL is parsed before it runs. Only a single `SELECT` over four views (`invoices`, `invoice_lines`, `contracts`, `contract_prices`) and recognized functions is allowed. The query then runs as a read-only role, in a read-only transaction, with a three-second timeout and a 50-row limit. Row-level security still applies.

**Answer checks.** Citation markers must point to a real source. Numbers of 10 or more that appear in neither the evidence nor the question produce a warning. If the sources do not contain the answer, the system says so.

### Data model

| Table | Contents | Tenant isolated |
|---|---|---|
| `documents` | File metadata, status, type, supplier and version state | Yes |
| `chunks` | Text, context line, section, page, embedding and full-text index | Yes |
| `extractions` | Extracted fields, confidence, issues and reviewer | Yes |
| `links` | Relations between documents | Yes |
| `approvals` | Proposed actions and decisions | Yes |
| `traces` | Spans, latency and cost of each question | Yes |
| `answer_cache` | Reusable answers, keyed by library version | Yes |
| `jobs`, `buckets`, `spend` | Queue, rate limits and daily spend | No, shared counters |

## Getting started

### Prerequisites

| Tool | Purpose | Windows | macOS |
|---|---|---|---|
| [uv](https://docs.astral.sh/uv/getting-started/installation/) | Python and dependencies | `winget install astral-sh.uv` | `brew install uv` |
| [Docker](https://docs.docker.com/get-started/get-docker/) | PostgreSQL with pgvector | Docker Desktop | Docker Desktop |
| [Tesseract](https://tesseract-ocr.github.io/tessdoc/Installation.html) | OCR for scanned pages | `winget install UB-Mannheim.TesseractOCR` | `brew install tesseract` |

Python 3.12 or later is required. uv installs the pinned version (3.13) if it is missing. On Windows, add the Tesseract folder, normally `C:\Program Files\Tesseract-OCR`, to `PATH` and open a new terminal. Check it with `tesseract --version`.

### Install

These commands work in PowerShell, Bash and Zsh.

```bash
git clone https://github.com/SudiSenAI/Multimodal-RAG.git
cd Multimodal-RAG
uv sync --all-extras
cp .env.example .env
```

Skip the last command if you already have a `.env` file, because it overwrites it.

### Run

Start the database, create the tables, load the sample documents and start the app:

```bash
docker compose up -d --wait
uv run docintel migrate
uv run docintel load
uv run docintel serve
```

Loading prints one dot per document and should end with:

```text
halvern: 15 documents, 14 ready, 1 needs review
osterly: 1 documents, 1 ready
```

One invoice needs review because its total is deliberately wrong. The first run also downloads the local embedding and re-ranking models.

Open <http://localhost:8000>, sign in as **Halvern Robotics** and ask:

> Dispute invoice INV-2098 if it is overcharged.

The agent compares the invoice with the amended contract price, finds a $720.00 overcharge before surcharge, and places a dispute in **Review** for approval.

### Use a real model

`MODEL=offline` uses a rule-based stand-in. It exercises the whole system at no cost, but its answers do not represent real quality. To use a hosted or local model, set `MODEL` and the key for its provider in `.env`, then restart the app:

```dotenv
MODEL=openai:gpt-6-luna
OPENAI_API_KEY=<your key>

# Optional: read charts and photos with the same model. It must accept images.
FIGURES=model
```

| Provider | `MODEL` format | Credentials |
|---|---|---|
| OpenAI | `openai:<model id>` | `OPENAI_API_KEY` |
| Anthropic | `anthropic:<model id>` | `ANTHROPIC_API_KEY` |
| Amazon Bedrock | `bedrock_converse:<model id>` | AWS credentials |
| Ollama | `ollama:<model>` | None |

Extraction happens during ingestion, so run `uv run docintel load --again` to process loaded documents with the new model.

> [!IMPORTANT]
> The daily budget only counts models that are listed in `src/docintel/models/prices.py`. A model that is not listed is recorded as costing $0 and never triggers the limit. Add its price before you rely on `DAILY_BUDGET_USD`.

### Stop and reset

```bash
docker compose down
```

Add `-v` to delete the database as well. Uploaded files are stored separately, in `data/uploads/`.

## Usage

### Web app

| Tab | Purpose |
|---|---|
| Ask | Ask questions, see sources and agent steps, and compare strategies side by side (Shift-click) |
| Library | Upload PDFs, follow their status, and inspect fields, chunks and pages |
| Review | Correct extracted fields, and approve or reject proposed actions |
| Quality | View saved evaluation results |
| Operations | View traces, latency, spend and the active configuration |

There are two roles. An `analyst` can upload, read and ask. A `reviewer` can also approve, correct, reprocess and delete.

### Command line

| Command | Purpose |
|---|---|
| `docintel migrate` | Create or update the database schema |
| `docintel load [core\|library\|real]` | Ingest a sample pack. `--again` reprocesses, `--workers N` sets parallelism |
| `docintel ask "<question>"` | Ask a question. Options: `--strategy`, `--tenant`, `--trace` |
| `docintel serve [--port N]` | Run the web app with a built-in worker |
| `docintel worker` | Run an additional worker |
| `docintel eval` | Score strategies on the golden set. Options: `--strategies`, `--gate` |

Run each one with `uv run`, for example:

```bash
uv run docintel ask "What is the current notice period for Calder Freight?" --strategy advanced --trace
```

### HTTP API

Interactive documentation is at <http://localhost:8000/docs>. All routes under `/api` need a bearer token except `/api/start`, `/api/strategies` and `/api/sign-in`. Tokens last 12 hours.

| Method | Path | Purpose |
|---|---|---|
| `POST` | `/api/sign-in` | Get a token |
| `POST` | `/api/documents` | Register a file and get an upload link |
| `GET` | `/api/documents`, `/api/documents/{id}` | List documents, or get one with its fields and chunks |
| `GET` | `/api/documents/{id}/file`, `/api/documents/{id}/pages/{page}` | Download the PDF, or one page as PNG |
| `POST` | `/api/documents/{id}/reprocess` | Process again (reviewer) |
| `DELETE` | `/api/documents/{id}` | Delete a document and everything derived from it (reviewer) |
| `POST` | `/api/ask` | Ask a question and stream the answer |
| `GET` | `/api/strategies` | List retrieval strategies |
| `GET` | `/api/reviews` | List documents and actions that wait for a person |
| `POST` | `/api/reviews/{id}` | Save corrections and mark as ready (reviewer) |
| `POST` | `/api/approvals/{id}/{approve\|reject}` | Decide on a proposed action (reviewer) |
| `GET` | `/api/traces`, `/api/traces/{id}`, `/api/ops`, `/api/evals` | Traces, operational metrics and evaluation results |
| `GET` | `/healthz`, `/readyz` | Liveness, and readiness including the database |

`/api/ask` returns server-sent events of type `step`, `token`, `answer` or `error`. The `answer` event contains the full result with citations, warnings, cost and trace ID.

```bash
TOKEN=$(curl -s -X POST http://localhost:8000/api/sign-in \
  -H "Content-Type: application/json" \
  -d '{"tenant": "halvern", "role": "reviewer"}' | jq -r .token)

curl -N -X POST http://localhost:8000/api/ask \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"question": "What does error E-417 mean?"}'
```

### Sample data

| Pack | Contents | Tenant |
|---|---|---|
| `core` | 16 fictional documents: contracts, an amendment, invoices, policies, a manual and a scan | `halvern`, `osterly` |
| `library` | 40 supplier agreements and 240 invoices, plus the Halvern core documents | `halvern-full` |
| `real` | 24 contracts from public US filings | `real` |

`data/samples/extra/` holds two more files to upload by hand: a service report whose figures exist only in a chart, and a delivery note with a hidden prompt injection.

The `core` and `library` packs are regenerated with `scripts/make_samples.py` and `scripts/make_library.py`. The `real` pack is downloaded with `scripts/get_real_contracts.py`.

## Configuration

Settings come from environment variables or `.env`. The full list is in `src/docintel/config.py`.

| Variable | Default | Description |
|---|---|---|
| **Models** | | |
| `MODEL` | `offline` | Main model, as `<provider>:<model id>` |
| `SMALL_MODEL` | same as `MODEL` | Model for classification, routing, grading and re-ranking |
| `FALLBACK_MODEL` | none | Used when the main model keeps failing |
| **Adapters** | | |
| `STORAGE`, `QUEUE` | `local`, `postgres` | `s3` requires `QUEUE=sqs` |
| `OCR`, `FIGURES` | `tesseract`, `off` | Readers for scanned pages and for pictures |
| `LLAMAPARSE_TIER` | `cost_effective` | LlamaParse quality tier. Needs `LLAMA_CLOUD_API_KEY` |
| `EMBEDDER`, `EMBED_DIM` | `fastembed`, `384` | Embedding provider and vector size |
| `RERANKER` | `cross-encoder` | `cross-encoder`, `llm` or `none` |
| **Database** | | |
| `DATABASE_URL` | local, role `docintel_app` | Connection for the application |
| `ADMIN_DATABASE_URL` | local, role `postgres` | Connection for migrations |
| `DATABASE_IAM` | `false` | Sign in to Aurora with IAM tokens |
| **Ingestion** | | |
| `MAX_UPLOAD_MB`, `MAX_PAGES` | `20`, `100` | File limits |
| `MAX_ATTEMPTS` | `3` | Attempts before a document fails |
| `REVIEW_BELOW` | `0.8` | Required fields under this confidence need review |
| **Retrieval and agent** | | |
| `DEFAULT_STRATEGY` | `advanced` | Strategy for routed lookups |
| `TOP_K`, `CANDIDATES` | `5`, `20` | Chunks kept, and candidates before re-ranking |
| `AGENT_MAX_STEPS` | `8` | Agent step limit |
| **Protection** | | |
| `AUTH_SECRET` | `change-me-in-production` | Signs session tokens and upload links |
| `ACCESS_CODE` | none | Code required at sign-in |
| `REQUESTS_PER_MINUTE` | `20` | Question limit per user |
| `DAILY_BUDGET_USD` | `1.00` | Daily language model spend across all users |
| `CACHE_ENABLED`, `CACHE_SIMILARITY` | `true`, `0.97` | Semantic answer cache |
| **Integrations** | | |
| `AWS_REGION`, `S3_BUCKET`, `SQS_QUEUE_URL` | `us-east-1`, none, none | AWS resources |
| `LANGFUSE_PUBLIC_KEY`, `LANGFUSE_SECRET_KEY`, `LANGFUSE_BASE_URL` | none, none, Langfuse Cloud | Trace export |

Vectors from different models cannot be compared, and the vector size is fixed when the tables are created. After changing `EMBEDDER` or `EMBED_DIM`, create a new database and load the documents again.

## Evaluation

The golden set has 39 questions with known answers, including questions that must be refused and questions that probe tenant isolation. Retrieval and answers are scored separately, in code.

```bash
uv run docintel eval --strategies naive,advanced,auto
uv run docintel eval --strategies advanced --gate
```

Both need the `core` pack. With `--gate`, the command fails if recall is below 90%, if field accuracy is below 95%, or if one tenant's data reaches another. It works with the offline model, so CI runs it at no cost.

**Answer quality.** Recorded in December 2026 with `openai:gpt-6-luna` on the `core` pack.

| Strategy | Correct | Recall | MRR | Median latency | Cost per 1,000 questions |
|---|---|---|---|---|---|
| `naive` | 90% | 95% | 0.78 | 0.9 s | $0.10 |
| `hybrid` | 90% | 97% | 0.84 | 0.8 s | $0.09 |
| `rerank` | 95% | 100% | 0.98 | 1.6 s | $0.09 |
| `multi_query` | 92% | 100% | 0.98 | 2.9 s | $0.13 |
| `hyde` | 90% | 97% | 0.95 | 2.5 s | $0.12 |
| `advanced` | 92% | 100% | 1.00 | 1.5 s | $0.09 |
| `corrective` | 92% | 100% | 1.00 | 2.3 s | $0.20 |
| `long_context` | 100% | n/a | n/a | 0.8 s | $0.95 |
| `auto` (router and agent) | 100% | n/a | n/a | 1.9 s | $0.16 |

One question is worth 2.6 points, so differences of a few points are not meaningful. The system was also tuned against these questions, so expect lower scores on new ones.

**Retrieval at scale.** Share of questions with the right page in the top five, and in first place in brackets. Reproduce it with `uv run python scripts/scale_test.py` after loading all three packs.

| Strategy | 4 contracts | 44 contracts, 246 invoices | 24 public contracts |
|---|---|---|---|
| `naive` | 75% (50%) | 55% (34%) | 30% (4%) |
| `hybrid` | 100% (88%) | 70% (59%) | 83% (13%) |
| `rerank` | 100% (88%) | 91% (64%) | 91% (70%) |
| `advanced` | 100% (88%) | 98% (64%) | 91% (70%) |

Raw results are in `data/evals/`.

## Deploying to AWS

The deployment is serverless and has no VPC, NAT gateway or load balancer. Aurora pauses after five idle minutes, so the first request after a pause takes about 20 seconds.

```mermaid
flowchart LR
    B([Browser]) -->|questions| F[Function URL] --> API[API Lambda]
    B -->|signed upload| S3[(S3)] --> SQS[[SQS]] --> WK[Worker Lambda]
    SQS -.->|3 failed attempts| DLQ[[Dead-letter queue]] --> AL[CloudWatch alarm]
    API --> DB[(Aurora PostgreSQL)]
    WK --> DB
    API --> M[Model provider]
    WK --> M
    SSM[Parameter Store] -.->|secrets| API
    SSM -.->|secrets| WK
```

You need AWS CLI 2.32 or later, Terraform 1.9 or later, Docker and uv. The scripts are written in Bash, so use WSL or Git Bash on Windows.

```bash
aws login
REGION=<your region> infra/deploy.sh
```

The script creates the database, builds and pushes both images, applies the migrations and the Terraform configuration, and prints the URL and access code. It is safe to run again. To deploy an older version, check out that commit and run the script.

Set these Terraform variables before deploying if the defaults do not fit:

| Variable | Default | Change it when |
|---|---|---|
| `TF_VAR_model` | Amazon Nova 2 Lite | You want another model |
| `TF_VAR_small_model` | Nova Lite, `apac` profile | You deploy outside Asia-Pacific. Use the `us.` or `eu.` profile |
| `TF_VAR_embedder` | `bedrock` | You use OpenAI for embeddings |
| `TF_VAR_openai_api_key` | none | Any model or embedder uses OpenAI |
| `TF_VAR_daily_ai_budget_usd` | `1` | You need a higher model budget |
| `TF_VAR_alert_email` | none | You want AWS budget alerts |

The images include the Bedrock, OpenAI, Langfuse and LlamaParse clients. Add the matching extra to the `Dockerfile` for any other provider.

To remove everything, **including the database and all stored files**:

```bash
REGION=<your region> infra/destroy.sh
```

Costs, permissions and operational notes are in [docs/AWS.md](docs/AWS.md).

## Operations

### Observability

Every question produces a trace with the duration, tokens and cost of each step. Traces are stored in PostgreSQL, shown in **Operations**, and written to the log as one JSON line per request.

Set the `LANGFUSE_*` variables to send traces to Langfuse as well. To host it locally:

```bash
docker compose -f monitoring/docker-compose.yml up -d --wait
```

```dotenv
LANGFUSE_BASE_URL=http://localhost:3000
LANGFUSE_PUBLIC_KEY=pk-lf-laptop
LANGFUSE_SECRET_KEY=sk-lf-laptop
```

### Troubleshooting

| Symptom | Cause | Resolution |
|---|---|---|
| `Readme file does not exist: README.md` during `uv sync` | `pyproject.toml` declares this file as package metadata | Keep `README.md` in the repository root |
| Port 5433 is already allocated | Another PostgreSQL container uses it, often from a second checkout | Stop that container, or change the port in `docker-compose.yml` and in both database URLs |
| Commands run code from another checkout | `.venv` was copied or moved, and it stores absolute paths | Run `uv venv --clear`, then `uv sync --all-extras` |
| A scan fails with `TesseractNotFoundError` | Tesseract is not on `PATH` | Fix `PATH`, restart the app and reprocess the document |
| Review shows "A picture on page N was not read" | `FIGURES=off`, or the model cannot read images | Set `FIGURES=model` or `llamaparse`, restart and reprocess |
| `EMBED_DIM is … but … makes … numbers` | The vector size does not match the embedder | Set the matching `EMBED_DIM` and create a new database |
| HTTP 429 | Rate limit or daily budget reached | Wait, or raise `REQUESTS_PER_MINUTE` or `DAILY_BUDGET_USD` |
| A document stays in `uploading` | The file never reached storage | Upload the same file again |

## Security

**Built in**

- Row-level security on every tenant table. The server sets the tenant for each transaction, and a query without a filter returns no other tenant's rows.
- The application connects as a role that owns no tables and cannot disable those policies.
- Document text is passed to models as data, and hidden text is removed before it reaches them.
- The model has no tool that performs an action. Approvals require the `reviewer` role and are decided once.
- Email addresses, card numbers, IBANs and common phone formats are masked in traces. Pattern matching does not catch everything.

**What leaves the machine**

- With `MODEL=offline`, `FIGURES=off` and the default adapters: no document content.
- With a hosted model: document text during ingestion, and the question with its retrieved passages when answering.
- With `FIGURES=model` or `llamaparse`: the cropped picture, not the page. With `OCR=llamaparse` or `textract`: the full image of each scanned page.
- With Langfuse: questions, answers, tool arguments and metrics, but not pages or prompts.

**Before production use**

- [ ] Replace the demo sign-in with an identity provider. Anyone who can reach the app can currently choose a company and a role. `ACCESS_CODE` only limits who gets that far.
- [ ] Set a long random `AUTH_SECRET`. The AWS deployment generates one.
- [ ] Change the database passwords. Local defaults are in `docker-compose.yml` and `migrations/001_documents.sql`, and port 5433 is published on all interfaces.
- [ ] Define your tenants. The list in `api/app.py` contains demo companies.
- [ ] Add a price for your model in `models/prices.py` so that the budget applies.
- [ ] Protect the Terraform state, because it contains secrets.
- [ ] Set up and test database backups.

## Development

```bash
uv run pytest
uv run ruff check .
```

Tests need the database from `docker compose` and Tesseract. They create their own databases, run in parallel and never call a paid model. CI runs the linter, the tests and the evaluation gate on every push.

### Project structure

```text
src/docintel/
  api/            HTTP routes: documents, ask, review, operations
  adapters/       Implementations of the ports: local, AWS, LlamaParse
  agents/         Router, agent loop, tools and SQL validation
  answering/      Answer generation and grounding checks
  evals/          Golden set runner and metrics
  ingestion/      Parse, understand, chunk, link, save, and the worker
  migrations/     Numbered SQL migrations
  models/         Model gateway, providers, offline model and prices
  platform/       Authentication, limits, cache, tracing and redaction
  retrieval/      Search primitives and strategies
  static/         Web UI
  assistant.py    Entry point for questions
  cli.py          Command line interface
  config.py       Settings
  container.py    Composition root
  domain.py       Core types and the document state machine
  ports.py        Interfaces to external systems
data/             Sample documents and evaluation data
docs/             Design documents
infra/            Terraform configuration and deployment scripts
learn/            Standalone scripts for individual retrieval techniques
monitoring/       Self-hosted Langfuse
scripts/          Data generation and benchmarks
tests/            Test suite
```

### Extending

| To add | Change |
|---|---|
| A document type | Add it to `DocType` in `domain.py`, add a schema to `SCHEMAS` and its required fields to `REQUIRED` in `ingestion/schemas.py`, and describe it in the classification prompt in `ingestion/understand.py` |
| A retrieval strategy | Add a method to `Retriever` and register it in `STRATEGIES` in `retrieval/strategies.py` |
| An infrastructure adapter | Implement the protocol from `ports.py` in `adapters/` and select it in `container.py` |
| An agent tool | Add a method to `Toolbox` in `agents/tools.py` and list it in `as_tools` |
| A schema change | Add the next numbered file in `migrations/`. Do not edit one that has been applied |

### Further reading

- [High-level design](docs/HLD.md): components, data flow and failure modes
- [Low-level design](docs/LLD.md): classes, patterns and the data model
- [Design decisions](docs/DECISIONS.md): choices, trade-offs and when to revisit them
- [Retrieval techniques](docs/RAG-TYPES.md): comparison of the strategies
