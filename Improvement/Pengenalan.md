---
    title: "Improvement Phoenix"
    description: Kumpulan spesifikasi improvement untuk dikerjakan oleh Phoenix Improver
    pageDecoration:
      icon: info
      tree:
        priority: 100
    tags:
      - improvement
---
# Improvement Phoenix

Folder ini berisi spesifikasi improvement untuk **Phoenix Improver**. Isinya catatan internal, bukan dokumentasi pengguna. Halaman di `Docs/` baru diperbarui setelah fiturnya ada.

## Tujuan

Satu [[Docs/Modul Interface/Canvas/Apa itu Canvas|Canvas]] dapat menampilkan **satu Row tertentu** (halaman ringkasan pesanan, pelanggan, atau siswa) tanpa membuat Canvas baru untuk setiap Row. Contohnya, Anda membuka tautan `…/canvas/14?pesanan=5`, lalu seluruh widget menampilkan pesanan nomor 5.

Untuk sampai ke sana, tiga hal harus bisa dirangkai: nilai dinamis (Expression), data yang disaring dengan nilai itu (Query), dan tempat nilai itu dimasukkan (Parameter Canvas atau Alias Form).

## Daftar Spesifikasi

| No | Spesifikasi | Hasil bagi pengguna | Bergantung pada |
| --- | --- | --- | --- |
| 1 | [[Improvement/01 - Expression]] | Satu bahasa rumus untuk Table, Form, Query, dan Canvas, termasuk perbandingan dan logika. | - |
| 2 | [[Improvement/02 - Query]] | Kondisi bertingkat, urutan, dan batas jumlah data. | Nilai dinamis butuh nomor 1 |
| 3 | [[Improvement/03 - Alias dan State Form]] | Elemen tampil atau wajib diisi sesuai isian lain. | 1 |
| 4 | [[Improvement/04 - Parameter Canvas]] | Satu Canvas untuk banyak Row, lewat tautan atau isian di header. | 1 dan 2 |
| 5 | [[Improvement/05 - Widget Canvas Dinamis]] | Widget muncul atau hilang sesuai kondisi, dan isinya mengikuti parameter. | 1, 2, dan 4 |
| 6 | [[Improvement/06 - Kesenjangan dan Perbaikan]] | Yang sudah didokumentasikan benar-benar ada di aplikasi, dan bug yang ditemukan hilang. | - |

```mermaid
flowchart LR
  EXP["1. Expression"] -->|&nbsp;nilai dinamis&nbsp;| QRY["2. Query"]
  EXP -->|&nbsp;kondisi&nbsp;| FRM["3. State Form"]
  EXP -->|&nbsp;parameter turunan&nbsp;| CNV["4. Parameter Canvas"]
  QRY -->|&nbsp;pilihan dan turunan&nbsp;| CNV
  CNV -->|&nbsp;nilai parameter&nbsp;| WGT["5. Widget Dinamis"]
  EXP -->|&nbsp;Visible&nbsp;| WGT
```

## Urutan Pengerjaan

Setiap tahap dapat dirilis sendiri dan sudah berguna tanpa menunggu tahap berikutnya.

| Tahap | Isi | Alasan |
| --- | --- | --- |
| 0 | FIX-1 sampai FIX-6 di [[Improvement/06 - Kesenjangan dan Perbaikan]] | Kecil, dan sebagian menghalangi tahap berikutnya. |
| 1 | EXP-1 sampai EXP-4 | Fondasi. Tanpa ini, tahap 3 sampai 5 harus membuat evaluator sendiri-sendiri. |
| 2 | QRY-1 (Order), QRY-2 (kondisi bertingkat), QRY-3 (Limit) | Tidak bergantung pada tahap 1, jadi dapat dikerjakan paralel. |
| 3 | FRM-1 sampai FRM-4 | Pemakai pertama Expression. Cakupannya kecil, cocok untuk menguji fondasi. |
| 4 | CNV-1 sampai CNV-4, QRY-4 | Parameter dari tautan dan header, dipakai di Filter. |
| 5 | CNV-5, WGT-1 sampai WGT-3 | Parameter turunan, Visible, dan teks dinamis. |
| 6 | CNV-6 dan CNV-7, QRY-5 | Membuka Canvas dari Row, publikasi aman, dan Query lanjutan. |

## Prinsip Bersama

Prinsip ini berlaku di semua spesifikasi. Bila ada bagian yang bertentangan, prinsip ini yang dipakai.

1. **Rujuk dengan kunci, tampilkan dengan nama.** Alias, Parameter, dan Column disimpan sebagai kunci tetap (id atau uuid). Mengganti nama tidak boleh memutus rumus atau Query.
2. **Satu komponen untuk nilai statis dan dinamis.** Ikon saklar yang sama dipakai di State Form, Visible widget, dan nilai Filter. Pengguna cukup belajar sekali.
3. **Server yang menentukan data.** Frontend boleh menghitung untuk tampilan, tetapi Filter, Required, dan hak akses selalu dihitung ulang di server. Frontend hanya mengirim nilai parameter, tidak pernah mengirim isi Query.
4. **Kosong tidak boleh berarti "tampilkan semua" di tautan publik.** Lihat [[Improvement/04 - Parameter Canvas#CNV-7: Parameter pada Canvas yang dipublikasikan]].
5. **Data lama tetap jalan.** Query, Form, dan Canvas yang sudah tersimpan tidak perlu dimigrasi manual. Field baru bersifat opsional dan punya nilai bawaan yang sama dengan perilaku sekarang.
6. **Pesan yang bisa ditindaklanjuti.** Pesan error menyebut bagian yang salah dan cara memperbaikinya, bukan hanya "An error occurred".

## Cara Membaca Spesifikasi

Setiap spesifikasi memuat kondisi saat ini, rancangan, bentuk data, kasus khusus, dan **kriteria selesai**. Pekerjaan dianggap selesai bila semua kriteria terpenuhi dan halaman `Docs/` yang disebut sudah diperbarui.

>**note** Dasar temuan
> Bagian "Kondisi saat ini" diperiksa pada Phoenix v0.15 di project Testing, 24 Desember 2026, dari antarmuka dan kode frontend yang sudah dikompilasi. Kode backend tidak diperiksa. Nama seperti `app-modal-query` adalah *selector* komponen, jadi dapat dicari langsung di kode sumber.

## Keputusan yang Dibutuhkan

**Sudah diputuskan:**

| Kode | Keputusan |
| --- | --- |
| D1 | Istilahnya **Parameter** untuk nilai yang disiapkan pada Canvas. **Binding** dipakai saat mengikat Parameter ke Query pada widget, dan pada Form saat mengikat Elemen ke Table atau Column. Pakai istilah ini di antarmuka, kode, dan dokumentasi. |

**Masih terbuka.** Rekomendasi sudah dipakai di dalam spesifikasi. Ubah di sini bila pemilik produk memutuskan lain.

| Kode | Pertanyaan | Rekomendasi |
| --- | --- | --- |
| D2 | Nilai Row di tautan internal: ID yang terlihat di Table atau id internal? | **ID yang terlihat**, karena mudah dibaca dan ditulis pengguna. |
| D3 | Bolehkah Canvas publik menerima Row dari tautan? | **Boleh, tetapi hanya dengan token acak per Row**, bukan ID berurutan. |
| D4 | Apakah `SUM` dan `AVG` mengabaikan nilai kosong seperti Excel? | **Ya.** Saat ini satu nilai kosong membuat seluruh hasil kosong. |
| D5 | Apakah nama fungsi mengikuti Excel (`AVERAGE`, `POWER`)? | **Terima keduanya.** `AVG` dan `POW` tetap berlaku untuk data lama. |
| D6 | Apakah perbandingan teks di Expression membedakan huruf besar dan kecil? | **Ya**, sama dengan operator Like, supaya Query dan Expression memberi hasil yang sama. Excel tidak membedakannya. |
