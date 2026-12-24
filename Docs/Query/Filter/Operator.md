---
    status: draft
    title: "Query Filter Operator"
    description: Daftar operator yang dapat dipakai pada Filter dalam Query beserta fungsinya
    pageDecoration:
      tree:
        priority: 1
    tags:
      draft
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
| `[]` | [[^field|In]] | Nilai Column termasuk salah satu isi Operand. | Wajib, berupa [[Docs/Tipe Data/Array]] |
| `%%` | [[^field|Like]] | Nilai Column memuat teks pada Operand. | Wajib, berupa teks |
| `!%` | [[^field|Not Like]] | Nilai Column tidak memuat teks pada Operand. | Wajib, berupa teks |

> **warning** Operator yang belum dapat digunakan
> [[^field|Belong To]] (`3`), [[^field|Not Belong To]] (`!3`), [[^field|Have]] (`E`), [[^field|Don't Have]] (`!E`), dan [[^field|Group]] (`G`) tampil pada daftar, tetapi belum dapat digunakan. Query menampilkan pesan [[^field|Filter Operator Belong/Have Cannot Be Used Yet]].

## Menambahkan Filter

1. Klik [[^button/nolabel/q]] untuk membuka [[^field|Query Configuration]].
2. Klik [[^button/add|Filter]]. Satu baris kondisi muncul, diawali [[^field|WHERE]].
3. Pilih Column. Selain Column milik Table, tersedia [[^field|ID]], [[^field|Created At]], dan [[^field|Updated At]].
4. Pilih operator.
5. Isi [[Docs/Query/Filter/Operand|Operand]] bila operator membutuhkannya.

## Menggabungkan Beberapa Filter

Mulai kondisi kedua, [[^field|WHERE]] diganti dengan pilihan cara penggabungan.

| Pilihan | Fungsi |
| --- | --- |
| [[^field|AND]] | Row harus memenuhi kondisi ini dan kondisi lainnya. |
| [[^field|OR]] | Row cukup memenuhi salah satu kondisi. |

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

<!--
  * [TODO] Konfirmasi operator Like dan Not Like: apakah mencocokkan sebagian teks (seperti yang ditulis), dan apakah membedakan huruf besar dan kecil.
  * [TODO] Konfirmasi operator In. Pada aplikasi v0.15, Query dengan operator In tampaknya tidak ikut tersimpan walaupun Operand sudah berisi. Bila memang belum didukung, pindahkan In ke daftar operator yang belum dapat digunakan.
  * [TODO] Konfirmasi urutan evaluasi bila AND dan OR dipakai bersamaan.
-->
