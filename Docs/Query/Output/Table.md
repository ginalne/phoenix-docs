---
    status: release
    title: "Query Table Output"
    description: Penjelasan kaidah Table Output, yaitu Query yang hasilnya berupa kumpulan Row dari Table
    pageDecoration:
      tree:
        priority: 0
---
# Query Table Output

Table Output adalah kaidah [[Docs/Tipe Data/Query]] yang hasilnya berupa kumpulan [[Docs/Tipe Data/Row]] dari [[Docs/Modul Data/Table/Apa itu Table|Table]]. Karena hasilnya tetap berupa Row, komponen yang memakainya dapat menampilkan data dalam baris dan kolom.

![[Docs/Query/Output/query-table-output.png|Contoh Query Configuration dengan kaidah Table Output]]

Contoh di atas menampilkan [[^field/column|Penerima]] dan [[^field/column|Pelayan]] dari Table pesanan, hanya untuk Row dengan [[^field/column|Status]] tertentu.

## Menyusun Table Output

1. Klik [[^button/nolabel/q]] untuk membuka [[^field|Query Configuration]].
2. Pilih [[^field|Table]] sebagai jenis data, lalu pilih Table sumber.
3. Atur Column yang ditampilkan lewat [[^button/add|Show]] atau [[^button/add|Hide]]. Lewati langkah ini bila semua Column ingin ditampilkan.
4. Tambahkan [[^button/add|Group]] dan [[^button/add|Aggregate]] bila data perlu diringkas.
5. Tambahkan [[^button/add|Filter]] bila hanya sebagian Row yang dibutuhkan. Lihat [[Docs/Query/Filter/Operator|Query Filter Operator]].
6. Atur [[Docs/Query/Order dan Limit|Order dan Limit]] bila urutan atau jumlah Row perlu ditentukan.

| Bagian | Fungsi |
| --- | --- |
| [[^field|Show]] | Menampilkan hanya Column yang dipilih. |
| [[^field|Hide]] | Menyembunyikan Column yang dipilih, Column lainnya tetap tampil. |
| [[^field|Group]] | Mengelompokkan data berdasarkan nilai Column. Column tanggal dapat dikelompokkan per hari, minggu, bulan, triwulan, atau tahun. |
| [[^field|Aggregate]] | Menghitung nilai Column, misalnya jumlah (*sum*), rata-rata (*avg*), atau banyaknya data (*count*). |
| [[^field|Filter]] | Menyaring Row berdasarkan nilai Column. |
| [[^field|Filter on the summary]] | Menyaring hasil Group berdasarkan nilai Aggregate, misalnya hanya pelanggan dengan total di atas [[^value/number|150000]]. |
| [[^field|Order]] | Mengurutkan hasil. |
| [[^field|Limit]] | Membatasi jumlah hasil. |

Pilih salah satu dari Show atau Hide. Setelah Show diisi, pilihan Hide tidak lagi tersedia.

## Penggunaan

- Data pada [[Docs/Modul Interface/Table View/Apa itu Table View|Table View]]
- [[Docs/Modul Interface/Canvas/Widget/Interface/Table|Widget Table]] pada Canvas
- [[Docs/Modul Interface/Space/Apa itu Space|Space Object]]
- [[Docs/Modul Logic/Flow/Flow Block/Query/Execute/Table Output|Table Output Block]] pada Flow

## Pesan Error

Query yang belum diisi atau hasilnya tidak sesuai kaidah Table Output menampilkan pesan [[^field|Query table output is not valid!]]. Buka kembali Query Configuration dan pastikan Table sumber sudah dipilih.

## Lihat Juga

- [[Docs/Tipe Data/Query]]
- [[Docs/Query/Order dan Limit|Query Order dan Limit]]
- [[Docs/Query/Filter/Operator|Query Filter Operator]]
- [[Docs/Query/Filter/Operand|Query Filter Operand]]
