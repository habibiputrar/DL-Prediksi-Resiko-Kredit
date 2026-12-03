# Prediksi Risiko Gagal Bayar Kredit

Tugas besar individu mata kuliah Praktikum Deep Learning, S1 Informatika, Universitas Andalas.

**Habibi Putra Rizqullah · 2411531001**

Proyek ini membandingkan Deep Neural Network (DNN) dengan regularisasi Dropout dan L2 sebagai model utama, DNN dasar, serta XGBoost untuk memprediksi risiko gagal bayar kredit.

Kode dan hasil eksperimen tersedia di [notebook Colab](https://colab.research.google.com/drive/10S3kzRdtH2OtzioiXXi-A7weGXGVU1Rn).

## Dataset

Folder [data](data/) berisi sampel 5.000 baris yang diambil dengan menjaga proporsi kelas, versi ZIP untuk pengumpulan, dan metadata sumber. Target prediksi adalah `loan_status`: 0 berarti tidak gagal bayar dan 1 berarti gagal bayar. Rincian berkas, distribusi kelas, dan penyiapan data dijelaskan dalam [README dataset](data/README.md).

Data berasal dari [Credit Risk Dataset](https://www.kaggle.com/datasets/laotse/credit-risk-dataset) oleh laotse di Kaggle. [Dokumentasi Intel](https://github.com/intel-samples/loan-default-risk-prediction#dataset) menyebutnya sebagai data pinjaman simulasi. Proyek ini digunakan untuk pembelajaran, bukan untuk menentukan kelayakan kredit nyata.
