# INDIVIDUAL CHALLENGE SUMMARY — 3324600020 (Yuhanidz Habibah)

- **Group ID:** `GRP-05` | **Member Role:** `M3`
- **Tanggal Penyelesaian:** `2026-12-14`
- **Status Kesiapan Random Demonstration:** `SIAP UNTUK SEMUA C01-C04`

---

## Ringkasan Pelaksanaan C01-C04 (Infrastruktur Lokal Sendiri)

| Challenge | Judul | Status Eksekusi | Path Bukti Utama | Temuan Kunci & Checksum / Angka Aktual |
| :---: | :--- | :---: | :--- | :--- |
| **C01** | Fault Diagnosis | `DONE` | `C01-FAULT-DIAGNOSIS/diagnosis_report.md` | `E1 Precision=1.0, Recall=0.6, F1=0.75, Quarantine=9.0%`; `E3 Recall=0.0, FN=75, Quarantine=0.0%` |
| **C02** | Pipeline Recovery | `DONE` | `C02-PIPELINE-RECOVERY/recovery_log.md` | Preflight `-CheckDocker` `ACTIVE_CONTAINERS=13`, `--resume` memulihkan `run_04` (`5/5 COMPLETED`), `warehouse_db=146` (`ProdDBUntouched=True`) |
| **C03** | Data Quality Trade-off | `DONE` | `C03-DATA-QUALITY-TRADEOFF/tradeoff_analysis.md` | `E2` bervariasi di sekitar gate `10%` akibat rasio *omission* vs *missing value*; `E4` `quarantine=0.0%` (`VALID_PASS`) namun membawa *SLA breach* |
| **C04** | Reproducibility | `DONE` | `C04-REPRODUCIBILITY/reproducibility_report.md` | `Seed A (202605)` = `2c6d3fcd8fee34a6f8915635371fc808d2c17b9b9091da63ade2b4c4b9b7fa3e` (identik 2x); `Seed B (202705)` = `5769dc8837e43ff653d5af579aff34436a8c117798b225efab89327c38aa2e40` |

---

## Refleksi Teknis Singkat per Challenge
1. **C01 (Fault Diagnosis):** `BatchValidator` bekerja pada aturan kontrak baris-tunggal (format ID, rentang numerik, dan kalkulasi `subtotal = quantity * unit_price`), sehingga menangkap error aritmetika/sintaks pada `E1` (`Precision = 1.0`, `Recall = 0.6`, `45` record terkarantina) namun meloloskan `30` fault semantik katalog serta seluruh `75` fault konsistensi lintas-baris (`E3`, `FN = 75`, `Recall = 0.0`).
2. **C02 (Pipeline Recovery):** Mekanisme `--resume` membaca `run_manifest.json` untuk melewati `run_01`, `run_02`, `run_03`, dan `run_05` serta mengeksekusi ulang secara presisi `run_04` yang terhapus tanpa menimpa run lain (`Completed=5/5`). Isolasi direktori uji dan `warehouse_exp_db` menjaga database produksi `warehouse_db` tetap utuh (`146` baris).
3. **C03 (Data Quality Trade-off):** Pada skenario `E2` (target fault `15%`), fluktuasi proporsi *record omission* (hilang sebelum masuk validator) terhadap *missing value* (terdeteksi validator) membuat `quarantine_rate` bervariasi di sekitar gerbang `10%` (`INVALID_REJECT` vs `VALID_PASS`). Sebaliknya, pada `E4`, `0.0%` karantina (`VALID_PASS`) menutupi adanya pelanggaran keterlambatan waktu (*SLA breach*) yang lolos hingga hilir.
4. **C04 (Reproducibility):** Eksekusi berulang menggunakan `generation_seed = 202605` dan `group_date = 2026-11-26` menghasilkan `canonical_records_sha256` yang 100% identik (`2c6d3fcd...`), membuktikan determinisme generator dataset. Pengubahan seed menjadi `202705` menghasilkan hash kriptografis berbeda (`5769dc88...`) dengan tetap menjaga `500` record valid (`0` quarantine).
