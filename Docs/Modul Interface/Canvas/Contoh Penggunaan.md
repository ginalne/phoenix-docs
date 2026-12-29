---
    status: release
    title: "Contoh Penggunaan Canvas"
    description: "Penjelasan contoh penggunaan Canvas : Dasbor Ringkasan Pesanan dan Rincian Satu Pesanan"
    pageDecoration:
      tree:
        priority: -3
---
# Contoh Penggunaan Canvas

## Studi Kasus : Dasbor Ringkasan Pesanan untuk Manajer

Manajer penjualan ingin melihat kondisi pesanan dalam satu halaman tanpa harus membuka Table satu per satu. Dengan Canvas, data pesanan yang sudah ada di [[Docs/Modul Data/Table/Apa itu Table|Table]] disajikan sebagai grafik dan tabel ringkas, lengkap dengan tombol untuk mengirim ringkasan ke sistem lain. Dasbor dibagikan sebagai tautan [[#Mempublikasikan Canvas|Publish]] sehingga manajer cukup membukanya dari peramban.

## Komponen yang terlibat

| Komponen                                | Peran                                                                                                                       |
| --------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| [[^field/table|Pesanan]]               | Data sumber pesanan yang dibaca widget melalui [[Docs/Tipe Data/Query]].                                                    |
| [[^field/canvas|Dasbor Pesanan]]       | Menyusun widget Text, Chart Pie, Chart Bar, dan Table dalam satu tampilan, serta widget Button untuk pengiriman.            |
| [[^field/flow|Kirim Ringkasan]]        | Menjalankan proses pengiriman ringkasan ketika Button ditekan.                                                              |

## Alur di Flow
```mermaid
flowchart LR
  A@{ shape: processes, label: "**Canvas**<br/>Button Kirim Ringkasan" } -.->|&nbsp;Event&nbsp;| B@{ shape: rounded, label: "**Pulser**" }
  B --> C@{ shape: rounded, label: "**HTTP Request**" }
  C --> D@{ shape: processes, label: "Sistem lain<br/>menerima ringkasan" }
  D --> E@{ shape: circle, label: "Selesai" }
```

| Langkah | Flow Block                                                                                         | Peran dalam alur                                    | Hasil                                    |
| ------- | -------------------------------------------------------------------------------------------------- | --------------------------------------------------- | ---------------------------------------- |
| 1       | [[Docs/Modul Logic/Flow/Flow Block/Event/Pulser|Pulser]]                                          | Menerima pemicu dari Button pada Canvas.            | Alur berjalan.                           |
| 2       | [[Docs/Modul Logic/Flow/Flow Block/Modular/HTTP Request|HTTP Request]]                            | Mengirim ringkasan pesanan ke sistem lain.          | Sistem lain menerima ringkasan.          |

## Hasil yang dirasakan

- Manajer melihat kondisi pesanan sekilas dalam satu halaman, tanpa membuka Table.
- Tampilan selalu mengikuti data terbaru karena widget membaca langsung dari data sumber.
- Ringkasan terkirim ke sistem lain hanya dengan satu tombol, tanpa kerja manual.
- Data pesanan tetap aman karena Canvas hanya menyajikan tampilan.

## Ide skenario lain

| Jenis nilai                   | Contoh integrasi                                                                                                                                                                 |
| ----------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Kartu detail dinamis          | Canvas dengan [[Docs/Modul Interface/Canvas/Parameter|Parameter]] untuk menampilkan desain menarik satu pesanan, lalu berganti ke pesanan lain hanya dengan mengubah nilainya.                         |
| Pemantauan proyek             | Widget Gantt, Timeline, dan Kanban dalam satu Canvas untuk melihat jadwal dan progres proyek sekaligus.                                                                          |
| Katalog dengan aksi           | Widget Gallery untuk katalog dan widget Button yang membuka komponen lain untuk memesan.                                                                                         |
| Laporan publik                | Canvas berisi grafik dan teks penjelasan yang dibagikan ke pihak luar melalui tautan [[#Mempublikasikan Canvas|Publish]].                                                       |

Dengan Canvas, data, logika, dan tampilan yang sudah ada di Phoenix tersambung dalam satu halaman visual yang mudah dibagikan.

## Studi Kasus : Rincian Satu Pesanan

Bagian pengiriman perlu melihat semua informasi satu pesanan sebelum barang dikirim: pelanggan, daftar item, total, dan status. Dengan [[Docs/Modul Interface/Canvas/Parameter|Parameter]], satu desain Canvas dipakai untuk semua pesanan.

### Parameter

| Name | Source | Isi |
| --- | --- | --- |
| `pesanan` | [[^field|Input, from the link or the person]] | Row dari Table pesanan. [[^field|Required]] dan [[^field|Show this Canvas in the right-click menu of a Row]] aktif. |
| `total` | [[^field|Query with one value]] | Jumlah harga dari Table item pesanan dengan Filter pesanan sama dengan `pesanan`. |
| `terlambat` | [[^field|Expression]] | `TODAY() > pesanan.Tenggat`. Pilihan [[^field|In the bar]] diatur ke [[^field|Hide]]. |

### Widget

| Widget | Pengaturan | Yang dilihat pembaca |
| --- | --- | --- |
| [[Docs/Modul Interface/Canvas/Widget/Basic/Text|Text]] | `Pesanan {pesanan.Nomor} untuk {pesanan.Pelanggan}` | Judul sesuai pesanan. |
| [[Docs/Modul Interface/Canvas/Widget/Basic/Text|Text]] | `Lewat jatuh tempo`, dengan [[^field|Visible]] berisi `terlambat` | Peringatan yang hanya tampil bila pesanan terlambat. |
| [[Docs/Modul Interface/Canvas/Widget/Interface/Table|Table]] | Item pesanan, dengan Filter pesanan sama dengan `pesanan` | Hanya item pesanan tersebut. |
| [[Docs/Modul Interface/Canvas/Widget/Basic/Text|Text]] | `Total {total}` | Total item pesanan. |
| [[Docs/Modul Interface/Canvas/Widget/Basic/Button|Button]] | [[^field|Open a Canvas]] ke Canvas pelanggan dengan Parameter `pelanggan` | Riwayat pelanggan dibuka dengan satu klik. |

### Membukanya

1. Buka Table pesanan.
2. Klik kanan sebuah pesanan ➜ [[^field|Open in]] ➜ pilih Canvas.
3. Pilih pesanan lain pada bilah Parameter bila perlu.

### Hasil yang dirasakan

- Satu desain melayani semua pesanan. Pesanan baru langsung dapat dibuka tanpa pekerjaan tambahan.
- Peringatan muncul sendiri ketika pesanan melewati jatuh tempo.
- Rincian satu pesanan dapat dikirim ke pelanggan lewat [[^field|Copy public link]] tanpa membuka pesanan lain. Lihat [[Docs/Modul Interface/Canvas/Mempublikasi#Membagikan Satu Row|Membagikan Satu Row]].
