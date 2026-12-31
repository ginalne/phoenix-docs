---
    status: release
    title: "Menghubungkan Event"
    description: Langkah menghubungkan Event pada komponen Data dan Connection dengan Flow Block Event
    pageDecoration:
      icon: zap
      tree:
        priority: -1
---
# Menghubungkan Event

[[Docs/Dasar/Apa itu Event|Event]] dihubungkan dari komponen Data atau Connection ke [[Docs/Modul Logic/Flow/Flow Block/Event/Pengenalan|Flow Block Event]] di [[Docs/Modul Logic/Flow/Apa itu Flow|Flow]]. Halaman ini merangkum langkah umumnya.

## Langkah Umum

1. Buka [[Docs/Modul Logic/Flow/Apa itu Flow|Flow]] dan tambahkan Flow Block Event yang sesuai dengan komponen (lihat tabel di bawah).
2. Buka halaman kerja komponen tersebut.
3. Klik [[^button/event|Event]].
4. Pilih Flow Block Event untuk peristiwa yang ingin ditangani, lalu klik [[^button|Update]].

Hak akses: tombol Event dibatasi Function Access [[^field|Modify Event]] pada [[Docs/Modul Developer/Workspace/Function Access|Workspace]].

## Per Komponen

| Komponen | Flow Block Event | Langkah lengkap |
| --- | --- | --- |
| [[Docs/Modul Data/Table/Apa itu Table|Table]] | [[Docs/Modul Logic/Flow/Flow Block/Event/Table Row Event|Table Row Event]] | [[Docs/Modul Data/Table/Mengotomasi|Mengotomasi Table]] |
| [[Docs/Modul Data/Enum/Apa itu Enum|Enum]] | [[Docs/Modul Logic/Flow/Flow Block/Event/Enum Data Event|Enum Data Event]] | [[Docs/Modul Data/Enum/Mengotomasi|Mengotomasi Enum]] |
| [[Docs/Modul Data/Tree/Apa itu Tree|Tree]] | [[Docs/Modul Logic/Flow/Flow Block/Event/Tree Node Event|Tree Node Event]] | [[Docs/Modul Data/Tree/Mengotomasi|Mengotomasi Tree]] |
| [[Docs/Modul Data/Variable/Apa itu Variable|Variable]] | [[Docs/Modul Logic/Flow/Flow Block/Event/Variable Event|Variable Event]] | [[Docs/Modul Data/Variable/Mengotomasi|Mengotomasi Variable]] |
| [[Docs/Modul Developer/Connection/Apa itu Connection|Connection]] | [[Docs/Modul Logic/Flow/Flow Block/Event/Thing Event|Thing Event]] | [[Docs/Modul Developer/Connection/Mengotomasi|Mengotomasi Connection]] |

> **note** Variable
> Pada Variable, tombol [[^button/event|Event]] ada di baris Variable, atau klik kanan daftar Variable ➜ [[^field|Setup Event]].

## Lihat Juga

- [[Docs/Dasar/Apa itu Event|Apa itu Event]]
