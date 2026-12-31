---
    status: release
    title: Thing Event
    description: Flow Block Event yang terpicu ketika nilai perangkat berubah, perangkat menyala atau mati, dan koneksinya terputus atau pulih.
    pageDecoration:
      icon: zap
      tree:
        priority: 0
---
# Thing Event

>**note** Thing Event merupakan salah satu [[Docs/Modul Logic/Flow/Flow Block/Event/Pengenalan|Flow Block Event]] dalam komponen [[Docs/Modul Logic/Flow/Apa itu Flow|Flow]] di Phoenix.

Thing Event adalah Flow Block Event yang memulai alur ketika sesuatu terjadi pada perangkat yang tertaut sebagai [[Docs/Tipe Data/Thing]], atau pada [[Docs/Modul Developer/Connection/Apa itu Connection|Connection]] yang menghubungkannya. Contohnya suhu berubah, lampu kehilangan koneksi, atau Phoenix terputus dari broker.

Dengan satu block ini, Anda dapat mengirim peringatan, membuat tugas perbaikan, atau mengatur perangkat lain tanpa menunggu seseorang melihat layar.

<!--
  * [TODO] Tambahkan gambar Thing Event Block pada Blueprint: Docs/Modul Logic/Flow/Flow Block/Event/thing-event.png
-->

## Kapan Thing Event Terpicu

Peristiwa dipilih pada dialog Event di halaman kerja Connection.

| Peristiwa pada Connection | Terjadi ketika | Nilai [[^output|Event]] |
| --- | --- | --- |
| [[^field|A value changes]] | Nilai sebuah properti berubah. | [[^value/string|change]] |
| [[^field|A device comes online]] | Perangkat yang tadinya mati terhubung kembali. | [[^value/string|online]] |
| [[^field|A device goes offline]] | Perangkat mati atau kehilangan koneksi. | [[^value/string|offline]] |
| [[^field|The connection works again]] | Phoenix terhubung kembali ke broker. | [[^value/string|up]] |
| [[^field|The connection is lost]] | Phoenix terputus dari broker. | [[^value/string|down]] |

```mermaid
flowchart LR
    A@{ shape: database, label: "**Connection**<br/>Nama Connection" } -.->|&nbsp;Nilai atau status berubah&nbsp;| B@{ shape: rounded, label: "**Thing Event**" }
    B -->|"&nbsp;**[Row]**&nbsp;"| C@{ shape: processes, label: "Block selanjutnya<br/>menerima data" }
    B -->|"&nbsp;**[String]**&nbsp;<br>Property"| C
    B -->|"&nbsp;**[Mixed]**&nbsp;<br>Value"| C
```

>**note** Hanya perubahan yang memicu Thing Event
> Perangkat yang mengirim nilai yang sama berulang kali tidak memicu Thing Event. Nilai dan status pertama dari perangkat yang baru ditautkan juga tidak dianggap sebagai perubahan.

## Output

Thing Event tidak memiliki input koneksi maupun Control. Block ini memiliki enam output di sisi kanan.

| Output | Tipe Data | Penjelasan |
| --- | --- | --- |
| [[^output|Event]] | [[Docs/Tipe Data/String]] | Jenis peristiwa, sesuai tabel di atas. |
| [[^output|Row]] | [[Docs/Tipe Data/Row]] | Row pada [[Docs/Modul Data/Table/Apa itu Table|Table]] yang memuat perangkat tersebut. |
| [[^output|Thing]] | [[Docs/Tipe Data/String]] | Nama perangkat. |
| [[^output|Property]] | [[Docs/Tipe Data/String]] | Nama properti yang berubah, misalnya [[^value/string|temperature]]. |
| [[^output|Value]] | [[Docs/Tipe Data/Boolean]], [[Docs/Tipe Data/Number]], atau [[Docs/Tipe Data/String]] | Nilai yang baru. Tipenya mengikuti properti perangkat. |
| [[^output|Connection]] | [[Docs/Tipe Data/String]] | Nama Connection. |

### Isi Output Berdasarkan Event

Tanda `-` berarti output tersebut tidak meneruskan aliran, sehingga block yang terhubung padanya tidak dijalankan. Selengkapnya lihat [[Docs/Modul Logic/Flow/Flow Block/Antarmuka#Output|aturan Output Flow Block]].

| Nilai [[^output|Event]] | [[^output|Row]] dan [[^output|Thing]] | [[^output|Property]] | [[^output|Value]] |
| --- | --- | --- | --- |
| [[^value/string|change]] | Perangkat yang nilainya berubah | Properti yang berubah | Nilai yang baru |
| [[^value/string|online]] | Perangkat yang terhubung | - | [[^value/boolean/true]] |
| [[^value/string|offline]] | Perangkat yang terputus | - | [[^value/boolean/false]] |
| [[^value/string|up]] | - | - | [[^value/boolean/true]] |
| [[^value/string|down]] | - | - | [[^value/boolean/false]] |

[[^output|Row]] juga tidak meneruskan aliran bila perangkat ditautkan di luar Table, misalnya pada [[Docs/Modul Data/Variable/Apa itu Variable|Variable]].

## Menggunakan Thing Event

1. Klik kanan pada bagian kosong Blueprint ➜ [[^field/add|Add]] ➜ [[^field|Event]] ➜ [[^field|Thing Event]].
2. Buka halaman kerja [[Docs/Modul Developer/Connection/Apa itu Connection|Connection]], klik [[^button/event|Event]], lalu pilih Thing Event tersebut pada peristiwa yang ingin ditangani. Langkah lengkap ada di [[Docs/Modul Developer/Connection/Mengotomasi|Mengotomasi Connection]].
3. Hubungkan output yang dibutuhkan ke input block berikutnya. Langkah lengkap ada di [[Docs/Modul Logic/Flow/Flow Block/Menghubungkan Koneksi|Menghubungkan Koneksi]].

Satu Thing Event dapat dipilih untuk beberapa peristiwa. Gunakan [[^output|Event]] untuk membedakannya.

>**note** Memakai Event dan Function Access
> Menghubungkan Event dari komponen dibatasi Function Access [[^field|Modify Event]] di Workspace. Selengkapnya lihat [[Docs/Modul Developer/Workspace/Function Access|Function Access]].

## Contoh Penggunaan

Contoh berikut memakai Table ruangan, dengan satu sensor suhu dan satu kipas di setiap Row.

### Peringatan ketika suhu terlalu tinggi

| Peristiwa | [[^output|Thing]] | [[^output|Property]] | [[^output|Value]] |
| --- | --- | --- | --- |
| Suhu berubah dari 29 menjadi 31 | [[^value/string|Sensor Gudang]] | [[^value/string|temperature]] | [[^value/number|31]] |
| Kelembapan berubah pada sensor yang sama | [[^value/string|Sensor Gudang]] | [[^value/string|humidity]] | [[^value/number|60]] |

Kedua perubahan masuk ke alur yang sama. Karena itu, periksa [[^output|Property]] terlebih dahulu dengan [[Docs/Modul Logic/Flow/Flow Block/Operator/Boolean/If|If Block]], lalu bandingkan [[^output|Value]] dengan batasnya.

### Menyalakan kipas di ruangan yang sama

Hubungkan [[^output|Row]] ke [[Docs/Modul Logic/Flow/Flow Block/Data Table/TableData Setter|TableData Setter Block]], lalu pilih Column kipas yang diatur [[^field|Two-way (changes the device)]]. Kipas di ruangan yang memicu alur akan menyala. Lihat [[Docs/Modul Data/Table/Menghubungkan Column ke Perangkat]].

### Mencatat perangkat yang terputus

| Peristiwa | [[^output|Event]] | [[^output|Thing]] | [[^output|Value]] |
| --- | --- | --- | --- |
| Sensor kehilangan daya | [[^value/string|offline]] | [[^value/string|Sensor Gudang]] | [[^value/boolean/false]] |

Contoh lengkapnya ada di [[Docs/Modul Developer/Connection/Contoh Penggunaan|Contoh Penggunaan Connection]].

## Batasan dan Catatan

- Perubahan dari perangkat tidak memicu [[Docs/Modul Logic/Flow/Flow Block/Event/Table Row Event|Table Row Event]], walaupun nilainya tampil di Table.
- Saat Phoenix terputus dari broker, hanya `down` yang terpicu, bukan `offline` untuk setiap perangkat.
- Perangkat yang diubah oleh Flow akan melaporkan nilai barunya, dan laporan itu memicu `change`. Pastikan alur Anda tidak mengubah properti yang memicunya sendiri, agar tidak berulang terus-menerus.
- Bila satu perangkat ditautkan di beberapa sel, setiap sel adalah Thing tersendiri dan memicu Event masing-masing.

## Lihat Juga

- [[Docs/Modul Logic/Flow/Flow Block/Event/Pengenalan|Flow Block Event]]
- [[Docs/Modul Developer/Connection/Mengotomasi|Mengotomasi Connection]]
- [[Docs/Tipe Data/Thing]]
- [[Docs/Modul Logic/Flow/Flow Activity|Flow Activity]]
