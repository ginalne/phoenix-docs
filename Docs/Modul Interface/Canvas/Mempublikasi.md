---
    status: release
    title: "Mempublikasi Canvas"
    description: Penjelasan cara mempublikasikan komponen Canvas
    pageDecoration:
      tree:
        priority: -1
---

Publish adalah konfigurasi untuk mengubah Canvas menjadi dipublikasikan. Klik [[^button/publish|Publish]] untuk membuka modal konfigurasinya, yang berisi:

| Kolom                    | Fungsi                                                                                                                         |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------ |
| [[^field|Status]]       | Menentukan Canvas dipublikasikan atau tidak: [[^value/radio|Active]] atau [[^value/radio|Non-Active]].                       |
| [[^field|Link]]         | Tautan Canvas yang dibuat otomatis. Anda dapat menyalin tautan (*copy*) atau membukanya di tab baru (*open new tab*).          |

Tautan yang Active dapat dibuka oleh publik dalam View Mode saja. Jika Status [[^value/radio|Non-Active]], tautan tidak dapat dibuka karena Canvas tidak dalam status dipublikasikan.

>**warning** Data pribadi ikut terbuka
> Isi [[Docs/Modul Data/Table/Column Sensitive|Column Sensitive]] yang dipakai Canvas tetap tampil pada tautan publik. Konfigurasi Publish menampilkan peringatan bila Canvas memakainya.

## Parameter pada Tautan Publik

Untuk setiap [[Docs/Modul Interface/Canvas/Parameter|Parameter]] yang diisi pembaca, tentukan siapa yang dapat mengubah nilainya.

| Pilihan | Hasil |
| --- | --- |
| [[^field|Locked, always the Default Value]] | Nilainya selalu [[^field|Default Value]]. Ini adalah pilihan awal. |
| [[^field|From the link, can't be changed on the page]] | Nilainya mengikuti tautan dan tidak dapat diubah di halaman. |
| [[^field|Free to change]] | Pembaca dapat mengubahnya. |

>**warning** Daftar pilihan ikut terbuka
> Parameter bertipe [[Docs/Tipe Data/Row]] atau [[Docs/Tipe Data/EnumData]] yang bebas diubah memperlihatkan seluruh daftar pilihannya kepada siapa pun yang memiliki tautan.

### Membagikan Satu Row

Tautan publik tidak menerima nomor Row, supaya orang lain tidak dapat menebak nomor berikutnya. Untuk membagikan satu Row:

1. Atur Parameter Row ke [[^field|From the link, can't be changed on the page]].
2. Aktifkan [[^field|Show this Canvas in the right-click menu of a Row]] pada Parameter tersebut.
3. Klik kanan Row pada Table ➜ [[^field|Copy public link]] ➜ pilih Canvas.

Setiap Row memiliki tautan dengan kode acak. Tombol [[^button/empty|Take back public links]] pada konfigurasi Publish membuat semua tautan Row yang sudah dibagikan tidak berlaku lagi.

## Button pada Tautan Publik

[[Docs/Modul Interface/Canvas/Widget/Basic/Button|Widget Button]] yang memulai [[Docs/Modul Logic/Flow/Apa itu Flow|Flow]] tidak aktif pada tautan publik sampai Anda mencentang izinnya di konfigurasi Publish.

>**warning** Flow dapat dijalankan oleh publik
> Setelah diizinkan, siapa pun yang memiliki tautan dapat memulai Flow tersebut. Pastikan Flow aman dijalankan oleh publik.

Akses Publish mengikuti Function Access di [[Docs/Modul Developer/Workspace/Apa itu Workspace|Workspace]]. Lihat [[#Hak Akses Canvas]].
