# EduBalance Surabaya

**Judul:** Sistem Analisis, Pemetaan Ketimpangan, dan Prediksi Rasio Murid-Guru Antar Kecamatan di Kota Surabaya Menggunakan Machine Learning.

## Gambaran proyek
EduBalance Surabaya merupakan proyek capstone Data Science untuk menganalisis indikator pendidikan tingkat kecamatan dan jenjang pendidikan (SD, SMP, MI, dan MTs) di Kota Surabaya. Ruang lingkup awal meliputi:
1. Analisis deskriptif dan tren jumlah sekolah, murid, serta guru.
2. Pengelompokan kecamatan berdasarkan karakteristik indikator pendidikan.
3. Eksperimen prediksi rasio murid-guru pada periode berikutnya.
4. Penyajian hasil melalui aplikasi Streamlit.

## Dataset
- Sumber: Satu Data Surabaya / Dinas Pendidikan Kota Surabaya.
- Halaman dataset: https://ckan.surabaya.go.id/id/dataset/sekolah-murid-guru-dan-rasio-murid-guru-menurut-jenjang-pendidikan-per-kecamatan-2025
- File awal berada di `data/raw/`.
- Data mencakup 31 kecamatan berdasarkan kode dan 57 periode bulanan (Januari 2022–Oktober 2026).

## Temuan audit awal
Audit awal pada file yang diberikan menemukan:
- 1,767 baris dan 25 kolom setelah dibaca dengan `sep=';'`.
- 251 nilai kosong total; 251 di antaranya pada kolom rasio.
- Tidak ditemukan duplikat baris identik atau duplikat berdasarkan kode kecamatan-tahun-bulan.
- Terdapat dua penulisan nama Asemrowo untuk kode kecamatan yang sama.
- 31 baris mengandung nilai jumlah murid non-integer, seluruhnya pada Juni 2022; kemungkinan titik digunakan sebagai pemisah ribuan.
- 629 nilai rasio lebih besar dari 100, seluruhnya pada 2022.
- Juli 2024 tidak tersedia.

**Penting:** temuan tersebut harus ditangani sebelum modeling. Jangan mengubah data mentah atau mengasumsikan nilai yang salah tanpa verifikasi. Detail ada di `reports/dataset_audit.md`.

## Struktur repository
```text
edubalance-surabaya/
├── app/                 # aplikasi Streamlit (dikembangkan pada tahap aplikasi)
├── data/
│   ├── raw/             # dataset asli, tidak diubah
│   └── processed/       # hasil cleaning dan feature engineering
├── docs/                # dokumentasi tambahan
├── models/              # model hasil training
├── notebooks/
│   └── 01_dataset_audit.ipynb
├── reports/
│   ├── dataset_audit.md
│   ├── column_profile.csv
│   ├── period_coverage.csv
│   ├── quality_issues.csv
│   └── june_2022_student_count_review.csv
├── src/
│   └── audit_dataset.py
├── .gitignore
└── requirements.txt
```

## Menjalankan audit
Disarankan menggunakan Python 3.10 atau lebih baru.

```bash
python -m venv .venv
```

Aktifkan environment:
- Windows PowerShell: `.venv\\Scripts\\Activate.ps1`
- macOS/Linux: `source .venv/bin/activate`

Install library:
```bash
pip install -r requirements.txt
```

Jalankan audit dari folder utama repository:
```bash
python src/audit_dataset.py
```

Atau tentukan file input dan folder output:
```bash
python src/audit_dataset.py --input data/raw/nama_file.csv --output reports
```

Buka notebook:
```bash
jupyter notebook notebooks/01_dataset_audit.ipynb
```

## Aturan pengelolaan data
- Simpan dataset asli di `data/raw/` dan jangan menimpanya.
- Simpan hasil cleaning di `data/processed/`.
- Dokumentasikan setiap perubahan data.
- Jangan memasukkan data pribadi atau rahasia ke repository.
- Sebelum repository dipublikasikan, pastikan ketentuan lisensi dataset mengizinkan redistribusi file mentah.

## Tim
- Shidqi
- Christine
- Arya
- Gita
- Nia

## Status
Tahap awal: repository, dokumentasi dataset, dan audit kualitas data. Modeling dan aplikasi akan dikembangkan setelah isu kualitas data diselesaikan.
