---
    status: release
    title: "Menggerakkan Mesin"
    description: Panduan menggerakkan lengan robot, alat berat, dan mesin lain di Model, langsung dari perangkat atau dari gerakan yang tersimpan
    pageDecoration:
      tree:
        priority: 6.5
---
# Menggerakkan Mesin

Lengan robot, ekskavator, atau palang pintu bergerak pada **sendi**, yaitu titik tempat satu bagian berputar atau bergeser terhadap bagian lain. Halaman ini memandu Anda menggerakkan sendi tersebut di Model, lalu menghubungkannya dengan data atau perangkat.

![[Docs/Modul Developer/Model/machines-moving.gif|Lengan robot dan ekskavator yang bergerak di Space]]

## Memilih Cara

| Kebutuhan | Cara yang dipakai |
| --- | --- |
| Mengikuti mesin asli yang melaporkan sudut setiap sendinya | [[Docs/Modul Developer/Model/Menggerakkan Mesin#Mengikuti Sendi Perangkat|Satu Key untuk setiap sendi]] |
| Menyimpan satu sikap mesin secara utuh, misalnya posisi menggali | [[Docs/Modul Developer/Model/Menggerakkan Mesin#Menyimpan Pose|Pose]] dalam satu sel [[Docs/Tipe Data/Matrices]] |
| Memutar rangkaian gerakan yang sudah direkam atau disusun | [[Docs/Modul Developer/Model/Menggerakkan Mesin#Memutar Motion|Motion]] dalam satu sel [[Docs/Tipe Data/Matrices]] |
| Gerak sederhana yang berulang, misalnya kipas yang menoleh | [[^field|keep spinning]], [[^field|swing back and forth]], atau [[^field|slide back and forth]] di [[Docs/Modul Developer/Model/Mengatur Key dan Behavior#Apa yang Dapat Terjadi|daftar Behavior]] |

Untuk mengikuti langkah di halaman ini, Anda dapat memakai file contoh [robot-arm.glb](https://phoenix.ginalne.com/assets/docs/modul-developer/model/robot-arm.glb) dan [backhoe.glb](https://phoenix.ginalne.com/assets/docs/modul-developer/model/backhoe.glb).

## Mengikuti Sendi Perangkat

Gunakan cara ini bila perangkat melaporkan satu angka untuk setiap sendi.

1. [[Docs/Modul Developer/Model/Membuat Baru#Mengunggah File 3D|Unggah file 3D]] mesin
2. Klik lengan yang berputar pada pratinjau. Klik lagi sampai yang terpilih adalah seluruh lengan, misalnya `Upper arm`, bukan hanya `Upper arm 1`
3. Pada bagian [[^field|Keys]], klik [[^button/empty|Add turning part]]. Key bertipe [[^field|Number]] dan Behavior-nya dibuat sekaligus
4. Sesuaikan [[^field|From]] dan [[^field|to]] dengan batas putar sendi itu. Nilai awalnya -90 sampai 90 °
5. Geser nilainya pada [[^field|Try it out]]. Bila arah putarnya salah, ganti sumbu setelah kata [[^field|around]] pada Behavior
6. Ulangi untuk setiap sendi, lalu klik [[^button/empty|Save]]

Setelah Model [[Docs/Modul Interface/Space/Object/Menghubungkan ke Perangkat|ditempatkan di Space]], isi setiap Key dengan properti perangkat yang sesuai.

![[Docs/Modul Interface/Space/Object/robot-arm-space.png|Lengan robot di Space yang mengikuti lima properti perangkatnya]]

Selama mesin bergerak, Space memeriksa nilainya setiap detik. Sendi bergerak halus ke nilai yang baru, sehingga tidak tampak melompat.

>**note** Membatasi kecepatan sendi
> Isi [[^field|at most]] pada Behavior bila sendi tidak boleh terlihat lebih cepat dari mesin aslinya, misalnya 45 ° per detik. Bila dikosongkan, kecepatannya tidak dibatasi.

## Menyimpan Pose

Pose adalah sikap seluruh mesin pada satu saat. Semua sudutnya berada di satu sel [[Docs/Tipe Data/Matrices]], sehingga satu [[Docs/Tipe Data/Row]] dapat menyimpan satu sikap yang utuh.

### Menyiapkan Pose di Model

1. Unggah file 3D yang memiliki kerangka (*skeleton*). Phoenix mengenali tulangnya (*bone*) berdasarkan nama
2. Klik [[^button/empty|Add Key]], lalu pilih jenis [[^field|Matrices]]
3. Pada [[^field|Every row is]], pilih [[^field|a bone or part (pose)]]
4. Klik [[^button/empty|Add a row for each of 4 bones]]. Angkanya mengikuti jumlah tulang pada file Anda. Satu baris dan satu Behavior dibuat untuk setiap tulang
5. Pada [[^field|Try it out]], klik [[^button/empty|Edit]] dan ubah angkanya sampai mesin bergerak seperti yang Anda inginkan
6. Klik [[^button/empty|Save]]

![[Docs/Modul Developer/Model/pose-model.png|Mengisi pose ekskavator, satu baris untuk setiap tulang]]

Bila file tidak memiliki kerangka, tombol pada langkah 4 tidak tampil. Tambahkan satu Behavior untuk setiap bagian, lalu isi nomor barisnya setelah kata [[^field|row]].

### Susunan Angka Pose

Satu baris mewakili satu tulang atau bagian, sesuai nomor [[^field|row]] pada Behavior-nya.

| Kolom | Isi |
| --- | --- |
| 1, 2, 3 | Putaran terhadap sumbu x, y, dan z, dalam derajat. |
| 4, 5, 6 | Pergeseran ke arah x, y, dan z, dalam satuan file 3D. Boleh tidak ada, dan hanya dipakai oleh Behavior [[^field|move]]. |

Semua angka dihitung dari sikap asli di dalam file. Jadi, matriks yang seluruhnya 0 menampilkan mesin seperti di file.

Contoh berikut memutar kabin ekskavator 25 ° dan menekuk lengannya untuk menggali:

| Tulang | Baris pada sel |
| --- | --- |
| Swing | `0, 25, 0` |
| Boom | `0, 0, 15` |
| Arm | `0, 0, -10` |
| Bucket | `0, 0, -35` |

>**note** Sumbu mana yang membengkokkan lengan?
> Jawabannya bergantung pada file. Klik bagian itu pada pratinjau untuk melihat sumbunya: x merah, y hijau, dan z biru.

### Mengisi Pose dari Table

1. Tambahkan [[Docs/Tipe Data/Column]] bertipe [[Docs/Tipe Data/Matrices]] pada Table
2. Isi selnya dengan ukuran yang sama, misalnya 4 x 3 untuk empat tulang
3. Saat [[Docs/Modul Interface/Space/Object/Menambahkan|menambahkan Object di Space]], pilih Column itu sebagai pengisi Key

Mesin di Space langsung bergerak ke pose yang baru setiap kali isi sel berubah, baik oleh orang maupun oleh [[Docs/Modul Logic/Flow/Apa itu Flow|Flow]].

>**success** Memilih pose dari daftar
> Buat [[Docs/Modul Data/Enum/Apa itu Enum|Enum]] bertipe [[Docs/Tipe Data/Matrices]], misalnya dengan pilihan Menggali dan Membuang yang masing-masing berisi satu pose. Bila Key diisi oleh Column dari Enum itu, tim Anda cukup memilih nama posenya tanpa mengetik angka.

## Memutar Motion

Motion adalah gerakan yang berjalan mengikuti waktu, misalnya program sebuah lengan robot.

### Menyiapkan Motion di Model

1. Klik [[^button/empty|Add Key]], lalu pilih jenis [[^field|Matrices]]
2. Pada [[^field|Every row is]], pilih [[^field|a moment (motion)]]
3. Tambahkan satu Behavior untuk setiap sendi: pilih bagiannya, lalu isi nomor sendinya setelah kata [[^field|joint]]
4. Pada [[^field|Plays]], tentukan kapan gerakannya berjalan
5. Klik [[^button/empty|Edit]] pada [[^field|Without a value]] untuk mengisi gerakan bawaan
6. Klik [[^button/empty|Save]]

| Pilihan pada [[^field|Plays]] | Artinya |
| --- | --- |
| [[^field|once]] | Berjalan satu kali, lalu diam di sikap terakhir. |
| [[^field|again and again]] | Kembali ke awal setiap kali selesai. |
| [[^field|from the start]] | Berjalan begitu Space dibuka. |
| [[^field|while]] ... [[^field|is on]] | Berjalan selama sebuah Key [[^field|On or off]] menyala. Saat dimatikan, gerakan berhenti di tempat dan nanti dilanjutkan. |
| [[^field|as far as]] ... [[^field|goes]] | Mengikuti sebuah Key [[^field|Number]], misalnya persentase pekerjaan yang sudah selesai. |

### Susunan Angka Motion

Satu baris mewakili satu saat. Phoenix mengisi gerakan di antara dua baris secara halus.

| Kolom | Isi |
| --- | --- |
| 1 | Waktu dalam detik. Harus bertambah dari baris ke baris. |
| 2 | Nilai sendi 1, dalam derajat atau satuan file 3D. |
| 3 dan seterusnya | Nilai sendi 2, sendi 3, dan seterusnya. |

Contoh gerakan 6 detik untuk empat sendi:

| Saat | Baris pada sel |
| --- | --- |
| Mulai | `0, 0, 0, 0, 0` |
| Detik ke-2 | `2, 60, 40, 60, 40` |
| Detik ke-4 | `4, -60, 40, 60, 40` |
| Detik ke-6 | `6, 0, 0, 0, 0` |

Baris yang waktunya tidak bertambah dilewati. Selain [[^field|turn]] dan [[^field|move]], sendi pada motion juga dapat memakai [[^field|change size]] dan [[^field|be visible]].

Di Space, Key ini diisi dengan cara yang sama seperti [[Docs/Modul Developer/Model/Menggerakkan Mesin#Mengisi Pose dari Table|mengisi pose]]. Bila isi selnya berubah, gerakan yang baru dimulai dari awal.

>**success** Menyalin dari spreadsheet
> Salin baris dari spreadsheet, lalu tempel pada kotak pertama di jendela Matrices. Baris pertama yang hanya berisi kata dianggap judul dan dilewati.

## Memperbaiki Sendi dari File CAD

Pada file dari program CAD, setiap bagian sering berdiri sendiri. Akibatnya, lengan bawah tertinggal saat lengan atas berputar, atau bagian berputar di titik yang salah. Perbaiki tanpa mengubah file lewat [[^field|Joints]].

![[Docs/Modul Developer/Model/preview-model.png|Bagian Joints pada Model lengan robot dari file CAD]]

1. Klik bagian yang bermasalah pada pratinjau
2. Buka [[^field|Joints]], lalu klik [[^button/empty|Add joint]]
3. Pada [[^field|moves with]], pilih bagian yang diikutinya. Lengan bawah, misalnya, mengikuti lengan atas
4. Pada [[^field|and turns around]], pilih titik putarnya
5. Ulangi dari pangkal sampai ujung mesin, lalu klik [[^button/empty|Save]]

| Titik putar | Kapan dipakai |
| --- | --- |
| [[^field|its own origin]] | Titik pusat bagian itu sudah benar di dalam file. |
| [[^field|The center of]] sebuah bagian | Sendinya memiliki poros atau baut sebagai bagian tersendiri. |
| [[^field|a point in the file]] | Tidak ada bagian yang tepat, sehingga Anda mengisi x, y, dan z sendiri. |

>**note** Satu komponen terdiri dari banyak bagian kecil?
> Klik sekali lagi bagian yang sama pada pratinjau untuk memilih kelompok yang memuatnya.

## Saat Perangkat Tidak Terhubung

Mesin menjadi abu-abu dan memiliki tanda di atasnya. Motion berhenti di tempat, sedangkan pose dan sudut sendi tetap pada nilai terakhir yang diketahui. Coba tampilannya dengan [[^field|As if the device is offline]].

## Mencoba Tanpa Mesin Asli

Di halaman kerja Model, [[^field|Try it out]] sudah cukup untuk mencoba semua sendi.

Untuk mencoba sampai ke Space, pengelola server Phoenix dapat menjalankan lengan robot tiruan. Ganti `1` dengan nomor [[Docs/Modul Developer/Connection/Apa itu Connection|Connection]] yang dipakai:

```bash
php artisan thing:simulate 1 --as=arm
```

Perangkat tiruan ini memiliki properti `running`, `turntable`, `upper_arm`, `forearm`, `hand`, dan `gripper`.

## Batasan dan Catatan

- Satu sel [[Docs/Tipe Data/Matrices]] memuat paling banyak 255 baris dan 33 kolom, yaitu waktu dan 32 sendi pada motion.
- Matriks transformasi 4x4 tidak didukung. Gunakan derajat dan pergeseran seperti pada [[Docs/Modul Developer/Model/Menggerakkan Mesin#Susunan Angka Pose|Susunan Angka Pose]].
- [[Docs/Tipe Data/Matrices]] cocok untuk pose dan gerakan yang tersimpan. Untuk mesin yang sedang berjalan, gunakan satu Key untuk setiap sendi.
- Space menampilkan gerakan mesin, bukan mengatur keselamatannya. Yang tampil dapat tertinggal satu detik atau lebih dari mesin aslinya.

>**warning** Mengubah nilai sendi dapat menggerakkan mesin asli
> Bila properti perangkat dapat ditulis, menggeser nilainya pada [[Docs/Modul Interface/Space/Antarmuka#Panel Properti|Panel Properti]] mengirim permintaan ke mesin. Batasi [[Docs/Modul Interface/Space/Hak Akses|hak akses]]-nya, dan pastikan area di sekitar mesin aman.
