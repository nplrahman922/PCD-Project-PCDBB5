# Dokumentasi Metadata Scene Sentinel-2 L2A

**Atribusi Wajib:** `Contains modified Copernicus Sentinel data 2026`

## 1. Ringkasan Area of Interest (AOI)
* **Lokasi:** Kawasan rawa gambut sekitar Kecamatan Daha Barat (Kabupaten Hulu Sungai Selatan) dan perbatasan Kecamatan Candi Laras Utara (Kabupaten Tapin), Provinsi Kalimantan Selatan.
* **Batas Geografis (EPSG:4326):** `Lat -2.83109° s.d. -2.65036°`, `Lon 114.89691° s.d. 115.07509°`
* **Luas AOI (UTM Zone 50S):** `19,85 × 20,02 km` (`397,44 km²` / `39.744 ha`; memenuhi batas maksimum ±20 × 20 km).
* **Berkas Batas AOI:** `data/aoi.geojson`

## 2. Tabel Metadata Scene

| Peran | Misi | ID Produk (Copernicus L2A) | Tanggal & Jam (UTC) | Level | % Awan di AOI (SCL) | % Awan Tile Katalog | Kanal | Ukuran Piksel | Sistem Koordinat |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Pre-Fire (Utama)** | Sentinel-2B (Orbit `R046`) | `S2B_MSIL2A_20260822T022529_N0512_R046_T50MKC_20260822T052438.SAFE` (utara)<br>`S2B_MSIL2A_20260822T022529_N0512_R046_T50MKB_20260822T052438.SAFE` (selatan) | `2026-08-22 02:25:29 UTC` | L2A | **0,00%** | 2,37% (`T50MKC`)<br>1,22% (`T50MKB`) | `B02, B03, B04, B08, B8A, B11, B12, SCL` | `10 m × 10 m` | Awal: `EPSG:3857`<br>Analisis: `EPSG:32750` (UTM 50S) |
| **Mid-Fire (Eksplorasi)** | Sentinel-2B (Orbit `R046`) | `S2B_MSIL2A_20260901T022529_N0512_R046_T50MKC_20260901T052420.SAFE` (utara)<br>`S2B_MSIL2A_20260901T022529_N0512_R046_T50MKB_20260901T052420.SAFE` (selatan) | `2026-09-01 02:25:29 UTC` | L2A | **2,63%** | 13,19% (`T50MKC`)<br>8,08% (`T50MKB`) | `B02, B03, B04, B08, B8A, B11, B12, SCL` | `10 m × 10 m` | Awal: `EPSG:3857`<br>Analisis: `EPSG:32750` (UTM 50S) |
| **Post-Fire (Utama)** | Sentinel-2B (Orbit `R046`) | `S2B_MSIL2A_20261001T022529_N0513_R046_T50MKC_20261001T052609.SAFE` (utara)<br>`S2B_MSIL2A_20261001T022529_N0513_R046_T50MKB_20261001T052609.SAFE` (selatan) | `2026-10-01 02:25:29 UTC` | L2A | **0,74%** | 49,36% (`T50MKC`)<br>11,14% (`T50MKB`) | `B02, B03, B04, B08, B8A, B11, B12, SCL` | `10 m × 10 m` | Awal: `EPSG:3857`<br>Analisis: `EPSG:32750` (UTM 50S) |

## 3. Catatan Teknis Akuisisi
1. **Konsistensi Geometri & Sensor:** Ketiga tanggal direkam oleh sensor yang sama (`Sentinel-2B`), lintasan orbit relatif sama (`R046`), dan jam akuisisi identik (`02:25:29 UTC` / `10:25 WITA`), sehingga variasi sudut matahari dan geometri pengamatan minimal.
2. **Perbatasan Dua Tile MGRS:** AOI melintasi batas antara tile `T50MKC` (utara) dan `T50MKB` (selatan) dari satu lintasan yang sama. Perbedaan koreksi atmosfer minor antar-tile diperhatikan pada tahap eksplorasi dan prapemrosesan.
3. **Reproyeksi ke UTM Zone 50S:** Citra diekspor dari Copernicus Browser pada grid `10 m` dalam `EPSG:3857` (Web Mercator) dan direproyeksikan pada tahap prapemrosesan ke `EPSG:32750` (WGS 84 / UTM Zone 50S, resolusi `10 × 10 m = 0,01 ha/piksel`) agar perhitungan luas area terbakar akurat dalam satuan fisik meter persegi dan hektare.
