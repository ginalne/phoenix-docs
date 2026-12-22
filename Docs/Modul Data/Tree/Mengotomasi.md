---
    status: release
    title: "Mengotomasi Tree"
    description: Penjelasan cara menghubungkan Tree dengan Event agar perubahan Node memicu Flow
    pageDecoration:
      tree:
        priority: 6
---
# Mengotomasi Tree

Perubahan pada [[Docs/Tipe Data/Node|Node]] di [[Docs/Modul Data/Tree/Apa itu Tree|Tree]] dapat memicu [[Docs/Modul Logic/Flow/Apa itu Flow|Flow]] secara otomatis lewat [[Docs/Dasar/Apa itu Event|Event]]. Dengan begitu, Node yang ditambahkan, diubah, atau dihapus dapat langsung ditindaklanjuti oleh logika atau sistem lain.

## Event pada Tree

Tree memiliki tiga Event, masing-masing dihubungkan ke satu [[Docs/Modul Logic/Flow/Flow Block/Event/Tree Node Event|Tree Node Event]] di Flow.

| Event | Terpicu ketika |
| --- | --- |
| [[^field|Create]] | [[Docs/Tipe Data/Node|Node]] baru ditambahkan. Import juga memicu Event ini. |
| [[^field|Update]] | Atribut Node yang sudah ada diperbarui, termasuk saat Node dipindahkan ke parent lain. |
| [[^field|Delete]] | Node dihapus. |

Selengkapnya tentang isi output yang diterima Flow ada di [[Docs/Modul Logic/Flow/Flow Block/Event/Tree Node Event|Tree Node Event]].

## Menghubungkan Tree dengan Event

1. Buat [[Docs/Modul Logic/Flow/Flow Block/Event/Tree Node Event|Tree Node Event]] di [[Docs/Modul Logic/Flow/Apa itu Flow|Flow]] yang akan dipicu.
2. Buka halaman kerja [[Docs/Modul Data/Tree/Apa itu Tree|Tree]].
3. Klik [[^button/event|Event]].
4. Pada dialog Event, pilih Tree Node Event pada [[^field|Create]], [[^field|Update]], dan/atau [[^field|Delete]] sesuai peristiwa yang ingin Anda tangani.
5. Klik [[^button|Update]].

![[Docs/Modul Data/Tree/event-tree.png|Dialog Event pada Tree]]

Anda tidak harus mengisi ketiganya. Peristiwa yang dibiarkan kosong tidak memicu Flow apa pun.

> **note** Hak akses Modify Event
> Tombol [[^button/event|Event]] dibatasi Function Access [[^field|Modify Event]] di Workspace. Selengkapnya lihat [[Docs/Modul Developer/Workspace/Function Access]].

## Hal yang Perlu Diperhatikan

> **note** Perubahan oleh Flow tidak memicu Flow kembali
> Aksi menambah, mengubah, atau menghapus Node yang dilakukan oleh Flow tidak memicu Flow mana pun, sehingga tidak terjadi perulangan.

- Memindahkan Node ke parent lain menghasilkan Event [[^field|Update]] hanya pada Node yang dipindahkan, bukan pada anak-anaknya.
- Menghapus Node yang memiliki anak menghasilkan satu Event [[^field|Delete]] pada Node itu.
- Pada Tree dengan [[Docs/Modul Data/Tree/Merger Mode|Merger Mode]], Node hasil *clone* juga memicu Event.

## Lihat Juga

- [[Docs/Dasar/Apa itu Event|Apa itu Event]]
- [[Docs/Dasar/Menghubungkan Event|Menghubungkan Event]]
- [[Docs/Modul Logic/Flow/Flow Block/Event/Tree Node Event|Tree Node Event]]
