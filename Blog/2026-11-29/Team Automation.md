---
status: release
title: "Mengapa Otomatisasi Sulit Dipelihara oleh Tim yang Membuatnya?"
description: "Sebuah cerita pendek tentang otomatisasi yang tumbuh dari satu kebutuhan kecil hingga hanya satu orang yang memahaminya, dan apa yang berubah setelah alurnya bisa dibaca bersama"
cta: Ingin melihat bagaimana alur kerja Phoenix bisa dipahami seluruh tim Anda?
readMinutes: 4
author:
  name: Phoenix Team
  role: Communication
  bio: Stories and updates from the people building Phoenix
updated: 2026-11-30
user: enterprise
tags:
  Automation
  Workflow
  Operational
---
# Mengapa Otomatisasi Sulit Dipelihara oleh Tim yang Membuatnya?
![[Blog/2026-11-30/team-automation.png|tim operasional menelusuri alur kerja bersama di depan layar]]
*Menelusuri alur kerja bersama. Photo: ChatGPT AI generated* -- @harbimartin

Hampir setiap tim yang sudah mulai memakai otomatisasi punya satu alur yang semua orang tahu keberadaannya, tetapi hanya satu orang yang berani membukanya. Alur itu bekerja diam-diam setiap hari, dan selama tidak ada yang rusak, tidak ada yang bertanya. Masalahnya baru terasa ketika prosesnya berubah, atau ketika ada yang keluar jalur dan semua orang menoleh ke orang yang sama.

<!--
@yohanes300, ini apa? dan hub dengan yang bawah?
-->

## Dari satu kebutuhan kecil menjadi urat nadi

Bayangkan sebuah tim operasional yang lelah mengirim pengingat satu per satu. Salah satu anggotanya, yang paling akrab dengan alat otomatisasi, membuat satu alur: begitu status pesanan berubah, pesan pengingat terkirim ke bagian yang berkepentingan. Sederhana, berguna, dan semua orang senang.

**Bulan keempat.** Bagian gudang meminta hal serupa, disusul bagian keuangan. Pembuatnya menambahkan kondisi: bila nilainya sekian, kirim ke sini, bila tidak, ke sana. Beberapa alur kecil ikut menempel ke alur lama karena menyalin dari nol terasa lebih lama. Tidak ada satu pun keputusan yang tampak keliru.

**Bulan kedelapan.** Aturan pengiriman berubah, dan pembuatnya sedang cuti. Rekannya membuka alur itu dan menemukan urutan tindakan yang berlapis, kondisi yang bergantung pada kondisi lain, dan beberapa bagian yang tidak jelas masih dipakai atau tidak. Mengubahnya terasa seperti mencabut satu kabel dari panel yang tidak berlabel.

## Tidak ada yang lalai di sini

Cerita seperti ini wajar, karena otomatisasi hampir selalu lahir dari kesibukan. Orang membuatnya untuk menyelesaikan masalah hari ini, bukan untuk diwariskan. Pemahamannya tinggal di kepala pembuatnya karena logikanya tidak pernah ditulis di tempat lain. Yang kurang bukan kerajinan siapa pun, melainkan cara membuat logika itu terlihat oleh orang lain.

## Pertanyaan yang hanya bisa dijawab satu orang

Bila kebiasaan itu berjalan terus, beberapa pertanyaan sederhana pelan-pelan kehilangan jawabannya:

- Apa yang terjadi sebelum pesan itu terkirim, dan apa yang terjadi sesudahnya?
- Kondisi mana yang menentukan siapa menerima apa?
- Kalau satu proses diubah, bagian lain mana yang ikut terpengaruh?
- Ketika hasilnya keliru, bagian mana yang harus diperiksa lebih dulu?

Bagi pembuatnya, semua jawabannya ada di kepala. Bagi orang lain, setiap pertanyaan berarti membongkar alur dari awal. Maka tim mulai menghindari perubahan, dan proses yang seharusnya mengikuti kebutuhan kerja malah menyesuaikan diri dengan otomatisasi.

Akibat yang paling senyap datang sesudahnya. Karena tidak ada yang yakin, hasil otomatisasi diam-diam diperiksa ulang dengan cara lama, di sampingnya. Pekerjaan manual yang tadi dikurangi kembali, kini ditambah satu ketergantungan baru pada orang yang paham.

## Kalau begitu, lebih baik kembali ke cara manual?

Keberatan ini wajar, dan kadang jawabannya memang ya. Proses yang jarang terjadi, belum stabil, atau berdampak besar bila keliru sering lebih aman dikerjakan manual, atau setengah manual dengan persetujuan seseorang di tengahnya. Otomatisasi tidak otomatis lebih baik.

Jadi ukurannya bukan seberapa banyak yang diotomatisasi, melainkan apakah orang selain pembuatnya bisa memahami, memeriksa, dan memperbaikinya. Bila bisa, pekerjaan yang berulang pantas diserahkan kepadanya.

## Bulan kedelapan, dengan alur yang terbuka

Ulangi bulan kedelapan tadi, kali ini dengan alur yang disusun di Phoenix. Logikanya dirangkai blok demi blok di satu area kerja (Flow), sehingga rekan yang membukanya melihat sebuah gambar, bukan tumpukan aturan. Gambar itu dimulai dari pemicu, misalnya baris data yang diubah atau tombol yang ditekan, lalu diikuti garis demi garis ke tindakan berikutnya.

Sebuah langkah baru berjalan setelah langkah-langkah yang terhubung kepadanya selesai, jadi urutan di gambar adalah urutan yang berlaku. Kondisi muncul sebagai langkah tersendiri, sehingga terlihat di titik mana alur bercabang dan syarat apa yang dipakai. Untuk aturan pengiriman yang berubah, rekan itu bisa melihat bagian mana yang perlu disentuh dan apa saja yang terhubung dengannya.

Bila ada yang keliru, setiap jalannya alur tercatat berikut statusnya (Flow Activity), dan pesan kesalahan tampil di catatan itu. Penyusun juga bisa membuat alur berhenti dengan pesan tulisannya sendiri ketika data yang diharapkan tidak ada, sehingga pemeriksa tidak perlu menebak alasannya.

Gambar yang terbuka tidak berarti pekerjaannya selesai. Alur tetap perlu disusun dengan rapi: ketika banyak jalur bertemu di satu titik, urutan jalannya sulit diprediksi, jadi beberapa alur sederhana yang mudah dibaca lebih aman daripada satu alur raksasa. Dan bila sebuah alur dihentikan oleh pesan kesalahan di tengah jalan, perubahan data yang sudah dilakukan langkah sebelumnya tetap berlaku, sehingga seseorang tetap perlu memeriksa apa saja yang sudah terlanjur berubah. Phoenix membantu tim melihat dan memahami alurnya. Tanggung jawab atas hasilnya tetap di tangan orang.

Pada akhirnya, pertanyaan yang dulu hanya bisa dijawab satu orang bisa diajukan kepada siapa pun yang sedang bertugas. Alurnya tetap bekerja diam-diam setiap hari, hanya saja kini tidak ada yang perlu menunggu satu orang yang berani membukanya.