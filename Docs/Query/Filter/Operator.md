---
    status: release
    title: "Query Filter Operator"
    description: Daftar operator yang dapat dipakai pada Filter dalam Query beserta fungsinya
    pageDecoration:
      tree:
        priority: 1
---
# Query Filter Operator

Operator menentukan cara nilai [[Docs/Tipe Data/Column]] dibandingkan dengan [[Docs/Query/Filter/Operand|Operand]] pada bagian [[^field|Filter]] di [[Docs/Tipe Data/Query]]. Hanya [[Docs/Tipe Data/Row]] yang memenuhi kondisi yang masuk ke hasil Query.

![[Docs/Query/Filter/filter-operator.png|Daftar operator pada bagian Filter di Query Configuration]]

## Daftar Operator

| Simbol | Label | Row lolos bila | Operand |
| --- | --- | --- | --- |
| `==` | [[^field|Equal]] | Nilai Column sama dengan Operand. | Wajib |
| `!=` | [[^field|Not Equal]] | Nilai Column tidak sama dengan Operand. | Wajib |
| `>` | [[^field|More Than]] | Nilai Column lebih besar dari Operand. | Wajib |
| `<` | [[^field|Less Than]] | Nilai Column lebih kecil dari Operand. | Wajib |
| `>=` | [[^field|More Than Equal]] | Nilai Column lebih besar dari atau sama dengan Operand. | Wajib |
| `<=` | [[^field|Less Than Equal]] | Nilai Column lebih kecil dari atau sama dengan Operand. | Wajib |
| `∅` | [[^field|Is Empty]] | Column tidak memiliki nilai. | Tidak ada |
| `!∅` | [[^field|Is Filled]] | Column memiliki nilai. | Tidak ada |
| `[]` | [[^field|In]] | Nilai Column termasuk salah satu isi Operand. | Wajib, hanya berupa [[Docs/Tipe Data/Array]] |
| `%%` | [[^field|Like]] | Nilai Column memuat teks pada Operand. Huruf besar dan kecil dibedakan. | Wajib, berupa teks |
| `!%` | [[^field|Not Like]] | Nilai Column tidak memuat teks pada Operand. Huruf besar dan kecil dibedakan. | Wajib, berupa teks |

> **note** Like membedakan huruf besar dan kecil
> Operand `cilegon` tidak menemukan nilai `Cilegon`. Tulis Operand dengan huruf besar dan kecil yang sama seperti datanya.

## Relation

Relation menyaring Row berdasarkan data di Table lain yang terhubung lewat Column bertipe [[Docs/Tipe Data/Row]].

| Pilihan | Row lolos bila |
| --- | --- |
| [[^field|Has data in]] | Ada Row di Table lain yang menunjuk ke Row ini. |
| [[^field|Has no data in]] | Tidak ada Row di Table lain yang menunjuk ke Row ini. |
| [[^field|Is part of]] | Row yang dirujuk memenuhi kondisi di bagian [[^field|Where]]. |
| [[^field|Is not part of]] | Row yang dirujuk tidak memenuhi kondisi di bagian [[^field|Where]]. |

Bagian [[^field|Where]] bersifat opsional pada dua pilihan pertama. Contohnya, Table pelanggan dengan [[^field|Has no data in]] Table pesanan dan [[^field|Where]] tanggal lebih besar dari `TODAY() - 90` menampilkan pelanggan yang tidak memesan selama 90 hari terakhir.

## Menambahkan Filter

1. Klik [[^button/nolabel/q]] untuk membuka [[^field|Query Configuration]].
2. Klik [[^button/add|Filter]]. Satu baris kondisi muncul, diawali [[^field|WHERE]].
3. Pilih Column. Selain Column milik Table, tersedia [[^field|ID]], [[^field|Created At]], dan [[^field|Updated At]].
4. Pilih operator.
5. Isi [[Docs/Query/Filter/Operand|Operand]] bila operator membutuhkannya.

Selain [[^button/add|Filter]], tersedia [[^button/add|Group]] untuk menyatukan beberapa kondisi dan [[^button/add|Relation]] untuk memeriksa Table lain. Menu pada setiap kondisi berisi [[^field|Make a group]], [[^field|Take out of the group]], [[^field|Move up]], [[^field|Move down]], [[^field|Duplicate]], dan [[^field|Delete]].

Bila kondisinya lebih dari satu, kalimat di bawah Filter merangkum cara kondisi tersebut dibaca.

## Menggabungkan Beberapa Filter

Mulai kondisi kedua, [[^field|WHERE]] diganti dengan pilihan cara penggabungan.

| Pilihan | Fungsi |
| --- | --- |
| [[^field|AND]] | Row harus memenuhi kondisi ini dan kondisi lainnya. |
| [[^field|OR]] | Row cukup memenuhi salah satu kondisi. |

Bila [[^field|AND]] dan [[^field|OR]] dipakai bersamaan, [[^field|AND]] didahulukan, lalu [[^field|OR]]. Misalnya tiga kondisi berikut:

| Urutan | Penggabung | Kondisi |
| --- | --- | --- |
| 1 | [[^field|WHERE]] | [[^field/column|Status]] sama dengan [[^value/enumdata|Menunggu]] |
| 2 | [[^field|OR]] | [[^field/column|Status]] sama dengan [[^value/enumdata|Diproses]] |
| 3 | [[^field|AND]] | [[^field/column|Total]] lebih besar dari [[^value/number|150000]] |

Kondisi 2 dan 3 dihitung lebih dulu. Hasilnya adalah semua pesanan berstatus [[^value/enumdata|Menunggu]], ditambah pesanan berstatus [[^value/enumdata|Diproses]] yang totalnya lebih dari [[^value/number|150000]].

Untuk mengubah urutannya, satukan kondisi 1 dan 2 ke dalam satu [[^field|Group]]. Hasilnya menjadi pesanan berstatus [[^value/enumdata|Menunggu]] atau [[^value/enumdata|Diproses]], dan semuanya bertotal lebih dari [[^value/number|150000]]. Group yang belum berisi kondisi tidak disimpan.

## Pesan Error

| Pesan | Penyebab |
| --- | --- |
| [[^field|Filter Expression Must Be Filled]] | Operator belum dipilih. |
| [[^field|Filter Field Must Be Filled]] | Column belum dipilih. |
| [[^field|Filter Value Must Be Filled]] | Operator membutuhkan Operand, tetapi Operand kosong. |

Selama pesan error tampil, perubahan Query belum disimpan.

## Lihat Juga

- [[Docs/Query/Filter/Operand|Query Filter Operand]]
- [[Docs/Query/Output/Table|Query Table Output]]
- [[Docs/Modul Logic/Flow/Flow Block/Query/Condition/Add Table Filter|Add Table Filter Block]]
