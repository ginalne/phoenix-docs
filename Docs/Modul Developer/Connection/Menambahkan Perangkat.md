---
    status: release
    title: "Menambahkan Perangkat"
    description: Penjelasan cara menambahkan perangkat IoT ke Connection, membuat password baru, dan mencabut aksesnya
    pageDecoration:
      tree:
        priority: 7
---
# Menambahkan Perangkat

Cara menambahkan perangkat bergantung pada jenis [[Docs/Modul Developer/Connection/Apa itu Connection|Connection]]. Dengan [[#Phoenix Hub]], setiap perangkat didaftarkan lebih dahulu. Dengan [[#Broker Milik Anda]], perangkat ditemukan dari pesan yang dikirimnya.

## Phoenix Hub

### Mendaftarkan Perangkat

1. Buka halaman kerja Connection
2. Pada bagian [[^field|Devices]], isi ID perangkat, misalnya `lampu-1`
3. Klik [[^button/empty|Add device]]
4. Salin setiap nilai yang tampil ke pengaturan perangkat Anda dengan klik [[^button/empty|Copy]]
5. Klik [[^button/empty|I saved it]]

![[Docs/Modul Developer/Connection/device-login-connection.png|Akun yang tampil setelah perangkat ditambahkan, dilihat dari ponsel]]

| Yang tampil | Isikan ke perangkat sebagai |
| --- | --- |
| [[^field|Server]] dan [[^field|Port (TLS)]] | Alamat dan port broker. Perangkat harus mendukung TLS. |
| [[^field|Username]] dan [[^field|Password]] | Akun perangkat tersebut. |
| [[^field|Topics start with]] | Awal topic yang dipakai perangkat untuk mengirim nilai. |

ID terdiri dari 1 sampai 64 huruf, angka, `_`, atau `-`, tanpa spasi. Pakai ID yang mudah dikenali, karena ID tidak dapat diganti setelah dibuat.

>**warning** Password hanya tampil satu kali
> Phoenix tidak menyimpan password perangkat dan tidak dapat menampilkannya lagi. Bila password belum sempat disalin, [[#Membuat Password Baru|buat password baru]].

>**note** Satu akun untuk satu perangkat
> Dua perangkat dengan akun yang sama akan saling memutus koneksi.

Perangkat yang sudah ditambahkan dapat langsung [[Docs/Tipe Data/Thing#Menautkan Perangkat|ditautkan ke sel Thing]], walaupun belum dinyalakan.

### Membuat Password Baru

Lakukan ini bila password hilang atau diketahui orang lain.

1. Klik [[^button/empty|New password]] pada perangkat
2. Klik [[^button/empty|Make a new password]] untuk mengonfirmasi
3. Salin password yang baru ke perangkat, lalu klik [[^button/empty|I saved it]]

Perangkat terputus sampai diisi dengan password yang baru. Tautan dan riwayatnya tidak berubah.

### Mencabut Perangkat

1. Klik [[^button/empty|Remove]] pada perangkat
2. Klik [[^button/empty|Remove it]] untuk mengonfirmasi

>**warning** Perangkat tidak dapat masuk lagi
> Akun perangkat dicabut saat itu juga. Sel yang menautkannya tetap menampilkan nilai terakhir.

## Broker Milik Anda

Perangkat tidak perlu didaftarkan di Phoenix. Akunnya diatur di broker Anda.

1. Atur perangkat agar mengirim pesan sesuai [[Docs/Modul Developer/Connection/Standar Perangkat MQTT]], dengan awalan yang sama seperti [[^field|Topic prefix]]
2. Nyalakan perangkat
3. Buka halaman kerja Connection
4. Pada bagian [[^field|Devices on this broker]], klik [[^button/empty|Find devices]]

Setiap perangkat yang ditemukan tampil bersama daftar propertinya dan keterangan apakah sudah ditautkan ke sel. Bila perangkat tidak muncul, pastikan perangkat menyala dan awalannya sama, lalu cari lagi.

## Langkah Berikutnya

[[Docs/Tipe Data/Thing#Menautkan Perangkat|Tautkan perangkat ke sel Thing]] agar nilainya mulai tersimpan di Phoenix. Perangkat yang belum ditautkan tidak memiliki riwayat.

>**note** Belum memiliki perangkat?
> Anda dapat mencoba dengan perangkat tiruan di komputer. Lihat [[Docs/Modul Developer/Connection/Standar Perangkat MQTT#Mencoba Tanpa Perangkat|Mencoba Tanpa Perangkat]].
