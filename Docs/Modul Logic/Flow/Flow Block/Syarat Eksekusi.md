---
    status: release
    title: "Syarat Flow Block Dieksekusi"
    description: Syarat yang harus terpenuhi agar sebuah Flow Block dieksekusi dalam Flow.
    pageDecoration:
      tree:
        priority: 5
---
# Syarat Flow Block Dieksekusi

Sebuah block diproses bila kedua syarat berikut terpenuhi:

1. Setiap [[Docs/Modul Logic/Flow/Flow Block/Antarmuka#Input|Input]] yang terhubung ke [[Docs/Modul Logic/Flow/Flow Block/Antarmuka#Output|Output]] block lain sudah memiliki data, artinya block sebelumnya sudah tereksekusi.
2. [[Docs/Modul Logic/Flow/Flow Block/Antarmuka#Trigger|Trigger]] memiliki data setidaknya satu, artinya block sebelumnya sudah tereksekusi. Jika Trigger tidak terhubung, syarat ini selalu terpenuhi.

> **note** Block tanpa Trigger dan Input terhubung
> Flow Block non-Event yang tidak memiliki koneksi pada [[Docs/Modul Logic/Flow/Flow Block/Antarmuka#Trigger|Trigger]] maupun [[Docs/Modul Logic/Flow/Flow Block/Antarmuka#Input|Input]] tidak menerima apa pun dari block lain, sehingga tidak akan aktif dalam [[Docs/Modul Logic/Flow/Flow Activity|Activity]].

## Data pada Input selama Activity

Setelah block tereksekusi, data pada [[Docs/Modul Logic/Flow/Flow Block/Antarmuka#Input|Input]] dipertahankan selama [[Docs/Modul Logic/Flow/Flow Activity|Activity]] tersebut berjalan. Bila aliran Flow kembali ke block yang sama (rekursif), data terakhir yang akan digunakan.