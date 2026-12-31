---
    status: release
    title: "Space Object"
    description: Object menampilkan data dan perangkat sebagai benda 3D di Space, satu benda untuk setiap Row
    pageDecoration:
      tree:
        priority: 4
---
# Space Object

Object adalah data yang tampil sebagai benda 3D. Wujudnya berasal dari [[Docs/Modul Developer/Model/Apa itu Model|Model]], sedangkan nilainya berasal dari [[Docs/Tipe Data/Row]], [[Docs/Tipe Data/Thing|perangkat]], atau nilai tetap.

Satu Object dapat berupa satu benda saja, atau satu benda untuk setiap Row pada [[Docs/Modul Data/Table/Apa itu Table|Table]]. Row baru langsung tampil sebagai benda baru.

## Atribut

| Atribut | Tipe Data | Penjelasan |
| --- | --- | --- |
| [[^field|Name]] | [[Docs/Tipe Data/String]] | Nama Object. |
| [[^field|Description]] | [[Docs/Tipe Data/String]] | Keterangan Object. |
| [[^field|Model]] | - | [[Docs/Modul Developer/Model/Apa itu Model|Model]] yang menjadi wujud Object. |
| [[^field|One for every row of]] | [[Docs/Tipe Data/Table]] | Table sumber data. Kosongkan untuk satu benda saja. |
| [[^field|Only some rows]] | [[Docs/Tipe Data/Query]] | Memilih Row yang tampil. Hanya ada setelah Table dipilih. |
| [[^field|Position]] atau [[^field|Starts at]] | x, y, dan z | Letak benda. Bila memakai Table, ini adalah titik awal semua bendanya. |

## Pengisi Key

Setelah Model dipilih, bagian [[^field|What fills it]] menampilkan setiap [[Docs/Modul Developer/Model/Mengatur Key dan Behavior#Menambahkan Key|Key]] dan pilihan pengisinya.

| Pilihan | Hasilnya |
| --- | --- |
| [[^field|As in the Model]] | Memakai nilai bawaan Model. |
| [[^field|Always the same...]] | Satu nilai tetap untuk semua benda pada Object ini. |
| Properti pada kelompok [[^field|Device in]] ... | Nilai dari perangkat di Row tersebut, misalnya kecerahan lampu. Lihat [[Docs/Modul Interface/Space/Object/Menghubungkan ke Perangkat]]. |
| [[^field|Is live]] | Apakah perangkatnya sedang terhubung. Hanya untuk Key [[^field|On or off]]. |
| Nama pada kelompok [[^field|Column]] | Nilai dari sel di Row tersebut. Untuk Column [[Docs/Tipe Data/EnumData]], yang dipakai adalah nilai dari pilihannya, atau namanya bila Key bertipe [[^field|Text]]. |

Hanya pengisi dengan jenis nilai yang cocok yang tampil. Pengisi yang ditandai titik dipilih oleh Phoenix berdasarkan nama dan jenisnya, jadi periksa kembali sebelum menyimpan.

Nama dan letak setiap benda diisi dengan cara yang sama:

| Isian | Diisi oleh | Bila tidak diisi |
| --- | --- | --- |
| [[^field|Name]] | Column yang dapat dibaca sebagai teks, atau nama perangkat | Nama Object dan nomor Row. |
| [[^field|Position]] | Column [[Docs/Tipe Data/Complex]] | Benda berjajar, 10 per baris. |
| [[^field|Rotation]] | Column [[Docs/Tipe Data/Complex]], atau nilai tetap | Tidak diputar. |
| [[^field|Scale]] | Column [[Docs/Tipe Data/Complex]], atau nilai tetap | Sesuai ukuran Model. |

## Mengelola Object

1. [[Docs/Modul Interface/Space/Object/Menambahkan]]
2. [[Docs/Modul Interface/Space/Object/Menghubungkan ke Perangkat]]
3. [[Docs/Modul Interface/Space/Object/Mengubah]]
4. [[Docs/Modul Interface/Space/Object/Menghapus]]

## Batasan dan Catatan

- Satu Object menampilkan paling banyak 500 Row. Bila lebih, gunakan [[^field|Only some rows]].
- Query pada Object tidak dapat memakai pengelompokan atau perhitungan, karena setiap benda mewakili satu Row.
- Bila Query tidak lagi dapat dijalankan, misalnya karena Column-nya dihapus, hanya Object itu yang tidak tampil. Alasannya tertulis pada [[Docs/Modul Interface/Space/Antarmuka#Outliner|Outliner]].
