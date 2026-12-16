---
    status: draft
    title: "Menghubungkan Pro"
    description: "Cara memasang langganan Phoenix pada Pro dan menentukan siapa saja yang boleh membukanya."
    pageDecoration:
      icon: x
      tree:
        priority: 1
    tags:
      draft
---
# Menghubungkan Pro

>**note** Pro baru tampil di Phoenix setelah Item langganan dipasang pada Pro tersebut dan Anda terdaftar sebagai penggunanya.

Di halaman ini Anda memasang Item Phoenix pada [[Docs/Dasar/Apa itu Pro|Pro]], lalu memilih orang yang boleh membukanya. Seluruh langkahnya dilakukan di Ginalne.

## Yang Perlu Disiapkan

- [[Docs/Inisialisasi/2 - Membuat Pro|Pro]] yang akan dihubungkan.
- [[Docs/Inisialisasi/3 - Membeli Langganan Phoenix|Langganan Phoenix]] yang sudah selesai dipesan.

## Langkah 1: Membuka Item Phoenix

1. Buka menu akun ➜ [[^field|Inventory]] ➜ [[^field|All]].
2. Cari Item Phoenix yang bertanda [[^field|1 unused]].
3. Klik [[^button|Use]].

## Langkah 2: Memilih Pro dan Pengguna

![[Docs/Inisialisasi/menggunakan-item-phoenix.png|Memasang Phoenix Personal pada satu Pro dan satu pengguna]]

1. Klik [[^button|Add a Pro]], lalu cari dan pilih Pro Anda.
2. Klik [[^button|Add people]], lalu pilih akun Anda sendiri.
3. Pada Phoenix Enterprise, tambahkan juga rekan tim Anda dengan nama, username, atau email.
4. Klik [[^button|Use]].

>**warning** Tambahkan diri Anda sendiri
> Pemilik Pro tidak otomatis menjadi pengguna. Tanpa akun Anda di daftar ini, Pro tidak tampil di Phoenix.

>**warning** Masa aktif langsung berjalan
> Masa aktif Phoenix Enterprise dihitung sejak Anda menekan [[^button|Use]]. Phoenix Personal tidak memiliki batas waktu.

Batas pemakaian tampil di samping [[^field|Pros and people]]. Phoenix Personal memuat satu Pro dan satu orang.

## Langkah 3: Menunggu Sinkronisasi

![[Docs/Inisialisasi/item-phoenix-aktif.png|Item Phoenix yang sudah aktif dan tersinkron]]

Item berpindah ke tab [[^field|Active]] dengan tanda [[^field|Waiting to sync]] di samping nama Pro. Tunggu satu sampai dua menit, lalu muat ulang halaman sampai tanda itu hilang.

>**success** Pro sudah terhubung
> Phoenix telah menyiapkan Pro Anda beserta [[Docs/Modul Developer/Group/Apa itu Group|Group]] Administrator, [[Docs/Modul Developer/Workspace/Apa itu Workspace|Workspace]] Origin, dan komponen [[Docs/Modul Data/Variable/Apa itu Variable|Variable]].

## Mengubah Pro dan Pengguna

1. Buka [[^field|Inventory]] ➜ [[^field|Active]].
2. Klik [[^button|Update]] pada Item Phoenix.
3. Tambahkan atau hapus Pro dan pengguna.
4. Klik [[^button|Update]] untuk menyimpannya.

>**warning** Menghapus berarti memutus akses
> Orang yang dihapus tidak lagi dapat membuka Pro tersebut di Phoenix.

## Langkah Selanjutnya

Pro Anda siap dibuka. Lanjutkan ke [[Docs/Inisialisasi/5 - Mulai Membangun|Mulai Membangun]].

## FAQ : Pertanyaan yang Sering Diajukan

> **faq**
> **Mengapa Pro saya tidak muncul di Phoenix?**
> Periksa tab [[^field|Active]] di Inventory. Pastikan akun Anda tercantum di bawah nama Pro dan tanda [[^field|Waiting to sync]] sudah hilang, lalu muat ulang Phoenix.
> **Dapatkah saya mengundang orang yang belum memiliki akun Ginalne?**
> Ya, dengan mengetik alamat emailnya secara lengkap di [[^button|Add people]]. Aksesnya terbuka setelah ia membuat akun dan menerima undangan. Undangan ikut dihitung dalam batas pengguna.
> **Apa yang boleh dilakukan rekan tim setelah masuk?**
> Pengguna baru ditempatkan di [[Docs/Modul Developer/Group/Apa itu Group|Group]] Administrator yang memiliki akses penuh. Pindahkan ke Group lain bila aksesnya perlu dibatasi.

<!--
  * [TODO] Halaman ini disusun dari Ginalne versi baru yang belum rilis. Cocokkan label dan gambarnya setelah rilis.
  * [TODO] Yang sudah dicoba: satu Pro dengan satu pengguna pada Phoenix Personal. Coba juga Phoenix Enterprise dengan beberapa pengguna dan undangan lewat email.
  * [TODO] Konfirmasi apa yang terjadi pada isi Pro di Phoenix ketika Pro dihapus dari Item atau masa aktif Phoenix Enterprise habis, lalu tambahkan pada [[#Mengubah Pro dan Pengguna]].
-->
