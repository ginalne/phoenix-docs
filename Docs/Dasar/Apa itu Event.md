---
    status: release
    title: "Apa itu Event"
    description: Penjelasan Event sebagai penghubung perubahan data dengan Flow
    pageDecoration:
      icon: zap
      tree:
        priority: 17
---
# Event

>**note** Event merupakan salah satu konsep dasar di Phoenix yang menghubungkan modul [[Docs/Modul Data/Pengenalan|Data]] dengan modul [[Docs/Modul Logic/Pengenalan|Logic]].

Event adalah pemicu yang membuat [[Docs/Modul Logic/Flow/Apa itu Flow|Flow]] berjalan otomatis ketika data pada sebuah komponen berubah. Anda cukup menentukan peristiwa mana yang ingin ditangani, dan Flow yang terhubung akan menerima data yang berubah.

## Mengapa Menggunakan Event?

- **Otomatis.** Perubahan data langsung menjalankan logika tanpa Anda memicunya secara manual.
- **Terhubung.** Data dari komponen Data mengalir ke Flow sehingga dapat diproses, divalidasi, atau diteruskan ke sistem lain.
- **Terkendali.** Menghubungkan Event dibatasi Function Access [[^field|Modify Event]] di Workspace, sehingga anggota dapat bekerja dengan data tanpa mengubah alur otomasi.

## Konsep Utama

| Istilah | Penjelasan |
| --- | --- |
| Event | Peristiwa perubahan data yang dapat dihubungkan ke Flow: [[^field|Create]], [[^field|Update]], dan [[^field|Delete]]. |
| [[Docs/Modul Logic/Flow/Flow Block/Event/Pengenalan|Flow Block Event]] | Block di Flow yang menerima Event dari komponen dan memulai alur. |
| [[^button/event|Event]] | Tombol pada komponen untuk menghubungkan Event dengan Flow Block Event. |

## Komponen yang Memiliki Event

| Komponen | Flow Block Event | Peristiwa |
| --- | --- | --- |
| [[Docs/Modul Data/Variable/Apa itu Variable|Variable]] | [[Docs/Modul Logic/Flow/Flow Block/Event/Variable Event|Variable Event]] | [[^field|Update]] dan [[^field|Delete]] |
| [[Docs/Modul Data/Enum/Apa itu Enum|Enum]] | [[Docs/Modul Logic/Flow/Flow Block/Event/Enum Data Event|Enum Data Event]] | [[^field|Create]], [[^field|Update]], dan [[^field|Delete]] |
| [[Docs/Modul Data/Table/Apa itu Table|Table]] | [[Docs/Modul Logic/Flow/Flow Block/Event/Table Row Event|Table Row Event]] | [[^field|Create]], [[^field|Update]], dan [[^field|Delete]] |
| [[Docs/Modul Data/Tree/Apa itu Tree|Tree]] | [[Docs/Modul Logic/Flow/Flow Block/Event/Tree Node Event|Tree Node Event]] | [[^field|Create]], [[^field|Update]], dan [[^field|Delete]] |
| [[Docs/Modul Developer/Connection/Apa itu Connection|Connection]] | [[Docs/Modul Logic/Flow/Flow Block/Event/Thing Event|Thing Event]] | Nilai perangkat berubah, perangkat menyala atau mati, dan koneksi terputus atau pulih |

Selain itu, Flow dapat dipicu manual oleh [[Docs/Modul Logic/Flow/Flow Block/Event/Pulser|Pulser Event Block]].

## Cara Kerja

```mermaid
flowchart LR
    A@{ shape: database, label: "**Komponen Data**<br/>Table, Enum, Tree, Variable" } -.->|&nbsp;Data berubah&nbsp;| B@{ shape: rounded, label: "**Flow Block Event**" }
    B -->|"&nbsp;**[Data]**&nbsp;<br>Event dan Old"| C@{ shape: processes, label: "Block selanjutnya<br/>menerima data" }
```

1. Data pada komponen berubah, misalnya [[Docs/Tipe Data/Row]] baru ditambahkan.
2. Jika Event pada komponen sudah dihubungkan, Flow Block Event menerima data yang berubah beserta jenis perubahan (`create`, `update`, atau `delete`) dan nilai sebelum perubahan.
3. Alur Flow berjalan sesuai block yang Anda susun. Hasilnya tercatat di [[Docs/Modul Logic/Flow/Flow Activity|Flow Activity]].

Cara menghubungkannya ada di [[Docs/Dasar/Menghubungkan Event|Menghubungkan Event]].

## Praktik Terbaik

- **Hubungkan hanya peristiwa yang dibutuhkan.** Peristiwa yang dikosongkan tidak memicu Flow.
- **Periksa Old.** Bandingkan nilai sebelum dan sesudah perubahan agar Flow hanya bertindak pada perubahan yang relevan.

## Batasan dan Catatan

- Menyimpan data tanpa perubahan tidak memicu Event.
- Aksi create, update, atau delete oleh Flow tidak memicu Flow kembali.
- Import dan Upload tetap memicu [[^field|Create]].
- Variable tidak memiliki peristiwa [[^field|Create]].
- Nilai yang diubah oleh perangkat memicu Event pada Connection, bukan pada Table.

## TL:DR

- Event menjalankan Flow ketika data berubah.
- Komponen yang punya Event: Variable, Enum, Table, Tree, dan Connection.
- Hubungkan lewat tombol [[^button/event|Event]] ke [[Docs/Modul Logic/Flow/Flow Block/Event/Pengenalan|Flow Block Event]].
- Perubahan oleh Flow tidak memicu Flow lagi.

## FAQ : Pertanyaan yang Sering Diajukan

> **faq**
> **Apakah perubahan oleh Flow memicu Event?**
> Tidak. Aksi yang dilakukan oleh Flow tidak memicu Flow mana pun.
> **Siapa yang boleh menghubungkan Event?**
> Anggota dengan Function Access [[^field|Modify Event]] pada Workspace.
