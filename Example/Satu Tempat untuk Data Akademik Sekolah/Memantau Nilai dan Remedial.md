---
status: release
title: Memantau Nilai dan Remedial
description: Menyusun Kanban Papan Remedial untuk menindaklanjuti nilai di bawah batas tuntas dan Table View Rekap Akademik untuk melihat nilai dan kehadiran dalam satu halaman.
pageDecoration:
  tree:
    priority: 50
---
# Memantau Nilai dan Remedial

Objektif halaman ini: menyajikan data akademik agar dapat dipantau tanpa rekap manual. [[Docs/Modul Interface/Kanban/Apa itu Kanban|Kanban]] Papan Remedial menampilkan setiap nilai bertanda tindak lanjut sebagai kartu yang dipindahkan guru dari satu status ke status berikutnya. [[Docs/Modul Interface/Table View/Apa itu Table View|Table View]] Rekap Akademik menampilkan nilai dan kehadiran dalam satu halaman yang dapat dicari. Keduanya hanya menampilkan data dari Table sumber, jadi tidak ada salinan data baru.

## Sebelum Memulai

- Tahap [[Example/Satu Tempat untuk Data Akademik Sekolah/Menandai Remedial Otomatis]] sudah selesai dan Table Nilai berisi empat baris bertanda [[^value/enumdata|Perlu Remedial]].
- Kedua komponen dibuat di folder [[^field/folder|Akademik]].

## Membuat Kanban Papan Remedial

Kanban memakai Column berformat EnumData sebagai kolom papan. Dengan Column [[^field/column|Tindak Lanjut]], papan memiliki tiga kolom: Perlu Remedial, Remedial Dijadwalkan, dan Selesai.

1. Klik kanan folder [[^field/folder|Akademik]] ➜ [[^field/add|Add]] ➜ [[^field|Interface]] ➜ [[^field/kanban|Kanban]].
2. Isi [[^field|Name]] dengan `Papan Remedial` dan [[^field|Description]] dengan `Tindak lanjut nilai di bawah batas tuntas`.
3. Pada [[^field|Table - Column]], pilih Table [[^field/table|Nilai]] dengan Column [[^field/column|Tindak Lanjut]].
4. Klik [[^button|Create]].

![[Example/Satu Tempat untuk Data Akademik Sekolah/Memantau Nilai dan Remedial/add-kanban-papan-remedial.png|Dialog Create Kanban dengan Table - Column Nilai - Tindak Lanjut]]

<!--
  * [TODO] Ganti placeholder dengan screenshot dialog Create Kanban yang sudah terisi. Anotasi: (1) Name, (2) Table - Column.
-->

>**success** Papan Remedial tampil
>Halaman kerja Kanban [[^field/kanban|Papan Remedial]] menampilkan kolom Perlu Remedial berisi empat kartu. Kolom Remedial Dijadwalkan dan Selesai masih kosong.

## Mengatur Isi Kartu

Tanpa pengaturan, kartu hanya menampilkan Alias Table Nilai (nama penilaian). Atur templat kartu agar guru langsung melihat nama siswa, mata pelajaran, dan nilai. Selengkapnya lihat [[Docs/Modul Interface/Kanban/Mengatur Templat]].

1. Klik tombol [[^button/nolabel/gear]] pada header kolom Perlu Remedial.
2. Pastikan toggle [[^field|Column Template]] nonaktif (Global), agar templat berlaku untuk semua kolom di papan ini.
3. Klik [[^button/add|Add Header Column]], lalu pilih Column [[^field/column|Siswa]].
4. Klik [[^button/add|Add Body Column]] dua kali, lalu pilih Column [[^field/column|Mata Pelajaran]] dan [[^field/column|Nilai]].
5. Klik [[^button/add|Add Footer Column]], lalu pilih Column [[^field/column|Penilaian]].
6. Klik [[^button|Update]].

![[Example/Satu Tempat untuk Data Akademik Sekolah/Memantau Nilai dan Remedial/setup-kanban-template.png|Modal Setup Kanban Template dengan Header Siswa, Body Mata Pelajaran dan Nilai, serta Footer Penilaian]]

<!--
  * [TODO] Ganti placeholder dengan screenshot modal Setup Kanban Template yang sudah terisi.
-->

>**success** Kartu lebih informatif
>Setiap kartu menampilkan nama siswa di bagian atas, mata pelajaran dan nilai di bagian tengah, serta nama penilaian di bagian bawah.

## Menindaklanjuti Remedial

Guru memindahkan kartu sesuai perkembangan remedial. Memindahkan kartu mengubah nilai Column Tindak Lanjut pada Table Nilai.

1. Klik kanan kartu milik Dimas Saputra.
2. Pilih [[^field|Move To]] ➜ [[^field|Remedial Dijadwalkan]].

Anda juga dapat menyeret kartu (*drag and drop*) ke kolom tujuan.

>**success** Status berpindah
>Kartu Dimas Saputra pindah ke kolom Remedial Dijadwalkan. Saat Table Nilai dibuka, Tindak Lanjut baris Dimas berisi [[^value/enumdata|Remedial Dijadwalkan]].

![[Example/Satu Tempat untuk Data Akademik Sekolah/Memantau Nilai dan Remedial/kanban-papan-remedial.png|Kanban Papan Remedial dengan tiga kartu Perlu Remedial dan satu kartu Remedial Dijadwalkan]]

<!--
  * [TODO] Ganti placeholder dengan screenshot halaman kerja Kanban setelah satu kartu dipindahkan.
-->

## Membuat Table View Rekap Akademik

Table View menampilkan beberapa Data dari Table berbeda dalam satu halaman. Rekap Akademik berisi dua Data: nilai dan kehadiran.

1. Klik kanan folder [[^field/folder|Akademik]] ➜ [[^field/add|Add]] ➜ [[^field|Interface]] ➜ [[^field/tableview|Table View]].
2. Isi [[^field|Name]] dengan `Rekap Akademik` dan [[^field|Description]] dengan `Nilai dan kehadiran siswa dalam satu halaman`.
3. Klik [[^button|Create]].

>**success** Table View dibuat
>Halaman kerja Table View [[^field/tableview|Rekap Akademik]] terbuka tanpa Data.

## Menambahkan Data Nilai dan Kehadiran

Setiap Data pada Table View memiliki satu [[Docs/Tipe Data/Query|Query]] berkaidah [[Docs/Query/Output/Table|Table Output]]. Selengkapnya lihat [[Docs/Modul Interface/Table View/Table View Data/Menambahkan Data]].

1. Klik [[^button/add|Add Data]] di bagian bawah halaman. Data baru bernama `New Data (1)` tampil dengan Query kosong.
2. Klik kanan judul Data ➜ [[^field|Rename]], isi `Nilai Siswa`, lalu klik [[^button/ok|Ok]].
3. Klik tombol [[^button/nolabel/q]] pada judul Data untuk membuka konfigurasi Query.
4. Pilih Table [[^field/table|Nilai]] dan tampilkan Column [[^field/column|Siswa]], [[^field/column|Mata Pelajaran]], [[^field/column|Penilaian]], [[^field/column|Nilai]], dan [[^field/column|Tindak Lanjut]].
5. Klik di luar popup untuk menutupnya. Query tersimpan otomatis.
6. Ulangi langkah 1 sampai 5 untuk Data `Kehadiran Siswa` dengan Table [[^field/table|Kehadiran]] (Column Siswa, Tanggal, Status, Keterangan).

![[Example/Satu Tempat untuk Data Akademik Sekolah/Memantau Nilai dan Remedial/tableview-rekap-akademik.png|Table View Rekap Akademik dengan Data Nilai Siswa dan Kehadiran Siswa]]

<!--
  * [TODO] Ganti placeholder dengan screenshot halaman kerja Table View dengan dua Data. Anotasi: (1) judul Data dan jumlah baris, (2) tombol Q, (3) kolom Search TableView Data...
-->

>**success** Rekap dalam satu halaman
>Rekap Akademik menampilkan Data Nilai Siswa (10) dan Kehadiran Siswa (10). Ketik `Dimas` di kolom [[^field|Search TableView Data...]] untuk melihat nilai dan kehadiran Dimas sekaligus.

>**warning** Menghapus baris di Table View
>Menghapus baris dari Table View menghapusnya dari Table sumber dan tidak dapat dikembalikan. Menghapus Data atau Table View hanya menghapus Query dan konfigurasinya, data sumber tetap aman.

> **checkpoint**
> [  ] Kanban Papan Remedial menampilkan kolom Perlu Remedial, Remedial Dijadwalkan, dan Selesai.
> [  ] Kartu menampilkan siswa, mata pelajaran, nilai, dan penilaian.
> [  ] Satu kartu sudah dipindahkan ke Remedial Dijadwalkan dan perubahan terlihat di Table Nilai.
> [  ] Table View Rekap Akademik memiliki Data Nilai Siswa dan Kehadiran Siswa.
