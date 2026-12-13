# Changelog

All notable changes to the **Harborline E2E Logistics Data Platform** are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project follows a **one-tag-per-project release policy** (`v0.1.0` at the end of Project 1 through `v0.7.0`, and `v1.0.0` at the end of Project 8, with `v0.<project>.<patch>` for hotfixes; see [CONTRIBUTING.md](CONTRIBUTING.md)).

## [Unreleased]

### Added
- Microsoft Fabric WMS Source-to-Silver pipeline (`fabric/Wms/`): incremental and full-load Copy Jobs orchestration (`pl_wms_etl`), 28-table typed metadata configuration (`Silver_config.ipynb` with on-prem `ship_to_*` PII exclusion), and cross-lakehouse SCD1 validation/quarantine/audit engine (`bronze to silver.ipynb`) (`DATA-26`).
- Lightweight Architecture Decision Record (ADR) practice with [docs/adr/template.md](docs/adr/template.md) and lifecycle/decision index in [docs/adr/README.md](docs/adr/README.md) (`DATA-9`).
- Engineering contribution guide and release policy in `CONTRIBUTING.md` defining branch naming, Conventional Commit types/scopes, ticket-key traceability, Keep a Changelog maintenance, and `v0.1.0`–`v1.0.0` tagging rules (`DATA-8`).
- Local `pre-commit` configuration with pinned `gitleaks`, `ruff`, `sqlfluff` (provisional `ansi` dialect), and `pre-commit-hooks` (`DATA-7`).
- Repository governance: `protect main` ruleset, `.github/pull_request_template.md`, issue templates (`bug`, `data_request`, `spike`), `.github/CODEOWNERS`, and automated PR standards CI workflow (`DATA-6`).
