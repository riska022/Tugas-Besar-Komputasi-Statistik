# 📊 Klasterisasi Kabupaten/Kota di Provinsi Lampung Berdasarkan TPT dan IPM Menggunakan Metode K-Means

![R](https://img.shields.io/badge/Language-R-276DC3?style=for-the-badge&logo=r&logoColor=white)
![RStudio](https://img.shields.io/badge/IDE-RStudio-75AADB?style=for-the-badge&logo=rstudio&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)
![Institution](https://img.shields.io/badge/ITERA-Sains_Data-DAA520?style=for-the-badge)

Repositori ini berisi kode sumber (R Markdown), dataset, dan dokumentasi analisis untuk **Tugas Besar Mata Kuliah Komputasi Statistik**. Proyek ini bertujuan untuk mengelompokkan 15 kabupaten/kota di Provinsi Lampung berdasarkan **Tingkat Pengangguran Terbuka (TPT)** dan **Indeks Pembangunan Manusia (IPM)** periode **2020–2024** dengan menerapkan konsep pemrograman iteratif pada algoritma **K-Means Clustering**.

---

## 👥 Tim Penyusun (Kelompok 8 - RC)

**Program Studi Sains Data, Fakultas Sains — Institut Teknologi Sumatera (ITERA)**

| Nama | NIM |
| :--- | :--- |
| Riska Erlis Dayu Tiara | `124450022` |
| Nabila Nur Azizah | `124450048` |
| Alya Ramadhanti | `124450091` |
| Danil Nur Fadillah | `124450103` |
| Muhammad Daffa Arrafi | `124450120` |

---

## 📖 Ringkasan Proyek

Penelitian ini mengimplementasikan algoritma **K-Means Clustering secara iteratif** (dibangun dari awal/manual menggunakan struktur perulangan di R dan divalidasi dengan fungsi bawaan `kmeans()`) untuk memetakan kemiripan karakteristik ketenagakerjaan dan pembangunan manusia antarwilayah di Provinsi Lampung.

### 🎯 Tujuan Utama
1. Menerapkan algoritma K-Means secara iteratif pada data TPT dan IPM 15 kabupaten/kota di Provinsi Lampung (2020–2024).
2. Menentukan jumlah cluster optimal ($K$) menggunakan **Metode Elbow** berdasarkan nilai *Sum of Square Error* (SSE).
3. Mengevaluasi kualitas hasil pengelompokan dan menginterpretasikan profil masing-masing cluster.

---

## 🗂️ Dataset & Variabel

Data sekunder diperoleh dari publikasi resmi **Badan Pusat Statistik (BPS) Provinsi Lampung**. Dataset terdiri dari **15 observasi** (kabupaten/kota) dan **10 atribut numerik**:

- **Tingkat Pengangguran Terbuka (TPT):** Tahun 2020, 2021, 2022, 2023, dan 2024 (dalam satuan `%`).
- **Indeks Pembangunan Manusia (IPM):** Tahun 2020, 2021, 2022, 2023, dan 2024 (dalam satuan indeks `0–100`).

### 📊 Ringkasan Statistik Deskriptif (2020–2024)
| Indikator | Rentang Nilai (Min – Maks) | Tren Rata-rata (2020 $\rightarrow$ 2024) |
| :--- | :---: | :---: |
| **TPT (%)** | `2,09%` – `8,85%` | Menurun (`4,40%` $\rightarrow$ `3,92%`) |
| **IPM** | `65,83` – `80,46` | Meningkat (`70,66` $\rightarrow$ `72,78`) |

---

## ⚙️ Metodologi Analisis

Alur pemrosesan data dan pemodelan dalam proyek ini meliputi:

1. **Data Cleaning & Integration:** Menggabungkan data TPT dan IPM untuk 15 kabupaten/kota (menghapus baris agregat provinsi/nasional).
2. **Normalisasi Min-Max:** Mengubah skala seluruh atribut ke rentang $[0, 1]$ agar perbedaan skala antara TPT dan IPM tidak mendominasi perhitungan jarak:
   $$X' = \frac{X - X_{\min}}{X_{\max} - X_{\min}}$$
3. **Penentuan Jumlah Cluster (Elbow Method):** Menguji nilai $K = 1$ hingga $K = 12$ dan mengamati titik siku (*elbow point*) pada grafik SSE, yang menghasilkan **$K = 3$**.
4. **Inisialisasi Centroid Awal:** Menggunakan 3 titik data ternormalisasi sebagai pusat awal:
   - $C_1$: Kabupaten Lampung Barat (Baris ke-1)
   - $C_2$: Kabupaten Lampung Utara (Baris ke-6)
   - $C_3$: Kota Bandar Lampung (Baris ke-14)
5. **Iterasi K-Means:** Menghitung jarak **Euclidean** ke setiap centroid, mengelompokkan data, dan memperbarui posisi centroid secara iteratif hingga pergeseran centroid bernilai $0$ (konvergen).
6. **Evaluasi Model:** Mengukur performa klasterisasi menggunakan **Sum of Square Error (SSE)** dan **Silhouette Coefficient**.

---

## 📈 Hasil & Interpretasi Klasterisasi

Algoritma mencapai kondisi **konvergen pada iterasi ke-2** dengan rincian hasil pengelompokan sebagai berikut:

| Cluster | Jumlah Wilayah | Anggota Kabupaten/Kota | Rata-rata TPT (2020–2024) | Rata-rata IPM (2020–2024) | Karakteristik Utama |
| :---: | :---: | :--- | :---: | :---: | :--- |
| **Cluster 1** | **9** | Lampung Barat, Tanggamus, Lampung Timur, Lampung Tengah, Way Kanan, Tulangbawang, Mesuji, Tulang Bawang Barat, Pesisir Barat | `3,30%` | `70,20` | TPT terendah, namun capaian IPM masih relatif paling rendah dibanding cluster lain. |
| **Cluster 2** | **4** | Lampung Selatan, Lampung Utara, Pesawaran, Pringsewu | `5,11%` | `70,75` | TPT menengah-tinggi dengan capaian IPM menengah (mendekati Cluster 1). |
| **Cluster 3** | **2** | Bandar Lampung, Metro | `6,25%` | `79,47` | Wilayah perkotaan dengan IPM tertinggi, sekaligus memiliki tingkat TPT tertinggi. |

### 📏 Metrik Evaluasi
- **Sum of Square Error (SSE):** `2,6709` *(identik hingga 4 angka desimal dengan fungsi bawaan `kmeans()` di R)*.
- **Rata-rata Silhouette Coefficient:** `0,3515` *(menunjukkan struktur pengelompokan telah terbentuk dengan baik berdasarkan kemiripan atribut, meskipun masih terdapat kedekatan karakteristik antarwilayah perbatasan cluster)*.

---

## 📁 Struktur Repositori

```text
├── data/
│   └── dataset_lampung_2020_2024.csv   # Dataset TPT & IPM 15 Kab/Kota di Lampung
├── src/
│   └── Tubes_Komstat_Kelompok_8_RC.Rmd # Kode sumber utama R Markdown (K-Means Iteratif & Visualisasi)
├── docs/
│   └── Laporan_8_RC.docx               # Laporan lengkap Tugas Besar
└── README.md                           # Dokumentasi repositori
```
*(Catatan: Sesuaikan nama folder di atas dengan struktur aktual di repositori GitHub Anda).*

---

## 🚀 Cara Menjalankan Kode

1. **Clone repositori ini:**
   ```bash
   git clone https://github.com/username-anda/nama-repo-anda.git
   cd nama-repo-anda
   ```
2. **Buka RStudio** dan muat file `Tubes_Komstat_Kelompok_8_RC.Rmd`.
3. **Instal pustaka (packages) yang dibutuhkan** (jika belum terpasang, seperti `cluster`, `ggplot2`, atau `dplyr`):
   ```r
   install.packages(c("cluster", "ggplot2", "dplyr"))
   ```
4. **Jalankan kode** dengan menekan tombol **Knit** di RStudio untuk menghasilkan output laporan (HTML/PDF/Word) atau jalankan setiap *chunk* secara berurutan.

---

## 📚 Referensi Utama
1. Arga, P. L., Robbani, M., Saputri, R. A., Suftiani, A. N., & Pratama, M. D. A. (2026). *Penerapan metode K-Means Clustering untuk pengelompokan film berdasarkan rating dan durasi*. JDMSI, 7(2), 12–21.
2. Basri, A., Mubarak, A., Siradjuddin, H. K., & Abdullah, S. D. (2023). *Penentuan jumlah klaster terbaik pada K-Means dalam melihat pola klastering data mahasiswa yang telah lulus*. JATI (Jurnal Jaringan dan Teknologi Informasi), 3(1), 80–86.
3. Badan Pusat Statistik (BPS) Provinsi Lampung — Data Tingkat Pengangguran Terbuka dan Indeks Pembangunan Manusia (2020–2024).
