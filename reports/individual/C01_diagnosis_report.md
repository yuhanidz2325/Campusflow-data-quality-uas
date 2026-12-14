# CHALLENGE OBSERVATION & EXECUTION LOG (INDIVIDUAL)

- **Student ID (NIM):** `3324600020`
- **Group ID:** `GRP-05` | **Member Slot:** `M3`
- **Challenge ID:** `C01`
- **Tanggal & Waktu Eksekusi (UTC):** `2026-12-14T03:50:00Z`
- **Infrastruktur Lokal:** `CampusFlow local copy (Docker / Python 3.11.9)`

## 1. Kondisi Awal & Perintah yang Dijalankan
```powershell
python -m experiments.run_experiment --group-id GRP-05 --dataset-path "UAS-DATA-QUALITY\01-ENVIRONMENT\generated\GRP-05\GRP-05_DS-GRP-05.csv" --scenario E1 --repetitions 1 --mode validation --output-root "UAS-DATA-QUALITY\INDIVIDUAL-CHALLENGES\C01-FAULT-DIAGNOSIS\work" --member-id M3
python -m experiments.run_experiment --group-id GRP-05 --dataset-path "UAS-DATA-QUALITY\01-ENVIRONMENT\generated\GRP-05\GRP-05_DS-GRP-05.csv" --scenario E3 --repetitions 1 --mode validation --output-root "UAS-DATA-QUALITY\INDIVIDUAL-CHALLENGES\C01-FAULT-DIAGNOSIS\work" --member-id M3 --resume
```

## 2. Expected vs Actual Result
- **Expected:** `SCN-E1-ACC run_01` mengkarantina fault sintaks/aritmetika (`recall` ~0.55-0.68) dan meloloskan fault semantik; `SCN-E3-CONS run_01` menghasilkan `quarantine = 0` (`recall = 0.0`, `FN = 75`).
- **Actual:**
  - `SCN-E1-ACC run_01`: `precision = 1.0`, `recall = 0.6`, `f1_score = 0.75`, `accuracy = 0.94`, `specificity_tnr = 1.0`, `false_positive_rate = 0.0`, `quarantine_rate_percent = 9.0%` (`45` record masuk karantina, `30` fault semantik lolos sebagai *False Negative*).
  - `SCN-E3-CONS run_01`: `precision = None (N/A)`, `recall = 0.0`, `f1_score = None (N/A)`, `accuracy = 0.85`, `specificity_tnr = 1.0`, `false_positive_rate = 0.0`, `quarantine_rate_percent = 0.0%` (`TN = 425`, `FN = 75`, `0` record dikarantina).

## 3. Penjelasan Singkat & Diagnosis / Trade-off
- `BatchValidator` dan quarantine writer bekerja pada level kontrak skema baris-tunggal (validasi tipe data, pola regex ID, rentang numerik, dan konsistensi aritmetika `subtotal = quantity * unit_price`). Pada `SCN-E1-ACC`, error kalkulasi harga/subtotal langsung tertangkap (`TP = 45`, `Precision = 1.0`), sedangkan penyimpangan nilai semantik katalog yang masih valid secara tipe data lolos (`FN = 30`).
- Pada `SCN-E3-CONS`, validator bersifat *stateless* per baris sehingga tidak memeriksa duplikasi `transaction_id` maupun konflik relasional lintas-baris (`FN = 75`, `Recall = 0.0`). Jika diteruskan tanpa deduplikasi di lapisan Spark Silver (`MERGE`), rekaman duplikat ini akan menggandakan agregasi pendapatan pada tabel fakta Gold.

## 4. Referensi Bukti & Checksum
- **Log / Artifact Path:** `INDIVIDUAL-CHALLENGES/C01-FAULT-DIAGNOSIS/work/GRP-05/SCN-E1-ACC/run_01/quarantine_output.json` & `INDIVIDUAL-CHALLENGES/C01-FAULT-DIAGNOSIS/work/GRP-05/SCN-E3-CONS/run_01/experiment_result.json`
- **Dataset Canonical SHA-256:** `2c6d3fcd8fee34a6f8915635371fc808d2c17b9b9091da63ade2b4c4b9b7fa3e`
