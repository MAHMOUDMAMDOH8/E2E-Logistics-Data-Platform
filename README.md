# E2E Logistics Data Platform — Harborline Analytics

End-to-end cloud medallion data platform built on **Microsoft Fabric** (OneLake schema-enabled Lakehouses, Data Factory Copy Jobs & Data Pipelines, PySpark Delta notebooks, and Direct Lake Power BI) for **Harborline Logistics**, a simulated multi-warehouse third-party logistics (3PL) company operating across **8 warehouses** (`US`, `CA`, `MX`) and **7 operational source systems**.

---

## Current Platform Status

| Domain / Layer | Status | Details |
| :--- | :--- | :--- |
| **Repo Governance & Security** | Live (`main`) | Protected `main` ruleset, PR/issue templates, `CODEOWNERS`, GitHub Actions PR hygiene checks (`DATA-6`), pinned `pre-commit` hooks (`gitleaks`, `ruff`, `sqlfluff`) (`DATA-7`), release policy (`DATA-8`), and ADR framework (`DATA-9`). |
| **Fabric Environments & Connectivity** | Live (`Harborline-Dev`) | Workspaces `Harborline-Dev` & `Harborline-Prod`; schema-enabled Lakehouses `lh_bronze`, `lh_silver`, `lh_gold`; outbound-only On-Premises Data Gateway (`Harborline-Gateway`) bridging Codespace PostgreSQL (`127.0.0.1:5432`). |
| **WMS Source → Bronze → Silver (`28` tables)** | Live ([`fabric/Wms/`](fabric/Wms/README.md)) | Orchestrated in `pl_wms_etl`: `24` incremental tables + `4` full-copy tables landed into `lh_bronze.wms.*`, governed by typed `WMS.silver_table_config`, row-level DQ quarantine, PII stripping (`ship_to_*` excluded), watermark state (`WMS.silver_load_state`), and run auditing (`WMS.silver_audit`) in `lh_silver` (`DATA-26`). |
| **E2E Star-Schema & Column Lineage** | Available locally | Interactive 4-layer explorer across all `86` source datasets, Bronze, Silver, and Gold Conformed Dimensions & Marts in `docs/lineage/harborline_column_lineage.html`. |
| **Next Up** | Planned | SCD Type 2 Silver support (`wms.billing_rate`, `wms.material`), AX 2012 & Salesforce client crosswalk ingestion, Gold Star-Schema Dimensions/Facts, and `P1-D1` Data Platform Health dashboard. |

---

## Repository Layout

| Path | Purpose |
| :--- | :--- |
| [`.github/`](.github/) | Pull Request template, issue templates (`bug`, `data_request`, `spike`), `CODEOWNERS`, and PR Standards CI workflow |
| [`fabric/`](fabric/README.md) | Microsoft Fabric Lakehouse architecture, Data Factory pipelines, and PySpark medallion notebooks |
| [`fabric/Wms/`](fabric/Wms/README.md) | End-to-end **WMS Source → `lh_bronze` → `lh_silver`** pipeline (`pl_wms_etl`), typed config (`Silver_config.ipynb`), and SCD1/DQ engine (`bronze to silver.ipynb`) |
| [`docs/adr/`](docs/adr/README.md) | Architecture Decision Records ([index](docs/adr/README.md) and [template](docs/adr/template.md)) |
| `docs/lineage/` | Interactive HTML column-level lineage & Kimball Star-Schema explorer across all 7 source systems |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | Branch naming, Conventional Commits (types, scopes, ticket-key rule), `CHANGELOG`, and release policy |
| [`CHANGELOG.md`](CHANGELOG.md) | Curated release notes (`Unreleased` through `v0.1.0`–`v1.0.0`, one tag per project) |
| [`.pre-commit-config.yaml`](.pre-commit-config.yaml) | Pinned `gitleaks`, `ruff` (configured via [`ruff.toml`](ruff.toml)), `sqlfluff` ([`.sqlfluff`](.sqlfluff)), and file hygiene hooks |
| `harborline-lab/` | Upstream simulated 3PL source environment (PostgreSQL 17 + Mock REST/EDI/Files on Docker / GitHub Codespaces) |

---

## Engineering Workflow

1. **Protected `main`:** Direct pushes, force-pushes, and branch deletions on `main` are blocked by the GitHub branch ruleset.
2. **Branch per ticket:** Cut from `main` using `<type>/DATA-<n>-<short-slug>` (e.g., `feat/DATA-26-fabric-wms-bronze-to-silver`).
3. **Conventional Commits:** Every commit subject (<= 72 chars) carries the Tracker key at the end, e.g. `feat(wms): add Fabric WMS Bronze-to-Silver pipeline (DATA-26)`.
4. **Pull Request & Self-Review:** Open a PR using `.github/pull_request_template.md`, complete the self-review checklist on GitHub, ensure CI checks are green, and squash-merge.
5. **Secrets & PII Policy:** Never commit `.env` files, tokens, passwords, private keys, or Restricted consumer PII (`wms.order_header.ship_to_*`). Any secret pushed to a remote is treated as compromised and rotated immediately.
6. **Releases & Changelog:** Every project concludes with an annotated release tag (`v0.1.0` at Project 1 through `v1.0.0` at Project 8) and curated notes in [CHANGELOG.md](CHANGELOG.md). Full rules live in [CONTRIBUTING.md](CONTRIBUTING.md).

---

## Pre-commit Hooks (Secrets, Python, Notebooks & SQL)

Every local commit is scanned automatically by `pre-commit` using pinned versions of **gitleaks** (secret detection), **ruff** (Python & Jupyter `.ipynb` lint/format), **sqlfluff** (SQL lint), and `pre-commit-hooks`.

Install and activate once per clone:

```powershell
uv tool install pre-commit
pre-commit install
pre-commit run --all-files
```

*(Ensure `C:\Users\<you>\.local\bin` is on your `PATH`, or run `uv tool update-shell` and open a new terminal.)*

---

## Source Connectivity (GitHub Codespaces → Local Gateway → Microsoft Fabric)

1. Forward the running Harborline Codespace containers (`postgres:17` on `5432` and `app` Control Center / Tracker / Mock APIs on `8080`):

   ```powershell
   gh codespace ports forward 5432:5432 8080:8080 -c <codespace-name>
   ```

2. Local endpoints bridged outbound over HTTPS (`443`) by the **Microsoft Fabric On-Premises Data Gateway (`Harborline-Gateway`)**:
   - **Control Center, Tracker & Mock APIs (Salesforce / Carrier):** `http://localhost:8080`
   - **PostgreSQL (`wms`, `ax2012`, `iot`, `tracker`):** `127.0.0.1:5432` (`max_connections = 400` persisted for parallel Copy Job reads)
