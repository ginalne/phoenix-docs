---
    status: draft
    title: "Query Table Output"
    description: Penjelasan kaidah Table Output, yaitu Query yang hasilnya berupa kumpulan Row dari Table
    pageDecoration:
      tree:
        priority: 0
    tags:
      draft
---
# Query Table Output

Table Output adalah kaidah [[Docs/Tipe Data/Query]] yang hasilnya berupa kumpulan [[Docs/Tipe Data/Row]] dari [[Docs/Modul Data/Table/Apa itu Table|Table]]. Karena hasilnya tetap berupa Row, komponen yang memakainya dapat menampilkan data dalam baris dan kolom.

![[Docs/Query/Output/query-table-output.png|Contoh Query Configuration dengan kaidah Table Output]]

Contoh di atas menampilkan [[^field/column|Penerima]] dan [[^field/column|Pelayan]] dari Table pesanan, hanya untuk Row dengan [[^field/column|Status]] tertentu.

## Menyusun Table Output

1. Klik [[^button/nolabel/q]] untuk membuka [[^field|Query Configuration]].
2. Pilih [[^field|Table]] sebagai jenis data, lalu pilih Table sumber.
3. Atur Column yang ditampilkan lewat [[^button/add|Show]] atau [[^button/add|Hide]]. Lewati langkah ini bila semua Column ingin ditampilkan.
4. Tambahkan [[^button/add|Filter]] bila hanya sebagian Row yang dibutuhkan. Lihat [[Docs/Query/Filter/Operator|Query Filter Operator]].

| Bagian | Fungsi |
| --- | --- |
| [[^field|Show]] | Menampilkan hanya Column yang dipilih. |
| [[^field|Hide]] | Menyembunyikan Column yang dipilih, Column lainnya tetap tampil. |
| [[^field|Filter]] | Menyaring Row berdasarkan nilai Column. |

Pilih salah satu dari Show atau Hide. Setelah Show diisi, pilihan Hide tidak lagi tersedia.

## Penggunaan

- Data pada [[Docs/Modul Interface/Table View/Apa itu Table View|Table View]]
- [[Docs/Modul Interface/Canvas/Widget/Interface/Table|Widget Table]] pada Canvas
- [[Docs/Modul Interface/Space/Apa itu Space|Space Object]]
- [[Docs/Modul Logic/Flow/Flow Block/Query/Execute/Table Output|Table Output Block]] pada Flow

## Pesan Error

Query yang belum diisi atau hasilnya bukan Row menampilkan pesan [[^field|Query column output is not valid!]] atau [[^field|Query table output is not valid!]]. Buka kembali Query Configuration dan pastikan Table sumber sudah dipilih.

## Lihat Juga

- [[Docs/Tipe Data/Query]]
- [[Docs/Query/Filter/Operator|Query Filter Operator]]
- [[Docs/Query/Filter/Operand|Query Filter Operand]]

<!--
  * [TODO] Konfirmasi apakah Group, Aggregate, dan join boleh dipakai pada Table Output, dan bagaimana hasilnya.
  * [TODO] Aplikasi v0.15 menampilkan "Query column output is not valid!", sedangkan halaman lain menulis "Query table output is not valid!". Mohon pastikan teks yang benar.
-->
