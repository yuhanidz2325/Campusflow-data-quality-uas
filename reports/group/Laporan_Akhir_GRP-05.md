# Laporan Akhir Eksperimen Data Quality & Pipeline Observability (GRP-05)

## 1. Identitas Kelompok & Pembagian Kerja
- **Group ID:** `GRP-05`
- **Dataset B Kelompok:** `DS-GRP-05` (`500` record deterministik, `group_date: 2026-11-26`, `generation_seed: 202605`)
  - **Raw SHA-256:** `4278ec879e728b5b49b0a175d98cb1e82555fa35224c8b136cc474bc78a70b62`
  - **Canonical SHA-256:** `2c6d3fcd8fee34a6f8915635371fc808d2c17b9b9091da63ade2b4c4b9b7fa3e`
  - **Experiment Matrix SHA-256:** `cf06ec774f41582a7cc9f186455bd1dd7b91741fc2bcf469f2a59f803a0f0f69`
- **Dokumentasi & Artefak Lengkap (GitHub):** [github.com/yuhanidz2325/Campusflow-data-quality-uas](https://github.com/yuhanidz2325/Campusflow-data-quality-uas)

| Anggota | Nama / NIM | Host Machine ID | Jatah Validation (`25` Runs) | Jatah Full-Stack (`5` Runs) | Total | Status |
| :--- | :--- | :--- | :--- | :--- | :---: | :--- |
| **M1** | Linda (Koordinator) | `HOST-1cc3bea96a` | `SCN-E0-BASE` (`R01–R05`), `SCN-E1-ACC` (`R01–R02`) — 7 run | `SCN-E0-BASE`, `SCN-E1-ACC` (`run_01`) — 2 run | 9 | Terbukti (`9/9` valid) |
| **M2** | Anggota 2 (`3324600009`) | `HOST-8a208999b8` | `SCN-E1-ACC` (`R03–R05`), `SCN-E2-COMP` (`R01–R03`) — 6 run | `SCN-E2-COMP` (`run_01`) — 1 run | 7 | Terbukti (`7/7` valid) |
| **M3** | Yuhanidz Habibah (`3324600020`) | `HOST-f936c64eb2` | `SCN-E2-COMP` (`R04–R05`), `SCN-E3-CONS` (`R01–R04`) — 6 run | `SCN-E3-CONS` (`run_01`) — 1 run | 7 | Terbukti (`7/7` valid) |
| **M4** | Anggota 4 | `HOST-7221ae4b7a` | `SCN-E3-CONS` (`R05`), `SCN-E4-TIME` (`R01–R05`) — 6 run | `SCN-E4-TIME` (`run_01`) — 1 run | 7 | Terbukti (`7/7` valid) |
| **Total** | **GRP-05** | **4 Operator** | **25 Validation Runs** | **5 Full-Stack Runs** | **30** | **100% Terkonsolidasi** |

---

## 2. Hasil Eksperimen Jalur Validation-Boundary (`25` Runs: `E0–E4`)
Seluruh `25` *validation runs* (`5` repetisi per skenario) telah divalidasi dengan `Included = 25`, `Excluded = 0`, `Missing = 0`, `evaluation_valid = True`, dan `conservation_valid = True`.

| Skenario | Kode | Runs | Completeness (Eq.7) | Post-Quarantine Purity | Quarantine Rate (%) | Precision | Recall | F1-Score | SLA Breach | Latency / Record (ms) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Baseline** | `E0` | 5 | `1.0000` | `1.0000` | `0.00%` | `N/A` | `N/A` | `N/A` | `0.0` | `0.0155` |
| **Accuracy Fault** | `E1` | 5 | `1.0000` | `0.9312` (`±0.0027`) | `8.72%` (`±0.27%`) | `1.0000` | `0.5813` (`±0.0179`) | `0.7351` (`±0.0143`) | `0.0` | `0.0161` |
| **Completeness Fault** | `E2` | 5 | `0.8500` | `1.0000` | `10.29%` (`±0.82%`) | `1.0000` | `1.0000` | `1.0000` | `0.0` | `0.0157` |
| **Consistency Fault** | `E3` | 5 | `1.0000` | `0.8500` | `0.00%` | `N/A` | `0.0000` | `N/A` | `0.0` | `0.0191` |
| **Timeliness Fault** | `E4` | 5 | `1.0000` | `0.8500` | `0.00%` | `N/A` | `0.0000` | `N/A` | `75.0` | `0.0457` |

### Analisis Temuan Utama (`E0–E4`)
1. **Baseline (`SCN-E0-BASE`):** Seluruh `500` record lolos tanpa karantina (`purity = 1.0000`, `FPR = 0.0000`), membuktikan tidak ada *false alarm* pada validator skema awal.
2. **Accuracy Fault (`SCN-E1-ACC`):** Validator mencatat `precision = 1.0000` (`0` *false positive*), namun `recall = 0.5813` (`42–45` dari `75` anomali terkarantina). Sekitar `30–33` mutasi nilai numerik masih berada dalam batas domain wajar (*plausible range*) sehingga lolos sebagai *false negative*, menurunkan `post_quarantine_purity` menjadi `0.9312`.
3. **Completeness Fault (`SCN-E2-COMP`):** Rata-rata `26.2` record hilang (*omission*) dari `500` record, sehingga `473.8` record masuk ke validator. Seluruh mutasi nilai kosong (`null`) pada kolom wajib terdeteksi sempurna (`precision = 1.0000`, `recall = 1.0000`, `f1_score = 1.0000`), menjaga `post_quarantine_purity = 1.0000` pada output valid.
4. **Consistency Fault (`SCN-E3-CONS`):** Injeksi `75` duplikasi/inkonsistensi lintas-baris tidak terdeteksi oleh validator *stateless* berbasis baris tunggal (`quarantine_rate = 0.00%`, `recall = 0.0000`), menyebabkan seluruh `75` record inkonsisten lolos ke tahap valid (`post_quarantine_purity = 0.8500`).
5. **Timeliness Fault (`SCN-E4-TIME`):** Terjadi `75.0` pelanggaran SLA keterlambatan (*late-arriving events*), tetapi validator skema tidak memeriksa kesegaran *timestamp* terhadap batas SLA sehingga `recall = 0.0000` dan `post_quarantine_purity = 0.8500`.

---

## 3. Hasil Eksperimen Jalur Full-Stack Container (`5` Runs: `E0–E4`)
Seluruh `5` eksekusi *end-to-end* pada pipeline **Apache Airflow → MinIO Delta Lake (Bronze/Silver) → Apache Spark → dbt → PostgreSQL (`warehouse_exp_db`)** berstatus `success` dan menjaga database produksi (`warehouse_db`) tetap terisolasi (`ProdDBUntouched = True`).

| Skenario | Operator | Airflow DAG Run ID | Durasi (s) | Valid Input | Quarantined | Gold Fact Rows (`warehouse_exp_db`) | `dbt test` Pass | Prod DB Rows (`warehouse_db`) |
| :--- | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| `SCN-E0-BASE` | `M1` | `fs_GRP-05_SCN-E0-BASE_r01_20261214T032324` | `162.293` | `500` | `0` | `460` | `57` | `47` |
| `SCN-E1-ACC` | `M1` | `fs_GRP-05_SCN-E1-ACC_r01_20261214T032609` | `147.474` | `455` | `45` | `415` | `57` | `47` |
| `SCN-E2-COMP` | `M2` | `fs_GRP-05_SCN-E2-COMP_r01_20261213T132351` | `337.571` | `425` | `43` | `389` | `58` | `142` |
| `SCN-E3-CONS` | `M3` | `fs_GRP-05_SCN-E3-CONS_r01_20261213T225906` | `185.021` | `500` | `0` | `441` | `57` | `146` |
| `SCN-E4-TIME` | `M4` | `fs_GRP-05_SCN-E4-TIME_r01_20261213T080431` | `692.210` | `500` | `0` | `460` | `57` | `238` |

### Insight Arsitektural Lintas-Layer (*Validation Boundary* vs *Full-Stack Lakehouse*)
- **Peran Krusial Spark Silver `MERGE` pada `SCN-E3-CONS` (`M3`):** Meskipun validator *stateless* di gerbang masuk meloloskan seluruh `500` baris (`0` karantina), lapisan **Spark Silver Delta `MERGE`** berhasil melakukan deduplikasi berbasis kunci bisnis dan mereduksi `500` baris menjadi **`441` baris unik** pada tabel mart `gold.fct_canteen_transactions`, serta lulus **`57/57` pengujian `dbt test`**.
- **Pertahanan Berlapis (*Defense-in-Depth*):** Pengujian *validation-boundary* di awal pipeline efektif menyaring cacat kelengkapan (`E2`, `recall = 1.0`) dan anomali akurasi eksplisit (`E1`, `precision = 1.0`), sementara transformasi *stateful* di lapisan Silver Spark dan pengujian relasional `dbt` menutup celah konsistensi lintas-baris (`E3`).

---

## 4. Lampiran Visual & Artefak
- **Grafik Perbandingan Antar-Skenario (`E0–E4`):** [`docs/images/scenario_comparison.png`](../../docs/images/scenario_comparison.png)
- **Grafik Variasi Antar-Repetisi (`R01–R05`):** [`docs/images/repetition_variation.png`](../../docs/images/repetition_variation.png)
- **Statistik Lengkap CSV:** [`artifacts/scenario_statistics.csv`](../../artifacts/scenario_statistics.csv) & [`artifacts/group_fullstack_summary.csv`](../../artifacts/group_fullstack_summary.csv)
- **Ringkasan Individual Challenge (`C01–C04` — M3):** [`reports/individual/INDIVIDUAL-SUMMARY.md`](../individual/INDIVIDUAL-SUMMARY.md)
