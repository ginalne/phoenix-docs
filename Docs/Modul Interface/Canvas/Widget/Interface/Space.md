---
    status: release
    title: Widget Space
    description: Widget Space menampilkan data Table sebagai Space pada Canvas.
---
# Widget Space

>**note** Widget Space merupakan salah satu widget pada [[Docs/Modul Interface/Canvas/Apa itu Canvas|Canvas]]. Daftar widget lainnya ada di [[Docs/Modul Interface/Canvas/Widget/Pengenalan|Widget Canvas]].

Widget Space adalah [[Docs/Modul Interface/Canvas/Widget/Pengenalan|Widget]] untuk menampilkan data [[Docs/Modul Data/Table/Apa itu Table|Table]] sebagai [[Docs/Modul Interface/Space/Apa itu Space|Space]] di dalam [[Docs/Modul Interface/Canvas/Apa itu Canvas|Canvas]]. Data diambil melalui [[Docs/Tipe Data/Query]], lalu hasilnya ditampilkan pada widget.

## Menambahkan Widget Space

Ketik `/space` dalam [[^field|Type something here to add...]] untuk menambahkannya. Langkah lengkapnya ada di [[Docs/Modul Interface/Canvas/Widget/Menambahkan|Menambahkan Widget]].

## Antarmuka Widget Space

![[Docs/Modul Interface/Canvas/Widget/Interface/interface-widget-space.png|Widget Space di Edit Mode]]
Pada [[^mode/edit|Edit]], klik kiri widget untuk menampilkan [[Docs/Modul Interface/Canvas/Widget/Mengonfigurasi#Header Toolbar]] di atas widget, [[Docs/Modul Interface/Canvas/Widget/Mengonfigurasi#Layout Panel]] di bawah widget.

### Header Toolbar

| Elemen | Fungsi |
| --- | --- |
| Ikon Space (paling kiri) | Menandai jenis widget. |
| Ikon pegangan ⋮⋮ | Memindahkan widget ke posisi atau Layout lain. |
| [[^field|Data]] | [[Docs/Tipe Data/Query]] untuk data yang ditampilkan widget. Klik [[^button/nolabel/q]] untuk membuka konfigurasi [[Docs/Tipe Data/Query]] dengan sumber [[Docs/Modul Data/Table/Apa itu Table|Table]]. |
| [[^field|On click]] | Menentukan apa yang terjadi saat Row diklik. Lihat [[Docs/Tipe Data/Action]]. |
| [[^field|Visible]] | Menampilkan widget hanya bila syaratnya terpenuhi. Lihat [[Docs/Modul Interface/Canvas/Binding#Menampilkan Widget dengan Syarat|Binding dalam Canvas]]. |
| [[^button/delete|Remove]] | Menghapus widget dari Canvas. Lihat [[#Menghapus Widget Space]]. |

### Pemilihan Column

Setelah Query diatur, tampil bilah untuk memilih [[Docs/Tipe Data/Column]] yang dipakai widget. Pilihan bertanda [[^field|(auto)]] ditentukan oleh Phoenix dari Column pertama yang cocok.

| Isian | Tipe data | Fungsi |
| --- | --- | --- |
| [[^field|Title]] | Column yang dapat ditulis sebagai teks | Nama objek, tampil saat kursor berada di atasnya. |
| [[^field|Position]] | [[Docs/Tipe Data/Complex]] | Letak objek. |
| [[^field|Size]] | [[Docs/Tipe Data/Complex]] | Ukuran objek. Bersifat opsional. |
| [[^field|Rotation]] | [[Docs/Tipe Data/Complex]] | Rotasi objek. Bersifat opsional. |
| [[^field|3D file]] | [[Docs/Tipe Data/File]] | Model 3D milik setiap Row, berupa file `.glb` atau `.gltf`. Bersifat opsional. |
| [[^field|Model for all]] | [[Docs/Modul Developer/Model/Apa itu Model|Model]] | Model untuk Row yang tidak memiliki [[^field|3D file]]. Bersifat opsional. |

### Interaksi pada Widget Space

| Fungsi | Aksi |
| --- | --- |
| Memutar pandangan | Seret widget. |
| Memperbesar atau memperkecil | Gulir *wheel* pada widget. |
| Melihat nama objek | Arahkan kursor ke objek. |

### Layout Panel

Mengubah ukuran, *padding*, dan *margin* pada widget dilakukan lewat Layout Panel (ikon kecil di bawah Elemen yang difokuskan). Lihat [[Docs/Modul Interface/Canvas/Widget/Mengonfigurasi#Layout Panel]].

## Menghapus Widget Space

Langkah menghapus Widget Space sama dengan menghapus widget lain. Lihat [[Docs/Modul Interface/Form/Elemen/Menghapus|Menghapus Elemen]].

>**danger** Dampak penghapusan
> Menghapus widget akan menghapus semua konfigurasi yang ada termasuk Query yang sudah dibuat. Data sumber dan barisnya tetap aman. Setelah terhapus, aksi tidak bisa dikembalikan.

## Batasan dan Catatan

- Widget menampilkan 200 Row pertama. Klik [[^button/empty|Show more]] di bawah widget untuk memuat 200 Row berikutnya. Gunakan [[Docs/Query/Filter/Operator|Filter]], [[Docs/Query/Order dan Limit|Order dan Limit]] untuk memilih Row yang tampil.
- Row dapat diubah lewat [[Docs/Modul Data/Table/Row Form|Row Form]] bila [[^field|On click]] berisi [[^field|Open the Row Form]].
- [[Docs/Modul Developer/Model/Apa itu Model|Model]] tampil tanpa Behavior-nya. Untuk benda yang menyala atau berputar mengikuti perangkat, gunakan komponen [[Docs/Modul Interface/Space/Apa itu Space|Space]].
- Objek tanpa model, atau yang modelnya gagal dimuat, digambar sebagai kotak.
- Bila [[^field|Size]] diisi, model menyesuaikan ukuran tersebut tanpa mengubah bentuknya.
- Row tanpa posisi tidak tampil. Jumlahnya tertulis di bawah widget.

## Praktik Terbaik

- **Batasi data lewat [[Docs/Tipe Data/Query|Query]].** Tampilkan hanya data yang dibutuhkan pembaca agar widget tetap ringkas dan mudah dibaca.
- **Atur [[^field|min.]] tinggi dan lebar.** Beri ruang cukup agar isi widget tidak terpotong oleh widget lain pada Canvas.

## FAQ : Pertanyaan yang Sering Diajukan

> **faq**
> **Query seperti apa yang dipakai Widget Space?**
> Query harus mengikuti kaidah [[Docs/Query/Output/Table|Table Output]]. Atur melalui [[^button/nolabel/q]] pada [[Docs/Modul Interface/Canvas/Widget/Mengonfigurasi#Header Toolbar|Header Toolbar]].
> **Bagaimana mengatur ukuran dan jarak widget?**
> Gunakan [[Docs/Modul Interface/Canvas/Widget/Mengonfigurasi#Layout Panel|Layout Panel]] untuk mengatur [[^field|min.]], [[^field|padding]], dan [[^field|margin]].
> **Apakah menghapus widget menghapus data sumber?**
> Tidak. Menghapus widget hanya menghapus tampilan dan konfigurasinya, termasuk [[Docs/Tipe Data/Query|Query]]. Data sumber tetap aman.


