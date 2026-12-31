---
    status: release
    title: "Contoh Penggunaan Space"
    description: "Penjelasan contoh penggunaan Space : Memantau Kondisi Unit Operasional di Area Gudang secara 3D"
    pageDecoration:
      tree:
        priority: -3
---
# Contoh Penggunaan Space

## Studi Kasus : Memantau Kondisi Unit Operasional di Area Gudang secara 3D

Tim operasional ingin melihat posisi dan kondisi seluruh unit di sebuah area gudang sekaligus, tanpa membaca baris demi baris di tabel. Dengan Space, data unit tampil sebagai objek 3D di dalam denah gudang, sehingga unit yang menumpuk atau bermasalah langsung terlihat dari sudut pandang mana pun.

## Komponen yang terlibat

| Komponen | Peran |
| --- | --- |
| [[^field/table|Data Unit]] | Menyimpan data setiap unit: identitas, posisi, dan status. |
| [[^field/model|Model Unit]] | Menyiapkan wujud dan logika unit, termasuk daftar Key. |
| [[^field/space|Denah Gudang]] | Menampilkan gedung dan unit dalam satu ruang 3D. |
| [[^field/tableview|Daftar Unit]] | Menampilkan data yang sama dalam bentuk tabel untuk dicek bersama. |

## Alur penggunaan
```mermaid
flowchart LR
  A["Table<br/>Data Unit"] -.->|"&nbsp;Table Output&nbsp;"| B["Space<br/>Object"]
  C["Model<br/>Model Unit"] -->|"&nbsp;Model&nbsp;"| B
  D["File 3D<br/>Gedung"] -->|"&nbsp;Upload&nbsp;"| E["Space<br/>Environment"]
  B --> F["View 3D"]
  E --> F
  B -.->|"&nbsp;Ubah di Panel Properti&nbsp;"| A
```

| Langkah | Komponen | Peran dalam alur | Hasil |
| --- | --- | --- | --- |
| 1 | [[^field/table|Data Unit]] | Menyiapkan data unit sebagai sumber. | Data riil siap dipakai. |
| 2 | [[Docs/Modul Developer/Model/Apa itu Model|Model]] | Menyiapkan wujud unit dan daftar Key. | Object memiliki wujud 3D. |
| 3 | [[Docs/Modul Interface/Space/Environment/Pengenalan|Environment]] | Meng-upload file 3D gedung. | Denah gudang tampil sebagai latar. |
| 4 | [[Docs/Modul Interface/Space/Object/Pengenalan|Object]] | Memilih [[^field|Model]] dan Table, lalu menentukan [[Docs/Tipe Data/Column]] untuk setiap Key. | Satu benda tampil untuk setiap unit dengan kondisi masing-masing. |
| 5 | [[Docs/Modul Interface/Space/Antarmuka#Panel Properti|Panel Properti]] | Memilih satu unit lalu mengubah nilainya. | Row unit pada sumber ikut diperbarui. |

## Hasil yang dirasakan

- Tim melihat sebaran dan kondisi seluruh unit dalam satu pandangan, lalu memutar dan memperbesar tampilan untuk memeriksa area tertentu.
- Perubahan status unit dari [[Docs/Modul Interface/Space/Antarmuka#Panel Properti|Panel Properti]] langsung tersimpan ke data sumber, sehingga [[Docs/Modul Interface/Table View/Apa itu Table View|Table View]] yang menampilkan data yang sama ikut menyesuaikan.
- Data yang sama bisa dibaca sebagai tabel maupun sebagai ruang, tergantung kebutuhan.

## Ide skenario lain

| Jenis nilai | Contoh integrasi |
| --- | --- |
| Lokasi aset | Object menampilkan setiap aset pada denah, dengan posisi dari Column bertipe [[Docs/Tipe Data/Complex]]. |
| Kondisi mesin | Object mengikuti [[Docs/Tipe Data/Thing|perangkat]] pada setiap mesin. Lihat [[Docs/Modul Developer/Model/Contoh Penggunaan|contoh kipas pendingin]]. |
| Lengan robot dan alat berat | Sendinya bergerak mengikuti mesin asli atau gerakan yang tersimpan. Lihat [[Docs/Modul Developer/Model/Menggerakkan Mesin]]. |
| Lampu setiap ruangan | Lampu menyala di denah dan dapat dikendalikan dari Space. Lihat [[Docs/Modul Interface/Space/Object/Menghubungkan ke Perangkat]]. |
| Tata ruang | Environment menampilkan bangunan atau perabot statis sebagai latar data yang dipantau. |

Dengan menggabungkan Environment dan Object, Space mengubah data tabel menjadi ruang yang dapat dijelajahi dan langsung terhubung dengan sumber datanya.

