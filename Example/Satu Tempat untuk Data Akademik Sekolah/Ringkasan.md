---
    status: release
    title: Ringkasan - Satu Tempat untuk Data Akademik Sekolah
    description: Ringkasan tutorial memindahkan nilai, kehadiran, kalender, dan pengumuman sekolah dari spreadsheet dan kertas ke satu Pro Phoenix dengan akses per peran.
    pageDecoration:
      tree:
        priority: 100
---
# Satu Tempat untuk Data Akademik Sekolah

## Abstrak

Tutorial ini memindahkan nilai, kehadiran, kalender, dan pengumuman SMA Nusantara Mandiri dari spreadsheet dan kertas ke satu [[Docs/Dasar/Apa itu Pro|Pro]] Phoenix. Data siswa dicatat sekali di satu [[Docs/Modul Data/Table/Apa itu Table|Table]] lalu dirujuk oleh nilai dan kehadiran, nilai di bawah batas tuntas ditandai otomatis oleh [[Docs/Modul Logic/Flow/Apa itu Flow|Flow]], dan setiap peran (siswa, guru, staf tata usaha, kepala sekolah) hanya mengakses komponen yang menjadi bagiannya lewat [[Docs/Modul Developer/Group/Apa itu Group|Group]] dan [[Docs/Modul Developer/Workspace/Apa itu Workspace|Workspace]]. Pengumuman dibagikan lewat satu tautan publik tanpa membuka data lain.

>**note** Organisasi fiktif
>SMA Nusantara Mandiri adalah sekolah fiktif. Nama siswa, guru, dan angka pada tutorial ini (termasuk 600 siswa, 45 guru, 4 staf tata usaha, dan batas tuntas 75) hanya contoh dan tidak mewakili sekolah mana pun.

## Masalah

SMA Nusantara Mandiri memiliki 600 siswa, 45 guru, 4 staf tata usaha, dan 1 kepala sekolah. Selama ini data akademik tersebar di spreadsheet per guru, buku presensi kertas, dan pesan grup.

- **Data ganda.** Satu siswa tercatat di banyak file dengan penulisan nama berbeda (misalnya "Dimas Saputra", "Dimas S.", dan "DIMAS SAPUTRA"), sehingga rekap per siswa harus dicocokkan manual.
- **Akses tidak terkendali.** File nilai dibagikan lewat grup pesan dan dapat diubah siapa pun yang menerima file tersebut, tanpa jejak siapa yang mengubah.
- **Tindak lanjut terlambat.** Siswa yang perlu remedial baru diketahui saat wali kelas merekap nilai menjelang rapor, sehingga waktu remedial tinggal sedikit.

## Tujuan

1. Seluruh data akademik (siswa, nilai, kehadiran, kalender, pengumuman) berada di satu tempat dan dapat dicari.
2. Setiap peran hanya mengakses komponen yang relevan dengan tugasnya.
3. Siswa dengan nilai di bawah batas tuntas tercatat untuk tindak lanjut tanpa rekap manual.
4. Pengumuman dibagikan lewat tautan tanpa membuka data lain.

## Solusi

> **steps**
> [[Example/Satu Tempat untuk Data Akademik Sekolah/Menyiapkan Struktur Folder]] Membuat satu folder tutorial dengan empat folder sesuai area data dan akses.
> [[Example/Satu Tempat untuk Data Akademik Sekolah/Membuat Data Induk Siswa]] Membuat Enum Kelas, Enum Mata Pelajaran, dan Table Siswa sebagai satu-satunya sumber data siswa.
> [[Example/Satu Tempat untuk Data Akademik Sekolah/Mencatat Kehadiran dan Nilai]] Membuat Table Kehadiran dan Table Nilai yang merujuk ke Table Siswa.
> [[Example/Satu Tempat untuk Data Akademik Sekolah/Menandai Remedial Otomatis]] Menyimpan batas tuntas di Variable dan membuat Flow yang menandai nilai di bawah batas.
> [[Example/Satu Tempat untuk Data Akademik Sekolah/Memantau Nilai dan Remedial]] Menyusun Kanban tindak lanjut remedial dan Table View rekap akademik.
> [[Example/Satu Tempat untuk Data Akademik Sekolah/Menyusun Kalender Akademik]] Membuat Table Kalender Akademik dan menampilkannya di Timeline.
> [[Example/Satu Tempat untuk Data Akademik Sekolah/Membagikan Pengumuman lewat Tautan]] Membuat Table Pengumuman, menampilkannya di Canvas, lalu mempublikasikan tautannya.
> [[Example/Satu Tempat untuk Data Akademik Sekolah/Mengatur Akses per Peran]] Membuat Workspace dan Group untuk guru, staf tata usaha, kepala sekolah, dan siswa.

## Struktur Hasil

Semua komponen berada di folder [[^field/folder|Satu Tempat untuk Data Akademik Sekolah]]. Tabel berikut menunjukkan komponen yang dapat diakses setiap peran setelah tutorial selesai.

### Administrator (pengelola Pro)

| Komponen | Akses | Penjelasan |
|-|-|-|
| [[^field/folder|Satu Tempat untuk Data Akademik Sekolah]] beserta seluruh isinya | Kelola penuh | Group [[^field/group|Administrator]] memakai Workspace [[^field/workspace|Origin]] yang seluruh hak aksesnya diizinkan. Administrator membangun komponen, mengubah Flow, dan mengatur akses. |
| [[^field/variable|Variable]] (`batas_tuntas`) | Kelola penuh | Batas tuntas hanya dapat diubah administrator. |

### Staf Tata Usaha

| Komponen | Akses | Penjelasan |
|-|-|-|
| [[^field/table|Siswa]] | Kelola data | Menambah, mengubah, dan menghapus data siswa. |
| [[^field/enum|Kelas]], [[^field/enum|Mata Pelajaran]] | Kelola data | Menambah kelas dan mata pelajaran baru. |
| [[^field/table|Kalender Akademik]], [[^field/table|Pengumuman]] | Kelola data | Mengisi kegiatan sekolah dan pengumuman. |
| [[^field/timeline|Kalender Sekolah]], [[^field/canvas|Papan Pengumuman]] | Hanya lihat | Memeriksa tampilan kalender dan pengumuman, termasuk melihat tautan publik. |

### Guru

| Komponen | Akses | Penjelasan |
|-|-|-|
| [[^field/table|Nilai]], [[^field/table|Kehadiran]] | Tambah dan ubah data | Mencatat nilai dan kehadiran. Menghapus baris tidak diizinkan. |
| [[^field/kanban|Papan Remedial]] | Pindahkan kartu | Mengubah status tindak lanjut remedial. |
| [[^field/tableview|Rekap Akademik]] | Lihat dan ubah baris | Melihat nilai dan kehadiran dalam satu halaman. |
| [[^field/table|Siswa]], [[^field/enum|Kelas]], [[^field/enum|Mata Pelajaran]] | Hanya lihat | Rujukan saat memilih siswa dan mata pelajaran. |
| [[^field/timeline|Kalender Sekolah]], [[^field/canvas|Papan Pengumuman]] | Hanya lihat | Mengikuti jadwal dan pengumuman. |

### Kepala Sekolah

| Komponen | Akses | Penjelasan |
|-|-|-|
| [[^field/tableview|Rekap Akademik]], [[^field/kanban|Papan Remedial]] | Hanya lihat | Memantau capaian dan tindak lanjut remedial. |
| [[^field/table|Siswa]], [[^field/table|Nilai]], [[^field/table|Kehadiran]] | Hanya lihat | Menelusuri data bila diperlukan. |
| [[^field/timeline|Kalender Sekolah]], [[^field/canvas|Papan Pengumuman]] | Hanya lihat | Mengikuti jadwal dan pengumuman. |

### Siswa

| Komponen | Akses | Penjelasan |
|-|-|-|
| [[^field/timeline|Kalender Sekolah]] | Hanya lihat | Melihat jadwal kegiatan semester. |
| [[^field/canvas|Papan Pengumuman]] | Hanya lihat atau lewat tautan publik | Membaca pengumuman, juga tanpa akun lewat tautan publik. |
