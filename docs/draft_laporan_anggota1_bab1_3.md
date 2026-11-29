# Draf Laporan Teknis — Bagian Anggota 1 (Bab 1, Bab 2, dan Bab 3)

> **Catatan:** Draf ini disusun oleh **Anggota 1** untuk langsung digabungkan oleh **Anggota 3** ke dokumen final Laporan Teknis (maks. 15 halaman) bersama bagian Anggota 2 (Tahap 4–6) dan Anggota 3 (Tahap 7, Kesimpulan & Lampiran). Seluruh angka di bawah ini diambil langsung dari eksekusi aktual `notebooks/01_eksplorasi_prapemrosesan.ipynb`.

---

## Bab 1. Pendahuluan dan Isu

### 1.1 Latar Belakang Kejadian
Kebakaran hutan dan lahan (karhutla) di Pulau Kalimantan kembali menjadi isu lingkungan dan kebencanaan utama sepanjang musim kemarau tahun 2026. Pemantauan Walhi mencatat puluhan ribu titik panas (*hotspot*) di Kalimantan sejak awal hingga pertengahan 2026 (NU Online, 2026), sementara sistem SiPongi KLHK merekam lonjakan titik panas harian ekstrem pada akhir Agustus hingga September 2026 (Databoks, 2026). Di antara wilayah terdampak di Kalimantan, kawasan rawa gambut di **perbatasan Kecamatan Daha Barat (Kabupaten Hulu Sungai Selatan) dan Kecamatan Candi Laras Utara (Kabupaten Tapin), Provinsi Kalimantan Selatan** memperlihatkan kejadian kebakaran lahan yang sangat ekstensif pada rentang akhir Agustus hingga akhir September 2026.

Dalam pemantauan operasional, data *hotspot* dari sensor termal resolusi sedang (seperti VIIRS 375 m atau MODIS 1 km) berguna sebagai peringatan dini dan validasi lokasi api aktif, tetapi tidak dapat dijadikan ukuran luas bekas terbakar (*burned area*) karena resolusi spasialnya kasar dan hanya mendeteksi anomali panas sesaat ketika satelit melintas. Sebaliknya, citra multispektral resolusi menengah-tinggi seperti **Sentinel-2 Level-2A** (resolusi 10–20 m) menyediakan kanal *Near-Infrared* (`NIR`) dan *Short-Wave Infrared* (`SWIR`) yang sangat peka terhadap hilangnya kanopi vegetasi serta kemunculan arang/tanah terbuka pascakebakaran (Key dan Benson, 2006).

### 1.2 Rumusan Masalah Terukur dan Tujuan
Rumusan masalah terukur yang dijawab dalam proyek ini adalah:
1. Berapa total luas (dalam hektare) area terbakar pada AOI kawasan rawa gambut Kecamatan Daha Barat – Candi Laras Utara, Kalimantan Selatan antara **22 Agustus 2026** dan **01 Oktober 2026**?
2. Berapa jumlah bercak terbakar terpisah (*burn patches*) yang terbentuk, serta bagaimana distribusi karakteristik bentuk (luas, keliling, kekompakan, eksentrisitas), nilai spektral (dNBR), dan teksturnya (GLCM)?
3. Seberapa akurat hasil segmentasi berbasis ambang Otsu dibandingkan metode ambang pembanding (USGS dNBR / adaptif) terhadap kebenaran dasar manual?

---

## Bab 2. Akuisisi dan Dokumentasi Data (Tahap 1)

### 2.1 Penentuan Area of Interest (AOI)
Area of Interest (AOI) ditetapkan berbentuk poligon persegi panjang yang disimpan dalam berkas georeferensi `data/aoi.geojson` pada koordinat geografis `114.8969°E – 115.0751°E` dan `2.8311°S – 2.6504°S` (Gambar 1: `outputs/tahap1_3/peta_aoi.png`). Pada sistem proyeksi metrik **WGS 84 / UTM Zone 50S (`EPSG:32750`)**, AOI memiliki dimensi **`19,85 × 20,02 km`** dengan luas total **`397,44 km²` (`39.744 ha`)**, memenuhi ketentuan maksimum `±20 × 20 km`.

### 2.2 Akuisisi Citra dan Alasan Pemilihan Tanggal serta Kanal
Seluruh citra diunduh secara mandiri dari sumber terbuka resmi **Copernicus Data Space Ecosystem** (Copernicus Browser, ESA, 2026) pada produk **Sentinel-2 Level-2A (L2A)** berformat GeoTIFF `32-bit float` (nilai reflektans permukaan/*Bottom-of-Atmosphere* asli, bukan gambar pratinjau RGB). Tiga tanggal dipilih dari lintasan satelit yang identik (**Sentinel-2B**, orbit relatif **`R046`**, jam akuisisi **`02:25:29 UTC`** / `10:25 WITA`) guna meminimalkan perbedaan sudut pencahayaan matahari antarwaktu:
* **`22 Agustus 2026` (*Pre-Fire* Utama):** Tutupan awan pada AOI **`0,00%`**, vegetasi rawa dan kebun masih hijau utuh sebelum kebakaran utama terjadi.
* **`01 September 2026` (*Mid-Fire* Eksplorasi):** Tutupan awan AOI **`2,63%`**, digunakan pada tahap eksplorasi untuk memverifikasi fase penjalaran kebakaran aktif di barat laut dan timur AOI.
* **`01 Oktober 2026` (*Post-Fire* Utama):** Tutupan awan AOI **`0,74%`** (hanya satu gumpalan awan kecil di pojok barat daya), asap pekat periode pertengahan September telah menghilang sehingga bekas terbakar tampak utuh dan tajam.

Kanal spektral yang diakuisisi mencakup `B02` (Blue), `B03` (Green), dan `B04` (Red) untuk visualisasi *True Color* dan digitasi baseline; `B08` (NIR) dan `B8A` (Narrow NIR) untuk sensitivitas biomassa vegetasi; `B11` (SWIR1) dan `B12` (SWIR2) untuk komposit SWIR serta perhitungan indeks NBR/dNBR; dan `Scene Classification Map (SCL)` untuk pemetaan serta masking awan/bayangan awan otomatis.

### 2.3 Tabel Metadata Scene
*(Tabel lengkap tersedia pada `docs/scene_metadata.md` dan `data/scene_metadata.csv` — ringkasan utama:)*

| Peran | Misi & Orbit | ID Produk Sentinel-2 L2A (Tile `T50MKC` Utara / `T50MKB` Selatan) | Waktu Akuisisi (UTC) | % Awan AOI (SCL) | Resolusi & CRS Analisis |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Pre-Fire** | Sentinel-2B (`R046`) | `S2B_MSIL2A_20260822T022529_N0512_R046_T50MKC_20260822T052438.SAFE`<br>`S2B_MSIL2A_20260822T022529_N0512_R046_T50MKB_20260822T052438.SAFE` | `2026-08-22 02:25:29` | **0,00%** | `10 × 10 m`, `EPSG:32750` |
| **Mid-Fire** | Sentinel-2B (`R046`) | `S2B_MSIL2A_20260901T022529_N0512_R046_T50MKC_20260901T052420.SAFE`<br>`S2B_MSIL2A_20260901T022529_N0512_R046_T50MKB_20260901T052420.SAFE` | `2026-09-01 02:25:29` | **2,63%** | `10 × 10 m`, `EPSG:32750` |
| **Post-Fire** | Sentinel-2B (`R046`) | `S2B_MSIL2A_20261001T022529_N0513_R046_T50MKC_20261001T052609.SAFE`<br>`S2B_MSIL2A_20261001T022529_N0513_R046_T50MKB_20261001T052609.SAFE` | `2026-10-01 02:25:29` | **0,74%** | `10 × 10 m`, `EPSG:32750` |

> *Atribusi seluruh gambar citra:* `Contains modified Copernicus Sentinel data 2026`.

---

## Bab 3. Eksplorasi Dataset dan Prapemrosesan (Tahap 2–3)

### 3.1 Eksplorasi Dataset (Statistik Kanal & Tiga Grafik Temuan)
Pemeriksaan statistik pada seluruh kanal mentah (`outputs/tahap1_3/statistik_kanal_mentah.csv`) menunjukkan tidak ada piksel `NaN` (`0,00%`), namun ditemukan sebagian kecil piksel reflektans ekstrem `> 1,0` pada kanal `B12` (`0,002%` pada 22 Agu dan `0,008%` pada 01 Okt) serta `0,25%` piksel bernilai `0,0` pada kanal `B02` tanggal 01 Okt akibat saturasi arang gelap pascakebakaran.

Tiga grafik eksplorasi utama beserta temuan yang mendasari keputusan prapemrosesan:
1. **Grafik 1 — Komposit RGB vs SWIR Antarwaktu (`outputs/tahap1_3/grafik1_komposit_rgb_swir_antarwaktu.png`):**  
   *Temuan:* Komposit SWIR (`B12-B8A-B04`) menampakkan perluasan bekas terbakar berwarna merah-cokelat gelap yang kontras dari `22 Agu` (hijau utuh) ke `01 Sep` hingga `01 Okt 2026`, serta tetap menembus kabut tipis dibandingkan citra RGB biasa, namun memperlihatkan garis sambungan minor antar-tile `T50MKC/T50MKB` serta gumpalan awan di pojok barat daya pada `01 Okt`.
2. **Grafik 2 — Histogram Distribusi Reflektans Kanal Utama (`outputs/tahap1_3/grafik2_histogram_reflektans.png`):**  
   *Temuan:* Setelah kebakaran (`01 Okt`), median reflektans `B08 (NIR)` menurun dari **`0,230` menjadi `0,198`**, sedangkan median `B12 (SWIR2)` melonjak naik sebesar **`+44,6%`** dari **`0,123` menjadi `0,177`** (dan `B11 SWIR1` naik dari `0,208` menjadi `0,243`), mengonfirmasi bahwa kombinasi `B08` dan `B12` dalam indeks NBR/dNBR memiliki daya pisah spektral tinggi.
3. **Grafik 3 — Komposisi Kelas Tutupan & Awan SCL (`outputs/tahap1_3/grafik3_komposisi_scl_awan.png`):**  
   *Temuan:* Proporsi kelas Vegetasi (`SCL 4`) menyusut tajam dari **`67,61%` (`22 Agu`)** menjadi **`47,94%` (`01 Sep`)** dan **`27,34%` (`01 Okt`)**, sementara kelas Non-Vegetasi/Terbuka (`SCL 5`) melonjak dari **`25,91%` menjadi `68,22%`**, dengan tutupan awan & bayangan rendah (`0,00%` pada `22 Agu` dan `0,74%` pada `01 Okt`) sehingga tetap memerlukan *cloud masking* berbasis SCL agar awan barat daya tidak mengganggu segmentasi.

### 3.2 Prapemrosesan Citra dan Justifikasi Setiap Langkah
Berdasarkan temuan eksplorasi di atas, diterapkan 3 tahapan prapemrosesan berurutan pada `notebooks/01_eksplorasi_prapemrosesan.ipynb`:
1. **Reproyeksi ke UTM Zone 50S (`EPSG:32750`) pada Grid Seragam `10 m × 10 m`:**  
   Citra mentah hasil ekspor Copernicus Browser berada pada proyeksi Web Mercator (`EPSG:3857`). Seluruh kanal direproyeksikan menggunakan `rasterio.warp` (*bilinear resampling* untuk kanal reflektans kontinu dan *nearest neighbor* untuk kelas diskret `SCL`) ke `EPSG:32750` dengan resolusi tetap **`10 m × 10 m`** (`2003 × 1986 piksel`). Langkah ini menjamin setiap 1 piksel bernilai tepat **`0,01 ha`** tanpa distorsi proyeksi Mercator.
2. **Kliping Rentang Fisik & Masking Awan/Bayangan Berbasis `SCL`:**  
   Nilai reflektans dibatasi pada rentang fisik `[0, 1]` (dengan tetap mempertahankan nilai `0,0` pada arang gelap agar tidak menimbulkan lubang `NaN` palsu di tengah bercak terbakar). Selanjutnya, seluruh piksel yang terklasifikasi pada `SCL ∈ {0, 1, 3, 8, 9, 10}` (NoData, Saturated, Cloud Shadow, Cloud Medium/High, Thin Cirrus) pada citra *pre-fire* maupun *post-fire* (*union mask*) dimasking sebagai `NaN`. Total piksel termasking (awan + tepi rotasi reproyeksi) hanya **`1,16%`**, menyisakan **`98,84%` piksel valid** (`39.318 ha`). Bukti sebelum–sesudah ditampilkan pada `outputs/tahap1_3/prapemrosesan_cloud_masking_sebelum_sesudah.png`.
3. **Evaluasi Reduksi Derau Ringan (*Gaussian Filter* `σ = 0,8`):**  
   Disiapkan pula kanal `B08_smooth` dan `B12_smooth` menggunakan filter *Gaussian* sadar-NaN dengan `σ = 0,8` untuk menekan variasi acak piksel tunggal sambil menjaga ketajaman batas bercak dan kanal drainase (`outputs/tahap1_3/prapemrosesan_filter_derau_sebelum_sesudah.png`), sementara versi tanpa *smoothing* tetap disimpan untuk uji sensitivitas pada Tahap 4.

---

## Lampiran Parsial (Bagian Anggota 1) — Pengungkapan Penggunaan Alat Bantu AI
* **Alat yang digunakan:** Asisten AI berbasis LLM (*Antigravity / Gemini*).
* **Tujuan & bagian yang dibantu:** Membantu perancangan arsitektur skrip Python `rasterio` untuk reproyeksi `EPSG:3857 → EPSG:32750`, konversi kode warna `Scene Classification Map (SCL)` ke kelas numerik ESA `0–11`, otomatisasi pengambilan metadata resmi dari Copernicus Data Space OData API, serta penyusunan struktur dokumentasi awal.
* **Verifikasi mahasiswa:** Seluruh data citra diunduh mandiri dari Copernicus Browser, seluruh sel `01_eksplorasi_prapemrosesan.ipynb` dijalankan dan diperiksa hasilnya secara visual dan kuantitatif oleh Anggota 1, serta dipahami penuh untuk keperluan tanya jawab.
