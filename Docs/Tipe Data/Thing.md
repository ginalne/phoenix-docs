---
    status: release
    title: "Thing"
    description: Tipe data untuk menautkan perangkat IoT ke sel, membaca nilai terbarunya, dan melihat riwayatnya
    pageDecoration:
      tree:
        priority: 0
---
# Thing

Thing adalah [[Docs/Tipe Data/Pengenalan|Tipe Data]] yang menautkan satu perangkat, misalnya lampu atau sensor, ke sebuah sel. Sel tersebut menampilkan nama perangkat dan tanda statusnya. Saat dibuka, terlihat nilai terbaru dan riwayatnya.

Phoenix menjangkau perangkat lewat [[Docs/Modul Developer/Connection/Apa itu Connection|Connection]]. Buat Connection dan [[Docs/Modul Developer/Connection/Menambahkan Perangkat|tambahkan perangkat]] terlebih dahulu.

Thing dapat dipakai di [[Docs/Modul Data/Table/Apa itu Table|Table]], [[Docs/Modul Data/Enum/Apa itu Enum|Enum]], dan [[Docs/Modul Data/Variable/Apa itu Variable|Variable]]. Riwayat dan [[Docs/Modul Data/Table/Menghubungkan Column ke Perangkat|Column yang mengikuti perangkat]] hanya tersedia di Table.

## Menautkan Perangkat

![[Docs/Tipe Data/link-thing.png|Dialog Link a device setelah perangkat ditemukan]]

1. Buka Table yang memiliki [[Docs/Tipe Data/Column]] dengan Format [[^field|Thing]]. Bila belum ada, tambahkan lewat [[^button/edit|Edit]] (lihat [[Docs/Modul Data/Table/Mengubah]])
2. Klik sel pada Column tersebut
3. Pilih [[^field|Connection]]
4. Klik [[^button/empty|Find devices]], lalu pilih perangkat Anda. Anda juga dapat mengetik [[^field|Device ID]] secara langsung
5. Ganti [[^field|Name]] bila perlu, misalnya sesuai letaknya
6. Klik [[^button|Save]] pada dialog. [[Docs/Tipe Data/Row]]-nya tersimpan otomatis, atau klik [[^button/save|Save]] pada Row

>**success** Perangkat sudah tertaut
> Status berubah menjadi [[^field|Online]] setelah perangkat memberi tanda. Nilainya diperbarui sendiri selama halaman kerja Table terbuka, tanpa klik [[^button/refresh|Refresh]].

Satu perangkat dapat ditautkan ke beberapa sel. Namun, setiap sel memiliki riwayatnya sendiri, jadi sebaiknya pakai satu sel sebagai sumber.

## Membaca Nilai dan Riwayat

Klik sel Thing untuk membukanya.

![[Docs/Tipe Data/history-thing.png|Thing yang dibuka, dengan riwayat suhu selama setahun terakhir]]

| Bagian | Isi |
| --- | --- |
| Status | Lihat [[#Status Perangkat]]. |
| [[^field|Last heard]] | Waktu terakhir perangkat mengirim pesan. |
| Daftar nilai | Setiap properti perangkat dengan nilai terbarunya. Nilai tampak pudar bila perangkat tidak [[^field|Online]], karena mungkin sudah tidak sesuai. |
| [[^button/empty|History]] | Menampilkan grafik properti tersebut untuk [[^field|Hour]], [[^field|Day]], [[^field|Week]], [[^field|Month]], [[^field|Year]], atau seluruh riwayatnya ([[^field|All]]). |
| [[^field|Show as a list]] | Menampilkan riwayat sebagai daftar waktu dan nilai. |

Riwayat mencatat setiap perubahan nilai sejak perangkat ditautkan, dan disimpan tanpa batas waktu.

- **Angka.** Pada periode yang panjang, garis menunjukkan nilai rata-rata. Area yang lebih terang menunjukkan rentang dari nilai terendah sampai tertinggi.
- **Teks dan nyala atau mati.** Nilai ini tidak memiliki rata-rata, sehingga grafik menampilkan paling banyak 500 perubahan terakhir pada periode tersebut.

>**note** Pengelola server dapat membatasi riwayat
> Bila server Phoenix Anda diatur untuk menghapus riwayat lama, rincian setiap perubahan hilang setelah batas tersebut. Rata-rata, nilai terendah, dan nilai tertinggi setiap jam tetap tersimpan.

## Status Perangkat

![[Docs/Tipe Data/status-thing.png|Tanda status di samping nama perangkat pada Table]]

Di dalam sel, status tampil sebagai tanda kecil di samping nama perangkat. Arahkan kursor ke tanda tersebut untuk membaca artinya, atau ketuk tandanya di ponsel.

| Status | Tanda dan artinya | Yang dapat dilakukan |
| --- | --- | --- |
| [[^field|Online]] | Titik hijau. Perangkat terhubung. | Tidak ada. |
| [[^field|Offline]] | Lingkaran abu-abu. Perangkat mati atau kehilangan koneksi. Yang tampil adalah nilai terakhirnya. | Periksa daya dan jaringan perangkat. |
| [[^field|Waiting for the device]] | Lingkaran putus-putus. Perangkat sudah ditautkan, tetapi belum memberi tanda. | Pastikan perangkat menyala dan [[^field|Device ID]]-nya benar. |
| [[^field|No connection]] | Belah ketupat merah. Phoenix tidak terhubung ke broker, sehingga perangkat mungkin menyala atau mati. | Periksa [[Docs/Modul Developer/Connection/Antarmuka#Keadaan Koneksi|keadaan Connection]]. |
| [[^field|Not linked yet]] | Lingkaran putus-putus. Belum ada perangkat, atau Connection-nya sudah dihapus. | [[#Menautkan Perangkat]]. |

Teks tambahan di bawah status pada Thing yang dibuka berarti perangkat mengirim data yang ditolak, misalnya nilai di luar batas. Penjelasannya ada di [[Docs/Modul Developer/Connection/Standar Perangkat MQTT#Pesan Kesalahan|daftar pesan kesalahan]].

## Mengganti atau Mengosongkan Perangkat

- **Mengganti nama.** Buka Thing, ubah [[^field|Name]], lalu klik [[^button|Save]]. Riwayat tidak berubah.
- **Mengganti perangkat.** Pilih perangkat lain di sel yang sama. Riwayat dimulai dari awal, karena riwayat lama milik perangkat sebelumnya. Bila perangkat lama ditautkan lagi, riwayatnya kembali.
- **Menyalin.** Salinan Thing belum tertaut ke perangkat mana pun, sehingga dua sel tidak tertukar tanpa sengaja.

## Mengubah Perangkat dari Phoenix

Dialog Thing hanya untuk membaca. Untuk menyalakan lampu atau mengatur nilainya, buat Column [[^field|Two-way (changes the device)]]. Lihat [[Docs/Modul Data/Table/Menghubungkan Column ke Perangkat]].

## Menampilkan Perangkat dalam 3D

Perangkat dapat tampil sebagai benda 3D yang menyala, berputar, atau berubah warna sesuai keadaannya. Lihat [[Docs/Modul Interface/Space/Object/Menghubungkan ke Perangkat]].

## Batasan dan Catatan

- Menautkan perangkat memerlukan [[Docs/Modul Developer/Workspace/Data Access|Data Access]] [[^field|Update]] pada Table dan akses melihat Connection. Membaca nilai cukup dengan akses melihat Table.
- Thing tidak dapat ditautkan lewat [[Docs/Modul Interface/Form/Apa itu Form|Form]] publik.
- Pada komponen lain, misalnya [[Docs/Modul Interface/Table View/Apa itu Table View|Table View]], nilai terbaru tampil setelah [[^button/refresh|Refresh]].

## Format

>**note** Tipe data ini tidak memiliki format khusus.
