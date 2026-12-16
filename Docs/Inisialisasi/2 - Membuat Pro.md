---
    status: draft
    title: "Membuat Pro"
    description: "Cara membuat Pro di Ginalne sebagai wadah kerja yang nanti Anda buka di Phoenix."
    pageDecoration:
      icon: x
      tree:
        priority: 9
    tags:
      draft
---
# Membuat Pro

>**note** [[Docs/Dasar/Apa itu Pro|Pro]] dibuat di Ginalne, bukan di Phoenix. Setelah terhubung, Pro menjadi wadah seluruh pekerjaan Anda di Phoenix.

Halaman ini memandu Anda membuat satu Pro sampai siap dihubungkan ke Phoenix. Jika sudah memiliki Pro, lanjutkan ke [[Docs/Inisialisasi/3 - Membeli Langganan Phoenix|Membeli Langganan Phoenix]].

## Yang Perlu Disiapkan

- [[Docs/Inisialisasi/1 - Membuat Akun Ginalne|Akun Ginalne]] dengan email yang sudah dikonfirmasi.
- Nomor telepon yang dapat menerima SMS.
- Logo dalam format PNG.
- Nama dan penjelasan singkat tentang usaha, tim, atau proyek Anda.

## Langkah 1: Memverifikasi Nomor Telepon

Ginalne hanya mengizinkan akun dengan nomor telepon terverifikasi untuk membuat Pro.

![[Docs/Inisialisasi/verifikasi-nomor-telepon.png|Formulir verifikasi nomor telepon]]

1. Buka menu akun (ikon titik tiga di samping nama Anda) ➜ [[^field|Account]] ➜ [[^field|Phone]].
2. Pilih [[^field|Country/State]], lalu isi [[^field|Phone Number]].
3. Klik [[^button|Send code]].
4. Isi kode dari SMS di [[^field|Code]], lalu klik [[^button|Verify]].

>**warning** Verifikasi telepon sebelum mengisi formulir
> Formulir Pro tetap dapat diisi tanpa nomor telepon, tetapi pembuatannya ditolak di langkah terakhir.

## Langkah 2: Membuka Formulir Pro

1. Buka menu akun ➜ [[^field|Developer]].
2. Klik [[^button|Continue]] pada halaman [[^field|Welcome Developer!]]
3. Pada langkah Label, klik [[^button|Skip]] jika Anda bekerja sendiri.

Label menaungi beberapa Pro milik satu lembaga atau tim. Phoenix tidak membutuhkannya, jadi Anda boleh melewatinya.

## Langkah 3: Mengisi Data Pro

![[Docs/Inisialisasi/formulir-membuat-pro.png|Formulir data Pro yang sudah terisi]]

1. Klik [[^field|Type]], lalu pilih salah satu jenis dari daftarnya.
2. Isi [[^field|Name]]. [[^field|Tag]] terisi otomatis dan dapat Anda ubah.
3. Unggah [[^field|Logo]].
4. Isi [[^field|Sub Name]] dan [[^field|Description]].
5. Pilih `Draft` pada [[^field|Status]].
6. Klik [[^button|Next]].

| Isian | Aturan |
| --- | --- |
| [[^field|Type]] | Pilih dari daftar. Pilihan [[^field|Status]] baru muncul setelah isian ini dipilih. |
| [[^field|Name]] | Paling banyak 32 karakter. |
| [[^field|Tag]] | 6 sampai 16 karakter: huruf kecil, angka, garis bawah, dan tanda hubung. Belum dipakai Pro lain. |
| [[^field|Logo]] | Gambar PNG. |
| [[^field|Sub Name]] | Wajib diisi, paling banyak 64 karakter. |
| [[^field|Description]] | Paling banyak 255 karakter. |

>**warning** Pilih Tag dengan teliti
> Tag menjadi bagian alamat Pro Anda, misalnya `phoenix.ginalne.com/kopi-nusantara`. Pakai tag yang singkat dan mudah dikenali.

>**note** Draft sudah cukup untuk Phoenix
> Pro berstatus `Draft` tidak tampil untuk umum di Ginalne, tetapi tetap dapat dipakai di Phoenix. Pilih status lain hanya jika Anda ingin memperkenalkan Pro tersebut kepada pengguna Ginalne.

## Langkah 4: Melewati Pengaturan Opsional

Tiga langkah berikutnya boleh dikosongkan. Klik [[^button|Next]] sampai halaman [[^field|Summary]] tampil.

| Langkah | Isi |
| --- | --- |
| [[^field|Set up Platform]] | Perangkat tempat karya Anda digunakan. |
| [[^field|Set up Genre]] | Kelompok yang memudahkan orang menemukan Pro Anda di Ginalne. |
| [[^field|Invite or Share]] | Mengundang orang untuk mengelola atau berlangganan Pro Anda di Ginalne. |

>**note** Undangan di sini tidak membuka akses Phoenix
> Orang yang boleh masuk ke Pro Anda di Phoenix ditentukan saat [[Docs/Inisialisasi/4 - Menghubungkan Pro|menghubungkan Pro]].

## Langkah 5: Memeriksa dan Membuat

![[Docs/Inisialisasi/ringkasan-membuat-pro.png|Ringkasan Pro sebelum dibuat]]

1. Periksa ringkasannya. Klik [[^button|Back]] jika ada yang perlu diperbaiki.
2. Baca lalu centang persetujuan di [[^field|Required Agreement]].
3. Klik [[^button|Create Pro]].

>**success** Pro berhasil dibuat
> Pro Anda tampil di [[^field|Pro List]] Ginalne. Pro ini belum tampil di Phoenix karena belum terhubung ke langganan.

## Langkah Selanjutnya

Lanjutkan ke [[Docs/Inisialisasi/3 - Membeli Langganan Phoenix|Membeli Langganan Phoenix]].

## FAQ : Pertanyaan yang Sering Diajukan

> **faq**
> **Mengapa pilihan [[^field|Status]] kosong?**
> [[^field|Type]] belum dipilih. Mengetik di kolomnya hanya mencari, jadi klik salah satu jenis pada daftar yang muncul.
> **Mengapa pembuatan Pro gagal di langkah terakhir?**
> Penyebab yang paling sering adalah nomor telepon yang belum terverifikasi atau [[^field|Sub Name]] yang kosong. Selesaikan [[#Langkah 1: Memverifikasi Nomor Telepon]] atau lengkapi isiannya, lalu coba lagi.
> **Apakah saya perlu membuat Pro baru untuk setiap pekerjaan?**
> Tidak. Satu Pro dapat memuat banyak [[Docs/Dasar/Apa itu Folder|Folder]] dan [[Docs/Dasar/Apa itu Komponen|Komponen]]. Buat Pro lain hanya jika data dan anggotanya memang harus terpisah.

<!--
  * [TODO] Halaman ini disusun dari Ginalne versi baru yang belum rilis. Cocokkan label dan gambarnya setelah rilis.
  * [TODO] Coba [[#Langkah 1: Memverifikasi Nomor Telepon]] dengan nomor asli. Alurnya sudah dicoba sampai selesai dengan nomor uji Firebase, tetapi pengiriman SMS ke nomor asli ditolak Google saat dicoba pada 17 Desember 2026 (Error code: 39).
  * [TODO] Konfirmasi apakah Tag dapat diubah setelah Pro dibuat. Jika tidak, sebutkan pada peringatan di [[#Langkah 3: Mengisi Data Pro]].
  * [TODO] Nama Kopi Nusantara, logo, nomor telepon, dan @budi-santoso pada gambar adalah contoh. Ganti bila Anda memiliki contoh baku.
-->
