---
status: release
title: Mencatat Kehadiran dan Nilai
description: Membuat Enum status dan Table Kehadiran serta Table Nilai yang merujuk ke Table Siswa sehingga setiap catatan terhubung ke satu data siswa.
pageDecoration:
  tree:
    priority: 70
---
# Mencatat Kehadiran dan Nilai

Objektif halaman ini: membuat dua [[Docs/Modul Data/Enum/Apa itu Enum|Enum]] status dan dua [[Docs/Modul Data/Table/Apa itu Table|Table]] pencatatan (Kehadiran dan Nilai) yang merujuk ke Table [[^field/table|Siswa]]. Column siswa pada kedua Table memakai Format [[Docs/Tipe Data/Row|Row]], sehingga guru memilih siswa dari data induk, bukan mengetik nama. Satu siswa selalu menunjuk ke satu baris yang sama.

## Sebelum Memulai

- Tahap [[Example/Satu Tempat untuk Data Akademik Sekolah/Membuat Data Induk Siswa]] sudah selesai.
- Semua komponen di halaman ini dibuat di folder [[^field/folder|Akademik]].

## Membuat Enum Status Kehadiran

Status kehadiran dipilih dari daftar agar rekap kehadiran dapat dihitung tanpa membersihkan tulisan bebas.

1. Klik kanan folder [[^field/folder|Akademik]], klik [[^field/add|Add]], klik [[^field|Data]], lalu klik [[^field/enum|Enum]]. Dialog [[^field|Create Enum]] terbuka dengan `Akademik` di bagian kiri baris [[^field|Name]].
2. Isi [[^field|Name...]] dengan `Status Kehadiran` dan [[^field|Description]] dengan `Pilihan status presensi harian.`
3. Klik [[^field|Select Data Format...]], lalu pilih [[^field|Short Text]].
4. Klik [[^button|Create]].
5. Pada halaman kerja Enum, tambahkan EnumData berikut dengan [[^button/add|Add Row]], lalu klik [[^button/save|Save]] pada setiap baris.

| Name | Description | Value |
|-|-|-|
| `Hadir` | `Siswa hadir di kelas` | `H` |
| `Sakit` | `Tidak hadir karena sakit` | `S` |
| `Izin` | `Tidak hadir dengan izin` | `I` |
| `Alpa` | `Tidak hadir tanpa keterangan` | `A` |

>**success** Status kehadiran tersedia
>Enum [[^field/enum|Status Kehadiran]] berisi empat baris. Setelah [[^button|Refresh]], urutannya menjadi Alpa, Hadir, Izin, dan Sakit karena daftar diurutkan menurut Name.

## Membuat Enum Tindak Lanjut

Enum ini menjadi status tindak lanjut nilai. Pada tahap berikutnya, Flow mengisi status [[^value/enumdata|Perlu Remedial]] secara otomatis, dan guru memindahkannya ke status berikutnya.

1. Klik kanan folder [[^field/folder|Akademik]], klik [[^field/add|Add]], klik [[^field|Data]], lalu klik [[^field/enum|Enum]].
2. Isi [[^field|Name...]] dengan `Tindak Lanjut` dan [[^field|Description]] dengan `Status tindak lanjut nilai di bawah batas tuntas.`
3. Klik [[^field|Select Data Format...]], lalu pilih [[^field|Short Text]].
4. Klik [[^button|Create]].
5. Tambahkan EnumData berikut dengan [[^button/add|Add Row]], lalu klik [[^button/save|Save]] pada setiap baris.

| Name | Description | Value |
|-|-|-|
| `Perlu Remedial` | `Nilai di bawah batas tuntas, belum dijadwalkan` | `1` |
| `Remedial Dijadwalkan` | `Jadwal remedial sudah disampaikan ke siswa` | `2` |
| `Selesai` | `Remedial sudah dilaksanakan` | `3` |

>**success** Status tindak lanjut tersedia
>Enum [[^field/enum|Tindak Lanjut]] berisi tiga status. Di Area Manajemen Folder, folder Akademik kini menampilkan Status Kehadiran dan Tindak Lanjut.

## Membuat Table Kehadiran

Setiap baris Table Kehadiran mencatat satu siswa pada satu tanggal.

1. Klik kanan folder [[^field/folder|Akademik]], klik [[^field/add|Add]], klik [[^field|Data]], lalu klik [[^field/table|Table]]. Dialog [[^field|Create Table]] terbuka dengan `Akademik` di bagian kiri baris [[^field|Name]].
2. Isi [[^field|Name...]] dengan `Kehadiran` dan [[^field|Description]] dengan `Presensi harian siswa.`
3. Klik [[^button/add|Add Column]] untuk setiap Column, lalu isi sesuai tabel berikut.

| Name | Format | Header | Description | Alias |
|-|-|-|-|-|
| `Siswa` | [[^field|Row]] | Table [[^field/table|Siswa]] | `Siswa yang dicatat` | |
| `Tanggal` | [[^field|Date]] | N/A | `Tanggal presensi` | ✓ |
| `Status` | [[^field|EnumData]] | Enum [[^field/enum|Status Kehadiran]] | `Status presensi` | |
| `Keterangan` | [[^field|Short Text]] | N/A | `Alasan bila tidak hadir` | |

4. Format [[^field|Row]], [[^field|Date]], dan [[^field|EnumData]] berada di kelompok paling bawah daftar Format, jadi gulir daftar sampai ke bawah. Setelah Format Row atau EnumData dipilih, sel [[^field|Header]] berubah dari N/A menjadi Empty.
5. Klik sel [[^field|Header]] Column Siswa, lalu pilih Table [[^field/table|Siswa]] yang berlokasi `Data Induk/ Satu Tempat untuk Data Akademik Sekolah/`.
6. Klik sel [[^field|Header]] Column Status, lalu pilih Enum [[^field/enum|Status Kehadiran]] yang berlokasi `Akademik/ Satu Tempat untuk Data Akademik Sekolah/`.
7. Klik ikon bintang pada kolom [[^field|Alias]] baris [[^field/column|Tanggal]] sampai berwarna kuning.
8. Klik [[^button|Create]].

![[Example/Satu Tempat untuk Data Akademik Sekolah/Mencatat Kehadiran dan Nilai/add-table-kehadiran.png|Dialog Create Table untuk Table Kehadiran dengan Column Siswa berformat Row, Tanggal sebagai Alias, dan Status dengan Header Status Kehadiran]]

>**warning** Header memuat komponen seluruh Pro
>Daftar [[^field|Header]] menampilkan Table dan Enum dari semua folder di Pro, termasuk yang namanya sama. Periksa lokasi yang tertulis di atas nama komponen sebelum memilih. Setelah dipilih, Header Row hanya menampilkan nama Table.

>**success** Table Kehadiran dibuat
>Halaman kerja Table [[^field/table|Kehadiran]] terbuka dengan kolom ID, Siswa, Tanggal, Status, Keterangan, dan Action, serta tulisan "No Data Found".

## Mengisi Kehadiran

Catat kehadiran sepuluh siswa pada tanggal 2 November 2026.

1. Klik [[^button/add|Add Row]].
2. Klik sel [[^field/column|Siswa]], ketik sebagian nama siswa, lalu pilih siswa dari daftar. Pilihan tampil sebagai `ID - Nama Lengkap`, misalnya `1 - Adi Pratama`.
3. Klik sel [[^field/column|Tanggal]], lalu ketik tanggal atau pilih dari ikon kalender di ujung sel. Urutan tanggal mengikuti pengaturan bahasa peramban. Pada peramban berbahasa Inggris (AS), urutannya bulan/hari/tahun, sehingga 2 November 2026 diketik dan tampil sebagai `11/02/2026`.
4. Klik sel [[^field/column|Status]], lalu pilih status. Pilihan tampil sebagai Name dan Description, misalnya `Hadir - Siswa hadir di kelas`.
5. Isi [[^field/column|Keterangan]] bila ada, lalu klik [[^button/save|Save]] pada baris tersebut.
6. Klik [[^button/add|Add Row]] di bawah baris terakhir, lalu ulangi untuk semua baris berikut.

| Siswa | Tanggal | Status | Keterangan |
|-|-|-|-|
| `1 - Adi Pratama` | 2 November 2026 | [[^value/enumdata|Hadir]] | |
| `2 - Bunga Lestari` | 2 November 2026 | [[^value/enumdata|Hadir]] | |
| `3 - Citra Maharani` | 2 November 2026 | [[^value/enumdata|Sakit]] | `Surat dokter` |
| `4 - Dimas Saputra` | 2 November 2026 | [[^value/enumdata|Hadir]] | |
| `5 - Eka Wulandari` | 2 November 2026 | [[^value/enumdata|Hadir]] | |
| `6 - Fajar Nugroho` | 2 November 2026 | [[^value/enumdata|Izin]] | `Lomba sains tingkat kota` |
| `7 - Gita Permata` | 2 November 2026 | [[^value/enumdata|Hadir]] | |
| `8 - Hendra Wijaya` | 2 November 2026 | [[^value/enumdata|Alpa]] | |
| `9 - Intan Safitri` | 2 November 2026 | [[^value/enumdata|Hadir]] | |
| `10 - Joko Santoso` | 2 November 2026 | [[^value/enumdata|Hadir]] | |

7. Klik [[^button|Refresh]] setelah semua baris tersimpan agar kolom ID terisi.

![[Example/Satu Tempat untuk Data Akademik Sekolah/Mencatat Kehadiran dan Nilai/table-kehadiran-terisi.png|Table Kehadiran berisi presensi sepuluh siswa pada 2 November 2026]]

>**success** Kehadiran tercatat
>Table [[^field/table|Kehadiran]] berisi sepuluh baris. Column Siswa menampilkan ID dan nama dari data induk, dan Column Status menampilkan nama serta keterangan status.

## Membuat Table Nilai

Table Nilai mencatat satu nilai per baris. Column [[^field/column|Tindak Lanjut]] dibiarkan kosong saat guru mencatat nilai, karena kolom ini akan diisi otomatis oleh Flow pada tahap berikutnya.

1. Klik kanan folder [[^field/folder|Akademik]], klik [[^field/add|Add]], klik [[^field|Data]], lalu klik [[^field/table|Table]].
2. Isi [[^field|Name...]] dengan `Nilai` dan [[^field|Description]] dengan `Nilai penilaian harian dan semester.`
3. Klik [[^button/add|Add Column]] untuk setiap Column, lalu isi sesuai tabel berikut. Pilih Header dengan cara yang sama seperti pada Table Kehadiran.

| Name | Format | Header | Description | Alias |
|-|-|-|-|-|
| `Siswa` | [[^field|Row]] | Table [[^field/table|Siswa]] | `Siswa yang dinilai` | |
| `Mata Pelajaran` | [[^field|EnumData]] | Enum [[^field/enum|Mata Pelajaran]] | `Mata pelajaran yang dinilai` | |
| `Penilaian` | [[^field|Short Text]] | N/A | `Nama penilaian, misalnya UH 1` | ✓ |
| `Nilai` | [[^field|Number]] | N/A | `Nilai 0 sampai 100` | |
| `Tindak Lanjut` | [[^field|EnumData]] | Enum [[^field/enum|Tindak Lanjut]] | `Diisi otomatis bila nilai di bawah batas tuntas` | |

4. Pastikan Header Mata Pelajaran berlokasi `Data Induk/ Satu Tempat untuk Data Akademik Sekolah/` dan Header Tindak Lanjut berlokasi `Akademik/ Satu Tempat untuk Data Akademik Sekolah/`.
5. Klik ikon bintang pada kolom [[^field|Alias]] baris [[^field/column|Penilaian]] sampai berwarna kuning.
6. Klik [[^button|Create]].

![[Example/Satu Tempat untuk Data Akademik Sekolah/Mencatat Kehadiran dan Nilai/add-table-nilai.png|Dialog Create Table untuk Table Nilai dengan lima Column dan Penilaian sebagai Alias]]

>**success** Table Nilai dibuat
>Halaman kerja Table [[^field/table|Nilai]] terbuka dengan kolom ID, Siswa, Mata Pelajaran, Penilaian, Nilai, Tindak Lanjut, dan Action, serta tulisan "No Data Found".

Biarkan Table Nilai kosong dulu. Nilai contoh dimasukkan pada tahap berikutnya setelah otomasi remedial siap, agar Anda dapat melihat penandaan otomatis bekerja.

>**note** Mengapa Mata Pelajaran tidak dibuat sebagai Table?
>Mata pelajaran cukup berupa daftar pilihan dengan kode, jadi Enum lebih ringan. Gunakan Table bila setiap mata pelajaran perlu menyimpan banyak atribut, misalnya guru pengampu dan jumlah jam.

> **checkpoint**
> [  ] Enum Status Kehadiran berisi Hadir, Sakit, Izin, dan Alpa.
> [  ] Enum Tindak Lanjut berisi Perlu Remedial, Remedial Dijadwalkan, dan Selesai.
> [  ] Table Kehadiran memiliki Column Siswa (Row ke Siswa), Tanggal, Status, Keterangan, dan berisi sepuluh baris.
> [  ] Table Nilai memiliki Column Siswa, Mata Pelajaran, Penilaian, Nilai, dan Tindak Lanjut, tanpa baris.
