# WMS Source-to-Silver Pipeline (`fabric/Wms/`)

End-to-end Microsoft Fabric ingestion and Silver transformation pipeline for all **28 PostgreSQL WMS (`wms.*`) tables**, running across two separate schema-enabled Lakehouses (`lh_bronze` and `lh_silver`).

![WMS Source to Silver Fabric Pipeline](./source%20to%20silver%20.png)

---

## Contents

| File | Role |
| :--- | :--- |
| [`Data Pipeline/pl_wms_etl.json`](Data%20Pipeline/pl_wms_etl.json) & [`manifest.json`](Data%20Pipeline/manifest.json) | Exported Fabric Data Pipeline orchestrating the parallel Copy Jobs (`incremental` + `full load` + `wms_keys` manifest) followed by `Silver_config` and `bronze_to_silver`. |
| [`Silver_config.ipynb`](Silver_config.ipynb) | Creates and seeds `WMS.silver_table_config` in **`lh_silver`** (all 28 WMS tables) with typed Spark `STRUCT` validation rules, casts, primary keys, watermarks, SCD1/SCD2 strategies, delete strategies, and PII exclusions. |
| [`bronze_to_silver.ipynb`](bronze_to_silver.ipynb) | Metadata-driven PySpark engine reading from **`lh_bronze`** (`Tables/wms/<table>` & `Tables/wms_keys/<table>`), applying trimming/casting/DQ rules, routing rejects to **`lh_bronze`** (`Files/quarantine/WMS/<table>`), and merging SCD1, SCD2, snapshot diffs, and hard-delete/purge flags + watermarks + run telemetry into **`lh_silver`** (`WMS` schema). |
| [`source to silver .png`](source%20to%20silver%20.png) | Verified end-to-end execution run of `pl_wms_etl` in `Harborline-Dev`. |

---

## 28-Table Ingestion & Silver Strategy

1. **Incremental Copy Job (`24` tables → `lh_bronze.wms.*` in `APPEND` mode):**
   - **Standard audit watermark (`mod_ts`, 21 tables):** `app_user`, `asn_header`, `billing_rate`, `billing_record`, `carrier`, `carrier_service`, `cycle_count`, `inventory`, `license_plate`, `location`, `material`, `material_uom`, `order_header`, `owner`, `receipt_header`, `return_header`, `shipment`, `shipment_carton`, `task`, `warehouse`, `zone`.
   - **Indexed primary-key watermark (`txn_id`, 1 table):** `inventory_txn` (9.84M+ immutable ledger rows; uses B-tree PK `txn_id` instead of unindexed `create_ts` to avoid query timeouts).
   - **Alternate timestamp watermarks (`2` tables):** `receipt_line` (`received_ts`) and `sys_release` (`released_ts`).
2. **Full-Load Copy Job (`4` tables without timestamps → `lh_bronze.wms.*` in `OVERWRITE` mode):**
   - `asn_line`, `order_line`, `owner_warehouse`, and `return_line` (guarded in Silver by conflicting-duplicate checks, zero-reject enforcement, and `MIN_SNAPSHOT_RATIO = 0.5` volume drop protection).
3. **SCD Type 2 & Hard-Delete / Purge Tracking (`P1.S4`):**
   - **SCD Type 2 (`2` tables):** `billing_rate` and `material` (`enabled = True`, `load_strategy = "SCD2"`) maintain chained `_valid_from_utc`, `_valid_to_utc`, `_is_current`, and `_scd2_key` history via atomic staged Delta `MERGE`.
   - **Hard Deletes & 180-Day Task Retention:** `SNAPSHOT_DIFF` soft-deletes missing rows on the 4 `OVERWRITE` tables (`order_line`, `asn_line`, `owner_warehouse`, `return_line`), `PK_MANIFEST` reconciles hard deletes across the 9 incremental deleting tables, and `PK_MANIFEST_KEEP_PURGED` preserves `WMS.task` history beyond the nightly 180-day purge (`RETENTION_PURGED` vs `OPERATIONAL_DELETE`).

---

## Key Governance & Cross-Lakehouse Features

- **Dynamic Cross-Lakehouse Resolution:** Uses `notebookutils.lakehouse.get("lh_bronze")` and `notebookutils.lakehouse.get("lh_silver")` to resolve canonical OneLake GUID `abfss://` paths at runtime, avoiding cross-lakehouse catalog errors between `lh_bronze` and `lh_silver`.
- **Restricted Consumer PII Shield:** The 6 restricted consignee columns on `wms.order_header` (`ship_to_name`, `ship_to_company`, `ship_to_address1`, `ship_to_address2`, `ship_to_phone`, `ship_to_email`) are excluded from `select_columns` so clear-text consumer PII never enters `lh_silver`.
- **Non-Blocking Quarantine & Audit Trail:**
  - Failed type casts (`try_cast`), null required/PK fields, non-positive keys, negative quantities, and conflicting snapshot keys are captured in `_errors` alongside `_raw_payload` and written to `lh_bronze/Files/quarantine/WMS/<table>` BEFORE updating Silver.
  - Watermarks in `lh_silver.WMS.silver_load_state` advance **only** after a successful Silver Delta write/merge.
  - Every table run records row counts (`rows_read`, `rows_valid`, `rows_rejected`, `rows_deleted`, `rows_purged`), timestamps, status (`SUCCESS`, `SUCCESS_WITH_REJECTS`, `FAILED`), and any error message in `lh_silver.WMS.silver_audit`.
