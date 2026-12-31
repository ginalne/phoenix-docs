---
    status: release
    title: "Mengatur Key dan Behavior"
    description: Penjelasan cara membuat Model berubah mengikuti nilai, yaitu bersinar, berwarna, berputar, bergerak, dan bersuara
    pageDecoration:
      tree:
        priority: 7
---
# Mengatur Key dan Behavior

**Key** adalah hal yang dapat berubah, misalnya kecepatan kipas. **Behavior** adalah akibatnya, misalnya baling-baling berputar. Keduanya diatur di sisi kanan [[Docs/Modul Developer/Model/Antarmuka|halaman kerja Model]].

Untuk lengan robot, alat berat, dan mesin lain yang memiliki sendi, lanjutkan ke [[Docs/Modul Developer/Model/Menggerakkan Mesin]] setelah membaca halaman ini.

## Menambahkan Key

1. Pada bagian [[^field|Keys]], klik [[^button/empty|Add Key]]
2. Isi nama Key, misalnya `Speed`
3. Pilih jenis nilainya
4. Untuk [[^field|Number]], isi rentangnya pada [[^field|From]] dan [[^field|to]], serta [[^field|Unit]] bila ada
5. Isi [[^field|Without a value]], yaitu nilai yang dipakai bila Key tidak diisi di Space
6. Klik [[^button/empty|Save]]

![[Docs/Modul Developer/Model/key-model.png|Key bernama Level dengan rentang 0 sampai 100 %]]

| Jenis nilai | Cocok untuk | Dapat diisi oleh Column bertipe |
| --- | --- | --- |
| [[^field|On or off]] | Menyala, terbuka, berjalan | [[Docs/Tipe Data/Boolean]], [[Docs/Tipe Data/EnumData]], [[Docs/Tipe Data/Expression]] |
| [[^field|Number]] | Kecerahan, suhu, kecepatan, sudut | [[Docs/Tipe Data/Number]], [[Docs/Tipe Data/EnumData]], [[Docs/Tipe Data/Expression]] |
| [[^field|Color]] | Warna lampu atau warna benda | [[Docs/Tipe Data/Color]], [[Docs/Tipe Data/EnumData]] |
| [[^field|Text]] | Status, misalnya `rusak` | [[Docs/Tipe Data/String]], [[Docs/Tipe Data/Text]], [[Docs/Tipe Data/EnumData]], [[Docs/Tipe Data/Number]], [[Docs/Tipe Data/Expression]] |
| [[^field|Complex (x, y, z)]] | Tiga angka sekaligus, misalnya arah sebuah kamera | [[Docs/Tipe Data/Complex]] berformat [[Docs/Format Data/Complex/3D Vector|3D Vector]], [[Docs/Tipe Data/EnumData]] |
| [[^field|Array of numbers]] | Beberapa angka dalam satu sel, misalnya sudut semua sendi | [[Docs/Tipe Data/Array]], [[Docs/Tipe Data/EnumData]] |
| [[^field|Matrices]] | [[Docs/Modul Developer/Model/Menggerakkan Mesin#Menyimpan Pose|Pose]] atau [[Docs/Modul Developer/Model/Menggerakkan Mesin#Memutar Motion|gerakan]] sebuah mesin | [[Docs/Tipe Data/Matrices]], [[Docs/Tipe Data/EnumData]] |

- [[^field|On or off]], [[^field|Number]], dan [[^field|Text]] juga dapat diisi oleh nilai [[Docs/Tipe Data/Thing|perangkat]].
- Column [[Docs/Tipe Data/EnumData]] mengisi [[^field|Text]] dengan nama pilihannya. Untuk jenis lain, yang dipakai adalah nilai pilihan itu, misalnya warna atau pose, sehingga tim Anda cukup memilih dari daftar.
- Tanggal dan waktu tidak dapat menjadi Key. Buat Column [[Docs/Tipe Data/Expression]] yang mengubahnya menjadi ya atau tidak, misalnya "sudah lewat jatuh tempo".

>**note** Isi rentang dan satuan persen
> Bila satuan Key adalah `%` dan rentangnya diisi, Phoenix menyesuaikan nilai perangkat yang memakai rentang lain. Contohnya, perangkat yang melaporkan 0 sampai 255 tetap terbaca 0 sampai 100 %. Satuan lain dipakai apa adanya.

Nama `Name`, `Position`, `Rotation`, dan `Scale` tidak dapat dipakai untuk Key, karena setiap Object sudah memilikinya.

## Menambahkan Behavior

1. Pada bagian [[^field|Behaviors]], klik [[^button/empty|Add behavior]]
2. Pilih kapan Behavior terjadi dan Key-nya
3. Pilih bagian benda setelah kata [[^field|let]], atau klik [[^button/empty|Point]] lalu klik bagian itu pada pratinjau. Klik sekali lagi untuk memilih kelompok yang memuatnya
4. Pilih apa yang terjadi
5. Isi seberapa besar perubahannya
6. Klik [[^button/empty|Save]]

Setiap Behavior dapat dibaca sebagai satu kalimat, misalnya "While On is on, let Bulb shine light as strong as 1".

![[Docs/Modul Developer/Model/behaviors-model.png|Tiga Behavior yang mengatur cahaya bohlam]]

### Kapan Behavior Terjadi

| Pilihan | Artinya | Contoh |
| --- | --- | --- |
| [[^field|While]] | Selama syaratnya terpenuhi. | Selama suhu di atas 80, badan mesin menjadi merah. |
| [[^field|As far as]] | Mengikuti besarnya nilai, dari satu ujung ke ujung lain. | Makin tinggi Level, makin terang lampunya. |
| [[^field|When it changes]] | Satu kali, setiap nilainya berubah. | Bunyi bel terdengar saat pintu dibuka. |
| [[^field|As in]] | Mengambil sikap dari Key [[^field|Matrices]] atau [[^field|Complex (x, y, z)]]. | Lengan ekskavator mengikuti pose di Table. |
| [[^field|Along]] | Mengikuti gerakan dari Key [[^field|Matrices]]. | Lengan robot menjalankan programnya. |

Pada [[^field|As far as]], isi nilai di kedua ujung. Contohnya, `Level 0 % is 0` dan `Level 100 % is 1`. Nilai di luar rentang itu ditahan pada ujung terdekat.

Pada Key [[^field|Complex (x, y, z)]] dan [[^field|Array of numbers]], Anda juga dapat memilih satu angkanya, misalnya y atau angka ke-3. Angka itu lalu diikuti seperti [[^field|Number]] biasa.

### Apa yang Dapat Terjadi

| Pilihan | Akibat pada bagian | Diukur dalam |
| --- | --- | --- |
| [[^field|shine light]] | Menerangi benda di sekitarnya. | Kekuatan, atau warna |
| [[^field|glow]] | Tampak berpendar tanpa menerangi sekitarnya. | Kekuatan, atau warna |
| [[^field|get a color]] | Berganti warna. | Warna |
| [[^field|be visible]] | Tampil selama syaratnya terpenuhi. | - |
| [[^field|keep spinning]] | Terus berputar, misalnya kipas. | Derajat per detik |
| [[^field|swing back and forth]] | Berayun bolak-balik, misalnya kipas yang menoleh. | Derajat |
| [[^field|slide back and forth]] | Bergeser bolak-balik, misalnya meja mesin. | Satuan pada file 3D |
| [[^field|turn]] | Berputar ke sudut tertentu lalu diam, misalnya jarum atau engsel. | Derajat |
| [[^field|move]] | Bergeser, misalnya pintu geser. | Satuan pada file 3D |
| [[^field|change size]] | Membesar atau mengecil, misalnya isi tangki. | Kali ukuran asli |
| [[^field|play an animation]] | Memutar animasi yang ada di dalam file 3D. | - |
| [[^field|play a sound]] | Memutar suara yang Anda unggah. | Kali volume |

- Behavior yang berputar, berayun, bergeser, dan berubah ukuran memiliki arah: x, y, atau z. Arah mengikuti sumbu bagian itu sendiri, yang tampil saat bagian itu diklik: x merah, y hijau, dan z biru.
- Pada [[^field|swing back and forth]] dan [[^field|slide back and forth]], isi kedua ujungnya pada [[^field|between]] dan lama satu kali bolak-balik pada [[^field|there and back in]].
- Isi [[^field|blinking every]] agar [[^field|shine light]] atau [[^field|glow]] berkedip selama syaratnya terpenuhi. Paling cepat 0,4 detik, karena kedipan yang lebih cepat dapat membahayakan penderita epilepsi.
- Isi [[^field|at most]] untuk membatasi kecepatan [[^field|turn]] atau [[^field|move]], agar tidak terlihat lebih cepat dari mesin aslinya.
- Bila beberapa Behavior bersinar pada bagian yang sama, kekuatannya dikalikan. Karena itu lampu tetap gelap saat On mati, walaupun Level 100 %.
- Pada [[^field|play an animation]], [[^field|As far as]] menggeser animasi dari awal sampai akhir sesuai nilainya, sedangkan [[^field|While]] memutarnya berulang.

## Menambahkan Suara

1. Pada bagian [[^field|Sounds]], klik [[^button/empty|Upload sound]]. Bagian ini tampil setelah Model memiliki Key
2. Pilih file MP3, OGG, WAV, M4A, atau AAC, paling besar 5 MB
3. Tambahkan Behavior, pilih [[^field|play a sound]], lalu pilih suaranya
4. Klik [[^button/empty|Save]]

Suara terdengar di aplikasi orang yang membuka Space, bukan di perangkat. Suara mati sampai orang tersebut menyalakannya sendiri lewat [[^button/empty|Sound is off]].

## Mencoba Model

Gunakan panel [[^field|Try it out]] pada pratinjau. Ubah nilai setiap Key dan lihat akibatnya. Nilai percobaan tidak disimpan dan tidak dikirim ke perangkat mana pun.

Centang [[^field|As if the device is offline]] untuk melihat tampilannya saat perangkat tidak terhubung.

## Tampilan Saat Perangkat Tidak Terhubung

Phoenix membedakan hal yang sedang terjadi dari hal yang terakhir diketahui.

| Behavior | Saat perangkat tidak terhubung |
| --- | --- |
| Cahaya, pendar, putaran, ayunan, motion, animasi yang berulang, dan suara | Berhenti, karena belum tentu masih terjadi. |
| Warna, pose, sudut, posisi, dan ukuran | Tetap pada nilai terakhir. |

Benda juga menjadi abu-abu dan diberi tanda di atasnya, sehingga tidak disangka masih aktif. Bila Anda ingin menampilkan keadaan ini dengan cara sendiri, buat Key [[^field|On or off]] dan isi dengan [[^field|Is live]] di Space.

## Menghapus Key atau Behavior

1. Pada Key, klik [[^button/empty|Remove]]. Pada Behavior, klik tombol silang di kanan atasnya
2. Klik [[^button/empty|Save]]

Menghapus Key juga menghapus semua Behavior-nya.

>**warning** Key yang sedang dipakai Space
> Phoenix menampilkan Object dan Space yang memakai Key itu, lalu meminta Anda memilih [[^button/empty|Remove it]] atau [[^button/empty|Keep it]]. Setelah dihapus, bagian itu tidak lagi mengikuti datanya. Perangkat dan [[Docs/Tipe Data/Row]] tidak berubah.
