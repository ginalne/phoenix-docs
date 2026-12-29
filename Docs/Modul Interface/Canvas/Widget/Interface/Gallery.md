---
    status: release
    title: Widget Gallery
    description: Widget Gallery menampilkan data Table sebagai kartu visual yang menonjolkan gambar atau konten pada Canvas.
---
# Widget Gallery

>**note** Widget Gallery merupakan salah satu widget pada [[Docs/Modul Interface/Canvas/Apa itu Canvas|Canvas]]. Daftar widget lainnya ada di [[Docs/Modul Interface/Canvas/Widget/Pengenalan|Widget Canvas]].

Widget Gallery adalah [[Docs/Modul Interface/Canvas/Widget/Pengenalan|Widget]] untuk menampilkan data [[Docs/Modul Data/Table/Apa itu Table|Table]] dalam bentuk kartu visual di dalam [[Docs/Modul Interface/Canvas/Apa itu Canvas|Canvas]]. Data diambil melalui [[Docs/Tipe Data/Query]], lalu setiap data hasil Query tampil sebagai satu kartu yang menonjolkan gambar atau konten data, sehingga mudah dikenali sekilas.

## Menambahkan Widget Gallery

Ketik `/gallery` dalam [[^field|Type something here to add...]] untuk menambahkannya. Langkah lengkapnya ada di [[Docs/Modul Interface/Canvas/Widget/Menambahkan|Menambahkan Widget]].

## Antarmuka Widget Gallery

![[Docs/Modul Interface/Canvas/Widget/Interface/interface-widget-gallery.png|Widget Gallery di Edit Mode]]
Pada [[^mode/edit|Edit]], klik kiri widget untuk menampilkan [[Docs/Modul Interface/Canvas/Widget/Mengonfigurasi#Header Toolbar]] di atas widget, [[Docs/Modul Interface/Canvas/Widget/Mengonfigurasi#Layout Panel]] di bawah widget.

### Header Toolbar

| Elemen                                    | Fungsi                                                                                                                         |
| ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| Ikon Gallery (paling kiri)                  | Menandai jenis widget.                                                                                                         |
| Ikon pegangan ⋮⋮                          | Memindahkan widget ke posisi atau Layout lain.                                                                                 |
| [[^field|Data]]                          | [[Docs/Tipe Data/Query]] untuk data yang ditampilkan widget. Klik [[^button/nolabel/q]] untuk membuka konfigurasi [[Docs/Tipe Data/Query]] dengan sumber [[Docs/Modul Data/Table/Apa itu Table|Table]]. |
| [[^field|On click]] | Menentukan apa yang terjadi saat Row diklik. Lihat [[Docs/Tipe Data/Action]]. |
| [[^field|Visible]] | Menampilkan widget hanya bila syaratnya terpenuhi. Lihat [[Docs/Modul Interface/Canvas/Binding#Menampilkan Widget dengan Syarat|Binding dalam Canvas]]. |
| [[^button/delete|Remove]]                | Menghapus widget dari Canvas. Lihat [[#Menghapus Widget Gallery]].                                                               |

### Pemilihan Column

Setelah Query diatur, tampil bilah untuk memilih [[Docs/Tipe Data/Column]] yang dipakai widget. Pilihan bertanda [[^field|(auto)]] ditentukan oleh Phoenix dari Column pertama yang cocok.

| Isian | Tipe data | Fungsi |
| --- | --- | --- |
| [[^field|Cover]] | [[Docs/Tipe Data/File]] | Gambar di bagian atas kartu. |
| [[^field|Title]] | Column yang dapat ditulis sebagai teks | Judul kartu. |

### Layout Panel

Mengubah ukuran, *padding*, dan *margin* pada widget dilakukan lewat Layout Panel (ikon kecil di bawah Elemen yang difokuskan). Lihat [[Docs/Modul Interface/Canvas/Widget/Mengonfigurasi#Layout Panel]].

### Tampilan gallery

| Bagian                         | Isi                                                                                                                                                |
| ------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| Kartu | Satu kartu visual untuk setiap data hasil [[Docs/Tipe Data/Query|Query]], menonjolkan gambar atau konten data. |

### Interaksi pada Widget Gallery

| Fungsi                              | Aksi                         |
| --------------------------------- | -------------------------- |
| Menggulir daftar kartu | Gulir pada widget. Berlaku bila jumlah atau tinggi kartu melebihi widget. |

## Menghapus Widget Gallery

Langkah menghapus Widget Gallery sama dengan menghapus widget lain. Lihat [[Docs/Modul Interface/Canvas/Widget/Menghapus|Menghapus Elemen]].

>**danger** Dampak penghapusan
> Menghapus widget akan menghapus semua konfigurasi yang ada termasuk Query yang sudah dibuat. Data sumber dan barisnya tetap aman. Setelah terhapus, aksi tidak bisa dikembalikan.

## Batasan dan Catatan

- Widget menampilkan 200 Row pertama. Klik [[^button/empty|Show more]] di bawah widget untuk memuat 200 Row berikutnya. Gunakan [[Docs/Query/Filter/Operator|Filter]], [[Docs/Query/Order dan Limit|Order dan Limit]] untuk memilih Row yang tampil.
- Row dapat diubah lewat [[Docs/Modul Data/Table/Row Form|Row Form]] bila [[^field|On click]] berisi [[^field|Open the Row Form]].
- Column lain pada Query tampil di bawah judul kartu.

## Praktik Terbaik

- **Batasi data lewat [[Docs/Tipe Data/Query|Query]].** Tampilkan hanya data yang dibutuhkan pembaca agar widget tetap ringkas dan mudah dibaca.
- **Atur [[^field|min.]] tinggi dan lebar.** Beri ruang cukup agar isi widget tidak terpotong oleh widget lain pada Canvas.
- **Gunakan [[Docs/Modul Interface/Gallery/Apa itu Gallery|Gallery]] untuk mengelola data.** Templat kartu diatur di komponen Gallery. Dari widget, Row dapat dibuka dan diubah lewat [[Docs/Modul Data/Table/Row Form|Row Form]].

## FAQ : Pertanyaan yang Sering Diajukan

> **faq**
> **Query seperti apa yang dipakai Widget Gallery?**
> Query harus mengikuti kaidah [[Docs/Query/Output/Table|Table Output]]. Atur melalui [[^button/nolabel/q]] pada [[Docs/Modul Interface/Canvas/Widget/Mengonfigurasi#Header Toolbar|Header Toolbar]].
> **Mengapa saya tidak dapat mengubah isi kartu?**
> Ya, lewat [[Docs/Modul Data/Table/Row Form|Row Form]]. Pilih [[^field|Open the Row Form]] pada [[^field|On click]], lalu klik kartu. Lihat [[Docs/Tipe Data/Action]].
> **Bagaimana mengatur ukuran dan jarak widget?**
> Gunakan [[Docs/Modul Interface/Canvas/Widget/Mengonfigurasi#Layout Panel|Layout Panel]] untuk mengatur [[^field|min.]], [[^field|padding]], dan [[^field|margin]].
> **Apakah menghapus widget menghapus data sumber?**
> Tidak. Menghapus widget hanya menghapus tampilan dan konfigurasinya, termasuk [[Docs/Tipe Data/Query|Query]]. Data sumber tetap aman.

