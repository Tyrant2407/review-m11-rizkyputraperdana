# Review Paper & GitHub: ByteTrack (Multi-Object Tracking pada Video)

Repositori ini berisi ulasan (*review*) paper ilmiah dan implementasi GitHub untuk tugas Pertemuan 11 mengenai solusi AI pada data **video**, khususnya permasalahan *Multi-Object Tracking* (MOT).

---

## 1. Deskripsi Permasalahan

Dalam analisis video (seperti pemantauan lalu lintas, CCTV keamanan, atau analisis olahraga), kita tidak hanya perlu mendeteksi objek pada setiap *frame*, tetapi juga **melacak identitas setiap objek secara konsisten dari waktu ke waktu** (*Multi-Object Tracking* / MOT).

Permasalahan utama pada metode pelacakan konvensional adalah:
- **Objek yang saling menutupi (*occlusion*)** atau buram karena gerakan cepat (*motion blur*) sering menghasilkan skor kepercayaan (*confidence score*) deteksi yang rendah.
- Sebagian besar metode *tracking* membuang kotak deteksi (*bounding box*) yang skornya di bawah ambang batas (*threshold*) tertentu demi menghindari *false positive*. Akibatnya, objek yang sebenarnya ada menjadi hilang dari pelacakan (*missed detection*) dan ID objek terputus atau tertukar (*ID switch*).

**ByteTrack** hadir untuk menyelesaikan masalah ini dengan tetap memanfaatkan deteksi berskor rendah agar lintasan objek tidak terputus.

---

## 2. Ringkasan Metode ML/DL

ByteTrack menggunakan pendekatan **Tracking-by-Detection** yang memisahkan tahap deteksi objek dan tahap asosiasi lintasan (*data association*):

1. **Detektor Objek (YOLOX):** Menggunakan arsitektur *Deep Learning* berbasis CNN (YOLOX) untuk mendeteksi objek pada setiap *frame* video dan menghasilkan *bounding box* beserta *confidence score*.
2. **Algoritma Asosiasi BYTE:** Ini adalah kontribusi utama paper ini. Alih-alih membuang deteksi berskor rendah, BYTE membagi hasil deteksi menjadi dua kelompok (skor tinggi dan skor rendah) lalu mencocokkannya secara bertahap dengan lintasan (*tracklets*) yang sudah ada.
3. **Kalman Filter & Hungarian Algorithm:**
   - **Kalman Filter** digunakan untuk memprediksi posisi objek pada *frame* berikutnya berdasarkan pergerakan sebelumnya.
   - **IoU (*Intersection over Union*)** dan **Hungarian Algorithm** digunakan untuk mencocokkan prediksi posisi dengan hasil deteksi secara optimal.

---

## 3. Alur Proses (Pra-pemrosesan → Pemodelan → Evaluasi)

### a. Pra-pemrosesan (*Preprocessing*)
- Video dipecah menjadi urutan gambar (*frames*).
- Setiap *frame* diubah ukurannya (*resizing*) dan dinormalisasi agar sesuai dengan input model detektor (YOLOX).
- Pada tahap pelatihan detektor, dilakukan augmentasi data (seperti *Mosaic* dan *MixUp*) menggunakan dataset standar seperti MOT17, MOT20, CrowdHuman, dan Cityperson.

### b. Pemodelan (*Modeling & Tracking*)
1. **Deteksi:** Setiap *frame* dilewatkan ke YOLOX untuk menghasilkan seluruh *bounding box*.
2. **Pemisahan Skor:** Kotak deteksi dipisahkan menjadi **D_high** (skor tinggi) dan **D_low** (skor rendah).
3. **Prediksi:** Kalman Filter memprediksi lokasi baru untuk semua *tracklet* aktif.
4. **Asosiasi Tahap 1:** Mencocokkan **D_high** dengan *tracklet* aktif berdasarkan nilai IoU (atau kemiripan fitur Re-ID).
5. **Asosiasi Tahap 2:** Sisa *tracklet* yang belum cocok (biasanya karena objek tertutup/buram) dicocokkan dengan **D_low** menggunakan IoU. Deteksi skor rendah yang cocok akan menyelamatkan objek dari kehilangan jejak, sedangkan yang tidak cocok dianggap *background* dan dibuang.
6. **Inisialisasi & Penghapusan:** Deteksi **D_high** yang tidak cocok menjadi *tracklet* baru. *Tracklet* yang tidak terdeteksi selama beberapa *frame* berturut-turut akan dihapus.

### c. Evaluasi (*Evaluation*)
Performa model dievaluasi pada *benchmark* **MOT17** dan **MOT20** menggunakan metrik standar MOT:
- **MOTA (*Multiple Object Tracking Accuracy*):** Mengukur akurasi keseluruhan berdasarkan *false positive*, *false negative*, dan *ID switch*. (ByteTrack mencapai **80.3 MOTA** pada MOT17).
- **IDF1:** Mengukur konsistensi dalam mempertahankan ID objek yang sama sepanjang video. (Mencapai **77.3 IDF1** pada MOT17).
- **HOTA (*Higher Order Tracking Accuracy*):** Metrik komprehensif yang menyeimbangkan akurasi deteksi dan akurasi asosiasi. (Mencapai **63.1 HOTA**).
- **FPS (*Frames Per Second*):** Mengukur kecepatan inferensi secara *real-time* (mencapai **30 FPS** pada GPU V100).

---

## 4. Kelebihan dan Keterbatasan

### Kelebihan
- **Sangat efektif menangani *occlusion*:** Memanfaatkan deteksi skor rendah secara cerdas sehingga mengurangi *ID switch* dan objek yang hilang.
- **Cepat dan ringan (*Real-time*):** Tidak bergantung pada model *Re-Identification* (Re-ID) yang berat, cukup mengandalkan Kalman Filter dan IoU.
- **Fleksibel (*Plug-and-play*):** Algoritma asosiasi BYTE dapat dipasangkan dengan berbagai detektor objek lain (seperti YOLOv5, YOLOv8, atau Faster R-CNN).

### Keterbatasan
- **Bergantung pada kualitas detektor:** Jika detektor sama sekali gagal memprediksi objek (bahkan tidak muncul di skor rendah), BYTE tidak dapat melacaknya.
- **Rentan pada pergerakan kamera yang ekstrem:** Karena mengandalkan Kalman Filter (asumsi gerak linear) dan IoU, pergerakan kamera yang terlalu cepat atau guncangan parah dapat menurunkan akurasi pencocokan.
- **Tanpa fitur visual (Re-ID):** Jika objek menghilang terlalu lama lalu muncul kembali di posisi yang jauh, sistem cenderung memberinya ID baru.

---

## 5. Insight yang Diperoleh

1. **Data yang tampak "buruk" bisa tetap bernilai:** Dalam banyak sistem AI, kita sering membuang prediksi dengan *confidence* rendah. ByteTrack membuktikan bahwa dengan logika asosiasi yang tepat, informasi skor rendah justru menjadi kunci untuk meningkatkan akurasi secara signifikan.
2. **Sederhana namun berdampak besar:** Tidak semua peningkatan performa di *Deep Learning* harus dilakukan dengan memperbesar arsitektur jaringan saraf. Perbaikan pada tahap *post-processing* (asosiasi data) bisa memberikan lompatan performa besar tanpa mengorbankan kecepatan.
3. **Potensi untuk Mini Project:** Konsep ini sangat praktis diterapkan untuk proyek nyata, misalnya **sistem penghitung jumlah kendaraan otomatis** di jalan raya atau **pemantau kepadatan pengunjung** menggunakan video CCTV sederhana.

---

## 6. Uji Coba di Google Colab

Pengujian dilakukan di Google Colab dengan GPU T4 menggunakan repositori resmi ByteTrack / implementasi demo video.

<!-- Ganti bagian di bawah ini dengan screenshot hasil Colab Anda -->
![Hasil Uji Coba ByteTrack di Google Colab](link-atau-nama-file-screenshot.png)

**Catatan Uji Coba:**
- Lingkungan: Google Colab (Python 3.x, GPU T4).
- Hasil: *(Tuliskan di sini apakah berhasil melacak objek pada video demo, atau tuliskan pesan error beserta langkah perbaikan yang sudah Anda coba jika menemui kendala).*

---

## 7. Sumber Referensi

- **Judul Paper:** *ByteTrack: Multi-Object Tracking by Associating Every Detection Box*
- **Penulis:** Yifu Zhang, Peize Sun, Yi Jiang, Dongdong Yu, Fucheng Weng, Zehuan Yuan, Ping Luo, Wenyu Liu, Xinggang Wang (ECCV 2022)
- **Link Paper / arXiv:** [https://arxiv.org/abs/2110.06864](https://arxiv.org/abs/2110.06864)
- **DOI:** `10.1007/978-3-031-20047-2_1`
- **Repositori GitHub Acuan:** [https://github.com/ifzhang/ByteTrack](https://github.com/ifzhang/ByteTrack)
