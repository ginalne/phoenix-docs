---
    status: release
    title: "Binding dalam Elemen Form"
    description:  Penjelasan Binding pada Form, yaitu cara Layout terikat ke Table (table dan pivot) dan Elemen input terikat ke Column, termasuk Alias, title Submission, dan binding checker.
    pageDecoration:
      tree:
        priority: 4
---
# Binding dalam Elemen Form

>**note** Binding merupakan bagian dari [[Docs/Modul Interface/Form/Apa itu Form#Properties Panel|Properties Panel]] pada Elemen di komponen [[Docs/Modul Interface/Form/Apa itu Form|Form]], salah satu komponen dalam modul [[Docs/Modul Interface/Pengenalan|Interface]] di Phoenix.

Binding adalah pengaturan yang mengikat Elemen Form ke data di [[Docs/Modul Data/Table/Apa itu Table|Table]]. Elemen layout terikat ke Table sebagai header, sedangkan Elemen input terikat ke [[Docs/Tipe Data/Column|Column]]. Dengan Binding, isian pengisi tersimpan sebagai [[Docs/Tipe Data/Row|Row]] tanpa Anda perlu membuat alur penyimpanan sendiri.

Binding juga menjadi dasar relasi antar Table pada satu Form, penanda title [[Docs/Modul Interface/Form/Apa itu Form#Submission List|Submission]], dan Alias yang memungkinkan Elemen lain merujuk isian sebuah Elemen.

## Jenis Binding

| Elemen | Binding | Yang dipilih |
| ------ | ------- | ------------ |
| Elemen layout | Binding Type [[^value/radio|Table]] atau [[^value/radio|Pivot]] | [[Docs/Tipe Data/Table]] sebagai header, atau [[Docs/Tipe Data/Column]] sebagai pivot. |
| Elemen input satu isian, misalnya [[Docs/Modul Interface/Form/Elemen/Input/Basic]] | Column | Column dari Table header. Table terisi otomatis dari Layout. |
| Elemen input multi row, yaitu [[Docs/Modul Interface/Form/Elemen/Input/Table]] dan [[Docs/Modul Interface/Form/Elemen/Input/List]] | Pivot | Column dari Table lain (pivot). Table terisi otomatis dari Layout |

### Binding Layout

Setiap Elemen layout memiliki Binding Type yang menjadikannya header bagi Elemen di bawahnya.

#### Table

[[^value/radio|table]] memilih sebuah Table sebagai header Layout. Elemen input di dalam Layout ini akan memilih Column dari Table tersebut.

#### Pivot

[[^value/radio|pivot]] dipakai pada Layout anak bila Layout induknya sudah memiliki [[^value/radio|table]], sebagai relasi lanjutan. Pilihan pivot hanya tersedia bila Table header memiliki relasi:

| Kondisi relasi | Keterangan |
| -------------- | ---------- |
| Table header memiliki Column bertipe [[Docs/Tipe Data/Row|Row]] | Table header menunjuk ke Table lain. |
| Table lain memiliki Column bertipe [[Docs/Tipe Data/Row|Row]] dengan [[^field|Header]] berupa Table header | Table lain menunjuk ke Table header. |

Pada pivot, satu-satunya isian yang dipilih adalah [[^field|Column]], dengan informasi Table yang dimaksud. Bila tidak ada relasi, pilihan pivot kosong.

### Binding Elemen Input

Elemen input tidak memiliki pilihan Binding Type. Anda langsung mengisi [[^field|Column]], sedangkan [[^field|Table]] terisi otomatis dari Layout tempat Elemen berada. Anda cukup memilih [[^field|Column]] dari Table header yang sudah ditunjukkan oleh Phoenix.

Elemen input multi row seperti [[Docs/Modul Interface/Form/Elemen/Input/Table]] dan [[Docs/Modul Interface/Form/Elemen/Input/List]] mengisi [[^field|Column]] dari Table lain (pivot). Table tersebut harus memiliki Column bertipe [[Docs/Tipe Data/Row|Row]] dengan [[^field|Header]] berupa Table header.

### Alias

Alias adalah nama Elemen input di dalam [[Docs/Tipe Data/Expression]], misalnya pada [[Docs/Modul Interface/Form/Elemen/State]] dan [[Docs/Modul Interface/Form/Elemen/Validator]]. Setiap Elemen input sudah memiliki Alias yang dibuat dari [[^field|Label]]. Elemen dengan Label "Jenis Pelanggan" memiliki Alias `jenis_pelanggan`. Bila Labelnya kosong, Alias mengikuti nama [[Docs/Tipe Data/Column]].

Isi kolom [[^field|Alias]] di Properties Panel bila Anda ingin memakai nama sendiri. Alias harus unik dalam satu Form, tanpa membedakan huruf besar dan kecil. Kata yang sudah dipakai Expression, seperti `and` dan `true`, tidak dapat dipakai.

Mengganti Label atau Alias tidak merusak Expression yang sudah ditulis, karena Expression menyimpan Elemennya, bukan namanya.

Contoh: Elemen dengan Alias `email` dapat dirujuk dengan expression `email not empty`.

Alias juga dipakai untuk mengisi Form dari tautan, misalnya `?email=...`. Lihat [[Docs/Modul Interface/Form/Elemen/Value#Mengisi dari Tautan|Mengisi dari Tautan]].

### Title Submission

Saklar [[^field|As Title]] pada Elemen input menjadikan isiannya sebagai title [[Docs/Modul Interface/Form/Submission]]. Biasanya isian yang dipilih adalah nama pengisi, sehingga Submission mudah dicari di Submission List.

Hanya satu Elemen dalam satu Form yang dapat menjadi title. Mengaktifkan [[^field|As Title]] pada Elemen lain memindahkannya. Pengaturan ini tersedia pada Elemen [[Docs/Modul Interface/Form/Elemen/Input/Basic]] dan [[Docs/Modul Interface/Form/Elemen/Input/Quiz]].

## Antarmuka Binding

![[Docs/Modul Interface/Form/properties-binding.png]]

Binding berada di Properties Panel, di bagian paling atas. Bagian yang tampil bergantung pada jenis Elemen.

| Bagian | Fungsi |
| ------ | ------ |
| [[^field|Table]] | Table header. Pada Elemen input terisi otomatis dari Layout. |
| [[^field|Column]] | Column yang diikat oleh Elemen input. |
| [[^field|Alias]] | Nama Elemen di dalam Expression, pada bagian [[^field|Name]]. Bila dibiarkan kosong, Alias otomatis yang dipakai tampil sebagai petunjuk. |
| [[^field|As Title]] | Saklar untuk menjadikan isian sebagai title Submission. |

### Label Binding di Edit Mode

![[Docs/Modul Interface/Form/Elemen/label-binding-form.png]]
Pada [[Docs/Modul Interface/Form/Apa itu Form#Mode View dan Edit|Edit Mode]], Phoenix menampilkan label binding di atas Elemen agar Anda mudah melihat ikatan yang sudah dibuat.

| Label | Warna | Menandai |
| ----- | ----- | -------- |
| Table | Ungu | Layout yang terikat ke Table. |
| Pivot | Biru | Layout yang terikat dengan pivot. |
| Column | Oranye | Elemen input yang terikat ke Column. |

## Mengatur Binding Layout

1. Beralih ke [[Docs/Modul Interface/Form/Apa itu Form#Mode View dan Edit|Edit Mode]]
2. Klik kiri Layout yang ingin diatur
3. Pada bagian [[^field|Binding]] di [[Docs/Modul Interface/Form/Elemen/Mengonfigurasi#Properties Panel]], pilih Binding Type [[^value/radio|table]] atau [[^value/radio|pivot]]
4. Pilih [[Docs/Tipe Data/Table]] sebagai header untuk [[^value/radio|table]], atau pilih [[Docs/Tipe Data/Column|Kolom Pivot]] untuk [[^value/radio|pivot]]
5. Klik [[^button/save|Save]], atau tunggu *auto save* sekitar 3 detik

>**note** Pivot membutuhkan relasi
> Pilihan pivot hanya muncul bila Table header memiliki relasi dengan Table lain. Lihat [[#Pivot]].

## Mengatur Binding Elemen Input

1. Beralih ke [[Docs/Modul Interface/Form/Apa itu Form#Mode View dan Edit|Edit Mode]]
2. Klik kiri Elemen input yang berada di dalam Layout yang sudah terikat
3. Pada bagian [[^field|Binding]], periksa [[^field|Table]] yang terisi otomatis
4. Isi [[^field|Column]]
5. Isi [[^field|Alias]] bila Anda ingin mengganti nama otomatisnya (opsional)
6. Aktifkan [[^field|As Title]] bila isian ini menjadi title Submission (opsional)
7. Klik [[^button/save|Save]], atau tunggu *auto save* sekitar 3 detik

## Binding dan Submission

Binding menentukan bagaimana isian tersimpan saat Form dikirim.

| Situasi | Hasil |
| ------- | ----- |
| Form diisi dari awal | Setiap pengisian menambah [[Docs/Tipe Data/Row|Row]] baru di Table yang terikat. |
| Mengubah isian yang sudah dikirim | Membutuhkan Submission ID. |

Submission ID dapat disalin dari [[Docs/Modul Interface/Form/Apa itu Form#Submission List|Submission List]] di halaman kerja Form lewat tombol [[^button/copy|Copy]]. Di tampilan pengisi, tersedia menu untuk mengakses tautan tersebut. Secara teknis tautan itu tersimpan di *local cache*.

Karena tersimpan di *local cache*, tautan hanya tersedia di perangkat yang sama dan hilang bila cache dihapus. Dalam kasus itu, admin dapat mengirim ulang tautan lewat tombol [[^button/copy|Copy]] agar pengisi dapat mengubah isiannya kembali.

Pengisi tidak membutuhkan pengaturan akses tambahan. Saat pembuat Form memilih Table dan relasinya pada Binding, akses untuk menambah Row lewat Form sudah dianggap diizinkan.

## Binding Checker

*Binding checker* memeriksa seluruh binding pada Form dan menampilkan pesan di layar bila ada yang belum lengkap atau tidak cocok. Pesan tidak menghalangi [[^button/save|Save]] maupun [[^button/publish|Publish]], tetapi sebaiknya diselesaikan agar Form bekerja sesuai rancangan.

| Pesan | Penyebab | Cara memperbaiki |
| ----- | -------- | ---------------- |
| The selected column and its header do not match | Column yang dipilih tidak cocok dengan header-nya. | Pilih ulang [[^field|Column]] dari Table header, atau perbaiki Table pada Layout. |
| There is a layout bound by a pivot, but the pivot is not defined yet | Layout memakai pivot tetapi [[^field|Column]]-nya belum dipilih. | Pilih [[^field|Column]] pada Binding Layout. |
| There is an input bound by a column, but the header is not defined yet | Elemen input terikat ke Column tetapi Layout belum memiliki Table header. | Tentukan Binding Layout terlebih dahulu. |
| There is an input bound by a column, but the column type and the Format Type do not match | Tipe Column tidak cocok dengan [[^field|Format Type]] yang diatur pada Elemen input. | Samakan [[^field|Format Type]] pada Elemen input dengan tipe Column, atau pilih Column lain. |

>**warning** Mengganti Table pada Layout memicu pesan kesalahan
> Bila Table pada Layout diganti, Elemen input di dalamnya akan menampilkan pesan error. Pilih ulang [[^field|Column]] pada setiap [[Docs/Modul Interface/Form/Elemen/Input/Pengenalan|Elemen Input]]yang terdampak.

## Praktik Terbaik

- Rancang Binding dari Table terlebih dahulu
 - Tentukan **Table header pada Layout paling atas** sebelum mengatur Elemen input.
 - Pastikan **relasi Table sudah ada** (Column bertipe Row) sebelum memakai pivot.
 - Pilih **satu isian yang mudah dicari**, seperti nama pengisi, sebagai title Submission.
 - Beri **[[^field|Label]] yang jelas** agar Alias otomatisnya mudah dikenali, dan isi Alias sendiri hanya bila perlu.
 - Setelah mengganti Table pada Layout, **periksa ulang Column** pada setiap Elemen input di dalamnya.
 - Perhatikan **pesan *binding checker*** dan selesaikan sebelum membagikan Form.

## Batasan dan Catatan

- Layout memiliki Binding Type [[^value/radio|table]] atau [[^value/radio|pivot]], sedangkan Elemen input tidak memiliki pilihan Binding Type dan langsung mengisi Column.
- [[^field|Table]] pada Elemen input terisi otomatis dari Layout. Anda hanya mengisi [[^field|Column]].
- Pilihan pivot hanya tersedia bila Table header memiliki relasi, dan pilihannya kosong bila tidak ada.
- Elemen input multi row ([[Docs/Modul Interface/Form/Elemen/Input/Table|Table]] dan [[Docs/Modul Interface/Form/Elemen/Input/List|List]]) mengisi Column dari Table lain yang memiliki Column bertipe [[Docs/Tipe Data/Row|Row]].
- Setiap pengisian baru menambah [[Docs/Tipe Data/Row|Row]] baru. Mengubah isian yang sudah dikirim membutuhkan Submission ID.
- Alias dibuat otomatis dari [[^field|Label]], dapat diganti, dan harus unik dalam satu Form.
- Hanya satu Elemen input yang dapat menjadi title Submission.
- Mengganti Table pada Layout membuat Elemen input di dalamnya menampilkan pesan dari *binding checker*. Pesan tidak menghalangi Save maupun Publish.
- Tautan update Submission tersimpan di *local cache* sehingga bergantung pada perangkat pengisi. Admin dapat mengirim ulang tautan lewat tombol Copy.
- Pengisi tidak membutuhkan pengaturan akses tambahan untuk menambah Row lewat Form.
- Binding diatur di [[Docs/Modul Interface/Form/Apa itu Form#Mode View dan Edit|Edit Mode]], yang membutuhkan akses edit data Workspace bernilai [[^value/boolean/allow]]. Selengkapnya lihat [[Docs/Modul Developer/Workspace/Data Access|Data Access]].

## TL:DR

- Binding mengikat Layout ke Table (table atau pivot) dan Elemen input ke Column.
- Setiap pengisian baru menambah Row baru. Mengubah isian lama membutuhkan Submission ID.
- Pivot membutuhkan relasi, yaitu Column bertipe [[Docs/Tipe Data/Row|Row]] dengan Header berupa Table header.
- Alias adalah nama Elemen input di dalam Expression, dan As Title menjadikan isian sebagai title Submission.
- Label binding di Edit Mode: Table ungu, pivot biru, Column oranye.
- *Binding checker* menampilkan pesan bila binding belum lengkap atau tidak cocok, tanpa menghalangi Save atau Publish.

## FAQ : Pertanyaan yang Sering Diajukan

>**faq**
>**Mengapa pilihan pivot kosong?**
>Table header belum memiliki relasi. Pivot membutuhkan Column bertipe [[Docs/Tipe Data/Row|Row]] pada Table header, atau pada Table lain dengan [[^field|Header]] berupa Table header.
>**Apakah mengisi Form lagi mengubah data yang lama?**
>Tidak. Setiap pengisian baru menambah [[Docs/Tipe Data/Row|Row]] baru. Untuk mengubah isian yang sudah dikirim, gunakan Submission ID dari [[Docs/Modul Interface/Form/Apa itu Form#Submission List|Submission List]].
>**Bagaimana Elemen lain memakai isian sebuah Elemen?**
>Tulis Alias Elemen tersebut pada expression, misalnya `email not empty`. Ketik `@` untuk memilihnya dari daftar.
>**Apa fungsi As Title?**
>[[^field|As Title]] menjadikan isian sebagai title Submission, biasanya nama pengisi, agar mudah dicari di Submission List.
>**Mengapa muncul pesan bahwa header belum ditentukan?**
>Elemen input terikat ke Column tetapi Layout belum memiliki Table header. Tentukan Binding Layout terlebih dahulu.
>**Tautan update saya hilang, apa yang harus dilakukan?**
>Tautan tersimpan di *local cache* sehingga hilang bila cache dihapus. Minta admin mengirim ulang tautan lewat tombol [[^button/copy|Copy]] di Submission List.