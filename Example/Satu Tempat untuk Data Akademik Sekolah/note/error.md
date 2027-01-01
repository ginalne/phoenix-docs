---
status: draft
title: Error Penghenti - Satu Tempat untuk Data Akademik Sekolah
---
# Error Penghenti

## Column tidak dapat dipilih pada Flow Block TableData Getter dan Table Column (teratasi 2027-01-01)
- **Status:** teratasi. Pemilih Column kini mencari Column di seluruh Table dengan nama Table dan Column, lengkap dengan lokasi folder. Seluruh tutorial sudah dijalankan ulang dari Pro kosong sampai selesai.
- **Tahapan dan langkah:** [[Example/Satu Tempat untuk Data Akademik Sekolah/Menandai Remedial Otomatis]], substep "Menambahkan Flow Block", langkah mengisi [[^input|Column]] pada TableData Getter.
- **Waktu:** 2026-12-04 01:00
- **Yang terjadi:** Saat field [[^input|Column]] pada TableData Getter diklik, daftar pilihan hanya bertuliskan "Empty.". Mengetik `Nilai` juga tidak memunculkan pilihan. Peramban mencatat permintaan `GET /phoenix/api/v1/data/column/undefined` dan `GET /phoenix/api/v1/data/column/undefined?search=Nilai`, keduanya berstatus **404**. Perilaku yang sama terjadi pada block Table Column (Data › Table › Table Column). Hasilnya tetap sama setelah:
  1. Row TableData Getter dihubungkan ke Data Branch 2 yang menerima Row dari Table Row Event.
  2. Event Create Table Nilai dihubungkan ke "Deteksi Remedial : Table Row Event" lewat tombol Event pada Table Nilai.
  3. Halaman dimuat ulang.
  Klik kanan pada field Column hanya menampilkan Copy Value dan Paste Value, tanpa Change Type, dan header kolom di halaman Table tidak memiliki menu salin.
- **Yang diharapkan:** Field Column menampilkan daftar Column (misalnya Column Nilai dari Table Nilai) sehingga TableData Getter dapat membaca nilai, dan TableData Setter dapat mengisi Column Tindak Lanjut.
- **Dampak:** Otomasi remedial tidak dapat dibangun. TableData Getter (membaca Nilai) dan TableData Setter (mengisi Tindak Lanjut) memerlukan Column, dan tidak ada block lain yang dapat mengambil nilai satu Column dari Row tanpa memilih Column. Karena itu sisa halaman [[Example/Satu Tempat untuk Data Akademik Sekolah/Menandai Remedial Otomatis]] (mulai "Menambahkan Flow Block" sampai "Mencatat Nilai dan Memeriksa Hasil") belum dapat diuji. Halaman berikutnya juga belum diuji karena pengujian dihentikan sesuai aturan.
- **Yang perlu diperbaiki:** Pemilih Column pada Flow Block (TableData Getter, TableData Setter, Table Column, dan kemungkinan Equal Condition pada Query) mengirim ID Table `undefined`. Perlu cara memilih Table lebih dulu, atau pencarian Column lintas Table seperti pemilih Header pada dialog Create Table.
- **Kondisi Phoenix saat berhenti:**
  - Variable `batas_tuntas` (Number, 75) sudah tersimpan.
  - Flow [[^field/flow|Deteksi Remedial]] di folder Akademik berisi Table Row Event, Data Branch 2 (Input bertipe Row), dan TableData Getter (Row terhubung ke Output 1, Column masih kosong).
  - Contoh Pulser dan Error Message bawaan sudah dihapus.
  - Event Create Table Nilai sudah terhubung ke Table Row Event milik Flow ini.
  - Table Nilai masih kosong. Jangan menambah baris Nilai sebelum Flow lengkap, karena setiap baris baru akan memicu Flow yang belum lengkap.
- **Cara melanjutkan setelah diperbaiki:** ketik "lanjutkan". Claude akan membaca progress.md dan asumsi.md, memeriksa Pro uji, lalu meneruskan dari substep "Menambahkan Flow Block" pada halaman Menandai Remedial Otomatis. Langkahnya: mengisi Column pada TableData Getter, menambahkan Variable Value, If, Data Passer 2, dan TableData Setter, menghubungkannya, lalu mencatat sepuluh nilai.

![[Example/Satu Tempat untuk Data Akademik Sekolah/Menandai Remedial Otomatis/note/column-picker-kosong.png|Field Column pada TableData Getter hanya menampilkan Empty. walaupun sudah diketik Nilai]]

![[Example/Satu Tempat untuk Data Akademik Sekolah/Menandai Remedial Otomatis/note/flow-kondisi-terhenti.png|Kondisi Blueprint Flow Deteksi Remedial saat pengujian dihentikan]]
