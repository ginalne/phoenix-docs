---
    status: release
    title: "Antarmuka Connection"
    description: Penjelasan antarmuka di halaman kerja komponen Connection
    pageDecoration:
      tree:
        priority: 3
---
# Antarmuka Connection

Halaman kerja Connection terdiri dari bilah navigasi di bagian atas, keadaan koneksi, lalu daftar perangkat. Isinya diperbarui otomatis setiap 10 detik.

![[Docs/Modul Developer/Connection/preview-connection.png|Halaman kerja Connection dengan Phoenix hub dan dua perangkat]]

### Bilah navigasi Connection terdiri dari:

| Tombol | Fungsi |
| --- | --- |
| [[^button/edit|Edit]] | Mengubah atribut Connection. Lihat [[Docs/Modul Developer/Connection/Mengubah]]. |
| [[^button/event|Event]] | Menghubungkan Connection dengan Flow. Lihat [[Docs/Modul Developer/Connection/Mengotomasi]]. |
| [[^button/refresh|Refresh]] | Memuat ulang halaman kerja. |

>**note** Tampilan di ponsel
> [[^button/edit|Edit]] dan [[^button/event|Event]] berada di menu titik tiga pada pojok kanan atas.

### Keadaan Koneksi

| Yang tampil | Arti | Yang perlu dilakukan |
| --- | --- | --- |
| [[^field|Connected]] | Phoenix terhubung ke broker dan menerima nilai perangkat. | Tidak ada. |
| [[^field|Not connected]] | Phoenix gagal terhubung. Alasannya tampil di bawahnya. | Periksa alamat dan akun broker. Phoenix terus mencoba sendiri. |
| [[^field|Not tried yet]] | Connection baru dibuat atau baru diubah. | Tunggu sebentar. |
| [[^field|Nobody is listening]] | Layanan pendengar di server Phoenix tidak berjalan, sehingga tidak ada nilai yang diterima. | Hubungi pengelola server Phoenix. |

[[^button/empty|Test connection]] mencoba terhubung saat itu juga dan menampilkan hasilnya.

### Daftar Perangkat

| Bagian | Isi |
| --- | --- |
| [[^field|Devices]] | Hanya pada [[^field|Phoenix hub]]. Perangkat yang boleh masuk, beserta tombol [[^button/empty|New password]] dan [[^button/empty|Remove]]. Lihat [[Docs/Modul Developer/Connection/Menambahkan Perangkat#Phoenix Hub|Phoenix Hub]]. |
| [[^field|Linked devices]] | Perangkat yang sudah ditautkan ke sel [[Docs/Tipe Data/Thing]]: nama, Device ID, model, waktu terakhir terdengar, dan [[Docs/Tipe Data/Thing#Status Perangkat|statusnya]]. Bila perangkat mengirim data yang salah, alasannya juga tampil di sini. |
| [[^field|Devices on this broker]] | Hanya pada [[^field|My own MQTT broker]]. Berisi [[^button/empty|Find devices]] untuk mencari perangkat yang sedang aktif. |
