---
    status: release
    title: "Menghapus Connection"
    description: Penjelasan cara menghapus komponen Connection dan dampaknya pada perangkat yang tertaut
    pageDecoration:
      tree:
        priority: 5
---
# Menghapus Connection

1. Periksa [[^field|Linked devices]] pada halaman kerja Connection untuk melihat perangkat yang masih memakainya
2. Buka folder yang berisi Connection di [[Docs/Dasar/Antarmuka#Area Manajemen Folder|Area Manajemen Folder]]
3. Klik kanan Connection ➜ [[^button/delete|Delete]]
4. Konfirmasi dengan klik [[^button|Delete]]

>**warning** Semua perangkat pada Connection ini terputus
> Sel [[Docs/Tipe Data/Thing]] yang memakainya kembali berstatus [[^field|Not linked yet]]. Nilai terakhirnya tetap tampil, tetapi tidak diperbarui lagi. Event dari Connection ini juga tidak lagi memulai [[Docs/Modul Logic/Flow/Apa itu Flow|Flow]].

>**danger** Penghapusan tidak dapat dikembalikan
> Pada [[^field|Phoenix hub]], akun semua perangkatnya ikut dicabut. Untuk memakainya lagi, buat Connection baru, tambahkan setiap perangkat, dan isikan akun yang baru.
