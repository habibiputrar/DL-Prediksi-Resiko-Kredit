Berdasarkan data validasi, DNN yang terpilih adalah **DNN Dropout** dengan AP 0.8664.

Di data uji, menambahkan Dropout mengubah F1 sebesar -0.0047 dan AP sebesar +0.0072 dibanding DNN dasar. Perbandingan ini memakai arsitektur, pembagian data, dan pengaturan pelatihan yang sama; perbedaannya hanya penggunaan Dropout.

XGBoost mendapat F1 0.8219 dan AP 0.8878. Dua nilai ini lebih tinggi daripada kedua DNN.

Hanya 21.87% data uji yang termasuk kelas gagal bayar. Model yang selalu menebak kelas 0 saja sudah bisa mendapat accuracy 0.7813, padahal tidak ada satu pun kasus gagal bayar yang tertangkap. Makanya recall, F1, dan AP lebih penting untuk dilihat di sini.


**DNN Dasar.** Pelatihan berhenti setelah 25 epoch. Loss validasi paling rendah 0.2587, di epoch 17. Sesudah epoch itu loss latih terus turun, tapi loss validasi malah naik, tanda model mulai overfitting. Untuk evaluasi dipakai bobot dari epoch terbaik.

**DNN Dropout.** Pelatihan berhenti setelah 50 epoch. Loss validasi paling rendah 0.2347, di epoch 43. Sesudah epoch itu loss latih terus turun, tapi loss validasi malah naik, tanda model mulai overfitting. Untuk evaluasi dipakai bobot dari epoch terbaik.

**Kesalahan DNN Dasar.** Dari 164 kasus gagal bayar, 109 berhasil dikenali dan 55 terlewat. Selain itu ada 11 peminjam lancar yang diprediksi gagal bayar.

**Kesalahan DNN Dropout.** Dari 164 kasus gagal bayar, 111 berhasil dikenali dan 53 terlewat. Selain itu ada 16 peminjam lancar yang diprediksi gagal bayar.

**Kesalahan XGBoost.** Dari 164 kasus gagal bayar, 120 berhasil dikenali dan 44 terlewat. Selain itu ada 8 peminjam lancar yang diprediksi gagal bayar.

Semua angka di atas memakai threshold 0,5 dan satu kali pembagian data. Kalau threshold mau diubah, sebaiknya dicoba dulu di data validasi sambil menimbang mana yang lebih merugikan: kasus gagal bayar yang lolos atau peminjam lancar yang salah ditandai.