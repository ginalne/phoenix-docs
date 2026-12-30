---
    status: release
    title: "Nilai Langsung pada Page"
    description: Penjelasan cara menampilkan angka dan tabel yang selalu mengikuti data terbaru di dalam Page dengan Query
    pageDecoration:
      tree:
        priority: 2.5
---
# Nilai Langsung

Nilai langsung adalah hasil [[Docs/Tipe Data/Query]] yang tampil di dalam teks Page. Nilainya dihitung ulang setiap kali Page dibuka, sehingga tulisan Anda selalu sesuai dengan isi [[Docs/Modul Data/Table/Apa itu Table|Table]].

Anda menyusunnya dengan [[^field|Query Configuration]] yang sama seperti pada widget [[Docs/Modul Interface/Canvas/Apa itu Canvas|Canvas]], tanpa menulis kode.

## Menambahkan Nilai Langsung

![[Docs/Modul Interface/Page/value-page.png|Nilai Pesanan baru dihitung dari Table Pesanan dengan Filter Status sama dengan Baru]]

1. Pindahkan toggle [[^field|mode]] ke [[^value/radio|Edit]]
2. Letakkan kursor di tempat nilai akan tampil
3. Klik [[^button/empty|Insert live value]]
4. Klik [[^button/nolabel/q]] pada [[^field|Query]] untuk membuka [[^field|Query Configuration]], lalu pilih Table sumbernya
5. Atur yang ingin dihitung atau ditampilkan. Lihat [[#Menyusun Query]]
6. Isi [[^field|Name]] agar nilai mudah dikenali. Bila dibiarkan, namanya mengikuti nama Table
7. Klik [[^button/empty|Insert]]
8. Klik [[^button/save|Save]] untuk menyimpan Page

Anda dapat klik [[^button/empty|Cancel]] untuk membatalkan penambahan nilai.

>**success** Nilai berhasil ditambahkan
> Di dalam teks, nilai tampil sebagai tanda seperti `{{value:57|Pesanan baru}}`. Anda dapat memindahkan atau menyalin tanda itu ke bagian lain pada teks. Angka 57 adalah nomor nilainya, jadi jangan diubah.

## Menyusun Query

| Yang ingin ditampilkan | Pengaturan pada Query Configuration |
| --- | --- |
| Banyaknya [[Docs/Tipe Data/Row]] | [[^button/add|Aggregate]] ➜ pilih [[^field/column|ID]] ➜ [[^field|Count]] |
| Jumlah sebuah [[Docs/Tipe Data/Column]] | [[^button/add|Aggregate]] ➜ pilih Column angka, misalnya [[^field/column|Total]] ➜ [[^field|Sum]] |
| Hanya sebagian Row | Tambahkan [[^button/add|Filter]], misalnya [[^field/column|Status]] sama dengan [[^value/enumdata|Baru]] |
| Ringkasan per kelompok | Tambahkan [[^button/add|Group]], misalnya [[^field/column|Status]], bersama Aggregate |
| Ringkasan per bulan | Tambahkan [[^button/add|Group]] pada Column tanggal, lalu pilih per bulan |
| Daftar terbaru | Tambahkan [[^button/add|Order]] dan isi [[^field|Limit]] |

Setiap bagian dijelaskan lengkap di [[Docs/Query/Output/Table|Query Table Output]].

## Bentuk Hasil

| Hasil Query | Tampilan pada Page |
| --- | --- |
| Satu nilai, misalnya satu Aggregate tanpa Group | Menyatu di dalam kalimat, dengan pemisah ribuan untuk angka 10,000 ke atas. |
| Lebih dari satu nilai | Menjadi tabel. Letakkan pada baris tersendiri. |
| Tidak ada data | Tanda `–`. |

>**note** Batas jumlah
> Satu Page menampilkan paling banyak 50 nilai langsung. Setiap tabel menampilkan paling banyak 100 baris, dan keterangan tampil bila datanya lebih banyak.

## Mengubah Nilai Langsung

1. Di mode [[^value/radio|Edit]], klik tombol dengan nama nilainya di atas teks
2. Ubah [[^field|Name]] atau [[^field|Query]]
3. Klik [[^button/empty|Update]]
4. Klik [[^button/save|Save]]

Bila nilai yang sama tampil di beberapa tempat pada Page, semuanya ikut berubah.

## Menghapus Nilai Langsung

Hapus tandanya dari teks, lalu klik [[^button/save|Save]]. Data pada Table tidak terpengaruh.

## Yang Dilihat Pembaca

Nilai dihitung menurut akses orang yang membuka Page, bukan akses penulisnya.

| Keadaan | Yang tampil |
| --- | --- |
| Table sumber dapat dibuka di Workspace pembaca | Nilainya. |
| Table sumber tidak dapat dibuka di Workspace pembaca | Pesan bahwa nilai memakai sesuatu yang tidak dapat dibuka di sini. |
| Nilai memakai [[Docs/Modul Data/Table/Column Sensitive|Column Sensitive]] dan dibuka tamu atau AI agent | Pesan bahwa nilai memakai data yang tidak ditampilkan di sini. Pada tabel berisi seluruh Column, hanya Column Sensitive yang tidak ikut tampil. |
