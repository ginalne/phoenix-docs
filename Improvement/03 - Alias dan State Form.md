---
    title: "Improvement 03: Alias dan State Form"
    description: Merujuk isian Elemen lain lewat Alias pada Expression State dan Validators
    pageDecoration:
      tree:
        priority: 3
    tags:
      - improvement
---
# 03. Alias dan State Form

>**note** Ringkasan
> Pembuat Form dapat menulis `@` di Expression, memilih isian lain, lalu menentukan kapan sebuah Elemen tampil, aktif, atau wajib diisi. Alias dibuat otomatis bila belum ada.

## Kebutuhan

Contoh pada Form pendaftaran: isian **Nama Perusahaan** hanya tampil dan wajib diisi bila **Jenis Pelanggan** adalah Perusahaan.

| Elemen | State atau Validator | Expression |
| --- | --- | --- |
| Nama Perusahaan | Visible | `jenis_pelanggan == "Perusahaan"` |
| Nama Perusahaan | Required | `jenis_pelanggan == "Perusahaan"` |
| Catatan pesanan besar | Visible | `SUM(item.Jumlah) > 100` |
| Alamat Kirim | Readonly | `ambil_sendiri == TRUE` |

## Kondisi Saat Ini

[[Docs/Modul Interface/Form/Elemen/Binding]] sudah menjelaskan Alias dan As Title, sedangkan [[Docs/Modul Interface/Form/Elemen/State]] menjelaskan Expression. Di aplikasi v0.15:

| Temuan | Bukti |
| --- | --- |
| Alias dan As Title tidak ada di Properties Panel. | Dilihat langsung pada Elemen Basic. |
| Ikon saklar State tidak bereaksi. Fungsi `swapType` ada, tetapi tidak pernah dipanggil dari templat. | Dicoba langsung, dan kode `input-state`. |
| Seandainya terisi, Expression tidak ikut tersimpan. Hanya nilai Boolean yang dikirim ke Form. | Perubahan `expression` tidak diteruskan ke `onChange`. |
| Expression selalu dianggap `TRUE`. | `renderState` menghasilkan `true` setiap kali isian berubah. |
| Penyunting tidak memiliki daftar isian yang bisa dirujuk. | Lihat [[Improvement/01 - Expression#EXP-5: Penyunting]]. |

Tempat penyimpanannya sudah ada, yaitu `template.expression` yang dirujuk State lewat kuncinya.

## Rancangan

### FRM-1: Alias pada Elemen Input

- Baris **Alias** ditambahkan di bagian Binding pada Properties Panel semua Elemen input: Basic, Quiz, List, Table, serta List Column dan Table Column.
- Mengikuti dokumentasi, Alias bersifat opsional dan harus unik dalam satu Form.
- **Alias dibuat otomatis** saat isian pertama kali dirujuk. Pengguna tidak perlu kembali ke Elemen itu untuk mengisinya. Nama diambil dari Label: "Jenis Pelanggan" menjadi `jenis_pelanggan`. Bila sudah dipakai, ditambah angka: `jenis_pelanggan_2`.
- Bila Label kosong, nama diambil dari Column yang terikat, lalu dari jenis Elemen.
- Alias lama yang memuat spasi tetap berlaku karena rujukan disimpan dengan kunci Elemen, bukan namanya.
- As Title ditambahkan sesuai dokumentasi, dan hanya satu Elemen yang dapat bernilai Yes.

### FRM-2: Mention di Expression

- Mengetik `@` membuka daftar **semua** Elemen input di Form, termasuk yang belum memiliki Alias.
- Setiap baris menampilkan Label, Alias (bila ada), tipe data, dan halaman Form tempatnya berada.
- Mengetik nama tanpa `@` tetap memunculkan saran yang sama.
- Mengarahkan kursor ke *token* menyorot Elemen terkait di Form. Mengklik *token* memindahkan layar ke Elemen itu.
- Elemen yang sedang disunting tidak muncul di daftar untuk State miliknya sendiri, karena hasilnya berputar.

```
Required  [ fx ]  [Jenis Pelanggan] == |
                  ┌──────────────────────────────┐
                  │ EnumData dari Jenis Pelanggan │
                  │   Perorangan                  │
                  │   Perusahaan                  │
                  └──────────────────────────────┘
```

### FRM-3: Menjalankan State

- Ikon saklar memindahkan State antara nilai statis dan Expression. Nilai yang ditinggalkan tetap diingat selama panel terbuka, supaya salah klik tidak menghapus rumus.
- Expression dihitung ulang hanya ketika isian yang dirujuknya berubah.
- Hasil harus Boolean. Hasil lain ditolak penyunting dengan saran perbaikan.

| State | Kosong atau error dianggap | Alasan |
| --- | --- | --- |
| Visible | Tampil | Elemen yang hilang tanpa sebab lebih membingungkan. |
| Enable | Aktif | Sama seperti bawaan sekarang. |
| Readonly | Tidak | Pengisi tetap dapat melanjutkan. |
| Required | Tidak | Pengisi tidak terkunci oleh rumus yang salah. |

Error tetap dilaporkan ke pembuat Form lewat *binding checker*, bukan ke pengisi.

**Nilai isian yang dirujuk:**

| Keadaan Elemen yang dirujuk | Nilai yang dibaca |
| --- | --- |
| Tampil atau Visible-nya `FALSE` | Isian terakhir, karena Visible tidak memengaruhi penyimpanan |
| Enable-nya `FALSE` | Kosong, karena isiannya tidak disimpan |
| Berada di dalam Table atau List yang sama | Nilai pada Row yang sama |
| Berada di dalam Table atau List lain | Daftar nilai, sehingga harus diringkas: `SUM(item.Jumlah)`, `COUNT(item)` |

**Rujukan berputar.** Enable A bergantung pada B dan Enable B bergantung pada A tidak akan selesai dihitung. Tolak saat menyimpan dengan pesan yang menyebut urutannya: "Enable berputar: Nama ➜ Kota ➜ Nama".

### FRM-4: Pemeriksaan di server

- Server menghitung ulang Enable dan Required saat Form dikirim. Isian dari Elemen dengan Enable `FALSE` dibuang, dan isian Required yang kosong ditolak.
- Tanpa langkah ini, aturan wajib dapat dilewati dengan mengirim data langsung ke server.
- Elemen dengan Visible `FALSE` tidak pernah dianggap wajib, sama seperti perilaku sekarang.
- Pesan penolakan memuat kunci Elemen, sehingga Form dapat berpindah ke halaman dan isian yang salah.

### FRM-5: Lanjutan

1. **Default Value** berupa Expression, misalnya `TODAY()`.
2. **Isian hitungan.** Readonly dengan nilai `harga * jumlah` yang ikut disimpan.
3. **Mengisi awal dari tautan**, misalnya `?produk=12`, dengan Alias sebagai nama. Aturannya sama dengan [[Improvement/04 - Parameter Canvas]].

## Bentuk Data

```json
{
  "node": {
    "9c1e…": { "class": "input", "type": "basic",
      "alias": "jenis_pelanggan",
      "state": { "visible": true, "enable": true, "readonly": false },
      "validation": { "required": true } },
    "4a70…": { "class": "input", "type": "basic",
      "state": { "visible": "exp_1", "enable": true, "readonly": false },
      "validation": { "required": "exp_1" } }
  },
  "expression": {
    "exp_1": { "type": "~", "format": "plain", "body": {
      "et": "calc", "op": "==", "vs": [
        { "et": "val", "src": "element", "id": "9c1e…" },
        { "et": "const", "t": "f", "v": { "id": 512 } } ] } }
  }
}
```

Kunci Expression yang tidak lagi dirujuk dihapus saat menyimpan.

## Kasus Khusus

| Kasus | Perilaku |
| --- | --- |
| Elemen yang dirujuk dihapus | Dialog konfirmasi menyebut Elemen yang bergantung padanya. Bila tetap dihapus, *token* menjadi merah dan *binding checker* memberi peringatan. |
| Form atau halaman diduplikasi | Rujukan mengarah ke Elemen hasil duplikasi, bukan Elemen asal. |
| Elemen disalin ke halaman lain | Alias diberi angka agar tetap unik. |
| Format Type Elemen yang dirujuk diganti | Expression diperiksa ulang dan ditandai bila tipenya tidak cocok lagi. |
| Submission lama dibuka kembali | State dihitung dari isian yang tersimpan. |

## Kriteria Selesai

- [ ] Contoh Nama Perusahaan di atas dapat dibuat tanpa mengisi Alias secara manual.
- [ ] Mengganti Label atau Alias tidak mengubah hasil Expression.
- [ ] State tetap benar setelah Form disimpan, dimuat ulang, dan dibuka dari tautan publik.
- [ ] Mengirim data langsung ke server tanpa isian wajib ditolak dengan pesan yang menyebut isiannya.
- [ ] `SUM(item.Jumlah)` berubah saat Row ditambah, diubah, atau dihapus.
- [ ] Rujukan berputar ditolak dengan pesan yang jelas.
- [ ] Halaman diperbarui: [[Docs/Modul Interface/Form/Elemen/Binding]], [[Docs/Modul Interface/Form/Elemen/State]], dan [[Docs/Modul Interface/Form/Elemen/Validator]]. Contoh di halaman Validator masih merujuk Label, seharusnya Alias.
