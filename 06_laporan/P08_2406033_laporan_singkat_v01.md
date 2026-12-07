# LAPORAN SINGKAT PRAKTIKUM PERTEMUAN 08
 
**Topik:** Class Diagram Desain: Dari Kebutuhan dan Skenario ke Model Desain  
**Dokumen:** `P08_2406033_Laporan_Singkat_v01.md`
 
---
 
## 1. IDENTITAS ATRIBUT & METADATA
 
| Atribut | Keterangan |
|----------|------------|
| **ID Artefak** | `LAB-P08-CLS` / `SIA-P08-CLS` |
| **Judul** | Class Diagram Desain: Dari Kebutuhan dan Skenario ke Model Desain |
| **Pertemuan** | 08 |
| **Pembuat** | Cecep Faisal Ahmad (NIM: 2406033) |
| **Sumber Kebutuhan** | LAB: Tabel 7.2 dan 7.3 (Pertemuan 7), sequence diagram Pertemuan 7, Tabel 5.1 langkah 6 (LAB-UC03), state machine Pertemuan 10 & SIA: SIA-UC08 sampai SIA-UC13 (Pertemuan 5), sequence diagram Pertemuan 7, state machine Pertemuan 10 |
| **Kakas** | Draw.io & Markdown |
| **Versi & Tanggal** | v01 — 7 Desember 2026 |
| **Status** | Dalam proses |
 
---
 
## 2. RINGKASAN HASIL DOKUMENTASI & DELIVERABLES
 
Pada Pertemuan 8, dilakukan pemodelan struktur sistem (**Class Diagram Desain**) menurut standar **OMG UML 2.5.1** yang diturunkan dari **Tabel 7.2 dan 7.3 Pertemuan 7** (class, atribut, method), **sequence diagram Pertemuan 7** (nama method), **Tabel 5.1 Pertemuan 5** (nomor pengajuan), dan **state machine Pertemuan 10** (nilai status). Seluruh artefak disusun pada folder `04_model_analisis/P08/` di dalam workspace `IFRWP5149_2406033_LabAlat/` versi `v01`.
 
### A. Deliverables Studi Kasus LAB (3 Tahap Class Diagram)
 
1. **`P08_2406033_LAB_class_tahap1_v01`** (Tahap 1)  
   Tiga kotak class `Peralatan`, `Peminjaman`, dan `Pengembalian` dengan atribut private (`-`) dan method public (`+`) bertipe. Memuat dua kotak enumeration `StatusPeminjaman` (Menunggu Keputusan, Ditolak, Dipinjam, Selesai) dan `KondisiPeralatan` (Baik, Rusak Ringan, Rusak Berat), atribut `nomorPengajuan: String` pada `Peminjaman` (penambahan tahap desain dari Tabel 5.1 langkah 6), serta baris aturan pengembalian pada `Peminjaman`.
 
2. **`P08_2406033_LAB_class_tahap2_v01`** (Tahap 2)  
   Menambahkan *association* `Peminjaman` ke `Peralatan` berlabel `merujuk peralatan yang dipinjam` dengan multiplisitas `1` di ujung `Peralatan` dan `0..*` di ujung `Peminjaman`, beserta catatan alasan multiplisitas.
 
3. **`P08_2406033_LAB_class_v01`** (Tahap 3 / Final)  
   Menambahkan *composition* `Peminjaman` ke `Pengembalian` berlabel `mencatat pengembalian dari` dengan multiplisitas `1` di ujung `Peminjaman` dan `0..1` di ujung `Pengembalian`, package `LabAlat` yang memuat ketiga class, satu baris *responsibility* untuk setiap class, catatan alasan composition (uji daur hidup), dan legenda. Tidak ada *aggregation* dan *generalization* pada kasus LAB.
 
### B. Deliverables Tugas SIA (1 Class Diagram)
 
1. **`P08_2406033_SIA_class_v01`**  
   Class Diagram desain SIA dengan package `Akademik` yang memuat `Mahasiswa` (atribut `nim`, `nama`, `programStudi`; method `tambah()`, `ubah()`, `hapus()`) dan `Nilai Mata Kuliah` (atribut `nilai: int`, `statusPublikasi: StatusPublikasi`; method `inputNilai(nilai: int)`, `publikasikan()`), enumeration `StatusPublikasi` (Belum Terpublikasi, Terpublikasi), *association* `nilai milik mahasiswa` dengan multiplisitas `1` di ujung `Mahasiswa` dan `0..*` di ujung `Nilai Mata Kuliah`, satu baris *responsibility* per class, serta catatan bahwa KHS bukan class dan Kalender Akademik tetap keputusan terbuka.
 
### C. Ringkasan Keputusan Relasi dan Multiplisitas
 
| Relasi | Jenis | Multiplisitas | Alasan Singkat |
|--------|-------|---------------|----------------|
| `Peminjaman` ke `Peralatan` | Association | `1` (ujung Peralatan) : `0..*` (ujung Peminjaman) | Peralatan tetap bermakna tanpa peminjaman; Tabel 5.1 langkah 1, 2, 6 hanya menyebut satu peralatan, dan peralatan tersedia lagi setelah LAB-UC11 |
| `Peminjaman` ke `Pengembalian` | Composition | `1` (ujung Peminjaman) : `0..1` (ujung Pengembalian) | Pengembalian tidak bermakna tanpa Peminjaman (uji daur hidup, Tabel 7.3); hanya dicatat bila status Dipinjam lalu menjadi Selesai |
| `Nilai Mata Kuliah` ke `Mahasiswa` | Association | `1` (ujung Mahasiswa) : `0..*` (ujung Nilai Mata Kuliah) | Satu nilai milik satu mahasiswa; satu mahasiswa memiliki banyak nilai |
| Aggregation (LAB) | Tidak ada | - | Tidak ada pasangan keseluruhan-bagian yang longgar pada kasus LAB |
| Generalization (LAB) | Tidak ada | - | Tidak ada class khusus yang mewarisi class umum; generalization aktor dan use case Pertemuan 4 tidak disalin menjadi generalization class |
 
---
 
## 3. CHECKLIST EVALUASI & KONSISTENSI MODEL (BAGIAN C.4)
 
| Indikator Penilaian | Kriteria | LAB | SIA |
|---------------------|-----------|-----|-----|
| **Ketertelusuran Class** | Setiap class tertelusur ke tabel skenario dan sequence diagram dengan nama yang sama persis (Indikator 8.1) | ✓ | ✓ |
| **Atribut & Nilai Enumeration** | Atribut hanya dari data yang disebut dokumen; status Peminjaman 4 nilai, kondisi Peralatan 3 nilai, status publikasi 2 nilai | ✓ | ✓ |
| **Konsistensi Method** | Method sama dengan label pesan sequence Pertemuan 7: `periksaKetersediaan()`, `periksaKondisi()`, `ajukan()`, `prosesKeputusan()`, `catatPengembalian()`, `inputNilai()`, `publikasikan()` | ✓ | ✓ |
| **Visibility** | Atribut ditulis private (`-`) dan method ditulis public (`+`) pada seluruh class; tipe kembali ditulis pada setiap method | ✓ | ✓ |
| **Jenis & Arah Relasi** | Association dan composition benar jenis dan arahnya, dengan alasan tertulis untuk composition | ✓ | ✓ |
| **Multiplisitas** | Setiap ujung relasi terisi beserta alasan tertulis dan konsisten dengan keputusan Pertemuan 7 | ✓ | ✓ |
| **Larangan Generalization** | Tidak ada generalization class dari generalization aktor atau use case Pertemuan 4 | ✓ | ✓ |
| **Larangan Class Dokumen** | Bukti Pengajuan, Laporan Peminjaman, dan KHS tidak digambar sebagai kotak class | ✓ | ✓ |
| **Package & Responsibility** | Setiap class berada dalam package yang benar (`LabAlat` / `Akademik`) dan memiliki satu baris responsibility | ✓ | ✓ |
| **Struktur Berkas & Ekspor** | Disimpan pada `04_model_analisis/P08/` dalam format `.drawio` dan `.png` sesuai penamaan resmi | ✓ | ✓ |
 
---
 
## 4. LOGBOOK PEMERIKSAAN & PERBAIKAN MODEL (LANGKAH 6, 7 & TUGAS SIA)
 
### 1. Perbaikan Class Diagram LAB (Langkah 6)
 
| Aspek Pemeriksaan | Temuan Awal | Perbaikan yang Dilakukan |
|-------------------|-------------|--------------------------|
| **Tata Letak** | Catatan tanggung jawab menumpuk dengan batas package `LabAlat` dan legenda | Menggeser catatan di dalam package dan menaruh legenda di bawah package |
| **Penulisan Enumeration** | Penanda `<<enumeration>>` pada XML draw.io perlu penulisan ganda (escape) sehingga rawan tampil salah | Memakai penanda `«enumeration»` agar XML bersih dan tetap sah menurut notasi UML |
| **Catatan Revisi Mandiri** | *(isi dengan temuan dan perubahan hasil review sendiri)* | *(isi)* |
 
### 2. Pemeriksaan Class Diagram LAB (Langkah 5 & 7)
 
- Memastikan hanya ada tiga class (`Peralatan`, `Peminjaman`, `Pengembalian`) dan tidak ada class keempat seperti Bukti Pengajuan atau Laporan Peminjaman.
- Memastikan `nomorPengajuan` dicatat sebagai satu-satunya penambahan atribut tahap desain, dengan jejak Tabel 5.1 langkah 6.
- Memastikan composition `Peminjaman` ke `Pengembalian` memakai belah ketupat hitam di ujung `Peminjaman`, dengan angka `1` dan `0..1`.
- Memastikan tidak ada aggregation dan generalization, dan alasannya tertulis pada legenda.
 
### 3. Pemeriksaan Class Diagram SIA
 
- Memastikan `KHS` tidak digambar sebagai kotak class, karena KHS adalah dokumen keluaran hasil baca atas data `Mahasiswa` dan `Nilai Mata Kuliah`.
- Memastikan `inputNilai(nilai: int)` adalah satu-satunya method dengan parameter, sesuai SIA-UC08 langkah 5 dan 6.
- Memastikan `statusPublikasi` bertipe enumeration dengan dua nilai dari state machine Pertemuan 10.
 
### 4. Catatan Konsistensi dengan Pertemuan 7
 
- Method `ambilNilaiSemester()` pada kandidat class SIA Pertemuan 7 tidak termasuk method wajib Tabel 9.5 Pertemuan 8, sehingga tidak digambar pada class diagram desain ini.
- Nilai status `Disetujui` pada sequence keputusan (LAB-UC06) Pertemuan 7 disamakan dengan empat nilai enumeration `StatusPeminjaman` (Menunggu Keputusan, Ditolak, Dipinjam, Selesai) menurut state machine Pertemuan 10.
 
---
 
## 📦 BERKAS DIAGRAM & WORKSPACE COMPLETE
 
Seluruh berkas diagram dalam format `.drawio` dan `.png` tersusun pada direktori:
 
```text
IFRWP5149_2406033_LabAlat/
└── 04_model_analisis/
    └── P08/
        ├── LAB/
        │   ├── P08_2406033_LAB_class_tahap1_v01.drawio (.png)
        │   ├── P08_2406033_LAB_class_tahap2_v01.drawio (.png)
        │   └── P08_2406033_LAB_class_v01.drawio (.png)
        └── SIA/
            └── P08_2406033_SIA_class_v01.drawio (.png)
```
 
