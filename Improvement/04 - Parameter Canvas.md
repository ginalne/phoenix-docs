---
    title: "Improvement 04: Parameter Canvas"
    description: Parameter di header Canvas yang diisi dari tautan, pengguna, atau parameter lain
    pageDecoration:
      tree:
        priority: 4
    tags:
      - improvement
---
# 04. Parameter Canvas

>**note** Ringkasan
> Canvas memiliki Parameter di header. Nilainya datang dari tautan, dari pengguna, atau diturunkan dari Parameter lain. Satu Canvas "Ringkasan Pesanan" cukup untuk semua pesanan.

## Kebutuhan

**Contoh utama: Ringkasan Pesanan.** Staf membuka `…/canvas/14?pesanan=5`. Header menampilkan pesanan nomor 5. Widget menampilkan nama pelanggan, daftar item, dan peringatan bila pesanan terlambat. Staf memilih pesanan lain dari header, lalu seluruh widget ikut berganti dan tautannya berubah, sehingga bisa langsung dibagikan.

**Contoh kedua: Dasbor Penjualan.** Header berisi rentang tanggal dan Status. Keduanya opsional. Saat kosong, dasbor menampilkan semua data.

## Kondisi Saat Ini

| Temuan | Bukti |
| --- | --- |
| [[Docs/Modul Interface/Canvas/Binding]] sudah menjelaskan parameter dengan Name, Format, Header, dan Default Value, tetapi tidak ada di aplikasi. | Bilah navigasi hanya memuat Edit, Publish, mode, Save, dan Refresh. |
| `canvas/detail` hanya mengirim `id`, dan data awal widget ikut dikirim di dalam responsnya. | Kode `app-canvas`. |
| **Widget Table sudah meneruskan semua query param tautan** ke `canvas/widget/{canvas}/{widget}/data`. | Kode `canvas-widget-table`. Jalur ini dapat langsung dipakai. |
| `search` dan `page` dipakai bersama oleh semua widget Table, sehingga dua Table dalam satu Canvas berpindah halaman bersamaan. | Kode yang sama. Lihat FIX-6. |
| Query param `edit` sudah dipakai untuk membuka mode Edit. | Kode `app-canvas`. |

## Apakah Input Parameter Bersifat Seperti Query?

**Tidak seluruhnya.** Input-nya tetap isian biasa, sedangkan Query dipakai di dua tempat yang berbeda. Memisahkan keduanya membuat Parameter sederhana tetap sederhana.

| Bagian | Pertanyaannya | Memakai Query? |
| --- | --- | --- |
| **Sumber nilai** | Dari mana nilai Parameter ini berasal? | Hanya bila sumbernya memang Query |
| **Pilihan** | Nilai apa saja yang boleh dipilih pengguna? | Ya, opsional, untuk menyaring isi dropdown |

Ada empat sumber nilai:

| Sumber | Diisi oleh | Contoh | Kapan dipakai |
| --- | --- | --- | --- |
| **Input** | Tautan, pengguna, atau Default Value | `pesanan`, `rentang_tanggal` | Nilai awal yang menentukan segalanya |
| **Column** | Otomatis, dari Parameter bertipe Row | `status` dari `pesanan.Status` | Mengambil satu nilai dari Row yang sedang dibuka |
| **Expression** | Otomatis, dihitung | `terlambat` = `TODAY() > pesanan.Dijanjikan` | Kondisi dan perhitungan |
| **Query** | Otomatis, hasil Query dengan kaidah Single Output | `jumlah_item` = jumlah Item dengan Pesanan = `pesanan` | Ringkasan dari Table lain |

Tiga sumber terakhir adalah **Parameter turunan** (*dependent*): tidak dapat diisi pengguna dan tidak dapat diisi dari tautan.

>**note** Sering kali Parameter turunan tidak diperlukan
> Karena Expression mendukung rujukan bertingkat, widget dapat langsung memakai `pesanan.Status`. Buat Parameter turunan bila nilainya dipakai berulang, perlu nama yang jelas, atau berasal dari Table lain.

Editor Query yang sekarang sudah mendukung batasan kaidah Single Output (`queryOutput: "single"`, dipakai widget Text), jadi sumber Query tidak membutuhkan editor baru.

## Rancangan

### CNV-1: Bilah Parameter

```
┌ Ringkasan Pesanan        Edit  Publish  mode  Save  Refresh ┐
├─────────────────────────────────────────────────────────────┤
│ Pesanan [ 5 - Anna ▾ ]   Status: Diproses     ⟲   🔗 Salin  │
└─────────────────────────────────────────────────────────────┘
```

- Bilah tampil di bawah header hanya bila Canvas memiliki Parameter yang ditampilkan.
- Bentuk isian mengikuti Format, memakai komponen `input-value` yang sama dengan sel Table dan [[Docs/Modul Data/Table/Row Form]].
- Parameter turunan tampil sebagai teks, bukan isian.
- ⟲ mengembalikan semua ke Default Value. 🔗 menyalin tautan dengan nilai saat ini.
- Di layar kecil, bilah menjadi satu tombol **Parameter (2)** yang membuka panel. Parameter wajib yang masih kosong tetap tampil di luar panel.

### CNV-2: Mengatur Parameter

Pada Edit Mode, bilah menampilkan **+ Parameter** dan setiap Parameter dapat diklik untuk membuka pengaturannya.

| Pengaturan | Isi | Berlaku untuk |
| --- | --- | --- |
| Name | Dipakai di tautan dan Expression. Huruf kecil, angka, dan garis bawah. Unik. | Semua |
| Label | Teks yang dilihat pengguna. Name dibuat otomatis dari Label. | Semua |
| Sumber | Input, Column, Expression, atau Query | Semua |
| Format dan Header | Sama seperti Column pada Table | Input |
| Default Value | Statis atau Expression, misalnya `TODAY()` | Input |
| Pilihan | Query opsional untuk menyaring isi dropdown | Input bertipe Row dan EnumData |
| Wajib | Widget yang memakainya menunggu sampai terisi | Input |
| Tampilan | Tampil, Hanya baca, atau Sembunyikan | Semua |

- Nama `edit`, `search`, `page`, dan nama berawalan `_` ditolak karena dipakai sistem.
- Urutan diubah dengan menyeret.
- Panel menampilkan "Dipakai oleh: 3 widget, 1 parameter". Menghapus Parameter yang masih dipakai meminta konfirmasi dengan daftar tersebut.

### CNV-3: Nilai dari tautan

`…/testing/canvas/14?pesanan=5&status=Diproses&dari=2026-12-01`

| Tipe | Ditulis sebagai | Contoh |
| --- | --- | --- |
| String, Number | Nilainya | `kota=Cilegon` |
| Boolean | `true` atau `false` | `aktif=true` |
| Date, DateTime | ISO 8601 | `dari=2026-12-01` |
| EnumData | Name | `status=Diproses` |
| Row | ID yang terlihat di Table | `pesanan=5` |
| Array | Diulang | `status=Menunggu&status=Diproses` |
| Rentang tanggal | Dua Parameter | `dari=…&sampai=…` |

**Urutan nilai:** tautan, lalu Default Value, lalu kosong. Mengubah isian memperbarui tautan tanpa memuat ulang halaman, dan tombol Kembali di browser mengembalikan nilai sebelumnya.

| Keadaan | Yang tampil |
| --- | --- |
| Nilai tidak sesuai tipe (`dari=kemarin`) | Isian merah dengan pesan "Tanggal tidak dikenali: kemarin". Nilai dianggap kosong, **tidak** diam-diam diganti Default Value. |
| Row tidak ditemukan atau tidak boleh diakses | Satu pesan yang sama untuk keduanya: "Pesanan 5 tidak ditemukan", supaya keberadaan data tidak bocor. |
| Name tidak dikenal | Diabaikan. |
| Mengisi Parameter turunan lewat tautan | Diabaikan. |

### CNV-4: Memuat data

1. Frontend mengirim nilai Input bersama `canvas/detail`, sehingga data awal widget sudah benar pada permintaan pertama.
2. Server memeriksa tipe, Header, dan hak akses setiap nilai.
3. Server menghitung Parameter turunan sesuai urutan ketergantungannya.
4. Server menjalankan Query widget dengan nilai tersebut.

- Saat satu Parameter berubah, hanya widget dan Parameter yang bergantung padanya yang dimuat ulang. Daftar ketergantungan dibuat saat menyimpan Canvas.
- Permintaan lama dibatalkan bila nilai berubah lagi sebelum selesai, supaya hasil lama tidak menimpa hasil baru.
- Isian teks menunggu pengguna berhenti mengetik sekitar 400 milidetik.
- Widget yang menunggu Parameter wajib menampilkan "Pilih Pesanan untuk menampilkan data", bukan tabel kosong.

### CNV-5: Parameter turunan

Contoh lengkap untuk Ringkasan Pesanan:

| Name | Sumber | Isi | Tampilan |
| --- | --- | --- | --- |
| `pesanan` | Input | Row, Header Table Pesanan, wajib | Tampil |
| `status` | Column | `pesanan` ➜ Status | Hanya baca |
| `jumlah_item` | Query | Item Pesanan, `count` ID, Filter Pesanan `==` `pesanan` | Sembunyikan |
| `terlambat` | Expression | `pesanan.Diambil empty AND TODAY() > pesanan.Dijanjikan` | Sembunyikan |

- **Pilihan yang bergantung.** Parameter `kota` memakai Pilihan berupa Query Table Kota dengan Filter Provinsi `==` `provinsi`. Saat `provinsi` berubah dan `kota` yang terpilih tidak lagi termasuk, `kota` dikosongkan.
- **Tipe mengikuti sumbernya.** Parameter dari Column Status otomatis bertipe EnumData dengan Enum yang sama, sehingga dapat langsung dibandingkan dan dipakai di Filter.
- Rujukan berputar ditolak saat menyimpan dengan menyebut urutannya.
- Bila Parameter sumber kosong, turunannya juga kosong dan Query-nya tidak dijalankan.

### CNV-6: Membuka Canvas dari tempat lain

Ini yang membuat fitur terasa menyatu bagi pengguna sehari-hari.

- Canvas yang memiliki Parameter Input bertipe Row dengan Header Table Pesanan otomatis muncul di menu klik kanan Row Pesanan: **Buka di ➜ Ringkasan Pesanan**. Berlaku di Table, Table View, Kanban, Gallery, dan Timeline.
- Pembuat Canvas dapat mematikan kemunculan ini di pengaturan Parameter.
- [[Docs/Modul Interface/Canvas/Widget/Basic/Button|Widget Button]] dan klik Row pada widget Table dapat membuka Canvas lain dengan nilai Parameter tertentu. Lihat [[Improvement/05 - Widget Canvas Dinamis#WGT-4: Klik pada widget]].

### CNV-7: Parameter pada Canvas yang dipublikasikan

Saat ini Canvas publik hanya menampilkan apa yang dipilih pembuatnya. Dengan Parameter, **siapa pun dapat mengganti isi tautan**. Mengubah `?pesanan=5` menjadi `?pesanan=6` akan menampilkan pesanan orang lain. Aturan berikut wajib ada sejak Parameter pertama kali dapat dipublikasikan.

| Aturan | Rincian |
| --- | --- |
| Terkunci secara bawaan | Di dialog Publish, setiap Parameter dipilih: **Terkunci** (memakai Default Value), **Dari tautan** (terbaca, tidak dapat diganti di layar), atau **Bebas diubah**. Bawaannya Terkunci. |
| Row memakai token acak | Tautan publik berbentuk `?pesanan=k7Qm…`, bukan nomor urut. Token dibuat per Row dan per Canvas, dan dapat dicabut. Nomor biasa ditolak. |
| Kosong berarti tanpa hasil | Filter dengan Parameter kosong tidak boleh dilewati, walaupun pilihan "Abaikan kondisi" aktif di Canvas internal. |
| Pilihan ikut terbuka | "Bebas diubah" pada Parameter Row atau EnumData memperlihatkan daftarnya ke publik. Tampilkan peringatan sebelum disimpan. |
| Widget tersembunyi tidak dikirim | Lihat [[Improvement/05 - Widget Canvas Dinamis#WGT-1: Visible]]. |
| Batas permintaan | Batasi jumlah percobaan token per pengunjung. |

Pembuat Canvas menyalin tautan publik per Row lewat **Buka di ➜ Salin tautan publik**.

## Bentuk Data

Disimpan sebagai field baru `parameter` pada Canvas, dikirim lewat `canvas/data/update` bersama `layout` dan `widget`.

```json
"parameter": [
  { "id": "prm_8f2c", "name": "pesanan", "label": "Pesanan", "source": "input",
    "type": { "type": "r", "format": "plain" }, "header": { "type": "t", "id": 66 },
    "default": null, "options": null, "required": true,
    "display": "show", "open_from_row": true, "public": "locked" },
  { "id": "prm_c410", "name": "status", "label": "Status", "source": "column",
    "from": "prm_8f2c", "path": [311], "display": "readonly" },
  { "id": "prm_b71a", "name": "jumlah_item", "label": "Jumlah item", "source": "query",
    "query": { "type": "t", "value_id": 69, "query": {
      "aggr": [{ "op": "count", "field": "ID" }],
      "filter": [{ "op": "&&", "field": 330, "exp": "==", "type": "~", "on_empty": "none",
        "value": { "type": "~", "format": "plain",
          "body": { "et": "val", "src": "param", "id": "prm_8f2c" } } }] } },
    "display": "hidden" }
]
```

Nilai dari frontend dikirim terpisah dari `search` dan `page`, misalnya `{"param": {"prm_8f2c": "5"}}`. Server menolak kunci yang bukan Parameter bersumber Input.

## Kriteria Selesai

- [ ] Membuka tautan `?pesanan=5` dan `?pesanan=6` menampilkan data yang berbeda tanpa kedipan data lama.
- [ ] Mengganti pesanan di header mengubah semua widget terkait dan tautannya. Tombol Kembali mengembalikannya.
- [ ] Widget yang tidak memakai Parameter tersebut tidak dimuat ulang.
- [ ] Mengganti Name Parameter tidak merusak widget. Tautan lama memakai nama lama tidak lagi terbaca, dan ini diperingatkan saat mengganti nama.
- [ ] Pengguna tanpa Data Access ke Table Pesanan tidak dapat melihat datanya lewat Parameter, pilihan dropdown, atau Parameter turunan.
- [ ] Pada Canvas publik, nomor urut Row ditolak, dan Parameter kosong tidak pernah menampilkan seluruh data.
- [ ] Canvas tanpa Parameter tampil dan berperilaku persis seperti sebelumnya.
- [ ] Halaman diperbarui: [[Docs/Modul Interface/Canvas/Binding]] (nama halaman mengikuti keputusan D1), [[Docs/Modul Interface/Canvas/Antarmuka]], [[Docs/Modul Interface/Canvas/Mempublikasi]], dan [[Docs/Modul Interface/Canvas/Hak Akses]].

## Di Luar Cakupan

- Menyimpan nilai Parameter per pengguna.
- Beberapa Row sekaligus untuk perbandingan. Struktur Array sudah memungkinkan, tetapi tampilannya perlu rancangan sendiri.
