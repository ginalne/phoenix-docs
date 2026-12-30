---
    status: release
    title: "Melihat Riwayat Table Row"
    description: Penjelasan cara melihat siapa yang menambah dan mengubah Row pada Table, kapan, dan lewat apa
    pageDecoration:
      tree:
        priority: -1
---
# Melihat Riwayat Table Row

Setiap [[Docs/Tipe Data/Row]] mencatat siapa yang menambah dan mengubahnya, kapan, dan lewat apa. Riwayat membantu Anda menelusuri asal sebuah perubahan tanpa bertanya ke setiap anggota.

1. Buka halaman kerja [[Docs/Modul Data/Table/Apa itu Table|Table]]
2. Klik [[^button/nolabel/history]] pada kolom [[^field|Action]] di Row yang diinginkan. Pada layar kecil, buka menu titik tiga pada Row lalu pilih [[^field/history|History]]

![[Docs/Modul Data/Table/Table Row/history-table-row.png|Riwayat Row yang ditambahkan AI agent lalu diubah anggota]]

## Membaca Riwayat

Perubahan terbaru berada di atas. Setiap catatan berisi:

| Bagian | Penjelasan |
| --- | --- |
| Kejadian | [[^field|Added]] (ditambahkan), [[^field|Changed]] (diubah), [[^field|Deleted]] (dihapus), atau [[^field|Merged with another row]] ([[Docs/Modul Data/Table/Table Row/Menggabungkan|digabungkan]]). |
| Pelaku | Nama anggota. Pengisian lewat [[Docs/Modul Interface/Form/Apa itu Form|Form]] publik tidak memiliki nama. |
| Asal | Misalnya lewat layar ([[^field|on the screen]]), Form, impor, [[Docs/Modul Logic/Flow/Apa itu Flow|Flow]], atau AI agent. |
| Column | Nama [[Docs/Tipe Data/Column]] yang berubah. |
| Waktu | Tanggal dan jam perubahan. |

## Batasan dan Catatan

- Riwayat menampilkan nama Column yang berubah, bukan isi lamanya. Isi lama tidak dapat dikembalikan dari sini.
- Row yang sudah ada sebelum fitur ini tersedia menampilkan keterangan bahwa perubahannya terjadi sebelum Phoenix mencatat pelakunya.
