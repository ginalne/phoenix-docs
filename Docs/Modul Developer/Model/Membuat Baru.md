---
    status: release
    title: "Membuat Model Baru"
    description: Penjelasan cara membuat komponen Model, mengunggah file 3D, dan memulai sebagai lampu
    pageDecoration:
      tree:
        priority: 8
---
# Membuat Model Baru

1. Buka folder tempat Model akan ditempatkan di [[Docs/Dasar/Antarmuka#Area Manajemen Folder|Area Manajemen Folder]]
2. Klik kanan ➜ [[^field/add|Add]] ➜ [[^field|Developer]] ➜ [[^field/model|Model]]
3. Isi [[^field|Name]] dan [[^field|Description]]
4. Klik [[^button|Create]]

>**success** Model berhasil dibuat
> Model yang baru masih berupa kotak. Langkah berikutnya adalah [[#Mengunggah File 3D]].

## Mengunggah File 3D

1. Pada bagian [[^field|3D file]], klik [[^button/empty|Upload file]]
2. Pilih file `.glb` dari komputer Anda. Bila belum memilikinya, lihat [[Docs/Modul Developer/Model/Menyiapkan File 3D]]
3. Tunggu sampai benda tampil di pratinjau

File tersimpan saat itu juga, tanpa klik [[^button/empty|Save]].

Di bawah nama file tertulis ukuran, jumlah segitiga (*triangles*), jumlah bagian, dan nama animasi di dalamnya.

### Menyesuaikan Ukuran dan Arah

Setiap program 3D memakai ukuran dan arah yang berbeda. Sesuaikan sekali di Model agar benda langsung pas di semua Space.

| Isian | Keterangan |
| --- | --- |
| [[^field|Size ×]] | Memperbesar atau memperkecil benda. Satu kotak pada lantai bernilai 1. |
| [[^field|Turn]] | Memutar benda terhadap sumbu x, y, dan z dalam derajat, misalnya bila benda tampil rebah. |

Bila benda terlalu besar atau terlalu kecil, muncul tombol [[^button/empty|Make it 1 unit]] yang menyesuaikan ukurannya secara otomatis. Klik [[^button/empty|Save]] setelah selesai.

## Memulai sebagai Lampu

Bila benda Anda sebuah lampu, Phoenix dapat menyiapkan semua Key dan Behavior-nya.

1. Klik bohlam pada pratinjau agar Phoenix tahu bagian mana yang bersinar. Lewati langkah ini bila bagian itu sudah bernama Bulb, Light, Lamp, atau LED
2. Pada bagian [[^field|Keys]], klik [[^button/empty|Start as a lamp]]
3. Coba nilainya pada [[^field|Try it out]]
4. Klik [[^button/empty|Save]]

| Key yang dibuat | Isi | Akibatnya |
| --- | --- | --- |
| [[^field|On]] | Menyala atau mati | Bohlam bersinar selama menyala. |
| [[^field|Level]] | 0 sampai 100 % | Seberapa terang sinarnya. |
| [[^field|Warmth]] | 2700 sampai 6500 K | Warna sinar, dari kuning hangat sampai putih. |

Bila file memiliki bagian bernama Shade, Cover, atau Diffuser, bagian itu ikut berpendar. Tombol ini hanya tampil selama Model belum memiliki Key.

>**success** Model siap dipakai
> Lanjutkan ke [[Docs/Modul Interface/Space/Object/Menambahkan]], atau tambahkan perubahan lain di [[Docs/Modul Developer/Model/Mengatur Key dan Behavior]].
