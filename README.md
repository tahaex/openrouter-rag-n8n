# OpenRouter RAG — n8n Workflows

**Production-ready RAG pipeline without a GPU.** Cloud LLM + Self-Hosted Vector DB + Visual Workflow Engine.

> Ingest documents, embed them, store vectors locally, and query with any LLM — in 5 minutes.

---

## Architecture

```
                         ┌──────────────────────────────────────────────┐
                         │           OPENROUTER RAG PIPELINE            │
                         ├──────────────────────────────────────────────┤
                         │                                              │
  ┌─────────────┐        │  ┌────────────┐        ┌────────────┐       │
  │  NextCloud / │───────▶│  │    n8n     │───────▶│   Qdrant   │       │
  │  File Source │        │  │  Ingest    │        │  (Vectors) │       │
  └─────────────┘        │  └────────────┘        └─────┬──────┘       │
                         │                              │              │
                         │                              │  Search      │
  ┌─────────────┐        │  ┌────────────┐              │              │
  │   Client    │───────▶│  │    n8n     │◀─────────────┘              │
  │  (Webhook)  │        │  │  RAG Query │                             │
  └─────────────┘        │  └─────┬──────┘                             │
                         │        │                                    │
                         │        │  Chat Completion                   │
                         │        ▼                                    │
                         │  ┌────────────┐                             │
                         │  │ OpenRouter │  GPT-4 / Gemini / Claude /  │
                         │  │ (Cloud AI) │  Llama / DeepSeek           │
                         │  └────────────┘                             │
                         │                                             │
                         │  No GPU required.                           │
                         └──────────────────────────────────────────────┘
```

---

## Workflows

### RAG Query — `rag-query-webhook.json`

Receives a question via webhook, embeds it, searches Qdrant for relevant context, and generates an answer using any OpenRouter model.

![RAG Query Workflow](screenshots/rag-query-workflow.png)

```
Webhook ─▶ Embed Query ─▶ Search Qdrant ─▶ Format Context ─▶ LLM Chat ─▶ Respond
```

### Document Ingestion — `document-ingest.json`

Pulls documents from NextCloud on a schedule, extracts text, chunks it, embeds each chunk, and pushes vectors to Qdrant.

![Document Ingestion Workflow](screenshots/document-ingest-workflow.png)

```
Schedule ─▶ List Folder ─▶ Download ─▶ Extract Text ─▶ Chunk ─▶ Embed ─▶ Push to Qdrant
```

---

## The Stack

| Service | Technology | Role | Port |
|---------|------------|------|------|
| **Vector DB** | Qdrant (Rust) | Stores and searches embeddings | 6333 |
| **Workflows** | n8n | Orchestrates RAG pipelines | 5678 |
| **LLM** | OpenRouter | Cloud AI gateway (100+ models) | — |
| **Database** | PostgreSQL 16 | n8n state and execution logs | 5432 |

---

## Quick Start

```bash
git clone https://github.com/tahaex/openrouter-rag-n8n.git
cd openrouter-rag-n8n

# Configure
cp .env.example .env
# Edit .env — add your OpenRouter API key

# Start
docker-compose up -d
```

Then:

1. Open n8n at `http://localhost:5678`
2. Import the two workflow JSON files from `workflows/`
3. Create a Qdrant collection:

```bash
curl -X PUT "http://localhost:6333/collections/documents" \
  -H "Content-Type: application/json" \
  -d '{"vectors": {"size": 1536, "distance": "Cosine"}}'
```

4. Test:

```bash
curl -X POST http://localhost:5678/webhook/openrouter-rag \
  -H "Content-Type: application/json" \
  -d '{"message": "What services do you offer?"}'
```

---

## Supported Models

Switch models by changing one line in the workflow JSON.

| Model | Strength | Cost (per 1M tokens) |
|-------|----------|---------------------|
| `google/gemini-2.0-flash-001` | Fast, cheap, high quality | ~$0.10 |
| `openai/gpt-4o` | Best overall quality | ~$2.50 |
| `anthropic/claude-3.5-sonnet` | Strong reasoning | ~$3.00 |
| `meta-llama/llama-3.1-70b` | Open source | ~$0.50 |
| `deepseek/deepseek-chat` | Code + reasoning | ~$0.14 |

---

## Configuration

| Variable | Description |
|----------|-------------|
| `OPENROUTER_API_KEY` | Your key from [openrouter.ai/keys](https://openrouter.ai/keys) |
| `QDRANT_API_KEY` | Qdrant authentication key |
| `QDRANT_COLLECTION` | Collection name (default: `documents`) |
| `POSTGRES_PASSWORD` | PostgreSQL password |
| `WEBHOOK_URL` | Public n8n webhook URL |

---

## Comparison: Cloud vs Local

| | This Repo (Cloud LLM) | [Sovereign RAG Stack](https://github.com/tahaex/sovereign-rag-stack) (Local LLM) |
|---|---|---|
| GPU | Not required | NVIDIA required |
| Server cost | $5/mo VPS + tokens | $50+/mo GPU server |
| Data privacy | Vectors local, LLM cloud | 100% on-premise |
| Setup time | 5 minutes | 30+ minutes |
| Model variety | 100+ via OpenRouter | Limited by hardware |
| Best for | Startups, MVPs, prototypes | Air-gapped, regulated |

---

## License

MIT — free for personal and commercial use.

---

<p align="center">
  Built by <a href="https://github.com/tahaex">Taha E.</a> for <a href="https://neticslabs.com">Netics</a>
</p>
