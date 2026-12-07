---
status: release
title: "Grup WhatsApp, Spreadsheet, dan Masalah yang Tidak Pernah Selesai"
description: "Sebuah cerita pendek tentang satu keputusan yang disepakati di grup percakapan tetapi sulit ditemukan kembali, dan apa yang berubah setelah hasil obrolan dicatat di satu tempat yang terhubung dengan kegiatan dan tugasnya"
cta: Ingin melihat bagaimana Phoenix menghubungkan catatan dan tindakan di komunitas Anda?
readMinutes: 4
view: 1386
author:
  name: Phoenix Team
  role: Communication
  bio: Stories and updates from the people building Phoenix
updated: 2026-11-29
user: community
tags:
  Komunitas
  Koordinasi
  Produktivitas
---
# Grup WhatsApp, Spreadsheet, dan Masalah yang Tidak Pernah Selesai

![[Blog/2026-11-29/chat-group-and-spreadsheet.png|pengurus komunitas memeriksa ponsel dan lembar catatan di atas meja]]
*Mencari keputusan yang dulu pernah disepakati. Photo: ChatGPT AI generated*

>Bayangkan satu keputusan kecil di sebuah kelompok relawan: jadwal kerja bakti digeser dari Sabtu ke Minggu pagi. Keputusan itu disepakati di grup pada malam hari. Beberapa orang membalas “siap”, yang lain cukup memberi jempol.
>
>Dua minggu kemudian, seseorang bertanya di grup yang sama, “Jadi kerja bakti itu hari apa?” Ketua menggulir ke atas. Pesannya ada di sana, entah di mana, di bawah tumpukan pesan lain.

## Pesan itu ada, hanya tidak bisa ditunjuk

Tidak ada yang lalai di sini. Grup percakapan memang tempat paling cepat untuk menyepakati sesuatu: semua orang hadir, semua bisa menjawab, dan tidak perlu mengundang rapat. Tetapi grup dibuat untuk percakapan yang terus mengalir, bukan untuk menyimpan. Pesan baru mendorong pesan lama ke bawah, sehingga keputusan penting dan ucapan selamat pagi akhirnya sama-sama tertimbun.

Karena itu banyak kelompok menambahkan spreadsheet, dan pilihan itu masuk akal. Isinya rapi, mudah dibagikan, dan tidak perlu belajar apa-apa. Hanya saja spreadsheet menyimpan apa yang sudah dimasukkan seseorang. Kabar terbarunya tetap lahir di percakapan, lalu menunggu ada yang ingat untuk menyalinnya.

Kedua alat bekerja baik pada tugasnya masing-masing. Yang belum ada adalah jembatan di antara keduanya, dan jembatan itu biasanya adalah satu orang pengurus.

## Dari “siap” sampai benar-benar dikerjakan

Ikuti keputusan tadi, dan Anda akan melihat pengurus melewati tiga perhentian.

**Menemukannya.** Pengurus menggulir ke atas, mengetik kata kunci, atau bertanya kepada orang yang “kayaknya ingat”. Informasinya sudah ada, tetapi waktu habis untuk mencarinya.

**Memastikannya.** Ketemu dua pesan, satu menyebut Sabtu dan satu menyebut Minggu. Mana yang terakhir? Apakah spreadsheet sudah diubah? Pengurus kini bertanya kepada orang, bukan membaca catatan.

**Mengubahnya menjadi tindakan.** Bahkan setelah harinya pasti, pertanyaan berikut sudah menunggu: siapa yang membawa peralatan, siapa yang mengabari warga, siapa yang belum menjawab? Tugas-tugas itu pernah disebut di percakapan, tetapi tidak punya pemilik yang bisa dilihat. Jadi pengurus mengulang pertanyaan, mengingatkan satu per satu, atau menyusun daftarnya sendiri dari awal.

## Yang habis bukan pesannya, melainkan tenaga pengurus

Kelompok kecil biasanya sanggup menanggung ini, karena semua orang hafal siapa memegang apa. Masalahnya tumbuh pelan. Kegiatan bertambah, grup bertambah, dan pertanyaan yang sama kembali dalam bentuk baru. Pengurus menjadi pusat ingatan kelompok: dialah yang tahu keputusan mana yang berlaku dan siapa mengerjakan apa.

Ketika ia sibuk, pindah kota, atau masa kepengurusan berganti, pengetahuan itu ikut pergi. Pengurus baru menerima grup dengan riwayat pesan yang panjang dan spreadsheet yang tidak menjelaskan dirinya sendiri. Relawan yang ingin membantu pun sulit tahu pekerjaan mana yang belum ada pemiliknya.

## Bukankah komunitas hidup dari obrolan?

Benar, dan karena itu obrolan tidak perlu dipindahkan. Grup tetap tempat terbaik untuk bertanya, mengusulkan, bercanda, dan saling menyemangati. Tidak ada sistem yang bisa, atau perlu, menggantikannya.

Yang perlu rumah tetap hanya hasil dari obrolan itu: apa yang diputuskan, siapa memegang apa, dan sampai di mana. Pencatatannya tetap dilakukan orang, tetapi cukup sekali, di satu tempat, tidak disalin ke mana-mana.

## Keputusan yang sama, di tempat yang bisa ditunjuk

Phoenix dirancang agar data komunitas punya satu rumah, lalu bisa dilihat dengan banyak cara. Ikuti kembali keputusan kerja bakti tadi.

Keputusannya menjadi satu baris pada daftar kegiatan (Table), lengkap dengan tanggal dan penanggung jawab. Tugas yang lahir darinya, seperti membawa peralatan atau mengabari warga, dicatat pada daftar tugas yang terhubung ke kegiatan itu. Setiap tugas jadi tahu ia milik kegiatan mana dan siapa pemiliknya.

Status tugas memakai pilihan yang tetap (Enum), misalnya belum dimulai, sedang dikerjakan, dan selesai. Pilihan itu bisa tampil sebagai papan (Kanban): setiap tugas menjadi kartu, dan memindahkan kartu ke kolom lain mengubah catatan aslinya, selama hak aksesnya mengizinkan. Tanggal kegiatan tampil pada garis waktu (Timeline), sehingga ketika jadwal bergeser, yang diubah satu catatan, bukan sepuluh pesan.

Satu tempat juga tidak berarti semua orang boleh mengubah segalanya. Pengurus bisa memegang jadwal, koordinator memegang daftar tugas, dan relawan hanya melihat serta mengubah bagian yang menjadi urusannya (Group dan Workspace).

Pengingat pun bisa berjalan sendiri. Jadwal pada garis waktu dapat memicu sebuah alur kerja (Flow) yang mengumpulkan tugas yang belum selesai, dan hasilnya dapat diteruskan ke layanan lain yang dipakai komunitas, selama layanan itu bisa dihubungi dari Phoenix. Setiap kali alur itu berjalan, riwayatnya tercatat.

Tidak perlu memindahkan semuanya sekaligus. Mulailah dari satu kegiatan berikutnya, dengan satu daftar kegiatan dan satu daftar tugas. Spreadsheet yang ada tidak harus dibuang hari itu juga.

Kali berikutnya ada yang bertanya, “Jadi kerja bakti itu hari apa?”, jawabannya tidak lagi bergantung pada siapa yang paling ingat. Jawabannya ada di satu tempat yang bisa ditunjuk, dan grup bisa kembali mengurus hal yang membuatnya hidup.