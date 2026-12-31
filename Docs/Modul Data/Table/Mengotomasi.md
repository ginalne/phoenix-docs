---
    status: release
    title: "Mengotomasi Table"
    description: Penjelasan cara menghubungkan Table dengan Event agar perubahan Row memicu Flow
    pageDecoration:
      tree:
        priority: 6
---
# Mengotomasi Table

Perubahan pada [[Docs/Tipe Data/Row]] di [[Docs/Modul Data/Table/Apa itu Table|Table]] dapat memicu [[Docs/Modul Logic/Flow/Apa itu Flow|Flow]] secara otomatis lewat [[Docs/Dasar/Apa itu Event|Event]]. Dengan begitu, Row yang ditambahkan, diubah, atau dihapus dapat langsung diteruskan ke logika, notifikasi, atau sistem lain tanpa Anda menjalankannya satu per satu.

## Event pada Table

Table memiliki tiga Event, masing-masing dihubungkan ke satu [[Docs/Modul Logic/Flow/Flow Block/Event/Table Row Event|Table Row Event]] di Flow.

| Event | Terpicu ketika |
| --- | --- |
| [[^field|Create]] | [[Docs/Tipe Data/Row]] baru ditambahkan. Import atau Upload juga memicu Event ini. |
| [[^field|Update]] | Isi Row yang sudah ada diperbarui. Menyimpan Row tanpa perubahan tidak memicu Event. |
| [[^field|Delete]] | Row dihapus. |

Selengkapnya tentang isi output yang diterima Flow ada di [[Docs/Modul Logic/Flow/Flow Block/Event/Table Row Event|Table Row Event]].

## Menghubungkan Table dengan Event

1. Buat [[Docs/Modul Logic/Flow/Flow Block/Event/Table Row Event|Table Row Event]] di [[Docs/Modul Logic/Flow/Apa itu Flow|Flow]] yang akan dipicu.
2. Buka halaman kerja [[Docs/Modul Data/Table/Apa itu Table|Table]].
3. Klik [[^button/event|Event]].
4. Pada dialog Event, pilih Table Row Event pada [[^field|Create]], [[^field|Update]], dan/atau [[^field|Delete]] sesuai peristiwa yang ingin Anda tangani. Pilihan ditampilkan dengan pola `<nama block> : Table Row Event`.
5. Klik [[^button|Update]].

![[Docs/Modul Data/Table/event-table.png|Dialog Event pada Table]]

Anda tidak harus mengisi ketiganya. Peristiwa yang dibiarkan kosong tidak memicu Flow apa pun.

> **note** Hak akses Modify Event
> Tombol [[^button/event|Event]] dibatasi Function Access [[^field|Modify Event]] di Workspace. Selengkapnya lihat [[Docs/Modul Developer/Workspace/Function Access]].

## Hal yang Perlu Diperhatikan

> **note** Perubahan oleh Flow tidak memicu Flow kembali
> Aksi menambah, mengubah, atau menghapus Row yang dilakukan oleh Flow tidak memicu Flow mana pun, sehingga tidak terjadi perulangan.

> **note** Perubahan dari perangkat
> Nilai yang diubah oleh perangkat pada Column yang [[Docs/Modul Data/Table/Menghubungkan Column ke Perangkat|mengikuti perangkat]] tidak memicu Table Row Event. Gunakan [[Docs/Modul Logic/Flow/Flow Block/Event/Thing Event|Thing Event]].

> **warning** Menghapus Table memutus Event
> Bila Table dihapus, Event yang sudah terhubung tidak lagi menerima data. Lihat [[Docs/Modul Data/Table/Menghapus]].

## Lihat Juga

- [[Docs/Dasar/Apa itu Event|Apa itu Event]]
- [[Docs/Dasar/Menghubungkan Event|Menghubungkan Event]]
- [[Docs/Modul Logic/Flow/Flow Block/Event/Table Row Event|Table Row Event]]
