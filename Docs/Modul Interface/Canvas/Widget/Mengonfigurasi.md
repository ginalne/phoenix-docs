---
    status: release
    title: "Mengonfigurasi Widget"
    description:  Penjelasan cara mengonfigurasi Widget dalam komponen Canvas
    pageDecoration:
      tree:
        priority: 5
---
# Mengonfigurasi Elemen

![[Docs/Modul Interface/Canvas/Widget/configuration-widget-form.png]]
Klik kiri pada Widget di [[^mode/edit|Edit]] untuk memfokuskannya. Setelah itu muncul [[#Header Toolbar]], dan beberapa panel lain yang tersedia. Selain itu, [[#Layout Panel]] dan beberapa panel lainnya dapat dibuka lewat ikon kecil di bawah Widget yang difokuskan.

## Header Toolbar

Bilah konfigurasi atribut dan pintasan aksi. Isinya berbeda pada setiap widget, kecuali tombol berikut:

| Tombol | Fungsi |
| --- | --- |
| Daftar Parameter | Tampil bila widget memakai [[Docs/Modul Interface/Canvas/Parameter|Parameter]]. |
| [[^field|On click]] | Menentukan apa yang terjadi saat widget diklik. Tampil pada [[Docs/Modul Interface/Canvas/Widget/Basic/Button|Button]] dan widget yang menampilkan [[Docs/Tipe Data/Row]]. Lihat [[Docs/Tipe Data/Action]]. |
| [[^field|Visible]] | Menampilkan widget hanya bila syaratnya terpenuhi. Lihat [[Docs/Modul Interface/Canvas/Binding#Menampilkan Widget dengan Syarat|Binding dalam Canvas]]. |
| [[^button/delete|Remove]] | Menghapus Elemen. |

## Layout Panel

Panel untuk mengatur ukuran, *padding*, *margin*, dan beberapa *styling* Elemen. Setiap Elemen memiliki pengaturan ini, dan panel dibuka lewat ikon kecil di bawah Elemen yang difokuskan.

| Bagian | Fungsi |
| --- | --- |
| [[^field|min.]] layout | Ukuran persentase minimum Elemen terhadap layar. |
| [[^toggle/resize]] | Kontrol tambahan terkait ukuran atau tampilan pengaturan dimensi. |
| [[^field|padding]] | Mengatur jarak di bagian dalam Elemen, yaitu antara batas Elemen dan kontennya. |
| [[^field|margin]] | Mengatur jarak di luar Elemen, yaitu ruang antara Elemen tersebut dan Elemen lain di sekitarnya. |

## Data Panel

Panel untuk mengatur data widget. Widget yang belum memiliki Query menampilkan [[^field|Pick the data to show]], dan widget yang memakai Parameter [[^field|Required]] menunggu sampai Parameter itu diisi.

Setiap Elemen memiliki isi yang berbeda-beda dan mungkin tidak memiliki panel ini.

## Design Panel

Panel untuk mengatur tampilan widget. Setiap Elemen memiliki isi yang berbeda-beda dan mungkin tidak memiliki panel ini.