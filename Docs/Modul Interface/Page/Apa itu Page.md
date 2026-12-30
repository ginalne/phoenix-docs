---
    status: release
    title: "Apa itu Page?"
    description: Page adalah komponen modul Interface untuk menulis dokumen, seperti panduan dan laporan, dengan nilai yang selalu mengikuti data terbaru.
    pageDecoration:
      icon: '<svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" fill="#aaa" viewBox="0 0 16 16">
  <path d="M5 4a.5.5 0 0 0 0 1h6a.5.5 0 0 0 0-1zm-.5 2.5A.5.5 0 0 1 5 6h6a.5.5 0 0 1 0 1H5a.5.5 0 0 1-.5-.5M5 8a.5.5 0 0 0 0 1h6a.5.5 0 0 0 0-1zm0 2a.5.5 0 0 0 0 1h3a.5.5 0 0 0 0-1z"/>
  <path d="M2 2a2 2 0 0 1 2-2h8a2 2 0 0 1 2 2v12a2 2 0 0 1-2 2H4a2 2 0 0 1-2-2zm10-1H4a1 1 0 0 0-1 1v12a1 1 0 0 0 1 1h8a1 1 0 0 0 1-1V2a1 1 0 0 0-1-1"/>
</svg>'
      tree:
        priority: 6
---
# Apa itu Page?

>**note** Page merupakan salah satu komponen dalam modul [[Docs/Modul Interface/Pengenalan|Interface]] di Phoenix.

Page adalah komponen yang dapat digunakan untuk menulis dokumen di dalam Phoenix, misalnya panduan kerja, penjelasan data, atau laporan.

Berbeda dengan dokumen biasa, Page dapat menampilkan [[Docs/Modul Interface/Page/Nilai Langsung|nilai langsung]] dari [[Docs/Modul Data/Table/Apa itu Table|Table]] di tengah kalimat. Angka pada dokumen selalu mengikuti data terbaru tanpa Anda ubah satu per satu.

![[Docs/Modul Interface/Page/preview-page.png|Page berisi panduan kerja dengan nilai langsung dari Table Pesanan]]

## Mengapa Menggunakan Page?

- **Panduan berada di samping datanya.** Anggota membaca cara kerja dan membuka komponennya dari tempat yang sama.
- **Angka tidak pernah usang.** Nilai langsung dihitung ulang setiap kali Page dibuka.
- **Tidak perlu belajar bahasa baru.** Nilai langsung disusun dengan [[Docs/Tipe Data/Query]], sama seperti widget pada [[Docs/Modul Interface/Canvas/Apa itu Canvas|Canvas]].
- **Perubahan dapat ditelusuri.** Setiap penyimpanan menjadi [[Docs/Modul Interface/Page/Versi|versi]] yang dapat dibuka dan dikembalikan.
- **Dibaca juga oleh AI agent.** AI agent yang [[Docs/Modul Developer/Workspace/Menghubungkan AI|terhubung ke Workspace]] membaca Page untuk memahami cara kerja tim Anda.

## Memilih Page atau Canvas

Keduanya menampilkan data lewat Query, tetapi untuk kebutuhan yang berbeda.

| Kebutuhan | Pilih |
| --- | --- |
| Menjelaskan sesuatu dengan kalimat, langkah, dan daftar. | Page |
| Menulis laporan yang dibaca dari atas ke bawah. | Page |
| Memantau data lewat grafik, kartu, dan tabel dalam satu layar. | [[Docs/Modul Interface/Canvas/Apa itu Canvas|Canvas]] |
| Menyediakan tombol yang memulai [[Docs/Modul Logic/Flow/Apa itu Flow|Flow]]. | [[Docs/Modul Interface/Canvas/Apa itu Canvas|Canvas]] |

## Konsep Utama

| Istilah | Penjelasan |
| --- | --- |
| [[Docs/Modul Interface/Page/Menulis Isi|Isi]] | Teks Page yang ditulis dengan Markdown, yaitu tanda sederhana untuk judul, daftar, dan huruf tebal. |
| [[Docs/Modul Interface/Page/Nilai Langsung|Nilai langsung]] | Hasil Query yang tampil di dalam teks dan selalu mengikuti data terbaru. |
| [[Docs/Modul Interface/Page/Menulis Isi#Menautkan Komponen|Tautan komponen]] | Tautan di dalam teks yang membuka komponen lain dan mengikuti namanya. |
| [[Docs/Modul Interface/Page/Versi|Versi]] | Salinan isi Page yang dibuat setiap kali Anda menyimpan. |
| [[Docs/Tipe Data/Query]] | Tipe Data yang dipakai nilai langsung untuk mengambil, menyaring, dan meringkas data. |

## Mengelola Page

Berikut adalah halaman yang menjelaskan cara untuk mengelola Page:
1. [[Docs/Modul Interface/Page/Membuat Baru]] Page dalam halaman kerja.
2. [[Docs/Modul Interface/Page/Menulis Isi]] Page, termasuk menautkan komponen.
3. [[Docs/Modul Interface/Page/Nilai Langsung|Menampilkan nilai langsung]] dari Table.
4. [[Docs/Modul Interface/Page/Versi|Melihat dan mengembalikan versi]] sebelumnya.
5. [[Docs/Modul Interface/Page/Mengubah]] atribut Page seperti [[^field|Name]] dan [[^field|Description]].
6. [[Docs/Modul Interface/Page/Menghapus]] Page.

## Antarmuka

Penjelasan antarmuka Page lihat selengkapnya di [[Docs/Modul Interface/Page/Antarmuka|Antarmuka Page]].

## Hak Akses

Penjelasan hak akses Page lihat selengkapnya di [[Docs/Modul Interface/Page/Hak Akses|Hak Akses Page]].

## Praktik Terbaik

- **Satu Page untuk satu topik.** Page yang pendek lebih mudah dicari, baik oleh anggota maupun AI agent.
- **Isi [[^field|Description]].** Penjelasan singkat membantu orang lain mengetahui isi Page sebelum membukanya.
- **Pakai nilai langsung untuk angka yang berubah.** Angka yang diketik sendiri cepat usang.
- **Tautkan komponen yang disebut.** Pembaca langsung sampai ke Table atau Form yang dimaksud.
- **Klik [[^button/save|Save]] sebelum berpindah halaman.** Isi Page tidak tersimpan otomatis.

## Batasan dan Catatan

- Isi Page tidak tersimpan otomatis. Berbeda dengan Canvas, Anda perlu klik [[^button/save|Save]].
- Satu Page menampilkan paling banyak 50 nilai langsung, dan setiap tabel menampilkan paling banyak 100 baris.
- Pembaca hanya melihat nilai dan tautan dari komponen yang dapat dibukanya di [[Docs/Modul Developer/Workspace/Apa itu Workspace|Workspace]].
- Page tidak memiliki [[^button/publish|Publish]]. Untuk orang di luar Pro, [[Docs/Modul Developer/Workspace/Membagikan Workspace|bagikan Workspace]] yang memuat Page tersebut.
- [[Docs/Modul Data/Table/Column Sensitive|Column Sensitive]] tidak pernah tampil pada Page bagi tamu dan AI agent.

## TL:DR

- Page adalah komponen modul [[Docs/Modul Interface/Pengenalan|Interface]] untuk menulis dokumen dengan nilai yang mengikuti data terbaru.
- Pilih Page untuk dibaca, dan [[Docs/Modul Interface/Canvas/Apa itu Canvas|Canvas]] untuk dipantau.
- Tulis isinya di mode [[^value/radio|Edit]], lalu klik [[^button/save|Save]].
- Tambahkan angka dari Table lewat [[^button/empty|Insert live value]] dan susun dengan [[Docs/Tipe Data/Query]].
- Setiap penyimpanan menjadi [[Docs/Modul Interface/Page/Versi|versi]] yang dapat dikembalikan.
