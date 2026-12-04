---
status: draft
title: Progres - Satu Tempat untuk Data Akademik Sekolah
---
# Progres

## Status tahap
- [x] Tahap 1: Skill (done) — `Example/.claude/skills/phoenix-example-skill/SKILL.md`
- [x] Tahap 2: Menulis tutorial (done) — Ringkasan, 8 tahapan, Panduan Penggunaan, file group
- [x] Tahap 3: Pemeriksaan awal (done) — semua wikilink Docs ada, frontmatter tanpa indentasi, priority 100/90–20/10. Perbaikan: Administrator ditulis `[[^field/group|Administrator]]`, label hak akses pada tabel Workspace ditulis `[[^field|Visible]]` dst., baris Administrator Struktur Hasil memakai folder, ekspektasi hasil ditambahkan pada "Menempatkan Anggota".
- [ ] Tahap 4: Pengujian di browser (blocked — error penghenti 2026-12-04 01:00, lihat `note/error.md`)
- [x] Tahap 5: Review akhir (done setelah error penghenti)

## Halaman dan substep
### Ringkasan (todo)
### Menyiapkan Struktur Folder (done — diuji 2026-12-04)
- [x] Membuat Folder Utama (done)
- [x] Membuat Folder per Area (done)
- Checkpoint: [x] folder utama di root · [x] empat folder area
### Membuat Data Induk Siswa (done — diuji 2026-12-04)
- [x] Membuat Enum Kelas (done)
- [x] Mengisi Kelas (done)
- [x] Membuat Enum Mata Pelajaran (done)
- [x] Membuat Table Siswa (done)
- [x] Mengisi Data Siswa (done)
- Checkpoint: [x] Enum Kelas X-1, X-2 · [x] Enum Mata Pelajaran 3 baris · [x] Table Siswa 3 Column, Alias Nama Lengkap · [x] 10 siswa
### Mencatat Kehadiran dan Nilai (done — diuji 2026-12-04)
- [x] Membuat Enum Status Kehadiran (done)
- [x] Membuat Enum Tindak Lanjut (done)
- [x] Membuat Table Kehadiran (done)
- [x] Mengisi Kehadiran (done)
- [x] Membuat Table Nilai (done)
- Checkpoint: [x] Status Kehadiran 4 baris · [x] Tindak Lanjut 3 baris · [x] Kehadiran 4 Column, 10 baris · [x] Nilai 5 Column, tanpa baris
### Menandai Remedial Otomatis (blocked — diuji sebagian 2026-12-04)
- [x] Menyimpan Batas Tuntas di Variable (done)
- [x] Membuat Flow Deteksi Remedial (done; contoh Pulser dan Error Message bawaan sudah dihapus)
- [ ] Menambahkan Flow Block (blocked) — sudah ada: Table Row Event, Data Branch 2 (Input Row), TableData Getter (Column kosong). Field Column tidak menampilkan pilihan (`/data/column/undefined` 404). Belum: Variable Value, If, Data Passer 2, TableData Setter
- [ ] Menghubungkan Flow Block (blocked) — sudah: Row → Data Branch 2 Input, Output 1 → TableData Getter Row
- [x] Menghubungkan Event Table Nilai (done; Create → "Deteksi Remedial : Table Row Event")
- [ ] Mencatat Nilai dan Memeriksa Hasil (todo; jangan menambah baris Nilai sebelum Flow lengkap)
- Checkpoint: [x] Variable batas_tuntas 75 · [ ] Flow tujuh block · [x] Event Create terhubung · [ ] sepuluh nilai, empat Perlu Remedial
- Rancangan disederhanakan: If (Event) dan Passer 3 dihapus karena dialog Event Table memisahkan Create, Update, Delete (asumsi 7)
### Memantau Nilai dan Remedial (todo)
### Menyusun Kalender Akademik (todo)
### Membagikan Pengumuman lewat Tautan (todo)
### Mengatur Akses per Peran (todo)
### Panduan Penggunaan (todo)

## Komponen di Phoenix
| Nama | Jenis | Folder | Status |
|-|-|-|-|
| Satu Tempat untuk Data Akademik Sekolah | Folder | root | dibuat |
| Data Induk, Akademik, Informasi Sekolah, Pengaturan Akses | Folder | Satu Tempat untuk Data Akademik Sekolah | dibuat |
| Kelas | Enum | Data Induk | dibuat, 2 EnumData |
| Mata Pelajaran | Enum | Data Induk | dibuat, 3 EnumData |
| Siswa | Table | Data Induk | dibuat, 10 baris |
| Status Kehadiran | Enum | Akademik | dibuat, 4 EnumData |
| Tindak Lanjut | Enum | Akademik | dibuat, 3 EnumData |
| Kehadiran | Table | Akademik | dibuat, 10 baris (2 November 2026) |
| Nilai | Table | Akademik | dibuat, 0 baris (diisi di halaman Menandai Remedial Otomatis); Event Create → Deteksi Remedial |
| batas_tuntas | Variable Data | halaman Variable (dibuka dari kartu New Variable) | dibuat, Number 75 |
| Deteksi Remedial | Flow | Akademik | dibuat sebagian (flow/28): Table Row Event, Data Branch 2, TableData Getter |

## Screenshot tersimpan
- `Menyiapkan Struktur Folder/add-folder-utama.png`: dialog New Folder (root)
- `Menyiapkan Struktur Folder/struktur-folder.png`: folder utama dengan empat folder area
- `Membuat Data Induk Siswa/add-enum-kelas.png`: dialog Create Enum Kelas
- `Membuat Data Induk Siswa/enum-kelas-terisi.png`: Enum Kelas berisi X-1, X-2
- `Membuat Data Induk Siswa/add-table-siswa.png`: dialog Create Table Siswa
- `Membuat Data Induk Siswa/table-siswa-terisi.png`: Table Siswa 10 baris
- `Mencatat Kehadiran dan Nilai/add-table-kehadiran.png`: dialog Create Table Kehadiran
- `Mencatat Kehadiran dan Nilai/table-kehadiran-terisi.png`: Table Kehadiran 10 baris
- `Mencatat Kehadiran dan Nilai/add-table-nilai.png`: dialog Create Table Nilai
- `Menandai Remedial Otomatis/variable-batas-tuntas.png`: halaman Variable dengan batas_tuntas
- `Menandai Remedial Otomatis/event-table-nilai.png`: dialog Nilai's Table Event (Create)
- `Menandai Remedial Otomatis/note/dialog-flow-judul-table-view.png`: bukti anomali judul dialog Flow
- `Menandai Remedial Otomatis/note/column-picker-kosong.png`: bukti error penghenti
- `Menandai Remedial Otomatis/note/flow-kondisi-terhenti.png`: kondisi Blueprint saat berhenti

- `satu-tempat-untuk-data-akademik-sekolah.png` (root Example): cover sementara, salinan table-kehadiran-terisi.png (asumsi 13)

## Akun peran
Browser bawaan (built-in) belum login; pengujian memakai Claude in Chrome (akun pengguna yang sedang login, Group Administrator, Workspace Origin). Akun peran lain belum diperiksa karena pengujian berhenti sebelum halaman Mengatur Akses per Peran.

## Error terakhir
2026-12-04 01:00 — Field Column pada Flow Block TableData Getter dan Table Column tidak menampilkan pilihan; permintaan `GET /phoenix/api/v1/data/column/undefined` berstatus 404. Detail dan cara melanjutkan di `note/error.md`.

## Melanjutkan
Setelah bug Column diperbaiki, ketik "lanjutkan". Mulai dari substep "Menambahkan Flow Block" halaman Menandai Remedial Otomatis: isi Column Nilai pada TableData Getter yang sudah ada, tambahkan Variable Value, If, Data Passer 2, TableData Setter, hubungkan, ambil screenshot flow-deteksi-remedial.png, catat sepuluh nilai, ambil table-nilai-tertandai.png. Lalu uji halaman Memantau Nilai dan Remedial sampai Mengatur Akses per Peran, Panduan Penggunaan, dan buat cover.
