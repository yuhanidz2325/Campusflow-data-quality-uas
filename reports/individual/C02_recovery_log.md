# CHALLENGE OBSERVATION & EXECUTION LOG (INDIVIDUAL)

- **Student ID (NIM):** `3324600020`
- **Group ID:** `GRP-05` | **Member Slot:** `M3`
- **Challenge ID:** `C02`
- **Tanggal & Waktu Eksekusi (UTC):** `2026-12-14T03:52:00Z`
- **Infrastruktur Lokal:** `CampusFlow local copy (Docker Compose 13 containers / Python 3.11.9)`

## 1. Kondisi Awal & Perintah yang Dijalankan
```powershell
powershell -ExecutionPolicy Bypass -File "UAS-DATA-QUALITY\scripts\uas-preflight.ps1" -CheckDocker -StudentUasRoot "UAS-DATA-QUALITY\INDIVIDUAL-CHALLENGES\C02-PIPELINE-RECOVERY\preflight_before"
python -m experiments.run_experiment --group-id GRP-05 --dataset-path "UAS-DATA-QUALITY\01-ENVIRONMENT\generated\GRP-05\GRP-05_DS-GRP-05.csv" --scenario E0 --repetitions 5 --mode validation --output-root "UAS-DATA-QUALITY\INDIVIDUAL-CHALLENGES\C02-PIPELINE-RECOVERY\work" --member-id M3
Remove-Item "UAS-DATA-QUALITY\INDIVIDUAL-CHALLENGES\C02-PIPELINE-RECOVERY\work\GRP-05\SCN-E0-BASE\run_04\run_manifest.json" -Force
python -m experiments.run_experiment --group-id GRP-05 --dataset-path "UAS-DATA-QUALITY\01-ENVIRONMENT\generated\GRP-05\GRP-05_DS-GRP-05.csv" --scenario E0 --repetitions 5 --mode validation --output-root "UAS-DATA-QUALITY\INDIVIDUAL-CHALLENGES\C02-PIPELINE-RECOVERY\work" --member-id M3 --resume
docker compose exec -T postgres psql -U warehouse_user -d warehouse_db -t -A -c "SELECT COUNT(*) FROM gold.fct_canteen_transactions;"
```

## 2. Expected vs Actual Result
- **Expected:** Preflight `-CheckDocker` melapor `ACTIVE_CONTAINERS=13`, Airflow API & `dbt` siap, `--resume` melewati 4 run sukses (`SKIPPED_ALREADY_COMPLETED`) dan memulihkan `run_04` hingga `Completed=5/5 Failed=0`, serta database produksi `warehouse_db` tidak tercemar.
- **Actual:**
  - Preflight `-CheckDocker`: `PASS` (`READY`, `ACTIVE_CONTAINERS = 13`, Airflow API healthcheck OK, toolchain `dbt` tersedia di `airflow-scheduler`, `warehouse_exp_db` siap).
  - Recovery `--resume`: Melewati `run_01`, `run_02`, `run_03`, `run_05` dan mengeksekusi ulang tepat `run_04` sehingga menghasilkan `Completed=5/5 Failed=0 DatasetImmutable=True`.
  - Verifikasi `warehouse_db`: `SELECT COUNT(*) FROM gold.fct_canteen_transactions;` mengembalikan `146` baris (utuh sesuai baseline lokal awal sebelum eksperimen, `ProdDBUntouched=True`).

## 3. Penjelasan Singkat & Diagnosis / Trade-off
- Flag `--resume` memeriksa keberadaan dan status `COMPLETED` pada `run_manifest.json` setiap repetisi, sehingga hanya `run_04` yang kehilangan manifest-nya yang dijalankan ulang tanpa menimpa empat repetisi lain (berbeda dengan `--force` yang mengulang seluruh batch).
- Pemisahan direktori kerja terisolasi (`C02-PIPELINE-RECOVERY/work`) serta pemisahan database eksperimen (`warehouse_exp_db`) dari database produksi (`warehouse_db`) menjamin proses pemulihan berjalan non-destruktif tanpa menghapus volume Docker (`down -v` dihindari).

## 4. Referensi Bukti & Checksum
- **Log / Artifact Path:** `INDIVIDUAL-CHALLENGES/C02-PIPELINE-RECOVERY/preflight_before/01-ENVIRONMENT/preflight_GRP-05.json` & `INDIVIDUAL-CHALLENGES/C02-PIPELINE-RECOVERY/work/GRP-05/group_execution_summary.json`
- **Database Row Count (`warehouse_db`):** `146` rows (`ProdDBUntouched = True`)
