---
    status: release
    title: "FAQ : Connection"
    description: Pertanyaan yang sering diajukan pada komponen Connection
    pageDecoration:
      tree:
        priority: -10
---
# FAQ : Connection

Berikut adalah pertanyaan yang sering diajukan pada komponen Connection:

> **faq**
> **Apakah saya harus memiliki broker MQTT sendiri?**
> Tidak. Pilih [[^field|Phoenix hub]] saat [[Docs/Modul Developer/Connection/Membuat Baru|membuat Connection]], lalu tambahkan perangkat Anda.
> **Password perangkat saya hilang. Apa yang harus dilakukan?**
> Klik [[^button/empty|New password]] pada perangkat tersebut, lalu isikan password yang baru ke perangkat. Password lama tidak dapat ditampilkan kembali.
> **Mengapa perangkat saya tidak muncul di Find devices?**
> Pada [[^field|Phoenix hub]], [[Docs/Modul Developer/Connection/Menambahkan Perangkat|tambahkan perangkat]] di Connection terlebih dahulu. Pada broker milik sendiri, pastikan perangkat menyala dan awalannya sama dengan [[^field|Topic prefix]].
> **Mengapa muncul pesan The hub does not know?**
> Device ID yang Anda tautkan belum ditambahkan pada Connection, atau penulisannya berbeda. Huruf besar dan kecil dibedakan.
> **Mengapa statusnya Nobody is listening?**
> Layanan pendengar di server Phoenix sedang tidak berjalan. Hubungi pengelola server Phoenix Anda. Selama itu, nilai perangkat tidak diperbarui.
> **Dapatkah saya memakai broker di jaringan rumah atau kantor?**
> Hanya bila broker tersebut dapat dijangkau dari internet, karena server Phoenix yang menghubunginya. Bila tidak, gunakan [[^field|Phoenix hub]].
> **Apakah saya dapat mengganti jenis Connection?**
> Tidak. Buat Connection baru dengan jenis yang diinginkan, lalu tautkan ulang perangkatnya.
> **Dapatkah anggota tanpa akses ke Connection melihat nilai perangkat?**
> Ya, selama mereka dapat membuka Table-nya. Alamat, akun, dan daftar perangkat pada Connection tidak terlihat.
> **Perangkat apa saja yang didukung?**
> Perangkat yang mengirim pesan sesuai [[Docs/Modul Developer/Connection/Standar Perangkat MQTT]]. Halaman itu juga dapat Anda berikan kepada pembuat perangkat.
