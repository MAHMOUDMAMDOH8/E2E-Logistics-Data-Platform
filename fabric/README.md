# Microsoft Fabric Medallion Implementation (`fabric/`)

This directory contains the **Microsoft Fabric** Data Factory pipelines and PySpark notebooks powering the Harborline Logistics Medallion Lakehouse (`Bronze → Silver → Gold`).

---

## Workspace & Lakehouse Topology

- **Workspaces:** `Harborline-Dev` (development & integration) and `Harborline-Prod` (production)
- **Schema-Enabled OneLake Lakehouses:**
  - **`lh_bronze`** — Raw immutable / snapshot ingestion tables organized by source schema (e.g., `wms.*`) plus `Files/landing/` and `Files/quarantine/<SOURCE>/<table_name>/` for rejected records.
  - **`lh_silver`** — Validated, typed, deduplicated, PII-governed Delta tables plus operational metadata tables (`WMS.silver_table_config`, `WMS.silver_load_state`, `WMS.silver_audit`).
  - **`lh_gold`** — Kimball Star-Schema Conformed Dimensions (`dim_*`), Atomic Facts (`fact_*`), and BI Consumption Marts (`mart_*`) serving Power BI Direct Lake dashboards (`P1`–`P8`).
- **On-Premises Connectivity:** Outbound-only **On-Premises Data Gateway (`Harborline-Gateway`)** connecting to the simulated on-prem PostgreSQL 17 databases (`wms`, `ax2012`, `iot`) without opening inbound firewall ports.

---

## Source Modules

| Folder | Source System | Status | Description |
| :--- | :--- | :--- | :--- |
| [`Wms/`](Wms/README.md) | PostgreSQL — Warehouse Management System (`wms.*`, 28 tables) | **Complete (Source → Bronze → Silver)** | Parallel incremental + full-load Copy Jobs orchestrated with config-driven PySpark SCD1 validation, PII filtering, quarantine routing, and audit logging. |
