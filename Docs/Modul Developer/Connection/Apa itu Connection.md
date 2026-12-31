---
    status: release
    title: Apa itu Connection?
    description: Connection adalah komponen yang menghubungkan Phoenix dengan perangkat IoT, sekaligus menyimpan alamat dan akunnya di satu tempat.
    pageDecoration:
      tree:
        priority: 10
      icon: '<svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" fill="#aaa" viewBox="0 0 16 16">
    <path d="M6 0a.5.5 0 0 1 .5.5V3h3V.5a.5.5 0 0 1 1 0V3h1a.5.5 0 0 1 .5.5v3A3.5 3.5 0 0 1 8.5 10v5.5a.5.5 0 0 1-1 0V10A3.5 3.5 0 0 1 4 6.5v-3a.5.5 0 0 1 .5-.5h1V.5A.5.5 0 0 1 6 0M5 4v2.5A2.5 2.5 0 0 0 7.5 9h1A2.5 2.5 0 0 0 11 6.5V4z"/>
  </svg>'
---
# Apa itu Connection?

>**note** Connection merupakan salah satu komponen dalam modul [[Docs/Modul Developer/Pengenalan|Developer]] di Phoenix, tersedia mulai v0.17.

Connection adalah komponen yang dapat digunakan untuk menghubungkan Phoenix dengan perangkat IoT, misalnya lampu, sensor suhu, atau stopkontak pintar. Connection menyimpan **cara** Phoenix menjangkau perangkat, yaitu alamat dan akunnya. Perangkatnya sendiri tampil di sel bertipe [[Docs/Tipe Data/Thing]].

Dengan pemisahan ini, alamat dan akun cukup diisi satu kali. Anggota tim yang bekerja dengan data dapat memakai perangkat di [[Docs/Modul Data/Table/Apa itu Table|Table]] tanpa mengetahui kata sandinya.

## Mengapa Menggunakan Connection?

- **Perangkat berada di samping data Anda.** Suhu ruangan, status lampu, dan data aset tersimpan di Table yang sama.
- **Tanpa server tambahan.** Dengan [[^field|Phoenix hub]], Anda cukup menambahkan perangkat dan menyalin akunnya.
- **Rahasia tetap tersimpan aman.** Kata sandi broker disimpan terenkripsi dan tidak dapat dibaca kembali oleh siapa pun.
- **Gangguan langsung terlihat.** Halaman kerja menampilkan apakah koneksi terhubung dan kapan setiap perangkat terakhir terdengar.
- **Siap diotomasi.** Perangkat yang mati atau nilai yang berubah dapat memulai [[Docs/Modul Logic/Flow/Apa itu Flow|Flow]].

## Mulai dalam 5 Langkah

1. [[Docs/Modul Developer/Connection/Membuat Baru|Buat Connection]].
2. [[Docs/Modul Developer/Connection/Menambahkan Perangkat|Tambahkan perangkat]] dan isikan akunnya ke perangkat.
3. Buat Column bertipe [[Docs/Tipe Data/Thing]] di Table, lalu [[Docs/Tipe Data/Thing#Menautkan Perangkat|tautkan perangkat]] di salah satu sel.
4. [[Docs/Modul Data/Table/Menghubungkan Column ke Perangkat|Hubungkan Column lain]] agar nilai perangkat, misalnya suhu, tampil di Row yang sama.
5. [[Docs/Modul Developer/Connection/Mengotomasi|Hubungkan Event]] bila Anda ingin Flow berjalan saat perangkat berubah.

## Konsep Utama

| Istilah | Penjelasan |
| --- | --- |
| [[Docs/Tipe Data/Thing]] | Tipe data untuk satu perangkat di dalam sel. |
| Broker | Server yang meneruskan pesan antara perangkat dan Phoenix lewat MQTT, protokol yang umum dipakai perangkat IoT. |
| [[Docs/Modul Developer/Connection/Menambahkan Perangkat#Phoenix Hub|Phoenix hub]] | Broker siap pakai dari Phoenix. Setiap perangkat memiliki akun sendiri. |
| [[Docs/Modul Developer/Connection/Menambahkan Perangkat#Broker Milik Anda|Broker milik Anda]] | Broker yang sudah Anda jalankan atau sewa sendiri. |
| Device ID | Penanda unik sebuah perangkat, misalnya `lampu-1`. |
| Properti | Nilai yang dilaporkan perangkat, misalnya `temperature` atau `power`. |
| [[Docs/Modul Data/Table/Menghubungkan Column ke Perangkat|Column yang mengikuti perangkat]] | Column biasa yang isinya diambil dari properti perangkat di Row yang sama. |

## Cara Kerja

```mermaid
flowchart LR
    P["Perangkat"] <-->|"&nbsp;MQTT&nbsp;"| B["Broker<br/>Phoenix hub atau milik Anda"]
    B <-->|"&nbsp;Dijangkau lewat&nbsp;"| C["Connection"]
    C -->|"&nbsp;Nilai terbaru&nbsp;"| T["Thing<br/>di sel Table"]
    T -->|"&nbsp;Properti&nbsp;"| K["Column lain<br/>di Row yang sama"]
    K -.->|"&nbsp;Permintaan perubahan&nbsp;"| C
    C -.->|"&nbsp;Event&nbsp;"| F["Flow"]
```

1. Perangkat mengirim nilainya ke broker.
2. Phoenix mendengarkan broker tersebut lewat Connection, lalu menyimpan nilai terbaru dan riwayatnya.
3. Nilai tampil pada sel Thing dan pada Column yang mengikutinya.
4. Bila perangkat mendukungnya, perubahan dari Phoenix dikirim balik lewat jalur yang sama.

Satu Connection dapat dipakai banyak perangkat di banyak Table.

## Mengelola Connection

1. [[Docs/Modul Developer/Connection/Membuat Baru]]
2. [[Docs/Modul Developer/Connection/Menambahkan Perangkat]]
3. [[Docs/Modul Developer/Connection/Mengubah]]
4. [[Docs/Modul Developer/Connection/Menghapus]]
5. [[Docs/Modul Developer/Connection/Mengotomasi]]

Bagian halaman kerja dijelaskan di [[Docs/Modul Developer/Connection/Antarmuka]].

## Hak Akses

Hak akses Connection diatur di [[Docs/Modul Developer/Workspace/Apa itu Workspace|Workspace]].

| Hak akses | Yang diizinkan |
| --- | --- |
| [[Docs/Modul Developer/Workspace/Component Access|Component Access]] [[^field|Visible]] | Membuka halaman kerja, memilih Connection saat menautkan perangkat, dan memakai [[^button/empty|Find devices]]. |
| [[Docs/Modul Developer/Workspace/Component Access|Component Access]] [[^field|Add]] pada folder | Membuat Connection baru di folder tersebut. |
| [[Docs/Modul Developer/Workspace/Component Access|Component Access]] [[^field|Update]] | Mengubah Connection, menguji koneksi, serta menambah dan menghapus perangkat atau membuat password baru. |
| [[Docs/Modul Developer/Workspace/Component Access|Component Access]] [[^field|Delete]] | Menghapus Connection. |
| [[Docs/Modul Developer/Workspace/Function Access|Function Access]] [[^field|Modify Event]] | Menghubungkan Event ke Flow. |

>**note** Melihat nilai perangkat tidak memerlukan akses ke Connection
> Anggota yang dapat membuka Table tetap melihat perangkat dan nilainya, walaupun Connection disembunyikan. Yang tampil dari Connection hanya namanya.

>**warning** Siapa yang dapat mengubah perangkat?
> Pada Column [[^field|Two-way (changes the device)]], anggota dengan [[Docs/Modul Developer/Workspace/Data Access|Data Access]] [[^field|Update]] pada Table dapat mengubah perangkat. Batasi hak akses itu bila Table memuat alat yang tidak boleh diubah semua orang.

## Praktik Terbaik

- **Mulai dengan [[^field|Phoenix hub]]** bila Anda belum memiliki broker.
- **Kelompokkan perangkat menurut lokasi atau tim**, misalnya satu Connection per gedung, agar hak akses dan Event mudah diatur.
- **Hubungkan Event [[^field|The connection is lost]]** ke Flow pemberitahuan, karena selama koneksi terputus nilai perangkat tidak diperbarui.
- **Sembunyikan Connection dari anggota yang hanya bekerja dengan data**, lewat [[^field|Visible]] [[^value/boolean/disallow]].

## Batasan dan Catatan

- Saat ini Connection hanya mendukung MQTT dengan format pada [[Docs/Modul Developer/Connection/Standar Perangkat MQTT]].
- Pilihan antara [[^field|Phoenix hub]] dan [[^field|My own MQTT broker]] tidak dapat diganti setelah Connection dibuat.
- Satu Connection dengan [[^field|Phoenix hub]] memuat paling banyak 200 perangkat.
- Connection tidak dapat diduplikasi dan belum dapat dipakai oleh AI agent.

## TL:DR

- Connection menyimpan cara Phoenix menjangkau perangkat, sedangkan [[Docs/Tipe Data/Thing]] adalah perangkatnya di dalam sel.
- Pilih [[^field|Phoenix hub]] agar tidak perlu memasang broker, atau [[^field|My own MQTT broker]] bila sudah memilikinya.
- Password perangkat hanya tampil satu kali, jadi salin saat itu juga.
- Perangkat, koneksi, dan nilai yang berubah dapat memulai Flow lewat [[^button/event|Event]].
