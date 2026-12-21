# LAPORAN SINGKAT PRAKTIKUM PERTEMUAN 07

**Topik:** Sequence Diagram: Interaksi Objek Berdasarkan Skenario dan Kandidat Class  
**Dokumen:** `P07_2406033_Laporan_Singkat_v01.md`

---

## 1. IDENTITAS ATRIBUT & METADATA

| Atribut | Keterangan |
|----------|------------|
| **ID Artefak** | `LAB-P07-SEQ` / `SIA-P07-SEQ` |
| **Judul** | Sequence Diagram: Interaksi Objek Berdasarkan Skenario dan Kandidat Class |
| **Pertemuan** | 07 |
| **Pembuat** | Cecep Faisal Ahmad (NIM: 2406033) |
| **Sumber Kebutuhan** | LAB-UC03, LAB-UC04, LAB-UC05, LAB-UC06, LAB-UC11, LAB-UC12 (Tabel 5.1, 5.10, 5.12, 5.13) & SIA-UC08, SIA-UC09 (Tabel 5.14) |
| **Kakas** | Draw.io & Markdown |
| **Versi & Tanggal** | v01 — 30 November 2026 |
| **Status** | Selesai |

---

## 2. RINGKASAN HASIL DOKUMENTASI & DELIVERABLES

Pada Pertemuan 7, dilakukan pemodelan interaksi objek (**Sequence Diagram**) menurut standar **OMG UML 2.5.1** yang diturunkan dari **Tabel Skenario Use Case Pertemuan 5** (urutan langkah) dan **Kandidat Class Diagram** (sumber objek dan method). Seluruh artefak telah disusun pada folder `04_model_analisis/P07/` di dalam workspace `IFRWP5149_2406033_LabAlat/` versi `v01`.

### A. Deliverables Studi Kasus LAB (3 Sequence Diagram + 1 Class Diagram Pendamping)

1. **`P07_2406033_LAB_class_v01`** *(Perangkat Pendamping)*  
   Kandidat Class Diagram domain laboratorium (`Peralatan`, `Peminjaman`, `Pengembalian`) sebagai acuan nama objek (`:Peralatan`, `:Peminjaman`, `:Pengembalian`) dan method yang dipanggil pada sequence.

2. **`P07_2406033_LAB_sequence_peminjaman_v01`** (`LAB-UC03 Ajukan Peminjaman`)  
   Pemodelan interaksi pengajuan peminjaman oleh `Peminjam` melalui `:Sistem Peminjaman` ke `:Peralatan` dan `:Peminjaman`. Memuat fragmen `ref` untuk relasi *include* `Periksa Ketersediaan (LAB-UC04)`, dua fragmen `alt` untuk validasi ketersediaan alat serta kelengkapan isian, pesan ke diri sendiri `memeriksa kelengkapan isian`, pemanggilan `ajukan()`, pesan balasan nomor pengajuan, serta fragmen `opt` untuk relasi *extend* `LAB-UC05` (`[mahasiswa memilih cetak]` dengan *extension point* `Bukti pengajuan tersedia`).

3. **`P07_2406033_LAB_sequence_pengembalian_v01`** (`LAB-UC11 Catat Pengembalian Peralatan`)  
   Pemodelan interaksi pencatatan pengembalian oleh `Petugas Laboratorium` melalui `:Sistem Peminjaman` ke `:Pengembalian`, `:Peminjaman`, dan `:Peralatan`. Memuat fragmen `alt` validasi status `[status bukan Dipinjam]` / `[status Dipinjam]`, fragmen `ref` `Periksa Kondisi Peralatan (LAB-UC12)` (`periksaKondisi()`), fragmen `alt` kondisi peralatan (`[kondisi Rusak Ringan atau Rusak Berat]` tanpa denda vs `[kondisi Baik]`), pemanggilan `catatPengembalian()`, serta perubahan status peminjaman menjadi `Selesai`.

4. **`P07_2406033_LAB_sequence_keputusan_v01`** (`LAB-UC06 Proses Keputusan Peminjaman` — Tugas Mandiri)  
   Pemodelan interaksi keputusan peminjaman oleh `Petugas Laboratorium` melalui `:Sistem Peminjaman` ke `:Peminjaman`. Memuat pengambilan daftar pengajuan berstatus `Menunggu Keputusan`, fragmen `alt` validasi keberadaan/status pengajuan, serta fragmen `alt` keputusan dengan operand `[petugas menyetujui]` (`prosesKeputusan()` -> status `Disetujui`) dan operand `[petugas menolak]` (`prosesKeputusan()` -> status `Ditolak`).

### B. Deliverables Tugas SIA (1 Sequence Diagram + 1 Class Diagram Pendamping)

1. **`P07_2406033_SIA_class_v01`** *(Perangkat Pendamping)*  
   Kandidat Class Diagram domain hasil studi (`Nilai Mata Kuliah` dengan method `inputNilai()`, `publikasikan()`, `ambilNilaiSemester()`, serta `KHS`).

2. **`P07_2406033_SIA_sequence_v01`** (`SIA-UC08 Input Nilai Mata Kuliah` s.d. `SIA-UC09 Lihat KHS`)  
   Sequence Diagram terpadu yang menghubungkan alur input nilai oleh `Dosen` (memuat fragmen `alt` validasi rentang nilai sah dan penyimpanan dengan status `belum terpublikasi`), alur pengesahan oleh `Admin Akademik` dan pemanggilan `publikasikan()` pada `:Nilai Mata Kuliah` beserta pengiriman pemberitahuan hasil studi, hingga alur melihat KHS oleh `Mahasiswa` (memuat fragmen `alt` `[semester belum dipublikasikan]` dan `[semester sudah dipublikasikan]`, dengan KHS ditampilkan sebagai pesan hasil, bukan lifeline).

---

## 3. CHECKLIST EVALUASI & KONSISTENSI MODEL (BAGIAN C.4)

| Indikator Penilaian | Kriteria | LAB | SIA |
|---------------------|-----------|-----|-----|
| **Judul & Cakupan** | Satu diagram untuk satu alur use case dan judul menyebut ID serta nama use case sumber | ✓ | ✓ |
| **Urutan Pesan** | Urutan vertikal pesan dari atas ke bawah sesuai nomor langkah tabel skenario sumber | ✓ | ✓ |
| **Lifeline Objek & Aktor** | Nama objek ditulis `:NamaClass` sesuai kandidat class; aktor sesuai baris Aktor skenario | ✓ | ✓ |
| **Konsistensi Method** | Setiap method pada label pesan tersedia pada kompartemen method class tujuan (Indikator 6.3) | ✓ | ✓ |
| **Fragmen `ref`, `alt`, `opt`** | `include` memakai `ref`; `alternative` memakai `alt` 2 operand berguard `[...]`; `extend` memakai `opt` + *extension point* | ✓ | ✓ |
| **Activation & Pesan Balasan** | Activation bar menempel pada lifeline; pesan balasan putus-putus berpanah terbuka pada titik hasil tersedia | ✓ | ✓ |
| **Larangan Lifeline Dokumen** | Bukti pengajuan dan KHS tidak digambar sebagai lifeline, melainkan pesan hasil kepada aktor | ✓ | ✓ |
| **Struktur Berkas & Ekspor** | Disimpan pada `04_model_analisis/P07/` dalam format `.drawio` dan `.png` sesuai penamaan resmi | ✓ | ✓ |

---

## 4. LOGBOOK PEMERIKSAAN & PERBAIKAN MODEL (LANGKAH 6, 7 & TUGAS SIA)

### 1. Perbaikan Sequence Keputusan (`LAB-UC06` — Langkah 7)

| Aspek Pemeriksaan | Temuan Awal | Perbaikan yang Dilakukan |
|-------------------|-------------|--------------------------|
| **Validasi Status Awal** | Alur langsung masuk ke pilihan setujui/tolak tanpa mengecek perubahan status pengajuan | Menambahkan fragmen `alt` dengan guard `[pengajuan tidak ditemukan / status berubah]` dan `[pengajuan valid Menunggu Keputusan]` sebelum pesan keputusan |
| **Penamaan Method & Status** | Label pesan hanya bertuliskan "simpan keputusan" tanpa menyebut status akhir secara eksplisit | Memperjelas label menjadi `prosesKeputusan(): mengubah status menjadi Disetujui` dan `prosesKeputusan(): mengubah status menjadi Ditolak` |
| **Pesan Balasan** | Pesan balasan dari `:Peminjaman` belum digambarkan dengan garis putus-putus berpanah terbuka | Menambahkan return message putus-putus berpanah terbuka (`status Disetujui` / `status Ditolak`) tepat setelah activation bar ditutup |

### 2. Pemeriksaan Sequence Pengembalian (`LAB-UC11` — Langkah 6)

- Memastikan relasi *include* pemeriksaan fisik alat dimodelkan sebagai fragmen `ref` `Periksa Kondisi Peralatan (LAB-UC12)` yang memanggil `periksaKondisi()` pada `:Peralatan`.
- Memastikan cabang `[kondisi Rusak Ringan atau Rusak Berat]` tetap melanjutkan pencatatan pengembalian (`catatPengembalian()`) tanpa perhitungan denda serta mengubah status peminjaman menjadi `Selesai`.

### 3. Pemeriksaan Sequence SIA (`SIA-UC08` & `SIA-UC09`)

- Memastikan `KHS` tidak dimodelkan sebagai lifeline mandiri, melainkan ditampilkan melalui pesan hasil dari `:Sistem Hasil Studi` kepada `Mahasiswa` setelah data diambil melalui `ambilNilaiSemester()` pada `:Nilai Mata Kuliah`.

---

## 📦 BERKAS DIAGRAM & WORKSPACE COMPLETE

Seluruh berkas diagram dalam format `.drawio` dan `.png` telah tersusun pada direktori:

```text
IFRWP5149_2406033_LabAlat/
└── 04_model_analisis/
    └── P07/
        ├── LAB/
        │   ├── P07_2406033_LAB_class_v01.drawio (.png)
        │   ├── P07_2406033_LAB_sequence_peminjaman_v01.drawio (.png)
        │   ├── P07_2406033_LAB_sequence_pengembalian_v01.drawio (.png)
        │   └── P07_2406033_LAB_sequence_keputusan_v01.drawio (.png)
        └── SIA/
            ├── P07_2406033_SIA_class_v01.drawio (.png)
            └── P07_2406033_SIA_sequence_v01.drawio (.png)