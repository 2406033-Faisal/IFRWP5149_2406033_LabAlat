# LAPORAN SINGKAT PRAKTIKUM PERTEMUAN 10

**Topik:** Deployment Diagram: Dari Komponen ke Lingkungan Implementasi

**Dokumen:** `P10_2406096_Laporan_Singkat_v01.md`

## 1. IDENTITAS ATRIBUT & METADATA

| Atribut | Keterangan | 
| ----- | ----- | 
| **ID Artefak** | `LAB-P10-DEP` / `SIA-P10-DEP` | 
| **Judul** | Deployment Diagram: Dari Komponen ke Lingkungan Implementasi | 
| **Pertemuan** | 10 | 
| **Pembuat** | Isal (NIM: 2406096) | 
| **Sumber Kebutuhan** | LAB: Component diagram dan interface LAB (Pertemuan 9), class diagram dan package `LabAlat` (Pertemuan 8) & SIA: Component diagram dan interface SIA (Pertemuan 9), class diagram dan package `Akademik` (Pertemuan 8) | 
| **Kakas** | Draw.io & Markdown | 
| **Versi & Tanggal** | v01 — 21 Desember 2026 | 
| **Status** | Selesai | 

## 2. RINGKASAN HASIL DOKUMENTASI & DELIVERABLES

Pada Pertemuan 10, dilakukan pemodelan lingkungan implementasi (**Deployment Diagram**) menurut standar **OMG UML 2.5.1** yang diturunkan langsung dari **component diagram Pertemuan 9** tanpa menambahkan komponen, interface, atau fungsi baru. Seluruh artefak disusun pada folder `04_model_analisis/P10/` di dalam workspace `IFRWP5149_2406096_LabAlat/` versi `v01`.

### A. Deliverables Studi Kasus LAB (Deployment Diagram Final)

1. **`P10_2406096_LAB_deployment_v01`**

   Tiga node berjajar dari kiri ke kanan mengikuti arah dependensi komponen Pertemuan 9: `<<device>> Perangkat Pengguna`, `Server Aplikasi` (memuat `<<executionEnvironment>> Lingkungan Eksekusi Aplikasi`), dan `Server Basis Data` (contoh keputusan desain, tidak wajib). Memuat empat artifact tanpa ekstensi berkas karangan: `Artifact Antarmuka Peminjaman` (`<<manifest>>` $\rightarrow$ `Antarmuka Peminjaman`), `Artifact Layanan Peminjaman` (`<<manifest>>` $\rightarrow$ `Pengelola Peminjaman`), `Artifact Layanan Peralatan` (`<<manifest>>` $\rightarrow$ `Pengelola Peralatan`), dan `Artifact Basis Data LabAlat (contoh keputusan desain)` (tidak memanifestasikan komponen Pertemuan 9). Setiap artifact memiliki panah `<<deploy>>` ke batas node penampungnya, serta dua garis `jalur komunikasi` generik antar node.

### B. Deliverables Tugas SIA (Deployment Diagram Final)

1. **`P10_2406096_SIA_deployment_v01`**

   Tiga node berjajar dari kiri ke kanan mengikuti arah dependensi komponen SIA Pertemuan 9: `<<device>> Perangkat Pengguna`, `Server Aplikasi` (memuat `<<executionEnvironment>> Lingkungan Eksekusi Aplikasi`), dan `Server Basis Data` (contoh keputusan desain, tidak wajib). Memuat artifact tanpa ekstensi berkas karangan: `Artifact Antarmuka Hasil Studi` (`<<manifest>>` $\rightarrow$ `Antarmuka Hasil Studi`), `Artifact Layanan Nilai` (`<<manifest>>` $\rightarrow$ `Pengelola Nilai`), `Artifact Layanan Mahasiswa` (`<<manifest>>` $\rightarrow$ `Pengelola Mahasiswa`), serta `Artifact Basis Data SIA (contoh keputusan desain)`. Setiap artifact dilengkapi panah `<<deploy>>` ke batas node penampungnya, catatan alasan penempatan tertulis di dalam setiap node, dua `jalur komunikasi` generik antar node, serta catatan bahwa `KHS` bukan artifact dan `Kalender Akademik` tetap keputusan terbuka.

### C. Ringkasan Pemetaan Komponen ke Artifact dan Node

| Kasus | Komponen Pertemuan 9 | Artifact | Node Penampung | Alasan Singkat | 
| ----- | ----- | ----- | ----- | ----- | 
| **LAB** | `Antarmuka Peminjaman` | `Artifact Antarmuka Peminjaman` | `<<device>> Perangkat Pengguna` | Titik masuk pemakai pada sequence Pertemuan 7; ditempatkan pada perangkat pemakai (keputusan desain contoh) | 
| **LAB** | `Pengelola Peminjaman` | `Artifact Layanan Peminjaman` | `Server Aplikasi` (`Lingkungan Eksekusi Aplikasi`) | Menyediakan `Layanan Peminjaman` bagi antarmuka, sehingga dijalankan pada node penyedia layanan | 
| **LAB** | `Pengelola Peralatan` | `Artifact Layanan Peralatan` | `Server Aplikasi` (`Lingkungan Eksekusi Aplikasi`) | Menyediakan `Layanan Peralatan` bagi `Pengelola Peminjaman`; digabung pada server aplikasi yang sama | 
| **LAB** | Tidak ada komponen | `Artifact Basis Data LabAlat` | `Server Basis Data` *(opsional)* | Contoh keputusan desain karena dokumen tidak menetapkan penyimpanan persisten; tidak memanifestasikan komponen P09 | 
| **SIA** | `Antarmuka Hasil Studi` | `Artifact Antarmuka Hasil Studi` | `<<device>> Perangkat Pengguna` | Titik masuk interaksi aktor dari `:Sistem Hasil Studi`; penempatan pada perangkat pemakai adalah keputusan desain contoh | 
| **SIA** | `Pengelola Nilai` | `Artifact Layanan Nilai` | `Server Aplikasi` (`Lingkungan Eksekusi Aplikasi`) | Menyediakan `Layanan Nilai` untuk komponen antarmuka, sehingga dijalankan pada node penyedia layanan | 
| **SIA** | `Pengelola Mahasiswa` | `Artifact Layanan Mahasiswa` | `Server Aplikasi` (`Lingkungan Eksekusi Aplikasi`) | Menyediakan `Layanan Mahasiswa` untuk `Pengelola Nilai`; dijalankan pada server aplikasi yang sama | 
| **SIA** | Tidak ada komponen | `Artifact Basis Data SIA` | `Server Basis Data` *(opsional)* | Contoh keputusan desain karena dokumen tidak menetapkan penyimpanan persisten; tidak wajib digambar | 

## 3. CHECKLIST EVALUASI & KONSISTENSI MODEL (BAGIAN C.4)

| Indikator Penilaian | Kriteria | LAB | SIA | 
| ----- | ----- | ----- | ----- | 
| **Manifestation Artifact** | Setiap artifact tertelusur ke komponen Pertemuan 9 dengan `<<manifest>>`, kecuali artifact basis data contoh (Indikator 10.1) | ✓ | ✓ | 
| **Deployment Relation** | Setiap artifact ditempatkan pada node dengan `<<deploy>>` dan alasan tertulis untuk setiap penempatan (Indikator 10.1) | ✓ | ✓ | 
| **Notasi Node & Environment** | Node, `<<device>>`, dan `<<executionEnvironment>>` digambar dengan notasi benar dan nama ditandai keputusan desain (Indikator 10.1) | ✓ | ✓ | 
| **Penamaan Artifact** | Nama artifact ditulis tanpa ekstensi berkas karangan dan tanpa nama produk yang tidak ditetapkan dokumen (Indikator 10.1) | ✓ | ✓ | 
| **Communication Path** | Menghubungkan node pemakai ke node penyedia mengikuti arah dependensi P09 dengan label generik (Indikator 10.2) | ✓ | ✓ | 
| **Konsistensi Topologi** | Lingkungan implementasi konsisten dengan skenario dan komponen Pertemuan 9 sendiri beserta alasan tertulis (Indikator 10.2) | ✓ | ✓ | 
| **Node Basis Data Opsional** | Node dan artifact basis data ditandai contoh keputusan desain dan tidak dipaksakan sebagai kewajiban (Indikator 10.2) | ✓ | ✓ | 
| **Larangan Artifact & Node** | Bukti Pengajuan, Laporan Peminjaman, dan KHS tidak digambar sebagai artifact; Kalender Akademik tidak digambar sebagai artifact atau node pada SIA (Indikator 10.1) | ✓ | ✓ | 
| **Struktur Berkas & Ekspor** | Nama berkas dan folder penyimpanan sesuai pola P10, serta ekspor `.png` menyertai setiap berkas `.drawio` | ✓ | ✓ | 

## 4. LOGBOOK PEMERIKSAAN & PERBAIKAN MODEL (LANGKAH 5–7 & TUGAS SIA)

### 1. Perbaikan Deployment Diagram (LAB & SIA)

| Aspek Pemeriksaan | Temuan Awal | Perbaikan yang Dilakukan | 
| ----- | ----- | ----- | 
| **Tata Letak Node SIA** | Versi awal disusun vertikal dari atas ke bawah | Disusun ulang menjadi **horizontal kiri ke kanan** (`Perangkat Pengguna` $\rightarrow$ `Server Aplikasi` $\rightarrow$ `Server Basis Data`) mengikuti `Langkah 2` dan `Gambar 10.2` | 
| **Alasan Penempatan Tertulis** | `Server Aplikasi` pada SIA belum memuat catatan alasan penempatan di dalam diagram | Menambahkan teks alasan penempatan langsung di dalam setiap node (`Perangkat Pengguna`, `Server Aplikasi`, dan `Server Basis Data`) | 
| **Catatan Larangan SIA** | Perlu penegasan tertulis terkait `KHS` dan `Kalender Akademik` | Menambahkan kotak catatan ketertelusuran dan larangan di bagian bawah diagram sesuai `Tabel 10.3` dan `Checklist C.4` | 

### 2. Pemeriksaan Deployment Diagram LAB (Langkah 5–7)

* Memastikan ketiga artifact utama (`Artifact Antarmuka Peminjaman`, `Artifact Layanan Peminjaman`, `Artifact Layanan Peralatan`) masing-masing memiliki panah `<<manifest>>` 1-berbanding-1 ke komponen Pertemuan 9 di bawahnya.

* Memastikan seluruh artifact memiliki panah `<<deploy>>` eksplisit ke batas node yang menampungnya.

* Memastikan `Server Basis Data` dan `Artifact Basis Data LabAlat` ditandai sebagai **contoh keputusan desain (tidak wajib)** tanpa `<<manifest>>`, serta tidak ada nama produk DBMS, ekstensi berkas, atau protokol karangan.

* Memastikan `Bukti Pengajuan` dan `Laporan Peminjaman` tidak digambar sebagai artifact.

### 3. Pemeriksaan Deployment Diagram SIA (Langkah 5 & 6)

* Memastikan `Artifact Antarmuka Hasil Studi`, `Artifact Layanan Nilai`, dan `Artifact Layanan Mahasiswa` masing-masing terhubung `<<manifest>>` ke komponen SIA Pertemuan 9 yang sama persis.

* Memastikan `KHS` tidak digambar sebagai artifact karena merupakan dokumen keluaran hasil baca atas data `Mahasiswa` dan `Nilai Mata Kuliah`.

* Memastikan `Kalender Akademik` tetap keputusan terbuka dan tidak digambar sebagai artifact atau node.

* Memastikan nama node, artifact, lingkungan eksekusi, dan label `jalur komunikasi` bersifat generik tanpa ekstensi berkas atau nama produk/protokol karangan.

### 4. Catatan Konsistensi dengan Pertemuan 8 dan Pertemuan 9

* Komponen pada deployment diagram Pertemuan 10 identik 100% dengan komponen Pertemuan 9 (`Antarmuka Peminjaman`, `Pengelola Peminjaman`, `Pengelola Peralatan` pada LAB; `Antarmuka Hasil Studi`, `Pengelola Nilai`, `Pengelola Mahasiswa` pada SIA).

* Tidak ada perubahan isi pada berkas Pertemuan 8 dan Pertemuan 9.

## 📦 BERKAS DIAGRAM & WORKSPACE COMPLETE

Seluruh berkas diagram dalam format `.drawio` dan `.png` tersusun pada direktori:

```text
IFRWP5149_2406096_LabAlat/
└── 04_model_analisis/
    └── P10/
        ├── LAB/
        │   └── P10_2406096_LAB_deployment_v01.drawio (.png)
        └── SIA/
            └── P10_2406096_SIA_deployment_v01.drawio (.png)
