---
    status: release
    title: "Mengarsipkan dan Menandai Komponen"
    description: Penjelasan cara mengarsipkan folder dan komponen yang tidak dipakai lagi, serta menandai komponen utama
    pageDecoration:
      tree:
        priority: 0
---
# Mengarsipkan dan Menandai Komponen

Semakin lama sebuah [[Docs/Dasar/Apa itu Pro|Pro]] dipakai, semakin banyak [[Docs/Dasar/Apa itu Komponen|komponen]] lama dan komponen yang mirip. Dua tanda berikut membantu anggota dan AI agent memilih yang benar:

| Tanda | Artinya |
| --- | --- |
| [[^field/archive|Archive]] | Sudah tidak dipakai, tetapi disimpan. |
| [[^field/main|Mark as Main]] | Komponen utama, pakai yang ini bila ada beberapa yang mirip. |

## Mengarsipkan

1. Buka [[Docs/Dasar/Antarmuka#Area Manajemen Folder|Area Manajemen Folder]]
2. Klik kanan folder atau komponen ➜ [[^field/archive|Archive]]

![[Docs/Dasar/menu-arsip-utama.png|Menu klik kanan pada komponen]]

Nama yang diarsipkan tampil lebih pudar. Untuk mengembalikannya, klik kanan ➜ [[^field/archive|Unarchive]].

![[Docs/Dasar/komponen-arsip-utama.png|Table Pelanggan Lama diarsipkan, dan Table Pesanan ditandai sebagai utama]]

>**note** Komponen yang diarsipkan tetap berfungsi
> Anda tetap dapat membuka dan mengubahnya, dan [[Docs/Modul Logic/Flow/Apa itu Flow|Flow]], [[Docs/Modul Interface/Form/Apa itu Form|Form]], serta komponen lain yang memakainya tetap berjalan. AI agent tidak menampilkannya kecuali diminta. Mengarsipkan folder berlaku juga bagi seluruh isinya.

## Menandai Komponen Utama

1. Klik kanan komponen ➜ [[^field/main|Mark as Main]]
2. Ikon [[^field/main]] tampil di samping namanya

AI agent mendahulukan komponen utama saat mencari. Untuk melepas tandanya, klik kanan ➜ [[^field/main|Not the Main One]].

## Praktik Terbaik

- **Arsipkan sebelum menghapus.** Penghapusan tidak dapat dikembalikan, sedangkan arsip dapat dibatalkan kapan saja.
- **Tandai satu saja dari yang mirip.** Bila semuanya ditandai utama, tandanya tidak lagi membantu.

## Batasan dan Catatan

- Kedua tanda memerlukan [[Docs/Modul Developer/Workspace/Component Access|Component Access]] [[^field|Update]] pada komponen tersebut.
- [[Docs/Modul Data/Variable/Apa itu Variable|Variable]] tidak dapat diarsipkan maupun ditandai. Folder hanya dapat diarsipkan.
- Arsip bukan hak akses. Untuk menyembunyikan komponen dari anggota, atur [[^field|Visible]] di [[Docs/Modul Developer/Workspace/Component Access|Component Access]].
