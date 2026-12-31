---
    status: release
    title: "Mengotomasi Connection"
    description: Penjelasan cara menghubungkan Connection dengan Event agar perangkat dapat memulai Flow
    pageDecoration:
      tree:
        priority: 4
---
# Mengotomasi Connection

Perangkat dan koneksinya dapat memulai [[Docs/Modul Logic/Flow/Apa itu Flow|Flow]] secara otomatis lewat [[Docs/Dasar/Apa itu Event|Event]]. Contohnya mengirim pemberitahuan saat sensor mati, atau membuat tugas perbaikan saat suhu terlalu tinggi.

## Event pada Connection

| Event | Terpicu ketika |
| --- | --- |
| [[^field|A value changes]] | Nilai sebuah properti berubah, misalnya suhu dari 24 menjadi 25. |
| [[^field|A device comes online]] | Perangkat yang tadinya mati terhubung kembali. |
| [[^field|A device goes offline]] | Perangkat dimatikan atau kehilangan koneksi. |
| [[^field|The connection works again]] | Phoenix terhubung kembali ke broker. |
| [[^field|The connection is lost]] | Phoenix terputus dari broker. |

Event berlaku untuk semua perangkat yang tertaut pada Connection tersebut. Perangkat mana yang memicunya dapat dibaca dari output [[Docs/Modul Logic/Flow/Flow Block/Event/Thing Event|Thing Event]].

## Menghubungkan Connection dengan Event

1. Tambahkan [[Docs/Modul Logic/Flow/Flow Block/Event/Thing Event|Thing Event]] di Flow yang akan dijalankan
2. Buka halaman kerja [[Docs/Modul Developer/Connection/Apa itu Connection|Connection]]
3. Klik [[^button/event|Event]]
4. Pilih Thing Event pada peristiwa yang ingin Anda tangani
5. Klik [[^button|Update]]

Peristiwa yang dibiarkan [[^field|No Flow]] tidak memulai Flow apa pun. Setiap peristiwa hanya dapat memilih satu Thing Event.

![[Docs/Modul Developer/Connection/event-connection.png|Dialog Event pada Connection]]

>**note** Hak akses Modify Event
> Tombol [[^button/event|Event]] dibatasi Function Access [[^field|Modify Event]] di Workspace. Selengkapnya lihat [[Docs/Modul Developer/Workspace/Function Access]].

## Hal yang Perlu Diperhatikan

>**warning** A value changes dapat berjalan sangat sering
> Satu sensor dapat mengirim nilai baru setiap beberapa detik, dan setiap perubahan memulai Flow. Letakkan pemeriksaan [[^output|Property]] dan [[^output|Value]] di awal alur, agar langkah berikutnya hanya berjalan saat diperlukan.

- Nilai pertama dari perangkat yang baru ditautkan tidak dianggap sebagai perubahan. Nilai yang sama dengan sebelumnya juga tidak memicu Event.
- Saat koneksi terputus, yang terpicu hanya [[^field|The connection is lost]], bukan [[^field|A device goes offline]] untuk setiap perangkat.
- Perubahan dari perangkat **tidak** memicu [[Docs/Modul Logic/Flow/Flow Block/Event/Table Row Event|Table Row Event]], walaupun nilainya tampil di Column Table. Gunakan Thing Event.

## Lihat Juga

- [[Docs/Modul Logic/Flow/Flow Block/Event/Thing Event|Thing Event]]
- [[Docs/Modul Developer/Connection/Contoh Penggunaan|Contoh Penggunaan Connection]]
- [[Docs/Dasar/Menghubungkan Event|Menghubungkan Event]]
