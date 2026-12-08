# Contributing & Release Policy

Engineering conventions for the **Harborline E2E Logistics Data Platform**. Because `main` represents production-ready platform code, every change follows the same branch, commit, review, and release workflow from Project 1 onward.

---

## 1. Branch Naming & GitHub Flow

- **`main` is protected and always releasable:** Direct pushes, force-pushes, and branch deletions are blocked by the `protect main` GitHub ruleset.
- **One short-lived branch per ticket:** Cut every branch from the latest `main` using the exact Tracker issue key:

```text
<type>/DATA-<n>-<short-slug>
```

- **Rules:** Lowercase letters, digits, and hyphens for `<short-slug>`, keeping the exact uppercase `DATA-<n>` key from the Tracker.
- **Allowed branch prefixes:** `feat`, `fix`, `chore`, `docs`, `refactor`, `perf`, `test`, `build`, `ci`, `spike`.

**Examples:**
- `feat/DATA-8-commits-changelog-release-policy`
- `feat/DATA-24-wms-orders-incremental`
- `fix/DATA-61-dst-duplicate-hour`
- `docs/DATA-9-adr-template-and-index`
- `spike/DATA-12-platform-comparison`

---

## 2. Conventional Commits & Ticket-Key Rule

Every commit subject—and every Pull Request title—follows [Conventional Commits](https://www.conventionalcommits.org/) and ends with the Tracker key in parentheses:

```text
<type>(<scope>): <imperative summary> (DATA-<n>)
```

- **Ticket-key rule:** Every commit must carry `(DATA-<n>)` at the end of the subject line so any line in `git blame` or `git log` traces back to the stakeholder request and acceptance criteria that caused it.
- **Length limit:** Keep the full subject line (including `(DATA-<n>)`) at **72 characters or fewer** so GitHub and CLI logs never truncate the ticket key.
- **Breaking changes:** Append `!` after the type/scope (e.g., `feat(marts)!: ...`) and include a `BREAKING CHANGE:` footer whenever a downstream contract changes (such as renaming a Gold/mart column, altering table grain, or changing an agreed KPI formula).

### Commit Types

| Type | When to use it |
| :--- | :--- |
| `feat` | New source ingestion, Bronze/Silver/Gold model, metric, dashboard, or platform capability |
| `fix` | Bug fix in pipeline logic, schema handling, timezone/DST conversion, or data-quality rules |
| `refactor` | Restructuring SQL or Python code without changing business behavior or output schemas |
| `perf` | Query optimization, partitioning/liquid clustering, incremental merge tuning, or cost reduction |
| `test` | Adding or updating unit tests, schema assertions, or data-quality reconciliation checks |
| `docs` | ADRs (`docs/adr/`), metric definitions (`docs/metrics/`), `README.md`, or `CONTRIBUTING.md` |
| `build` | Dependencies, `pyproject.toml`, Python packaging, or Databricks bundle build configuration |
| `ci` | GitHub Actions workflows, automated PR validation, or scheduled CI test runners |
| `chore` | Routine repository maintenance, `.gitignore`, pre-commit version bumps, or housekeeping |

### Commit Scopes

Use a short lowercase scope naming the source system, medallion layer, or platform area touched:

| Category | Standard Scopes |
| :--- | :--- |
| **Source systems** | `wms`, `ax2012`, `sfdc`, `carrier`, `iot`, `edi`, `files` |
| **Data layers & quality** | `bronze`, `silver`, `marts`, `dq` |
| **Platform & operations** | `infra`, `orchestration`, `dashboards`, `security` |
| **Repository & tooling** | `repo`, `ci`, `docs`, `release` |

**Examples:**
```text
feat(wms): land order_line with hard-delete detection (DATA-24)
fix(silver): deduplicate repeated DST hour in task events (DATA-61)
docs(adr): add ADR template and decision index (DATA-9)
feat(marts)!: rename on_time_flag to shipped_on_time (DATA-87)

BREAKING CHANGE: Warehouse Ops Scorecard queries must switch to shipped_on_time.
```

---

## 3. Pull Request & Self-Review Routine

1. Run local hooks (`pre-commit run --all-files`) and ensure no secrets, `.env` files, or raw PII are staged.
2. Push the branch and open a Pull Request against `main` using `.github/pull_request_template.md`.
3. Update `CHANGELOG.md` under `## [Unreleased]` when the PR introduces notable platform, pipeline, schema, or governance changes.
4. Move the Tracker ticket to **In Review**, review your own diff on GitHub (checking logic, data impact, and rollback), and confirm CI checks are green.
5. Squash-merge (`gh pr merge --squash --delete-branch`), pull latest `main`, paste the merged PR URL into the Tracker ticket, and move it to **Done**.

---

## 4. CHANGELOG & Release Policy

### Keeping `CHANGELOG.md`
- `CHANGELOG.md` follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) (`Added`, `Changed`, `Deprecated`, `Removed`, `Fixed`, `Security`).
- Maintain an open `## [Unreleased]` section at the top of `CHANGELOG.md`. Every PR records its user- or platform-visible summary line there with its `(DATA-<n>)` reference.
- Entries are curated by hand in clear language so stakeholders and reviewers can read what shipped in each release without parsing raw git history.

### Versioning & One-Tag-Per-Project Schedule
Every project in the 8-project Harborline program concludes with an annotated Git tag on `main` and a corresponding GitHub Release after dashboard UAT sign-off:

| Milestone | Tag | Scope |
| :--- | :--- | :--- |
| **End of Project 1** | **`v0.1.0`** | Data Platform Foundation & `P1-D1` Data Platform Health |
| **End of Project 2** | `v0.2.0` | Warehouse Performance Scorecard |
| **End of Project 3** | `v0.3.0` | Billing Assurance and AR |
| **End of Project 4** | `v0.4.0` | Freight Audit and Carrier Performance |
| **End of Project 5** | `v0.5.0` | Client 360 & Reverse ETL |
| **End of Project 6** | `v0.6.0` | Real-Time Operations (CDC) |
| **End of Project 7** | `v0.7.0` | Cold Chain and Lot Traceability |
| **End of Project 8** | **`v1.0.0`** | Client Portal, Row-Level Security & Executive Scorecard |
| **Post-release fixes** | `v0.<project>.<patch>` | Hotfixes between project milestones (e.g., `v0.1.1`) |

### Cutting a Release (Step-by-Step)
1. **Prepare `CHANGELOG.md` via PR:** Move all items under `## [Unreleased]` into a new versioned heading (`## [0.1.0] - YYYY-MM-DD`), leave an empty `## [Unreleased]` section above it, and squash-merge to `main`.
2. **Tag `main` and publish the GitHub Release:**
   ```powershell
   git switch main
   git pull
   git tag -a v0.1.0 -m "Project 1: Data Platform Foundation"
   git push origin v0.1.0
   gh release create v0.1.0 --title "v0.1.0 · Data Platform Foundation" --notes-from-tag
   ```
   *(Or pass `--notes-file` with the matching section copied from `CHANGELOG.md`.)*
