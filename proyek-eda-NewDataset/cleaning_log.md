# Cleaning Log — Tim Yahoo

Sumber   : `googleplaystore.csv` (10841 baris × 13 kolom)  
Keluaran : `data_bersih.csv` (9659 baris × 21 kolom)

| # | Langkah | Baris/sel terdampak | Alasan | Baris sebelum | Baris sesudah |
|---|---------|---------------------|--------|---------------|---------------|
| 1 | Hapus baris tergeser kolom (Category == 1.9) | 1 | Data hasil scraping tergeser sehingga Category & Genres hilang serta Rating=19.0 mustahil (0,009% data) | 10841 | 10840 |
| 2 | Buang spasi awal/akhir pada kolom teks | 1 | Mencegah kategori atau nama App yang sama terpecah akibat spasi tersembunyi sebelum deduplikasi | 10840 | 10840 |
| 3 | Ubah placeholder Varies with device pada Size menjadi NaN + flag | 1695 | Nilai sandi teks tidak bisa dihitung numerik; dipisahkan ke kolom penanda size_varies agar jujur kosong | 10840 | 10840 |
| 4 | Konversi Reviews, Size_MB, Installs, Price, dan Last Updated ke tipe numerik/tanggal | 10840 | Mengaktifkan perhitungan statistik, korelasi, dan deret waktu dengan 0 kegagalan parsing | 10840 | 10840 |
| 5 | Hapus baris duplikat persis seluruh kolom | 483 | Baris identik 100% berasal dari pencatatan berulang; mempertahankan satu baris mencegah penghitungan ganda | 10840 | 10357 |
| 6 | Satukan duplikat nyaris berdasarkan App (ambil Reviews tertinggi) | 698 | Satu aplikasi tercatat di lebih dari satu kategori/snapshot dengan sedikit selisih Reviews; diambil snapshot termutakhir | 10357 | 9659 |
| 7 | Isi 1 nilai Type kosong menjadi Free berdasarkan Price == 0 | 1 | Satu-satunya aplikasi tanpa label Type (Command & Conquer: Rivals) memiliki Price=0 sehingga pasti gratis | 9659 | 9659 |
| 8 | Biarkan Rating kosong sebagai NaN + tambah penanda ada_rating | 1463 | Kekosongan Rating terbukti MAR kuat terhadap Reviews/Installs rendah (median 1 ulasan); imputasi global akan mendistorsi aplikasi baru | 9659 | 9659 |
| 9 | Tandai baris dengan Reviews > Installs (tidak menimpa nilai asli) | 11 | Tidak ada bukti apakah Installs terlambat diperbarui atau Reviews tidak wajar; penanda memungkinkan uji sensitivitas di M3 | 9659 | 9659 |
| 10 | Buat kolom turunan waktu dan transformasi log10 | 9659 | Memudahkan analisis deret waktu (update_year, update_month) serta eksplorasi variabel sangat miring (Reviews, Installs) | 9659 | 9659 |
