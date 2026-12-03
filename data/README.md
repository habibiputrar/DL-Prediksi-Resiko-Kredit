# Dataset Risiko Kredit

Sampel 5.000 baris dari [Credit Risk Dataset](https://www.kaggle.com/datasets/laotse/credit-risk-dataset) oleh laotse di Kaggle. [Dokumentasi Intel](https://github.com/intel-samples/loan-default-risk-prediction#dataset) menyebut data ini sebagai pinjaman simulasi. Mata uang belum dipastikan. Nominal asli tetap digunakan.

## Berkas

| Berkas | Isi |
| --- | --- |
| [credit_risk_5000.csv](credit_risk_5000.csv) | Dataset praktikum, 5.000 baris dan 12 kolom |
| [credit_risk_5000.zip](credit_risk_5000.zip) | CSV dan dokumentasi untuk pengumpulan |
| [sumber_dataset.json](sumber_dataset.json) | Sumber, checksum, aturan pembersihan, dan jumlah kelas |

## Target

| loan_status | Arti | Jumlah | Proporsi |
| --- | --- | ---: | ---: |
| 0 | Tidak gagal bayar | 3.907 | 78,14% |
| 1 | Gagal bayar | 1.093 | 21,86% |

Sebelas fitur: `person_age`, `person_income`, `person_home_ownership`, `person_emp_length`, `loan_intent`, `loan_grade`, `loan_amnt`, `loan_int_rate`, `loan_percent_income`, `cb_person_default_on_file`, dan `cb_person_cred_hist_length`.

## Penyiapan

Dari 32.581 baris asli, 165 duplikat identik dihapus sehingga tersisa 32.416 baris. Lima nilai usia di luar 18–100 tahun dan dua nilai masa kerja yang melebihi usia ditandai sebagai nilai kosong. Batas usia menandai nilai tidak wajar dalam eksperimen, bukan syarat kredit. Tidak ditemukan baris dengan fitur identik tetapi target berbeda.

Sampel diambil secara stratified berdasarkan `loan_status` untuk menjaga proporsi kelas, menggunakan `train_test_split`, `train_size=5000`, dan `random_state=42` (scikit-learn 1.6.1). Tidak ada baris dengan fitur identik.

CSV memuat sampel sebelum dibagi secara stratified di notebook: train 3.500, validation 750, dan test 750 baris. Encoding dan standardisasi belum diterapkan. Nilai kosong dibiarkan terlebih dahulu, lalu diisi di notebook menggunakan statistik dari data latih saja. `loan_status` tidak dimasukkan sebagai fitur. `loan_grade` dan `loan_int_rate` diasumsikan tersedia saat prediksi.

Dataset digunakan untuk pembelajaran, bukan keputusan kredit nyata.
