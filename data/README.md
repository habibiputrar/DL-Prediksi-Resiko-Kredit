# Dataset Risiko Kredit

Sampel 5.000 baris dari [Credit Risk Dataset](https://www.kaggle.com/datasets/laotse/credit-risk-dataset) oleh laotse di Kaggle. [Dokumentasi Intel](https://github.com/intel-samples/loan-default-risk-prediction#dataset) menyebut data ini sebagai pinjaman simulasi. Mata uang tidak dipastikan; nominal asli dipertahankan.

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

Data asli berisi 32.581 baris. Sebanyak 165 baris duplikat identik dihapus, menyisakan 32.416 baris. Lima nilai usia di luar 18–100 tahun dan dua nilai masa kerja yang melebihi usia ditandai missing. Batas usia merupakan aturan plausibilitas eksperimen, bukan ketentuan pemberian kredit. Tidak ditemukan konflik target pada fitur identik.

Sampel diambil secara stratified berdasarkan `loan_status` menggunakan `train_test_split`, `train_size=5000`, dan `random_state=42` (scikit-learn 1.6.1). Tidak ada baris fitur duplikat dalam sampel. Data belum diimputasi, di-encode, atau distandardisasi. Missing values tetap disimpan agar imputasi bisa dilatih hanya dari train.

Pembagian pada notebook: train 3.500, validation 750, dan test 750 baris secara stratified. CSV ini memuat seluruh sampel sebelum pembagian. `loan_status` tidak boleh dimasukkan sebagai fitur. Penggunaan `loan_grade` dan `loan_int_rate` mengasumsikan keduanya sudah tersedia saat prediksi.

Dataset digunakan untuk pembelajaran, bukan keputusan kredit nyata.
