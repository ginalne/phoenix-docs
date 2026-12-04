---
status: release
title: Panduan Penggunaan - Satu Tempat untuk Data Akademik Sekolah
description: Cara memakai hasil tutorial data akademik sekolah dalam keseharian, perbandingan sebelum dan sesudah memakai Phoenix, tips, serta batasan yang perlu diperhatikan.
pageDecoration:
  tree:
    priority: 10
---
# Panduan Penggunaan

>**note** Organisasi fiktif
>SMA Nusantara Mandiri adalah sekolah fiktif. Nama siswa, guru, dan angka pada panduan ini (termasuk batas tuntas 75) hanya contoh dan tidak mewakili sekolah mana pun.

## Skenario

**Satu minggu menjelang rapor di SMA Nusantara Mandiri**

```mermaid
flowchart LR
  TU["Staf tata usaha<br/>memperbarui Siswa,<br/>Kalender, Pengumuman"] --> D[("Table di Pro")]
  G["Guru<br/>mencatat Nilai<br/>dan Kehadiran"] --> D
  D -.->|&nbsp;Create&nbsp;| F@{ shape: rounded, label: "**Flow**<br>Deteksi Remedial" }
  F --> K["Kanban<br/>Papan Remedial"]
  K --> G
  D --> R["Table View<br/>Rekap Akademik"] --> KS["Kepala sekolah<br/>memantau"]
  D --> C["Canvas Papan Pengumuman<br/>(tautan publik)"] --> S["Siswa dan<br/>orang tua"]
```

| Peran | Kegiatan | Komponen |
|-|-|-|
| Staf tata usaha | Mendaftarkan siswa pindahan di Table Siswa, menambah kegiatan "Remedial dan Pengayaan" di Kalender Akademik, lalu menulis pengumuman jadwal remedial. | [[^field/table|Siswa]], [[^field/table|Kalender Akademik]], [[^field/table|Pengumuman]] |
| Guru | Mencatat nilai ulangan. Nilai di bawah batas tuntas langsung muncul sebagai kartu di kolom Perlu Remedial. Setelah jadwal disampaikan, guru memindahkan kartu ke Remedial Dijadwalkan, lalu ke Selesai setelah remedial dilaksanakan. | [[^field/table|Nilai]], [[^field/table|Kehadiran]], [[^field/kanban|Papan Remedial]] |
| Kepala sekolah | Membuka Rekap Akademik, mencari nama siswa untuk melihat nilai dan kehadirannya sekaligus, serta memantau jumlah kartu di Papan Remedial. | [[^field/tableview|Rekap Akademik]], [[^field/kanban|Papan Remedial]] |
| Siswa dan orang tua | Membuka tautan Papan Pengumuman dari grup pesan tanpa perlu masuk ke Phoenix. Siswa yang memiliki akun juga dapat melihat Kalender Sekolah. | [[^field/canvas|Papan Pengumuman]], [[^field/timeline|Kalender Sekolah]] |

## Sebelum dan Sesudah

| Aspek | Tanpa Phoenix | Dengan Phoenix |
|-|-|-|
| Data siswa | Nama siswa diketik ulang di setiap file, ejaannya berbeda-beda | Siswa dicatat sekali di Table Siswa, Table lain memilih dari daftar |
| Nilai dan kehadiran | Tersebar di spreadsheet per guru dan buku presensi | Tercatat di Table Nilai dan Kehadiran, dapat dicari dari Rekap Akademik |
| Akses | File dibagikan lewat grup pesan dan dapat diubah siapa pun | Akses diatur per peran lewat Group dan Workspace; guru tidak dapat menghapus baris |
| Siswa remedial | Baru diketahui saat rekap menjelang rapor | Ditandai otomatis saat nilai disimpan dan tampil di Papan Remedial |
| Batas tuntas | Diingat masing-masing guru, rumus spreadsheet berbeda-beda | Satu nilai di Variable `batas_tuntas` dipakai oleh Flow |
| Kalender | Lembar kertas atau gambar yang cepat usang | Table Kalender Akademik yang tampil di Timeline |
| Pengumuman | Pesan berantai, isi sering berubah saat diteruskan | Satu tautan Papan Pengumuman yang selalu menampilkan isi terbaru |

## Tips dan Trik

- **Masukkan data penuh lewat impor.** Rapikan ejaan nama 600 siswa sekali di spreadsheet, lalu impor ke Table Siswa. Nilai lama juga dapat diimpor ke Table Nilai; impor memicu Event Create, sehingga nilai di bawah batas ikut ditandai. Selengkapnya lihat [[Docs/Modul Data/Table/Mengimpor]].
- **Ubah batas tuntas di satu tempat.** Ganti [[^field|Value]] `batas_tuntas` pada halaman [[^field/variable|Variable]], yang dibuka dari kartu New Variable di halaman Welcome Pro. Flow langsung memakai angka baru untuk nilai berikutnya tanpa perlu diubah.
- **Tambahkan Data rekap per kelas.** Pada Rekap Akademik, tambahkan Data baru dengan Filter Query, misalnya hanya kelas X-1, agar wali kelas membuka satu Data saja. Selengkapnya lihat [[Docs/Modul Interface/Table View/Table View Data/Mengatur Query]].
- **Catat nilai remedial sebagai baris baru.** Tulis penilaian seperti `Remedial UH 1 Matematika` agar nilai awal tetap tersimpan sebagai riwayat, lalu pindahkan kartu nilai awal ke Selesai.
- **Gunakan pencarian.** Kolom [[^field|Search Table Data...]] pada setiap Table dan [[^field|Search TableView Data...]] pada Rekap Akademik membantu menemukan siswa dengan cepat.
- **Tambahkan widget lain ke Canvas dengan hati-hati.** Misalnya widget Timeline untuk kalender, selama isinya memang boleh dibaca publik.

## Batasan dan Catatan

- **Akses tidak dapat dibatasi per baris.** Workspace mengatur akses per folder dan komponen, bukan per siswa. Karena itu siswa tidak diberi akses ke Table Nilai; nilai pribadi tetap disampaikan guru atau wali kelas.
- **Satu pengguna hanya di satu Group**, dan Group anak tidak mewarisi Workspace dari Group induk.
- **Flow hanya memeriksa nilai baru** (Event Create). Nilai yang diubah setelah disimpan, atau nilai yang sudah ada sebelum Event dihubungkan, tidak diperiksa ulang.
- **Perubahan oleh Flow tidak memicu Flow lain.** Bila nanti ada Flow lain yang menunggu perubahan Tindak Lanjut, Flow itu tidak terpicu oleh pengisian otomatis dari Deteksi Remedial.
- **Tautan publik dapat dibuka siapa pun** yang memegangnya. Jangan menampilkan data pribadi di Papan Pengumuman, dan ubah Status Publish menjadi Non-Active bila tautan tidak lagi dipakai.
- **Menghapus komponen tidak dapat dikembalikan.** Menghapus Table Siswa menghapus seluruh data siswa; menghapus Kanban, Table View, Timeline, atau Canvas hanya menghapus konfigurasinya, data sumber tetap aman.
- **Pengembangan lanjutan:** Form presensi atau Form pengisian nilai untuk guru, Variable batas tuntas per mata pelajaran, rekap rata-rata nilai dengan widget Chart pada Canvas internal, dan notifikasi ke orang tua lewat HTTP Request Block.
