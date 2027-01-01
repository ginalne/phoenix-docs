---
status: release
title: Membuat Data Induk Siswa
description: Membuat Enum Kelas, Enum Mata Pelajaran, dan Table Siswa sebagai satu-satunya sumber data siswa SMA Nusantara Mandiri.
pageDecoration:
  tree:
    priority: 80
---
# Membuat Data Induk Siswa

Objektif halaman ini: membuat data induk, yaitu dua [[Docs/Modul Data/Enum/Apa itu Enum|Enum]] (Kelas dan Mata Pelajaran) dan satu [[Docs/Modul Data/Table/Apa itu Table|Table]] Siswa, sebagai satu kesatuan. Setiap siswa cukup dicatat sekali di Table Siswa. Nilai dan kehadiran pada tahap berikutnya memilih siswa dari Table ini, sehingga nama siswa tidak lagi ditulis ulang dengan ejaan berbeda di banyak file.

## Sebelum Memulai

- Tahap [[Example/Satu Tempat untuk Data Akademik Sekolah/Menyiapkan Struktur Folder]] sudah selesai.
- Semua komponen di halaman ini dibuat di folder [[^field/folder|Data Induk]].

## Membuat Enum Kelas

Enum menyimpan daftar pilihan yang dipakai berulang. Dengan Enum Kelas, kelas siswa dipilih dari daftar, bukan diketik, sehingga tidak ada lagi "X-1", "X 1", dan "Kelas 10-1" untuk kelas yang sama.

1. Klik kanan folder [[^field/folder|Data Induk]], klik [[^field/add|Add]], klik [[^field|Data]], lalu klik [[^field/enum|Enum]]. Dialog [[^field|Create Enum]] terbuka, dan bagian kiri baris [[^field|Name]] sudah bertuliskan `Data Induk`.
2. Isi kolom [[^field|Name...]] dengan `Kelas`.
3. Isi [[^field|Description]] dengan `Daftar kelas beserta wali kelasnya.`
4. Klik kolom [[^field|Format]] ([[^field|Select Data Format...]]), lalu pilih [[^field|Short Text]] pada kelompok String.
5. Biarkan [[^field|Header]] (N/A) dan [[^field|Strict On Selected]] (aktif) sesuai bawaan.
6. Klik [[^button|Create]].

![[Example/Satu Tempat untuk Data Akademik Sekolah/Membuat Data Induk Siswa/add-enum-kelas.png|Dialog Create Enum dengan folder Data Induk, nama Kelas, dan Format Short Text]]

>**success** Enum Kelas dibuat
>Enum [[^field/enum|Kelas]] muncul di bawah folder Data Induk dan halaman kerjanya terbuka di tab baru. Tabelnya memiliki kolom Name, Description, Value, Selectable, dan Action, dengan tulisan "No Data Found" karena belum ada isi.

## Mengisi Kelas

[[Docs/Tipe Data/EnumData]] adalah isi sebuah Enum. Tutorial ini memakai dua kelas contoh. Kolom [[^field|Value]] diisi nama wali kelas agar informasi wali kelas ikut tersimpan. Kolom [[^field|Description]] ikut tampil saat kelas dipilih di Table, misalnya `X-1 - Kelas X 1`.

1. Pada halaman kerja Enum [[^field/enum|Kelas]], klik [[^button/add|Add Row]]. Baris baru muncul dengan sakelar [[^field|Selectable]] bernilai Yes.
2. Klik setiap sel lalu isi [[^field|Name]], [[^field|Description]], dan [[^field|Value]] sesuai tabel di bawah.
3. Klik [[^button/save|Save]] pada baris tersebut. Tombol [[^button/save|Save]] menjadi abu-abu dan tombol [[^button/delete|Delete]] muncul, tanda baris sudah tersimpan.
4. Klik [[^button/add|Add Row]] di bawah baris terakhir, lalu ulangi untuk kelas berikutnya.

| Name | Description | Value |
|-|-|-|
| `X-1` | `Kelas X 1` | `Ratna Sari` |
| `X-2` | `Kelas X 2` | `Bagus Hartono` |

![[Example/Satu Tempat untuk Data Akademik Sekolah/Membuat Data Induk Siswa/enum-kelas-terisi.png|Halaman kerja Enum Kelas berisi X-1 dan X-2 beserta wali kelas pada Value]]

>**success** Dua kelas tersimpan
>Enum Kelas berisi dua baris, X-1 dan X-2. Setelah Anda klik [[^button|Refresh]], keterangan di bawah tabel menjadi "Show 2 of 2 items".

## Membuat Enum Mata Pelajaran

Mata pelajaran juga dipilih dari daftar agar rekap nilai per mata pelajaran konsisten.

1. Klik kanan folder [[^field/folder|Data Induk]], klik [[^field/add|Add]], klik [[^field|Data]], lalu klik [[^field/enum|Enum]].
2. Isi [[^field|Name...]] dengan `Mata Pelajaran` dan [[^field|Description]] dengan `Daftar mata pelajaran beserta kodenya.`
3. Pilih [[^field|Format]] [[^field|Short Text]].
4. Klik [[^button|Create]].
5. Tambahkan EnumData berikut dengan [[^button/add|Add Row]], lalu klik [[^button/save|Save]] pada setiap baris.

| Name | Description | Value |
|-|-|-|
| `Matematika` | `Mata pelajaran wajib` | `MTK` |
| `Bahasa Indonesia` | `Mata pelajaran wajib` | `BIN` |
| `Fisika` | `Mata pelajaran peminatan` | `FIS` |

>**success** Tiga mata pelajaran tersimpan
>Enum [[^field/enum|Mata Pelajaran]] berisi tiga baris. Setelah [[^button|Refresh]], urutannya menjadi Bahasa Indonesia, Fisika, dan Matematika karena daftar diurutkan menurut Name.

## Membuat Table Siswa

Table Siswa adalah data induk siswa. Column [[^field/column|Nama Lengkap]] dijadikan Alias, sehingga saat Table lain memilih siswa, pilihan menampilkan nama siswa, bukan hanya nomor ID.

1. Klik kanan folder [[^field/folder|Data Induk]], klik [[^field/add|Add]], klik [[^field|Data]], lalu klik [[^field/table|Table]]. Dialog [[^field|Create Table]] terbuka dengan `Data Induk` di bagian kiri baris [[^field|Name]].
2. Isi kolom [[^field|Name...]] dengan `Siswa` dan [[^field|Description]] dengan `Data induk siswa SMA Nusantara Mandiri.`
3. Pada bagian [[^field|Column]], klik [[^button/add|Add Column]] untuk setiap Column, lalu isi sesuai tabel berikut.

| Name | Format | Header | Description | Alias |
|-|-|-|-|-|
| `NIS` | [[^field|Short Text]] | N/A | `Nomor induk siswa` | |
| `Nama Lengkap` | [[^field|Short Text]] | N/A | `Nama sesuai dokumen resmi` | ✓ |
| `Kelas` | [[^field|EnumData]] | Enum [[^field/enum|Kelas]] | `Kelas saat ini` | |

4. Untuk Column Kelas, klik sel [[^field|Format]], ketik `EnumData`, lalu pilih [[^field|EnumData]]. Sel [[^field|Header]] berubah dari N/A menjadi Empty.
5. Klik sel [[^field|Header]] pada Column Kelas. Daftar menampilkan semua Enum di Pro beserta lokasi foldernya. Pilih [[^field/enum|Kelas]] yang berlokasi `Data Induk/ Satu Tempat untuk Data Akademik Sekolah/`.
6. Klik ikon bintang pada kolom [[^field|Alias]] baris [[^field/column|Nama Lengkap]] sampai bintangnya berwarna kuning.
7. Klik [[^button|Create]].

![[Example/Satu Tempat untuk Data Akademik Sekolah/Membuat Data Induk Siswa/add-table-siswa.png|Dialog Create Table untuk Table Siswa dengan tiga Column, Header Kelas, dan bintang Alias pada Nama Lengkap]]

>**warning** Pilih Enum dari folder yang benar
>Daftar [[^field|Header]] memuat Enum dari seluruh Pro, termasuk Enum lain yang namanya mirip. Pastikan lokasi yang tertulis di atas nama Enum adalah `Data Induk/ Satu Tempat untuk Data Akademik Sekolah/`.

>**success** Table Siswa dibuat
>Halaman kerja Table [[^field/table|Siswa]] terbuka dengan kolom ID, NIS, Nama Lengkap, Kelas, dan Action, serta tulisan "No Data Found".

## Mengisi Data Siswa

Masukkan sepuluh siswa contoh, lima siswa per kelas.

1. Klik [[^button/add|Add Row]].
2. Klik sel [[^field/column|NIS]] dan [[^field/column|Nama Lengkap]], lalu ketik isinya.
3. Klik sel [[^field/column|Kelas]], lalu pilih kelas dari daftar. Pilihan tampil sebagai Name dan Description, misalnya `X-1 - Kelas X 1`.
4. Klik [[^button/save|Save]] pada baris tersebut.
5. Klik [[^button/add|Add Row]] di bawah baris terakhir, lalu ulangi untuk semua siswa pada tabel berikut.

| NIS | Nama Lengkap | Kelas |
|-|-|-|
| `2026001` | `Adi Pratama` | [[^value/enumdata|X-1]] |
| `2026002` | `Bunga Lestari` | [[^value/enumdata|X-1]] |
| `2026003` | `Citra Maharani` | [[^value/enumdata|X-1]] |
| `2026004` | `Dimas Saputra` | [[^value/enumdata|X-1]] |
| `2026005` | `Eka Wulandari` | [[^value/enumdata|X-1]] |
| `2026006` | `Fajar Nugroho` | [[^value/enumdata|X-2]] |
| `2026007` | `Gita Permata` | [[^value/enumdata|X-2]] |
| `2026008` | `Hendra Wijaya` | [[^value/enumdata|X-2]] |
| `2026009` | `Intan Safitri` | [[^value/enumdata|X-2]] |
| `2026010` | `Joko Santoso` | [[^value/enumdata|X-2]] |

>**note** Baris tersimpan otomatis
>Baris juga tersimpan sendiri beberapa saat setelah Anda berpindah ke baris lain. Tombol [[^button/save|Save]] yang berwarna abu-abu dan kolom ID yang terisi menandakan baris sudah tersimpan. Angka di samping Table pada Area Manajemen Folder ikut bertambah.

![[Example/Satu Tempat untuk Data Akademik Sekolah/Membuat Data Induk Siswa/table-siswa-terisi.png|Table Siswa berisi sepuluh siswa dari kelas X-1 dan X-2 dengan ID 1 sampai 10]]

>**success** Data induk siswa siap
>Table [[^field/table|Siswa]] berisi sepuluh baris dengan ID 1 sampai 10. Ketik `Dimas` di kolom [[^field|Search Table Data...]] lalu tekan Enter. Tabel hanya menampilkan baris Dimas Saputra, tanda data dapat dicari. Hapus kata pencarian untuk menampilkan semua baris lagi.

>**note** Data penuh lewat impor
>Untuk 600 siswa, Anda tidak perlu mengetik satu per satu. Siapkan file dari spreadsheet lama, rapikan ejaan nama sekali saja, lalu masukkan lewat fitur impor. Selengkapnya lihat [[Docs/Modul Data/Table/Mengimpor]].

> **checkpoint**
> [  ] Enum Kelas berisi X-1 dan X-2 dengan wali kelas pada Value.
> [  ] Enum Mata Pelajaran berisi Matematika, Bahasa Indonesia, dan Fisika.
> [  ] Table Siswa memiliki Column NIS, Nama Lengkap (Alias), dan Kelas.
> [  ] Table Siswa berisi sepuluh siswa contoh.
