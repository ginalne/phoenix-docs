---
    status: release
    title: "Binding dalam Canvas"
    description: Penjelasan Binding, yaitu cara mengikat Parameter Canvas ke Query pada widget
    pageDecoration:
      tree:
        priority: 0
---
# Binding dalam Canvas

Binding pada Canvas adalah pengikatan [[Docs/Modul Interface/Canvas/Parameter|Parameter]] ke [[Docs/Tipe Data/Query]] pada [[Docs/Modul Interface/Canvas/Widget/Pengenalan|widget]]. Nilai di dalam Query tidak lagi ditulis tetap, tetapi mengikuti nilai Parameter. Ketika Parameter diganti, data pada widget ikut berubah.

> **note** Parameter dan Binding
> Parameter adalah nilai yang disiapkan pada Canvas. Binding adalah cara widget memakai nilai tersebut. Satu Parameter dapat diikat ke banyak widget.

## Mengikat Parameter ke Query

1. Siapkan [[Docs/Modul Interface/Canvas/Parameter|Parameter]] pada Canvas.
2. Pindah ke [[Docs/Modul Interface/Canvas/Antarmuka#Mode View dan Edit|Edit Mode]], lalu pilih widget.
3. Klik [[^button/nolabel/q]] untuk membuka konfigurasi Query.
4. Pada bagian nilai, misalnya [[Docs/Query/Filter/Operand|Operand]] di [[^field|Filter]], isi dengan [[^field|Name]] Parameter.

Samakan [[^field|Format]] Parameter dengan tipe data [[Docs/Tipe Data/Column]] yang disaring agar nilainya dapat dibandingkan.

## Contoh

| Widget | Filter pada Query | Hasil |
| --- | --- | --- |
| Table item pesanan | Pesanan sama dengan Parameter nomor pesanan | Hanya item dari pesanan tersebut |
| Chart riwayat pelanggan | Pelanggan sama dengan Parameter pelanggan | Hanya riwayat pelanggan tersebut |

## Perbedaan dengan Binding pada Form

| Tempat | Yang diikat | Tujuannya |
| --- | --- | --- |
| Canvas | Nilai Query pada widget ke [[Docs/Modul Interface/Canvas/Parameter|Parameter]] | Menampilkan data sesuai nilai Parameter |
| [[Docs/Modul Interface/Form/Elemen/Binding|Form]] | Elemen ke [[Docs/Modul Data/Table/Apa itu Table|Table]] atau [[Docs/Tipe Data/Column]] | Menyimpan isian menjadi [[Docs/Tipe Data/Row]] |

## Lihat Juga

- [[Docs/Modul Interface/Canvas/Parameter|Parameter Canvas]]
- [[Docs/Query/Filter/Operator|Query Filter Operator]]

<!--
  * [TODO] Binding Parameter belum tersedia di aplikasi v0.15. Setelah rilis, cocokkan langkahnya dan tambahkan screenshot. Rancangannya ada di [[Improvement/05 - Widget Canvas Dinamis]].
-->
