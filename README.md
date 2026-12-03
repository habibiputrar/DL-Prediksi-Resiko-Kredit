# Prediksi Risiko Gagal Bayar Kredit

Tugas besar individu Praktikum Deep Learning  
Nama: Habibi Putra Rizqullah  
NIM: 2411531001  
Program studi: S1 Informatika, Universitas Andalas

Pada tugas ini, saya menggunakan Deep Neural Network (DNN) untuk memprediksi gagal bayar kredit. Model dengan Dropout dan L2 dibandingkan dengan DNN dasar dan XGBoost pada pembagian data yang sama.

Kode, proses pelatihan, dan hasil evaluasi dapat dilihat di [notebook Colab](https://colab.research.google.com/drive/10S3kzRdtH2OtzioiXXi-A7weGXGVU1Rn).

## Data

Data diambil dari [Credit Risk Dataset](https://www.kaggle.com/datasets/laotse/credit-risk-dataset) oleh laotse di Kaggle. Setelah dibersihkan, data diambil sebanyak 5.000 baris dengan mempertahankan proporsi kelas. Kolom `loan_status` menjadi target, dengan nilai 0 untuk tidak gagal bayar dan 1 untuk gagal bayar.

Folder [data](data/) memuat CSV, ZIP untuk pengumpulan, dan metadata sumber. Penjelasan pembersihan data serta distribusi kelas tersedia di [README dataset](data/README.md).

Menurut [dokumentasi Intel](https://github.com/intel-samples/loan-default-risk-prediction#dataset), dataset ini berisi data pinjaman simulasi. Hasil tugas ini digunakan untuk pembelajaran dan tidak digunakan untuk keputusan kredit nyata.
