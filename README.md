# Review Paper dan GitHub: Pelacakan Banyak Objek pada Video dengan ByteTrack

**Nama:** [Isi Nama Anda]  
**NPM:** [Isi NPM Anda]  
**Mata kuliah:** Implementasi AI – Pertemuan 11

---

## 1. Permasalahan

Dalam analisis video seperti pemantauan lalu lintas, CCTV keamanan, atau analisis olahraga, sistem tidak cukup hanya mendeteksi objek pada satu *frame*, tetapi juga harus melacak identitas setiap objek secara konsisten dari waktu ke waktu (*Multi-Object Tracking* / MOT). Masalah utama pada metode pelacakan sebelumnya adalah objek yang saling menutupi (*occlusion*) atau buram karena gerakan cepat sering mendapat skor kepercayaan (*confidence score*) rendah. Karena metode lama membuang deteksi berskor rendah untuk menghindari *false positive*, objek yang sebenarnya ada justru hilang dari pelacakan dan ID objek menjadi terputus atau tertukar (*ID switch*).

**Jenis data:** video

## 2. Referensi

| | |
|---|---|
| **Judul paper** | ByteTrack: Multi-Object Tracking by Associating Every Detection Box |
| **Penulis & tahun** | Yifu Zhang, Peize Sun, Yi Jiang, Dongdong Yu, Fucheng Weng, Zehuan Yuan, Ping Luo, Wenyu Liu, Xinggang Wang (2022) |
| **Jurnal / konferensi** | European Conference on Computer Vision (ECCV) 2022, LNCS Vol. 13682 |
| **DOI / link paper** | https://doi.org/10.1007/978-3-031-20047-2_1 (arXiv: https://arxiv.org/abs/2110.06864) |
| **Repositori GitHub** | https://github.com/ifzhang/ByteTrack |

## 3. Metode

Paper ini memakai pendekatan **Deep Learning** dengan paradigma *Tracking-by-Detection*. Untuk mendeteksi objek pada setiap *frame*, sistem menggunakan detektor berbasis CNN yaitu **YOLOX**. Inovasi utamanya terletak pada metode asosiasi data bernama **BYTE**, yang membagi hasil deteksi menjadi skor tinggi dan skor rendah. Posisi objek pada *frame* berikutnya diprediksi menggunakan **Kalman Filter**, lalu dicocokkan dengan hasil deteksi menggunakan nilai *Intersection over Union* (IoU) dan *Hungarian Algorithm* tanpa perlu model *Re-Identification* (Re-ID) yang berat.

## 4. Alur Proses

1. **Data:** menggunakan dataset *benchmark* pelacakan video seperti MOT17, MOT20, CrowdHuman, dan Cityperson yang berisi ribuan *frame* video pejalan kaki dan kerumunan.
2. **Pra-pemrosesan:** video dipecah menjadi urutan *frame*, diubah ukurannya (*resizing*), dan dinormalisasi. Pada tahap latih detektor, diterapkan augmentasi data seperti *Mosaic* dan *MixUp*.
3. **Pemodelan:** setiap *frame* masuk ke YOLOX untuk menghasilkan *bounding box*, lalu dipisahkan menjadi deteksi skor tinggi dan skor rendah. Tahap pertama mencocokkan deteksi skor tinggi dengan lintasan (*tracklet*) aktif. Tahap kedua mencocokkan sisa lintasan yang belum ketemu (biasanya karena objek tertutup) dengan deteksi skor rendah agar jejaknya tidak terputus.
4. **Evaluasi:** model diuji pada *benchmark* MOT17 dan mencapai **80,3 MOTA**, **77,3 IDF1**, dan **63,1 HOTA** dengan kecepatan *real-time* **30 FPS**.

## 5. Kelebihan

- Sangat efektif menangani objek yang saling menutupi (*occlusion*) karena tetap memanfaatkan deteksi berskor rendah secara cerdas.
- Berjalan cepat secara *real-time* (30 FPS) karena cukup mengandalkan Kalman Filter dan IoU tanpa fitur visual Re-ID yang berat.
- Bersifat fleksibel (*plug-and-play*), sehingga algoritma asosiasi BYTE bisa dipasangkan dengan detektor objek lain seperti YOLOv5 atau YOLOv8.

## 6. Keterbatasan

- Sangat bergantung pada kualitas detektor; jika objek sama sekali gagal terdeteksi oleh YOLOX (bahkan di skor rendah), objek tidak bisa dilacak.
- Akurasi dapat menurun pada video dengan pergerakan kamera yang terlalu cepat atau berguncang karena Kalman Filter mengasumsikan pergerakan linear.
- Karena tidak memakai fitur visual (Re-ID), objek yang menghilang terlalu lama lalu muncul lagi di posisi yang jauh cenderung dianggap sebagai ID baru.

## 7. Insight

Tidak semua prediksi AI yang memiliki skor kepercayaan rendah harus langsung dibuang. Dengan logika asosiasi yang tepat di tahap *post-processing*, data berskor rendah justru bisa menyelamatkan akurasi sistem secara signifikan tanpa harus memperbesar ukuran model *Deep Learning*. Untuk *mini project*, metode ini sangat cocok dikembangkan menjadi sistem penghitung jumlah kendaraan atau pemantau kepadatan pengunjung dari rekaman video CCTV.

## 8. Uji Coba di Google Colab

**Notebook yang dicoba:** `tutorials/bytetrack.ipynb` dari repositori resmi ByteTrack (`https://colab.research.google.com/github/ifzhang/ByteTrack/blob/main/tutorials/bytetrack.ipynb`).

*(Seret/drag-and-drop file screenshot hasil Colab Anda ke sini saat mengedit README di GitHub, tunggu sampai muncul format `![image](https://...)`, lalu hapus kalimat ini.)*

Catatan uji coba:
> *(Tulis singkat hasil uji coba Anda di sini. Jika muncul error saat instalasi atau eksekusi, tuliskan pesan error-nya dan langkah perbaikan yang sudah Anda coba.)*

## 9. Sumber
1. Zhang, Y., Sun, P., Jiang, Y., Yu, D., Weng, F., Yuan, Z., Luo, P., Liu, W., & Wang, X. (2022). ByteTrack: Multi-Object Tracking by Associating Every Detection Box. *European Conference on Computer Vision (ECCV) 2022*, 1–21. https://doi.org/10.1007/978-3-031-20047-2_1
2. Repositori GitHub ByteTrack: https://github.com/ifzhang/ByteTrack

1. Zhang, Y., Sun, P., Jiang, Y., Yu, D., Weng, F., Yuan, Z., Luo, P., Liu, W., & Wang, X. (2022). ByteTrack: Multi-Object Tracking by Associating Every Detection Box. *European Conference on Computer Vision (ECCV) 2022*, 1–21. https://doi.org/10.1007/978-3-031-20047-2_1
2. Repositori GitHub ByteTrack: https://github.com/ifzhang/ByteTrack
