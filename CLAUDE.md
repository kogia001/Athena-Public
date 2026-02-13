# CLAUDE.md — Athena-Public

> Persistent context for AI coding agents working in this repository.

## Project Overview

**Athena** is a local operating system for AI agents — a Python SDK (`athena-cli` v8.5.0) that gives any LLM persistent memory, autonomy, and time-awareness. It uses hybrid Retrieval-Augmented Generation (RAG) with 5-source fusion, a Model Context Protocol (MCP) server, and a governance engine to maintain protocol compliance across sessions.

- **Language**: Python 3.10+ (supports 3.10–3.14)
- **Build system**: `hatchling` (configured in `pyproject.toml`)
- **License**: MIT
- **Author**: Winston Koh

---

## Repository Structure

```
Athena-Public/
├── src/athena/                # Python SDK package (main source code)
│   ├── __main__.py            # CLI entrypoint (`athena` command)
│   ├── core/                  # Runtime, config, permissions, governance
│   │   ├── config.py          # Configuration management
│   │   ├── permissions.py     # 4-level capability tokens + 3 sensitivity tiers
│   │   ├── governance.py      # Triple-Lock protocol enforcement
│   │   ├── models.py          # Pydantic data models
│   │   ├── cache.py           # Caching layer
│   │   └── diagnostic_relay.py
│   ├── boot/                  # 7-phase boot orchestrator + shutdown
│   │   ├── orchestrator.py    # Parallel boot sequence (<30s target)
│   │   └── shutdown.py        # Graceful shutdown
│   ├── memory/                # Vector DB interfaces, sync
│   │   ├── vectors.py         # Supabase pgvector integration
│   │   └── sync.py            # Memory synchronization
│   ├── tools/                 # Agent tools
│   │   ├── search.py          # 5-source hybrid RAG with RRF fusion
│   │   ├── reranker.py        # Cross-encoder reranking
│   │   ├── agentic_search.py  # Agentic search orchestration
│   │   ├── heartbeat.py       # Autonomous scheduling
│   │   └── latency.py         # Adaptive latency (RETO)
│   ├── cli/                   # CLI subcommands (init, save)
│   ├── auditors/              # System audits (costs, coverage, velocity, personality)
│   ├── generators/            # Asset generation (tags, protocols, case studies, graphs)
│   ├── sessions.py            # Session management with UUID + SHA-384 verification
│   └── mcp_server.py          # MCP server (9 tools, 2 resources, stdio + SSE)
├── examples/                  # Examples, protocols, case studies, templates, scripts
│   ├── quickstart/            # Boot/search/commit example scripts
│   ├── protocols/             # 75 curated decision/workflow protocols
│   ├── scripts/               # Automation scripts (swarm, worktree, git)
│   └── templates/             # Identity and profile templates
├── docs/                      # 223 markdown documentation files
├── community/                 # Community contribution guidelines
├── supabase/                  # Database migrations and config
├── .agent/                    # Agent workflows, scripts, diagnostics
├── .context/                  # User-specific context and memories
├── .framework/                # Stable system framework (identity, output standards)
├── .github/                   # GitHub Actions, issue/PR templates
└── .devcontainer/             # GitHub Codespaces configuration
```

---

## Development Setup

### Installation

```bash
# Minimal install (core dependencies only)
pip install -r requirements.txt

# Full install (vector search, reranking, monitoring)
pip install -r requirements-full.txt

# Development mode (editable install)
pip install -e .

# With optional extras
pip install -e ".[full,mcp,dev]"
```

### Required Environment Variables

Create a `.env` file based on `.env.example`:

| Variable | Purpose |
|----------|---------|
| `SUPABASE_URL` | Supabase project URL |
| `SUPABASE_ANON_KEY` | Supabase public key (NOT service_role) |
| `GOOGLE_API_KEY` | Google Gemini API (embeddings) |
| `ANTHROPIC_API_KEY` | Claude API (optional) |
| `OPENAI_API_KEY` | ChatGPT API (optional, for trilateral feedback) |

### CLI Commands

```bash
athena init .       # Initialize workspace (creates .athena_root marker)
athena check        # System health diagnostics
athena save "msg"   # Quicksave checkpoint
athena boot         # Run boot sequence
athena shutdown     # Graceful shutdown
```

---

## Code Quality

### Formatting & Linting

```bash
# Format code
black src/ --line-length 100

# Lint code
ruff check src/
```

**Configuration** (in `pyproject.toml`):
- **Black**: line-length = 100, targets py310–py314
- **Ruff**: rules E, F, I, N, W enabled; E501 ignored (handled by Black)

### Testing

There is no formal test suite (no pytest.ini or test directory). Testing is done via:

```bash
# System health check
athena check

# Integration examples
python examples/quickstart/01_boot.py    # Boot verification
python examples/quickstart/02_search.py  # Search functionality
python examples/quickstart/03_commit.py  # Session saving

# MCP server test
python -m athena.mcp_server
```

Auditors in `src/athena/auditors/` provide runtime diagnostics (cost tracking, coverage, velocity, personality consistency).

---

## Architecture

### Hybrid RAG (5-Source Fusion)

Search uses Reciprocal Rank Fusion (RRF, k=60) across five sources:

1. **Canonical** — Keyword match on CANONICAL.md (weight: 3.5)
2. **Vectors** — Supabase pgvector semantic search (weights: 2.3–3.0)
3. **Tags** — Keyword grep on TAG_INDEX.md (weight: 2.2)
4. **GraphRAG** — Community detection + entity graph (weight: 2.5)
5. **Filesystem** — Filename and content matching (weight: 1.0)

Results are reranked using cross-encoder models (`sentence-transformers`).

Implementation: `src/athena/tools/search.py`

### Permissioning (4 Levels + 3 Tiers)

- **Capability tokens**: `read`, `write`, `admin`, `dangerous`
- **Sensitivity labels**: `public`, `internal`, `secret`
- Secret mode toggle for demos/external sharing

Implementation: `src/athena/core/permissions.py`

### Boot Sequence (7 Phases)

Phases 1–5 sequential, phases 6–7 parallel for <30s boot time:
1. Watchdog activation
2. System sync
3. Semantic priming
4. Session creation
5. Context capture
6. Memory priming (parallel)
7. Identity loading (parallel)

Implementation: `src/athena/boot/orchestrator.py`

### MCP Server

9 tools + 2 resources exposed via Model Context Protocol. Supports stdio (IDE) and SSE (remote) transports. All tools gated by the permissioning layer.

Implementation: `src/athena/mcp_server.py`

---

## Key Conventions

1. **Retrieval over pre-training**: Always consult repository files before relying on training data for Athena-related questions.
2. **Documentation-first**: Check `docs/` for authoritative information. Key files:
   - `docs/ARCHITECTURE.md` — System design
   - `docs/SEMANTIC_SEARCH.md` — RAG implementation
   - `docs/GETTING_STARTED.md` — Setup guide
   - `docs/CHANGELOG.md` — Version history
3. **Framework modules** in `.framework/` are stable and define system identity/behavior.
4. **Protocols** in `examples/protocols/` are curated decision frameworks — reference these for architectural decisions.
5. **No unnecessary files**: Prefer editing existing files over creating new ones.
6. **Line length**: 100 characters (enforced by Black and Ruff).
7. **Imports**: Sorted by Ruff (isort rules via `I` selector).

---

## Common Workflows

### Adding a New Tool to the MCP Server

1. Define the tool function in `src/athena/mcp_server.py`
2. Add permission gating using `src/athena/core/permissions.py`
3. Update tool count in documentation if referenced

### Adding a New Auditor

1. Create `src/athena/auditors/audit_<name>.py`
2. Register it in `src/athena/auditors/audit_runner.py`

### Adding a New Generator

1. Create `src/athena/generators/generate_<name>.py`
2. Follow the pattern of existing generators (e.g., `generate_tag_index.py`)

### Modifying Search Behavior

1. Edit `src/athena/tools/search.py` for source weights or RRF parameters
2. Edit `src/athena/tools/reranker.py` for cross-encoder reranking logic

---

## Dependencies

### Core (requirements.txt)
- `python-dotenv>=1.0.0`
- `requests>=2.31.0`

### Full (requirements-full.txt)
- `google-generativeai>=0.3.0` — Embeddings (text-embedding-004, 768-dim)
- `supabase>=2.0.0` — Vector database
- `sentence-transformers>=2.2.0` — Cross-encoder reranking
- `torch>=2.0.0` — ML compute
- `pydantic>=2.0.0` — Data validation
- `watchdog>=3.0.0` — File system monitoring

### MCP
- `fastmcp>=2.0.0` — Model Context Protocol server

### Dev
- `pytest>=7.0.0`, `black>=23.0.0`, `ruff>=0.1.0`

---

## CI/CD

- **GitHub Actions**: `waka-readme.yml` updates README with WakaTime metrics daily
- **Dependabot**: Automated dependency update PRs
- No automated test pipeline — testing is manual via example scripts and `athena check`

---

## Security Notes

- Never commit `.env` files or API keys
- Use `SUPABASE_ANON_KEY` (public), never `service_role` key in client code
- Row-Level Security (RLS) is enabled on Supabase tables
- Secret mode (`permissions.py`) redacts sensitive data for external sharing
