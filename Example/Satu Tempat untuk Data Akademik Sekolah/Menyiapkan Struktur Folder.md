---
status: release
title: Menyiapkan Struktur Folder
description: Membuat folder tutorial dan empat folder area data agar komponen akademik sekolah tertata dan mudah diatur aksesnya.
pageDecoration:
  tree:
    priority: 90
---
# Menyiapkan Struktur Folder

Objektif halaman ini: membuat satu [[Docs/Dasar/Apa itu Folder|Folder]] utama untuk seluruh data akademik SMA Nusantara Mandiri, lalu empat folder di dalamnya sesuai area data. Struktur ini menjawab masalah data yang tersebar: semua komponen nanti berada di satu tempat, dan karena hak akses [[Docs/Modul Developer/Workspace/Component Access|Component Access]] dapat diatur per folder, pembagian folder per area memudahkan pengaturan akses di tahap terakhir.

## Sebelum Memulai

- Anda sudah masuk ke [[Docs/Dasar/Apa itu Pro|Pro]] Phoenix dengan akun yang berada di Group [[^field/group|Administrator]].
- Anda dapat melihat [[Docs/Dasar/Antarmuka#Area Manajemen Folder]] di sisi kiri halaman.

## Membuat Folder Utama

Folder utama menampung seluruh komponen tutorial agar terpisah dari folder lain di Pro Anda.

1. Klik kanan pada bagian kosong di [[Docs/Dasar/Antarmuka#Area Manajemen Folder]], di bawah daftar folder yang sudah ada. Menu berisi [[^field/add|Add]] dan [[^field/add|New Folder]].
2. Pilih [[^field/add|New Folder]]. Dialog [[^field|New Folder]] terbuka. Bagian kiri baris [[^field|Name]] bertuliskan `root`, artinya folder akan dibuat di level paling atas.
3. Isi kolom [[^field|Name...]] dengan `Satu Tempat untuk Data Akademik Sekolah`.
4. Klik [[^button|Create]].

![[Example/Satu Tempat untuk Data Akademik Sekolah/Menyiapkan Struktur Folder/add-folder-utama.png|Dialog New Folder dengan root di bagian kiri dan nama folder utama di kolom Name]]

>**success** Folder utama tersedia
>Folder [[^field/folder|Satu Tempat untuk Data Akademik Sekolah]] muncul paling bawah di Area Manajemen Folder. Nama yang panjang tampil terpotong (misalnya "Satu Tempat untuk Data Akade..."), dan itu wajar.

## Membuat Folder per Area

Empat folder berikut memisahkan data menurut siapa yang mengelolanya. Pembagian ini dipakai lagi pada [[Example/Satu Tempat untuk Data Akademik Sekolah/Mengatur Akses per Peran]].

| Folder | Isi | Pengelola utama |
|-|-|-|
| [[^field/folder|Data Induk]] | Data siswa, kelas, dan mata pelajaran | Staf tata usaha |
| [[^field/folder|Akademik]] | Nilai, kehadiran, otomasi remedial, rekap | Guru |
| [[^field/folder|Informasi Sekolah]] | Kalender akademik dan pengumuman | Staf tata usaha |
| [[^field/folder|Pengaturan Akses]] | Group setiap peran | Administrator |

Ulangi langkah berikut untuk setiap folder pada tabel di atas.

1. Klik kanan folder [[^field/folder|Satu Tempat untuk Data Akademik Sekolah]]. Menu berisi [[^field/add|Add]], [[^field/add|New Folder]], [[^field/edit|Rename]], dan [[^field/delete|Delete]].
2. Pilih [[^field/add|New Folder]]. Bagian kiri baris [[^field|Name]] kini terisi `Satu Tempat untuk Data Akademik Sekolah`, yaitu folder tempat folder baru dibuat.
3. Isi kolom [[^field|Name...]] dengan nama folder dari tabel.
4. Klik [[^button|Create]].
5. Tunggu sampai folder baru tampil sebelum membuat folder berikutnya.

>**success** Empat folder area tersedia
>Folder utama terbuka dan menampilkan [[^field/folder|Data Induk]], [[^field/folder|Akademik]], [[^field/folder|Informasi Sekolah]], dan [[^field/folder|Pengaturan Akses]] sesuai urutan pembuatan.

![[Example/Satu Tempat untuk Data Akademik Sekolah/Menyiapkan Struktur Folder/struktur-folder.png|Folder utama terbuka dengan empat folder area di Area Manajemen Folder]]

>**note** Penamaan folder
>Nama folder boleh Anda sesuaikan dengan kebiasaan sekolah. Pastikan nama yang sama dipakai di seluruh tahapan agar langkah mudah diikuti. Selengkapnya tentang pola penataan lihat [[Docs/Dasar/Merancang Struktur Folder]].

> **checkpoint**
> [  ] Folder Satu Tempat untuk Data Akademik Sekolah tersedia di root Pro.
> [  ] Folder Data Induk, Akademik, Informasi Sekolah, dan Pengaturan Akses tersedia di dalam folder utama.
