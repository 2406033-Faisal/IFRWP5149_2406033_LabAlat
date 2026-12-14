# LAPORAN SINGKAT PRAKTIKUM PERTEMUAN 09

**Topik:** Component Diagram: Dari Class dan Package ke Komponen Perangkat Lunak

**Dokumen:** `P09_2406096_Laporan_Singkat_v01.md`

## 1. IDENTITAS ATRIBUT & METADATA

| Atribut | Keterangan | 
| ----- | ----- | 
| **ID Artefak** | `LAB-P09-CMP` / `SIA-P09-CMP` | 
| **Judul** | Component Diagram: Dari Class dan Package ke Komponen Perangkat Lunak | 
| **Pertemuan** | 09 | 
| **Pembuat** | Isal (NIM: 2406096) | 
| **Sumber Kebutuhan** | LAB: Package `LabAlat` dan class `Peralatan`, `Peminjaman`, `Pengembalian` (Pertemuan 8), objek antarmuka `:Sistem Peminjaman` & method sequence (Pertemuan 7), Tabel skenario (Pertemuan 5) & SIA: Package `Akademik` dan class `Mahasiswa`, `Nilai Mata Kuliah` (Pertemuan 8), objek antarmuka `:Sistem Hasil Studi` sequence (Pertemuan 7), Tabel skenario (Pertemuan 5) | 
| **Kakas** | Draw.io & Markdown | 
| **Versi & Tanggal** | v01 — 14 Desember 2026 | 
| **Status** | Selesai | 

## 2. RINGKASAN HASIL DOKUMENTASI & DELIVERABLES

Pada Pertemuan 9, dilakukan pemodelan struktur komponen perangkat lunak (**Component Diagram**) menurut standar **OMG UML 2.5.1** yang diturunkan dari **package dan class diagram Pertemuan 8**, **objek antarmuka dan label pesan sequence diagram Pertemuan 7**, serta **tabel skenario Pertemuan 5** tanpa mengarang fungsi atau method baru. Seluruh artefak disusun pada folder `04_model_analisis/P09/` di dalam workspace `IFRWP5149_2406096_LabAlat/` versi `v01`.

### A. Deliverables Studi Kasus LAB (3 Tahap Component Diagram)

1. **`P09_2406096_LAB_component_tahap1_v01`** (Tahap 1)

   Menggambar tiga kotak komponen berjajar dari kiri ke kanan: `Antarmuka Peminjaman` (sumber: objek antarmuka `:Sistem Peminjaman` sequence Pertemuan 7), `Pengelola Peminjaman` (isi class: `Peminjaman` dan `Pengembalian`, package `LabAlat`), dan `Pengelola Peralatan` (isi class: `Peralatan`, package `LabAlat`). Setiap komponen ditulis dengan stereotype `<<component>>`, nama komponen, dan ikon komponen di kanan atas.

2. **`P09_2406096_LAB_component_tahap2_v01`** (Tahap 2)

   Menambahkan bola *provided interface* dan soket *required interface* di antara komponen yang berhubungan: `Layanan Peminjaman` (operasi: `ajukan()`, `prosesKeputusan()`, `catatPengembalian()`) antara `Antarmuka Peminjaman` dan `Pengelola Peminjaman`, serta `Layanan Peralatan` (operasi: `tambah()`, `ubah()`, `hapus()`, `periksaKetersediaan()`, `periksaKondisi()`) antara `Pengelola Peminjaman` dan `Pengelola Peralatan`.

3. **`P09_2406096_LAB_component_v01`** (Tahap 3 / Final)

   Menghubungkan setiap soket ke bola dengan *assembly connector*, menambahkan *port* sebagai kotak kecil pada batas kiri `Pengelola Peminjaman` yang dilalui garis `Layanan Peminjaman`, serta menggambar dua panah putus-putus `<<dependency>>` dari komponen pemakai ke komponen penyedia (`Antarmuka Peminjaman` $\rightarrow$ `Pengelola Peminjaman` dan `Pengelola Peminjaman` $\rightarrow$ `Pengelola Peralatan`), lengkap dengan catatan desain.

### B. Deliverables Tugas SIA (1 Component Diagram)

1. **`P09_2406096_SIA_component_v01`**

   Component Diagram SIA yang terdiri atas tiga komponen: `Antarmuka Hasil Studi` (sumber: `:Sistem Hasil Studi` sequence Pertemuan 7; membutuhkan `Layanan Nilai`), `Pengelola Nilai` (isi class: `Nilai Mata Kuliah`, package `Akademik`; menyediakan `Layanan Nilai` dan membutuhkan `Layanan Mahasiswa`), serta `Pengelola Mahasiswa` (isi class: `Mahasiswa`, package `Akademik`; menyediakan `Layanan Mahasiswa`). Operasi interface sama persis dengan method Pertemuan 8: `inputNilai(nilai: int)` dan `publikasikan()` pada `Layanan Nilai`, serta `tambah()`, `ubah()`, dan `hapus()` pada `Layanan Mahasiswa`. Dilengkapi *assembly connector*, *port* pada batas komponen `Pengelola Nilai`, dua `<<dependency>>` dari pemakai ke penyedia, serta catatan bahwa `KHS` bukan komponen dan `Kalender Akademik` tetap keputusan terbuka.

### C. Ringkasan Keputusan Pengelompokan, Interface, dan Dependensi

| Unsur | Nama / Pasangan | Jenis / Isi | Alasan Singkat | 
| ----- | ----- | ----- | ----- | 
| **Komponen LAB 1** | `Antarmuka Peminjaman` | Membutuhkan `Layanan Peminjaman` | Antarmuka adalah titik masuk pemakai pada sequence Pertemuan 7, sehingga berdiri sendiri tanpa memuat class domain | 
| **Komponen LAB 2** | `Pengelola Peminjaman` | Class `Peminjaman` & `Pengembalian` (`LabAlat`) | `Pengembalian` terikat *composition* pada `Peminjaman`, sehingga keduanya satu kesatuan tanggung jawab pengelolaan peminjaman | 
| **Komponen LAB 3** | `Pengelola Peralatan` | Class `Peralatan` (`LabAlat`) | `Peralatan` berdiri mandiri di luar transaksi peminjaman dan dikelola tersendiri sebagai penyedia layanan alat | 
| **Komponen SIA 1** | `Antarmuka Hasil Studi` | Membutuhkan `Layanan Nilai` | Titik masuk interaksi aktor dari objek `:Sistem Hasil Studi` pada sequence Pertemuan 7 | 
| **Komponen SIA 2** | `Pengelola Nilai` | Class `Nilai Mata Kuliah` (`Akademik`) | Mengelola input dan publikasi nilai mata kuliah secara khusus | 
| **Komponen SIA 3** | `Pengelola Mahasiswa` | Class `Mahasiswa` (`Akademik`) | Menyimpan data induk mahasiswa dan tetap bermakna tanpa data nilai | 
| **Dependency LAB** | `Antarmuka Peminjaman` $\rightarrow$ `Pengelola Peminjaman` $\rightarrow$ `Pengelola Peralatan` | `<<dependency>>` | Pemakai membutuhkan layanan penyedia (`ajukan()`, `prosesKeputusan()`, `catatPengembalian()`, serta `periksaKetersediaan()`, `periksaKondisi()`) | 
| **Dependency SIA** | `Antarmuka Hasil Studi` $\rightarrow$ `Pengelola Nilai` $\rightarrow$ `Pengelola Mahasiswa` | `<<dependency>>` | `:Sistem Hasil Studi` memanggil `inputNilai(nilai: int)` & `publikasikan()`, dan nilai terikat association 1 ke `Mahasiswa` | 

## 3. CHECKLIST EVALUASI & KONSISTENSI MODEL (BAGIAN C.4)

| Indikator Penilaian | Kriteria | LAB | SIA | 
| ----- | ----- | ----- | ----- | 
| **Ketertelusuran Komponen** | Setiap komponen tertelusur ke package/class Pertemuan 8 atau objek antarmuka sequence Pertemuan 7 tanpa fungsi baru (Indikator 9.1) | ✓ | ✓ | 
| **Identitas Komponen** | Ditulis dengan stereotype `<<component>>`, nama komponen, ikon komponen, dan isi class/sumber dokumennya (Indikator 9.1) | ✓ | ✓ | 
| **Alasan Pengelompokan** | Pengelompokan class ke dalam komponen mempunyai alasan tertulis yang tertelusur ke tanggung jawab class pada dokumen (Indikator 9.1) | ✓ | ✓ | 
| **Notasi Interface** | *Provided interface* digambar sebagai bola dan *required interface* sebagai soket dengan nama interface sama persis (Indikator 9.1) | ✓ | ✓ | 
| **Kesamaan Operasi Interface** | Operasi interface sama persis dengan nama method class Pertemuan 8, termasuk parameter `inputNilai(nilai: int)` pada SIA (Indikator 9.1) | ✓ | ✓ | 
| **Assembly Connector** | Menghubungkan setiap soket ke bola pasangannya tanpa soket yang menggantung (Indikator 9.2) | ✓ | ✓ | 
| **Dependency** | Digambar putus-putus berlabel `<<dependency>>` dari komponen pemakai ke komponen penyedia beserta alasan tertulis (Indikator 9.2) | ✓ | ✓ | 
| **Port** | Digambar sebagai kotak kecil pada batas komponen penyedia utama dan dilalui garis interface yang bersangkutan (Indikator 9.2) | ✓ | ✓ | 
| **Larangan Komponen Dokumen** | Bukti Pengajuan, Laporan Peminjaman, dan KHS tidak digambar sebagai komponen; Kalender Akademik tidak digambar pada SIA (Indikator 9.1) | ✓ | ✓ | 
| **Larangan Notasi Deployment** | Artifact, manifestation, dan delegation connector tidak digambar pada diagram final pertemuan ini (Indikator 9.1 & 9.2) | ✓ | ✓ | 
| **Struktur Berkas & Ekspor** | Disimpan pada `04_model_analisis/P09/` dalam format `.drawio` dan `.png` sesuai penamaan resmi | ✓ | ✓ | 

## 4. LOGBOOK PEMERIKSAAN & PERBAIKAN MODEL (LANGKAH 5 & TUGAS SIA)

### 1. Perbaikan Component Diagram (LAB & SIA)

| Aspek Pemeriksaan | Temuan Awal | Perbaikan yang Dilakukan | 
| ----- | ----- | ----- | 
| **Tata Letak SIA** | Tiga komponen berjajar 1 baris horizontal terlalu memanjang ke samping | Diubah menjadi tata letak pola L (2 tingkat): `Antarmuka Hasil Studi` dan `Pengelola Nilai` di baris atas, `Pengelola Mahasiswa` di bawah `Pengelola Nilai`, serta catatan di kiri bawah | 
| **Penempatan Port** | Port perlu menempel tepat pada batas komponen penyedia utama dan dilalui garis interface | Memastikan kotak kecil port menempel tepat di batas kiri `Pengelola Peminjaman` (LAB) dan batas kiri `Pengelola Nilai` (SIA) pada titik garis `Layanan Peminjaman` / `Layanan Nilai` | 
| **Penamaan Berkas** | Berkas awal menggunakan nama `v02` untuk SIA | Menyesuaikan nama berkas resmi menjadi `P09_2406096_LAB_component_v01.drawio` dan `P09_2406096_SIA_component_v01.drawio` | 

### 2. Pemeriksaan Component Diagram LAB (Langkah 5)

* Memastikan hanya ada tiga komponen (`Antarmuka Peminjaman`, `Pengelola Peminjaman`, `Pengelola Peralatan`) dan tidak ada komponen dokumen keluaran seperti Bukti Pengajuan atau Laporan Peminjaman.

* Memastikan seluruh operasi interface (`ajukan()`, `prosesKeputusan()`, `catatPengembalian()`, `tambah()`, `ubah()`, `hapus()`, `periksaKetersediaan()`, `periksaKondisi()`) menggunakan tanda kurung `()` dan nama yang identik dengan Pertemuan 8 (tidak mengubah `catatPengembalian()` menjadi `catatPengembalianPeralatan()`).

* Memastikan arah kedua panah `<<dependency>>` mengarah dari pemakai ke penyedia (`Antarmuka Peminjaman` $\rightarrow$ `Pengelola Peminjaman` $\rightarrow$ `Pengelola Peralatan`).

### 3. Pemeriksaan Component Diagram SIA (Langkah 5 & 6)

* Memastikan `KHS` tidak digambar sebagai komponen karena merupakan dokumen keluaran hasil baca atas `Mahasiswa` dan `Nilai Mata Kuliah`.

* Memastikan `Kalender Akademik` tetap menjadi keputusan terbuka dan tidak digambar sebagai komponen.

* Memastikan parameter pada `inputNilai(nilai: int)` ditulis lengkap pada `Layanan Nilai`, serta tidak ada artifact, manifestation, maupun delegation connector.

### 4. Catatan Konsistensi dengan Pertemuan 7 dan Pertemuan 8

* Nama objek antarmuka `:Sistem Peminjaman` (LAB) dan `:Sistem Hasil Studi` (SIA) pada sequence diagram Pertemuan 7 diturunkan langsung menjadi komponen `Antarmuka Peminjaman` dan `Antarmuka Hasil Studi`.

* Seluruh operasi pada *provided interface* konsisten 100% dengan method class pada Pertemuan 8, tanpa mengarang method baru.

## 📦 BERKAS DIAGRAM & WORKSPACE COMPLETE

Seluruh berkas diagram dalam format `.drawio` dan `.png` tersusun pada direktori:

```text
IFRWP5149_2406096_LabAlat/
└── 04_model_analisis/
    └── P09/
        ├── LAB/
        │   └── P09_2406096_LAB_component_v01.drawio (.png)
        └── SIA/
            └── P09_2406096_SIA_component_v01.drawio (.png)
```