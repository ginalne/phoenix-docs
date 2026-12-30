---
    status: release
    title: "Glossary Workspace"
    description: Penjelasan Glossary, daftar istilah Workspace yang dipakai anggota dan AI agent
    pageDecoration:
      tree:
        priority: 3.5
---
# Glossary Workspace

>**note** Glossary merupakan salah satu kemampuan komponen [[Docs/Modul Developer/Workspace/Apa itu Workspace|Workspace]] di Phoenix.

Glossary adalah daftar istilah, singkatan, dan aturan yang dipakai tim Anda di sebuah Workspace, beserta artinya. AI agent yang [[Docs/Modul Developer/Workspace/Menghubungkan AI|terhubung ke Workspace]] ikut membacanya, sehingga istilah seperti "pelanggan aktif" berarti sama bagi semua orang.

![[Docs/Modul Developer/Workspace/glossary-workspace.png|Glossary dengan dua istilah]]

## Menambahkan Istilah

1. Buka halaman kerja [[Docs/Modul Developer/Workspace/Apa itu Workspace|Workspace]]
2. Klik [[^button/glossary|Glossary]]
3. Isi [[^field|Word]] dengan istilahnya
4. Isi [[^field|Meaning]] dengan arti dan cara menghitungnya
5. Klik [[^button/empty|Add]]

## Mengubah dan Menghapus Istilah

| Tombol | Fungsi |
| --- | --- |
| [[^button/empty|Edit]] | Mengubah istilah atau artinya, lalu simpan dengan [[^button/empty|Save]]. |
| [[^button/empty|Remove]] | Menghapus istilah setelah Anda mengonfirmasi. Istilah yang dihapus tidak dapat dikembalikan. |

## Contoh Istilah

| Word | Meaning |
| --- | --- |
| Pelanggan aktif | Pelanggan yang memesan dalam 90 hari terakhir. Hitung dari Table Pesanan. |
| PSN | Awalan nomor pesanan, misalnya PSN-001. |
| Omzet | Jumlah Total dari pesanan dengan Status Selesai, tanpa ongkos kirim. |

## Praktik Terbaik

- **Tulis cara menghitungnya.** Sebutkan nama Table, Column, dan syaratnya agar AI agent menjawab dengan angka yang sama.
- **Mulai dari istilah yang sering ditanyakan**, misalnya singkatan dan status yang artinya khusus di tim Anda.
- **Pakai [[Docs/Modul Interface/Page/Apa itu Page|Page]] untuk penjelasan panjang.** Glossary cocok untuk satu istilah dengan satu arti.

## Batasan dan Catatan

- Setiap Workspace memiliki Glossary sendiri, paling banyak 500 istilah.
- [[^field|Word]] paling panjang 100 karakter dan tidak boleh sama dengan istilah lain di Workspace itu. [[^field|Meaning]] paling panjang 1000 karakter.
- Mengubah Glossary memerlukan [[Docs/Modul Developer/Workspace/Component Access|Component Access]] [[^field|Update]] pada Workspace.
- AI agent juga dapat menambahkan dan mengubah istilah bila aksesnya mengizinkan.
