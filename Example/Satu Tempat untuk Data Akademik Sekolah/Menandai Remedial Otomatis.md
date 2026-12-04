---
status: release
title: Menandai Remedial Otomatis
description: Menyimpan batas tuntas di Variable dan membuat Flow yang menandai nilai di bawah batas sebagai Perlu Remedial setiap kali nilai baru dicatat.
pageDecoration:
  tree:
    priority: 60
---
# Menandai Remedial Otomatis

Objektif halaman ini: menghubungkan Table [[^field/table|Nilai]] ke satu [[Docs/Modul Logic/Flow/Apa itu Flow|Flow]] yang menandai nilai di bawah batas tuntas. Setiap kali guru mencatat nilai baru, Flow membandingkannya dengan batas tuntas yang disimpan di [[Docs/Modul Data/Variable/Apa itu Variable|Variable]], lalu mengisi Column [[^field/column|Tindak Lanjut]] dengan [[^value/enumdata|Perlu Remedial]]. Wali kelas tidak perlu lagi merekap nilai menjelang rapor untuk mengetahui siapa yang perlu remedial.

<!--
  * [TODO] Pengujian 2026-12-04 berhenti di substep "Menambahkan Flow Block": field Column pada TableData Getter dan Table Column tidak menampilkan pilihan (error penghenti, lihat Example/Satu Tempat untuk Data Akademik Sekolah/note/error.md). Bagian "Menyimpan Batas Tuntas di Variable", "Membuat Flow Deteksi Remedial", dan "Menghubungkan Event Table Nilai" sudah diuji. Langkah TableData Getter (Column), Variable Value, If, Data Passer 2, TableData Setter, koneksinya, serta "Mencatat Nilai dan Memeriksa Hasil" belum diuji. Ganti placeholder flow-deteksi-remedial.png dan table-nilai-tertandai.png setelah pengujian dilanjutkan.
-->

## Sebelum Memulai

- Tahap [[Example/Satu Tempat untuk Data Akademik Sekolah/Mencatat Kehadiran dan Nilai]] sudah selesai, dan Table Nilai masih kosong.
- Flow dibuat di folder [[^field/folder|Akademik]].

Berikut gambaran alur yang akan Anda bangun. Flow hanya dijalankan saat baris baru ditambahkan, karena Table Nilai menghubungkan Event Create saja ke Flow ini.

```mermaid
flowchart TB
  T@{ shape: database, label: "**Table**<br/>Nilai" } -.->|&nbsp;Create&nbsp;| E@{ shape: rounded, label: "**Table Row Event**" }
  E -->|"&nbsp;**[Row]**&nbsp;"| B@{ shape: rounded, label: "**Data Branch 2**" }
  B -->|"&nbsp;**[Row]**&nbsp;<br>Output 1"| G@{ shape: rounded, label: "**TableData Getter**<br>Column Nilai" }
  G -->|"&nbsp;**[Number]**&nbsp;<br>TableData"| IN@{ shape: rounded, label: "**If**<br>Nilai < batas tuntas?" }
  V@{ shape: rounded, label: "**Variable Value**<br>batas_tuntas" } -->|"&nbsp;**[Number]**&nbsp;<br>Value"| IN
  B -->|"&nbsp;**[Row]**&nbsp;<br>Output 2"| P@{ shape: rounded, label: "**Data Passer 2**" }
  IN -->|"&nbsp;True&nbsp;"| P
  P -->|"&nbsp;**[Row]**&nbsp;<br>Pass 1"| S@{ shape: rounded, label: "**TableData Setter**<br>Tindak Lanjut = Perlu Remedial" }
  S --> D@{ shape: circle, label: "Selesai" }
```

| Langkah | Flow Block | Peran dalam alur | Hasil |
|-|-|-|-|
| 1 | [[Docs/Modul Logic/Flow/Flow Block/Event/Table Row Event|Table Row Event Block]] | Terpicu saat baris baru ditambahkan ke Table Nilai | Row nilai yang baru |
| 2 | [[Docs/Modul Logic/Flow/Flow Block/Input dan Output/Branch|Branch Block]] (Data Branch 2) | Membagi Row ke dua block, karena satu output hanya dapat terhubung ke satu input | Row yang sama di dua output |
| 3 | [[Docs/Modul Logic/Flow/Flow Block/Data Table/TableData Getter|TableData Getter Block]] | Mengambil isi Column Nilai dari Row | Angka nilai |
| 4 | [[Docs/Modul Logic/Flow/Flow Block/Data Variable/Variable Value|Variable Value Block]] | Mengambil batas tuntas dari Variable | Angka batas tuntas |
| 5 | [[Docs/Modul Logic/Flow/Flow Block/Operator/Boolean/If|If Operator Block]] | Membandingkan nilai dengan batas tuntas | Output True hanya keluar bila nilai di bawah batas |
| 6 | [[Docs/Modul Logic/Flow/Flow Block/Input dan Output/Passer|Passer Block]] (Data Passer 2) | Menahan Row sampai If menghasilkan True | Row diteruskan hanya bila nilai di bawah batas |
| 7 | [[Docs/Modul Logic/Flow/Flow Block/Data Table/TableData Setter|TableData Setter Block]] | Mengisi Tindak Lanjut pada Row tersebut | Tindak Lanjut menjadi Perlu Remedial |

## Menyimpan Batas Tuntas di Variable

Batas tuntas disimpan di Variable agar dapat diubah di satu tempat tanpa menyentuh Flow. Angka `75` pada tutorial ini adalah contoh. Gunakan batas tuntas yang berlaku di sekolah Anda.

1. Buka halaman awal Pro, yaitu halaman Welcome yang tampil saat Anda membuka alamat Pro dan berisi kartu New Variable, New Enum, New Table, dan seterusnya.
2. Klik kartu [[^button/add|New Variable]]. Halaman kerja [[^field/variable|Variable]] terbuka dengan kolom Name, Type, Value, Description, Created At, Updated At, dan Action.
3. Klik [[^button/add|Add Row]]. Baris baru muncul dengan [[^field|Name...]], [[^field|Select...]] pada Type, dan tulisan merah [[^field|N/A Type]] pada Value.
4. Isi baris baru sesuai tabel berikut. Pilih [[^field|Number]] pada daftar Type yang tersusun menurut abjad.

| Name | Type | Value | Description |
|-|-|-|-|
| `batas_tuntas` | [[^field|Number]] | `75` | `Batas nilai tuntas (contoh) untuk semua mata pelajaran` |

5. Klik [[^button/save|Save]], lalu klik [[^button|Refresh]].
6. Periksa baris `batas_tuntas`. Bila Value atau Description masih kosong setelah Refresh, isi kembali kolom yang kosong, klik [[^button/save|Save]], lalu klik [[^button|Refresh]] lagi.

![[Example/Satu Tempat untuk Data Akademik Sekolah/Menandai Remedial Otomatis/variable-batas-tuntas.png|Halaman kerja Variable dengan baris batas_tuntas bertipe Number bernilai 75]]

>**success** Batas tuntas tersimpan
>Setelah Refresh, baris `batas_tuntas` menampilkan Type Number, Value 75, dan Description yang Anda isi. Tombol [[^button/save|Save]] pada baris itu berwarna abu-abu.

>**warning** Baris Variable dapat tersimpan sebelum Anda klik Save
>Saat Type dipilih atau kolom Value ditinggalkan, baris dapat langsung tersimpan sebagian dan muncul pesan "Error : Failed to save data". Tampilan Type dan Value juga dapat kembali ke Select... dan N/A Type. Klik [[^button|Refresh]] untuk melihat isi yang benar-benar tersimpan, lalu lengkapi kolom yang masih kosong.

>**note** Variable dipakai bersama di satu Pro
>Halaman Variable memuat semua Variable di Pro, termasuk milik tim lain. Ubah hanya baris `batas_tuntas`. Bila batas berbeda per mata pelajaran, simpan batasnya pada [[^field|Value]] Enum Mata Pelajaran, lalu ambil nilainya di Flow.

## Membuat Flow Deteksi Remedial

1. Klik kanan folder [[^field/folder|Akademik]], klik [[^field/add|Add]], klik [[^field|Logic]], lalu klik [[^field/flow|Flow]].
2. Dialog pembuatan terbuka dengan `Akademik` di bagian kiri baris [[^field|Name]]. Isi [[^field|Name...]] dengan `Deteksi Remedial` dan [[^field|Description]] dengan `Menandai nilai di bawah batas tuntas sebagai Perlu Remedial.`
3. Klik [[^button|Create]].

>**success** Flow dibuat
>Halaman kerja Flow [[^field/flow|Deteksi Remedial]] terbuka. Bilah navigasinya berisi [[^button/edit|Edit]], [[^button|Refresh]], deretan angka Activity, dan kolom Search Flow Data. Blueprint sudah berisi dua block contoh, yaitu Pulser yang terhubung ke Error Message bertuliskan "Hello World! Let's Start Deteksi Remedial!".

Hapus kedua block contoh agar Blueprint hanya berisi alur remedial.

1. Klik kanan judul block Pulser, lalu klik [[^button/delete|Delete]].
2. Pada dialog [[^field|Delete Block]], klik [[^button|Remove]].
3. Ulangi untuk block Error Message.

## Menambahkan Flow Block

Setiap Flow Block ditambahkan dengan klik kanan pada bagian kosong Blueprint, klik [[^field/add|Add]], lalu memilih kategori dan block. Block baru muncul di titik tempat Anda klik kanan, jadi klik kanan di area yang masih kosong. Selengkapnya lihat [[Docs/Modul Logic/Flow/Flow Block/Menambahkan]].

Tambahkan tujuh block berikut dari kiri ke kanan, lalu atur isiannya.

| No | Jalur menu | Isian pada block |
|-|-|-|
| 1 | [[^field|Event]], lalu [[^field|Table Row Event]] | - |
| 2 | [[^field|I/O]], [[^field|Branch]], lalu [[^field|Data Branch 2]] | Klik kanan tulisan N/A Type pada [[^input|Input]], klik [[^field|Change Type]], lalu pilih [[^field|Row]] |
| 3 | [[^field|Data]], [[^field|Table]], lalu [[^field|TableData Getter]] | [[^input|Column]]: Column [[^field/column|Nilai]] dari Table Nilai |
| 4 | [[^field|Data]], [[^field|Variable]], lalu [[^field|Variable Value]] | [[^input|Variable]]: `batas_tuntas` |
| 5 | [[^field|Operator]], [[^field|Boolean]], lalu [[^field|If]] | [[^input|Operator]] `<` |
| 6 | [[^field|I/O]], [[^field|Passer]], lalu [[^field|Data Passer 2]] | Ubah tipe [[^input|Data 1]] menjadi Row dan [[^input|Data 2]] menjadi Boolean |
| 7 | [[^field|Data]], [[^field|Table]], lalu [[^field|TableData Setter]] | [[^input|Column]]: Column [[^field/column|Tindak Lanjut]] dari Table Nilai. Ubah tipe [[^input|Value]] menjadi EnumData, lalu pilih [[^value/enumdata|Perlu Remedial]] |

>**note** Tipe data input
>Input yang masih bertuliskan [[^field|N/A Type]] berwarna merah belum memiliki tipe data dan akan membuat block berstatus [[^flowstate/Fatal Error]]. Klik kanan tulisan N/A Type, klik [[^field|Change Type]], lalu pilih tipe data dari daftar yang tersusun menurut abjad. Setelah tipe dipilih, tulisan berubah menjadi Empty.

## Menghubungkan Flow Block

Hubungkan output (titik hijau di sisi kanan block) ke input (segitiga di sisi kiri block lain) dengan klik-tahan pada output, arahkan ke input, lalu lepaskan. Garis penghubung langsung tampil. Selengkapnya lihat [[Docs/Modul Logic/Flow/Flow Block/Menghubungkan Koneksi]].

| Dari (output) | Ke (input) |
|-|-|
| Table Row Event, [[^output|Row]] | Data Branch 2, [[^input|Input]] |
| Data Branch 2, [[^output|Output 1]] | TableData Getter, [[^input|Row]] |
| Data Branch 2, [[^output|Output 2]] | Data Passer 2, [[^input|Data 1]] |
| TableData Getter, [[^output|TableData]] | If, [[^input|A]] |
| Variable Value, [[^output|Value]] | If, [[^input|B]] |
| If, [[^output|True]] | Data Passer 2, [[^input|Data 2]] |
| Data Passer 2, [[^output|Pass 1]] | TableData Setter, [[^input|Row]] |

![[Example/Satu Tempat untuk Data Akademik Sekolah/Menandai Remedial Otomatis/flow-deteksi-remedial.png|Blueprint Flow Deteksi Remedial dengan tujuh Flow Block yang sudah terhubung]]

<!--
  * [TODO] Ganti placeholder dengan screenshot Blueprint yang memuat tujuh block terhubung setelah pengujian dilanjutkan. Anotasi nomor 1 sampai 7 sesuai tabel Menambahkan Flow Block.
-->

>**success** Alur tersusun
>Tujuh block saling terhubung seperti diagram di awal halaman dan tidak ada input yang masih [[^field|N/A Type]].

>**note** Mengapa memakai Passer?
>Sebuah block baru diproses setelah semua block yang terhubung ke inputnya selesai, dan output [[^output|True]] hanya keluar bila perbandingan benar. Karena Data 2 pada Passer terhubung ke True, TableData Setter hanya berjalan bila nilai di bawah batas tuntas. Selengkapnya lihat [[Docs/Modul Logic/Flow/Flow Block/Syarat Eksekusi]].

## Menghubungkan Event Table Nilai

Flow baru berjalan setelah Table Nilai dihubungkan ke Table Row Event milik Flow. Event Create dipilih agar Flow hanya berjalan untuk nilai yang baru dicatat. Selengkapnya lihat [[Docs/Modul Data/Table/Mengotomasi]].

1. Buka Table [[^field/table|Nilai]].
2. Klik [[^button/event|Event]] pada bilah navigasi. Dialog [[^field|Nilai's Table Event]] terbuka dengan tiga baris: Create, Update, dan Delete.
3. Klik kolom pada baris [[^field|Create]], lalu pilih `Deteksi Remedial : Table Row Event`. Daftar menampilkan Table Row Event dari semua Flow di Pro dengan format `<nama Flow> : Table Row Event`.
4. Biarkan baris Update dan Delete kosong.
5. Klik [[^button|Update]].

![[Example/Satu Tempat untuk Data Akademik Sekolah/Menandai Remedial Otomatis/event-table-nilai.png|Dialog Nilai's Table Event dengan Deteksi Remedial Table Row Event pada baris Create]]

>**success** Event terhubung
>Dialog tertutup. Saat Anda klik [[^button/event|Event]] lagi, baris Create menampilkan `Deteksi Remedial : Table Row Event`. Setiap baris baru di Table Nilai kini memicu Flow.

>**warning** Lengkapi Flow sebelum mencatat nilai
>Begitu Event terhubung, setiap baris baru di Table Nilai langsung menjalankan Flow. Pastikan semua block sudah terisi dan terhubung sebelum guru mulai mencatat nilai.

## Mencatat Nilai dan Memeriksa Hasil

Sekarang masukkan sepuluh nilai Ulangan Harian 1. Biarkan Column [[^field/column|Tindak Lanjut]] kosong.

1. Buka Table [[^field/table|Nilai]] dan klik [[^button/add|Add Row]].
2. Pilih [[^field/column|Siswa]] dengan mengetik sebagian nama, lalu pilih [[^field/column|Mata Pelajaran]]. Isi [[^field/column|Penilaian]] dan [[^field/column|Nilai]].
3. Klik [[^button/save|Save]].
4. Klik [[^button/add|Add Row]] di bawah baris terakhir, lalu ulangi untuk semua baris berikut.

| Siswa | Mata Pelajaran | Penilaian | Nilai |
|-|-|-|-|
| `1 - Adi Pratama` | [[^value/enumdata|Matematika]] | `UH 1 Matematika` | `82` |
| `2 - Bunga Lestari` | [[^value/enumdata|Matematika]] | `UH 1 Matematika` | `90` |
| `3 - Citra Maharani` | [[^value/enumdata|Matematika]] | `UH 1 Matematika` | `74` |
| `4 - Dimas Saputra` | [[^value/enumdata|Matematika]] | `UH 1 Matematika` | `68` |
| `5 - Eka Wulandari` | [[^value/enumdata|Bahasa Indonesia]] | `UH 1 Bahasa Indonesia` | `88` |
| `6 - Fajar Nugroho` | [[^value/enumdata|Fisika]] | `UH 1 Fisika` | `79` |
| `7 - Gita Permata` | [[^value/enumdata|Fisika]] | `UH 1 Fisika` | `71` |
| `8 - Hendra Wijaya` | [[^value/enumdata|Fisika]] | `UH 1 Fisika` | `85` |
| `9 - Intan Safitri` | [[^value/enumdata|Bahasa Indonesia]] | `UH 1 Bahasa Indonesia` | `77` |
| `10 - Joko Santoso` | [[^value/enumdata|Bahasa Indonesia]] | `UH 1 Bahasa Indonesia` | `65` |

5. Klik [[^button|Refresh]] pada bilah navigasi Table Nilai.

>**success** Remedial tertandai otomatis
>Empat baris dengan nilai di bawah 75 (Citra 74, Dimas 68, Gita 71, dan Joko 65) kini berisi [[^value/enumdata|Perlu Remedial]] pada Column Tindak Lanjut. Baris lain tetap kosong.

![[Example/Satu Tempat untuk Data Akademik Sekolah/Menandai Remedial Otomatis/table-nilai-tertandai.png|Table Nilai dengan empat baris bertanda Perlu Remedial]]

<!--
  * [TODO] Ganti placeholder dengan screenshot Table Nilai setelah Refresh, menonjolkan Column Tindak Lanjut, setelah pengujian dilanjutkan.
-->

Untuk melihat jalannya Flow, buka Flow [[^field/flow|Deteksi Remedial]] lalu klik deretan angka Activity di sebelah [[^button|Refresh]] untuk membuka [[Docs/Modul Logic/Flow/Flow Activity]]. Setiap nilai yang disimpan menghasilkan satu Activity.

>**note** Perubahan oleh Flow tidak memicu Flow kembali
>Saat TableData Setter mengisi Tindak Lanjut, perubahan itu tidak memicu Table Row Event lagi, sehingga Flow tidak berjalan berulang.

>**warning** Hanya nilai baru yang diperiksa
>Flow memeriksa nilai saat baris ditambahkan (Event Create), termasuk baris yang masuk lewat impor. Nilai yang sudah ada sebelum Event dihubungkan, atau nilai yang diubah setelah disimpan, tidak diperiksa ulang. Bila guru salah mengetik nilai, perbaiki nilainya lalu sesuaikan Tindak Lanjut secara manual.

> **checkpoint**
> [  ] Variable batas_tuntas bernilai 75 tersedia.
> [  ] Flow Deteksi Remedial berisi tujuh Flow Block yang terhubung tanpa N/A Type.
> [  ] Event Create Table Nilai terhubung ke Table Row Event milik Flow Deteksi Remedial.
> [  ] Sepuluh nilai tercatat dan empat di antaranya otomatis bertanda Perlu Remedial.
