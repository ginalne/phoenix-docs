---
    status: release
    title: "Contoh Penggunaan Connection"
    description: Contoh penggunaan Connection untuk mencatat gangguan perangkat secara otomatis
    pageDecoration:
      tree:
        priority: -3
---
# Contoh Penggunaan Connection

## Studi Kasus : Mencatat gangguan saat sensor mati

Tim fasilitas memasang sensor suhu di setiap ruang penyimpanan. Bila sensor mati, tidak ada yang tahu sampai seseorang memeriksanya. Dengan Connection, Phoenix mengetahui saat perangkat terputus dan langsung menambahkan catatan gangguan ke daftar kerja tim.

## Komponen yang terlibat

| Komponen | Peran |
| --- | --- |
| [[^field|Perangkat Gudang]] | [[Docs/Modul Developer/Connection/Apa itu Connection|Connection]] yang menghubungkan Phoenix dengan semua sensor. |
| [[^field/table|Ruangan]] | Table berisi satu Row per ruangan, dengan Column [[Docs/Tipe Data/Thing]] untuk sensornya dan Column Suhu yang [[Docs/Modul Data/Table/Menghubungkan Column ke Perangkat|mengikuti sensor]]. |
| [[^field/table|Gangguan]] | Table daftar kerja tim, dengan Column Perangkat bertipe [[Docs/Tipe Data/String]]. |
| [[^field/flow|Catat Gangguan]] | [[Docs/Modul Logic/Flow/Apa itu Flow|Flow]] yang menambahkan Row ke Table Gangguan. |

## Alur di Flow

```mermaid
flowchart LR
    A@{ shape: database, label: "**Connection**<br/>Perangkat Gudang" } -.->|&nbsp;A device goes offline&nbsp;| B@{ shape: rounded, label: "**Thing Event**" }
    B -->|"&nbsp;**[String]**&nbsp;<br>Event ke Trigger"| C@{ shape: rounded, label: "**Add Row**" }
    C -->|"&nbsp;**[Row]**&nbsp;<br>New Row"| D@{ shape: rounded, label: "**TableData Setter**" }
    B -->|"&nbsp;**[String]**&nbsp;<br>Thing"| D
    D --> E@{ shape: circle, label: "Selesai" }
```

| Langkah | Flow Block | Peran dalam alur | Hasil |
| --- | --- | --- | --- |
| 1 | [[Docs/Modul Logic/Flow/Flow Block/Event/Thing Event|Thing Event]] | Terpicu saat sebuah sensor terputus. | Nama sensor tersedia pada [[^output|Thing]]. |
| 2 | [[Docs/Modul Logic/Flow/Flow Block/Data Table/Add Row|Add Row]] | Isi [[^input|Table]] dengan Gangguan, lalu hubungkan [[^output|Event]] dari Thing Event ke [[Docs/Modul Logic/Flow/Flow Block/Antarmuka#Trigger|Trigger]]-nya. | Row baru yang masih kosong. |
| 3 | [[Docs/Modul Logic/Flow/Flow Block/Data Table/TableData Setter|TableData Setter]] | Isi [[^input|Column]] dengan Perangkat, lalu hubungkan [[^output|New Row]] dan [[^output|Thing]]. | Nama sensor tertulis di daftar gangguan. |

Terakhir, buka Connection, klik [[^button/event|Event]], lalu pilih Thing Event tersebut pada [[^field|A device goes offline]]. Langkah lengkapnya ada di [[Docs/Modul Developer/Connection/Mengotomasi]].

## Hasil yang dirasakan

- Gangguan tercatat saat terjadi, bukan saat ditemukan.
- Tim bekerja dari satu daftar, tanpa memeriksa setiap ruangan.
- Riwayat suhu sebelum sensor mati tetap dapat dibuka dari sel Thing.

## Ide skenario lain

| Kebutuhan | Yang dipakai |
| --- | --- |
| Memberi tahu tim lewat aplikasi pesan | Ganti langkah 2 dan 3 dengan [[Docs/Modul Logic/Flow/Flow Block/Modular/API/HTTP Request|HTTP Request]]. |
| Menindaklanjuti suhu yang terlalu tinggi | [[^field|A value changes]], lalu periksa [[^output|Property]] dan [[^output|Value]] dengan [[Docs/Modul Logic/Flow/Flow Block/Operator/Boolean/If|If]]. |
| Mematikan semua lampu setiap malam | [[Docs/Modul Interface/Timeline/Timeline Event/Pengenalan|Timeline Event]] memicu Flow yang mengisi Column [[^field|Two-way (changes the device)]]. |
| Memantau banyak ruangan sekaligus | Tampilkan Column yang mengikuti perangkat pada [[Docs/Modul Interface/Canvas/Apa itu Canvas|Canvas]] atau [[Docs/Modul Interface/Table View/Apa itu Table View|Table View]]. |

Dengan perangkat dan pekerjaan tim di satu tempat, gangguan di lapangan langsung menjadi tugas yang dapat dikerjakan.
