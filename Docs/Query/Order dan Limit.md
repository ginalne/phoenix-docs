---
    status: release
    title: "Query Order dan Limit"
    description: Penjelasan cara mengurutkan dan membatasi hasil Query
    pageDecoration:
      tree:
        priority: 0
---
# Query Order dan Limit

[[^field|Order]] mengurutkan hasil [[Docs/Tipe Data/Query]], sedangkan [[^field|Limit]] membatasi jumlahnya. Keduanya sering dipakai bersama, misalnya untuk menampilkan sepuluh pesanan terbaru.

## Mengurutkan dengan Order

1. Klik [[^button/nolabel/q]] untuk membuka [[^field|Query Configuration]].
2. Klik [[^button/add|Order]].
3. Pilih [[Docs/Tipe Data/Column]]. Bila Query memakai [[^field|Group]] atau [[^field|Aggregate]], pilihannya adalah hasil ringkasan.
4. Pilih arah pengurutan.

| Tipe data Column | Pilihan arah |
| --- | --- |
| Teks | [[^field|A to Z]] atau [[^field|Z to A]] |
| [[Docs/Tipe Data/Number]] | [[^field|Smallest to largest]] atau [[^field|Largest to smallest]] |
| Tanggal dan waktu | [[^field|Oldest to newest]] atau [[^field|Newest to oldest]] |
| [[Docs/Tipe Data/Boolean]] | [[^field|No to Yes]] atau [[^field|Yes to No]] |

Anda dapat menambahkan beberapa Order. Urutan nomor 1 dipakai lebih dulu, dan nomor berikutnya dipakai bila nilainya sama. Pilihan [[^field|Empty last]] dan [[^field|Empty first]] menentukan letak data yang tidak memiliki nilai.

## Membatasi dengan Limit

Isi [[^field|Limit]] dengan jumlah data yang ditampilkan. Biarkan kosong ([[^field|No limit]]) untuk menampilkan semuanya.

## Hal yang Perlu Diperhatikan

- Gunakan Limit bersama Order agar data yang tampil dapat dipastikan.
- Limit dihitung setelah [[Docs/Query/Filter/Operator|Filter]] dan Order.
- Mengklik judul Column pada Table mengubah urutan untuk pembacanya saja. Order pada Query tidak berubah.

## Lihat Juga

- [[Docs/Query/Output/Table|Query Table Output]]
- [[Docs/Query/Filter/Operator|Query Filter Operator]]
