---
    status: release
    title: "Expression Operator"
    description: Operator, konstanta, dan fungsi perhitungan yang dapat dipakai dalam Expression
    pageDecoration:
      tree:
        priority: 0
---
# Expression Operator

[[Docs/Tipe Data/Expression]] ditulis seperti rumus di Excel, yaitu gabungan nilai, operator, dan fungsi perhitungan. Bedanya, Expression tidak mengenal sel seperti `A1` atau `B2:B10`. Nilainya diambil dari [[Docs/Tipe Data/Column]] pada [[Docs/Modul Data/Table/Apa itu Table|Table]] atau dari [[Docs/Modul Interface/Form/Elemen/Binding#Alias|Alias]] Elemen pada [[Docs/Modul Interface/Form/Apa itu Form|Form]].

## Nilai

| Nilai | Contoh | Keterangan |
| --- | --- | --- |
| Konstanta | `10`, `2.5` | Angka yang ditulis langsung. Gunakan titik untuk desimal. |
| Column | `Harga` | Nilai Column pada Row yang sama. |
| Alias | `jumlah` | Isian Elemen Form yang memiliki Alias tersebut. |

## Operator Perhitungan

| Simbol | Fungsi | Contoh | Hasil |
| --- | --- | --- | --- |
| `+` | Penjumlahan | `10 + 5` | [[^value/number|15]] |
| `-` | Pengurangan | `10 - 5` | [[^value/number|5]] |
| `*` | Perkalian | `10 * 5` | [[^value/number|50]] |
| `/` | Pembagian | `10 / 5` | [[^value/number|2]] |
| `%` | Sisa pembagian | `10 % 3` | [[^value/number|1]] |

Operator `*`, `/`, dan `%` dihitung lebih dulu daripada `+` dan `-`. Gunakan tanda kurung untuk mengubah urutannya, misalnya `(10 + 5) * 2`.

> **note** Tanda persen berbeda dengan Excel
> Di Excel, `%` berarti persen. Di Expression, `%` menghasilkan sisa pembagian. Untuk menghitung 10 persen, tulis `Harga * 0.1`.

## Fungsi Perhitungan

| Fungsi | Kegunaan | Contoh | Hasil |
| --- | --- | --- | --- |
| `SUM` | Menjumlahkan semua nilai. Minimal dua nilai. | `SUM(10, 5, 3)` | [[^value/number|18]] |
| `AVG` | Menghitung rata-rata semua nilai. Minimal dua nilai. | `AVG(10, 5, 3)` | [[^value/number|6]] |
| `POW` | Memangkatkan nilai pertama dengan nilai kedua. | `POW(2, 3)` | [[^value/number|8]] |

`POW` menerima nilai ketiga yang bersifat opsional sebagai pembagi. Hasilnya menjadi sisa pembagian, misalnya `POW(2, 3, 5)` menghasilkan [[^value/number|3]].

## Hal yang Perlu Diperhatikan

- Pembagian dengan nol, baik pada `/` maupun `%`, tidak menghasilkan nilai.
- Bila salah satu nilai yang dipakai kosong, hasil perhitungannya juga kosong.
- Fungsi Excel yang bekerja pada sel atau rentang sel, seperti `VLOOKUP` dan `SUMIF`, tidak tersedia. Untuk meringkas banyak Row, gunakan [[^field|Aggregate]] pada [[Docs/Tipe Data/Query]].
- Pada [[Docs/Modul Logic/Flow/Flow Block/Operator/Boolean/If|If Operator Block]], operator dipakai untuk membandingkan dua nilai. Contohnya ada di halaman block tersebut.

## Lihat Juga

- [[Docs/Tipe Data/Expression]]
- [[Docs/Modul Interface/Form/Elemen/State|State pada Elemen Form]]
- [[Docs/Modul Logic/Flow/Flow Block/Operator/Boolean/If|If Operator Block]]
