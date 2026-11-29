# Tubes Pengolahan Citra Digital (PCD) — Estimasi Luas & Karakteristik Area Terbakar di Kalimantan Selatan (2026)

Proyek Tugas Besar Mata Kuliah Pengolahan Citra Digital (Semester Gasal 2026/2027, Informatika — Institut Teknologi Kalimantan).

**Topik:** Tema 1 — Kebakaran Hutan dan Lahan (Kalimantan, Sentinel-2 L2A)  
**Lokasi AOI:** Kawasan rawa gambut sekitar Kecamatan Daha Barat (Kab. Hulu Sungai Selatan) / perbatasan Kecamatan Candi Laras Utara (Kab. Tapin), Kalimantan Selatan (`19,85 × 20,02 km`, `397,44 km²`).  
**Periode Pengamatan:** `22 Agustus 2026` (*Pre-Fire*) → `01 September 2026` (*Mid-Fire*, eksplorasi) → `01 Oktober 2026` (*Post-Fire*).  
**Atribusi Citra:** `Contains modified Copernicus Sentinel data 2026`

---

## Struktur Repositori

```text
Tubes_PCD/
├── README.md
├── .gitignore
├── data/
│   ├── aoi.geojson                          # Batas georeferensi AOI (wajib di Git)
│   ├── scene_metadata.csv                   # Tabel metadata resmi scene Copernicus
│   ├── raw/                                 # Citra mentah Sentinel-2 L2A (simpan di Google Drive)
│   │   ├── 2026-08-22_prefire/
│   │   ├── 2026-09-01_midfire/
│   │   └── 2026-10-01_postfire/
│   └── processed/                           # Output prapemrosesan UTM 50S dari Notebook 01
├── docs/
│   ├── scene_metadata.md                    # Dokumentasi lengkap metadata scene
│   ├── proposal_maks_2_halaman.md           # Draf Proposal (maks. 2 halaman)
│   └── draft_laporan_anggota1_bab1_3.md     # Draf Laporan Teknis Bab 1–3 (Anggota 1)
├── notebooks/
│   ├── 01_eksplorasi_prapemrosesan.ipynb    # Anggota 1 (Tahap 1–3)
│   ├── 02_segmentasi_fitur_representasi.ipynb # Anggota 2 (Tahap 4–6)
│   └── 03_evaluasi_dan_analisis.ipynb       # Anggota 3 (Tahap 7 + utilitas penggabungan)
└── outputs/
    ├── tahap1_3/                            # Grafik eksplorasi & bukti prapemrosesan
    ├── tahap4_6/                            # Masker segmentasi, tabel fitur & peta kontur
    └── tahap7/                              # Evaluasi baseline, validasi hotspot & kasus gagal
```

> **Tautan Dataset & Folder Bersama (Google Drive):** https://drive.google.com/drive/folders/18TtA_SaYBnQsAU8cC3-XB93_DGDBgIDI  
> *(Berisi `data/raw/`, `data/processed/`, `notebooks/`, `docs/`, dan `outputs/` yang tersinkronisasi untuk kerja bersama via Google Colab maupun lokal).*

---

## Pembagian Tugas Kelompok (3 Orang)

> **Aturan Bersama:** Setiap anggota wajib melakukan **commit Git mingguan** atas pekerjaannya masing-masing (untuk log kontribusi & penilaian sejawat) dan memahami keseluruhan kode kelompok untuk sesi tanya jawab.

### 1. Anggota 1 — Akuisisi Data, Eksplorasi & Prapemrosesan (`01_eksplorasi_prapemrosesan.ipynb`, Tahap 1–3)
* Menentukan lokasi karhutla 2026 di Kalimantan Selatan & membuat batas AOI maks 20×20 km (`data/aoi.geojson`).
* Mengunduh citra Sentinel-2 L2A *pre-fire* (`2026-08-22`), *mid-fire* (`2026-09-01`), dan *post-fire* (`2026-10-01`) berformat GeoTIFF raw (`B02, B03, B04, B08, B8A, B11, B12`) + `SCL`, serta menyusun tabel metadata scene (`docs/scene_metadata.md`).
* Eksplorasi dataset: statistik per kanal, histogram reflektans, komposisi awan `SCL`, komposit RGB & SWIR (minimal 3 grafik + 1 kalimat temuan tiap grafik).
* Prapemrosesan Python: reproyeksi ke `EPSG:32750` (UTM 50S, `10 × 10 m = 0,01 ha/piksel`), *cloud masking* `SCL`, kliping & reduksi derau ringan + bukti citra sebelum–sesudah tiap langkah.
* Menyusun draf Proposal (maks. 2 halaman) serta bagian Pendahuluan, Data, dan Prapemrosesan pada Laporan Teknis.

### 2. Anggota 2 — Pemrosesan, Segmentasi, Ekstraksi Fitur & Representasi (`02_segmentasi_fitur_representasi.ipynb`, Tahap 4–6)
* Menghitung indeks **NBR** (*pre* & *post*) dan **dNBR**.
* Membandingkan minimal **2 metode segmentasi** pada AOI yang sama (misal Otsu vs ambang USGS dNBR `0.27` / adaptif) + uji sensitivitas parameter (ambang & ukuran kernel morfologi).
* Menulis sendiri (*from scratch*) minimal **2 algoritma inti** (rekomendasi: **Otsu** + **GLCM** atau **Kode Rantai Freeman**) dan mencocokkannya dengan pustaka (`OpenCV` / `scikit-image`).
* Pembersihan morfologi, pelabelan komponen, dan ekstraksi fitur per bercak: bentuk (`luas_ha`, `keliling_m`, `kekompakan`, `eksentrisitas`), spektral (`mean_dnbr`), dan tekstur (`GLCM`/`LBP`).
* Membuat representasi kontur & peta hasil akhir lengkap dengan legenda, skala batang, dan atribusi Copernicus 2026.
* Menyusun bagian Metode & Hasil (Tahap 4–6) pada Laporan Teknis.

### 3. Anggota 3 — Evaluasi, Validasi, Analisis, Penggabungan Notebook & Finalisasi (`03_evaluasi_dan_analisis.ipynb`, Tahap 7)
* Membuat kebenaran dasar (*baseline*) manual sebanyak **100–200 titik atau poligon berlabel** (`terbakar` vs `tidak terbakar`) ke `data/baseline_points.csv` + dokumentasi cara pembuatan & keterbatasannya.
* Mengambil data titik panas (*hotspot*) NASA FIRMS / SiPongi pada AOI & rentang `2026-08-22` s.d. `2026-10-01` untuk validasi silang.
* Menghitung metrik evaluasi segmentasi terhadap baseline (`IoU`, `Precision`, `Recall`, `F1`, `Overall Accuracy`) untuk membandingkan kedua metode segmentasi secara kuantitatif.
* Menyusun Bab Analisis & Diskusi: penelusuran tahap asal galat terbesar, 3 kalimat **Klaim–Bukti–Batasan**, dan pembahasan minimal 1 **kasus gagal (*failure case*)**.
* **Tugas Penggabungan Akhir (Wajib sebelum Minggu 15):** Setelah seluruh anggota selesai melakukan final commit pada notebook masing-masing (`01`, `02`, `03`), Anggota 3 bertugas **menyatukan ketiga notebook menjadi 1 master notebook** (`notebooks/pipeline_lengkap_karhutla_kalsel.ipynb`) menggunakan fungsi `merge_team_notebooks()` di bagian akhir `03_evaluasi_dan_analisis.ipynb`, merapikan import duplikat, dan menguji **Restart & Run All** dari data mentah sampai angka akhir.
* Finalisasi Laporan Teknis (maks. 15 halaman, daftar pustaka gaya Harvard, lampiran tabel scene, log kontribusi + tautan commit, dan pengungkapan alat bantu AI), merapikan README & Repo Git, serta koordinasi Slide Progres (maks. 8 slide) dan Slide Akhir.

---

## Cara Menjalankan Pipeline (Reprodusibilitas)

* **Random Seed:** `RANDOM_SEED = 42`
* **Pustaka Python Utama:** `numpy`, `pandas`, `rasterio`, `opencv-python`, `scikit-image`, `matplotlib`, `pyproj`
* **Cara Pakai di Google Colab (Paling Praktis — Tidak Perlu Download Dataset ke Laptop):**
  1. Buka link Google Drive kelompok di atas (`Tubes_PCD_Karhutla_Kalsel_2026`).
  2. Klik nama folder → **Atur (Organize)** → **Tambahkan pintasan (Add shortcut)** → pilih **Drive Saya (My Drive)**.
  3. Buka notebook bagianmu (`01`, `02`, atau `03`) di Google Colab lalu jalankan dari sel pertama — sel setup otomatis memasang `rasterio` dan me-*mount* Google Drive ke folder `MyDrive/Tubes_PCD_Karhutla_Kalsel_2026`.
* **Urutan Eksekusi (Pengembangan Paralel — Lokal / Colab):**
  1. Pastikan dataset mentah sudah diekstrak ke `data/raw/2026-08-22_prefire/`, `2026-09-01_midfire/`, dan `2026-10-01_postfire/`.
  2. Jalankan `notebooks/01_eksplorasi_prapemrosesan.ipynb` → menghasilkan data bersih UTM 50S di `data/processed/` dan grafik Tahap 1–3 di `outputs/tahap1_3/`.
  3. Jalankan `notebooks/02_segmentasi_fitur_representasi.ipynb` → menghasilkan masker segmentasi & tabel fitur di `outputs/tahap4_6/`.
  4. Jalankan `notebooks/03_evaluasi_dan_analisis.ipynb` → menghasilkan evaluasi kuantitatif di `outputs/tahap7/`.
* **Eksekusi Final (Setelah Digabung Anggota 3):** Jalankan `notebooks/pipeline_lengkap_karhutla_kalsel.ipynb` dari awal sampai akhir (*Restart & Run All*).
