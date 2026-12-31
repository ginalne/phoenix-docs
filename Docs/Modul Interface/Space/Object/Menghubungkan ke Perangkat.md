---
    status: release
    title: "Menghubungkan Object ke Perangkat"
    description: Panduan menampilkan lampu, sensor, dan perangkat IoT lain di Space, lalu mengendalikannya
    pageDecoration: 
      tree: 
        priority: 2
---
# Menghubungkan Object ke Perangkat

Halaman ini memandu Anda menampilkan perangkat IoT, misalnya lampu di setiap ruangan, sebagai benda 3D yang mengikuti keadaan aslinya.

## Yang Perlu Disiapkan

| Yang disiapkan | Panduannya |
| --- | --- |
| Perangkat yang terhubung ke Phoenix | [[Docs/Modul Developer/Connection/Menambahkan Perangkat]] |
| Table dengan Column [[Docs/Tipe Data/Thing]], satu Row per perangkat | [[Docs/Tipe Data/Thing#Menautkan Perangkat|Menautkan Perangkat]] |
| Model dengan Key untuk hal yang ingin ditampilkan | [[Docs/Modul Developer/Model/Membuat Baru]] |

Nyalakan minimal satu perangkat sebelum mulai, agar Phoenix mengetahui properti apa saja yang dimilikinya.

## Menghubungkan

1. Buka Space, lalu klik [[^button/empty|Add object]]
2. Pilih [[^field|Model]], lalu pilih Table pada [[^field|One for every row of]]
3. Pada [[^field|What fills it]], buka pilihan setiap Key, lalu pilih properti pada kelompok [[^field|Device in]] yang diikuti nama Column-nya
4. Klik [[^button|Add]]

Untuk lampu, hasilnya biasanya seperti ini:

| Key pada Model | Diisi oleh properti |
| --- | --- |
| [[^field|On]] | `power` |
| [[^field|Level]] | `brightness` |
| [[^field|Warmth]] | `color_temperature` |

Phoenix mengusulkan pasangan yang namanya cocok dan menandainya dengan titik.

>**success** Lampu di Space mengikuti lampu aslinya
> Bila lampu dinyalakan dari sakelar di dinding, lampu di Space ikut menyala dalam beberapa detik.

Mesin yang memiliki beberapa sendi, misalnya lengan robot, dihubungkan dengan cara yang sama: satu Key untuk setiap sendi. Lihat [[Docs/Modul Developer/Model/Menggerakkan Mesin#Mengikuti Sendi Perangkat|Mengikuti Sendi Perangkat]].

>**note** Properti perangkat tidak ada di daftar?
> Bila tertulis bahwa belum ada perangkat yang melaporkan kemampuannya, nyalakan salah satu perangkat, tunggu sampai statusnya [[^field|Online]], lalu buka dialog ini lagi. Keterangan seperti [[^field|2 of 5 devices]] berarti tidak semua perangkat memiliki properti itu.

## Mengendalikan Perangkat

1. Klik benda di Space
2. Ubah nilainya pada [[Docs/Modul Interface/Space/Antarmuka#Panel Properti|Panel Properti]], misalnya sakelar [[^field|On]]
3. Tunggu selama tertulis [[^field|Waiting for the device]]

Benda di Space baru berubah setelah perangkat mengonfirmasi. Dengan begitu, yang Anda lihat selalu keadaan sebenarnya.

| Yang tampil | Artinya |
| --- | --- |
| [[^field|Waiting for the device]] | Permintaan sudah dikirim, menunggu jawaban perangkat. |
| [[^field|The device did not do this.]] | Perangkat tidak mengonfirmasi dalam 10 detik. Nilainya tidak berubah. Permintaan tidak diulang otomatis. |
| [[^field|Read only]] | Properti ini hanya dapat dibaca, atau Column-nya hanya mengikuti perangkat. |
| [[^field|Last known]] | Perangkat tidak terhubung. Yang tampil adalah nilai terakhir, dan tidak dapat diubah. |
| [[^field|Not on this device]] | Perangkat ini tidak memiliki properti tersebut. Yang dipakai adalah nilai bawaan Model. |
| [[^field|No device]] | Sel pada Row ini belum memiliki perangkat. |

>**warning** Siapa yang dapat mengendalikan perangkat?
> Anggota dengan [[Docs/Modul Developer/Workspace/Data Access|Data Access]] [[^field|Update]] pada Space dan pada Table-nya. Batasi salah satunya bila perangkat tidak boleh diubah semua orang.

## Mengisi dari Column yang Mengikuti Perangkat

Bila Table sudah memiliki [[Docs/Modul Data/Table/Menghubungkan Column ke Perangkat|Column yang mengikuti perangkat]], Column itu juga dapat dipilih. Hasilnya sama, dengan satu perbedaan: nilainya hanya dapat diubah dari Space bila Column-nya [[^field|Two-way (changes the device)]].

## Saat Perangkat Tidak Terhubung

Benda menjadi abu-abu dan memiliki tanda di atasnya. Cahaya, putaran, gerakan, dan suara berhenti, sedangkan warna, sudut, dan letaknya tetap pada nilai terakhir. Klik benda untuk melihat statusnya dan kapan perangkat terakhir terdengar.

## Batasan dan Catatan

- Perangkat dikendalikan lewat panel, bukan dengan mengklik bendanya, agar lampu tidak menyala tanpa sengaja saat Anda menjelajah.
- Satu perangkat dapat ditampilkan di beberapa Object dan beberapa Space.
- Menghapus Object, Model, atau Row tidak mengirim apa pun ke perangkat.
- Perubahan perangkat di Space tidak memulai Flow. Untuk otomasi, gunakan [[Docs/Modul Developer/Connection/Mengotomasi|Event pada Connection]].
