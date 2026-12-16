---
    status: draft
    title: "Mulai Membangun"
    description: "Cara membuka Pro di Phoenix, lalu membuat Folder, Table, dan data pertama Anda."
    pageDecoration:
      icon: x
      tree:
        priority: 0
    tags:
      draft
---
# Mulai Membangun

>**note** Halaman ini adalah tahap terakhir inisialisasi. Pastikan Pro Anda sudah [[Docs/Inisialisasi/4 - Menghubungkan Pro|terhubung ke Phoenix]].

Anda akan membuka [[Docs/Dasar/Apa itu Pro|Pro]], lalu membuat satu [[Docs/Dasar/Apa itu Folder|Folder]] dan satu [[Docs/Modul Data/Table/Apa itu Table|Table]] berisi data. Contohnya memakai daftar pesanan sebuah toko, silakan ganti dengan kebutuhan Anda.

## Langkah 1: Membuka Pro

![[Docs/Inisialisasi/daftar-pro-phoenix.png|Daftar Pro di halaman utama Phoenix]]

1. Buka [halaman utama Phoenix](https://phoenix.ginalne.com).
2. Klik [[^button|Log in to Ginalne]] jika Anda belum masuk.
3. Klik nama Pro di [[^field|Your Pro List]].

Jika Anda hanya memiliki satu Pro, Phoenix dapat langsung membukanya setelah Anda masuk. Klik ikon bintang di samping nama Pro untuk menandainya sebagai favorit.

## Langkah 2: Mengenal Tampilan Awal

![[Docs/Inisialisasi/tampilan-awal-pro.png|Tampilan awal Pro yang baru terhubung]]

Saat Pro terbuka, Anda akan menemukan:

| Bagian | Isi |
| --- | --- |
| [[Docs/Dasar/Antarmuka#Bilah Navigasi|Bilah navigasi]] | Nama Pro yang sedang dibuka dan akun Anda. |
| [[Docs/Dasar/Antarmuka#Area Manajemen Folder|Area Manajemen Folder]] | Daftar folder dan komponen. Pada Pro baru, isinya [[^field/group|Administrator]], [[^field/workspace|Origin]], dan [[^field/variable|Variable]]. |
| [[Docs/Dasar/Antarmuka#Halaman Kerja|Halaman Kerja]] | Pintasan untuk membuat [[Docs/Dasar/Apa itu Komponen|komponen]], dan tempat komponen tampil ketika dibuka. |

[[^field/group|Administrator]] adalah [[Docs/Modul Developer/Group/Apa itu Group|Group]] pertama Anda, sedangkan [[^field/workspace|Origin]] adalah [[Docs/Modul Developer/Workspace/Apa itu Workspace|Workspace]] pertama Anda. Keduanya mengatur hak akses. [[^field/variable|Variable]] adalah [[Docs/Modul Data/Variable/Apa itu Variable|komponen]] untuk menyimpan nilai yang dapat dirujuk dari komponen lain. Ketiganya boleh dibiarkan dahulu.

## Langkah 3: Membuat Folder Pertama

1. Klik kanan pada area kosong di [[Docs/Dasar/Antarmuka#Area Manajemen Folder|Area Manajemen Folder]].
2. Pilih [[^field/add|New Folder]].
3. Isi [[^field|Name]], misalnya `Penjualan`.
4. Klik [[^button|Create]].

Saran menyusun folder ada di [[Docs/Dasar/Merancang Struktur Folder]].

## Langkah 4: Membuat Table Pertama

![[Docs/Inisialisasi/menu-menambahkan-table.png|Menu untuk menambahkan Table di dalam folder]]

1. Klik kanan folder yang baru dibuat ➜ [[^field/add|Add]] ➜ [[^field|Data]] ➜ [[^field/table|Table]].
2. Isi [[^field|Name]], misalnya `Pesanan`, dan [[^field|Description]].
3. Klik [[^button/add|Add Column]] untuk setiap [[Docs/Tipe Data/Column|Column]] yang dibutuhkan.
4. Isi nama Column, lalu pilih formatnya dari daftar [[^field|Select Data Format...]]
5. Klik ikon bintang di kolom [[^field|Alias]] pada satu Column.
6. Klik [[^button|Create]].

![[Docs/Inisialisasi/membuat-table-pertama.png|Contoh isian Table Pesanan]]

| Contoh Column | Format | Alias |
| --- | --- | --- |
| [[^field/column|Nama Produk]] | [[Docs/Format Data/String/Short Text|Short Text]] | Ya |
| [[^field/column|Jumlah]] | [[Docs/Format Data/Number/Integer|Integer]] | Tidak |

Alias adalah Column yang mewakili sebuah [[Docs/Tipe Data/Row|Row]] ketika dirujuk dari tempat lain. Aturan lengkapnya ada di [[Docs/Modul Data/Table/Membuat Baru]].

## Langkah 5: Menambahkan Data

![[Docs/Inisialisasi/table-pertama.png|Table Pesanan dengan satu Row]]

Table langsung terbuka setelah dibuat.

1. Klik [[^button/add|Add Row]].
2. Isi setiap Column, misalnya [[^value/string|Kopi Arabika]] dan [[^value/number|10]].
3. Klik [[^button/save|Save]].

>**success** Table pertama Anda sudah berisi data
> Data ini dapat ditampilkan, diisi lewat formulir, dan diolah secara otomatis oleh komponen lain di Pro yang sama.

## Langkah Selanjutnya

| Kebutuhan | Mulai dari |
| --- | --- |
| Mengumpulkan data lewat formulir | [[Docs/Modul Interface/Form/Apa itu Form|Form]] |
| Menampilkan data dalam berbagai bentuk | [[Docs/Modul Interface/Pengenalan|Interface]] |
| Menjalankan pekerjaan secara otomatis | [[Docs/Modul Logic/Flow/Apa itu Flow|Flow]] |
| Mengatur akses anggota tim | [[Docs/Modul Developer/Pengenalan|Developer]] |

## FAQ : Pertanyaan yang Sering Diajukan

> **faq**
> **Mengapa [[^field|Your Pro List]] bertuliskan [[^field|You have no Pro]]?**
> Belum ada Pro yang terhubung ke akun Anda. Periksa [[Docs/Inisialisasi/4 - Menghubungkan Pro#Langkah 3: Menunggu Sinkronisasi]].
> **Table yang baru dibuat belum tampil di foldernya. Apa yang harus saya lakukan?**
> Klik [[^button/nolabel/refresh]] di [[Docs/Dasar/Antarmuka#Area Manajemen Folder|Area Manajemen Folder]] untuk menyegarkan daftarnya.
> **Bagaimana cara berpindah ke Pro lain?**
> Klik nama Pro di [[Docs/Dasar/Antarmuka#Bilah Navigasi|bilah navigasi]] untuk kembali ke halaman utama, lalu pilih Pro lain di [[^field|Your Pro List]].

<!--
  * [TODO] Gambar diambil dari Phoenix v0.15 di komputer lokal. Nama Kopi Nusantara, Penjualan, Pesanan, dan Budi Santoso adalah contoh. Ganti bila Anda memiliki contoh baku.
  * [TODO] Table baru belum tampil di folder sampai daftarnya disegarkan. Periksa apakah di versi rilis Table tampil dengan sendirinya. Jika ya, hapus pertanyaan kedua di FAQ.
  * [TODO] Konfirmasi perilaku ketika pengguna memiliki lebih dari satu Pro pada [[#Langkah 1: Membuka Pro]]. Yang sudah dicoba hanya satu Pro.
-->
