---
    status: release
    title: "Menghapus Model"
    description: Penjelasan cara menghapus komponen Model dan dampaknya pada Space
    pageDecoration:
      tree:
        priority: 5
---
# Menghapus Model

1. Periksa [[^field|Used in]] pada halaman kerja Model untuk melihat Space yang masih memakainya
2. Buka folder yang berisi Model di [[Docs/Dasar/Antarmuka#Area Manajemen Folder|Area Manajemen Folder]]
3. Klik kanan Model ➜ [[^button/delete|Delete]]
4. Konfirmasi dengan klik [[^button|Delete]]

>**warning** Benda di Space menjadi kotak
> [[Docs/Modul Interface/Space/Object/Pengenalan|Object]] yang memakai Model ini tetap ada, tetapi tampil sebagai kotak. Pilih Model lain lewat [[Docs/Modul Interface/Space/Object/Mengubah|Edit object]]. [[Docs/Tipe Data/Row]] dan perangkatnya tidak berubah.

>**danger** Penghapusan tidak dapat dikembalikan
> Key, Behavior, file 3D, dan suara pada Model tidak dapat dipakai lagi.
