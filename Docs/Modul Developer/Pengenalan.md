---
    status: release
    date: "2026-10-02"
    pageDecoration:
      #icon: empty
      tree:
        priority: 1
---
# Modul Developer

_Developer_ merupakan salah satu modul dalam Phoenix. Modul ini berfungsi sebagai alat bantu untuk mengelola pengembangan ekosistem Anda sekaligus mengatur akses tim, sehingga setiap anggota hanya dapat melihat dan mengerjakan bagian yang memang menjadi tanggung jawabnya.

Berikut adalah komponen yang tersedia dalam modul ini:

1. [[#Group]]
2. [[#Workspace]]
3. [[#Connection]]
4. [[#Model]]

## Group

_Group_ merupakan komponen yang dapat digunakan untuk mengatur komposisi tim Anda serta akses [[Docs/Modul Developer/Workspace/Apa itu Workspace|Workspace]] yang diberikan kepada setiap anggota.

Lihat selengkapnya [[Docs/Modul Developer/Group/Apa itu Group]].

## Workspace

_Workspace_ merupakan komponen yang dapat digunakan untuk mengatur ruang kerja pengembangan Anda, termasuk komponen apa saja yang dapat dilihat, dikelola, dan diubah, serta integrasi yang digunakan. Akses Workspace ke setiap anggota dikelola melalui [[Docs/Modul Developer/Group/Apa itu Group|Group]].

Lihat selengkapnya [[Docs/Modul Developer/Workspace/Apa itu Workspace]].

## Connection

_Connection_ merupakan komponen yang dapat digunakan untuk menghubungkan Phoenix dengan perangkat IoT, misalnya lampu dan sensor. Perangkatnya ditautkan di Table lewat tipe data [[Docs/Tipe Data/Thing]].

Lihat selengkapnya [[Docs/Modul Developer/Connection/Apa itu Connection]].

## Model

_Model_ merupakan komponen yang dapat digunakan untuk menyiapkan benda 3D yang berubah mengikuti data atau perangkat, misalnya lampu yang menyala dan kipas yang berputar. Model ditampilkan di [[Docs/Modul Interface/Space/Apa itu Space|Space]].

Lihat selengkapnya [[Docs/Modul Developer/Model/Apa itu Model]].
