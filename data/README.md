# Dataset Risiko Kredit

Dataset praktikum berisi sampel 5.000 baris dari [Credit Risk Dataset](https://www.kaggle.com/datasets/laotse/credit-risk-dataset) oleh laotse di Kaggle. [Dokumentasi Intel](https://github.com/intel-samples/loan-default-risk-prediction#dataset) menyebutnya sebagai data pinjaman simulasi. Satuan mata uang belum dapat dipastikan, sehingga nominal asli tetap digunakan.

## Berkas

| Berkas | Isi |
| --- | --- |
| [credit_risk_5000.csv](credit_risk_5000.csv) | Dataset praktikum, 5.000 baris dan 12 kolom |
| [credit_risk_5000.zip](credit_risk_5000.zip) | CSV dan dokumentasi untuk pengumpulan |
| [sumber_dataset.json](sumber_dataset.json) | Sumber, checksum untuk memeriksa keutuhan berkas, catatan pembersihan, dan jumlah kelas |

## Target

| loan_status | Arti | Jumlah | Proporsi |
| --- | --- | ---: | ---: |
| 0 | Tidak gagal bayar | 3.907 | 78,14% |
| 1 | Gagal bayar | 1.093 | 21,86% |

Sebelas fitur: `person_age`, `person_income`, `person_home_ownership`, `person_emp_length`, `loan_intent`, `loan_grade`, `loan_amnt`, `loan_int_rate`, `loan_percent_income`, `cb_person_default_on_file`, dan `cb_person_cred_hist_length`.

## Penyiapan

Dari 32.581 baris asli, 165 baris duplikat dihapus sehingga tersisa 32.416 baris. Lima nilai usia di luar 18–100 tahun dan dua nilai masa kerja yang melebihi usia ditandai sebagai nilai kosong. Batas usia ini digunakan untuk menandai nilai yang dianggap tidak wajar dalam eksperimen. Tidak ditemukan baris dengan seluruh fitur yang sama tetapi label berbeda.

Sebanyak 5.000 baris kemudian diambil dengan sampling stratified berdasarkan `loan_status`, yaitu pengambilan sampel yang menjaga proporsi kelas. Proses ini menggunakan `train_test_split` dengan `train_size=5000` dan `random_state=42` pada scikit-learn 1.6.1. Tidak ada baris dengan seluruh fitur yang sama dalam sampel.

CSV memuat sampel sebelum pembagian data dan preprocessing. Di notebook, sampel dibagi secara stratified menjadi data latih (3.500 baris), validasi (750 baris), dan uji (750 baris). Nilai kosong dibiarkan terlebih dahulu. Pengisiannya menggunakan median untuk fitur numerik dan nilai yang paling sering muncul untuk fitur kategorikal. Statistik pengisian dan standardisasi dihitung dari data latih saja, lalu diterapkan pada data validasi dan uji. Kategori diubah menjadi kolom indikator melalui one-hot encoding. `loan_status` digunakan sebagai target, bukan fitur.

Eksperimen mengasumsikan `loan_grade` dan `loan_int_rate` sudah tersedia saat prediksi. Jika keduanya belum tersedia pada tahap penyaringan awal, model perlu dievaluasi ulang tanpa kedua fitur tersebut.

Dataset digunakan untuk pembelajaran, bukan keputusan kredit nyata.
