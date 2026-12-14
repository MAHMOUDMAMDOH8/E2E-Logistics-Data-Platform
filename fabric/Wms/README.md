# WMS Source-to-Silver Pipeline (`fabric/Wms/`)

End-to-end Microsoft Fabric ingestion and Silver transformation pipeline for all **28 PostgreSQL WMS (`wms.*`) tables**, running across two separate schema-enabled Lakehouses (`lh_bronze` and `lh_silver`).

![WMS Source to Silver Fabric Pipeline](./source%20to%20silver%20.png)

---

## Contents

| File | Role |
| :--- | :--- |

---

## 28-Table Ingestion & Silver Strategy

1. **Incremental Copy Job (`24` tables → `lh_bronze.wms.*` in `APPEND` mode):**
   - **Standard audit watermark (`mod_ts`, 21 tables):** `app_user`, `asn_header`, `billing_rate`, `billing_record`, `carrier`, `carrier_service`, `cycle_count`, `inventory`, `license_plate`, `location`, `material`, `material_uom`, `order_header`, `owner`, `receipt_header`, `return_header`, `shipment`, `shipment_carton`, `task`, `warehouse`, `zone`.
   - **Indexed primary-key watermark (`txn_id`, 1 table):** `inventory_txn` (9.84M+ immutable ledger rows; uses B-tree PK `txn_id` instead of unindexed `create_ts` to avoid query timeouts).
   - **Alternate timestamp watermarks (`2` tables):** `receipt_line` (`received_ts`) and `sys_release` (`released_ts`).
2. **Full-Load Copy Job (`4` tables without timestamps → `lh_bronze.wms.*` in `OVERWRITE` mode):**
   - `asn_line`, `order_line`, `owner_warehouse`, and `return_line` (guarded in Silver by conflicting-duplicate checks, zero-reject enforcement, and `MIN_SNAPSHOT_RATIO = 0.5` volume drop protection).


---

## Key Governance & Cross-Lakehouse Features

- **Dynamic Cross-Lakehouse Resolution:** Uses `notebookutils.lakehouse.get("lh_bronze")` and `notebookutils.lakehouse.get("lh_silver")` to resolve canonical OneLake GUID `abfss://` paths at runtime, avoiding cross-lakehouse catalog errors between `lh_bronze` and `lh_silver`.
- **Restricted Consumer PII Shield:** The 6 restricted consignee columns on `wms.order_header` (`ship_to_name`, `ship_to_company`, `ship_to_address1`, `ship_to_address2`, `ship_to_phone`, `ship_to_email`) are excluded from `select_columns` so clear-text consumer PII never enters `lh_silver`.
- **Non-Blocking Quarantine & Audit Trail:**
  - Failed type casts (`try_cast`), null required/PK fields, non-positive keys, negative quantities, and conflicting snapshot keys are captured in `_errors` alongside `_raw_payload` and written to `lh_bronze/Files/quarantine/WMS/<table>` BEFORE updating Silver.
  - Watermarks in `lh_silver.WMS.silver_load_state` advance **only** after a successful Silver Delta write/merge.

