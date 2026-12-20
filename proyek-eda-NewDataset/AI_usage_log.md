# AI Usage Log

Wajib diisi sesuai kebijakan mata kuliah. Catat **setiap** penggunaan AI generatif
selama proyek berlangsung, termasuk yang hasilnya akhirnya tidak dipakai.

Tiga hal yang perlu diingat:

1. AI **boleh** dipakai untuk membantu menulis dan men-debug kode, mencari referensi
   fungsi, serta memperbaiki bahasa laporan.
2. Setiap angka, grafik, dan klaim **wajib dapat direproduksi dari kode tim**.
   Kesalahan yang berasal dari keluaran AI tetap menjadi tanggung jawab tim.
3. AI **tidak boleh** dipakai saat kuis, tes UTS, dan oral defense.

---

| # | Tanggal | Anggota | Alat | Tujuan | Prompt utama (ringkas) | Bagian yang dihasilkan / diubah | Diverifikasi? |
|---|---------|---------|------|--------|------------------------|----------------------------------|---------------|
| 1 | 2026-12-17 | Abdul Basith Hilmy (0110225088) | Antigravity AI | Memetakan alur mata kuliah P01–P14 & memilih dataset Kaggle sesuai kriteria M1–M5 | "Rekomendasi dataset teknologi dari Kaggle >= 1000 baris dan masih kotor sesuai Panduan Project EDA" | Pemilihan kandidat dataset *Google Play Store Apps*, pengisian `README.md`, `data_dictionary.md`, dan `Proposal_M1_Tim_Yahoo.docx` | Ya — diverifikasi dari file asli `data/raw/googleplaystore.csv` (`10.841 × 13`) dan `reports/license.txt` (CC BY 3.0) |
| 2 | 2026-12-17 | Abdul Basith Hilmy (0110225088) & Umar Abdul Aziz Rabbani (0110225117) | Antigravity AI | Mengisi dan mengeksekusi pipeline proyek M2, M3, M5 serta menyusun laporan `.docx` dan panduan KNIME P10/M4 | "Lanjutkan eksekusi semua notebook proyek pada dataset Google Play Store, susun laporan M2 dan M5 dalam format docx, dan buat panduan KNIME untuk P10–P11/M4" | `notebooks/01_quality.ipynb` s.d. `05_advanced.ipynb`, `data/processed/data_bersih.csv`, `cleaning_log.md`, `reports/M2_Data_Quality_Report_Tim_Yahoo.docx`, `reports/M5_Laporan_Akhir_EDA_Tim_Yahoo.docx`, `knime/PANDUAN_Workflow_M4_GooglePlayStore.md`, dan `P10/report/Panduan_Langkah_KNIME_P10.md` | Ya — seluruh 5 notebook dieksekusi tanpa error via `nbclient`; seluruh angka dan grafik `.docx` dicocokkan langsung dengan output notebook |
| 3 | 2026-12-19 s.d. 2026-12-20 | Abdul Basith Hilmy (0110225088) & Umar Abdul Aziz Rabbani (0110225117) | Antigravity AI | Troubleshooting konfigurasi KNIME P10 & M4, penyusunan Catatan Perbandingan M4, serta finalisasi Slide M3, Slide M5, dan kelengkapan identitas M1–M5 | "Bantu susun langkah KNIME P10 & M4, cek hasil Oracle, lalu lengkapi laporan M4, slide M3 & M5, dan README identitas tim 3:1" | `P10/report/P10_Oracle_Python_Selesai.ipynb`, `reports/M4_Catatan_Perbandingan_Python_KNIME_Tim_Yahoo.docx`, `reports/Slide_Progres_M3_Tim_Yahoo.pptx`, `reports/Slide_Presentasi_Akhir_M5_Tim_Yahoo.pptx`, serta pembaruan final `README.md`, `Proposal_M1`, `M2`, dan `M5` | Ya — workflow P10 diuji via `P10_Oracle_Python_Selesai.ipynb` (`0` selisih, 13/13 OK, 5/5 BENAR); angka M4 dibandingkan langsung dengan output KNIME (`m4_google_play_store.knwf`) dan Python (`data_bersih.csv`) |

---

## Verifikasi

Kolom terakhir bukan formalitas. Tuliskan **bagaimana** Anda memverifikasinya,
bukan sekadar "ya". Keluaran AI yang dipakai tanpa diperiksa adalah risiko
terbesar terhadap dimensi *ketepatan implementasi* dan *reproduktibilitas*.

## Kami yg bertindak :

Saya Abdul Basith Hilmy dengan kesadaran penuh memcatat histori penggunaan AI saya. karna kami melakukan kesalahan di awal yg menggunakan dataset tidak sampai 100 sehingga tidak dapat berjalan nya seluruh project, maka dari itu kami membuat ulang dari awal dengan dataset baru agar dapat berjalannya project hingga akhir. kami mengaku dengan mengulang nya project dari awal dan dengan waktu yg singkat, kami banyak menggunakan AI Gemini Antigravity. Dengan tanggung jawab, kami tetap mengecek seluruh file. Terimakasih.