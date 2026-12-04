# AI Developer

Study notes and hands-on labs for the Microsoft Azure AI developer exams (**AI-200** and **AI-103**).

📖 **Read the published notes:** <https://yoonghan.github.io/AI-Cloud-Developer/>

## Repository layout

```
.
├── docs/                 # MkDocs source for the notes site
│   ├── *.md              # Core topics: containers, App Service, AKS, Functions, Foundry, ...
│   ├── Storage/          # Cosmos DB, PostgreSQL (pgvector), Redis
│   ├── Configuration/    # App Configuration, Key Vault
│   ├── Monitoring/       # Azure Monitor, telemetry
│   ├── MessagingSystem/  # Event Grid, Event Hubs, Service Bus
│   ├── General/          # AI services, DevOps
│   ├── Exam_Preparation/ # Exam notes and lab list
│   └── img/              # Screenshots used by the notes
├── projects/             # Runnable lab code
│   ├── azurefunctions/   # Azure Functions samples (blob, durable, serverless, MCP)
│   ├── postgres/         # PostgreSQL + pgvector similarity search (TypeScript)
│   └── redis/            # Redis basics, streams and vector search (TypeScript)
├── mkdocs.yml            # Site config and navigation
└── .github/workflows/    # CI: deploys the site to GitHub Pages on push to main
```

## Working on the notes

Requires Python 3.

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install mkdocs-material

mkdocs serve        # live preview at http://127.0.0.1:8000
```

To add a page, create the Markdown file under `docs/` and add it to the `nav` section of [mkdocs.yml](mkdocs.yml). Mermaid diagrams and admonitions (`!!! note`) are supported.

Pushing to `main` triggers [.github/workflows/ci.yml](.github/workflows/ci.yml), which runs `mkdocs gh-deploy` to publish the site.

## Running the labs

All TypeScript labs need Node.js; the database labs also need Docker.

### Redis — [projects/redis](projects/redis)

```bash
cd projects/redis
sh scripts/setup.sh   # starts redis-stack-server on port 6379
npm install
npm run dev           # basic commands      (src/index.ts)
npm run demo          # demonstration       (src/demonstration.ts)
npm run stream        # Redis Streams       (src/stream/index.ts)
npm run ai            # vector search       (src/ai/index.ts)
```

### PostgreSQL + pgvector — [projects/postgres](projects/postgres)

```bash
cd projects/postgres
sh scripts/setup.sh   # starts pgvector/pgvector:pg16 on port 5432 (password: postgres)
```

Create a `.env` file in `projects/postgres`:

```env
DB_HOST=localhost
DB_PORT=5432
DB_USER=postgres
DB_PASSWORD=postgres
DB_NAME=postgres
```

Then:

```bash
npm install
npm run setup         # create extension, table and index
npm run seed          # load src/sample_data.json
npm run dev           # run similarity queries
```

[scripts/setup_db.sh](projects/postgres/scripts/setup_db.sh) contains the equivalent SQL to run by hand in `psql`.

### Azure Functions — [projects/azurefunctions](projects/azurefunctions)

| Project | What it shows |
|---|---|
| [blob](projects/azurefunctions/blob) | Event Grid blob trigger with Azurite — see its [README](projects/azurefunctions/blob/README.md) |
| [durable-function](projects/azurefunctions/durable-function) | Durable Functions orchestration (TypeScript) |
| [serverless](projects/azurefunctions/serverless) | Basic HTTP-triggered functions (TypeScript) |
| [mcp](projects/azurefunctions/mcp) | Python MCP server hosted on Azure Functions — see [azurefunctions/README.md](projects/azurefunctions/README.md) |

These need the [Azure Functions Core Tools](https://learn.microsoft.com/azure/azure-functions/functions-run-local) and Azurite (VS Code extension or Docker):

```bash
docker run -p 10000:10000 -p 10001:10001 -p 10002:10002 mcr.microsoft.com/azure-storage/azurite
```

Open each function project as its own VS Code workspace folder, then run it with `npm install && npm start` (TypeScript projects) or `pip install -r requirements.txt && func start` (the Python `mcp` project).

> `local.settings.json` is committed on purpose for these labs. It holds local emulator settings only — don't put real secrets in it.
