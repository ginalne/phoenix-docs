---
    status: release
    title: "Column Sensitive"
    description: Penjelasan cara menandai Column berisi data pribadi atau rahasia agar tidak terlihat oleh AI agent dan tamu
    pageDecoration:
      tree:
        priority: 3.5
---
# Column Sensitive

Tandai [[Docs/Tipe Data/Column]] sebagai Sensitive bila isinya pribadi atau rahasia, misalnya nomor telepon, alamat, atau gaji. AI agent dan tamu tidak melihat isinya, sedangkan anggota tetap bekerja seperti biasa.

![[Docs/Modul Data/Table/sensitive-column.png|Column Nomor Telepon ditandai Sensitive]]

## Menandai Column

1. Buka halaman kerja [[Docs/Modul Data/Table/Apa itu Table|Table]]
2. Klik [[^button/edit|Edit]]
3. Centang [[^field|Sensitive]] pada Column yang diinginkan
4. Klik [[^button|Update]]

Anda juga dapat mencentangnya saat [[Docs/Modul Data/Table/Membuat Baru|membuat Table]]. Hapus centang dengan langkah yang sama bila isinya boleh dilihat.

## Siapa yang Melihat Isinya

| Pembaca | Yang terlihat |
| --- | --- |
| Anggota Pro | Isi Column, sesuai hak akses [[Docs/Modul Developer/Workspace/Apa itu Workspace|Workspace]]. |
| AI agent milik anggota | [[^field|(hidden)]], kecuali koneksinya mengaktifkan [[^field|Also show values of columns marked as sensitive]]. Lihat [[Docs/Modul Developer/Workspace/Menghubungkan AI|Menghubungkan AI]]. |
| Tamu dari [[Docs/Modul Developer/Workspace/Membagikan Workspace|tautan Workspace]] dan AI agent miliknya | Selalu [[^field|(hidden)]]. |

>**warning** Tautan Publish tetap menampilkan isinya
> [[Docs/Modul Data/Table/Mempublikasi|Table]] dan [[Docs/Modul Interface/Canvas/Mempublikasi|Canvas]] yang dipublikasikan tetap menampilkan isi Column Sensitive kepada siapa pun yang memiliki tautan. Pada Canvas, Phoenix memberi peringatan di konfigurasi Publish, tetapi tidak menghentikannya. Keluarkan Column tersebut dari Query sebelum mempublikasikan.

## Batasan dan Catatan

- Tanda Sensitive tidak menyembunyikan isi Column dari anggota. Untuk itu, atur [[Docs/Modul Developer/Workspace/Component Access|Component Access]] Table.
- AI agent dapat memasang tanda Sensitive, tetapi tidak dapat melepasnya.
- Bila Alias ditandai Sensitive, isinya tidak dipakai sebagai nama Row bagi AI agent dan tamu.
- [[Docs/Modul Interface/Page/Nilai Langsung|Nilai langsung]] pada Page yang memakai Column Sensitive tidak tampil bagi tamu dan AI agent.
