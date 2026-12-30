---
    status: draft
    title: Form Value
    description: Penjelasan cara mengisi Elemen input pada Form secara otomatis, dengan Expression atau dari tautan.
---
# Form Value

>**note** Form Value merupakan salah satu bagian Properties Panel pada [[Docs/Modul Interface/Form/Elemen/Pengenalan|Elemen Form]].

Value mengisi [[Docs/Modul Interface/Form/Elemen/Input|Elemen Input]] secara otomatis, sehingga pengisi tidak perlu mengetik hal yang sudah dapat diketahui Form. Isiannya dapat berasal dari [[Docs/Tipe Data/Expression]] atau dari tautan Form.

## Dari Mana Isian Berasal

| Asal | Kapan dipakai | Dapat diubah pengisi |
| --- | --- | --- |
| [[^field|Default Value]] | Nilainya selalu sama. | Ya |
| [[^field|Expression]] | Nilainya bergantung pada isian lain, misalnya tanggal hari ini. | Ya |
| [[^field|Expression]] dengan [[^field|Calculated]] | Nilainya harus selalu benar, misalnya jumlah dikali harga. | Tidak |
| [[#Mengisi dari Tautan|Tautan]] | Nilainya sudah diketahui saat Anda membagikan Form. | Ya |

Bila sebuah Elemen memiliki lebih dari satu asal, [[^field|Calculated]] selalu didahulukan, lalu tautan, lalu [[^field|Expression]], dan terakhir [[^field|Default Value]].

## Mengisi dengan Expression

1. Buka Form dan aktifkan [[Docs/Modul Interface/Form/Apa itu Form#Mode View dan Edit Mode|Edit Mode]].
2. Klik Elemen input.
3. Pada bagian [[^field|Value]] di Properties Panel, tulis [[^field|Expression]]. Ketik `@` untuk memilih Elemen lain.
4. Aktifkan [[^field|Calculated]] bila pengisi tidak boleh mengubah hasilnya.

Tanpa [[^field|Calculated]], isian mengikuti Expression sampai pengisi mengubahnya sendiri. Setelah itu, isian milik pengisi tidak ditimpa.

>**note** Hasil Calculated dihitung ulang saat Form dikirim
> Phoenix menghitung ulang isian [[^field|Calculated]] ketika menerima Form, sehingga hasil yang tersimpan selalu mengikuti Expression.

### Contoh Expression

| Kebutuhan | Expression | Calculated |
| --- | --- | --- |
| Tanggal hari ini sebagai nilai awal | `TODAY()` | [[^value/boolean/false]] |
| Total harga satu barang | `jumlah * harga` | [[^value/boolean/true]] |
| Subtotal setiap baris pada [[Docs/Modul Interface/Form/Elemen/Input/Table|Input Table]] | `jumlah * harga` pada kolom subtotal | [[^value/boolean/true]] |
| Total seluruh baris | `SUM(barang.subtotal)` | [[^value/boolean/true]] |

## Mengisi dari Tautan

Tambahkan [[Docs/Modul Interface/Form/Elemen/Binding#Alias|Alias]] dan nilainya di belakang tautan Form, misalnya `?nama=Budi&jumlah=3`. Huruf besar dan kecil pada Alias tidak dibedakan.

| Tipe data | Penulisan |
| --- | --- |
| [[Docs/Tipe Data/String]] dan [[Docs/Tipe Data/Text]] | Teks biasa. |
| [[Docs/Tipe Data/Number]] | Angka, misalnya `3` atau `2.5`. |
| [[Docs/Tipe Data/Boolean]] | `true` atau `false`. |
| [[Docs/Tipe Data/Date]] | `2026-12-31` |
| [[Docs/Tipe Data/Time]] | `08:30` |
| [[Docs/Tipe Data/DateTime]] | `2026-12-31T08:30` |
| [[Docs/Tipe Data/Year]] | `2026` |
| [[Docs/Tipe Data/EnumData]] | Nama pilihannya, misalnya `status=Baru`. |

Nilai yang tidak cocok dengan tipe datanya diabaikan dan isian tetap seperti biasa.

>**warning** Isian dari tautan dapat diubah
> Siapa pun dapat mengganti nilai pada tautan maupun di Form. Jangan memakainya untuk hal yang harus dapat dipercaya, misalnya harga.

## Batasan dan Catatan

- Value tersedia pada Elemen input yang menerima satu isian, termasuk kolom pada [[Docs/Modul Interface/Form/Elemen/Input/Table|Input Table]]. Input Table itu sendiri tidak memiliki Value.
- Tipe hasil Expression harus cocok dengan tipe Elemen. Elemen bertipe [[Docs/Tipe Data/String]] dan [[Docs/Tipe Data/Text]] menerima semua hasil yang dapat ditulis sebagai teks.
- Beberapa Value tidak boleh saling menunggu. Form menolak disimpan dan menyebutkan Elemen yang terlibat.
- [[Docs/Tipe Data/Row]], [[Docs/Tipe Data/File]], dan kolom pada Input Table tidak dapat diisi dari tautan.
- Di Edit Mode, hasil Expression tampil di bawah isian [[^field|Expression]], bukan pada Elemennya.

## Lihat Juga

- [[Docs/Modul Interface/Form/Elemen/State|Form State]]
- [[Docs/Modul Interface/Form/Elemen/Binding|Form Binding]]
- [[Docs/Tipe Data/Expression]]

<!--
  * [TODO] Tambahkan gambar bagian Value pada Properties Panel, misalnya `Docs/Modul Interface/Form/Elemen/value-form.png`.
-->
