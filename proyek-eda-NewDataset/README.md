# Analisis Faktor Popularitas, Rating, dan Monetisasi Aplikasi pada Google Play Store

> Project Exploratory Data Analysis · KMTI21133 · Prodi Teknik Informatika STT-NF
> Semester Ganjil 2026/2027 · **Tim Yahoo**

## Tim

| Nama | NIM | Peran utama |
|------|-----|-----------------------------------------|
| Abdul Basith Hilmy | 0110225088 | **bagian milestone:** Koordinator, Data Engineer (`cleaning` & pipeline Python/KNIME), serta Analis (`01`–`05` & komparasi KNIME) |
| Umar Abdul Aziz Rabbani | 0110225117 | **bagian milestone:** Penulis / Visual Designer (penyusunan laporan, perapian grafik eksplanatori, dan slide presentasi M3/M5) |

### Pembagian peran per milestone

Kelompok **Tim Yahoo** beranggotakan 2 orang dengan pembagian kerja di setiap milestone :

| Milestone | Koordinator | Data engineer | Analis | Penulis / visual |
|-----------|-------------|---------------|--------|------------------|
| M1        | Abdul Basith Hilmy | Abdul Basith Hilmy | Abdul Basith Hilmy | Umar Abdul Aziz Rabbani |
| M2        | Abdul Basith Hilmy | Abdul Basith Hilmy | Abdul Basith Hilmy | Umar Abdul Aziz Rabbani |
| M3        | Abdul Basith Hilmy | Abdul Basith Hilmy | Abdul Basith Hilmy | Umar Abdul Aziz Rabbani |
| M4        | Abdul Basith Hilmy | Abdul Basith Hilmy | Abdul Basith Hilmy | Umar Abdul Aziz Rabbani |
| M5        | Abdul Basith Hilmy | Abdul Basith Hilmy | Abdul Basith Hilmy | Umar Abdul Aziz Rabbani |

## Latar belakang

Ekosistem aplikasi seluler Android melalui Google Play Store mencakup ribuan aplikasi dari berbagai kategori—mulai dari produktivitas, gim, pendidikan, hingga keuangan—dengan model monetisasi gratis maupun berbayar. Di tengah persaingan yang sangat padat, pengembang dan penerbit aplikasi sering kali kesulitan memahami faktor apa saja yang berkaitan dengan tingginya jumlah unduhan (`Installs`) serta persepsi kualitas pengguna (`Rating`).

Melalui pendekatan Exploratory Data Analysis (EDA), proyek ini menelaah dataset riil aplikasi Google Play Store secara sistematis mulai dari diagnosis dan pembersihan masalah kualitas data (format teks pada angka, nilai hilang, baris duplikat, dan anomali input), analisis univariat dan multivariat, perbandingan pipeline Python vs KNIME, hingga analisis lanjut (regresi eksploratif, *clustering*, PCA, dan pola waktu pembaruan).

Hasil eksplorasi diharapkan bermanfaat bagi pengembang aplikasi independen maupun tim produk digital sebagai bahan pertimbangan berbasis bukti dalam menentukan strategi kategori, ukuran berkas aplikasi, model harga (gratis vs berbayar), serta konsistensi pembaruan aplikasi.

## Pertanyaan analisis

1. **(Pertanyaan Payung)** Bagaimana pola hubungan antara karakteristik teknis dan pasar aplikasi (`Size`, `Reviews`, `Type`, `Price`, `Last Updated`) dengan tingkat unduhan (`Installs`) dan kepuasan pengguna (`Rating`) di Google Play Store, serta apa implikasinya bagi pengembang aplikasi?
2. Kategori aplikasi (`Category`) mana yang memiliki proporsi aplikasi berbayar (`Type`) tertinggi, dan bagaimana perbedaan sebaran `Rating` serta `Installs` antara aplikasi gratis dan berbayar pada berbagai kelompok usia (`Content Rating`)?
3. Sejauh mana jumlah ulasan (`Reviews`), ukuran aplikasi (`Size`), dan harga (`Price`) berkaitan dengan `Rating` dan `Installs`, serta apakah pola tersebut bertahan ketika dipecah per kategori atau dikontrol oleh variabel perancu?
4. Bagaimana pola pembaruan aplikasi berdasarkan `Last Updated` berkaitan dengan jumlah `Installs` dan `Rating` antar-kategori?

## Data

| | |
|---|---|
| **Sumber** | Kaggle — *Google Play Store Apps* oleh Lavanya Gupta (`lava18`), tautan: https://www.kaggle.com/datasets/lava18/google-play-store-apps |
| **Lisensi** | Creative Commons Attribution 3.0 Unported (CC BY 3.0) — lihat [`reports/license.txt`](reports/license.txt) |
| **Periode** | Pembaruan aplikasi tercatat `2010-05-21` s.d. `2018-08-08` (diverifikasi dari `googleplaystore.csv`) |
| **Ukuran** | 10.841 baris × 13 kolom (`googleplaystore.csv`) |
| **Tanggal unduh** | 17 Desember 2026 |

Kamus data lengkap: [`data_dictionary.md`](data_dictionary.md)

### Penanganan data pribadi

| Kolom | Kategori | Tindakan |
|-------|----------|----------|
| Seluruh 13 kolom (`App`, `Category`, `Rating`, `Reviews`, `Size`, `Installs`, `Type`, `Price`, `Content Rating`, `Genres`, `Last Updated`, `Current Ver`, `Android Ver`) | Bukan data pribadi | Pertahankan seluruhnya |

**Pernyataan eksplisit:** Dataset `googleplaystore.csv` **tidak memuat data pribadi sama sekali** (baik pengenal langsung, *quasi-identifier* individu, maupun data spesifik perorangan). Setiap baris merepresentasikan entitas aplikasi perangkat lunak yang dipublikasikan secara terbuka di toko aplikasi, bukan data individu/pengguna perseorangan.

## Struktur repositori

```
data/raw/          data asli (googleplaystore.csv), tidak pernah diubah
data/processed/    hasil pembersihan (data_bersih.csv)
notebooks/         01_quality · 02_cleaning · 03_univariate · 04_multivariate · 05_advanced
knime/             workflow .knwf
reports/           laporan, slide, dan figures/
```

## Cara menjalankan

```bash
git clone https://github.com/basithhilmy12/Yahoo-EDA-tim.git
cd Yahoo-EDA-tim/proyek-eda-NewDataset

python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt

jupyter lab
```

Letakkan berkas mentah `googleplaystore.csv` di `data/raw/googleplaystore.csv`, lalu jalankan notebook **berurutan**, dari `01_quality.ipynb` sampai `05_advanced.ipynb`.
Setiap notebook membaca keluaran notebook sebelumnya dari `data/processed`.

Workflow KNIME: buka `knime/m4_google_play_store.knwf` melalui *File → Import KNIME Workflow*.

## Temuan utama

1. **Kualitas & Deduplikasi (`10.841` → `9.659` baris):** Ditemukan 1 baris rusak (`Category = "1.9"`, `Rating = 19.0`), 483 duplikat identik, dan 698 near-duplicate nama `App` (dipertahankan baris dengan `Reviews` terbesar). Nilai kosong `Rating` (`1.463` baris) bersifat MNAR (median `Reviews` saat kosong hanya `1,0` vs `5.930,5` saat terisi), sehingga tidak diimputasi dengan mean/median.
2. **Skala Logaritmik & Hubungan `Reviews × Installs`:** Korelasi mentah `Reviews × Installs` (`r = 0,625`, `n = 9.659`) tertekan kecondongan ekstrem; setelah transformasi `log10`, hubungan linear melonjak menjadi **`r = 0,959`** (Spearman `ρ = 0,968`). Sebaliknya, `Size_MB × Rating` hanya memiliki hubungan sangat lemah (`ρ = 0,050`, `n = 7.026`).
3. **Monetisasi `Free` vs `Paid`:** Dari `9.659` aplikasi unik, `8.905` (`92,2%`) gratis dengan median `Installs = 100.000` dan median `Rating = 4,3`, sedangkan `754` (`7,8%`) berbayar memiliki median `Installs = 1.000` dan median `Rating = 4,4` (Cramér's V 6 kategori teratas × `Type` = `0,159`, `p = 1,21e-24`; tertinggi di `PERSONALIZATION` `21,5%` Paid dan `MEDICAL` `20,8%` Paid).
4. **Segmentasi & Kebaruan Pembaruan:** Klasterisasi K-Means (`K = 4`, `n = 7.026`, `silhouette = 0,344` vs acak `0,234`) membentuk 4 profil aplikasi dan PCA 2 komponen menjelaskan `78,4%` ragam (`PC1 53,8%`, `PC2 24,5%`). Aplikasi yang diperbarui `>= 2017` (`n = 8.079`) memiliki median `Installs = 100.000` dibanding `< 2017` (`n = 1.580`) bermedian `10.000` (`p_perm < 0,001`).
5. **Komparasi Python vs KNIME (`M4`):** Nilai statistik deskriptif KNIME cocok `0` selisih dengan Python (`Rating Mean = 4,1733`, `Reviews Mean = 216.804,11`, `Installs Mean = 7.798.170,25`, `Price Mean = 1,0972`) setelah penanganan `nan_to_missing`, namun `Rank Correlation` bawaan KNIME memakai *listwise deletion* (`n = 7.026`) dibanding `pandas` (*pairwise*, `n = 8.196–9.659`).

## Keterbatasan

1. **Batas cakupan:** Data merupakan *cross-sectional snapshot* hingga `2018-08-08`, sehingga tidak dapat dipakai untuk memprediksi tren pertumbuhan pasar Android terkini tanpa pengumpulan data baru.
2. **Batas data:** Kolom `Installs` berwujud interval bawah (`100.000+`, `1.000.000+`) yang terdiskritisasi, `Size_MB` memiliki `1.228` nilai kosong (`Varies with device`), `Rating` kosong pada `1.463` aplikasi minim ulasan, serta analisis klaster & PCA (`n = 7.026`) hanya mencakup aplikasi yang memiliki kedua nilai tersebut.
3. **Batas kesimpulan:** Seluruh temuan korelasi (`Reviews × Installs`, pembaruan aplikasi) bersifat asosiatif eksploratif dan tidak menyimpulkan hubungan sebab-akibat karena potensi variabel perancu seperti usia aplikasi di Play Store maupun anggaran pemasaran pengembang.

## Catatan

- Penggunaan AI generatif dicatat di [`AI_usage_log.md`](AI_usage_log.md)
- Riwayat keputusan pembersihan ada di [`cleaning_log.md`](cleaning_log.md)
