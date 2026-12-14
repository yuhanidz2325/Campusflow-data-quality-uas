# CampusFlow Data Quality & End-to-End Pipeline Observability (GRP-05)

Dokumentasi eksperimen penjaminan kualitas data (*Data Quality Engineering*) pada arsitektur *Lakehouse & Modern Data Warehouse* (**Apache Airflow, MinIO Delta Lake, Apache Spark, dbt, dan PostgreSQL**) untuk studi kasus transaksi kantin **CampusFlow** (`GRP-05` — Member `M3` / Yuhanidz Habibah, NIM `3324600020`).

## Ringkasan Hasil Eksperimen (`M3`)
- **Dataset B (`DS-GRP-05`):** 500 record deterministik (`group_date: 2026-11-26`, `generation_seed: 202605`, Canonical SHA-256: `2c6d3fcd8fee34a6f8915635371fc808d2c17b9b9091da63ade2b4c4b9b7fa3e`).
- **Full-Stack Execution (`SCN-E3-CONS`):** Sukses *end-to-end* (`airflow_state: success`, durasi `185.021s`), deduplikasi Spark Silver `MERGE` mereduksi `500` record menjadi `441` transaksi unik pada `gold.fct_canteen_transactions`, lulus `57/57` pengujian `dbt test`, dengan database produksi `warehouse_db` tetap terisolasi (`ProdDBUntouched = True`).

## Struktur Dokumentasi
- **Laporan Kelompok:** [`reports/group/Laporan_Akhir_GRP-05.md`](reports/group/Laporan_Akhir_GRP-05.md)
- **Laporan Individual Challenge (`C01–C04`):** [`reports/individual/INDIVIDUAL-SUMMARY.md`](reports/individual/INDIVIDUAL-SUMMARY.md)
- **Artefak Metrik & Preflight:** [`artifacts/`](artifacts/)
- **Bukti Tangkapan Layar (*Screenshots*):** [`docs/images/`](docs/images/)
