---
    title: "Improvement 01: Expression"
    description: Satu mesin Expression dengan perbandingan, logika, teks, tanggal, dan fungsi seperti Excel
    pageDecoration:
      tree:
        priority: 1
    tags:
      - improvement
---
# 01. Expression

>**note** Ringkasan
> Expression menjadi satu bahasa rumus untuk Column, State Form, Filter Query, dan Visible widget. Yang kurang saat ini adalah perbandingan, logika, teks, tanggal, dan penyunting yang benar-benar terpasang.

## Kebutuhan

Pengguna menulis rumus seperti di Excel, tanpa fungsi yang bekerja pada sel. Rumus yang sama harus berperilaku sama di mana pun ditulis.

| Tempat | Contoh | Hasil yang diharapkan |
| --- | --- | --- |
| Column | `Harga * Jumlah` | Number |
| State Form | `jenis_pelanggan == "Perusahaan"` | Boolean |
| Filter Query | `TODAY() - 7` | Date |
| Visible widget | `pesanan.Status != "Selesai" AND jumlah_item > 0` | Boolean |

## Kondisi Saat Ini

| Temuan | Bukti |
| --- | --- |
| Hanya `+ - * / %` yang dihitung. Simbol `= < > !` dikenali *tokenizer*, tetapi *parser* menolaknya sebagai "Unexpected token". | Fungsi `precedence` hanya mengenal lima operator. |
| Hanya ada `SUM`, `AVG`, dan `POW`. | Daftar fungsi pada kode `input-expression`. |
| Tidak ada teks (`"Selesai"`), angka negatif (`-5`), tanggal, dan nilai Boolean. | *Tokenizer* hanya mengenal angka, nama, dan simbol. |
| Nilai kosong pada satu operand membuat seluruh hasil kosong. | Evaluator menghentikan perhitungan. |
| **Angka 0 dianggap kosong** bila bertipe number, karena pemeriksaannya `value.number == ""` dan di JavaScript `0 == ""` bernilai benar. | Fungsi pemeriksa kosong untuk tipe `d`. |
| Penyunting tidak bisa dicapai pengguna. Di dialog Create Table, sel Header untuk format Expression kosong dan tidak bisa diketik. Di Form, ikon saklar tidak berfungsi. | Dicoba langsung. `input-expression` hanya dipakai di `input-state`. |
| Column dengan spasi (`Nama Barang`) tidak dikenali saat diketik. | Pola nama hanya `[a-zA-Z_][a-zA-Z0-9_]*`. |

Yang sudah baik dan perlu dipertahankan: rumus disimpan sebagai pohon (bukan teks), Column disimpan sebagai id sehingga aman saat diganti nama, dan ada dropdown saran.

## Rancangan

### EXP-1: Operator

Urutan dari yang dihitung paling akhir ke paling awal:

| Tingkat | Operator | Bentuk yang diterima | Disimpan sebagai |
| --- | --- | --- | --- |
| 1 | Atau | `OR`, `\|\|` | `\|\|` |
| 2 | Dan | `AND`, `&&` | `&&` |
| 3 | Bukan | `NOT`, `!` | `!` |
| 4 | Perbandingan | `==` atau `=`, `!=` atau `<>`, `>`, `<`, `>=`, `<=` | `==`, `!=`, `>`, `<`, `>=`, `<=` |
| 4 | Pemeriksaan isi | `x empty`, `x not empty` | `∅`, `!∅` |
| 5 | Tambah, kurang | `+`, `-` | sama |
| 6 | Kali, bagi, sisa bagi | `*`, `/`, `%` | sama |
| 7 | Negatif | `-x` | `neg` |

- `AND` didahulukan daripada `OR`, sama dengan Filter Query.
- Perbandingan teks dan `CONTAINS` membedakan huruf besar dan kecil, sama dengan operator [[Docs/Query/Filter/Operator|Like]] pada Query. Ini berbeda dari Excel, lihat keputusan D6 di [[Improvement/Pengenalan#Keputusan yang Dibutuhkan]]. Untuk menyamakannya, pakai `LOWER(kota) == "cilegon"`.
- Simbol yang disimpan memakai kunci yang sama dengan operator Filter Query, sehingga satu daftar berlaku untuk keduanya.
- `empty` dan `not empty` dipertahankan karena sudah ada di [[Docs/Modul Interface/Form/Elemen/State]] dan [[Docs/Modul Interface/Form/Elemen/Validator]].
- `%` tetap berarti sisa bagi. Ini berbeda dari Excel dan sudah ditulis di [[Docs/Expression/Operator]].

### EXP-2: Nilai

| Jenis | Cara menulis | Catatan |
| --- | --- | --- |
| Number | `10`, `2.5`, `-3` | |
| Text | `"Selesai"` | Tanda kutip dua. Kutip di dalam teks ditulis `\"`. |
| Boolean | `TRUE`, `FALSE` | |
| Date, DateTime | `DATE(2026, 12, 24)` atau lewat pemilih tanggal | Tidak menebak format dari teks. |
| EnumData | Dipilih dari dropdown | Setelah mengetik `status ==`, dropdown menampilkan EnumData dari Header kolom tersebut. Disimpan sebagai id, bukan nama. |
| Rujukan | `@` lalu pilih, atau ketik namanya | Column, Alias, atau Parameter. Tampil sebagai *token* berwarna. |
| Rujukan bertingkat | `pesanan.Pelanggan.Kota` | Untuk nilai bertipe [[Docs/Tipe Data/Row]]. Setelah titik, dropdown menampilkan Column dari Table tersebut. Maksimal tiga tingkat. |

Membandingkan EnumData dengan teks, misalnya `Status == "Selesai"`, juga diterima dan dicocokkan dengan Name. Saat disimpan, teks yang cocok diubah menjadi EnumData agar aman ketika namanya diganti.

### EXP-3: Fungsi

Fungsi mengikuti Excel, kecuali yang bekerja pada sel atau rentang sel.

| Kelompok | Prioritas 1 | Prioritas 2 |
| --- | --- | --- |
| Logika | `IF`, `AND`, `OR`, `NOT`, `IFERROR` | `IFS`, `SWITCH`, `XOR` |
| Angka | `SUM`, `AVG`/`AVERAGE`, `MIN`, `MAX`, `COUNT`, `ROUND`, `ROUNDUP`, `ROUNDDOWN`, `ABS`, `POW`/`POWER` | `INT`, `MOD`, `SQRT`, `CEILING`, `FLOOR`, `PRODUCT`, `MEDIAN`, `SIGN` |
| Tanggal | `TODAY`, `NOW`, `DATE`, `YEAR`, `MONTH`, `DAY`, `DAYS` | `EDATE`, `EOMONTH`, `WEEKDAY`, `HOUR`, `MINUTE`, `NETWORKDAYS` |
| Teks | `CONCAT`, `LEN`, `CONTAINS`, `UPPER`, `LOWER`, `TRIM` | `LEFT`, `RIGHT`, `MID`, `SUBSTITUTE`, `TEXT`, `VALUE`, `PROPER` |

Sengaja tidak disediakan: `VLOOKUP`, `HLOOKUP`, `XLOOKUP`, `INDEX`, `MATCH`, `OFFSET`, `INDIRECT`, `ROW`, `COLUMN`, `SUMIF`, dan `COUNTIF`. Kebutuhannya dijawab oleh rujukan bertingkat (`pesanan.Pelanggan.Kota`) dan Aggregate pada Query. `RAND` juga tidak disediakan karena hasilnya berubah setiap dihitung.

Selisih dua Date menghasilkan jumlah hari, dan `Date + Number` menghasilkan Date. Zona waktu mengikuti pengaturan Pro. Bila belum ada pengaturan itu, pakai zona waktu perangkat dan kirimkan ke server supaya `TODAY()` sama di kedua sisi.

### EXP-4: Aturan nilai kosong

| Operasi | Hasil bila ada yang kosong |
| --- | --- |
| `+ - * / %` | Kosong |
| `SUM`, `AVG`, `MIN`, `MAX`, `COUNT` | Nilai kosong dilewati. Bila semua kosong, hasilnya kosong (`COUNT` menghasilkan 0). |
| `>`, `<`, `>=`, `<=` | `FALSE` |
| `==`, `!=` | Kosong hanya sama dengan kosong. |
| `empty`, `not empty` | Selalu `TRUE` atau `FALSE` |
| Dipakai sebagai kondisi | Kosong dianggap `FALSE` |

Kosong berarti tidak ada nilai atau teks berisi nol karakter. **Angka 0 dan `FALSE` bukan kosong.**

Pembagian dengan nol dan tipe yang tidak cocok adalah error, bukan kosong. Pada Column, sel menampilkan tanda peringatan dengan pesannya. Saat ini sel hanya tampil kosong sehingga pengguna tidak tahu ada yang salah.

### EXP-5: Penyunting

```
┌ Visible ─────────────────────────────── [ fx ] ┐
│ [pesanan.Status] != "Selesai" AND [jumlah_it▌  │
├────────────────────────────────────────────────┤
│ Parameter   jumlah_item        Number          │
│ Fungsi      IF, SUM, TODAY …                   │
├────────────────────────────────────────────────┤
│ ✓ Boolean · Hasil sekarang: TRUE               │
└────────────────────────────────────────────────┘
```

- Dropdown dikelompokkan: rujukan yang tersedia di tempat itu, lalu fungsi. Setiap baris menampilkan tipe datanya.
- Setelah memilih fungsi, tampil petunjuk isian, misalnya `IF(kondisi, jika benar, jika salah)`.
- Baris bawah menampilkan tipe hasil dan **hasil dengan data saat ini**, supaya pengguna tahu rumusnya benar sebelum menyimpan.
- Error menunjuk posisi dan menyarankan perbaikan. Contoh: "Harus menghasilkan Boolean, sekarang Number. Tambahkan perbandingan, misalnya `> 0`."
- Rujukan yang sumbernya dihapus tampil merah dengan nama terakhirnya, bukan hilang.

Penyunting menerima dua masukan dari tempat ia dipakai: daftar rujukan yang tersedia dan tipe hasil yang diharapkan. Dengan begitu komponennya tidak perlu tahu sedang dipakai di Table, Form, atau Canvas. Saat ini daftar itu hanya bisa berasal dari Column (`EXPRESSION_COLUMN_FORM`), dan token itu tidak pernah disediakan.

## Bentuk Data

Struktur lama tetap berlaku. Tambahannya hanya `src`, `path`, tipe konstanta baru, dan operator baru.

```json
{
  "type": "~", "format": "plain",
  "body": {
    "et": "calc", "op": "&&",
    "vs": [
      { "et": "calc", "op": "!=", "vs": [
        { "et": "val", "src": "param", "id": "prm_8f2c", "path": [311] },
        { "et": "const", "t": "f", "v": { "id": 334 } } ] },
      { "et": "calc", "op": ">", "vs": [
        { "et": "val", "src": "param", "id": "prm_b71a" },
        { "et": "const", "t": "d", "v": { "number": 0 } } ] }
    ]
  }
}
```

| Field | Keterangan |
| --- | --- |
| `src` | `column` (bawaan bila tidak ada), `element` (Alias Form), atau `param` (Parameter Canvas). |
| `path` | Daftar id Column yang ditelusuri dari nilai bertipe Row. |
| `vs` | Dua isi untuk operator biasa, satu isi untuk `!`, `neg`, `∅`, dan `!∅`. |

## Satu Aturan untuk Frontend dan Backend

Expression dihitung di dua sisi: frontend untuk tampilan langsung, dan backend untuk Filter, Required, dan penyimpanan. Perbedaan kecil di antara keduanya akan menjadi bug yang sulit dilacak.

Buat satu berkas uji bersama (JSON berisi rumus, nilai masukan, dan hasil yang diharapkan), lalu jalankan di kedua sisi pada setiap *build*. Isinya minimal mencakup seluruh tabel di EXP-1 dan EXP-4.

## Kriteria Selesai

- [ ] `Harga * Jumlah` dapat ditulis di dialog Create Table dan Edit Table, lalu hasilnya tampil di Table.
- [ ] `0 + 5` dari Column bernilai 0 menghasilkan 5, bukan kosong.
- [ ] `-5 + 2 * 3 > 0 AND NOT (1 > 2)` menghasilkan `TRUE`.
- [ ] `"a" == "A"` dan `CONTAINS("Abc", "B")` menghasilkan `FALSE`, sedangkan `LOWER("A") == "a"` menghasilkan `TRUE`.
- [ ] Column bernama `Nama Barang` dapat dirujuk lewat `@` dan tetap benar setelah diganti nama.
- [ ] Rumus lama (`+ - * / %`, `SUM`, `AVG`, `POW`) menghasilkan nilai yang sama, kecuali perubahan D4 di [[Improvement/Pengenalan#Keputusan yang Dibutuhkan]].
- [ ] Berkas uji bersama lulus di frontend dan backend.
- [ ] Halaman diperbarui: [[Docs/Expression/Operator]], [[Docs/Tipe Data/Expression]], [[Docs/Modul Logic/Flow/Flow Block/Operator/Boolean/If]] (memakai daftar operator yang sama).

## Di Luar Cakupan

- Fungsi buatan pengguna.
- Rumus yang membaca Row lain di Table yang sama. Gunakan Query dengan Aggregate.
