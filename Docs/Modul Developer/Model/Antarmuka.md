---
    status: release
    title: "Antarmuka Model"
    description: Penjelasan antarmuka di halaman kerja komponen Model
    pageDecoration:
      tree:
        priority: 3
---
# Antarmuka Model

Halaman kerja Model terdiri dari bilah navigasi di bagian atas, pratinjau 3D di sisi kiri, dan pengaturan di sisi kanan. Di ponsel, pengaturan berada di bawah pratinjau.

![[Docs/Modul Developer/Model/preview-model.png|Halaman kerja Model untuk sebuah lengan robot]]

### Bilah navigasi Model terdiri dari:

| Tombol | Fungsi |
| --- | --- |
| [[^button/edit|Edit]] | Mengubah [[^field|Name]] dan [[^field|Description]]. |
| [[^button/refresh|Refresh]] | Memuat ulang Model. Perubahan yang belum disimpan tetap ada. |

### Pratinjau

| Bagian | Fungsi |
| --- | --- |
| [[^button/empty|Center]] | Mengembalikan benda ke tengah pandangan. |
| [[^button/empty|Sound is off]] | Menyalakan suara. Hanya tampil bila Model memiliki suara. |
| [[^field|Try it out]] | Mencoba nilai setiap Key tanpa menyimpannya. |
| [[^field|As if the device is offline]] | Menampilkan benda seperti saat perangkatnya tidak terhubung. |

### Pengaturan

| Bagian | Isi |
| --- | --- |
| [[^field|3D file]] | File, ukuran, dan arah benda. Lihat [[Docs/Modul Developer/Model/Membuat Baru#Mengunggah File 3D|Mengunggah File 3D]]. |
| [[^field|Keys]] | Hal yang dapat berubah. Lihat [[Docs/Modul Developer/Model/Mengatur Key dan Behavior#Menambahkan Key|Menambahkan Key]]. |
| [[^field|Joints]] | Hubungan antarbagian yang bergerak bersama. Lihat [[Docs/Modul Developer/Model/Menggerakkan Mesin#Memperbaiki Sendi dari File CAD|Memperbaiki Sendi]]. |
| [[^field|Behaviors]] | Akibat dari setiap Key. Lihat [[Docs/Modul Developer/Model/Mengatur Key dan Behavior#Menambahkan Behavior|Menambahkan Behavior]]. |
| [[^field|Sounds]] | Suara yang dapat diputar. Lihat [[Docs/Modul Developer/Model/Mengatur Key dan Behavior#Menambahkan Suara|Menambahkan Suara]]. |
| [[^field|Used in]] | Space dan Object yang memakai Model ini. |

### Interaksi Antarmuka Model

| Fungsi | Aksi |
| --- | --- |
| Memutar pandangan | Seret dengan klik kiri, atau geser satu jari. |
| Menggeser pandangan | Seret dengan klik kanan, atau geser dua jari. |
| Memperbesar atau memperkecil | Putar roda mouse, atau cubit dengan dua jari. |
| Mengetahui nama dan sumbu sebuah bagian | Klik bagian tersebut. Sumbu x berwarna merah, y hijau, dan z biru. |
| Memilih kelompok yang memuat bagian itu | Klik bagian yang sama sekali lagi. |
| Berhenti memilih bagian setelah [[^button/empty|Point]] | Tekan Esc. |
