## Ticket
- **Key:** `DATA-`
- **Tracker link / Story:** <!-- e.g. http://localhost:8080/tracker/issues/DATA-6 (P1.S1.T4) -->

## Summary
<!-- What changed and why? Include business context or stakeholder discussion if applicable. -->

## Testing evidence
<!-- Commands run, CI status, unit/data tests, row counts reconciled, or screenshots. -->

## Data impact
<!-- Downstream tables, views, metrics, or dashboards affected. Is a backfill or schema migration needed? Any breaking changes? -->
- **Affected assets:** None / <!-- list tables or dashboards -->
- **Backfill required:** No / Yes
- **Breaking change:** No / Yes

## Rollback
<!-- How to safely revert this change if something breaks after merge (e.g., revert PR, restore table version / time-travel, redeploy previous bundle). -->

## Self-review checklist
- [ ] Branch is named `<type>/DATA-<n>-<short-slug>` and commits follow Conventional Commits with `(DATA-<n>)`
- [ ] CI checks are green
- [ ] Diff reviewed on GitHub; no secrets, credentials, `.env` files, or personal data in the diff
- [ ] Data impact and rollback plan are filled out honestly above
- [ ] Documentation updated (`README.md`, metric definitions, or ADR if a design decision was made)
- [ ] `CHANGELOG.md` updated under `## [Unreleased]`
