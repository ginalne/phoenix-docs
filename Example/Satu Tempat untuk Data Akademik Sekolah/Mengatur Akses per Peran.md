---
status: release
title: Mengatur Akses per Peran
description: Membuat Workspace dan Group untuk staf tata usaha, guru, kepala sekolah, dan siswa agar setiap peran hanya mengakses komponen yang menjadi bagiannya.
pageDecoration:
  tree:
    priority: 20
---
# Mengatur Akses per Peran

Objektif halaman ini: memastikan setiap peran hanya mengakses komponen yang relevan. Di Phoenix, akses tidak diatur per orang. Anggota dikelompokkan ke [[Docs/Modul Developer/Group/Apa itu Group|Group]], lalu setiap Group dihubungkan ke [[Docs/Modul Developer/Workspace/Apa itu Workspace|Workspace]] yang menentukan folder dan komponen yang terlihat serta apa yang boleh diubah. File nilai tidak lagi beredar di grup pesan dan dapat diubah siapa pun.

```mermaid
flowchart LR
  U1["Staf tata usaha"] -->|&nbsp;anggota&nbsp;| G1["Group Tata Usaha"] -->|&nbsp;akses&nbsp;| W1["Workspace Ruang Tata Usaha"]
  U2["Guru"] -->|&nbsp;anggota&nbsp;| G2["Group Guru"] -->|&nbsp;akses&nbsp;| W2["Workspace Ruang Guru"]
  U3["Kepala sekolah"] -->|&nbsp;anggota&nbsp;| G3["Group Kepala Sekolah"] -->|&nbsp;akses&nbsp;| W3["Workspace Ruang Kepala Sekolah"]
  U4["Siswa"] -->|&nbsp;anggota&nbsp;| G4["Group Siswa"] -->|&nbsp;akses&nbsp;| W4["Workspace Ruang Siswa"]
  W1 & W2 & W3 & W4 -->|&nbsp;mengatur&nbsp;| F["Folder dan komponen tutorial"]
  P["Pengunjung tautan publik"] -.->|&nbsp;hanya Canvas Papan Pengumuman&nbsp;| F
```

## Sebelum Memulai

- Semua tahapan sebelumnya sudah selesai, karena hak akses diatur per folder dan komponen yang sudah ada.
- Anda bekerja di Workspace [[^field/workspace|Origin]] (Workspace bawaan dengan seluruh akses diizinkan). Workspace baru mengambil nilai awal hak akses dari Workspace yang aktif saat dibuat.
- Selengkapnya tentang jenis hak akses lihat [[Docs/Modul Developer/Workspace/Component Access]], [[Docs/Modul Developer/Workspace/Data Access]], dan [[Docs/Modul Developer/Workspace/Function Access]].

## Membuat Workspace per Peran

Workspace ditempatkan langsung di folder utama. Workspace yang dibuat di dalam sebuah folder hanya menjangkau isi folder itu, jadi komponen lain di Pro tidak ikut terlihat.

1. Klik kanan folder [[^field/folder|Satu Tempat untuk Data Akademik Sekolah]] ➜ [[^field/add|Add]] ➜ [[^field|Developer]] ➜ [[^field/workspace|Workspace]].
2. Isi [[^field|Name]] dan [[^field|Description]] sesuai tabel berikut.
3. Klik [[^button|Create]].
4. Ulangi untuk keempat Workspace.

| Name | Description |
|-|-|
| `Ruang Tata Usaha` | `Akses staf tata usaha: data induk, kalender, dan pengumuman` |
| `Ruang Guru` | `Akses guru: nilai, kehadiran, dan tindak lanjut remedial` |
| `Ruang Kepala Sekolah` | `Akses kepala sekolah: melihat seluruh data akademik` |
| `Ruang Siswa` | `Akses siswa: kalender dan pengumuman` |

>**success** Empat Workspace tersedia
>Folder utama memuat Workspace [[^field/workspace|Ruang Tata Usaha]], [[^field/workspace|Ruang Guru]], [[^field/workspace|Ruang Kepala Sekolah]], dan [[^field/workspace|Ruang Siswa]].

## Membuat Group per Peran

Buat Group sebelum mengatur hak akses, agar Group ikut tertutup bagi peran yang tidak berkepentingan. Group dibuat di folder [[^field/folder|Pengaturan Akses]] dengan [[^field|Parent]] Group [[^field/group|Administrator]]. Selengkapnya lihat [[Docs/Modul Developer/Group/Membuat Baru]].

1. Klik kanan folder [[^field/folder|Pengaturan Akses]] ➜ [[^field/add|Add]] ➜ [[^field|Developer]] ➜ [[^field/group|Group]].
2. Isi [[^field|Name]] dan [[^field|Description]] sesuai tabel berikut.
3. Pilih [[^field|Parent]] [[^field/group|Administrator]].
4. Klik [[^button|Create]].
5. Ulangi untuk keempat Group.

| Name | Description |
|-|-|
| `Tata Usaha` | `Staf tata usaha (4 orang)` |
| `Guru` | `Guru mata pelajaran dan wali kelas (45 orang)` |
| `Kepala Sekolah` | `Kepala sekolah (1 orang)` |
| `Siswa` | `Siswa (600 orang)` |

>**success** Empat Group tersedia
>Folder Pengaturan Akses memuat empat Group. Halaman kerja Group [[^field/group|Administrator]] menampilkan Group Tata Usaha, Guru, Kepala Sekolah, dan Siswa di bawah Administrator, masing-masing dengan kolom User bertuliskan [[^field|(User Is Empty)]].

>**note** Group Siswa dan Table Siswa
>Keduanya bernama Siswa, tetapi isinya berbeda. Table Siswa menyimpan data siswa, sedangkan Group Siswa mengelompokkan akun yang boleh masuk ke Phoenix.

## Mengatur Hak Akses Setiap Workspace

Halaman kerja Workspace menampilkan folder dan komponen di kolom kiri, serta toggle Component Access, Data Access, dan Function Access di kolom kanan. Setiap toggle tersimpan dan berlaku langsung tanpa tombol simpan. Selengkapnya lihat [[Docs/Modul Developer/Workspace/Antarmuka]].

1. Buka Workspace yang akan diatur, misalnya [[^field/workspace|Ruang Tata Usaha]].
2. Klik kanan judul kolom tabel, lalu klik [[^field|Disallow All in Workspace]]. Semua toggle menjadi mati.
3. Klik folder untuk membuka isinya.
4. Nyalakan hanya toggle yang disebut pada tabel Workspace tersebut.
5. Ulangi untuk ketiga Workspace lain.

Klik kanan sebuah folder menyediakan [[^field|Allow All in Folder]] dan [[^field|Disallow All in Folder]] untuk mengubah folder itu beserta isinya sekaligus.

Keterangan tabel: Component Access tertulis [[^field|Comp. Access]] di aplikasi; [[^field|Visible]] = folder atau komponen terlihat; [[^field|Add]], [[^field|Update]], [[^field|Delete]] pada Data Access = menambah, mengubah, menghapus isi data; [[^field|View Publish]] = melihat dan menyalin tautan Publish tanpa mengubah statusnya; tanda `-` = semua toggle pada kelompok itu dimatikan.

### Ruang Tata Usaha

| Folder atau Komponen | Component Access | Data Access | Function Access |
|-|-|-|-|
| [[^field/folder|Satu Tempat untuk Data Akademik Sekolah]] | [[^field|Visible]] | - | - |
| [[^field/folder|Data Induk]] | [[^field|Visible]] | - | - |
| [[^field/enum|Kelas]], [[^field/enum|Mata Pelajaran]], [[^field/table|Siswa]] | [[^field|Visible]] | [[^field|Add]], [[^field|Update]], [[^field|Delete]] | - |
| [[^field/folder|Akademik]] | - | - | - |
| [[^field/folder|Informasi Sekolah]] | [[^field|Visible]] | - | - |
| [[^field/table|Kalender Akademik]], [[^field/table|Pengumuman]] | [[^field|Visible]] | [[^field|Add]], [[^field|Update]], [[^field|Delete]] | - |
| [[^field/timeline|Kalender Sekolah]] | [[^field|Visible]] | - | - |
| [[^field/canvas|Papan Pengumuman]] | [[^field|Visible]] | - | [[^field|View Publish]] |
| [[^field/folder|Pengaturan Akses]] beserta keempat Group, dan keempat Workspace | - | - | - |

### Ruang Guru

| Folder atau Komponen | Component Access | Data Access | Function Access |
|-|-|-|-|
| [[^field/folder|Satu Tempat untuk Data Akademik Sekolah]] | [[^field|Visible]] | - | - |
| [[^field/folder|Data Induk]] beserta [[^field/enum|Kelas]], [[^field/enum|Mata Pelajaran]], [[^field/table|Siswa]] | [[^field|Visible]] | - | - |
| [[^field/folder|Akademik]] | [[^field|Visible]] | - | - |
| [[^field/enum|Status Kehadiran]], [[^field/enum|Tindak Lanjut]] | [[^field|Visible]] | - | - |
| [[^field/table|Kehadiran]], [[^field/table|Nilai]] | [[^field|Visible]] | [[^field|Add]], [[^field|Update]] | - |
| [[^field/flow|Deteksi Remedial]] | - | - | - |
| [[^field/kanban|Papan Remedial]], [[^field/tableview|Rekap Akademik]] | [[^field|Visible]] | [[^field|Update]] | - |
| [[^field/folder|Informasi Sekolah]] beserta seluruh isinya | [[^field|Visible]] | - | - |
| [[^field/folder|Pengaturan Akses]] beserta keempat Group, dan keempat Workspace | - | - | - |

>**note** Memindahkan kartu memerlukan Update pada Kanban
>Hak [[^field|Update]] pada Table Nilai saja belum cukup. Guru dapat memindahkan kartu setelah Data Access [[^field|Update]] pada Papan Remedial dinyalakan, dan dapat mengubah baris di Rekap Akademik setelah [[^field|Update]] pada Table View itu dinyalakan.

### Ruang Kepala Sekolah

| Folder atau Komponen | Component Access | Data Access | Function Access |
|-|-|-|-|
| [[^field/folder|Satu Tempat untuk Data Akademik Sekolah]] | [[^field|Visible]] | - | - |
| [[^field/folder|Data Induk]], [[^field/folder|Akademik]], [[^field/folder|Informasi Sekolah]] beserta seluruh isinya | [[^field|Visible]] | - | - |
| [[^field/folder|Pengaturan Akses]] beserta keempat Group, dan keempat Workspace | - | - | - |

### Ruang Siswa

| Folder atau Komponen | Component Access | Data Access | Function Access |
|-|-|-|-|
| [[^field/folder|Satu Tempat untuk Data Akademik Sekolah]] | [[^field|Visible]] | - | - |
| [[^field/folder|Data Induk]], [[^field/folder|Akademik]] | - | - | - |
| [[^field/folder|Informasi Sekolah]] | [[^field|Visible]] | - | - |
| [[^field/table|Kalender Akademik]], [[^field/table|Pengumuman]] | - | - | - |
| [[^field/timeline|Kalender Sekolah]], [[^field/canvas|Papan Pengumuman]] | [[^field|Visible]] | - | - |
| [[^field/folder|Pengaturan Akses]] beserta keempat Group, dan keempat Workspace | - | - | - |

![[Example/Satu Tempat untuk Data Akademik Sekolah/Mengatur Akses per Peran/workspace-ruang-guru.png|Halaman kerja Workspace Ruang Guru dengan toggle hak akses]]

>**success** Hak akses tersimpan
>Setiap Workspace menampilkan toggle sesuai tabelnya. Perubahan langsung berlaku bagi anggota yang sedang membuka Phoenix.

>**note** Visible tidak berjenjang
>Folder yang Visible-nya dimatikan beserta isinya tidak tampil di Area Manajemen Folder, tetapi komponen di dalamnya yang Visible-nya masih aktif tetap dapat dipilih pada isian Query. Karena itu, untuk Ruang Siswa matikan juga Visible pada Table Kalender Akademik dan Pengumuman, bukan hanya pada folder.

>**warning** Komponen baru langsung terbuka untuk semua peran
>Komponen yang dibuat setelah hak akses diatur memiliki semua toggle menyala di setiap Workspace yang menjangkau foldernya. Setiap kali menambah komponen, buka keempat Workspace dan matikan toggle yang tidak diperlukan.

>**warning** Jangan mengunci diri sendiri
>Jangan mengubah hak akses Workspace [[^field/workspace|Origin]] yang dipakai Group Administrator. Tidak ada pengaman bawaan: mematikan Visible atau Update pada Workspace dan Group yang dipakai administrator dapat membuat pengelolaan akses terkunci.

## Menghubungkan Workspace ke Group

Group anak tidak mewarisi Workspace dari Group induknya, jadi setiap Group perlu diberi Workspace sendiri. Selengkapnya lihat [[Docs/Modul Developer/Group/Mengelola Workspace]].

1. Buka halaman kerja Group [[^field/group|Administrator]], lalu klik Group Tata Usaha untuk membuka kolom Workspace dan User.
2. Pada kolom Workspace, klik [[^field|Search workspace to add...]] lalu pilih [[^field/workspace|Ruang Tata Usaha]].
3. Ulangi untuk Group lain: Guru dengan Ruang Guru, Kepala Sekolah dengan Ruang Kepala Sekolah, Siswa dengan Ruang Siswa.

![[Example/Satu Tempat untuk Data Akademik Sekolah/Mengatur Akses per Peran/group-per-peran.png|Halaman kerja Group dengan Group per peran beserta Workspace dan anggotanya]]

>**success** Group terhubung ke Workspace
>Setiap Group menampilkan satu Workspace pada kolom Workspace.

## Menempatkan Anggota

Setiap pengguna hanya dapat berada di satu Group. Pengguna baru yang bergabung ke Pro otomatis masuk Group Administrator, sehingga perlu dipindahkan ke Group perannya. Selengkapnya lihat [[Docs/Modul Developer/Group/Mengelola User]].

1. Buka halaman kerja Group [[^field/group|Administrator]], lalu buka Group tujuan.
2. Seret (*drag and drop*) pengguna dari Group Administrator ke Group perannya.

>**success** Anggota berada di Group perannya
>Nama pengguna tampil pada kolom User Group perannya dan tidak lagi tampil di Group Administrator.

>**warning** Satu pengguna, satu Group
>Guru yang juga wali kelas tetap berada di Group Guru. Bila kepala sekolah juga mengajar, pilih satu Group yang paling sesuai, karena satu pengguna tidak dapat berada di dua Group.

## Memeriksa Akses

Masuk dengan satu akun dari setiap peran, lalu cocokkan isi Area Manajemen Folder dengan tabel berikut. Bila akun belum tersedia, periksa ulang toggle pada setiap Workspace dan daftar Workspace pada setiap Group.

| Peran | Yang terlihat di dalam folder utama | Yang dapat dilakukan |
|-|-|-|
| Staf tata usaha | Data Induk dan Informasi Sekolah | Mengelola siswa, kelas, mata pelajaran, kalender, dan pengumuman |
| Guru | Data Induk, Akademik tanpa Flow, dan Informasi Sekolah | Mencatat nilai dan kehadiran, serta memindahkan kartu Papan Remedial |
| Kepala sekolah | Data Induk, Akademik, dan Informasi Sekolah | Melihat semua data tanpa mengubahnya |
| Siswa | Informasi Sekolah berisi Kalender Sekolah dan Papan Pengumuman | Melihat jadwal dan pengumuman |

>**note** Tombol yang tetap tampil
>Beberapa tombol, misalnya [[^button/delete|Delete]], tetap tampil walaupun haknya dimatikan. Saat tombol itu dipakai, Phoenix menolak perubahannya dengan pesan `Your Workspace does not allow this. Ask your Administrator for access.` dan data tidak berubah.

>**success** Akses per peran siap
>Staf tata usaha mengelola data induk dan informasi, guru mencatat nilai dan kehadiran, kepala sekolah memantau, dan siswa hanya melihat kalender serta pengumuman. Penandaan remedial tetap berjalan saat guru mencatat nilai, walaupun guru tidak melihat Flow-nya.

> **checkpoint**
> [  ] Workspace Ruang Tata Usaha, Ruang Guru, Ruang Kepala Sekolah, dan Ruang Siswa tersedia di folder utama.
> [  ] Hak akses setiap Workspace sesuai tabelnya.
> [  ] Group Tata Usaha, Guru, Kepala Sekolah, dan Siswa tersedia di folder Pengaturan Akses dengan Parent Administrator.
> [  ] Setiap Group terhubung ke Workspace perannya.
