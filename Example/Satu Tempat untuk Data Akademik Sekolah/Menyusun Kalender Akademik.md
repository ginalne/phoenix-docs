---
status: release
title: Menyusun Kalender Akademik
description: Membuat Table Kalender Akademik dan menampilkannya pada Timeline Kalender Sekolah agar seluruh warga sekolah melihat jadwal yang sama.
pageDecoration:
  tree:
    priority: 40
---
# Menyusun Kalender Akademik

Objektif halaman ini: mencatat kegiatan semester di satu [[Docs/Modul Data/Table/Apa itu Table|Table]] lalu menampilkannya di [[Docs/Modul Interface/Timeline/Apa itu Timeline|Timeline]]. Kalender tidak lagi berupa lembar kertas atau gambar di grup pesan yang cepat usang. Staf tata usaha cukup memperbarui Table, dan Timeline langsung menampilkan jadwal terbaru.

## Sebelum Memulai

- Tahap [[Example/Satu Tempat untuk Data Akademik Sekolah/Menyiapkan Struktur Folder]] sudah selesai.
- Semua komponen di halaman ini dibuat di folder [[^field/folder|Informasi Sekolah]].

## Membuat Table Kalender Akademik

Timeline membutuhkan Column nama kegiatan dan Column waktu mulai. Column berformat [[Docs/Tipe Data/Date|Date]] dipakai untuk tanggal mulai dan selesai.

1. Klik kanan folder [[^field/folder|Informasi Sekolah]] ➜ [[^field/add|Add]] ➜ [[^field|Data]] ➜ [[^field/table|Table]].
2. Isi [[^field|Name]] dengan `Kalender Akademik` dan [[^field|Description]] dengan `Kegiatan sekolah per semester`.
3. Isi Column berikut, lalu jadikan [[^field/column|Kegiatan]] sebagai Alias.

| Name | Format | Header | Description | Alias |
|-|-|-|-|-|
| `Kegiatan` | [[^field|Short Text]] | N/A | `Nama kegiatan` | ✓ |
| `Mulai` | [[^field|Date]] | N/A | `Tanggal mulai` | |
| `Selesai` | [[^field|Date]] | N/A | `Tanggal selesai` | |
| `Peserta` | [[^field|Short Text]] | N/A | `Siapa yang terlibat` | |

4. Klik [[^button|Create]].

>**success** Table Kalender Akademik dibuat
>Halaman kerja Table [[^field/table|Kalender Akademik]] terbuka tanpa baris.

## Mengisi Kegiatan Semester

1. Klik [[^button/add|Add Row]].
2. Isi [[^field/column|Kegiatan]], [[^field/column|Mulai]], [[^field/column|Selesai]], dan [[^field/column|Peserta]].
3. Klik [[^button/save|Save]].
4. Ulangi untuk semua kegiatan berikut (semester ganjil 2026/2027).

| Kegiatan | Mulai | Selesai | Peserta |
|-|-|-|-|
| `Masa Pengenalan Lingkungan Sekolah` | 2026-07-13 | 2026-07-15 | `Siswa kelas X` |
| `Penilaian Tengah Semester` | 2026-09-21 | 2026-09-25 | `Semua siswa` |
| `Penilaian Akhir Semester` | 2026-11-30 | 2026-12-05 | `Semua siswa` |
| `Remedial dan Pengayaan` | 2026-12-07 | 2026-12-11 | `Siswa yang ditandai` |
| `Pembagian Rapor` | 2026-12-18 | 2026-12-18 | `Orang tua dan siswa` |
| `Libur Semester Ganjil` | 2026-12-21 | 2027-01-01 | `Semua warga sekolah` |

>**success** Enam kegiatan tercatat
>Table Kalender Akademik berisi enam baris kegiatan.

## Membuat Timeline Kalender Sekolah

1. Klik kanan folder [[^field/folder|Informasi Sekolah]] ➜ [[^field/add|Add]] ➜ [[^field|Interface]] ➜ [[^field/timeline|Timeline]].
2. Isi [[^field|Name]] dengan `Kalender Sekolah` dan [[^field|Description]] dengan `Jadwal kegiatan sekolah`.
3. Klik [[^button|Create]].

>**success** Timeline dibuat
>Halaman kerja Timeline [[^field/timeline|Kalender Sekolah]] terbuka dengan grup Event dan pesan [[^field|Data is empty]].

## Menampilkan Kegiatan di Timeline

[[Docs/Modul Interface/Timeline/Timeline Data/Pengenalan|Timeline Data]] membaca Table lewat Query berkaidah Timeline Output: minimal Column Name dan Start, dengan Start dan End berformat waktu. Selengkapnya lihat [[Docs/Modul Interface/Timeline/Timeline Data/Mengatur Query]].

1. Klik [[^button/add|Add Data]].
2. Klik kanan judul Data baru ➜ [[^field|Rename Data]], isi `Kegiatan Semester Ganjil`, lalu klik [[^button/ok|Ok]].
3. Klik tombol [[^button/nolabel/q]] pada judul Data.
4. Ubah jenis sumber menjadi [[^field|Table]], lalu pilih Table [[^field/table|Kalender Akademik]].
5. Klik [[^field/add|Show]] tiga kali dan pilih Column secara berurutan: [[^field/column|Kegiatan]], [[^field/column|Mulai]], lalu [[^field/column|Selesai]]. Urutan ini menentukan Name, Start, dan End.
6. Klik di luar popup untuk menutupnya. Query tersimpan otomatis.
7. Klik kanan bagian kosong Timeline ➜ [[^field|Zoom]] ➜ [[^field|Month - Week]] agar satu semester terlihat sekaligus.
8. Timeline terbuka pada hari ini. Bila kegiatan berada di luar layar, klik panah « atau » di tepi Timeline untuk melompat ke kegiatan tersebut.

![[Example/Satu Tempat untuk Data Akademik Sekolah/Menyusun Kalender Akademik/timeline-kalender-sekolah.png|Timeline Kalender Sekolah menampilkan enam kegiatan semester ganjil]]

>**success** Kalender tampil di Timeline
>Data Kegiatan Semester Ganjil menampilkan enam blok kegiatan sesuai tanggalnya. Klik salah satu blok untuk melihat Start, End, Duration, dan Status (Upcoming, On Going, atau Finished).

> **checkpoint**
> [  ] Table Kalender Akademik memiliki Column Kegiatan (Alias), Mulai, Selesai, dan Peserta.
> [  ] Table Kalender Akademik berisi enam kegiatan semester ganjil.
> [  ] Timeline Kalender Sekolah memiliki Data Kegiatan Semester Ganjil yang menampilkan enam kegiatan.
