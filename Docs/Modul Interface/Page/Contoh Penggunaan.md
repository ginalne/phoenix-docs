---
    status: release
    title: "Contoh Penggunaan Page"
    description: "Penjelasan contoh penggunaan Page : Panduan Menangani Pesanan"
    pageDecoration:
      tree:
        priority: -3
---
# Contoh Penggunaan Page

## Studi Kasus : Panduan Menangani Pesanan

Anggota baru di tim penjualan sering bertanya urutan menangani pesanan dan pesanan mana yang harus dikerjakan. Dengan Page, langkah kerja, tautan ke datanya, dan jumlah pesanan yang menunggu berada di satu tempat.

## Komponen yang terlibat

| Komponen | Peran |
| --- | --- |
| [[^field/table|Pesanan]] | Sumber data pesanan dengan [[^field/column|Status]] dan [[^field/column|Total]]. |
| [[^field/table|Pelanggan]] | Data yang dibuka dari tautan saat menghubungi pelanggan. |
| [[^field/page|Cara Menangani Pesanan]] | Panduan yang dibaca tim, lengkap dengan nilai langsung. |

## Menyusun Page

| Bagian | Cara membuatnya |
| --- | --- |
| Jumlah pesanan baru di kalimat pertama | [[^button/empty|Insert live value]], Table Pesanan, Aggregate [[^field|Count]] [[^field/column|ID]], Filter [[^field/column|Status]] sama dengan [[^value/enumdata|Baru]]. |
| Langkah kerja | Daftar bernomor yang [[Docs/Modul Interface/Page/Menulis Isi#Menautkan Komponen|menautkan]] Table Pesanan dan Pelanggan. |
| Ringkasan per status | [[^button/empty|Insert live value]], Table Pesanan, Group [[^field/column|Status]], Aggregate Count [[^field/column|ID]] dan [[^field|Sum]] [[^field/column|Total]]. |

![[Docs/Modul Interface/Page/preview-page.png|Hasil Page Cara Menangani Pesanan]]

## Hasil yang dirasakan

- Anggota baru bekerja dari satu halaman tanpa bertanya urutan langkahnya.
- Jumlah pesanan baru terlihat setiap kali panduan dibuka.
- AI agent yang terhubung mengikuti langkah yang sama saat diminta membantu.
- Perubahan aturan kerja tercatat di [[Docs/Modul Interface/Page/Versi|Versions]].

## Ide skenario lain

| Kebutuhan | Isi Page |
| --- | --- |
| Laporan bulanan | Penjelasan singkat dengan omzet per bulan dan daftar pelanggan terbesar. |
| Penjelasan data | Arti setiap Table dan aturan mengisinya, dengan tautan ke komponennya. |
| Catatan rapat | Keputusan rapat beserta angka yang menjadi dasarnya. |

Dengan Page, pengetahuan tim tersimpan di samping data yang dijelaskannya, bukan di dokumen terpisah yang mudah tertinggal.
