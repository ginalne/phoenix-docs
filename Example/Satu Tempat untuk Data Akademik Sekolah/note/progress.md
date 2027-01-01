---
status: draft
title: Progres - Satu Tempat untuk Data Akademik Sekolah
---
# Progres

## Status tahap
- [x] Tahap 1: Skill (done) — `Example/.claude/skills/phoenix-example-skill/SKILL.md`
- [x] Tahap 2: Menulis tutorial (done) — Ringkasan, 8 tahapan, Panduan Penggunaan, file group
- [x] Tahap 3: Pemeriksaan awal (done) — semua wikilink Docs ada, frontmatter tanpa indentasi, priority 100/90–20/10. Perbaikan: Administrator ditulis `[[^field/group|Administrator]]`, label hak akses pada tabel Workspace ditulis `[[^field|Visible]]` dst., baris Administrator Struktur Hasil memakai folder, ekspektasi hasil ditambahkan pada "Menempatkan Anggota".
- [x] Tahap 4: Pengujian di browser (done 2027-01-01, seluruh halaman dari Pro kosong di Phoenix lokal)
- [x] Tahap 5: Review akhir (done 2027-01-01)

## Halaman dan substep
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
### Menandai Remedial Otomatis (done — diuji 2027-01-01)
- Checkpoint: [x] tujuh block dan delapan koneksi · [x] sepuluh nilai, empat Perlu Remedial
### Memantau Nilai dan Remedial (done — diuji 2027-01-01)
- Checkpoint: [x] Papan Remedial tiga kolom, satu kartu dipindahkan · [x] Rekap Akademik dengan dua Data
### Menyusun Kalender Akademik (done — diuji 2027-01-01)
- Checkpoint: [x] enam kegiatan tampil di Timeline
### Membagikan Pengumuman lewat Tautan (done — diuji 2027-01-01)
- Checkpoint: [x] Canvas berisi judul dan tiga pengumuman · [x] tautan publik terbuka tanpa masuk akun
### Mengatur Akses per Peran (done — diuji 2027-01-01)
- Checkpoint: [x] empat Workspace dan empat Group · [x] isi Area Manajemen Folder sesuai untuk keempat peran
### Ringkasan dan Panduan Penggunaan (done — disinkronkan 2027-01-01)

## Komponen di Phoenix
Komponen sampai Flow juga ada sebagian di Pro uji bersama (pengujian 2026-12-04). Versi lengkap ada di Phoenix lokal.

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
| Nilai | Table | Akademik | dibuat, 10 baris; Event Create → Deteksi Remedial |
| batas_tuntas | Variable Data | halaman Variable (dibuka dari kartu New Variable) | dibuat, Number 75 |
| Deteksi Remedial | Flow | Akademik | dibuat, tujuh block |
| Papan Remedial, Rekap Akademik | Kanban, Table View | Akademik | dibuat |
| Kalender Akademik, Kalender Sekolah | Table, Timeline | Informasi Sekolah | dibuat, enam kegiatan |
| Pengumuman, Papan Pengumuman | Table, Canvas | Informasi Sekolah | dibuat, tiga pengumuman, Publish Active |
| Ruang Tata Usaha, Ruang Guru, Ruang Kepala Sekolah, Ruang Siswa | Workspace | Satu Tempat untuk Data Akademik Sekolah | dibuat |
| Tata Usaha, Guru, Kepala Sekolah, Siswa | Group | Pengaturan Akses | dibuat |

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

- `Menandai Remedial Otomatis/flow-deteksi-remedial.png`, `table-nilai-tertandai.png`
- `Memantau Nilai dan Remedial/add-kanban-papan-remedial.png`, `setup-kanban-template.png`, `kanban-papan-remedial.png`, `tableview-rekap-akademik.png`
- `Menyusun Kalender Akademik/timeline-kalender-sekolah.png`
- `Membagikan Pengumuman lewat Tautan/canvas-papan-pengumuman.png`, `publish-papan-pengumuman.png` (tautan disamarkan)
- `Mengatur Akses per Peran/workspace-ruang-guru.png`, `group-per-peran.png`
- `satu-tempat-untuk-data-akademik-sekolah.png` (root Example): sampul, Papan Remedial hasil akhir

## Akun peran
Keempat peran diuji dengan akun terpisah di Phoenix lokal, termasuk percobaan aksi yang harus ditolak.

## Error terakhir
Tidak ada. Error pemilih Column (2026-12-04) sudah teratasi, lihat `note/error.md`.
