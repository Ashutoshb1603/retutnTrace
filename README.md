# ReturnTrace

**Follow the connections behind product returns. Turn graph evidence into the next operational step.**

ReturnTrace is an agentic e-commerce returns investigation workspace powered by **FalkorDB**, **Cypher**, and the **Model Context Protocol (MCP)**. Instead of stopping at a product-level return rate, it traverses orders, units, manufacturing batches, shared component lots, couriers, and warehouses to compare competing explanations, persist investigations, propose intervention tickets, and feed human inspection outcomes back into future investigations.

[Watch the demo video](https://www.youtube.com/watch?v=qRwcktmLyAU)

![ReturnTrace overview workspace](docs/screenshots/overview.jpg)

## Key Capabilities

- **Cross-product graph traversal:** Follows `Return → Order → Unit → Batch → ComponentLot ← Batch ← Unit → Product` to surface shared upstream defects (e.g., component lot `DSP-X17` affecting both Aura Pro and Lyra Travel).
- **Competing-hypothesis screening:** Compares manufacturing batches, couriers, and fulfillment warehouses using delivered-order denominators, minimum sample thresholds (≥ 30 orders, ≥ 5 returns), lift checks (≥ 8 pp & ≥ 2× rate), separated 95% Wilson intervals, and multi-stratum corroboration.
- **Scoped read-only MCP evidence server:** Every evidence read runs through an MCP client/server session (`@modelcontextprotocol/sdk`) with product-scoped, parameterized Cypher queries—no arbitrary Cypher or graph writes are exposed to the agent.
- **Zero-key adaptive policy + optional LLM:** Runs out of the box with a deterministic adaptive evidence-policy agent, or plugs into any OpenAI-compatible chat-completions endpoint (e.g., Groq) for bounded iterative tool selection (`LLM_MAX_ROUNDS=3`) with automatic policy fallback.
- **Human-in-the-loop interventions & memory:** Investigations draft tickets (`draft → approved → resolved | dismissed`) and record structured inspection outcomes (`confirmed`, `refuted`, `inconclusive`) in FalkorDB via `Inspection → TESTS → ComponentLot`, updating subsequent recommendations across connected products.

![ReturnTrace investigation and evidence graph](docs/screenshots/investigation.jpg)

## Architecture

```mermaid
flowchart LR
  UI[React + Vite Workspace] --> API[Express API]
  API --> Agent[Adaptive Investigation Agent]
  LLM[Optional Iterative LLM] --> Agent
  Agent --> MCP[MCP Client & Scoped Server]
  MCP --> Tools[Read-Only Evidence Tools]
  Tools --> Graph[(FalkorDB)]
  Graph --> Evidence[Cohorts & Source Paths]
  Evidence --> Checks[Sample & Corroboration Checks]
  Checks --> Task[Persisted Investigation & Ticket]
  Task --> Graph
  Inspection[Structured Inspection Outcome] --> Graph
  Graph --> Agent
```

- **Frontend:** React 19, Vite, Lucide, custom CSS, interactive SVG evidence graph.
- **Backend:** Node.js 22.12+, Express 5, Zod, official `falkordb` client, MCP TypeScript SDK.
- **Synthetic dataset:** 1,920 orders across two mature 30-day cohorts (8,866 nodes, 15,575 relationships, 4 products, 24 batches, 23 component lots, 4 couriers, 2 warehouses) seeded automatically on first connection.

![Cross-product shared component evidence](docs/screenshots/connected-products.jpg)

## Quick Start

**Requirements:** Node.js 22.12+, `pnpm` (or `npm`), and Docker.

```sh
pnpm install
cp .env.example .env
docker compose up -d falkordb
pnpm run dev
```

Open **http://127.0.0.1:4317**. The first successful FalkorDB connection seeds the dataset automatically.

- **FalkorDB Cloud:** Set `FALKORDB_URL` in `.env` and skip `docker compose`.
- **Optional LLM mode:** Set `LLM_BASE_URL`, `LLM_API_KEY`, and `LLM_MODEL` in `.env` (for example, Groq `https://api.groq.com/openai/v1` with `openai/gpt-oss-20b`).
- **Optional GitHub ticket publishing:** Set `GITHUB_REPOSITORY=owner/repo` and `GITHUB_TOKEN` (Issues read/write) in `.env`. Tickets are never published automatically—operators explicitly preview and confirm.
- **External MCP client (stdio):**
  ```sh
  node --env-file-if-exists=.env server/mcp-stdio.mjs SKU-AURA
  ```

## Scenarios to Explore

1. **Aura Pro → Lyra Travel (shared component):** Aura's suspect batch has 32/80 returns vs. 8/160 elsewhere; traversal finds component lot `DSP-X17` shared with Lyra (24/80 vs. 8/160), surviving all four courier strata.
2. **Pulse Mini Speaker (courier):** 27/60 returns with ParcelFlow vs. 9/180 elsewhere across three batches; proposes a courier audit and skips component expansion.
3. **Nova Studio Earbuds (abstain):** No concentrated signal; the agent abstains without unnecessary expansion.
4. **Inspect & rerun:** Approve a ticket, log a structured `confirmed`/`refuted`/`inconclusive` inspection, and rerun either connected product to see how stored graph memory updates the recommendation.

## Verification

```sh
pnpm test                  # 24 unit, agent, MCP, graph, and HTTP workflow tests
pnpm run build             # Production Vite frontend build
pnpm run format:check      # Prettier formatting check
pnpm run evaluate          # End-to-end scenario evaluation against FalkorDB
pnpm run test:integration  # FalkorDB Cypher parity, persistence, and reconnect tests
```

## Project Structure

- `server/` — Express API (`app.mjs`, `index.mjs`), FalkorDB store & parameterized Cypher queries (`store.mjs`, `queries.mjs`), synthetic generator (`data.mjs`), adaptive agent & statistical screening (`investigator.mjs`, `analysis.mjs`, `connected-evidence.mjs`, `model.mjs`), MCP tools & stdio transport (`evidence-tools.mjs`, `mcp-stdio.mjs`), and ticket/GitHub workflow (`interventions.mjs`, `workflow.mjs`).
- `shared/` — Shared task identity and impact helpers (`action-types.mjs`, `case-impact.mjs`).
- `src/` — React workspace pages (`pages/`), evidence/graph components (`components/`), hooks, and API client (`hooks/`, `lib/`).
- `tests/` — Unit, graph, agent, MCP, and API workflow tests using an isolated fixture adapter.
- `scripts/` — Database health check, seeding, evaluation, and live FalkorDB integration tests.
- `docs/` — Architecture walkthrough (`CODE_GUIDE.md`), demo script (`DEMO.md`), and verification notes (`VERIFICATION.md`).

## License

[MIT](LICENSE)
