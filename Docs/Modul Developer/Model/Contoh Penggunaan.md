---
    status: release
    title: "Contoh Penggunaan Model"
    description: Contoh penggunaan Model untuk menampilkan putaran dan suhu mesin secara langsung
    pageDecoration:
      tree:
        priority: -3
---
# Contoh Penggunaan Model

## Studi Kasus : Melihat putaran dan suhu mesin dari satu ruang

Tim produksi memiliki beberapa kipas pendingin yang masing-masing melaporkan putaran dan suhunya. Angkanya sudah tercatat di Table, tetapi kipas yang terlalu panas baru diketahui setelah seseorang membaca barisnya. Dengan Model, setiap kipas berputar sesuai kecepatannya dan memerah saat panas.

## Komponen yang terlibat

| Komponen | Peran |
| --- | --- |
| [[^field/model|Kipas Pendingin]] | Model dengan bagian bernama Baling dan Rumah. |
| [[^field/table|Mesin]] | Table berisi satu Row per kipas, dengan Column [[Docs/Tipe Data/Thing]] untuk perangkatnya dan Column posisi bertipe [[Docs/Tipe Data/Complex]]. |
| [[^field|Perangkat Produksi]] | [[Docs/Modul Developer/Connection/Apa itu Connection|Connection]] yang menghubungkan Phoenix dengan semua kipas. |
| [[^field/space|Ruang Mesin]] | Space yang menampilkan semua kipas. |

## Menyiapkan Model

Buat tiga Key berikut.

| Key | Jenis | Rentang dan satuan |
| --- | --- | --- |
| Berjalan | [[^field|On or off]] | - |
| Putaran | [[^field|Number]] | 0 sampai 3000 rpm |
| Suhu | [[^field|Number]] | 20 sampai 90 °C |

Lalu buat Behavior-nya.

| Kapan | Bagian dan akibat | Isian |
| --- | --- | --- |
| [[^field|While]] Berjalan is on | Baling [[^field|keep spinning]] | 360 derajat per detik |
| [[^field|As far as]] Putaran goes | Baling [[^field|keep spinning]] | 0 rpm menjadi 0, 3000 rpm menjadi 720 |
| [[^field|As far as]] Suhu goes | Rumah [[^field|get a color]] | 20 °C biru, 90 °C merah |

Dengan dua Behavior pada Baling, Berjalan menentukan apakah kipas berputar, sedangkan Putaran menentukan kecepatannya. Kecepatan di layar sengaja lebih lambat dari aslinya agar perbedaannya mudah dilihat.

## Alur penggunaan

```mermaid
flowchart LR
    P["Kipas"] -->|"&nbsp;Putaran dan suhu&nbsp;"| C["Connection<br/>Perangkat Produksi"]
    C --> T["Table<br/>Mesin"]
    T -->|"&nbsp;Satu benda per Row&nbsp;"| S["Space<br/>Ruang Mesin"]
    M["Model<br/>Kipas Pendingin"] -->|"&nbsp;Wujud&nbsp;"| S
```

| Langkah | Halaman | Hasil |
| --- | --- | --- |
| 1 | [[Docs/Modul Developer/Model/Membuat Baru|Membuat Model]] | Kipas tampil pada pratinjau. |
| 2 | [[Docs/Modul Developer/Model/Mengatur Key dan Behavior|Mengatur Key dan Behavior]] | Kipas berputar dan berwarna saat dicoba. |
| 3 | [[Docs/Modul Interface/Space/Object/Menghubungkan ke Perangkat|Menghubungkan ke Perangkat]] | Satu kipas tampil untuk setiap Row dan mengikuti perangkatnya. |

## Hasil yang dirasakan

- Kipas yang berhenti atau terlalu panas langsung terlihat di antara yang lain.
- Kipas yang terputus menjadi abu-abu, sehingga tidak disangka masih berjalan.
- Mesin baru cukup ditambahkan sebagai Row. Kipasnya muncul sendiri di Space.

## Ide skenario lain

| Kebutuhan | Behavior yang dipakai |
| --- | --- |
| Pintu gudang yang terbuka | [[^field|While]] Terbuka is on, daun pintu [[^field|move]]. |
| Isi tangki | [[^field|As far as]] Isi goes, air [[^field|change size]] ke arah y. |
| Jarum tekanan | [[^field|As far as]] Tekanan goes, jarum [[^field|turn]]. |
| Palang parkir | [[^field|While]] Terbuka is on, palang [[^field|turn]] 90 derajat. |
| Kipas yang menoleh | [[^field|While]] Berjalan is on, kepala kipas [[^field|swing back and forth]]. |
| Lampu peringatan | [[^field|While]] Suhu is above 80, lampu [[^field|glow]] dengan [[^field|blinking every]] 1 detik. |
| Lengan robot yang mengikuti mesin aslinya | [[Docs/Modul Developer/Model/Menggerakkan Mesin#Mengikuti Sendi Perangkat|Satu Key untuk setiap sendi]]. |
| Peragaan cara kerja alat berat | [[Docs/Modul Developer/Model/Menggerakkan Mesin#Memutar Motion|Motion]] yang berjalan berulang. |
| Status pekerjaan dari Table | [[^field|While]] Status is `rusak`, badan mesin [[^field|get a color]]. |
| Bel saat ada tamu | [[^field|When it changes]], [[^field|play a sound]]. |

Satu kali menyiapkan Model, setiap mesin sejenis dapat dipantau dengan cara yang sama.
