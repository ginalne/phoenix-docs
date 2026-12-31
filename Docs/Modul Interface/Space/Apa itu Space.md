---
    status: release
    title: "Apa itu Space?"
    description: Space adalah komponen untuk menaungi dan mengorganisasi data dalam bentuk 3D (tiga dimensi) sehingga data dan hubungan antar data dapat dijelajahi dari berbagai sudut pandang.
    pageDecoration:
      icon: '<svg xmlns="http://www.w3.org/2000/svg" height="20" width="20" fill="#aaa" viewBox="0 -960 960 960">
    <path d="M312-96q-33 0-52.5-19.5T240-168v-480q0-33 19.5-52.5T312-720h480q33 0 52.5 19.5T864-648v480q0 33-19.5 52.5T792-96H312Zm0-72h204v-132H312v132Zm276 0h204v-132H588v132ZM96-240v-552.45q0-32.55 19.5-52.05t52.05-19.5H720v72H168v552H96Zm216-132h204v-132H312v132Zm276 0h204v-132H588v132ZM312-576h480v-72H312v72Z"/>
  </svg>
  '
      tree:
        priority: 10
---
# Apa itu Space?

>**note** Space merupakan salah satu komponen dalam modul [[Docs/Modul Interface/Pengenalan|Interface]] di Phoenix.

Space adalah komponen yang menaungi dan mengorganisasi data dalam bentuk 3D (tiga dimensi).

Dengan Space, Anda dapat menampilkan data dan perangkat dalam ruang tiga dimensi dan menjelajahinya dari berbagai sudut pandang. Lampu yang menyala, kipas yang berputar, atau mesin yang terlalu panas langsung terlihat di tempatnya. Isi utama Space adalah [[Docs/Modul Interface/Space/Object/Pengenalan|Object]] untuk data dan perangkat yang tampil sebagai benda 3D, serta [[Docs/Modul Interface/Space/Environment/Pengenalan|Environment]] untuk benda statis seperti bangunan.

## Mengapa Menggunakan Space?

- **Melihat pola yang tersembunyi di tabel.** Data dan hubungan antar data ditampilkan dalam ruang 3D, sehingga keterkaitan yang sulit terlihat pada [[Docs/Tipe Data/Table]] menjadi lebih mudah dipahami.
- **Menjelajah dari berbagai sudut pandang.** Anda dapat memutar, menggeser, dan memperbesar tampilan untuk melihat data dari sisi mana pun.
- **Terhubung langsung dengan data riil.** [[Docs/Modul Interface/Space/Object/Pengenalan|Object]] memakai [[Docs/Tipe Data/Query|Query]] dengan kaidah Table Output, sehingga setiap [[Docs/Tipe Data/Row]] pada data sumber dapat tampil sebagai objek 3D.
- **Mengikuti perangkat secara langsung.** Object dapat mengikuti [[Docs/Tipe Data/Thing|perangkat]], misalnya lampu dan sensor, dan tampilannya diperbarui sendiri.
- **Ruang yang dapat dirancang sesuai kebutuhan.** [[Docs/Modul Interface/Space/Environment/Pengenalan|Environment]] dan [[Docs/Modul Interface/Space/Object/Pengenalan|Object]] dapat digabungkan dalam satu ruang untuk membentuk latar dan data yang dipantau.
- **Mengubah nilai langsung dari panel.** Lewat [[Docs/Modul Interface/Space/Antarmuka#Panel Properti|Panel Properti]], Anda dapat menyalakan lampu, menggeser benda, atau memperbarui [[Docs/Tipe Data/Row]].

## Konsep Utama

| Istilah | Penjelasan |
| --- | --- |
| [[Docs/Modul Interface/Space/Antarmuka#Outliner|Outliner]] | Daftar di sisi kiri halaman kerja yang mengelompokkan isi Space menjadi Environment dan Object beserta jumlahnya. |
| [[Docs/Modul Interface/Space/Object/Pengenalan|Object]] | Data yang tampil sebagai benda 3D, satu benda saja atau satu untuk setiap Row. |
| [[Docs/Modul Interface/Space/Environment/Pengenalan|Environment]] | Benda statis tanpa logika yang dibuat dari file 3D. |
| [[Docs/Modul Interface/Space/Weather/Pengenalan|Weather]] | Efek yang berlaku pada seluruh ruang 3D. Belum dapat ditambahkan pada v0.17. |
| [[Docs/Modul Developer/Model/Apa itu Model|Model]] | Komponen di modul Developer yang menyiapkan wujud Object dan cara benda itu berubah. |
| [[Docs/Modul Interface/Space/Object/Pengenalan#Pengisi Key|Key]] | Hal yang dapat berubah pada Model, diisi oleh nilai tetap, [[Docs/Tipe Data/Column]], atau perangkat. |
| [[Docs/Modul Interface/Space/Antarmuka#Panel Properti|Panel Properti]] | Panel di sisi kanan halaman kerja untuk melihat dan mengubah nilai benda yang dipilih. |
| [[Docs/Modul Developer/Workspace/Data Access|Data Access]] | Pengaturan di Workspace yang menentukan siapa yang dapat menambah, mengubah, dan menghapus isi Space. |

## Cara Kerja

Penjelasan cara kerja Space lihat selengkap nya di [[Docs/Modul Interface/Space/Cara Kerja|Cara Kerja Space]].

## Mengelola Space

Berikut adalah halaman yang menjelaskan cara untuk mengelola Space:

1. [[Docs/Modul Interface/Space/Membuat Baru]] Space dalam halaman kerja.
2. [[Docs/Modul Interface/Space/Mengubah]] Atribut Space seperti [[^field|Name]] dan [[^field|Description]].
3. [[Docs/Modul Interface/Space/Menghapus]] Space.
4. Mengelola isi Space seperti menambahkan, mengubah, atau menghapus Object dan Environment.

## Antarmuka

Penjelasan antarmuka lihat selengkapnya di [[Docs/Modul Interface/Space/Antarmuka|Antarmuka Space]].

## Mengelola Data

Isi Space dapat disesuaikan dengan kebutuhan Anda:

1. [[Docs/Modul Interface/Space/Object/Pengenalan|Object]], termasuk [[Docs/Modul Interface/Space/Object/Menghubungkan ke Perangkat|cara menghubungkannya ke perangkat]]
2. [[Docs/Modul Interface/Space/Environment/Pengenalan|Environment]]
3. [[Docs/Modul Interface/Space/Weather/Pengenalan|Weather]]

## Hak Akses

Penjelasan tentang pengelolaan Hak Akses dalam komponen Space lihat selengkapnya di [[Docs/Modul Interface/Space/Hak Akses]].

## Praktik Terbaik

- **Pisahkan benda tetap dan data yang berubah.** Gunakan [[Docs/Modul Interface/Space/Environment/Pengenalan|Environment]] untuk benda statis seperti bangunan, dan [[Docs/Modul Interface/Space/Object/Pengenalan|Object]] untuk data dan perangkat yang perlu dipantau.
- **Siapkan [[Docs/Modul Developer/Model/Apa itu Model|Model]] terlebih dahulu** sebelum membuat Object, karena daftar Key mengikuti Model yang dipilih.
- **Simpan letak benda di Table** dalam Column bertipe [[Docs/Tipe Data/Complex]], agar setiap benda dapat digeser dan letaknya tersimpan.
- **Periksa usulan Phoenix** saat menambahkan Object. Pengisi yang ditandai titik dipilih berdasarkan nama dan jenisnya.
- **Batasi [[Docs/Modul Developer/Workspace/Data Access|Data Access]]** bagi pengguna yang hanya perlu melihat, agar perangkat dan Row tidak berubah tanpa sengaja.
- **Mulai dari yang sederhana** dengan satu Object dan beberapa Row, lalu tambahkan Environment setelah ruang terasa pas.


## Batasan dan Catatan

- Satu Object menampilkan paling banyak 500 Row. Gunakan [[^field|Only some rows]] untuk memilih Row yang tampil.
- Paling banyak 8 lampu menerangi sekitarnya pada saat yang sama, yaitu yang paling terang dan paling dekat dengan pandangan. Lampu lain tetap berpendar.
- Nilai diperbarui setiap 5 detik selama halaman terbuka, dan lebih sering saat menunggu perangkat atau saat ada mesin yang bergerak.
- [[Docs/Modul Interface/Space/Environment/Pengenalan|Environment]] bersifat statis tanpa logika. Untuk benda yang berubah, gunakan [[Docs/Modul Interface/Space/Object/Pengenalan|Object]] dengan [[Docs/Modul Developer/Model/Apa itu Model|Model]].
- Perubahan perangkat yang tampil di Space tidak memulai [[Docs/Modul Logic/Flow/Apa itu Flow|Flow]]. Untuk itu, gunakan [[Docs/Modul Developer/Connection/Mengotomasi|Event pada Connection]].
- Satu pengaturan [[Docs/Modul Developer/Workspace/Data Access|Data Access]] di Workspace mewakili seluruh isi Space.
- Pilihan [[^field|Weather]] pada menu [[^field|Add]] belum berfungsi pada v0.17.


## TL:DR

- **Definisi:** Space menampilkan data dan perangkat sebagai benda 3D yang dapat dijelajahi.
- **Antarmuka:** view 3D di tengah, [[Docs/Modul Interface/Space/Antarmuka#Outliner|Outliner]] di kiri, dan [[Docs/Modul Interface/Space/Antarmuka#Panel Properti|Panel Properti]] di kanan. Putar dengan klik kiri, geser dengan klik kanan, dan perbesar dengan *wheel*.
- **Membangun:** klik [[^button/empty|Add object]] atau [[^button/empty|Add environment]] pada Outliner.
- **Mengisi data:** pilih [[Docs/Modul Developer/Model/Apa itu Model|Model]] dan Table, lalu tentukan Column atau perangkat yang mengisi setiap Key.
- **Mengendalikan:** klik benda, lalu ubah nilainya pada panel. Lampu baru berubah setelah perangkat mengonfirmasi.
- **Hati-hati:** nilai yang berasal dari Column mengubah Row, sedangkan nilai yang berasal dari perangkat mengubah perangkat aslinya.
