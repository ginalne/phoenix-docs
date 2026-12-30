---
    status: release
    title: "Antarmuka Page"
    description: Penjelasan antarmuka di halaman kerja komponen Page
    pageDecoration:
      tree:
        priority: 0
---
# Antarmuka Page

![[Docs/Modul Interface/Page/preview-page.png]]

Halaman kerja Page terdiri dari bilah navigasi di bagian atas dan isi Page di bagian bawah. Di akhir isi terdapat keterangan kapan dan oleh siapa Page terakhir disimpan.

### Bilah navigasi Page terdiri dari:

| Tombol | Fungsi |
| --- | --- |
| [[^button/edit|Edit]] | Mengubah atribut Page (Name dan Description). Lihat [[Docs/Modul Interface/Page/Mengubah|Mengubah Page]]. |
| [[^button/history|Versions]] | Membuka daftar versi. Lihat [[Docs/Modul Interface/Page/Versi|Versi Page]]. |
| [[^field|mode]] | Toggle untuk berpindah antara [[^value/radio|View]] dan [[^value/radio|Edit]]. |
| [[^button/save|Save]] | Menyimpan isi. Aktif ketika ada perubahan. |
| [[^button/refresh|Refresh]] | Memuat ulang isi dan menghitung ulang nilai langsung. |

>**note** Perbedaan tampilan mobile
> Pada layar kecil, sebagian tombol berada di dalam menu titik tiga.

### Mode View dan Edit

| Mode | Fungsi |
| --- | --- |
| [[^value/radio|View]] | Membaca Page. Nilai langsung dan tautan tampil sebagai hasil akhirnya. |
| [[^value/radio|Edit]] | Menulis isi Page. Teks berada di sisi kiri, hasilnya tampil di sisi kanan. |

![[Docs/Modul Interface/Page/edit-page.png|Mode Edit dengan teks di sisi kiri dan hasil di sisi kanan]]

Di atas teks terdapat tombol [[^button/empty|Insert live value]] dan satu tombol untuk setiap nilai langsung yang sudah ada. Lihat [[Docs/Modul Interface/Page/Nilai Langsung|Nilai Langsung]]. Di bawah teks terdapat bantuan singkat [[^field|How to show live values and links]].

### Interaksi Antarmuka Page

| Fungsi | Aksi |
| --- | --- |
| Menyimpan isi | Klik [[^button/save|Save]], atau tekan `Ctrl` + `S` (`Cmd` + `S` pada Mac) di mode Edit. |
| Membuka komponen yang ditautkan | Klik tautannya pada hasil. |
| Mengubah nilai langsung | Di mode Edit, klik tombol dengan nama nilainya di atas teks. |
