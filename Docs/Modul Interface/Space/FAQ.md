---
    status: release
    title: "FAQ : Space"
    description: Pertanyaan yang sering diajukan pada komponen Space
    pageDecoration:
      tree:
        priority: -10
---
# FAQ : Space

Berikut adalah pertanyaan yang sering diajukan pada komponen Space:

> **faq**
> **Apa perbedaan Environment dan Object?**
> [[Docs/Modul Interface/Space/Environment/Pengenalan|Environment]] adalah benda statis tanpa logika yang dibuat dari file 3D. [[Docs/Modul Interface/Space/Object/Pengenalan|Object]] memakai [[Docs/Modul Developer/Model/Apa itu Model|Model]] dan berubah mengikuti data atau perangkat.
> **Mengapa lampu saya berwarna abu-abu?**
> Perangkatnya tidak terhubung. Klik benda itu untuk membaca statusnya, lalu lihat [[Docs/Tipe Data/Thing#Status Perangkat|Status Perangkat]].
> **Mengapa lampu tidak langsung berubah saat saya menekan sakelarnya?**
> Phoenix menunggu perangkat mengonfirmasi, agar yang tampil selalu keadaan sebenarnya. Bila perangkat tidak menjawab dalam 10 detik, permintaan dibatalkan.
> **Mengapa semua benda berada dalam satu barisan?**
> Letaknya belum diisi. Pilih Column bertipe [[Docs/Tipe Data/Complex]] pada [[^field|Position]] lewat [[Docs/Modul Interface/Space/Object/Mengubah|Edit object]].
> **Mengapa semua benda pada Object tampil sama?**
> Key-nya berisi nilai tetap atau tidak diisi. Pilih Column atau perangkat agar setiap benda mengikuti Row masing-masing. Lihat [[Docs/Modul Interface/Space/Object/Pengenalan#Pengisi Key|Pengisi Key]].
> **Mengapa ada benda yang tampil sebagai kotak?**
> Model-nya sudah dihapus atau belum memiliki file 3D. Unggah filenya, atau pilih Model lain lewat [[Docs/Modul Interface/Space/Object/Mengubah|Edit object]].
> **Apakah mengubah nilai di panel mengubah data sumber?**
> Ya, bila nilainya berasal dari Column. Bila berasal dari perangkat, yang berubah adalah perangkatnya. Lihat [[Docs/Modul Interface/Space/Antarmuka#Panel Properti|Panel Properti]].
> **Apakah menghapus Object mematikan perangkatnya?**
> Tidak. Menghapus Object, Model, atau Space tidak mengirim apa pun ke perangkat.
> **Mengapa saya tidak bisa menambah atau menghapus isi Space?**
> Penambahan dan penghapusan mengikuti [[Docs/Modul Developer/Workspace/Data Access|Data Access]] Space di Workspace. Hubungi pengelola Workspace Anda untuk memeriksa pengaturannya.
> **Mengapa Weather tidak dapat ditambahkan?**
> Pilihan [[^field|Weather]] belum berfungsi pada v0.17.
> **Bagaimana cara mencari benda di Space?**
> Gunakan [[^field|Search Space Data...]] pada bilah navigasi untuk mencari berdasarkan nama.
