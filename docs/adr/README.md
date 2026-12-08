# Architecture Decision Records (ADRs)

Lightweight record of significant architectural and engineering decisions for the **Harborline E2E Logistics Data Platform**. Each ADR captures the context, constraints, evaluated alternatives, chosen decision, and honest trade-offs at the time the choice was made.

---

## How ADRs Work in This Repository

1. **File naming:** Numbered sequentially in four digits under `docs/adr/`:
   ```text
   docs/adr/NNNN-short-kebab-title.md
   ```
   *(Start new ADRs by copying [template.md](template.md).)*
2. **Delivery flow:** Every new or superseding ADR is opened on a `docs/DATA-<n>-<short-slug>` (or spike/feature) branch, linked to its Tracker ticket, and merged via Pull Request.

### Status Lifecycle & Immutability

| Status | Meaning |
| :--- | :--- |
| **`Proposed`** | Drafted in an open spike or PR (`DATA-<n>`) and under stakeholder / self-review. |
| **`Accepted`** | Approved and currently governing the platform. **Accepted ADRs are immutable**—their reasoning is never rewritten in hindsight when requirements evolve. |
| **`Superseded`** | Replaced by a newer decision. Keep the original body intact, update its header status to `Superseded by [ADR-MMMM](MMMM-slug.md)`, and reference the old ADR in the new one. |

---

## Decision Index

| ADR | Title | Status | Date | Ticket |
| :--- | :--- | :--- | :--- | :--- |
| — | *No decisions recorded yet — `ADR-0001` (cloud data platform choice) lands in `P1.S2.T1`.* | — | — | — |

### Upcoming Project 1 Decision Areas
- **`ADR-0001`:** Cloud data platform & BI/dashboard tooling (`P1.S2.T1`)
- **`ADR-0002`:** On-prem-to-cloud connectivity without inbound firewall ports (`P1.S2`)
- **Subsequent Project 1 ADRs:** Infrastructure as code, ingestion & change-capture strategy, transformation/modeling tool, and orchestration.
