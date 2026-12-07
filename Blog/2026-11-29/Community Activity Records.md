---
status: release
title: "Cara Membuat Sistem Pencatatan Kegiatan Komunitas"
description: "Sebuah panduan pendek tentang menyatukan catatan kegiatan yang formatnya berbeda-beda, dan apa yang berubah setelah setiap kegiatan punya struktur yang sama"
cta: Ingin melihat Phoenix bekerja untuk komunitas Anda?
readMinutes: 4
view: 812
author:
  name: Phoenix Team
  role: Communication
  bio: Stories and updates from the people building Phoenix
updated: 2026-11-29
user: community
tags:
  Tutorial
  Kegiatan
  Komunitas
---
# Cara Membuat Sistem Pencatatan Kegiatan Komunitas
![[Blog/2026-11-29/community-activity-records.png|pengurus komunitas menyusun catatan kegiatan di meja rapat]]
*Pengurus komunitas menata catatan kegiatan bersama. Photo: ChatGPT AI generated*

Pertanyaan ini hampir pasti muncul di rapat pertama setiap kepengurusan baru: “Tahun lalu kita sudah mengadakan kegiatan apa saja, dan siapa yang mengurusnya?”

Jawabannya jarang berupa satu halaman. Biasanya berbunyi “sebentar, saya cari dulu di grup”, disusul menggulir percakapan berbulan-bulan ke atas, membuka beberapa dokumen dengan format yang tidak sama, lalu bertanya ke orang yang sudah tidak aktif.

## Setiap kegiatan dicatat dengan cara yang paling dekat saat itu

Tidak ada yang keliru di sini. Kegiatan yang satu dicatat di spreadsheet karena penyelenggaranya terbiasa dengan itu. Kegiatan lain dicatat di dokumen teks, atau langsung di grup obrolan. Daftar peserta ada di satu berkas, jadwal di berkas lain, dan siapa memegang apa hanya tertulis di percakapan.

Setiap pilihan itu masuk akal pada waktunya. Yang tidak pernah ada hanya satu hal: kesepakatan tentang apa yang selalu dicatat.

## Pertanyaan yang tidak bisa dijawab oleh catatan yang berbeda-beda

Selama kegiatannya sedikit dan panitianya itu-itu saja, semua orang hafal. Masalah muncul pelan-pelan, ketika kegiatan menumpuk dan pengurus bergantian.

Kegiatan mana yang pesertanya paling banyak? Siapa yang biasa memegang konsumsi? Apa yang kurang di kegiatan serupa tahun lalu? Tugas mana yang belum selesai ketika kegiatan itu berhenti di tengah jalan?

Catatan dengan format berbeda tidak bisa dibandingkan, sehingga pengurus baru tidak bisa belajar dari pengurus lama. Kegiatan yang tertunda pun sulit dilanjutkan, karena tidak jelas apa yang sudah beres dan di tangan siapa sisanya.

## Empat pertanyaan sebelum membuat catatan apa pun

Sebelum memilih alat, jawab empat pertanyaan ini bersama pengurus. Jawabannya yang menentukan isi sistem, dan wajar bila berbeda antara kelompok relawan, klub hobi, atau organisasi sosial.

1. **Apa yang selalu ingin kami ketahui dari setiap kegiatan?** Mulai dari yang sedikit: nama, tanggal, tempat, tujuan, dan tahap kegiatan saat ini. Tambahkan hal khas komunitas Anda, misalnya sponsor atau donasi, hanya bila memang selalu dibutuhkan.
2. **Siapa saja yang terlibat, dan seberapa sering orang yang sama muncul lagi?** Bila satu orang bisa ikut banyak kegiatan, catat orangnya satu kali di daftar tersendiri, lalu hubungkan ke kegiatan yang ia ikuti. Riwayat keikutsertaan terbentuk dengan sendirinya.
3. **Siapa memegang apa?** Pecah kebutuhan kegiatan menjadi tugas. Tiap tugas punya satu penanggung jawab, tenggat, dan status.
4. **Bagaimana kami ingin melihat perkembangannya?** Ada yang butuh papan tahap, ada yang butuh kalender, ada yang cukup daftar tugas yang belum selesai. Pilih satu atau dua dulu.

Hasilnya tiga daftar yang saling menunjuk: kegiatan, peserta, dan tugas.

## Satu kegiatan bulan depan, dicatat dari awal

Berikut gambaran ilustrasi, bukan sistem milik organisasi tertentu. Sesuaikan dengan jawaban Anda atas empat pertanyaan tadi. Misalkan komunitas Anda akan mengadakan satu kegiatan bulan depan.

**Bangun tiga daftar.** Di Phoenix, ketiganya berupa tabel (Table): Kegiatan, Peserta, dan Tugas. Di Peserta dan Tugas ada kolom yang menunjuk ke kegiatannya, sehingga setiap orang dan setiap pekerjaan terikat pada kegiatan yang jelas. Tahap kegiatan, seperti Rencana, Persiapan, Berlangsung, dan Selesai, dibuat sebagai daftar pilihan (Enum). Dengan begitu semua pengurus memakai istilah yang sama, dan status kehadiran peserta bisa diperlakukan serupa.

**Terima pendaftaran tanpa menyalin.** Calon peserta mengisi formulir (Form), dan setiap pengisian masuk sebagai baris baru di daftar peserta.

**Lihat perkembangan dari data yang sama.** Papan tahap (Kanban) menampilkan tiap kegiatan sebagai kartu, dan menggesernya ke tahap berikutnya mengubah statusnya di tabel. Garis waktu (Timeline) menyusun kegiatan menurut tanggal dan menandai mana yang akan datang, sedang berlangsung, atau sudah selesai. Daftar yang disaring (Table View) menampilkan, misalnya, hanya tugas yang belum selesai atau hanya peserta satu kegiatan, lengkap dengan jumlah barisnya.

**Bagi tanggung jawab sesuai peran.** Pengurus boleh mengubah semuanya. Relawan di meja registrasi cukup diberi izin mengubah daftar peserta, tanpa bisa menghapus kegiatan (Group dan Workspace).

## Bagaimana bila ini terlalu rumit untuk relawan yang selalu berganti?

Kekhawatiran itu wajar, dan memang akan terjadi bila semuanya dibangun sekaligus. Karena itu mulailah dari yang terkecil: satu daftar kegiatan dan satu formulir untuk kegiatan berikutnya. Tambahkan daftar peserta dan tugas setelah kebiasaan mencatat terbentuk, lalu papan dan garis waktu kalau pengurus memang membutuhkannya.

Kolom-kolom di atas pun hanya titik awal. Komunitas Anda boleh menghapus yang tidak terpakai dan menambah yang hanya dibutuhkan kelompok Anda.

Di rapat pertama kepengurusan berikutnya, pertanyaan tentang kegiatan tahun lalu akan tetap datang. Bedanya, seseorang tinggal membuka satu halaman.