---
    status: release
    title: Widget Gantt
    description: Widget Gantt menampilkan data Table sebagai bilah jadwal pada sumbu waktu di Canvas.
---
# Widget Gantt

>**note** Widget Gantt merupakan salah satu widget pada [[Docs/Modul Interface/Canvas/Apa itu Canvas|Canvas]]. Daftar widget lainnya ada di [[Docs/Modul Interface/Canvas/Widget/Pengenalan|Widget Canvas]].

Widget Gantt adalah [[Docs/Modul Interface/Canvas/Widget/Pengenalan|Widget]] untuk menampilkan data [[Docs/Modul Data/Table/Apa itu Table|Table]] sebagai bilah jadwal pada sumbu waktu di dalam [[Docs/Modul Interface/Canvas/Apa itu Canvas|Canvas]]. Data diambil melalui [[Docs/Tipe Data/Query]], lalu setiap data hasil Query tampil sebagai satu bilah sesuai waktu mulai dan waktu selesainya, sehingga rencana dan durasi mudah dipantau.

## Menambahkan Widget Gantt

Ketik `/gantt` dalam [[^field|Type something here to add...]] untuk menambahkannya. Langkah lengkapnya ada di [[Docs/Modul Interface/Canvas/Widget/Menambahkan|Menambahkan Widget]].

## Antarmuka Widget Gantt

![[Docs/Modul Interface/Canvas/Widget/Interface/interface-widget-gantt.png|Widget Gantt di Edit Mode]]
Pada [[^mode/edit|Edit]], klik kiri widget untuk menampilkan [[Docs/Modul Interface/Canvas/Widget/Mengonfigurasi#Header Toolbar]] di atas widget, [[Docs/Modul Interface/Canvas/Widget/Mengonfigurasi#Layout Panel]] di bawah widget.

### Header Toolbar

| Elemen                                    | Fungsi                                                                                                                         |
| ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| Ikon Gantt (paling kiri)                  | Menandai jenis widget.                                                                                                         |
| Ikon pegangan ⋮⋮                          | Memindahkan widget ke posisi atau Layout lain.                                                                                 |
| [[^field|Data]]                          | [[Docs/Tipe Data/Query]] untuk data yang ditampilkan widget. Klik [[^button/nolabel/q]] untuk membuka konfigurasi [[Docs/Tipe Data/Query]] dengan sumber [[Docs/Modul Data/Table/Apa itu Table|Table]]. |
| [[^field|On click]] | Menentukan apa yang terjadi saat Row diklik. Lihat [[Docs/Tipe Data/Action]]. |
| [[^field|Visible]] | Menampilkan widget hanya bila syaratnya terpenuhi. Lihat [[Docs/Modul Interface/Canvas/Binding#Menampilkan Widget dengan Syarat|Binding dalam Canvas]]. |
| [[^button/delete|Remove]]                | Menghapus widget dari Canvas. Lihat [[#Menghapus Widget Gantt]].                                                               |

### Pemilihan Column

Setelah Query diatur, tampil bilah untuk memilih [[Docs/Tipe Data/Column]] yang dipakai widget. Pilihan bertanda [[^field|(auto)]] ditentukan oleh Phoenix dari Column pertama yang cocok.

| Isian | Tipe data | Fungsi |
| --- | --- | --- |
| [[^field|Title]] | Column yang dapat ditulis sebagai teks | Nama pada bilah. |
| [[^field|Start]] | Tanggal atau waktu | Awal bilah. |
| [[^field|End]] | Tanggal atau waktu | Akhir bilah. |

### Layout Panel

Mengubah ukuran, *padding*, dan *margin* pada widget dilakukan lewat Layout Panel (ikon kecil di bawah Elemen yang difokuskan). Lihat [[Docs/Modul Interface/Canvas/Widget/Mengonfigurasi#Layout Panel]].

### Tampilan gantt

| Bagian                         | Isi                                                                                                                                                |
| ------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| Header waktu | Skala waktu di bagian atas widget sebagai acuan posisi bilah. |
| Bilah | Satu bilah untuk setiap data hasil [[Docs/Tipe Data/Query|Query]]. Posisi dan panjang bilah mengikuti waktu mulai dan waktu selesai data. |

### Interaksi pada Widget Gantt

| Fungsi                              | Aksi                         |
| --------------------------------- | -------------------------- |
| Berpindah waktu | Gulir horizontal pada widget. Berlaku bila rentang waktu melebihi lebar widget. |

## Menghapus Widget Gantt

Langkah menghapus Widget Gantt sama dengan menghapus widget lain. Lihat [[Docs/Modul Interface/Canvas/Widget/Menghapus|Menghapus Elemen]].

>**danger** Dampak penghapusan
> Menghapus widget akan menghapus semua konfigurasi yang ada termasuk Query yang sudah dibuat. Data sumber dan barisnya tetap aman. Setelah terhapus, aksi tidak bisa dikembalikan.

## Batasan dan Catatan

- Widget menampilkan 200 Row pertama. Klik [[^button/empty|Show more]] di bawah widget untuk memuat 200 Row berikutnya. Gunakan [[Docs/Query/Filter/Operator|Filter]], [[Docs/Query/Order dan Limit|Order dan Limit]] untuk memilih Row yang tampil.
- Row dapat diubah lewat [[Docs/Modul Data/Table/Row Form|Row Form]] bila [[^field|On click]] berisi [[^field|Open the Row Form]].
- Row tanpa waktu tidak tampil. Jumlahnya tertulis di bawah widget.

## Praktik Terbaik

- **Batasi data lewat [[Docs/Tipe Data/Query|Query]].** Tampilkan hanya data yang dibutuhkan pembaca agar widget tetap ringkas dan mudah dibaca.
- **Atur [[^field|min.]] tinggi dan lebar.** Beri ruang cukup agar isi widget tidak terpotong oleh widget lain pada Canvas.
- **Pastikan kolom waktu berformat waktu.** Kolom waktu mulai dan waktu selesai pada Query harus berformat waktu agar bilah dapat digambar.
- **Kelola data jadwal di [[Docs/Modul Data/Table/Apa itu Table|Table]].** Perubahan jadwal dilakukan pada data sumber, lalu widget mengikuti.

## FAQ : Pertanyaan yang Sering Diajukan

> **faq**
> **Query seperti apa yang dipakai Widget Gantt?**
> Query harus mengikuti kaidah [[Docs/Query/Output/Table|Table Output]]. Atur melalui [[^button/nolabel/q]] pada [[Docs/Modul Interface/Canvas/Widget/Mengonfigurasi#Header Toolbar|Header Toolbar]].
> **Mengapa saya tidak dapat menggeser bilah?**
> Bilah tidak dapat digeser. Pilih [[^field|Open the Row Form]] pada [[^field|On click]], klik bilah, lalu ubah waktunya di [[Docs/Modul Data/Table/Row Form|Row Form]].
> **Bagaimana mengatur ukuran dan jarak widget?**
> Gunakan [[Docs/Modul Interface/Canvas/Widget/Mengonfigurasi#Layout Panel|Layout Panel]] untuk mengatur [[^field|min.]], [[^field|padding]], dan [[^field|margin]].
> **Apakah menghapus widget menghapus data sumber?**
> Tidak. Menghapus widget hanya menghapus tampilan dan konfigurasinya, termasuk [[Docs/Tipe Data/Query|Query]]. Data sumber tetap aman.

