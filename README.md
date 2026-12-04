# Manufacturing-Process-Volume-1
Media pembelajaran interaktif proses manufaktur pertemuan 1–15, mengintegrasikan materi teknis, studi kasus, parameter proses, dan simulasi 3D untuk meningkatkan kompetensi rekayasa manufaktur mahasiswa.
from pathlib import Path

readme = r"""# Advanced Manufacturing Lab – Interactive Learning Module

**Pengembang:** Johan Alfian Pradana  
**Program Studi:** D-IV Teknologi Rekayasa Manufaktur  
**Cakupan:** Pertemuan 1–15  
**Platform:** HTML, CSS, JavaScript, Three.js  
**Bahasa:** Indonesia

## Deskripsi

Advanced Manufacturing Lab merupakan media pembelajaran interaktif berbasis web untuk mendukung perkuliahan proses manufaktur. Repository ini mengintegrasikan materi teknis pertemuan 1–15, studi kasus, parameter proses, evaluasi pembelajaran, dan visualisasi simulasi 3D konseptual.

Materi disusun mengikuti urutan pembelajaran pada roadmap RPS. Mahasiswa dapat memilih pertemuan, membaca uraian teknis, mempelajari parameter proses, mengerjakan studi kasus, dan mengamati visualisasi proses manufaktur.

## Cakupan Materi

| Pertemuan | Pokok bahasan |
|---|---|
| 1 | Karakteristik dan sifat material |
| 2 | Solidifikasi pada pengecoran logam |
| 3 | Perpindahan panas pada pengecoran |
| 4 | Mekanika pemotongan material |
| 5 | Parameter pemesinan dan produktivitas |
| 6 | Kualitas produk dan kinerja proses pemesinan |
| 7 | Prinsip pengelasan dan metalurgi sambungan |
| 8 | Evaluasi Tengah Semester: integrasi materi pertemuan 1–7 |
| 9 | Bulk forming dan sheet metal forming |
| 10 | Deformasi plastis dan kriteria kegagalan luluh |
| 11 | Sheet forming: geometri, cacat, dan efisiensi |
| 12 | Additive Manufacturing: dasar, klasifikasi, dan pemilihan proses |
| 13 | Vat Photopolymerization, Powder Bed Fusion, dan Material Extrusion |
| 14 | Direct Energy Deposition dan laser-based manufacturing |
| 15 | Evaluasi teknologi Additive Manufacturing dan laser-based manufacturing |

## Fitur Utama

- **Materi pertemuan 1–15:** uraian teknis, studi kasus, parameter analisis, dan keluaran pembelajaran.
- **Roadmap pembelajaran:** ringkasan keterkaitan pertemuan dengan kelompok Sub-CPMK.
- **Interactive 3D Process Lab:** visualisasi kinematik-konseptual proses manufaktur.
- **Kontrol simulasi:** menjalankan, menghentikan, mengatur ulang, dan memutar tampilan model.
- **AM Lab:** sub-laboratorium untuk tujuh kategori Additive Manufacturing dengan parameter khusus.
- **Bahan ajar Additive Manufacturing:** materi lengkap yang dapat dibuka dari bagian pertemuan 12–15.
- **Studi kasus dan ruang jawaban:** mendukung diskusi, latihan analisis, dan pembelajaran mandiri.
- **Audit kesesuaian sumber:** menjelaskan bagian materi yang didukung langsung oleh PDF rujukan dan bagian yang memerlukan referensi tambahan.

## Klasifikasi Additive Manufacturing

Modul menggunakan tujuh kategori proses Additive Manufacturing sebagaimana dirangkum dalam sumber ASTM pada bahan ajar:

1. Powder Bed Fusion (PBF)
2. Directed Energy Deposition (DED)
3. Material Extrusion (MEX)
4. Vat Photopolymerization (VPP)
5. Binder Jetting (BJ)
6. Material Jetting (MJ)
7. Sheet Lamination (SHL)

Pembahasan teknis yang lebih mendalam dalam bahan rujukan difokuskan pada Vat Photopolymerization, Powder Bed Fusion, Direct Energy Deposition, dan Material Extrusion. Tiga kategori lainnya disajikan pada tingkat klasifikasi dan perbandingan sesuai cakupan sumber.

## Sumber Referensi Utama

Materi Additive Manufacturing pada pertemuan 12–15 mengacu pada:

Zhao, X., Asad, W., Majumder, S., & Zhu, C. (2025). *Principles of Advanced Manufacturing for Engineers*. Clemson University, Manufacturing SCALE imprint. Chapter 4: “Additive Manufacturing Processes”, pp. 124–165.

Bab tersebut menjadi dasar pembahasan definisi dan klasifikasi AM, sejarah perkembangan, perbandingan proses manufaktur, Vat Photopolymerization, Powder Bed Fusion, Direct Energy Deposition, dan Material Extrusion.

**Catatan cakupan sumber:** PDF Chapter 4 tersebut tidak membahas seluruh topik pertemuan 1–11. Materi pada pertemuan tersebut mengikuti struktur roadmap pembelajaran dan perlu didukung oleh referensi mata kuliah yang relevan. Pembahasan laser cutting, laser welding, dan surface modification pada pertemuan 14–15 merupakan perluasan materi; jangan menganggap seluruh detail topik tersebut berasal dari Chapter 4.

## Cara Menjalankan

### Opsi 1 – Menjalankan secara lokal

1. Unduh atau clone repository.
2. Pastikan file HTML utama tersedia.
3. Buka file HTML menggunakan browser modern, seperti Google Chrome, Microsoft Edge, atau Firefox.
4. Pilih pertemuan atau bagian laboratorium melalui navigasi halaman.
5. Pada bagian 3D Process Lab, tekan tombol **Jalankan Simulasi**.
6. Gunakan mouse untuk mengorbit model dan scroll untuk memperbesar atau memperkecil tampilan.

### Opsi 2 – Menggunakan GitHub Pages

1. Unggah file HTML utama dan README ke repository GitHub.
2. Buka **Settings → Pages**.
3. Pada bagian **Build and deployment**, pilih **Deploy from a branch**.
4. Pilih branch utama, misalnya `main`, dan folder `/ (root)`.
5. Simpan pengaturan dan tunggu proses deployment.
6. Buka URL GitHub Pages yang diberikan GitHub.

Agar halaman utama repository langsung terbuka, ubah nama file HTML utama menjadi `index.html` sebelum mengaktifkan GitHub Pages.

## Struktur Repository yang Disarankan

```text
advanced-manufacturing-lab/
├── index.html
├── README.md
└── assets/
    ├── images/
    └── references/
```

Jika seluruh visual, CSS, dan JavaScript masih tertanam di dalam satu file HTML, folder `assets/` bersifat opsional. Struktur di atas dapat dikembangkan ketika proyek dipisahkan menjadi beberapa berkas.

## Persyaratan Teknis

- Browser modern dengan dukungan JavaScript.
- Koneksi internet diperlukan apabila library Three.js dimuat melalui CDN.
- JavaScript harus diaktifkan pada browser.
- Tampilan responsif untuk desktop dan perangkat dengan layar lebih kecil.

## Catatan Validitas Simulasi

Visualisasi 3D dalam modul ini digunakan untuk menjelaskan urutan kerja, gerakan relatif komponen, dan prinsip kinematika proses secara konseptual. Visualisasi tersebut **bukan** hasil simulasi numerik tervalidasi seperti Finite Element Analysis (FEA), Computational Fluid Dynamics (CFD), thermal solver, atau model prediksi kualitas berbasis data mesin.

Nilai parameter yang ditampilkan pada simulator merupakan parameter pembelajaran. Nilai tersebut tidak boleh langsung digunakan sebagai rekomendasi setting produksi tanpa verifikasi terhadap spesifikasi mesin, material, tooling, standar keselamatan, dan prosedur industri.

## Tujuan Pembelajaran

Setelah menggunakan modul ini, mahasiswa diharapkan mampu:

- Mengidentifikasi karakteristik material dan keterkaitannya dengan proses manufaktur.
- Menjelaskan mekanisme utama pengecoran, pemesinan, pengelasan, dan pembentukan material.
- Menganalisis pengaruh parameter proses terhadap kualitas, produktivitas, dan potensi cacat.
- Membandingkan teknologi manufaktur konvensional dan advanced manufacturing.
- Menjelaskan prinsip serta klasifikasi Additive Manufacturing.
- Mengevaluasi pemilihan proses berdasarkan material, geometri, kualitas, biaya, dan efisiensi.
- Menyampaikan rekomendasi teknis berdasarkan analisis kasus dan parameter proses.

## Penggunaan Akademik

Modul ini ditujukan untuk kegiatan pembelajaran, demonstrasi konsep, latihan analisis, dan pengayaan praktikum. Dosen dan mahasiswa disarankan tetap merujuk pada buku teks, standar teknis, datasheet material, manual mesin, serta prosedur keselamatan yang berlaku.

## Lisensi dan Atribusi

Materi dan source code dalam repository ini disediakan untuk tujuan pendidikan. Jika repository dikembangkan atau didistribusikan ulang, pertahankan atribusi pengembang dan cantumkan sumber ilmiah yang digunakan. Hak cipta atas buku, standar, dan referensi eksternal tetap berada pada pemilik masing-masing.

---

**Advanced Manufacturing Lab**  
*Interactive learning media for manufacturing engineering.*
"""

path = Path("/mnt/data/README_Advanced_Manufacturing_Lab.md")
path.write_text(readme, encoding="utf-8")
print(f"README berhasil dibuat: {path.name} ({path.stat().st_size:,} bytes)")
