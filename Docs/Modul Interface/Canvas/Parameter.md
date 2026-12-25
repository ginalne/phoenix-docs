---
    status: release
    title: "Parameter Canvas"
    description: Penjelasan Parameter, yaitu nilai yang dapat diganti agar satu Canvas menampilkan data yang berbeda
    pageDecoration:
      tree:
        priority: 0.2
---
# Parameter Canvas

Parameter adalah nilai pada [[Docs/Modul Interface/Canvas/Apa itu Canvas|Canvas]] yang dapat diganti tanpa mengubah desainnya. Dengan Parameter, satu Canvas dapat dipakai untuk banyak data, misalnya satu desain rincian untuk semua pesanan.

Parameter baru berpengaruh setelah diikat ke [[Docs/Tipe Data/Query]] pada widget. Cara mengikatnya dijelaskan di [[Docs/Modul Interface/Canvas/Binding|Binding dalam Canvas]].

## Atribut Parameter

| Atribut | Fungsi |
| --- | --- |
| [[^field|Name]] | Nama Parameter. Harus unik dalam satu Canvas. |
| [[^field|Format]] | Format data Parameter. |
| [[^field|Header]] | Hanya diisi pada Format tertentu, mirip dengan konfigurasi [[Docs/Tipe Data/Column]] pada [[Docs/Modul Data/Table/Apa itu Table|Table]]. Bernilai N/A bila Format tidak membutuhkannya. |
| [[^field|Default Value]] | Nilai bawaan yang dipakai ketika Parameter tidak ditentukan. |

## Membuka Canvas dengan Parameter

Nilai Parameter dapat ditentukan saat Canvas dibuka melalui:

- tautan [[Docs/Modul Interface/Canvas/Mempublikasi|Publish]],
- [[Docs/Modul Interface/Canvas/Widget/Basic/Button|Widget Button]] yang sudah disiapkan,
- komponen lain yang dapat memanggil Canvas dengan Parameter.

Bila nilainya tidak ditentukan, Canvas memakai [[^field|Default Value]].

## Contoh Penggunaan

Anda membuat Canvas untuk menampilkan rincian satu [[Docs/Tipe Data/Row]] pesanan.

1. Siapkan Parameter berisi nomor pesanan.
2. Ikat Parameter itu ke Filter pada Query setiap widget lewat [[Docs/Modul Interface/Canvas/Binding|Binding]].
3. Buka Canvas dengan nomor pesanan yang ingin dilihat.

Ketika Parameter diganti dengan nomor pesanan lain, desain yang sama menampilkan informasi pesanan tersebut.

## Lihat Juga

- [[Docs/Modul Interface/Canvas/Binding|Binding dalam Canvas]]
- [[Docs/Query/Filter/Operand|Query Filter Operand]]

<!--
  * [TODO] Parameter belum tersedia di aplikasi v0.15. Setelah rilis, tambahkan letak pengaturannya, langkah membuat Parameter, dan screenshot. Rancangannya ada di [[Improvement/04 - Parameter Canvas]].
-->
