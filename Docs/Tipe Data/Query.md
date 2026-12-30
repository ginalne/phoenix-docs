---
    status: release
    title: "Query"
    description: 
    pageDecoration:
      tree:
        priority: 0
---
# Query

Query adalah [[Docs/Tipe Data/Pengenalan|Tipe Data]] yang dapat menyimpan konfigurasi penampilan data dengan kombinasi yang kompleks seperti meringkas, menyaring, menyortir serta menghitung jumlah hingga rata-rata ataupun akumulasi dari beberapa dataset sesuai dengan kondisi yang diinginkan.

## Bagian Query

| Bagian | Penjelasan |
| --- | --- |
| Data yang ditampilkan dan diringkas | [[Docs/Query/Output/Table|Query Table Output]] |
| Kondisi | [[Docs/Query/Filter/Operator|Query Filter Operator]] |
| Nilai pembanding | [[Docs/Query/Filter/Operand|Query Filter Operand]] |
| Urutan dan jumlah | [[Docs/Query/Order dan Limit|Query Order dan Limit]] |

## Penggunaan dalam Interface

Query cukup baik dalam menyimpan konfigurasi penampilan data sehingga digunakan sebagai delegasi dari subkomponen dalam interfacese seperti dalam [[Docs/Modul Interface/Timeline/Apa itu Timeline|Timeline]], [[Docs/Modul Interface/Table View/Apa itu Table View|Table View]] dan [[Docs/Modul Interface/Space/Apa itu Space|Space]]

## Format
>**note** Tipe data ini tidak memiliki format khusus.

## Error

Konfigurasi yang dirumuskan dalam Query dapat tidak sesuai dengan permintaan ataupun hasilnya. Berikut adalah beberapa pesan error yang tampil sesuai dengan penyebabnya.

| Pesan Error | Penyebabnya |
| ---------------- | -------------------- |
| Query table output is not valid | Hasil Query bukanlah data yang bersifat Table Row, bisa dikarenakan Header yang salah (bukan Table) atau belum diisi. |
