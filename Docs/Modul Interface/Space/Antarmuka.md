---
    status: release
    title: "Antarmuka Space"
    description: Penjelasan antarmuka di halaman kerja komponen Space
    pageDecoration:
      tree:
        priority: 5
---
# Antarmuka Space

![[Docs/Modul Interface/Space/preview-space.png|Halaman kerja Space dengan sebuah lampu tidak terhubung yang sedang dipilih]]

Halaman kerja Space terdiri dari bilah navigasi di bagian atas dan ruang 3D di bawahnya. Di atas ruang 3D terdapat Outliner di sisi kiri serta tombol dan Panel Properti di sisi kanan.

### Bilah navigasi Space terdiri dari:

| Tombol | Fungsi |
| --- | --- |
| [[^button/edit|Edit]] | Mengubah [[^field|Name]] dan [[^field|Description]] Space. |
| [[^button/refresh|Refresh]] | Memuat ulang seluruh Space, termasuk Object yang baru ditambahkan orang lain. |
| [[^field|Search Space Data...]] | Mencari benda pada Outliner berdasarkan namanya. |

## View 3D

View 3D menampilkan ruang dengan lantai berkotak. Satu kotak bernilai 1 satuan. Benda dari [[Docs/Modul Interface/Space/Object/Pengenalan|Object]] dan [[Docs/Modul Interface/Space/Environment/Pengenalan|Environment]] ditampilkan di sini.

Benda yang perangkatnya tidak terhubung menjadi abu-abu dan memiliki tanda di atasnya. Artinya sama dengan [[Docs/Tipe Data/Thing#Status Perangkat|status perangkat]] pada Table.

### Tombol di Kanan Atas

| Tombol | Fungsi |
| --- | --- |
| [[^button/empty|Move]], [[^button/empty|Turn]], [[^button/empty|Size]] | Menampilkan alat untuk menggeser, memutar, dan mengubah ukuran benda yang dipilih. Hanya tampil bila nilainya dapat diubah. |
| [[^button/empty|Sound is off]] | Menyalakan suara di aplikasi Anda. Hanya tampil bila ada Model yang memiliki suara. |
| [[^button/empty|See all]] | Mengatur pandangan agar semua benda terlihat. |
| [[^button/empty|Go to]] | Mendekatkan pandangan ke benda yang dipilih. |

### Interaksi Antarmuka Space

| Fungsi | Aksi |
| --- | --- |
| Memutar sudut pandang | Seret dengan klik kiri. |
| Menggeser tampilan | Seret dengan klik kanan, atau tahan tombol Shift lalu seret dengan klik kiri. |
| Memperbesar atau memperkecil tampilan | Putar roda mouse (*wheel*). |
| Melihat nama dan status benda | Arahkan kursor ke benda tersebut. |
| Memilih benda | Klik benda pada view 3D, atau klik namanya pada Outliner. Environment hanya dapat dipilih lewat Outliner. |
| Mendekat ke sebuah benda | Klik dua kali namanya pada Outliner. |
| Membuka menu | Klik kanan pada Outliner atau ruang 3D. |
| Batal memilih | Tekan Esc, atau klik ruang yang kosong. |

>**note** Tampilan di ponsel
> Outliner tertutup saat Space dibuka. Ketuk [[^button/empty|Show list]] untuk membukanya. Panel Properti berada di bagian bawah. Geser satu jari untuk memutar, geser dua jari untuk menggeser, dan cubit untuk memperbesar atau memperkecil.

## Outliner

Outliner adalah daftar isi Space di sisi kiri. Buka dan tutup dengan [[^button/empty|Show list]] dan [[^button/empty|Hide list]].

- Isi dikelompokkan menjadi [[^field|Environment]] dan [[^field|Objects]]. Angka di sampingnya adalah jumlahnya.
- Object yang memakai Table dapat dibuka untuk melihat satu baris per [[Docs/Tipe Data/Row]].
- Tanda di samping nama berarti perangkatnya tidak terhubung.
- Bila sebuah Object tidak dapat ditampilkan, alasannya tertulis di bawah namanya. Object lain tetap tampil.
- [[^button/empty|Add object]] dan [[^button/empty|Add environment]] berada di bagian bawah.

Setiap Object menampilkan paling banyak 100 nama. Gunakan [[^field|Search Space Data...]] untuk menemukan yang lain.

## Panel Properti

Panel Properti tampil di sisi kanan saat sebuah benda dipilih. Perubahan langsung diterapkan, tanpa tombol simpan.

| Bagian | Isi |
| --- | --- |
| Nama | Nama benda. Dapat diganti, kecuali bila nama setiap Row tidak berasal dari Column bertipe [[Docs/Tipe Data/String]]. |
| Perangkat dan status | Nama perangkat, modelnya, dan [[Docs/Tipe Data/Thing#Status Perangkat|statusnya]]. |
| Key | Nilai yang berbeda untuk setiap benda, dalam bentuk sakelar, penggeser, warna, teks, atau angka. Isi [[Docs/Tipe Data/Matrices]] dibuka dengan [[^button/empty|Edit]]. |
| [[^field|Position]], [[^field|Rotation (°)]], [[^field|Scale]] | Letak, arah, dan ukuran benda. |
| [[^field|All of]] ... | Pengaturan yang berlaku untuk semua benda pada Object tersebut: [[^button/empty|Edit object]], [[^button/empty|Delete]], [[^field|Starts at]], dan Key bernilai tetap. |

Akibat perubahan bergantung pada asal nilainya:

| Asal nilai | Yang berubah |
| --- | --- |
| Perangkat | Perangkat aslinya. Lihat [[Docs/Modul Interface/Space/Object/Menghubungkan ke Perangkat#Mengendalikan Perangkat|Mengendalikan Perangkat]]. |
| Column | [[Docs/Tipe Data/Row]] pada Table, sehingga terlihat juga di komponen lain. |
| Nilai tetap | Pengaturan Object di Space ini, untuk semua bendanya. |

Nilai yang tidak dapat diubah tampil pudar dengan alasannya, misalnya [[^field|Read only]] atau [[^field|Calculated]].

>**warning** Perubahan dapat memengaruhi data dan alat yang nyata
> Nilai dari Column tersimpan di Table, dan nilai dari perangkat mengubah alat aslinya. Keduanya hanya berhasil bila [[Docs/Modul Interface/Space/Hak Akses|hak akses]] mengizinkan.
