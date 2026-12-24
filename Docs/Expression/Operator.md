---
    status: draft
    title: "Expression Operator"
    description: Daftar operator dan fungsi yang dapat dipakai dalam Expression
    pageDecoration:
      tree:
        priority: 0
    tags:
      draft
---
# Expression Operator

Operator adalah simbol yang menghubungkan dua nilai dalam [[Docs/Tipe Data/Expression]], misalnya untuk menjumlahkan dua [[Docs/Tipe Data/Column]].

## Operator Perhitungan

| Simbol | Fungsi | Contoh | Hasil |
| --- | --- | --- | --- |
| `+` | Penjumlahan | `10 + 5` | [[^value/number|15]] |
| `-` | Pengurangan | `10 - 5` | [[^value/number|5]] |
| `*` | Perkalian | `10 * 5` | [[^value/number|50]] |
| `/` | Pembagian | `10 / 5` | [[^value/number|2]] |
| `%` | Sisa pembagian | `10 % 3` | [[^value/number|1]] |

Operator `*`, `/`, dan `%` dihitung lebih dulu daripada `+` dan `-`. Gunakan tanda kurung untuk mengubah urutannya, misalnya `(10 + 5) * 2`.

## Fungsi

| Fungsi | Kegunaan | Jumlah nilai |
| --- | --- | --- |
| `SUM` | Menjumlahkan semua nilai. | Minimal 2 |
| `AVG` | Menghitung rata-rata semua nilai. | Minimal 2 |
| `POW` | Memangkatkan nilai pertama dengan nilai kedua. Nilai ketiga bersifat opsional dan menjadi pembagi untuk mengambil sisa hasilnya. | 2 atau 3 |

## Hal yang Perlu Diperhatikan

- Pembagian dengan nol, baik pada `/` maupun `%`, menghasilkan error.
- Perhitungan berlaku untuk nilai [[Docs/Tipe Data/Number]], [[Docs/Tipe Data/Boolean]], dan [[Docs/Tipe Data/Complex]].

## Lihat Juga

- [[Docs/Tipe Data/Expression]]
- [[Docs/Modul Logic/Flow/Flow Block/Operator/Boolean/If|If Operator Block]]

<!--
  * [TODO] Lengkapi daftar operator perbandingan yang diterima input Operator pada If Block dan expression pada State serta Validators di Form (misalnya "not empty"). Daftar ini tidak terlihat di antarmuka, sehingga belum dapat diverifikasi.
  * [TODO] Operator dan fungsi di atas berasal dari penyunting Expression aplikasi v0.15. Mohon konfirmasi bahwa daftarnya sudah lengkap, dan tambahkan screenshot penyunting Expression.
-->
