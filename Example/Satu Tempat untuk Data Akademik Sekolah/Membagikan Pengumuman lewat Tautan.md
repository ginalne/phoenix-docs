---
status: release
title: Membagikan Pengumuman lewat Tautan
description: Membuat Table Pengumuman, menampilkannya di Canvas Papan Pengumuman, lalu mempublikasikan tautannya agar siswa dan orang tua dapat membaca pengumuman tanpa membuka data lain.
pageDecoration:
  tree:
    priority: 30
---
# Membagikan Pengumuman lewat Tautan

Objektif halaman ini: membagikan pengumuman sekolah lewat satu tautan. Pengumuman dicatat di [[Docs/Modul Data/Table/Apa itu Table|Table]], ditampilkan di [[Docs/Modul Interface/Canvas/Apa itu Canvas|Canvas]], lalu Canvas dipublikasikan. Tautan publik hanya menampilkan isi Canvas dalam mode baca, sehingga penerima tautan tidak dapat membuka nilai, kehadiran, atau data lain di Pro.

## Sebelum Memulai

- Tahap [[Example/Satu Tempat untuk Data Akademik Sekolah/Menyiapkan Struktur Folder]] sudah selesai.
- Semua komponen di halaman ini dibuat di folder [[^field/folder|Informasi Sekolah]].

## Membuat Table Pengumuman

1. Klik kanan folder [[^field/folder|Informasi Sekolah]] ➜ [[^field/add|Add]] ➜ [[^field|Data]] ➜ [[^field/table|Table]].
2. Isi [[^field|Name]] dengan `Pengumuman` dan [[^field|Description]] dengan `Pengumuman untuk siswa dan orang tua`.
3. Isi Column berikut, lalu jadikan [[^field/column|Judul]] sebagai Alias.

| Name | Format | Header | Description | Alias |
|-|-|-|-|-|
| `Judul` | [[^field|Short Text]] | N/A | `Judul pengumuman` | ✓ |
| `Isi` | [[^field|Long Text]] | N/A | `Isi pengumuman` | |
| `Tanggal` | [[^field|Date]] | N/A | `Tanggal pengumuman diterbitkan` | |
| `Untuk` | [[^field|Short Text]] | N/A | `Sasaran pengumuman` | |

4. Klik [[^button|Create]].
5. Tambahkan tiga pengumuman berikut dengan [[^button/add|Add Row]], lalu klik [[^button/save|Save]] pada setiap baris.

| Judul | Isi | Tanggal | Untuk |
|-|-|-|-|
| `Jadwal Penilaian Akhir Semester` | `Penilaian Akhir Semester berlangsung 30 November sampai 5 Desember 2026. Siswa hadir pukul 07.00.` | 2026-11-23 | `Semua siswa` |
| `Jadwal Remedial` | `Remedial dan pengayaan berlangsung 7 sampai 11 Desember 2026. Daftar peserta disampaikan wali kelas.` | 2026-12-04 | `Semua siswa` |
| `Pembagian Rapor` | `Rapor dibagikan kepada orang tua atau wali pada 18 Desember 2026 pukul 08.00 di kelas masing-masing.` | 2026-12-04 | `Orang tua dan siswa` |

>**success** Pengumuman tercatat
>Table [[^field/table|Pengumuman]] berisi tiga baris.

## Membuat Canvas Papan Pengumuman

1. Klik kanan folder [[^field/folder|Informasi Sekolah]] ➜ [[^field/add|Add]] ➜ [[^field|Interface]] ➜ [[^field/canvas|Canvas]].
2. Isi [[^field|Name]] dengan `Papan Pengumuman` dan [[^field|Description]] dengan `Pengumuman SMA Nusantara Mandiri`.
3. Klik [[^button|Create]].

>**success** Canvas dibuat
>Halaman kerja Canvas [[^field/canvas|Papan Pengumuman]] terbuka dalam [[^mode/view|View]] Mode dan masih kosong.

## Menyusun Isi Canvas

Canvas berisi satu judul dan satu tabel pengumuman. Isi tabel mengikuti Query, jadi pengumuman baru di Table Pengumuman otomatis tampil. Selengkapnya lihat [[Docs/Modul Interface/Canvas/Widget/Pengenalan|Canvas Widget]].

1. Klik toggle mode pada bilah navigasi untuk berpindah ke [[^mode/edit|Edit]] Mode.
2. Klik field [[^field|Type something here to add...]], ketik `/text`, lalu pilih [[^field|Add text]].
3. Ketik `Pengumuman SMA Nusantara Mandiri` pada widget Text.
4. Klik field [[^field|Type something here to add...]] di bawah widget Text, ketik `/table`, lalu pilih [[^field|Add table]].
5. Pada Header Toolbar widget Table, klik [[^button/nolabel/q]] di bagian Data.
6. Pilih Table [[^field/table|Pengumuman]] dan tampilkan Column [[^field/column|Judul]], [[^field/column|Isi]], [[^field/column|Tanggal]], dan [[^field/column|Untuk]].
7. Klik di luar popup untuk menutupnya.
8. Klik [[^button/save|Save]] pada bilah navigasi, atau tunggu sekitar 3 detik hingga tersimpan otomatis.

![[Example/Satu Tempat untuk Data Akademik Sekolah/Membagikan Pengumuman lewat Tautan/canvas-papan-pengumuman.png|Canvas Papan Pengumuman berisi judul dan tabel tiga pengumuman]]

<!--
  * [TODO] Ganti placeholder dengan screenshot Canvas dalam Edit Mode. Anotasi: (1) widget Text, (2) widget Table, (3) tombol Q, (4) tombol Save.
-->

>**success** Papan pengumuman tersusun
>Canvas menampilkan judul dan tabel berisi tiga pengumuman.

## Mempublikasikan Papan Pengumuman

Publish membuat tautan yang dapat dibuka siapa pun tanpa akun Phoenix, hanya dalam mode baca. Selengkapnya lihat [[Docs/Modul Interface/Canvas/Mempublikasi]].

1. Klik [[^button/publish|Publish]] pada bilah navigasi Canvas.
2. Ubah [[^field|Status]] menjadi [[^field|Active]].
3. Salin tautan pada [[^field|Link]] dengan tombol copy, atau buka di tab baru untuk memeriksanya.
4. Bagikan tautan tersebut ke grup pesan siswa dan orang tua.

![[Example/Satu Tempat untuk Data Akademik Sekolah/Membagikan Pengumuman lewat Tautan/publish-papan-pengumuman.png|Modal Publish Canvas dengan Status Active]]

<!--
  * [TODO] Ganti placeholder dengan screenshot modal Publish dengan Status Active. Samarkan alamat tautan.
-->

>**success** Pengumuman dapat dibuka lewat tautan
>Tautan menampilkan judul dan tabel pengumuman tanpa menu, folder, atau komponen lain. Pengunjung tidak dapat mengubah isi Canvas.

>**warning** Tautan publik dapat dibuka siapa pun
>Siapa pun yang memegang tautan dapat membaca isi Canvas, tanpa dibatasi [[Docs/Modul Developer/Workspace/Apa itu Workspace|Workspace]]. Jangan menambahkan widget yang menampilkan nilai, kehadiran, atau data pribadi siswa ke Canvas ini, dan jangan menambahkan widget Button yang memicu Flow. Untuk menghentikan akses, ubah [[^field|Status]] menjadi [[^field|Non-Active]].

> **checkpoint**
> [  ] Table Pengumuman memiliki Column Judul (Alias), Isi, Tanggal, dan Untuk, serta berisi tiga pengumuman.
> [  ] Canvas Papan Pengumuman berisi widget Text dan widget Table yang menampilkan Table Pengumuman.
> [  ] Canvas Papan Pengumuman berstatus Publish Active dan tautannya dapat dibuka.
