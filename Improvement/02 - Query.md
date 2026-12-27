---
    title: "Improvement 02: Query"
    description: Kondisi bertingkat, Order, Limit, dan nilai dinamis pada Query
    pageDecoration:
      tree:
        priority: 2
    tags:
      - improvement
---
# 02. Query

>**note** Ringkasan
> Query dapat menjawab pertanyaan tampilan data yang nyata: "10 pesanan terbaru yang belum selesai dari Cilegon atau Jakarta". Untuk itu dibutuhkan kondisi bertingkat, Order, Limit, dan nilai yang bisa berubah.

## Kebutuhan

| Pertanyaan pengguna | Yang dibutuhkan |
| --- | --- |
| Pesanan terbaru di atas | Order |
| Lima produk terlaris | Aggregate, Order, Limit |
| Belum selesai **dan** (dari Cilegon **atau** Jakarta) | Kondisi bertingkat |
| Pesanan tujuh hari terakhir | Nilai Expression pada Filter |
| Item milik pesanan yang sedang dibuka | Nilai Parameter pada Filter |
| Kota dengan lebih dari 10 pesanan | Filter setelah Aggregate |
| Pelanggan yang belum pernah memesan | Filter berdasarkan relasi |

## Kondisi Saat Ini

| Temuan | Bukti |
| --- | --- |
| **Order tidak ada di antarmuka.** Data yang dikirim selalu `"sort": []`. | Kode `app-modal-query`. |
| **Kondisi bertingkat baru separuh.** Ada operator `G` (Group), data yang dikirim sudah mengenal `{op, group}`, tetapi antarmukanya hanya bertuliskan "group logic" dan selalu ditolak. | Dicoba langsung: "Filter Operator Belong/Have Cannot Be Used Yet". |
| **Operator In tidak pernah tersimpan.** Array sudah diisi, tetapi pesan "Filter Value Must Not Empty Array" tetap tampil dan tidak ada permintaan simpan. | Dicoba langsung. Lihat FIX-1. |
| Pengubah tanggal (*magnitude, second, val. diff, quarter*) ada di kode, tetapi tidak pernah ditampilkan. | `convable` selalu `false`. |
| Join berdasarkan Column menampilkan "Not supported yet". | Kode `app-modal-query`. |
| Nilai Filter hanya statis. | Tidak ada pilihan lain di antarmuka. |

Artinya struktur datanya sudah disiapkan untuk sebagian fitur ini. Pekerjaannya lebih banyak di antarmuka dan validasi.

## Rancangan

Susunan panel Query Configuration mengikuti urutan berpikir pengguna: ambil dari mana, saring apa, ringkas bagaimana, tampilkan apa, urutkan bagaimana.

```
Query Configuration
[Table ▾] [Pesanan]
Filter                                      + Filter  + Group
  WHERE [Status]  !=  [Selesai]
  AND   ┌ Group                             + Filter  + Group
        │ WHERE [Kota] == [Cilegon]
        │ OR    [Kota] == [Jakarta]
        └
  Status != Selesai DAN (Kota = Cilegon ATAU Kota = Jakarta)
Group / Aggregate …
Show / Hide …
Order                                                + Order
  1 ⋮⋮ [Created At]   Terbaru ke terlama ▾
Limit  [10]
12 dari 240 Row · Lihat hasil
```

### QRY-1: Order

- Bagian baru **Order**, berisi satu atau lebih baris: Column, arah, dan pegangan ⋮⋮ untuk mengubah prioritas.
- Label arah mengikuti tipe data, karena "ascending" sulit dipahami pengguna umum:

| Tipe data | Naik | Turun |
| --- | --- | --- |
| String, Text | A ke Z | Z ke A |
| Number | Terkecil ke terbesar | Terbesar ke terkecil |
| Date, DateTime | Terlama ke terbaru | Terbaru ke terlama |
| Boolean | Tidak ke Ya | Ya ke Tidak |
| EnumData | Sesuai urutan di Enum | Kebalikan urutan di Enum |
| Row | Sesuai Alias Table | Kebalikannya |

- Nilai kosong selalu di akhir, apa pun arahnya. Pilihan "kosong di awal" tersedia di menu baris.
- Bila Aggregate dipakai, Order hanya dapat memilih Column di Group atau hasil Aggregate.
- Server selalu menambahkan ID sebagai pengurut terakhir. Tanpa itu, Row dengan nilai sama dapat berpindah halaman saat *pagination*.
- Klik judul kolom di tabel mengubah urutan **sementara** untuk pengguna itu saja, tanpa mengubah Query.

### QRY-2: Kondisi bertingkat

- Tombol **+ Group** di samping **+ Filter** membuat kelompok berisi kondisinya sendiri. Kelompok dapat berada di dalam kelompok, maksimal lima tingkat.
- `G (Group)` dihapus dari daftar operator. Group bukan cara membandingkan, jadi tempatnya bukan di sana.
- Di setiap tingkat, AND didahulukan lalu OR, sama seperti perilaku yang sudah didokumentasikan di [[Docs/Query/Filter/Operator]].
- Bila satu tingkat mencampur AND dan OR, bagian AND diberi garis penghubung supaya pengguna melihat mana yang dihitung dulu.
- Menu baris: **Jadikan Group**, **Keluarkan dari Group**, **Duplikat**, **Hapus**. Baris dapat diseret antar kelompok.
- Kalimat ringkasan di bawah Filter ditulis ulang otomatis dengan tanda kurung. Ini cara tercepat bagi pengguna untuk memeriksa logikanya.
- Kelompok kosong menampilkan pesan "Group belum berisi kondisi" dan tidak disimpan.

**Pengaruh pada Add Row.** Saat ini Row baru dari Table View terisi otomatis sesuai syarat Filter. Dengan kondisi bertingkat, aturannya menjadi:

| Kondisi | Terisi otomatis? |
| --- | --- |
| `==` yang seluruh jalurnya dihubungkan AND | Ya |
| `==` di dalam atau di samping OR | Tidak, karena nilainya tidak pasti |
| Operator selain `==` | Tidak |
| Nilai dari Parameter | Ya, dengan nilai Parameter saat itu |

### QRY-3: Limit

- Isian angka opsional. Kosong berarti tanpa batas.
- Limit dihitung setelah Filter, Aggregate, dan Order.
- Bila Limit terisi, *pagination* hanya membagi hasil yang sudah dibatasi.
- [[Docs/Modul Interface/Canvas/Widget/Chart/Pie|Chart Pie]] sudah memiliki Limit sendiri di Header Toolbar. Pertahankan sebagai pintasan yang mengubah Limit Query, supaya tidak ada dua batas yang berbeda.

### QRY-4: Nilai dinamis

Setiap nilai Filter memiliki ikon saklar, sama seperti State di Form.

| Mode | Ikon | Isi |
| --- | --- | --- |
| Statis | Ikon tipe data | Seperti sekarang |
| Expression | `fx` | Penyunting dari [[Improvement/01 - Expression#EXP-5: Penyunting]]. Rujukan yang tersedia: Parameter Canvas dan fungsi. |

- Tipe hasil Expression harus sama dengan tipe Operand yang dibutuhkan operator.
- Column dari Row yang disaring belum dapat dirujuk di sini. Perbandingan antar Column masuk QRY-5.
- Expression dihitung **satu kali di server sebelum Query dijalankan**, lalu nilainya dimasukkan sebagai parameter SQL. Jangan pernah menyusun SQL dengan menggabungkan teks.
- Di Table View, Timeline, dan Space hanya fungsi yang tersedia, misalnya `TODAY() - 7`, karena di sana belum ada Parameter.

**Bila nilainya kosong**, ada pilihan di menu baris:

| Pilihan | Perilaku | Bawaan untuk |
| --- | --- | --- |
| Abaikan kondisi | Kondisi dilewati, seolah tidak ada. | Parameter opsional, misalnya filter Status di dasbor |
| Hasil kosong | Query tidak menghasilkan Row. | Parameter wajib, dan **semua** parameter pada Canvas publik |

### QRY-5: Lanjutan

Dikerjakan setelah tahap 1 sampai 5, dengan urutan manfaat berikut:

1. **Filter setelah Aggregate.** Bagian Filter pada kelompok Aggregate, misalnya `count > 10`.
2. **Have dan Belong To.** Menyaring berdasarkan relasi, misalnya Pelanggan yang *memiliki* Pesanan dengan Status Diproses. Isinya adalah Group (QRY-2) yang berlaku pada Table terkait. Label yang disarankan: "Memiliki data di" dan "Merupakan bagian dari".
3. **Column hitungan** di Show, berupa Expression dengan nama sendiri.
4. **Nama tampilan** untuk Column di Show dan hasil Aggregate.
5. **Distinct**, untuk daftar nilai unik.
6. **Perbandingan antar Column**, misalnya Diambil lebih besar dari Dijanjikan.
7. **Join berdasarkan Column.**
8. **Abaikan huruf besar dan kecil** sebagai pilihan pada Like dan Not Like. Bawaannya tetap membedakan. Pengguna yang mencari `cilegon` biasanya juga mengharapkan `Cilegon`.

## Bentuk Data

```json
{
  "show": [{ "field": 309 }, { "field": 312 }],
  "group": [], "aggr": [],
  "filter": [
    { "op": "&&", "field": 311, "exp": "!=", "type": "f", "value": 334 },
    { "op": "&&", "group": [
      { "op": "&&", "field": 320, "exp": "==", "type": "f", "value": 401 },
      { "op": "||", "field": 320, "exp": "==", "type": "f", "value": 402 }
    ] },
    { "op": "&&", "field": "created_at", "exp": ">=", "type": "~",
      "value": { "type": "~", "format": "plain", "body": { "et": "calc", "op": "-", "vs": [
        { "et": "func", "n": "TODAY", "ps": [] },
        { "et": "const", "t": "d", "v": { "number": 7 } } ] } },
      "on_empty": "skip" }
  ],
  "sort": [{ "field": "created_at", "dir": "desc", "empty": "last" }],
  "limit": 10
}
```

- `op` tetap berarti penghubung ke kondisi sebelumnya pada tingkat yang sama.
- `group` memakai bentuk yang sama secara berulang.
- `type: "~"` menandai nilai Expression.
- Query lama tanpa `sort`, `limit`, dan `on_empty` berperilaku persis seperti sekarang.

## Kasus Khusus

| Kasus | Perilaku |
| --- | --- |
| Column pada Order atau Filter dihapus dari Table | Baris tampil merah dengan nama terakhirnya. Query menampilkan error yang menyebut Column tersebut, bukan diam-diam melewatinya. |
| Kaidah [[Docs/Query/Output/Table|Table Output]] dengan Aggregate | Hasilnya ringkasan, bukan Row asli. Tombol Save, Delete, dan Add Row disembunyikan. |
| Series Output | Order berlaku pada label atau nilai. Bersama Limit, ini menjadi "lima terbesar". |
| Single Output | Order dan Limit disembunyikan bila memakai Aggregate. |
| Order pada Column bertipe Query, Object, atau File | Tidak dapat dipilih. |

## Kriteria Selesai

- [ ] `A DAN (B ATAU C)` dan `(A DAN B) ATAU C` menghasilkan Row yang berbeda dan benar pada data uji.
- [ ] Kelompok bertingkat tetap utuh setelah disimpan, dimuat ulang, dan diduplikasi bersama komponennya.
- [ ] Order dua tingkat bekerja, dan tidak ada Row ganda atau hilang antar halaman saat nilainya sama.
- [ ] "Lima produk terlaris" dapat dibuat hanya dari panel Query.
- [ ] Filter `Created At >= TODAY() - 7` tetap benar keesokan harinya tanpa disunting.
- [ ] Add Row mengikuti tabel aturan di QRY-2.
- [ ] Semua Query yang ada sebelum rilis menghasilkan data yang sama.
- [ ] Halaman diperbarui: [[Docs/Query/Filter/Operator]], [[Docs/Query/Filter/Operand]], [[Docs/Query/Output/Table]], [[Docs/Tipe Data/Query]], dan halaman baru untuk Order dan Limit.
