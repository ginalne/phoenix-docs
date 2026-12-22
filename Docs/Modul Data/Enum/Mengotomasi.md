---
    status: release
    title: "Mengotomasi Enum"
    description: Penjelasan cara menghubungkan Enum dengan Event agar perubahan Enum Data memicu Flow
    pageDecoration:
      tree:
        priority: 6
---
# Mengotomasi Enum

Perubahan pada [[Docs/Tipe Data/EnumData]] di [[Docs/Modul Data/Enum/Apa itu Enum|Enum]] dapat memicu [[Docs/Modul Logic/Flow/Apa itu Flow|Flow]] secara otomatis lewat [[Docs/Dasar/Apa itu Event|Event]]. Dengan begitu, pilihan yang ditambahkan, diubah, atau dihapus dapat langsung ditindaklanjuti oleh logika atau sistem lain.

## Event pada Enum

Enum memiliki tiga Event, masing-masing dihubungkan ke satu [[Docs/Modul Logic/Flow/Flow Block/Event/Enum Data Event|Enum Data Event]] di Flow.

| Event | Terpicu ketika |
| --- | --- |
| [[^field|Create]] | [[Docs/Tipe Data/EnumData]] baru ditambahkan. |
| [[^field|Update]] | Isi Enum Data yang sudah ada diperbarui. |
| [[^field|Delete]] | Enum Data dihapus. |

Selengkapnya tentang isi output yang diterima Flow ada di [[Docs/Modul Logic/Flow/Flow Block/Event/Enum Data Event|Enum Data Event]].

## Menghubungkan Enum dengan Event

1. Buat [[Docs/Modul Logic/Flow/Flow Block/Event/Enum Data Event|Enum Data Event]] di [[Docs/Modul Logic/Flow/Apa itu Flow|Flow]] yang akan dipicu.
2. Buka halaman kerja [[Docs/Modul Data/Enum/Apa itu Enum|Enum]].
3. Klik [[^button/event|Event]].
4. Pada dialog Event, pilih Enum Data Event pada [[^field|Create]], [[^field|Update]], dan/atau [[^field|Delete]] sesuai peristiwa yang ingin Anda tangani.
5. Klik [[^button|Update]].

![[Docs/Modul Data/Enum/event-enum.png|Dialog Event pada Enum]]

Anda tidak harus mengisi ketiganya. Peristiwa yang dibiarkan kosong tidak memicu Flow apa pun.

> **note** Hak akses Modify Event
> Tombol [[^button/event|Event]] dibatasi Function Access [[^field|Modify Event]] di Workspace. Selengkapnya lihat [[Docs/Modul Developer/Workspace/Function Access]].

## Hal yang Perlu Diperhatikan

> **note** Perubahan oleh Flow tidak memicu Flow kembali
> Aksi menambah, mengubah, atau menghapus Enum Data yang dilakukan oleh Flow tidak memicu Flow mana pun, sehingga tidak terjadi perulangan.

## Lihat Juga

- [[Docs/Dasar/Apa itu Event|Apa itu Event]]
- [[Docs/Dasar/Menghubungkan Event|Menghubungkan Event]]
- [[Docs/Modul Logic/Flow/Flow Block/Event/Enum Data Event|Enum Data Event]]
