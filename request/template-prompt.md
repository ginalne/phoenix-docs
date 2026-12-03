---
  pageDecoration:
    tree:
      priority: 
  tags:
    meta
    prompt
---
Lakukan pekerjaan berikut secara bertahap, tidak perlu penundaan karena butuh perintah atau untuk konfirmasi, terus lakukan hingga selesai (kecuali karena error pada tahap 4):

## Tahap 1: Membuat Skill

kamu adalah penulis tutorial profesional yang bertanggungjawab untuk menulis tutorial yang baik dan mudah diikuti oleh pengguna non-teknis. Phoenix dirancang untuk memudahkan pengembangan ekosistem dengan dasar pemahaman manajemen data dan pengelolaannya,

saya ingin anda membuat skill versi pertama agar anda dapat lebih baik dalam membuat satu tutorial dengan konteks secara utuh.

setiap tahap dalam tutorial ini harus jelas dan dapat diikuti secara mudah langsung melalui phoenix. pengetahuan phoenix dapat dilihat dalam /phoenix-docs-knowledge:phoenix-docs-knowledge dan penulisan tutorial ini menggunakan silverbullet sehingga format dan konvensi tautan dapat dilihat melalui /phoenix-docs-silverbullet:phoenix-docs-silverbullet :

1. Setiap tutorial utuh (kesatuan) berisi dalam satu folder, sehingga namakan Folder sesuai nama tutorial.
2. Dalam folder tersebut memiliki file `Ringkasan` sebagai halaman pertama atau bawaan ketika pengguna menelusuri slug tutorial tersebut, dan `Panduan Penggunaan` diakhir. Halaman diantara Ringkasan hingga Panduan Penggunaan adalah halaman bertahap dalam implementasi tutorial secara utuh dari awal hingga selesai.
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
4. Berikut adalah frontmatter pada halaman Ringkasan, setiap Tahapan Tutorial dan Panduan Penggunaan:
---
    status: release
    title: <judul halaman>
    description: <deskripsi halaman>
    pageDecoration:
      tree:
        priority: 100 <semakin besar semakin atas (Ringkasan paling tinggi, Panduan Penggunaan paling kecil)>
---

5. Tambahkan juga markdown dengan nama yang sama dengan nama folder, dengan isi sebagai berikut (isi hanya frontmatter dan gambar):
---
    status: group
    title: <judul tutorial yang tampil pada pencarian>
    description: <deskripsi tutorial>
    user: <Enterprise | Education | Government | Community | Non-profit>
    level: <Beginner | Intermediate | Advanced>
    minutes: 25 <ekspetasi lama melakukan tutorial>
    pageDecoration:
      icon: folder
      tree:
        priority: 100 <semakin besar semakin atas (Ringkasan paling tinggi, Panduan Penggunaan paling kecil)>
    components: <daftar komponen yang digunakan, contoh: enum table timeline>
    updated: <format yyyy-mm-dd>
    tags:
      Tag1
      Tag2
      TagN <bahasa inggris, satu huruf perbaris>
      Featured <gunakan ini jika ingin berada dihalaman depan>
---
![[Example/how-to-create-job.png]]

6. informasikan dalam chat asumsi penting yang kamu putuskan agar saya dapat mengetahui jika ada yang salah.
7. Hasil dari skill akan dinamakan `/phoenix-example-skill`. salin beberapa informasi dari /phoenix-docs-silverbullet:phoenix-docs-silverbullet yang masih relevan agar permintaan selanjutnya hanya perlu menggunakan skill /phoenix-example-skill dan /phoenix-docs-knowledge:phoenix-docs-knowledge (tidak perlu menggunakan /phoenix-docs-silverbullet:phoenix-docs-silverbullet lagi).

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
Lakukan testing langung dalam https://phoenix.ginalne.com/testing dibrowser yang sedang aktif. Pastikan browser berukuran 1920x1080. Buat Folder baru dari root untuk tutorial ini.

Lakukan screenshot pada setiap hal yang dianggap penting (tidak perlu seluruh halaman) atau perlu diketahui pengguna dalam tutorial tersebut dan masukan file tersebut sesuai yang tertulis dalam tutorial (Path: `Example/<Judul Tutorial>/<Judul Tahapan>/<file-gambar>).

Berikan report error jika proses gagal atau terhenti dikarenakan respon error atau stopper bug (note/error.md), lalu informasikan apa yang perlu diperbaiki, lalu pastikan progress tetap terekam agar ketika kendala sudah diperbaiki maka bisa dilanjutkan kembali dengan perintah.

Buat catatan tersendiri (dalam folder yang sama dengan nama note/anomali.md) untuk bug atau anomali dalam tampilan walaupun tidak menghentikan proses tutorial, agar dapat dibaca oleh developer dan diperbaiki. Sebagai QA profesional, selama melakukan tutorial ini, buat catatan tersendiri (dalam folder yang sama dengan nama note/saran.md) untuk memberikan saran improvement dan kritik bagaimana UI/UX yang baik untuk catatan ke tim perencanaan phoenix. Sertakan gambar pada error.md, anomali.md dan saran.md dengan format `Example/<Judul Tutorial>/<Judul Tahapan>/note/<file-gambar> jika dibutuhkan.

## Tahap 5:
Cek kembali riwayat proses pembuatan tutorial yang sudah dilakukan, apakah ekspetasi sudah sesuai terhadap example atau tutorial yang sudah dihasilkan, apakah sudah selaras dan tidak ada kesalahan. Review juga skill terhadap proses pembuatan apakah sudah baik, dan pastikan skill dapat digunakan pada pembuatan tutorial selanjutnya.