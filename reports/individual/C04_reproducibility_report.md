# CHALLENGE OBSERVATION & EXECUTION LOG (INDIVIDUAL)

- **Student ID (NIM):** `3324600020`
- **Group ID:** `GRP-05` | **Member Slot:** `M3`
- **Challenge ID:** `C04`
- **Tanggal & Waktu Eksekusi (UTC):** `2026-12-14T03:56:00Z`
- **Infrastruktur Lokal:** `CampusFlow local copy (PowerShell / Python 3.11.9)`

## 1. Kondisi Awal & Perintah yang Dijalankan
```powershell
powershell -ExecutionPolicy Bypass -File "UAS-DATA-QUALITY\scripts\uas-generate-data.ps1" -GroupConfigPath "UAS-DATA-QUALITY\config\group_config.json" -OutputDir "UAS-DATA-QUALITY\INDIVIDUAL-CHALLENGES\C04-REPRODUCIBILITY\run_seedA_1"
powershell -ExecutionPolicy Bypass -File "UAS-DATA-QUALITY\scripts\uas-generate-data.ps1" -GroupConfigPath "UAS-DATA-QUALITY\config\group_config.json" -OutputDir "UAS-DATA-QUALITY\INDIVIDUAL-CHALLENGES\C04-REPRODUCIBILITY\run_seedA_2"
powershell -ExecutionPolicy Bypass -File "UAS-DATA-QUALITY\scripts\uas-generate-data.ps1" -GroupConfigPath "UAS-DATA-QUALITY\INDIVIDUAL-CHALLENGES\C04-REPRODUCIBILITY\seedB_config.json" -OutputDir "UAS-DATA-QUALITY\INDIVIDUAL-CHALLENGES\C04-REPRODUCIBILITY\run_seedB"
```

## 2. Expected vs Actual Result
- **Expected:** `run_seedA_1` dan `run_seedA_2` (`seed = 202605`) memiliki `canonical_records_sha256` yang 100% identik dengan Dataset B kelompok, sedangkan `run_seedB` (`seed = 202705`) menghasilkan hash berbeda dengan tetap `500` record valid (`0` quarantine).
- **Actual:**

| Run Uji | Config Source | `group_date` | `generation_seed` | Records | Valid / Quarantine | `canonical_records_sha256` | Status Kecocokan |
| :--- | :--- | :---: | :---: | ---: | :---: | :--- | :---: |
| **Dataset B Resmi** | `config/group_config.json` | `2026-11-26` | `202605` | `500` | `500 / 0` | `2c6d3fcd8fee34a6f8915635371fc808d2c17b9b9091da63ade2b4c4b9b7fa3e` | `BASELINE` |
| `run_seedA_1` | `config/group_config.json` | `2026-11-26` | `202605` | `500` | `500 / 0` | `2c6d3fcd8fee34a6f8915635371fc808d2c17b9b9091da63ade2b4c4b9b7fa3e` | `IDENTIK (100%)` |
| `run_seedA_2` | `config/group_config.json` | `2026-11-26` | `202605` | `500` | `500 / 0` | `2c6d3fcd8fee34a6f8915635371fc808d2c17b9b9091da63ade2b4c4b9b7fa3e` | `IDENTIK (100%)` |
| `run_seedB` | `seedB_config.json` | `2026-11-26` | `202705` | `500` | `500 / 0` | `5769dc8837e43ff653d5af579aff34436a8c117798b225efab89327c38aa2e40` | `BERBEDA (DETERMINISTIK)` |

## 3. Penjelasan Singkat & Diagnosis / Trade-off
- Generator dataset menggunakan PRNG deterministik yang diinisialisasi oleh `generation_seed = 202605` dan `group_date = 2026-11-26`, sehingga keempat anggota kelompok `GRP-05` di empat mesin berbeda dijamin memperoleh 500 record dasar yang identik secara kriptografis (`canonical_records_sha256` sama).
- `canonical_records_sha256` menghitung hash atas isi record terkanonisasi (tidak terpengaruh perbedaan *line ending* CRLF/LF sistem operasi), berbeda dengan `raw_file_sha256` yang menghitung byte mentah file CSV. Pemisahan `generation_seed` dari `fault_injection_seed` memastikan dataset dasar selalu tetap sementara variasi error antar-repetisi `E0-E4` tetap terkendali.

## 4. Referensi Bukti & Checksum
- **Log / Artifact Path:** `INDIVIDUAL-CHALLENGES/C04-REPRODUCIBILITY/run_seedA_1/GRP-05_dataset_manifest.json`, `run_seedA_2/GRP-05_dataset_manifest.json`, dan `run_seedB/GRP-05_dataset_manifest.json`
- **SHA-256 Seed A:** `2c6d3fcd8fee34a6f8915635371fc808d2c17b9b9091da63ade2b4c4b9b7fa3e`
- **SHA-256 Seed B:** `5769dc8837e43ff653d5af579aff34436a8c117798b225efab89327c38aa2e40`
