# E2E Logistics Data Platform — Harborline Analytics

End-to-end cloud medallion data platform built on **Microsoft Fabric** (OneLake schema-enabled Lakehouses, Data Factory Copy Jobs & Data Pipelines, PySpark Delta notebooks, and Direct Lake Power BI) for **Harborline Logistics**, a simulated multi-warehouse third-party logistics (3PL) company operating across **8 warehouses** (`US`, `CA`, `MX`) and **7 operational source systems**.

---

## Current Platform Status

| Domain / Layer | Status | Details |
| :--- | :--- | :--- |
| **Repo Governance & Security** | Live (`main`) | Protected `main` ruleset, PR/issue templates, `CODEOWNERS`, GitHub Actions PR hygiene checks (`DATA-6`), pinned `pre-commit` hooks (`gitleaks`, `ruff`, `sqlfluff`) (`DATA-7`), release policy (`DATA-8`), and ADR framework (`DATA-9`). |
| **Fabric Environments & Connectivity** | Live (`Harborline-Dev`) | Workspaces `Harborline-Dev` & `Harborline-Prod`; schema-enabled Lakehouses `lh_bronze`, `lh_silver`, `lh_gold`; outbound-only On-Premises Data Gateway (`Harborline-Gateway`) bridging Codespace PostgreSQL (`127.0.0.1:5432`). |


---

## Repository Layout

| Path | Purpose |
| :--- | :--- |



## Engineering Workflow

1. **Protected `main`:** Direct pushes, force-pushes, and branch deletions on `main` are blocked by the GitHub branch ruleset.
2. **Branch per ticket:** Cut from `main` using `<type>/DATA-<n>-<short-slug>` (e.g., `feat/DATA-26-fabric-wms-bronze-to-silver`).
3. **Conventional Commits:** Every commit subject (<= 72 chars) carries the Tracker key at the end, e.g. `feat(wms): add Fabric WMS Bronze-to-Silver pipeline (DATA-26)`.
4. **Pull Request & Self-Review:** Open a PR using `.github/pull_request_template.md`, complete the self-review checklist on GitHub, ensure CI checks are green, and squash-merge.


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
