---
    status: release
    title: "Expression"
    description: 
    pageDecoration:
      tree:
        priority: 0
---
# Expression

Expression adalah [[Docs/Tipe Data/Pengenalan|Tipe Data]] yang berisi rumus. Hasilnya dihitung dari data lain dan mengikuti perubahan data tersebut. Penulisannya dijelaskan di [[Docs/Expression/Operator|Expression Operator]].

## Penggunaan

| Tempat | Kegunaan | Nilai yang dapat dipakai |
| --- | --- | --- |
| [[Docs/Tipe Data/Column]] pada [[Docs/Modul Data/Table/Apa itu Table|Table]] | Menghitung nilai untuk setiap [[Docs/Tipe Data/Row]], misalnya `Harga * Jumlah`. | Column pada Row yang sama |
| [[Docs/Modul Interface/Form/Elemen/State|State]] dan [[Docs/Modul Interface/Form/Elemen/Validator|Validator]] pada [[Docs/Modul Interface/Form/Apa itu Form|Form]] | Menentukan kapan Elemen tampil, aktif, terkunci, atau wajib diisi. | [[Docs/Modul Interface/Form/Elemen/Binding#Alias|Alias]] Elemen input |
| [[Docs/Modul Interface/Canvas/Binding|Binding]] pada [[Docs/Modul Interface/Canvas/Apa itu Canvas|Canvas]] | Menyaring data, menampilkan widget, dan mengisi teks. | [[Docs/Modul Interface/Canvas/Parameter|Parameter]] Canvas |

## Menulis Expression pada Table

1. Buka dialog Create Table atau Edit Table.
2. Tambahkan [[Docs/Tipe Data/Column]] dengan Format Expression.
3. Tulis rumus pada kolom [[^field|Header]]. Ketik `@` untuk memilih Column.
4. Periksa baris di bawahnya sampai tidak ada kesalahan, lalu simpan.

Hasilnya dihitung oleh Phoenix sehingga tidak dapat diisi manual. Sel yang gagal dihitung, misalnya karena pembagian dengan nol, menampilkan tanda peringatan.

## Format
>**note** Tipe data ini tidak memiliki format khusus.
