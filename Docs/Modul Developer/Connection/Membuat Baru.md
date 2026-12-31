---
    status: release
    title: "Membuat Connection Baru"
    description: Penjelasan cara membuat komponen Connection dengan Phoenix hub atau broker MQTT milik sendiri
    pageDecoration:
      tree:
        priority: 8
---
# Membuat Connection Baru

![[Docs/Modul Developer/Connection/add-connection.png|Dialog Create Connection dengan pilihan Phoenix hub]]

1. Buka folder tempat Connection akan ditempatkan di [[Docs/Dasar/Antarmuka#Area Manajemen Folder|Area Manajemen Folder]]
2. Klik kanan ➜ [[^field/add|Add]] ➜ [[^field|Developer]] ➜ [[^field|Connection]]
3. Isi [[^field|Name]] dan [[^field|Description]]
4. Pilih [[^field|Kind]] (lihat [[#Memilih Jenis Connection]])
5. Bila Anda memilih [[^field|My own MQTT broker]], lengkapi data broker (lihat [[#Mengisi Broker Milik Anda]])
6. Klik [[^button|Create]]

>**success** Connection berhasil dibuat
> Langkah berikutnya adalah [[Docs/Modul Developer/Connection/Menambahkan Perangkat]].

## Memilih Jenis Connection

| Pilihan | Cocok untuk |
| --- | --- |
| [[^value/radio|Phoenix hub]] | Anda belum memiliki broker. Tidak ada yang perlu diatur: Phoenix membuatkan akun untuk setiap perangkat. |
| [[^value/radio|My own MQTT broker]] | Perangkat Anda sudah terhubung ke broker milik sendiri, misalnya Mosquitto atau layanan broker di internet. |

>**warning** Pilihan ini tidak dapat diganti
> Bila keliru, buat Connection baru lalu hapus yang lama.

Bila [[^field|Kind]] tidak tampil, server Phoenix Anda belum memiliki hub, sehingga hanya broker milik sendiri yang dapat dipakai.

## Mengisi Broker Milik Anda

| Isian | Keterangan |
| --- | --- |
| [[^field|MQTT broker]] | Alamat broker, misalnya `broker.example.com`. Broker harus dapat dijangkau dari internet. |
| [[^field|Port]] | Biasanya `8883` dengan TLS dan `1883` tanpa TLS. |
| [[^field|Secure connection (TLS)]] | Mengenkripsi koneksi. Tanpa ini, kata sandi dan nilai perangkat dapat dibaca di jaringan. |
| [[^field|Username]] | Kosongkan bila broker tidak memintanya. |
| [[^field|Password]] | Disimpan terenkripsi dan tidak dapat ditampilkan lagi. |
| [[^field|Topic prefix]] | Bagian awal topic perangkat. Nilai bawaannya `devices`. Isi sesuai pengaturan perangkat Anda. |

Klik [[^button/empty|Test connection]] sebelum menyimpan. Bila berhasil, muncul [[^field|The broker accepts this connection.]] Bila gagal, alasannya tampil di tempat yang sama.
