---
  pageDecoration:
    tree:
      priority: 
  tags:
    meta
    prompt
---
Lakukan pekerjaan berikut secara bertahap tanpa menunggu perintah atau konfirmasi, terus hingga selesai. Satu-satunya alasan berhenti adalah error penghenti pada Tahap 4 (lihat Tahap 4).

## Aturan Eksekusi (berlaku di semua tahap; menang bila bertentangan dengan skill lain)

1. Jangan bertanya dan jangan menunggu jawaban. Jika ragu, ambil asumsi terbaik, catat di `./<Judul Tutorial>/note/asumsi.md`, dan sebutkan di chat.
2. Root Claude Code adalah `Example/`. Di disk, tulis file sebagai `./<Judul Tutorial>/...` dan jangan membuat folder `Example` lagi di dalamnya. Di dalam isi markdown (wikilink dan gambar), path selalu ditulis lengkap dari akar space: `Example/<Judul Tutorial>/...`.
3. /phoenix-docs-silverbullet:phoenix-docs-silverbullet hanya dipakai sebagai referensi konvensi teknis: konvensi tautan (sekaligus peta dokumentasi yang sudah ada), cara menambahkan gambar, format TODO, callout, dan gaya diagram mermaid. Abaikan semua bagian tentang prinsip bekerja, cara berpikir, cara menangani permintaan, bertanya/konfirmasi, revisi, dan "Usulan update". Aturan "contoh generik" juga tidak berlaku: tutorial ini memakai organisasi fiktif dengan nama konkret.
4. Pengetahuan perilaku produk dan label antarmuka bersumber dari /phoenix-docs-knowledge:phoenix-docs-knowledge. Tutorial menautkan ke halaman dokumentasi yang relevan sesuai konvensi tautan.
5. Skill dari Tahap 1 disimpan sebagai file markdown biasa di `.claude/skills/phoenix-example-skill/SKILL.md`. Pada Tahap 2–5, baca file ini langsung (jangan bergantung pada skill yang ter-load). Skill adalah dokumen hidup: perbarui segera setiap kali ada pelajaran baru, jangan menunggu Tahap 5.
6. Catat progres di `./<Judul Tutorial>/note/progress.md`, dibuat di awal Tahap 2 (Tahap 1 dianggap selesai jika SKILL.md ada). Isinya: checklist per tahap, per halaman tahapan, dan per substep dengan status (todo/done/blocked); komponen yang sudah dibuat di Phoenix (nama dan folder); screenshot yang sudah tersimpan; error terakhir.
7. Mekanisme lanjut: jika saya mengetik "lanjutkan", baca progress.md dan asumsi.md dulu, periksa di browser apa yang sudah ada di Phoenix, jangan membuat ulang folder atau komponen yang sudah ada, lalu teruskan dari status terakhir.
8. File di folder `note/` diberi `status: draft` agar tidak ikut terbit.

## Tahap 1: Membuat Skill

Kamu adalah penulis tutorial profesional yang bertanggung jawab menulis tutorial yang baik dan mudah diikuti pengguna non-teknis. Phoenix dirancang untuk memudahkan pengembangan ekosistem dengan dasar pemahaman manajemen data dan pengelolaannya.

Buat skill versi pertama (`/phoenix-example-skill`, disimpan sesuai Aturan Eksekusi nomor 5) agar kamu dapat membuat satu tutorial dengan konteks utuh. Skill ini harus mandiri: permintaan selanjutnya hanya memakai /phoenix-example-skill dan /phoenix-docs-knowledge:phoenix-docs-knowledge. Karena itu salin dari /phoenix-docs-silverbullet:phoenix-docs-silverbullet, apa adanya, hanya bagian berikut: tabel Konvensi tautan (utuh), catatan label, cara menambahkan gambar dan penamaan file gambar, format TODO, format callout (note, warning, danger), dan gaya diagram mermaid. Tambahkan juga: tulis dalam Bahasa Indonesia baku, sapa pembaca dengan "Anda", dan tulis label antarmuka persis seperti di aplikasi memakai konvensi tautan (`[[^field|...]]`, `[[^button|...]]`, dan seterusnya).

Setiap tahap tutorial harus jelas dan dapat diikuti langsung melalui Phoenix. Skill memuat aturan berikut:

1. Setiap tutorial utuh berada dalam satu folder yang dinamai sesuai nama tutorial.
2. Folder berisi `Ringkasan` (halaman pertama/bawaan saat slug tutorial dibuka), lalu halaman-halaman tahapan secara berurutan, dan `Panduan Penggunaan` di akhir.
3. Subjudul halaman:
   - **Ringkasan**
     1. **Abstrak**: ringkasan singkat, padat, jelas yang merangkum inti tutorial.
     2. **Masalah**: situasi, kondisi, dan kasus yang akan diperbaiki.
     3. **Tujuan**: apa yang dicapai dari masalah tersebut.
     4. **Solusi**: diawali `> **steps**`, lalu setiap baris ditulis manual: `> [[Example/<Judul Tutorial>/<Judul Tahapan>]] <Deskripsi Singkat Tahapan>`.
     5. **Struktur Hasil**: daftar komponen hasil tutorial per role (tanpa struktur tree), berupa tabel dengan kolom Komponen (judul komponen ditulis dengan `[[^field/<slug>|<Nama>]]`), Akses, dan Penjelasan.
   - **Halaman Tahapan**: jumlahnya sebanyak yang dibutuhkan agar tutorial dapat diikuti. Judul bebas tetapi mudah dipahami. Setiap halaman memiliki satu objektif yang tidak melebar (contoh: membuat 2 enum dan 1 table sebagai satu kesatuan; atau mengubah konfigurasi beberapa table untuk dikoneksikan ke satu flow). Setiap substep berisi: penjelasan, proses, lalu ekspektasi hasil. Halaman diakhiri checkpoint: baris `> **checkpoint**`, lalu baris-baris `> [  ] <deskripsi tahapan>`. Sarankan gambar yang perlu disisipkan bila diperlukan (placeholder `![[...]]` dengan TODO penempatan dan saran anotasi).
   - **Panduan Penggunaan**
     1. **Skenario**: skenario penggunaan hasil tutorial.
     2. **Sebelum dan Sesudah**: tabel perbandingan tanpa Phoenix vs dengan Phoenix.
     3. **Tips dan Trik**: hal yang bisa dilakukan dari hasil tutorial.
     4. **Batasan dan Catatan**: hal yang perlu dipertimbangkan pengguna dan pengembangan lanjutan.
4. Frontmatter Ringkasan, setiap Halaman Tahapan, dan Panduan Penggunaan (tulis sebagai YAML valid tanpa indentasi di kolom pertama):
   ---
   status: release
   title: <judul halaman>
   description: <deskripsi halaman>
   pageDecoration:
     tree:
       priority: <angka; semakin besar semakin atas>
   ---
   Penomoran priority: Ringkasan 100, tahapan 90, 80, 70, dan seterusnya (turun 10 per tahapan), Panduan Penggunaan 10.
5. Tambahkan juga file markdown dengan nama sama dengan nama folder (di disk: `./<Judul Tutorial>.md`, sejajar dengan folder-nya) berisi hanya frontmatter dan gambar:
   ---
   status: group
   title: <judul tutorial yang tampil pada pencarian>
   description: <deskripsi tutorial>
   user: <Enterprise | Education | Government | Community | Non-profit>
   level: <Beginner | Intermediate | Advanced>
   minutes: <estimasi lama menyelesaikan tutorial>
   pageDecoration:
     icon: folder
     tree:
       priority: 100
   components: <daftar komponen yang digunakan, pisah spasi, contoh: enum table timeline>
   updated: <yyyy-mm-dd>
   tags: <satu tag per baris, satu kata, bahasa Inggris; tambahkan Featured hanya bila ingin tampil di halaman depan>
   ---
   ![[Example/<slug-judul-tutorial>.png]]
   Format tags dan sisa frontmatter: jika ada tutorial lain di root `Example/` (misalnya yang memakai `how-to-create-job.png`), periksa frontmatter-nya dan ikuti format aktual yang dipakai bila berbeda dari templat ini; catat selisihnya di asumsi.md.
6. Tutorial yang memakai organisasi fiktif wajib menyatakan hal itu dalam callout `> **note**` di Ringkasan dan di Panduan Penggunaan.
7. Tambahkan ke skill, sebagai bagian terpisah, prosedur Tahap 4 (pengujian di browser), format error.md, anomali.md, saran.md, aturan screenshot, mekanisme progres/lanjutkan, dan checklist review Tahap 3/5, agar dapat dipakai pada tutorial berikutnya.
8. Setelah skill selesai, informasikan di chat asumsi penting yang kamu putuskan.

## Tahap 2: Menulis Tutorial

Baca SKILL.md, lalu buat satu tutorial utuh berdasarkan draft berikut. Rancang sendiri daftar komponen, tahapan, dan data contoh. Gunakan data sampel kecil (sekitar 10 baris per Table, 2 kelas, 3 mata pelajaran) agar dapat diuji; jelaskan bahwa data penuh dapat dimasukkan lewat impor. Tetapkan batas tuntas sebagai angka contoh. Peran (siswa, guru, staf tata usaha, kepala sekolah) dipetakan ke Group dan Workspace sesuai knowledge.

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

## Tahap 3: Pemeriksaan Awal

Cek hasil tutorial terhadap /phoenix-docs-knowledge:phoenix-docs-knowledge (perilaku, aturan akses, dampak penghapusan, label antarmuka persis, status error) dan terhadap SKILL.md (struktur halaman, frontmatter, konvensi tautan, checkpoint). Perbaiki yang tidak sesuai.

## Tahap 4: Pengujian Langsung di Browser

Browser sudah terhubung dan terlogin. Buka https://phoenix.ginalne.com/testing, atur ukuran 1920x1080, lalu buat Folder baru di root Phoenix dengan nama sesuai judul tutorial. Ikuti halaman tutorial langkah demi langkah sebagai pengguna non-teknis, tahapan demi tahapan.

1. Setiap tahapan selesai diuji, perbarui halaman tahapannya agar persis sesuai aplikasi nyata (label, urutan, ekspektasi hasil), ganti placeholder gambar dengan screenshot, dan centang checkpoint di progress.md. Sinkronkan Ringkasan dan Panduan Penggunaan bila ada perubahan.
2. Screenshot untuk setiap hal penting atau yang perlu diketahui pengguna (potong area relevan, tidak perlu seluruh halaman; tanpa kredensial atau data pribadi). Simpan di disk sebagai `./<Judul Tutorial>/<Judul Tahapan>/<file-gambar>.png`, dengan nama huruf kecil dipisah tanda hubung, dan tulis di markdown sebagai `![[Example/<Judul Tutorial>/<Judul Tahapan>/<file-gambar>.png]]`. Screenshot hasil akhir disimpan sebagai `./<slug-judul-tutorial>.png` untuk sampul.
3. Cek apakah akun untuk peran lain tersedia. Jika tidak, verifikasi akses lewat pengaturan Group dan Workspace, lalu catat keterbatasan ini di saran.md dan progress.md (jangan dijadikan penghenti).
4. **Error penghenti** (respons error atau stopper bug yang membuat tutorial tidak dapat dilanjutkan): tulis `./<Judul Tutorial>/note/error.md` berisi tahapan dan langkah, yang terjadi, yang diharapkan, dampak, apa yang perlu diperbaiki, dan cara melanjutkan setelah diperbaiki (perintah "lanjutkan"). Pastikan progress.md terbarui, lalu berhenti dan jalankan Tahap 5 hanya untuk bagian yang sudah selesai.
5. **Anomali** (bug atau keganjilan tampilan yang tidak menghentikan proses): catat di `note/anomali.md`, lalu lanjutkan.
6. **Saran**: sebagai QA profesional, catat di `note/saran.md` saran improvement dan kritik UI/UX untuk tim perencanaan Phoenix.
7. Gambar untuk ketiga catatan disimpan di `./<Judul Tutorial>/<Judul Tahapan>/note/<file-gambar>.png` dan ditulis `![[Example/<Judul Tutorial>/<Judul Tahapan>/note/<file-gambar>.png]]` bila dibutuhkan.

## Tahap 5: Review Akhir

1. Bandingkan riwayat proses (progress.md, asumsi.md, dan catatan di note/, bukan hanya riwayat chat) dengan tutorial yang dihasilkan: apakah sesuai ekspektasi, selaras (Ringkasan, Solusi, tahapan, Struktur Hasil, Panduan Penggunaan), dan tanpa kesalahan. Pastikan tidak ada TODO tersisa di halaman tutorial; yang belum bisa diselesaikan dilaporkan.
2. Review skill terhadap proses pembuatan: perbarui SKILL.md dengan pelajaran yang ditemukan (bukan hanya melaporkan), pastikan frontmatter skill valid dan dapat dipakai untuk tutorial berikutnya, dan tambahkan ringkasan perubahan di bagian akhir skill.
3. Akhiri dengan laporan singkat: apa yang selesai, apa yang berhenti atau tersisa, asumsi penting, dan perubahan skill.