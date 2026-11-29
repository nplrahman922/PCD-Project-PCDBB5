# Proposal Tugas Besar Pengolahan Citra Digital (Maks. 2 Halaman)

**Judul Proyek:**  
**Estimasi Luas dan Analisis Karakteristik Bercak Area Terbakar di Kawasan Rawa Gambut Kecamatan Daha Barat – Candi Laras Utara, Kalimantan Selatan Tahun 2026 Menggunakan Citra Sentinel-2 L2A Berbasis Indeks dNBR dan Segmentasi Ambang Otsu**

**Mata Kuliah:** Pengolahan Citra Digital (3 SKS) — Semester Gasal 2026/2027  
**Program Studi:** Informatika, Fakultas Sains dan Teknologi Informasi, Institut Teknologi Kalimantan  
**Tim Kelompok:** _[Isi Nama & NIM Anggota 1, Anggota 2, Anggota 3]_

---

## 1. Tema dan Latar Belakang Kejadian (2026)
Proyek ini mengangkat **Tema 1: Kebakaran Hutan dan Lahan (Karhutla)** di Pulau Kalimantan pada musim kemarau 2026. Berdasarkan laporan pemantauan Walhi dan SiPongi KLHK tahun 2026, puluhan ribu titik panas (*hotspot*) tercatat di seluruh Kalimantan sepanjang periode puncak kemarau Juli–Oktober 2026 (NU Online, 2026; Databoks, 2026). Eksplorasi awal citra satelit terbuka Sentinel-2 L2A menunjukkan konsentrasi bekas terbakar (*burn scar*) yang sangat masif dan jelas pada ekosistem rawa gambut di **perbatasan Kecamatan Daha Barat (Kabupaten Hulu Sungai Selatan) dan Kecamatan Candi Laras Utara (Kabupaten Tapin), Provinsi Kalimantan Selatan**.

Data titik panas (*hotspot*) berbasis sensor termal kasar hanya mengindikasikan anomali suhu saat satelit melintas dan tidak dapat langsung menyatakan luas area terbakar secara akurat. Oleh karena itu, diperlukan pipeline pengolahan citra digital berbasis reflektans spektral multitemporal Sentinel-2 L2A resolusi 10 m untuk mengukur luasan fisik dan morfologi bercak area terbakar secara objektif.

## 2. Pertanyaan Penelitian Terukur
> **"Berapa total luas (dalam hektare) area terbakar pada AOI kawasan rawa gambut Kecamatan Daha Barat – Candi Laras Utara, Kalimantan Selatan antara 22 Agustus 2026 dan 01 Oktober 2026, berapa jumlah bercak terpisah yang terbentuk, serta bagaimana karakteristik bentuk (luas, keliling, kekompakan, eksentrisitas), spektral, dan teksturnya?"**

## 3. Area of Interest (AOI) dan Rencana Tanggal Citra
* **Berkas AOI:** `data/aoi.geojson` (tersimpan di repositori Git).
* **Koordinat Geografis (EPSG:4326):** `114.8969°E – 115.0751°E`, `2.8311°S – 2.6504°S`.
* **Dimensi & Luas AOI (UTM Zone 50S / `EPSG:32750`):** `19,85 × 20,02 km` (`397,44 km²` / `39.744 ha`; memenuhi batas maksimum `±20 × 20 km`).
* **Sumber Citra:** Copernicus Data Space Ecosystem (Copernicus Browser) — **Sentinel-2B L2A** (Orbit Relatif `R046`, tile MGRS `T50MKC` & `T50MKB`, jam akuisisi identik `02:25:29 UTC`).
* **Rencana & Pemilihan Tanggal Citra:**
  1. **Pre-Fire (Utama): `22 Agustus 2026`** — Tutupan awan AOI `0,00%` (SCL), vegetasi rawa/semak masih utuh (`67,61%` kelas vegetasi SCL), menjadi kondisi dasar sebelum kebakaran meluas.
  2. **Mid-Fire (Eksplorasi Progresi): `01 September 2026`** — Tutupan awan AOI `2,63%` (SCL), memperlihatkan fase penjalaran kebakaran aktif di bagian barat laut dan timur.
  3. **Post-Fire (Utama): `01 Oktober 2026`** — Tutupan awan AOI `0,74%` (SCL), kebakaran puncak telah padam dan bekas terbakar terlihat sangat tegas (`68,22%` kelas non-vegetasi/terbakar SCL).
* **Kanal yang Digunakan:** Reflektans asli `B02, B03, B04` (RGB & validasi visual), `B08, B8A` (NIR), `B11, B12` (SWIR1 & SWIR2 untuk komposit SWIR & indeks NBR/dNBR), serta `Scene Classification Map (SCL)` untuk *cloud masking*.

## 4. Rancangan 7 Tahap Pipeline Pengolahan Citra Digital
1. **Tahap 1 — Akuisisi & Dokumentasi Data:** Unduh GeoTIFF raw `float32` dari Copernicus Browser, buat `data/aoi.geojson`, peta AOI, dan tabel metadata resmi 3 scene.
2. **Tahap 2 — Eksplorasi Dataset:** Hitung statistik per kanal (min, maks, rerata, persentil), visualisasi komposit RGB vs SWIR antarwaktu, histogram reflektans kanal kunci, serta proporsi kelas awan/tutupan SCL (minimal 3 grafik + temuan untuk menentukan prapemrosesan).
3. **Tahap 3 — Prapemrosesan:** Reproyeksi ke `EPSG:32750` (UTM 50S, tepat `10 × 10 m = 0,01 ha/piksel`), *cloud & shadow masking* berbasis `SCL`, kliping rentang fisik reflektans `[0, 1]`, serta evaluasi filter derau ringan (*Gaussian* `σ = 0,8`), disertai bukti visual sebelum–sesudah tiap langkah.
4. **Tahap 4 — Pemrosesan & Segmentasi:** Hitung indeks $\text{NBR} = \frac{B08 - B12}{B08 + B12}$ dan $\text{dNBR} = \text{NBR}_{\text{pre}} - \text{NBR}_{\text{post}}$. Bandingkan secara kuantitatif **2 metode segmentasi** pada AOI sama: **Metode 1 (Ambang Otsu — ditulis *from scratch* & diverifikasi dengan `scikit-image`)** vs **Metode 2 (Ambang Standar USGS dNBR `≥ 0,27` atau Ambang Adaptif)**. Lakukan uji sensitivitas parameter ambang & ukuran kernel morfologi (`3×3`, `5×5`, `7×7`), lalu terapkan operasi morfologi (*opening/closing*) dan pelabelan komponen terhubung.
5. **Tahap 5 — Ekstraksi Fitur:** Ekstrak fitur tiap bercak terbakar: **bentuk** (luas dalam ha, keliling dalam m, kekompakan, eksentrisitas), **spektral** (rerata & std dNBR), dan **tekstur** (**GLCM — ditulis *from scratch* sebagai algoritma inti #2** & dicocokkan dengan `scikit-image`).
6. **Tahap 6 — Representasi & Deskripsi:** Ekstraksi batas bercak sebagai **kontur** (Kode Rantai Freeman / Deskriptor Fourier), penyusunan tabel atribut bersatuan fisik (`ha`, `m`), serta pembuatan peta hasil berlegenda, skala batang, dan atribusi resmi *"Contains modified Copernicus Sentinel data 2026"*.
7. **Tahap 7 — Evaluasi, Analisis & Diskusi:** Evaluasi kuantitatif kedua metode segmentasi (`IoU`, Presisi, Recall, F1, Akurasi Keseluruhan) terhadap **100–200 titik/poligon kebenaran dasar (*baseline*)** hasil digitasi visual, validasi silang dengan data *hotspot* NASA FIRMS (`22 Agu – 01 Okt 2026`), penelusuran asal galat terbesar, 3 kalimat klaim–bukti–batasan, dan analisis kasus gagal.

## 5. Pembagian Peran Tim (3 Anggota)
* **Anggota 1 (Data, Eksplorasi & Prapemrosesan — Notebook 01, Tahap 1–3):** Akuisisi Sentinel-2 L2A, penyusunan `aoi.geojson`, peta AOI & tabel metadata scene, eksplorasi 3 grafik + temuan, prapemrosesan UTM 50S + cloud masking SCL + filter derau, draf Proposal, serta Bab Pendahuluan, Data, & Prapemrosesan Laporan.
* **Anggota 2 (Pemrosesan, Segmentasi, Fitur & Representasi — Notebook 02, Tahap 4–6):** Perhitungan NBR/dNBR, implementasi *from scratch* minimal 2 algoritma inti (Otsu & GLCM/Kode Rantai), perbandingan 2 metode segmentasi + uji sensitivitas parameter, morfologi & pelabelan komponen, ekstraksi fitur bentuk/spektral/tekstur, representasi kontur & peta hasil akhir, serta Bab Metode & Hasil (Tahap 4–6) Laporan.
* **Anggota 3 (Evaluasi, Analisis, Penggabungan Notebook & Finalisasi — Notebook 03, Tahap 7):** Pembuatan baseline manual (100–200 sampel), validasi silang *hotspot*, perhitungan metrik evaluasi 2 metode segmentasi, penyusunan Bab Analisis & Diskusi, penggabungan Notebook 01+02+03 menjadi 1 master notebook reproducible, finalisasi Laporan Teknis (maks. 15 hal, pustaka Harvard, log kontribusi & pengungkapan AI), README Git, serta koordinasi Slide Progres & Akhir.

## Daftar Pustaka (Gaya Harvard)
* Databoks (2026) *SiPongi KLHK Catat Lonjakan Titik Panas Karhutla di Kalimantan pada Puncak Kemarau 2026*. Katadata Media Network.
* ESA (2026) *Copernicus Data Space Ecosystem — Sentinel-2 Level-2A Products*. European Space Agency. Tersedia di: https://browser.dataspace.copernicus.eu (Diakses: 29 November 2026).
* Key, C.H. dan Benson, N.C. (2006) *Landscape Assessment (LA): Sampling and Analysis Methods*, USDA Forest Service General Technical Report RMRS-GTR-164-CD.
* NU Online (2026) *Walhi Catat Puluhan Ribu Titik Panas Kebakaran Hutan dan Lahan di Kalimantan Selama 2026*.
