# SIMUTEH
## Sistem Pemeriksaan Mutu Daun Teh Berbasis Citra
### Computer Vision – Digital Image Processing

SIMUTEH merupakan proyek praktikum **Computer Vision** yang berfokus pada pengolahan dan analisis citra daun teh. Proyek ini mengembangkan rangkaian pengolahan citra mulai dari analisis warna, histogram, penapisan, praproses, deteksi tepi, segmentasi, ekstraksi fitur, transformasi geometri, hingga klasifikasi mutu daun menggunakan fitur rekayasa dan *deep learning*.

Proyek dikembangkan menggunakan Python dan OpenCV, dengan notebook yang dijalankan melalui Google Colab. Dataset yang digunakan dalam eksperimen adalah dataset sintetis. Oleh karena itu, hasil pengujian bersifat ilustratif dan belum dapat dianggap sebagai validasi kinerja pada kondisi perkebunan atau proses sortir nyata.

---

## 1. Tujuan Proyek

1. Menganalisis karakteristik warna dan histogram citra daun teh.
2. Menerapkan konvolusi, penapisan, pengurangan derau, dan peningkatan kualitas citra.
3. Menyusun serta mengevaluasi rangkaian praproses citra.
4. Menerapkan deteksi tepi dan operasi morfologi.
5. Melakukan segmentasi daun dan bercak serta mengevaluasi hasilnya.
6. Mengekstraksi fitur bentuk, warna, tekstur, dan titik kunci.
7. Menerapkan transformasi geometri, normalisasi orientasi, dan pencocokan citra.
8. Membangun model klasifikasi menggunakan fitur rekayasa, KNN, SVM, CNN, dan transfer learning.
9. Membandingkan pendekatan klasifikasi berdasarkan kinerja, kebutuhan data, dan sumber daya komputasi.
10. Mendokumentasikan hasil eksperimen dan keterbatasan sistem.

## 2. Teknologi dan Lingkungan

| Komponen | Versi / Lingkungan |
|---|---|
| Python | 3.13.18 |
| OpenCV | 5.0.0 |
| NumPy | 2.1.3 |
| Matplotlib | 3.10.0 |
| scikit-image | 0.25.2 |
| Pandas | 2.2.3 |
| Pillow | 11.3.0 |
| TensorFlow | 2.21.0 (P12) |
| Keras | 3.15.1 (P12) |
| Platform | Google Colab |

Versi pustaka dapat berbeda jika notebook dijalankan pada lingkungan yang diperbarui. Untuk reproduksi hasil, gunakan versi dan konfigurasi yang dicatat pada notebook masing-masing.

## 3. Dataset

### 3.1 Dataset Dasar

Dataset sintetis dasar terdiri dari 60 citra daun teh dengan tiga kelas:

| Kelas | Jumlah |
|---|---:|
| Sehat | 20 |
| Bercak ringan | 20 |
| Bercak berat | 20 |
| **Total** | **60** |

Setiap kelas mencakup lima kondisi pencahayaan: normal, gelap, terang, kontras rendah, dan bayangan. Setiap kondisi diwakili oleh empat citra.

Pembangkitan dataset menggunakan konfigurasi:

```python
SEED = 1035
```

### 3.2 Dataset Tahap Klasifikasi

Pada praktikum P11 dan P12, notebook membangkitkan dataset tahap kedua sebanyak 300 citra sintetis menggunakan konfigurasi SEED yang sama untuk menjaga pembagian data tetap konsisten. Data dibagi secara berstrata menjadi:

| Bagian | Jumlah Citra | Proporsi |
|---|---:|---:|
| Latih | 180 | 60% |
| Validasi | 60 | 20% |
| Uji | 60 | 20% |
| **Total** | **300** | **100%** |

Pembagian data terdiri dari tiga kelas dengan jumlah yang seimbang. P11 menggunakan matriks fitur dari 300 citra tahap kedua dan 60 citra dasar sebagai pembanding. P12 menggunakan citra berukuran 128 × 128 piksel untuk pelatihan CNN dan transfer learning.

### 3.3 Pemanfaatan Artificial Intelligence (AI)

Dalam proses pengembangan proyek SIMUTEH, Artificial Intelligence (AI) dimanfaatkan sebagai alat bantu untuk mendukung pembelajaran, pengembangan program, pemecahan masalah, analisis eksperimen, dan penyusunan dokumentasi.

Platform AI yang digunakan meliputi:

| Platform AI | Pemanfaatan |
|---|---|
| ChatGPT | Membantu memahami konsep Computer Vision dan Digital Image Processing, menyusun algoritma, mengembangkan dan memperbaiki kode Python, melakukan debugging, serta menganalisis hasil eksperimen. |
| DeepSeek | Membantu menganalisis kode program, mencari solusi kesalahan (*debugging*), memberikan alternatif implementasi algoritma, dan memahami proses pengolahan citra. |
| Google Gemini | Membantu memahami konsep teknis, mengevaluasi pendekatan pengolahan citra, memberikan alternatif solusi pemrograman, serta mendukung analisis hasil eksperimen. |

Penggunaan AI dalam proyek ini mencakup beberapa kegiatan:
1. Membantu memahami teori dan konsep pengolahan citra digital.
2. Mendukung pengembangan algoritma menggunakan Python dan OpenCV.
3. Membantu menemukan dan memperbaiki kesalahan pada kode program.
4. Memberikan referensi alternatif pendekatan pengolahan dan analisis citra.
5. Membantu memahami hasil evaluasi dan perbandingan model klasifikasi.
6. Mendukung penyusunan dokumentasi dan laporan praktikum.

**Catatan Penggunaan AI:** AI digunakan sebagai alat bantu selama proses pengembangan proyek, bukan sebagai pengganti implementasi dan pengujian. Setiap kode, rekomendasi, dan penjelasan yang dihasilkan AI diperiksa serta disesuaikan dengan kebutuhan praktikum. Seluruh eksperimen tetap dijalankan dan dievaluasi menggunakan notebook Google Colab.

**Catatan Dataset:** Dataset yang digunakan dalam praktikum ini bersifat sintetis. Oleh karena itu, hasil pengujian dan kinerja model belum dapat dianggap mewakili kondisi daun teh nyata di perkebunan maupun proses penyortiran industri.

## 4. Struktur Repository

Berikut struktur repository berdasarkan file yang saat ini tersedia pada branch `main`:

```text
simuteh-2330511035/
├── data/
│   └── sintetis/
│       ├── bersih/                 # 60 citra daun bersih
│       ├── citra/                  # 60 citra daun
│       ├── mask_bercak/            # Mask acuan bercak
│       ├── mask_daun/              # Mask acuan daun
│       └── label.csv
│
├── hasil/
│   ├── b1_bgr_rgb.png
│   ├── b1_pipeline.png
│   ├── b2_kb_kanal.csv
│   ├── b3_*.png / *.csv
│   ├── b4_*.png / *.csv
│   ├── b5_*.png / *.csv
│   ├── diagram_rangkaian_praproses.png
│   ├── p5_*.png / *.csv
│   ├── p6_*.png / *.csv
│   ├── p7_*.png / *.csv
│   ├── p9_*.png / *.csv
│   ├── p10_*.png / *.csv
│   ├── p11_*.png / *.csv
│   ├── p12_*.png / *.csv
│   ├── model_svm_p11.joblib
│   ├── model_tl_p12.keras
│   ├── param_bercak.json
│   ├── param_geometri.json
│   ├── param_klasifikasi.json
│   ├── param_praproses.json
│   ├── param_segmentasi.json
│   ├── param_segmentasi_p9.json
│   ├── pembagian_data.csv
│   ├── pedoman_anotasi.md
│   └── skala_fitur.json
│
├── notebook/
│   ├── B1_lingkungan.ipynb
│   ├── B2_citra_warna.ipynb
│   ├── B3_histogram.ipynb
│   ├── B4_penapisan.ipynb
│   ├── B5_praproses.ipynb
│   ├── P5_tepi.ipynb
│   ├── P6_morfologi.ipynb
│   ├── Praktikum_P7_Segmentasi_SIMUTEH.ipynb
│   ├── Praktikum_P9_Fitur_SIMUTEH_.ipynb
│   ├── Praktikum_P10_Geometri_SIMUTEH_.ipynb
│   ├── Praktikum_P11_Klasifikasi_SIMUTEH.ipynb
│   └── Praktikum_P12_CNN_SIMUTEH.ipynb
│
├── src/
│   ├── _buat_tahap2.py
│   ├── bercak.py
│   ├── buat_dataset_sintetis.py
│   ├── fitur.py
│   ├── geometri.py
│   ├── klasifikasi.py
│   ├── praproses.py
│   ├── praproses_acuan.py
│   ├── segmentasi.py
│   ├── simulasi.py
│   ├── utils_cv.py
│   ├── utils_segmentasi.py
│   └── utils_tepi.py
│
├── laporan/
│   ├── logbook.csv
│   └── p7_progress_report.md
│
├── .gitignore
├── requirements.txt
└── README.md
```

**Keterangan folder:**

- `data/sintetis/`: menyimpan citra daun teh, citra bersih, mask daun, mask bercak, dan label dataset.
- `hasil/`: menyimpan keluaran praktikum berupa grafik, tabel evaluasi, parameter eksperimen, serta model klasifikasi.
- `notebook/`: menyimpan notebook praktikum B1–B5 dan P5–P7 serta P9–P12.
- `src/`: menyimpan modul Python untuk pembuatan dataset, praproses, deteksi tepi, segmentasi, ekstraksi fitur, geometri, simulasi, dan klasifikasi.
- `laporan/`: menyimpan logbook dan laporan kemajuan praktikum.
- `requirements.txt`: daftar pustaka Python yang diperlukan untuk menjalankan proyek.

**Catatan struktur:** berdasarkan isi branch `main` saat pemeriksaan, belum terdapat notebook P8. Karena itu, README mencantumkan tahapan yang memang tersedia di repository dan tidak menambahkan nama notebook P8.

## 5. Tahapan Praktikum

| Notebook | Tahapan | Kegiatan utama |
|---|---|---|
| B1 | Lingkungan | Persiapan lingkungan dan dataset |
| B2 | Citra warna | Analisis kanal warna, sampling, dan kuantisasi |
| B3 | Histogram | Analisis histogram dan perbaikan citra |
| B4 | Penapisan | Konvolusi dan pengurangan derau |
| B5 | Praproses | Integrasi dan evaluasi rangkaian praproses |
| P5 | Deteksi tepi | Gradien, Sobel, Prewitt, LoG, Canny, dan evaluasi |
| P6 | Morfologi | Erosi, dilasi, opening, closing, komponen terhubung, dan pengukuran bercak |
| P7 | Segmentasi | Ambang global, Otsu, adaptif, K-means, region growing, watershed, evaluasi IoU/Dice, dan integrasi `segmentasi.py` |
| P9 | Ekstraksi fitur | Fitur bentuk, warna, GLCM, LBP, HOG, ORB/SIFT, Fisher, dan standardisasi |
| P10 | Geometri dan pencocokan citra | Transformasi geometri, interpolasi, homografi, normalisasi orientasi, ORB/SIFT, RANSAC, dan panorama |
| P11 | Klasifikasi fitur rekayasa | Matriks fitur, pencegahan kebocoran data, KNN, SVM, validasi silang, dan evaluasi |
| P12 | CNN dan transfer learning | CNN dari awal, augmentasi, MobileNetV2, fine-tuning, peta oklusi, dan pemilihan pendekatan |

## 6. Parameter Praproses

Parameter praproses dicatat dalam `hasil/param_praproses.json`. Konfigurasi yang tercatat pada progress report P7 adalah:

| Parameter | Nilai |
|---|---|
| Lebar citra | 640 piksel |
| Gamma | Otomatis |
| CLAHE clip limit | 1.0 |
| CLAHE tile | 4 × 4 |
| CLAHE otomatis | Aktif |
| Batas tidak merata | 0.65 |
| Penapis | Median |
| Kernel | 3 × 3 |
| Sigma | 1.0 |
| Penajaman | 0.0 (tidak diterapkan) |

Urutan praproses dan parameter aktual dibaca dari file konfigurasi agar hasil antarpraktikum menggunakan acuan yang konsisten. Kanal dan parameter khusus dapat berbeda sesuai eksperimen pada notebook terkait.

## 7. Ringkasan Hasil Pengujian

### 7.1 Deteksi tepi – P5

Praktikum P5 membandingkan operator Sobel, Prewitt, Laplacian of Gaussian (LoG), dan Canny pada kanal Gray dan kanal R, baik pada citra mentah maupun citra hasil praproses.

Kombinasi citra mentah, kanal R, dan operator Canny menghasilkan rata-rata F1-Score tertinggi sebesar **0.973** pada pengujian yang dicatat.

| Sumber | Kanal | Metode | Precision | Recall | F1-Score |
|---|---|---|---:|---:|---:|
| Mentah | R | Canny | 0.982 | 0.968 | 0.973 |
| Mentah | R | LoG | 0.883 | 0.997 | 0.928 |
| Mentah | Gray | Prewitt | 0.812 | 0.961 | 0.872 |
| Praproses | R | Canny | 0.956 | 0.988 | 0.970 |
| Praproses | R | LoG | 0.792 | 0.997 | 0.869 |

### 7.2 Morfologi dan analisis bercak – P6

P6 menerapkan erosi, dilasi, opening, closing, dan analisis komponen terhubung untuk memperbaiki mask serta mengukur karakteristik bercak. Karakteristik yang dihitung meliputi luas, keliling, kebulatan, rasio aspek, dan titik pusat komponen.

Hasil integrasi awal P6 masih menunjukkan kesalahan dalam deteksi jumlah dan luas bercak. Tahap berikutnya mengembangkan proses segmentasi pada P7.

### 7.3 Segmentasi – P7

P7 membandingkan metode segmentasi, menyusun modul `segmentasi.py`, dan mengevaluasi rangkaian P6 dan P7 pada 60 citra sintetis. Hasil ringkasan perbandingan adalah:

| Metrik | P6 | P7 |
|---|---:|---:|
| Kelas benar | 0.983 | 0.983 |
| Galat persentase bercak | 0.271 | 0.227 |
| Galat jumlah bercak | 1.133 | 1.000 |
| IoU daun | 0.981 | 0.994 |
| IoU bercak | 0.766 | 0.791 |

IoU bercak dihitung pada 40 citra yang memiliki bercak. Pada pengujian parameter segmentasi, parameter `jarak_min = 5` dan `se_tutup_daun = 21` menghasilkan rata-rata IoU 0.814 pada 30 citra bernomor ganjil dan 0.788 pada 30 citra bernomor genap.

Hasil tersebut memperlihatkan peningkatan beberapa metrik pada rangkaian P7 dibandingkan P6, meskipun kesalahan deteksi bercak masih ditemukan.

### 7.4 Ekstraksi fitur – P9

P9 mengekstraksi fitur bentuk, warna, dan tekstur serta mempelajari titik kunci. Modul `fitur.ekstrak_fitur` menghasilkan matriks **60 citra × 54 fitur** pada dataset dasar.

Fitur yang dipelajari meliputi:

- Bentuk: luas, keliling, kebulatan, rasio aspek, dan momen Hu.
- Warna: statistik kanal HSV dan histogram warna.
- Tekstur: GLCM, LBP, dan HOG.
- Titik kunci: ORB dan SIFT.
- Seleksi dan skala fitur: rasio Fisher dan standardisasi.

Pada tugas pemilihan fitur, kriteria yang digunakan adalah `F_kelas >= 1` dan `F_kelas/F_kondisi >= 5` (atau `F_kondisi = 0`). Fitur terpilih yang tercatat meliputi `rerata_luas_bercak`, `hue02`, `jumlah_bercak`, `persen_bercak`, `persen_kuning`, `hue01`, dan `simpang_R`. Daftar skala disimpan pada `hasil/skala_fitur.json`.

### 7.5 Geometri dan pencocokan citra – P10

P10 menerapkan transformasi geometri, interpolasi, pelurusan perspektif dengan homografi, normalisasi orientasi daun, pencocokan titik kunci, dan RANSAC.

Pada pengujian pencocokan 60 citra, ringkasan hasil ORB dan SIFT adalah:

| Detektor | Proporsi penjajaran berhasil | Galat median (piksel) | Inlier median | Waktu (ms) |
|---|---:|---:|---:|---:|
| ORB | 0.72 | 1.08 | 30.5 | 11.75 |
| SIFT | 0.83 | 0.41 | 33.0 | 110.69 |

Dengan pola acuan pada nampan, proporsi keberhasilan yang tercatat meningkat menjadi 0.95 untuk ORB dan 1.00 untuk SIFT. Hasil ini berasal dari simulasi dataset praktikum, bukan pengujian lapangan.

P10 juga menghasilkan panorama dari tiga bidikan dengan status Stitcher berhasil dan tiga daun terdeteksi pada panorama.

### 7.6 Klasifikasi fitur rekayasa – P11

P11 membandingkan KNN dan SVM menggunakan fitur hasil ekstraksi. Proses menggunakan validasi silang, standardisasi di dalam pipeline, dan evaluasi pada data uji yang dipisahkan.

Pada notebook P11, model SVM dengan parameter terbaik yang dicatat memperoleh F1 makro validasi silang sebesar 0.983 dan F1 makro uji tahap kedua sebesar 1.000. Hasil pada 60 citra dasar yang belum pernah dilihat juga dicatat sebagai F1 makro 0.983. Skor tinggi tersebut perlu dibaca sesuai karakteristik dataset sintetis dan tidak dapat langsung dianggap sebagai kinerja pada data nyata.

### 7.7 CNN dan transfer learning – P12

P12 membandingkan CNN dari awal, CNN dengan augmentasi, transfer learning MobileNetV2, serta SVM fitur rekayasa P11. Semua pendekatan dievaluasi menggunakan pembagian data uji yang sama pada dataset tahap kedua.

| Model | F1 makro uji | Akurasi uji | Recall ringan |
|---|---:|---:|---:|
| SVM fitur rekayasa (P11) | 0.983 | 0.983 | 0.95 |
| CNN dari awal | 0.675 | 0.667 | 0.50 |
| CNN + augmentasi | 0.597 | 0.633 | 0.20 |
| TL MobileNetV2 – kepala saja | 0.967 | 0.967 | 0.90 |
| TL MobileNetV2 – fine-tuning | 0.933 | 0.933 | 0.80 |

Pada eksperimen tersebut, transfer learning MobileNetV2 dengan kepala klasifikasi saja memperoleh F1 makro validasi **0.967** dan menjadi pendekatan transfer learning yang dipilih berdasarkan validasi. SVM fitur rekayasa tetap menghasilkan F1 makro uji tertinggi pada tabel perbandingan.

Eksperimen kebutuhan data menunjukkan bahwa pada 10 daun per kelas, F1 makro uji yang tercatat adalah 0.967 untuk SVM fitur rekayasa, 0.915 untuk TL MobileNetV2 (kepala), dan 0.273 untuk CNN + augmentasi dari awal.

Tugas perbandingan citra utuh dan potongan daun menghasilkan recall kelas ringan sebesar 0.90 untuk kedua jenis masukan pada pengujian tersebut. Walaupun nilainya sama, pemotongan daun dapat mempertahankan lebih banyak detail bercak ketika citra diperkecil ke 128 × 128 piksel.

File keluaran P12 yang disimpan antara lain:

- `hasil/model_tl_p12.keras`
- `hasil/p12_perbandingan.csv`
- `hasil/p12_keputusan_pendekatan.csv`
- `hasil/p12_perbandingan_citra_utuh.csv`
- `hasil/p12_kebutuhan_data.png`
- `hasil/p12_matriks_kekeliruan.png`
- `hasil/p12_peta_oklusi.png`

**Catatan interpretasi:** hasil klasifikasi sangat dipengaruhi oleh dataset sintetis, cara pembangkitan citra, pembagian data, dan fitur yang tersedia. Pengujian pada foto daun teh nyata dengan variasi perangkat, lokasi, dan pencahayaan tetap diperlukan sebelum sistem digunakan untuk membantu keputusan sortir.

## 8. Cara Menjalankan Proyek

Proyek dikembangkan dan dijalankan menggunakan Google Colab.

### 8.1 Clone repository

```bash
!git clone https://github.com/ANJARRIZANDI/simuteh-2330511035.git
```

### 8.2 Masuk ke folder proyek

```python
%cd /content/simuteh-2330511035
```

### 8.3 Buka folder notebook

```python
%cd /content/simuteh-2330511035/notebook
```

### 8.4 Jalankan notebook

Notebook yang tersedia di repository:

1. `B1_lingkungan.ipynb`
2. `B2_citra_warna.ipynb`
3. `B3_histogram.ipynb`
4. `B4_penapisan.ipynb`
5. `B5_praproses.ipynb`
6. `P5_tepi.ipynb`
7. `P6_morfologi.ipynb`
8. `Praktikum_P7_Segmentasi_SIMUTEH.ipynb`
9. `Praktikum_P9_Fitur_SIMUTEH_.ipynb`
10. `Praktikum_P10_Geometri_SIMUTEH_.ipynb`
11. `Praktikum_P11_Klasifikasi_SIMUTEH.ipynb`
12. `Praktikum_P12_CNN_SIMUTEH.ipynb`

Jalankan notebook sesuai urutan tahapan dan pastikan prasyarat dari tahap sebelumnya telah tersedia. Beberapa notebook menggunakan dataset, parameter, modul pada folder `src`, dan keluaran pada folder `hasil`.

Gunakan **Runtime → Restart session and run all** untuk menguji ulang notebook dari awal. Pastikan seluruh cell berjalan sesuai kebutuhan notebook dan file keluaran yang diperlukan tersimpan pada folder `hasil`.

**Catatan:** tidak ada notebook P8 pada daftar file branch `main` saat README ini diperbarui.

## 9. Reproduksibilitas dan Riwayat Versi

Reproduksibilitas didukung oleh pencatatan SEED, versi pustaka, parameter praproses, pembagian data, dan hasil eksperimen. Parameter disimpan dalam file JSON pada folder `hasil`.

| Tag | Tahapan |
|---|---|
| `v0.1-praproses` | Praproses citra |
| `v0.2-tepi` | Deteksi tepi |
| `v0.3-morfologi` | Operasi morfologi dan komponen terhubung |
| `v0.4-segmentasi` | Segmentasi citra |
| `v0.5-fitur` | Ekstraksi fitur |
| `v0.6-geometri` | Transformasi geometri dan pencocokan citra |
| `v0.7-klasifikasi` | Klasifikasi berbasis fitur rekayasa |
| `v0.8-cnn` | CNN dan transfer learning |

Tag `v0.8-cnn` menandai commit P12 yang memuat notebook dan keluaran model serta evaluasi P12.

## 10. Repository

**GitHub:** [ANJARRIZANDI/simuteh-2330511035](https://github.com/ANJARRIZANDI/simuteh-2330511035)

---

**SIMUTEH – Computer Vision Project**  
Pengolahan dan Analisis Citra Digital Daun Teh.
