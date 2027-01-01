---
status: draft
title: Saran - Satu Tempat untuk Data Akademik Sekolah
---
# Saran untuk Tim Perencanaan Phoenix

## Area Manajemen Folder
### Nama folder panjang terpotong
- **Temuan:** Nama folder "Satu Tempat untuk Data Akademik Sekolah" tampil "Satu Tempat untuk Data Akade..." dan tidak ada tooltip nama lengkap.
- **Dampak:** Pengguna sulit membedakan folder dengan awalan nama yang sama.
- **Usulan:** Tampilkan tooltip nama lengkap saat kursor di atas nama, atau izinkan panel diperlebar.
- **Prioritas:** Rendah

### Submenu Add perlu diklik
- **Temuan:** Submenu Add pada klik kanan folder tidak terbuka saat kursor diarahkan (hover), harus diklik.
- **Dampak:** Pengguna yang terbiasa dengan menu bertingkat mengira menu tidak berfungsi.
- **Usulan:** Buka submenu saat hover, atau beri tanda panah yang jelas.
- **Prioritas:** Rendah

### Variable tidak ada di submenu Data
- **Temuan:** Submenu Add › Data hanya berisi Enum, Table, dan Tree. Variable dikelola dari item Variables tersendiri.
- **Dampak:** Pengguna baru mencari Variable di menu Add dan tidak menemukannya.
- **Usulan:** Tambahkan Variable di submenu Data yang mengarah ke halaman Variables, atau beri keterangan di menu.
- **Prioritas:** Rendah

## Enum dan Table
### Pencarian di kolom Format
- **Status 2027-01-01:** sudah diterapkan.
- **Temuan:** Daftar Format panjang dan kolom pencarian Format tidak memfilter. Format Row, Date, dan EnumData ada di kelompok paling bawah.
- **Dampak:** Pengguna non-teknis harus menggulir panjang untuk format yang paling sering dipakai pada data relasional.
- **Usulan:** Aktifkan filter ketik, atau tampilkan kelompok yang sering dipakai (Row, EnumData, Date) di atas.
- **Prioritas:** Sedang

### Header menampilkan komponen seluruh Pro
- **Temuan:** Daftar Header (pilihan Enum atau Table untuk Format EnumData/Row) memuat komponen dari seluruh Pro, termasuk komponen lain bernama sama. Lokasi folder tampil kecil di atas nama. Pencarian butuh 2–3 detik dan juga mencocokkan deskripsi.
- **Dampak:** Risiko memilih Enum atau Table yang salah di Pro yang dipakai bersama.
- **Usulan:** Urutkan hasil dari folder yang sama atau terdekat lebih dulu, dan tampilkan path lengkap setelah Header dipilih (saat ini Header Row hanya menampilkan nama Table).
- **Prioritas:** Sedang

### ID baru tampil setelah Refresh
- **Status 2027-01-01:** sudah diterapkan.
- **Temuan:** Setelah Save, kolom ID baris baru kosong sampai Refresh.
- **Dampak:** Pengguna ragu apakah baris benar tersimpan dan tidak dapat langsung merujuk ID.
- **Usulan:** Isi ID dari respons server segera setelah Save.
- **Prioritas:** Rendah

### Format tanggal mengikuti bahasa peramban
- **Temuan:** Sel Date memakai input tanggal bawaan peramban (bulan/hari/tahun pada peramban berbahasa Inggris AS).
- **Dampak:** Pengguna Indonesia terbiasa hari/bulan/tahun sehingga berisiko salah input tanggal.
- **Usulan:** Tampilkan format tanggal sesuai bahasa Pro atau berikan pemilih tanggal sendiri dengan nama bulan.
- **Prioritas:** Sedang

## Akun dan peran
### Akun peran untuk pengujian
- **Status 2027-01-01:** keempat peran sudah diuji dengan akun terpisah di Phoenix lokal. Usulan fitur "lihat sebagai" tetap berlaku.
- **Temuan:** Pengujian hanya memakai satu akun (Group Administrator). Akun untuk peran guru, staf tata usaha, kepala sekolah, dan siswa tidak tersedia.
- **Dampak:** Batasan akses per peran hanya dapat diverifikasi dari pengaturan Group dan Workspace, bukan dari sudut pandang pengguna.
- **Usulan:** Sediakan fitur "lihat sebagai" (impersonate) Group atau akun uji per peran pada Pro testing.
- **Prioritas:** Sedang

## Flow
### Pemilih Column pada Flow Block
- **Status 2027-01-01:** sudah diterapkan.
- **Temuan:** Field Column pada TableData Getter dan Table Column tidak menampilkan pilihan karena aplikasi meminta `/data/column/undefined` (lihat `error.md`). Tidak ada cara lain (Change Type atau salin dari Table) untuk mengisi Column.
- **Dampak:** Otomasi yang membaca atau mengubah isi Table tidak dapat dibuat sama sekali, padahal ini skenario Flow paling umum.
- **Usulan:** Perbaiki pemilih agar mencari Column lintas Table dengan menampilkan lokasi `Folder/ Table` di atas nama Column, seperti pemilih Header di dialog Create Table. Pertimbangkan juga mengisi Table otomatis dari Table yang Event-nya terhubung ke Flow.
- **Prioritas:** Tinggi

### Block contoh pada Flow baru
- **Temuan:** Flow baru langsung berisi Pulser yang terhubung ke Error Message "Hello World! Let's Start <nama Flow>!".
- **Dampak:** Pengguna non-teknis tidak tahu apakah block itu wajib, dan menekan Trigger akan menghasilkan Activity berstatus Abort.
- **Usulan:** Jadikan Blueprint kosong dengan petunjuk "klik kanan untuk menambah block", atau tampilkan keterangan bahwa block tersebut hanya contoh.
- **Prioritas:** Rendah

### Judul dialog Create Flow
- **Status 2027-01-01:** sudah diterapkan.
- **Temuan:** Dialog pembuatan Flow berjudul "Create Table View".
- **Dampak:** Pengguna ragu apakah memilih menu yang benar.
- **Usulan:** Ganti judul menjadi "Create Flow".
- **Prioritas:** Rendah

### Daftar Change Type panjang
- **Temuan:** Change Type menampilkan sekitar 30 tipe data tanpa kolom pencarian, dan daftar harus digulir untuk Row, String, atau Number.
- **Dampak:** Memperlambat penyusunan Flow.
- **Usulan:** Tambahkan pencarian atau tampilkan tipe yang paling sering dipakai di atas.
- **Prioritas:** Rendah

### Daftar Event memuat Flow seluruh Pro
- **Temuan:** Dialog "Nilai's Table Event" menampilkan Table Row Event dari semua Flow di Pro dengan format `<nama Flow> : Table Row Event`, tanpa lokasi folder.
- **Dampak:** Pada Pro dengan banyak Flow bernama mirip, pengguna dapat menghubungkan Event ke Flow yang salah.
- **Usulan:** Tampilkan lokasi folder Flow dan urutkan Flow dari folder yang sama lebih dulu.
- **Prioritas:** Sedang

## Variable
### Jalan masuk halaman Variable
- **Status 2027-01-01:** sudah diterapkan.
- **Temuan:** Halaman Variable hanya ditemukan lewat kartu New Variable di halaman Welcome. Item Variables tidak terlihat di Area Manajemen Folder, dan pencarian folder tidak memfilter.
- **Dampak:** Pengguna yang membaca dokumentasi ("klik Variables di Area Manajemen Folder") tidak menemukan Variable.
- **Usulan:** Tampilkan Variable sebagai item tetap di Area Manajemen Folder, atau samakan dokumentasi dengan jalan masuk yang ada.
- **Prioritas:** Sedang

### Penyimpanan baris Variable
- **Status 2027-01-01:** sudah diterapkan.
- **Temuan:** Baris Variable tersimpan otomatis saat Type dipilih, disertai pesan "Error : Failed to save data", dan tampilan Type/Value kembali kosong.
- **Dampak:** Pengguna mengira data gagal tersimpan lalu mengisi ulang, atau sebaliknya mengira semua kolom tersimpan.
- **Usulan:** Simpan hanya saat Save diklik (seperti Enum dan Table), atau simpan otomatis tanpa pesan error dan tanpa mengosongkan tampilan.
- **Prioritas:** Sedang

### Block tanpa koneksi tidak berjalan
- **Temuan:** Variable Value tidak pernah berjalan bila tidak ada block lain yang terhubung ke Trigger atau inputnya, dan Flow tetap berstatus Succeed.
- **Dampak:** Pengguna melihat Flow berhasil tetapi nilai tidak ditandai, tanpa petunjuk penyebabnya.
- **Usulan:** Jalankan block pembaca data (misalnya Variable Value) secara otomatis, atau tandai block yang tidak berjalan pada Blueprint dan Activity.
- **Prioritas:** Tinggi

## Akses
### Komponen baru terbuka untuk semua Workspace
- **Temuan:** Komponen yang dibuat setelah hak akses diatur diizinkan penuh di setiap Workspace yang menjangkau foldernya.
- **Dampak:** Data baru dapat terlihat oleh siswa tanpa disadari administrator.
- **Usulan:** Warisi hak dari folder induk, atau tanyakan hak akses saat komponen dibuat.
- **Prioritas:** Tinggi

### Tombol mengikuti hak akses
- **Temuan:** Tombol Edit, Publish, Delete, dan Add Data tetap tampil bagi peran yang tidak berhak.
- **Dampak:** Pengguna mencoba aksi yang pasti ditolak.
- **Usulan:** Sembunyikan atau nonaktifkan tombol sesuai Component Access, Data Access, dan Function Access.
- **Prioritas:** Sedang

### Pemberitahuan di aplikasi
- **Temuan:** Pesan berhasil dan gagal dari server dikumpulkan, tetapi tidak ditampilkan di mana pun.
- **Dampak:** Sebagian kegagalan tidak diketahui pengguna.
- **Usulan:** Tampilkan pesan singkat (toast) untuk setiap kegagalan.
- **Prioritas:** Tinggi
