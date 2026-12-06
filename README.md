<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/BotSmith_wordmark_dark.png" />
    <img src="assets/BotSmith_wordmark_light.png" alt="BotSmith" width="420" />
  </picture>
</p>

<h3 align="center">Build LLM chatbots and AI agents on a drag-and-drop canvas</h3>

<p align="center">
  <img alt="Node" src="https://img.shields.io/badge/node-%3E%3D18.15-6366F1" />
  <img alt="pnpm" src="https://img.shields.io/badge/pnpm-9-7C3AED" />
  <img alt="License" src="https://img.shields.io/badge/license-Apache--2.0-22D3EE" />
  <img alt="Final Year Project" src="https://img.shields.io/badge/Undergraduate-Final%20Year%20Project-F59E0B" />
</p>

---

BotSmith is a low-code platform for building chatbots, RAG assistants and multi-agent workflows. You connect nodes such as LLMs, prompts, memory, vector stores and tools on a visual canvas. Then you test the flow in the built-in chat and serve it through a REST API or an embeddable chat widget.

> [!NOTE]
> 🎓 **This is my undergraduate final year project.** I built BotSmith on top of the open-source [Flowise](https://github.com/FlowiseAI/Flowise) project (Apache 2.0). I extended and rebranded it into a complete platform for building and deploying LLM chatbots.

## Features

- **Visual flow builder**: drag nodes onto a canvas, wire them together and run the flow right away.
- **Many integrations**: 200+ nodes for chat models (OpenAI, Anthropic, Gemini, Groq, Mistral, Ollama, Bedrock…), embeddings, document loaders, text splitters, vector stores (Pinecone, Qdrant, Chroma, pgvector, Supabase…), memory, retrievers, tools and output parsers.
- **RAG**: upsert documents into a document store, then answer questions over them with source citations.
- **Agent flows**: multi-agent and sequential-agent graphs with conditions, loops, shared state and human-in-the-loop approval.
- **Templates**: more than 50 ready-made chatflows and agentflows in the marketplace, such as customer support, text-to-SQL and a software team.
- **Deployment**: each flow gets a prediction API, streaming responses, API keys, rate limiting and an embeddable chat widget.
- **Observability**: optional tracing with LangSmith, Langfuse, LangWatch or Lunary.
- **Storage**: SQLite by default, with MySQL, MariaDB or PostgreSQL in production. Files can go on local disk or S3.

## Tech stack

| Layer | Tech |
| --- | --- |
| Frontend | React, Vite, Material UI, React Flow, Redux |
| Backend | Node.js, Express, TypeORM, oclif CLI |
| AI | LangChain.js, LangGraph, LlamaIndex |
| Tooling | pnpm workspaces, Turborepo, TypeScript, Docker |

## Project structure

```
botsmith/
├── packages/
│   ├── server/       # Express API, flow execution engine, database, CLI
│   ├── ui/           # React canvas and dashboard
│   └── components/   # Nodes (LLMs, vector stores, tools…) and credentials
├── docker/           # docker-compose setup and env example
└── Dockerfile
```

## Getting started

### Requirements

- Node.js 18.15 or later (20 recommended)
- pnpm 9: `npm i -g pnpm`

### Run locally

```bash
git clone https://github.com/autumn0w0/Bot-smith.git
cd Bot-smith
pnpm install
pnpm build
pnpm start
```

Open [http://localhost:3000](http://localhost:3000).

### Development mode (hot reload)

```bash
pnpm dev
```

The UI runs on [http://localhost:8080](http://localhost:8080) and the API on port 3000. Settings go in `packages/server/.env` and `packages/ui/.env`. Copy the `.env.example` files to get started.

### Docker

```bash
cd docker
cp .env.example .env
docker compose up -d --build
```

Or build and run the image directly:

```bash
docker build -t botsmith .
docker run -d -p 3000:3000 botsmith
```

## Configuration

Common environment variables (see `packages/server/.env.example` for the full list):

| Variable | Purpose | Default |
| --- | --- | --- |
| `PORT` | HTTP port | `3000` |
| `BOTSMITH_USERNAME` / `BOTSMITH_PASSWORD` | Protect the dashboard with a login | none |
| `DATABASE_TYPE` | `sqlite`, `mysql`, `mariadb` or `postgres` | `sqlite` |
| `DATABASE_PATH` | Folder for the SQLite database | `~/.botsmith` |
| `APIKEY_STORAGE_TYPE` | Store API keys in `json` or `db` | `json` |
| `BOTSMITH_SECRETKEY_OVERWRITE` | Key used to encrypt stored credentials | auto-generated |
| `STORAGE_TYPE` | `local` or `s3` for uploaded files | `local` |
| `LOG_LEVEL` | `error`, `info`, `verbose` or `debug` | `info` |

## Using a flow from your own app

Each flow gets an endpoint:

```bash
curl http://localhost:3000/api/v1/prediction/<chatflow-id> \
  -H "Content-Type: application/json" \
  -d '{"question": "Hello!"}'
```

To embed the chat widget on a website, open a flow, click **API Endpoint → Embed** and copy the snippet.

## Acknowledgements

BotSmith is a fork of [Flowise](https://github.com/FlowiseAI/Flowise) by FlowiseAI, used under the Apache License 2.0. The embeddable chat widget uses the `flowise-embed` package, and in-app "Docs" links point to the Flowise documentation, which also covers BotSmith. Changes from upstream are listed in [NOTICE](NOTICE).

## License

[Apache License 2.0](LICENSE.md)
