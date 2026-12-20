# Kamus Data — Tim Yahoo

Sumber data : Kaggle — *Google Play Store Apps* (Lavanya Gupta / `lava18`) · https://www.kaggle.com/datasets/lava18/google-play-store-apps
Lisensi     : Creative Commons Attribution 3.0 Unported (CC BY 3.0) — `reports/license.txt`
Berkas      : `data/raw/googleplaystore.csv`
Jumlah baris: 10.841   ·   Jumlah kolom: 13
Diunduh     : [Isi tanggal unduh berkas]

## Daftar variabel

| Nama kolom | Tipe | Satuan | Deskripsi | Nilai yang mungkin | Data pribadi? | Sumber |
|------------|------|--------|-----------|--------------------|---------------|--------|
| `App` | string (nominal) | — | Nama aplikasi yang tercantum di halaman Google Play Store | Teks unik / berulang | tidak | Halaman daftar aplikasi Google Play Store (via Kaggle `lava18`) |
| `Category` | string (nominal) | — | Kategori utama aplikasi di toko aplikasi | `ART_AND_DESIGN`, `GAME`, `FAMILY`, `TOOLS`, dll. (perlu cek anomali baris geser) | tidak | Halaman daftar aplikasi Google Play Store (via Kaggle `lava18`) |
| `Rating` | float (interval/rasio) | bintang (skala 1–5) | Rata-rata skor penilaian pengguna terhadap aplikasi | `1.0` – `5.0`, `NaN` (plus 1 anomali `19.0` di data mentah) | tidak | Halaman daftar aplikasi Google Play Store (via Kaggle `lava18`) |
| `Reviews` | int (rasio) | ulasan | Jumlah total ulasan pengguna yang masuk pada aplikasi | Bilangan bulat `>= 0` (terbaca `object` di mentah karena 1 baris korup) | tidak | Halaman daftar aplikasi Google Play Store (via Kaggle `lava18`) |
| `Size` | float (rasio) | MB *(setelah konversi)* | Ukuran berkas instalasi aplikasi (di mentah tertulis dengan akhiran `M`, `k`, atau `Varies with device`) | Angka positif dalam MB atau `NaN` (`Varies with device`) | tidak | Halaman daftar aplikasi Google Play Store (via Kaggle `lava18`) |
| `Installs` | int / ordinal (rasio) | unduhan | Batas bawah jumlah instalasi aplikasi (di mentah berformat `10,000+`, `1,000,000+`) | `0`, `1`, `5`, `10`, ..., `1,000,000,000` | tidak | Halaman daftar aplikasi Google Play Store (via Kaggle `lava18`) |
| `Type` | string (nominal) | — | Model distribusi aplikasi apakah gratis atau berbayar | `Free`, `Paid` (plus `NaN` / anomali) | tidak | Halaman daftar aplikasi Google Play Store (via Kaggle `lava18`) |
| `Price` | float (rasio) | USD (`$`) | Harga jual aplikasi di Google Play Store (di mentah berawalan `$`) | `0.0` (untuk `Free`) atau angka positif `> 0` | tidak | Halaman daftar aplikasi Google Play Store (via Kaggle `lava18`) |
| `Content Rating` | string (ordinal) | — | Klasifikasi batas usia pengguna target aplikasi | `Everyone`, `Everyone 10+`, `Teen`, `Mature 17+`, `Adults only 18+`, `Unrated` | tidak | Halaman daftar aplikasi Google Play Store (via Kaggle `lava18`) |
| `Genres` | string (nominal) | — | Sub-kategori atau genre aplikasi (dapat memuat dua genre dipisahkan `;`) | Mis. `Tools`, `Action`, `Art & Design;Pretend Play` | tidak | Halaman daftar aplikasi Google Play Store (via Kaggle `lava18`) |
| `Last Updated` | date (interval) | tanggal | Tanggal pembaruan versi aplikasi terakhir yang tercatat | Format tanggal (mis. `January 7, 2018`) | tidak | Halaman daftar aplikasi Google Play Store (via Kaggle `lava18`) |
| `Current Ver` | string (nominal) | — | Nomor versi aplikasi saat data diambil | Mis. `1.0.0`, `Varies with device`, `NaN` | tidak | Halaman daftar aplikasi Google Play Store (via Kaggle `lava18`) |
| `Android Ver` | string (ordinal) | versi OS | Versi sistem operasi Android minimum yang dibutuhkan untuk memasang aplikasi | Mis. `4.0.3 and up`, `Varies with device`, `NaN` | tidak | Halaman daftar aplikasi Google Play Store (via Kaggle `lava18`) |

## Tindakan penanganan data pribadi

| Kolom | Kategori | Tindakan | Alasan |
|-------|----------|----------|--------|
| Seluruh 13 kolom pada `googleplaystore.csv` | tidak (bukan data pribadi) | pertahankan | Setiap baris merekam metadata publik produk perangkat lunak (aplikasi di Google Play Store), bukan data individu/orang perorangan (tidak memuat nama orang, NIK, email, nomor telepon, alamat, maupun quasi-identifier individu). |

## Catatan tambahan

- Kolom `Size`, `Installs`, `Price`, `Reviews`, dan `Last Updated` terbaca sebagai teks (`object`) pada data mentah karena memuat satuan (`M`/`k`), simbol (`+`, `$`), pemisah ribuan (`,`), teks khusus (`Varies with device`), serta satu baris korup yang kolomnya bergeser.
- Nilai `'Varies with device'` pada `Size`, `Current Ver`, dan `Android Ver` merupakan nilai sandi (*placeholder*) yang berarti nilainya bergantung pada perangkat pengguna; pada tahap pembersihan M2 perlu diputuskan apakah diubah menjadi `NaN` disertai kolom penanda agar tidak tercampur dengan ukuran numerik.
- Baris duplikat muncul karena satu aplikasi yang sama kadang tercatat pada lebih dari satu kategori/pengambilan; penanganannya akan didokumentasikan pada `02_cleaning.ipynb` dan `cleaning_log.md`.
