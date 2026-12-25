---
    title: "Improvement 05: Widget Canvas Dinamis"
    description: Kondisi Visible, nilai Query, dan teks widget yang mengikuti Parameter Canvas
    pageDecoration:
      tree:
        priority: 5
    tags:
      - improvement
---
# 05. Widget Canvas Dinamis

>**note** Ringkasan
> Widget tampil sesuai kondisi, menyaring datanya memakai Parameter, dan menampilkan nilai Parameter di dalam teks. Ini yang membuat Parameter di header terasa manfaatnya.

## Kebutuhan

Melanjutkan contoh Ringkasan Pesanan dari [[Improvement/04 - Parameter Canvas#CNV-5: Parameter turunan]]:

| Widget | Pengaturan | Isi |
| --- | --- | --- |
| Text judul | Teks | `Pesanan {pesanan.Penerima}` |
| Text peringatan | Visible | `terlambat` |
| Table item | Filter | Pesanan `==` `pesanan` |
| Table item | Visible | `jumlah_item > 0` |
| Text "Belum ada item" | Visible | `jumlah_item == 0` |
| Chart riwayat | Filter | Penerima `==` `pesanan.Penerima` |

## Kondisi Saat Ini

- Widget tidak memiliki pengaturan Visible.
- Nilai Filter pada Query widget hanya statis.
- Widget Text dapat menyisipkan **satu** nilai lewat Data Panel (*Parse Column* atau *Parse Query* dengan `key` dan `by`). Bila butuh tiga nilai, dibutuhkan tiga widget.
- Widget yang tersedia di v0.15 adalah Text, Table, dan enam jenis Chart. Widget lain di dokumentasi belum ada, lihat [[Improvement/06 - Kesenjangan dan Perbaikan]].

## Rancangan

### WGT-1: Visible

- Header Toolbar setiap widget **dan Layout** mendapat tombol mata yang membuka State **Visible**, memakai komponen `input-state` yang sama dengan Form.
- Rujukan yang tersedia di Expression: semua Parameter Canvas dan fungsi.
- Menyembunyikan Layout menyembunyikan seluruh isinya.
- Widget yang tersembunyi tidak menyisakan ruang kosong. Widget di sebelahnya mengisi tempat itu sesuai aturan Layout.

| Keadaan | Perilaku |
| --- | --- |
| Hasil `FALSE` | Tidak ditampilkan dan **Query-nya tidak dijalankan** |
| Hasil kosong | Dianggap `FALSE` |
| Expression error | Tersembunyi di View Mode, tampil dengan tanda peringatan di Edit Mode |
| Parameter masih dimuat | Tempatnya dipertahankan dengan kerangka abu-abu, supaya tampilan tidak melompat |

Hasil kosong di sini berbeda dari Visible di Form, yang dianggap tampil. Di Form, isian yang hilang menghalangi pekerjaan pengisi. Di Canvas, widget yang datanya belum ada lebih baik tidak muncul.

**Di Edit Mode**, widget tersembunyi tetap tampil samar dengan label "Tersembunyi". Tanpa ini, pembuat Canvas tidak dapat memilih dan memperbaikinya. Tombol **Lihat sebagai pengguna** menampilkan hasil sebenarnya.

>**warning** Visible bukan hak akses
> Visible mengatur tampilan. Meskipun begitu, server tidak mengirim data widget yang tersembunyi, terutama pada Canvas publik. Untuk membatasi siapa yang boleh melihat data, tetap gunakan [[Docs/Modul Developer/Workspace/Data Access|Data Access]].

### WGT-2: Binding Parameter ke Query widget

Mengikat Parameter ke nilai di dalam Query disebut **Binding**, sesuai keputusan D1 di [[Improvement/Pengenalan#Keputusan yang Dibutuhkan]]. Penjelasan untuk pengguna ada di [[Docs/Modul Interface/Canvas/Binding]].

- Saklar statis atau Expression pada nilai Filter dijelaskan di [[Improvement/02 - Query#QRY-4: Nilai dinamis]].
- Cara tercepat: di dropdown nilai Filter, Parameter dengan tipe yang cocok tampil paling atas dengan tanda `@`. Memilihnya langsung mengubah nilai menjadi Expression, tanpa menekan saklar.
- Header Toolbar menampilkan tanda kecil bila widget bergantung pada Parameter. Mengarahkan kursor ke tanda itu menyorot Parameter di bilah atas.

**Panduan saat membuat widget baru.** Bila Canvas memiliki Parameter bertipe Row dan pengguna memilih Table yang memiliki Column menuju Table yang sama, tampilkan saran: "Tampilkan hanya Item milik Pesanan yang dipilih?" Satu klik menambahkan Filter-nya. Inilah langkah yang paling sering dibutuhkan dan paling sulit ditemukan sendiri.

### WGT-3: Nilai di dalam teks

- Mengetik `{` atau `@` pada widget Text membuka daftar Parameter. Pilihan tersisip sebagai *token*, misalnya `Pesanan {pesanan.Penerima}`.
- Satu teks dapat memuat banyak nilai.
- Isi *token* dapat berupa Expression: `{IF(terlambat, "Terlambat", "Sesuai jadwal")}`.
- Menu *token* berisi format tampilan (tanggal, angka, mata uang) dan teks pengganti bila kosong. Bawaannya `-`.
- Data Panel yang lama tetap berjalan. `parse_key` dan `parse_value` dibaca sebagai satu *token*.
- Judul Chart dan nama Canvas pada tab browser memakai aturan yang sama.

### WGT-4: Klik pada widget

Dikerjakan bersama [[Docs/Tipe Data/Action]] dan [[Docs/Modul Interface/Canvas/Widget/Basic/Button|Widget Button]].

| Aksi saat Row atau tombol diklik | Contoh |
| --- | --- |
| Mengisi Parameter | Klik bar "Diproses" pada Chart mengisi `status`, sehingga Table di sebelahnya ikut tersaring |
| Membuka Canvas dengan Parameter | Klik Row pada daftar pesanan membuka Ringkasan Pesanan |
| Membuka [[Docs/Modul Data/Table/Row Form]] | Klik Row untuk mengubah isinya |
| Memicu Flow | Tombol "Tandai Selesai" mengirim `pesanan` ke [[Docs/Modul Logic/Flow/Flow Block/Event/Pulser|Pulser]] |

## Bentuk Data

```json
"widget": {
  "071efbb7-…": {
    "type": "table",
    "state": { "visible": "exp_3" },
    "props": { "query": { "type": "q", "value": {
      "type": "t", "value_id": 69,
      "query": { "filter": [{ "op": "&&", "field": 330, "exp": "==", "type": "~",
        "value": { "type": "~", "format": "plain",
          "body": { "et": "val", "src": "param", "id": "prm_8f2c" } },
        "on_empty": "none" }] } } } },
    "style": { "search": true, "pagination": true }
  }
},
"expression": {
  "exp_3": { "type": "~", "format": "plain", "body": { "et": "calc", "op": ">", "vs": [
    { "et": "val", "src": "param", "id": "prm_b71a" },
    { "et": "const", "t": "d", "v": { "number": 0 } } ] } }
}
```

`state` dan `expression` memakai bentuk yang sama dengan Form, sehingga komponen dan kode pembacanya dapat dipakai bersama. Widget tanpa `state` selalu tampil.

## Kasus Khusus

| Kasus | Perilaku |
| --- | --- |
| Parameter yang dirujuk dihapus | Expression bertanda merah. Widget tersembunyi di View Mode dan diperingatkan di Edit Mode. |
| Semua widget tersembunyi | Tampil pesan "Tidak ada yang ditampilkan untuk nilai ini". |
| Widget dipindah ke Canvas lain atau diduplikasi | Rujukan dicocokkan lewat Name dan tipe. Yang tidak cocok ditandai merah. |
| Widget Table dengan `search` dan `page` | Harus terpisah per widget, lihat FIX-6. Mengganti Parameter mengembalikan halaman ke 1. |

## Kriteria Selesai

- [ ] Contoh Ringkasan Pesanan dapat dibuat utuh dari nol tanpa menulis kode, dalam waktu kurang dari 15 menit oleh orang yang belum pernah melihatnya.
- [ ] Widget tersembunyi tidak menghasilkan permintaan data. Periksa di tab Network.
- [ ] Respons Canvas publik tidak memuat data widget yang tersembunyi.
- [ ] Teks dengan tiga nilai berubah sekaligus saat Parameter berganti.
- [ ] Widget Text lama yang memakai Data Panel tampil sama seperti sebelumnya.
- [ ] Halaman diperbarui: [[Docs/Modul Interface/Canvas/Binding]], [[Docs/Modul Interface/Canvas/Widget/Mengonfigurasi]], [[Docs/Modul Interface/Canvas/Widget/Basic/Text]], dan [[Docs/Modul Interface/Canvas/Contoh Penggunaan]] dengan contoh Ringkasan Pesanan.
