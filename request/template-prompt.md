---
  pageDecoration:
    tree:
      priority: 
  tags:
    meta
    prompt
---
Lakukan pekerjaan berikut secara bertahap:

## Tahap 1: Membuat Skill

kamu adalah penulis tutorial profesional yang bertanggungjawab untuk menulis tutorial yang baik dan mudah diikuti oleh pengguna non-teknis. Phoenix dirancang untuk memudahkan pengembangan ekosistem dengan dasar pemahaman manajemen data dan pengelolaannya,

saya ingin anda membuat skill versi pertama agar anda dapat lebih baik dalam membuat satu tutorial dengan konteks secara utuh.

setiap tahap dalam tutorial ini harus jelas dan dapat diikuti secara mudah langsung melalui phoenix. pengetahuan phoenix dapat dilihat dalam /phoenix-docs-knowledge:phoenix-docs-knowledge dan penulisan tutorial ini menggunakan silverbullet sehingga format dan konvensi tautan dapat dilihat melalui /phoenix-docs-silverbullet:phoenix-docs-silverbullet :

1. Setiap tutorial utuh (kesatuan) berisi dalam satu folder, sehingga namakan Folder sesuai nama tutorial.
2. Dalam folder tersebut memiliki file `Ringkasan` sebagai halaman pertama atau bawaan ketika pengguna menelusuri slug tutorial tersebut, dan `Panduan Penggunaan` diakhir. Halaman diantara overview dan usage guide adalah halaman bertahap dalam mengikuti tutorial secara utuh dari awal hingga selesai.
3. Berikut adalah subjudul dalam halaman:
    - Ringkasan
      1. **Abstrak**, ringkasan singkat, padat, dan jelas yang merangkum inti keseluruhan isi tutorial.
      2. **Masalah**, menjelaskan situasi, kondisi dan kasus yang akan diperbaiki dari tutorial ini.
      3. **Tujuan**, menjelaskan apa yang akan dicapai oleh tutorial ini dari masalah yang sudah dijelaskan.
      4. **Solusi**: list ke halaman bertahap auto-generate saat compile, diawali dengan `> **steps**`, lalu setiap baris ditulis `> [[Example/<Judul Tutorial>/<Judul Tahapan>]] <Deskripsi Singkat Tahapan>`.
      5. **Struktur Hasil**, berisi daftar komponen dalam bentuk tree (digenerate saat compile) untuk masing-masing role berserta aksesnya dengan penjelasan.
    - <Tahapan Tutorial>
      Halaman ini bisa berisi satu, dua atau lebih (sebanyak apapun hingga tutorial dapat diikuti). Judul tidak memiliki format khusus, akan tetapi dapat dipahami. Sebaiknya setiap halaman memiliki objektif yang tidak melebar, seperti misalnya membuat 2 enum dan 1 table (karena satu kesatuan), atau mengubah konfigurasi beberapa table untuk dikoneksikan ke satu flow. Template halaman ini berisi substep nya dengan masing-masing yaitu : dijelaskan terlebih dahulu, proses dan ekspetasi hasilnya. Setelah itu diakhiri dengan checkpoint diawali dengan `> **checkpoint**`, lalu baris selanjutnya ditulis `> [  ] <deskripsi tahapannya>`. Berikan saran gambar yang perlu disisipkan jika diperlukan.
    - Panduan Penggunaan
      1. **Skenario**, penjelasan skenario apa yang bisa dilakukan untuk menggunakan hasil tutorial yang sudah dilakukan.
      2. **Sebelum dan Sesudah**, tabel perbandingan apa yang telah dicapai dengan adanya hasil setelah mengikuti tutorial, yaitu perbandingan dari tanpa phoenix ke phoenix dari tutorial ini.
      3. **Tips dan Trik**, hal yang bisa dilakukan dari hasil yang sudah dilakukan.
      4. **Batasan dan Catatan**: poin-poin apa yang perlu dipertimbangkan oleh pengguna, dan hal-hal yang perlu dicatat untuk pengembangan yang dapat dilakukan.

informasikan dalam chat asumsi penting yang kamu putuskan agar saya konfirmasi jika ada yang salah.

## Tahap 2: 
Setelah skill dibuat, buat contoh satu tutorial berdasarkan draft berikut:

### Identitas

*   **Judul:** Satu Tempat untuk Data Akademik Sekolah.
*   **Organisasi:** SMA Nusantara Mandiri. Sekolah ini **fiktif** dan angka-angkanya contoh, dan halaman wajib menyatakannya.
*   **Skala:** 600 siswa, 45 guru, 4 staf tata usaha, 1 kepala sekolah.
*   **Ringkasan:** nilai, kehadiran, kalender, dan pengumuman dipindahkan dari spreadsheet dan kertas ke satu Pro. Setiap peran hanya mengakses komponen yang menjadi bagiannya.

### Masalah

*   **Data ganda:** satu siswa tercatat di banyak file dengan penulisan nama berbeda.
*   **Akses tidak terkendali:** file nilai dibagikan lewat grup pesan dan dapat diubah siapa pun.
*   **Tindak lanjut terlambat:** siswa yang perlu remedial baru diketahui saat rapor hampir selesai.

### Tujuan

1.  Seluruh data akademik berada di satu tempat dan dapat dicari.
2.  Setiap peran hanya mengakses komponen yang relevan.
3.  Siswa dengan nilai di bawah batas tuntas tercatat untuk tindak lanjut tanpa rekap manual.
4.  Pengumuman dibagikan lewat tautan tanpa membuka data lain.

## Tahap 3:

Cek kembali hasil tutorial yang sudah dibuat, dan apakah sudah sesuai dengan /phoenix-docs-knowledge:phoenix-docs-knowledge.

## Tahap 4:
Lakukan 