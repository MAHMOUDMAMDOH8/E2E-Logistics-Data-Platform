# E2E Logistics Data Platform — Harborline Analytics

End-to-end cloud data platform (Databricks Unity Catalog, Lakeflow / Spark Declarative Pipelines, and AI/BI dashboards) built for **Harborline Logistics**, a simulated multi-warehouse third-party logistics (3PL) company across 8 warehouses and 7 operational source systems.

## Repository Layout

| Path | Purpose |
| :--- | :--- |
| `.github/` | PR template, issue templates (`bug`, `data_request`, `spike`), `CODEOWNERS`, and CI workflows |
| `CONTRIBUTING.md` | Branch naming, Conventional Commits (types, scopes, ticket-key rule), CHANGELOG, and release policy |
| `CHANGELOG.md` | Release history (`Unreleased` through `v0.1.0`–`v1.0.0`, one release tag per project) |
| [`docs/adr/`](docs/adr/README.md) | Architecture Decision Records ([index](docs/adr/README.md) and [template](docs/adr/template.md), starting with `0001-platform.md`) |
| `docs/metrics/` | Agreed business metric definitions and ownership |
| `ingestion/` | Source extractors & landing pipelines (WMS, AX 2012, Salesforce API, Carrier API, IoT, EDI/files) |
| `transform/` | Bronze → Silver → Gold data models and data-quality quarantine rules |
| `orchestration/` | Databricks Asset Bundles (DABs) / Lakeflow job & pipeline definitions |
| `infra/` | Platform & Unity Catalog environment setup (`dev` / `prod`) |
| `dashboards/` | Dashboard specifications, Lakeview definitions, and validation evidence |
| `tests/` | Unit, schema, and data-quality tests |
| `harborline-lab/` | Upstream simulated 3PL source environment (runs in Docker / GitHub Codespaces) |

## Engineering Workflow

1. **Protected `main`:** Direct pushes, force-pushes, and branch deletions on `main` are blocked by a GitHub branch ruleset.
2. **Branch per ticket:** Cut from `main` using `<type>/DATA-<n>-<short-slug>` (e.g., `feat/DATA-6-protect-main-and-templates`).
3. **Conventional Commits:** Every commit subject carries the Tracker key, e.g. `feat(repo): add PR and issue templates (DATA-6)`.
4. **Pull Request & Self-Review:** Open a PR using `.github/pull_request_template.md`, complete the self-review checklist on GitHub, ensure CI checks are green, and squash-merge.
5. **Secrets Policy:** Never commit `.env` files, tokens, passwords, API keys, private keys, or connection strings with credentials (per Security policy, any secret pushed to a remote is treated as leaked and rotated).
6. **Releases & Changelog:** Every project concludes with an annotated release tag (`v0.1.0` at the end of Project 1 through `v1.0.0` at Project 8) and curated notes in [CHANGELOG.md](CHANGELOG.md). Full commit types, scopes, and release steps live in [CONTRIBUTING.md](CONTRIBUTING.md).

## Pre-commit Hooks (Secrets, Python & SQL)

Every local commit is scanned automatically by `pre-commit` using pinned versions of **gitleaks** (secret detection), **ruff** (Python lint & format), **sqlfluff** (SQL lint, provisional `ansi` dialect), and `pre-commit-hooks`.

Install and activate the hooks once per clone:

```powershell
uv tool install pre-commit
pre-commit install
pre-commit run --all-files
```

*(Ensure `C:\Users\<you>\.local\bin` is on your `PATH`, or run `uv tool update-shell` and open a new terminal.)*

## Local & Codespace Connectivity

Forward the running Codespace source containers (`postgres` on `5432` and `app` Control Center / Tracker / APIs on `8080`):

```powershell
gh codespace ports forward 5432:5432 8080:8080 -c <codespace-name>
```

- **Control Center & Tracker:** `http://localhost:8080`
- **PostgreSQL (`wms`, `ax2012`, `iot`, `tracker`):** `127.0.0.1:5432`
- **Databricks CLI verification:** `databricks current-user me --profile mahmoud`
