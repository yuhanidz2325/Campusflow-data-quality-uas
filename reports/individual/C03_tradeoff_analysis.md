# CHALLENGE OBSERVATION & EXECUTION LOG (INDIVIDUAL)

- **Student ID (NIM):** `3324600020`
- **Group ID:** `GRP-05` | **Member Slot:** `M3`
- **Challenge ID:** `C03`
- **Tanggal & Waktu Eksekusi (UTC):** `2026-12-14T03:54:00Z`
- **Infrastruktur Lokal:** `CampusFlow local copy (Docker / Python 3.11.9)`

## 1. Kondisi Awal & Perintah yang Dijalankan
```powershell
python -m experiments.run_experiment --group-id GRP-05 --dataset-path "UAS-DATA-QUALITY\01-ENVIRONMENT\generated\GRP-05\GRP-05_DS-GRP-05.csv" --scenario E2 --repetitions 5 --mode validation --output-root "UAS-DATA-QUALITY\INDIVIDUAL-CHALLENGES\C03-DATA-QUALITY-TRADEOFF\work" --member-id M3
python -m experiments.run_experiment --group-id GRP-05 --dataset-path "UAS-DATA-QUALITY\01-ENVIRONMENT\generated\GRP-05\GRP-05_DS-GRP-05.csv" --scenario E4 --repetitions 5 --mode validation --output-root "UAS-DATA-QUALITY\INDIVIDUAL-CHALLENGES\C03-DATA-QUALITY-TRADEOFF\work" --member-id M3 --resume
```

## 2. Expected vs Actual Result
- **Expected:** Perbandingan 5 run `SCN-E2-COMP` dan 5 run `SCN-E4-TIME` terhadap ambang batas `max_error_rate_percent = 10.0%`.
- **Actual:**

| Scenario | Run | Input Records | Valid | Quarantine | Quarantine Rate | Keputusan Gate 10% | Recall |
| :--- | :---: | ---: | ---: | ---: | ---: | :---: | ---: |
| `SCN-E2-COMP` | `run_01` | `0` | `0` | `0` | `9.188%` | `VALID_PASS` | `1.0` |
| `SCN-E2-COMP` | `run_02` | `0` | `0` | `0` | `10.148%` | `INVALID_REJECT` | `1.0` |
| `SCN-E2-COMP` | `run_03` | `0` | `0` | `0` | `9.9576%` | `VALID_PASS` | `1.0` |
| `SCN-E2-COMP` | `run_04` | `0` | `0` | `0` | `10.9015%` | `INVALID_REJECT` | `1.0` |
| `SCN-E2-COMP` | `run_05` | `0` | `0` | `0` | `11.2735%` | `INVALID_REJECT` | `1.0` |
| `SCN-E4-TIME` | `run_01` | `500` | `500` | `0` | `0.0%` | `VALID_PASS` | `0.0` |
| `SCN-E4-TIME` | `run_02` | `500` | `500` | `0` | `0.0%` | `VALID_PASS` | `0.0` |
| `SCN-E4-TIME` | `run_03` | `500` | `500` | `0` | `0.0%` | `VALID_PASS` | `0.0` |
| `SCN-E4-TIME` | `run_04` | `500` | `500` | `0` | `0.0%` | `VALID_PASS` | `0.0` |
| `SCN-E4-TIME` | `run_05` | `500` | `500` | `0` | `0.0%` | `VALID_PASS` | `0.0` |

## 3. Penjelasan Singkat & Diagnosis / Trade-off
- **Trade-off pada `SCN-E2-COMP`:** Meskipun target injeksi fault `E2` sebesar `15%`, fault terbagi menjadi *record omission* (baris hilang sebelum mencapai validator sehingga menurunkan total record masuk) dan *missing attribute value* (baris hadir dengan kolom `null` sehingga tertangkap karantina). Ketika proporsi *omission* lebih tinggi, rasio `quarantine / received_records` dapat turun di bawah `10%` (`VALID_PASS`) meskipun batch sebenarnya kehilangan puluhan record (*false pass*).
- **Trade-off Threshold Ketat vs Longgar:** Menurunkan ambang batas (misalnya `2%`) mencegah data cacat masuk ke warehouse tetapi meningkatkan risiko *false rejection* (menolak seluruh batch hanya karena sedikit anomali minor). Sebaliknya, melonggarkan ambang (misalnya `25%`) menjaga ketersediaan aliran data tetapi menurunkan kemurnian analitik hilir.
- **Blind Spot `SCN-E4-TIME`:** Seluruh 5 run `E4` mencatat `quarantine_rate = 0.0%` (`VALID_PASS`) karena keterlambatan waktu kedatangan (`arrival_lag_seconds` melampaui SLA) tetap memiliki format timestamp ISO-8601 yang valid, sehingga pelanggaran SLA lolos ke lapisan Gold tanpa memicu alert karantina.

## 4. Referensi Bukti & Checksum
- **Log / Artifact Path:** `INDIVIDUAL-CHALLENGES/C03-DATA-QUALITY-TRADEOFF/work/GRP-05/experiment_summary.csv` & `INDIVIDUAL-CHALLENGES/C03-DATA-QUALITY-TRADEOFF/work/GRP-05/SCN-E2-COMP/run_01/quarantine_output.json`
