# Prediksi Risiko Gagal Bayar Kredit

Tugas besar individu Praktikum Deep Learning.

**Nama:** Habibi Putra Rizqullah

**NIM:** 2411531001

## Percobaan

Pada tugas ini, saya menggunakan Deep Neural Network (DNN) untuk memprediksi gagal bayar kredit. Model dengan Dropout dibandingkan dengan DNN dasar dan XGBoost pada pembagian data yang sama.

Kode, proses pelatihan, dan hasil evaluasi dapat dilihat di [notebook Colab](https://colab.research.google.com/drive/1atWk2tiWNaKPf4ssesgPLGNsLkLpLoCD).

## Data

Data diambil dari [Credit Risk Dataset](https://www.kaggle.com/datasets/laotse/credit-risk-dataset) oleh laotse di Kaggle. Setelah dibersihkan, data diambil sebanyak 5.000 baris dengan mempertahankan proporsi kelas.

Kolom `loan_status` menjadi target, dengan nilai 0 untuk tidak gagal bayar dan 1 untuk gagal bayar.

Folder [data](data/) memuat CSV, ZIP untuk pengumpulan, dan metadata sumber. Penjelasan pembersihan data serta distribusi kelas tersedia di [README dataset](data/README.md).

## Hasil eksperimen

Folder [hasil](hasil/) berisi evaluasi, prediksi, pembahasan, grafik, riwayat pelatihan, dan metadata eksperimen. Model tersimpan di [models](models/), sedangkan pembagian data tersedia di [data/splits](data/splits/).

Pada data uji, DNN Dropout memperoleh F1 0,7629 dan AP 0,8394. DNN dasar memperoleh F1 0,7676 dan AP 0,8322, sedangkan XGBoost memperoleh F1 0,8219 dan AP 0,8878.

Dependensi untuk menjalankan notebook tercantum di [requirements.txt](requirements.txt).

## Catatan

Menurut [dokumentasi Intel](https://github.com/intel-samples/loan-default-risk-prediction#dataset), dataset ini berisi data pinjaman simulasi. Hasil tugas ini digunakan untuk pembelajaran dan tidak digunakan untuk keputusan kredit nyata.
