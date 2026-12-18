# Referensi Ilmiah & Teknis — Tubes PCD Karhutla Kalimantan Selatan 2026

Folder ini berisi kumpulan **8 berkas PDF referensi ilmiah dan dokumentasi teknis resmi (open-access)** yang melandasi setiap tahapan pipeline **Pengolahan Citra Digital (Tahap 1–7)** kelompok kami.

---

## Peta Referensi per Tahap Pipeline

| No | Nama Berkas PDF | Tahap Pipeline | Topik & Kegunaan di Proyek | Sitasi Ringkas (Gaya Harvard) |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `01_ESA_Sentinel-2_User_Handbook.pdf` (64 hal) | **Tahap 1–3** | Spesifikasi misi Sentinel-2, karakteristik kanal spektral `B02–B12` (termasuk beda `B08` NIR 10 m vs `B8A` Narrow NIR 20 m & `B11/B12` SWIR), serta produk reflektans permukaan Level-2A. | ESA (2015) *Sentinel-2 User Handbook*. Issue 1 Rev 2. European Space Agency. Tersedia di: https://sentinels.copernicus.eu/documents/247904/685211/Sentinel-2_User_Handbook |
| 2 | `02_Baetens_2019_Sentinel2_Sen2Cor_SCL_Cloud_Mask_Validation.pdf` (25 hal) | **Tahap 2–3 & 7** | Validasi ilmiah masker awan `Sen2Cor` (`Scene Classification Layer / SCL`) pada Sentinel-2, termasuk analisis galat tepi awan (*cloud edge*) yang sejalan dengan kasus *false positive* tepi awan pada Tahap 7. | Baetens, L., Desjardins, C. dan Hagolle, O. (2019) 'Validation of Copernicus Sentinel-2 Cloud Masks Obtained from MAJA, Sen2Cor, and FMask Processors Using Reference Cloud Masks Generated with a Supervised Active Learning Procedure', *Remote Sensing*, 11(4), 433. doi: 10.3390/rs11040433. |
| 3 | `03_Main-Knorn_2015_ISPRS_Sentinel2_L2A_Processor_CalVal.pdf` (7 hal) | **Tahap 1–3** | Dasar arsitektur prosesor resmi Sentinel-2 Level-2A (`Sen2Cor`), koreksi atmosfer *Bottom-of-Atmosphere* (BOA), dan peta klasifikasi adegan (`SCL`). | Main-Knorn, M., Pflug, B., Debaecker, V. dan Louis, J. (2015) 'Calibration and Validation Plan for the L2A Processor and Products of the Sentinel-2 Mission', *ISPRS Archives*, XL-7/W3, hlm. 1249–1255. doi: 10.5194/isprsarchives-XL-7-W3-1249-2015. |
| 4 | `04_Filipponi_2018_Sentinel2_Burned_Area_BAIS2_dNBR.pdf` (7 hal) | **Tahap 4** | Pemetaan area terbakar pada Sentinel-2 menggunakan respons spektral NIR & SWIR serta perbandingan indeks `NBR`/`dNBR`. | Filipponi, F. (2018) 'BAIS2: Burned Area Index for Sentinel-2', *Proceedings*, 2(7), 364. doi: 10.3390/ecrs-2-05177. |
| 5 | `05_Balarini_Nesmachnow_2016_IPOL_Otsu_Segmentation.pdf` (11 hal) | **Tahap 4** | Penurunan matematis dan algoritmik metode segmentasi ambang otomatis **Otsu (1979)** (memaksimumkan varians antar-kelas dari histogram). | Balarini, J.P. dan Nesmachnow, S. (2016) 'A C++ Implementation of Otsu's Image Segmentation Method', *Image Processing On Line*, 6, hlm. 155–164. doi: 10.5201/ipol.2016.158. |
| 6 | `06_Sebastian_2012_GLCM_Texture_Features_arXiv.pdf` (7 hal) | **Tahap 5** | Konsep dan formulasi matriks ko-okurensi aras keabuan (**GLCM**) berlandaskan Haralick et al. (1973) untuk ekstraksi fitur tekstur (*contrast, homogeneity, energy, correlation*). | Sebastian V., B., Unnikrishnan, A. dan Balakrishnan, K. (2012) 'Gray Level Co-Occurrence Matrices: Generalisation and Some New Features', *arXiv preprint* arXiv:1205.4831. |
| 7 | `07_NASA_VIIRS_375m_Active_Fire_User_Guide_v1.2.pdf` (17 hal) | **Tahap 7** | Panduan resmi produk titik panas (*hotspot*) **NASA VIIRS 375 m** (resolusi spasial 375 m, atribut *confidence*, dan batasan penggunaan sebagai validasi silang area terbakar). | Schroeder, W. dan Giglio, L. (2025) *Collection 2 Visible Infrared Imaging Radiometer Suite (VIIRS) 375-m Active Fire Product User's Guide (v1.2)*. NASA Earthdata. |
| 8 | `08_NASA_VIIRS_375m_Active_Fire_ATBD.pdf` (22 hal) | **Tahap 7** | Dokumen dasar teori algoritma (*ATBD*) deteksi api aktif **NASA VIIRS 375 m** (kanal termal I-band). | Schroeder, W. dan Giglio, L. (2018) *NASA VIIRS Land Science Investigator Processing System (SIPS) Visible Infrared Imaging Radiometer Suite (VIIRS) 375 m & 750 m Active Fire Detection and Characterization Algorithm Theoretical Basis Document (ATBD)*. NASA GSFC. |

---

## Rujukan Tambahan (Tautan Resmi & Buku Teks Utama)
1. **Key, C.H. dan Benson, N.C. (2006)** *Landscape Assessment (LA): Sampling and Analysis Methods*, USDA Forest Service General Technical Report RMRS-GTR-164-CD, hlm. LA-1–LA-55. *(Rujukan primer rumus `NBR`/`dNBR` dan tabel kelas keparahan kebakaran USGS `0,10` / `0,27` / `0,44` / `0,66` — tautan resmi USDA Treesearch: https://research.fs.usda.gov/treesearch/24066)*
2. **Otsu, N. (1979)** 'A Threshold Selection Method from Gray-Level Histograms', *IEEE Transactions on Systems, Man, and Cybernetics*, 9(1), hlm. 62–66. doi: 10.1109/TSMC.1979.4310076.
3. **Haralick, R.M., Shanmugam, K. dan Dinstein, I. (1973)** 'Textural Features for Image Classification', *IEEE Transactions on Systems, Man, and Cybernetics*, SMC-3(6), hlm. 610–621. doi: 10.1109/TSMC.1973.4309314.
4. **Freeman, H. (1961)** 'On the Encoding of Arbitrary Geometric Configurations', *IRE Transactions on Electronic Computers*, EC-10(2), hlm. 260–268. *(Rujukan primer Kode Rantai Freeman 8-arah pada Tahap 6.)*
5. **Gonzalez, R.C. dan Woods, R.E. (2018)** *Digital Image Processing*, 4th edn. Pearson. *(Rujukan teori interpolasi Bilinear vs Nearest Neighbor, peregangan kontras persentil, filter Gaussian, dan morfologi biner.)*
6. **Gillies, S. et al. (2024)** *Rasterio: Geospatial Raster I/O for Python Programmers*. Tersedia di: https://rasterio.readthedocs.io *(Dokumentasi teknis `rasterio.warp.reproject` untuk reproyeksi `EPSG:3857` → `EPSG:32750`.)*
