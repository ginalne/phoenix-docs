# Prompt Editing dan Musik untuk Claude Code — Seri "Satu Malam"

## Cara pakai

1. Buat folder proyek dengan struktur berikut, lalu salin semua berkas hasil syuting ke dalamnya.

   ```
   satu-malam/
   ├── docs/        ← salin 00 s.d. 05 (dokumen paket ini)
   ├── footage/     ← semua .mp4 hasil syuting, sudah diberi nama sesuai shot list
   ├── audio/       ← rekaman suara cadangan (.m4a) dan room tone
   ├── assets/      ← logo Phoenix (PNG transparan, minimal 1000 px), font
   └── log-take.md  ← log take dari kameramen (★ = take terbaik)
   ```

2. Buka Claude Code di folder `satu-malam/`.
3. Kirim **Prompt 0** sekali. Setelah itu kirim **Prompt 1** sampai **Prompt 5**, satu per episode.
4. Tonton hasil setiap episode di HP sebelum lanjut ke episode berikutnya. Kirim revisi dengan bahasa biasa, misalnya "teks di detik 12 terlalu cepat hilang".

---

## Prompt 0 — Persiapan dan standar seri

```
Kamu adalah editor video untuk seri pendek vertikal "Satu Malam" (5 episode, Instagram Reels dan TikTok).

Baca dulu semua dokumen di folder docs/, terutama 01-script.md (script dan teks layar) dan 02-shot-list.md (kode shot). Baca juga log-take.md: pakai take bertanda ★. Jika suatu shot tidak punya ★, pilih take terakhir dan catat pilihanmu.

Siapkan alat yang dibutuhkan (ffmpeg, Python, dan pustaka yang perlu). Cek dulu apakah sudah terpasang.

STANDAR TEKNIS SEMUA EPISODE
- Output: MP4 H.264 (High profile), yuv420p, 1080x1920, 30 fps, audio AAC 48 kHz stereo 192 kbps, flag +faststart.
- Footage 4K: skala turun ke 1080x1920. Boleh crop atau zoom ringan (maksimal 115%) untuk merapikan framing.
- Loudness akhir: -14 LUFS integrated, true peak maksimal -1 dBTP.
- Dialog harus selalu terdengar jelas. Saat ada dialog, musik di-duck sekitar 12–15 dB di bawah dialog.
- Sinkronkan audio cadangan (.m4a) ke video memakai tepukan tangan atau ketukan meja di awal take. Pakai audio cadangan jika lebih jernih daripada audio HP kamera.
- Buang bagian aba-aba (penyebutan kode shot dan tepukan) dari hasil akhir.

TEKS DI LAYAR
- Font: Plus Jakarta Sans (lisensi SIL Open Font License; unduh dari Google Fonts jika belum ada di assets/). Bold untuk teks layar, SemiBold untuk subtitle.
- Teks layar (yang tertulis di kolom "Teks di layar" script): putih, ukuran sekitar 64 px, dengan bayangan atau outline hitam tipis agar terbaca di latar apa pun. Tampil minimal 1,5 detik.
- Subtitle dialog (wajib di Episode 2–5): putih, sekitar 48 px, maksimal 2 baris, kotak latar hitam transparan 50%. Tulis persis seperti dialog di script. Pertahankan ejaan gaul (gue, lo, nggak).
- Area aman: semua teks berada di antara y = 250 dan y = 1450 px, dan di antara x = 60 dan x = 960 px. Area kanan dan bawah tertutup tombol aplikasi.
- Label "Part X/5" di pojok kiri atas area aman, kecil (sekitar 36 px), di sepanjang video.

WARNA DAN GRADING
- Episode 1–2: cerah, netral, sedikit lebih kontras.
- Episode 3: sedikit lebih dingin, saturasi turun sekitar 15%.
- Episode 4: hangat seperti sore hari (suhu warna lebih kuning-oranye, highlight lembut), saturasi sedikit turun.
- Episode 5: netral hangat. Jangan menghilangkan pantulan cahaya oranye di wajah pemeran.
- Warna brand Phoenix: #FF9000. Jangan pakai warna ini di Episode 1–4.

MUSIK DAN EFEK SUARA
- Semua musik dan efek suara harus kamu buat sendiri dengan kode (sintesis, atau MIDI yang dirender dengan soundfont berlisensi bebas). Jangan memakai, meniru, atau mengambil sampel lagu yang sudah ada.
- Simpan setiap musik sebagai WAV terpisah di folder music/ beserta catatan cara pembuatannya, supaya bisa diubah nanti.

KEAMANAN KONTEN
- Layar laptop di Episode 5 tidak boleh terlihat sama sekali. Jika di take terpilih ada bagian layar yang tertangkap, beri tahu saya dan usulkan crop atau take lain.
- Jika ada wajah pengunjung (bukan pemeran) yang terlihat jelas, blur wajahnya.
- Jangan menambah teks, klaim, atau logo yang tidak ada di script.

Setelah membaca semuanya, jangan mengedit dulu. Laporkan: (1) shot yang berkasnya tidak ada, (2) take yang kamu pilih untuk setiap shot, (3) masalah yang kamu temukan. Tunggu persetujuan saya.
```

---

## Prompt 1 — Episode 1 "FINAL_fix_BENERAN"

```
Edit Episode 1 sesuai tabel EPISODE 1 di docs/01-script.md, shot E1-01 sampai E1-10, target durasi 38–42 detik.

Arahan khusus:
- Episode ini tanpa dialog. Pertahankan suasana ruang perpustakaan (room tone) sebagai dasar audio.
- Musik: buat musik komedi ringan, pizzicato senar atau marimba, tempo sekitar 100 BPM, nada mayor, volume rendah. Musik berhenti mendadak tepat saat V menutup buku di E1-10, lalu sisakan 1 detik hening.
- Efek suara: getar HP pendek yang jelas untuk E1-01 dan E1-10 (bisa memperkuat audio asli). Bunyi "ting" lembut setiap chat muncul di E1-03.
- E1-03: munculkan ketiga teks chat satu per satu, berjeda sekitar 1,5 detik, sesuai irama "ting".
- E1-05 sampai E1-09: tulisan di sticky note harus terbaca. Jika tulisan tangan di video kurang jelas, tambahkan teks layar yang sama persis di dekat sticky note. Tahan setiap tulisan minimal 1,5 detik.
- Potongan cepat dan rapat. Jangan ada jeda kosong lebih dari 0,5 detik kecuali di akhir.
- Teks akhir: "Part 1/5" dan "lanjut → Part 2".

Ekspor ke output/E1_FINAL_fix_BENERAN.mp4 dan buat juga satu gambar sampul 1080x1920 dengan teks: "SATU MALAM · Part 1 · FINAL_fix_BENERAN" (warna netral, tanpa oranye).
```

## Prompt 2 — Episode 2 "Rapat Ketujuh"

```
Edit Episode 2 sesuai tabel EPISODE 2 di docs/01-script.md, shot E2-01 sampai E2-12, target durasi 42–46 detik.

Arahan khusus:
- Tidak ada musik di bawah dialog. Komedinya bergantung pada timing dan hening.
- E2-05: pertahankan jeda hening sekitar 2 detik sebelum Yohan berkata "…gue juga". Teks "Banner: 3. Budget: 1." muncul tepat setelah kalimat itu.
- E2-07: pakai whip pan yang paling rapi. Jika perlu, tambahkan efek suara whoosh pendek di setiap perpindahan.
- Di akhir (E2-12), setelah "Yaaah…", buat musik sting komedi pendek 2–3 detik (contoh: tuba atau trombon turun, "wah-wah-wah"), dibuat sendiri dengan kode.
- Subtitle wajib untuk semua dialog.
- Teks akhir: "Part 2/5" dan "lanjut → Part 3".

Ekspor ke output/E2_Rapat_Ketujuh.mp4 beserta sampul "SATU MALAM · Part 2 · Rapat Ketujuh".
```

## Prompt 3 — Episode 3 "Link-nya Kebuka"

```
Edit Episode 3 sesuai tabel EPISODE 3 di docs/01-script.md, shot E3-01 sampai E3-10, target durasi 42–46 detik.

Arahan khusus:
- Nada berubah dari komedi ke drama. Potongan lebih lambat dari Episode 1–2.
- Musik: piano solo, nada minor, tempo sekitar 70 BPM, sederhana (nada tunggal atau akor tipis). Masuk pelan mulai E3-06 (sekitar detik 20) dan sedikit membesar di E3-09.
- Simpan motif melodi piano ini sebagai "motif_satu_malam" karena akan dipakai lagi di Episode 5 dalam versi mayor.
- E3-04: munculkan dua teks chat satu per satu. Tanpa bunyi "ting", biarkan hening agar terasa berat.
- E3-08: tahan wide shot bertiga minimal 3 detik tanpa dialog.
- Grading: sedikit dingin, saturasi turun.
- Subtitle wajib.
- Teks akhir: "Part 3/5" dan "lanjut → Part 4".

Ekspor ke output/E3_Link_nya_Kebuka.mp4 beserta sampul "SATU MALAM · Part 3 · Link-nya Kebuka".
```

## Prompt 4 — Episode 4 "Lima Tahun"

```
Edit Episode 4 sesuai tabel EPISODE 4 di docs/01-script.md, shot E4-01 sampai E4-09, target durasi 42–46 detik.

Arahan khusus:
- Musik: gitar akustik petikan pelan (fingerstyle), sekitar 72 BPM, hangat tapi sedih. Volume rendah di bawah dialog.
- Musik berhenti tepat setelah Harbi berkata "Kasih gue satu malam." (E4-07). E4-08 dan E4-09 berjalan dalam hening.
- E4-09: layar hitam dengan teks "Part 4/5" dan, di bawahnya, teks besar "Besok." Tahan sekitar 3 detik.
- Grading: suasana sore hangat. Ini episode paling hangat di seri.
- Subtitle wajib.

Ekspor ke output/E4_Lima_Tahun.mp4 beserta sampul "SATU MALAM · Part 4 · Lima Tahun".
```

## Prompt 5 — Episode 5 "Satu Malam"

```
Edit Episode 5 sesuai tabel EPISODE 5 di docs/01-script.md, shot E5-01 sampai E5-17, target durasi 56–60 detik.

Arahan khusus:
- Bagian cerita (E5-01 sampai E5-11) sekitar 40 detik. Awali dengan hening: hanya room tone sampai Harbi mulai bicara di E5-03.
- Musik: mulai pelan di E5-03 memakai "motif_satu_malam" dari Episode 3, tetapi sekarang dalam nada MAYOR dan lebih terang (piano dengan sedikit string pad). Naik perlahan sampai E5-11.
- E5-12: musik berhenti total. Layar hitam, teks putih "Kamu baru saja menonton 5 episode iklan." Tahan 3 detik.
- E5-13: piano masuk kembali. Teks "Ceritanya fiksi. Masalahnya nyata."
- E5-14 bersifat opsional. Buat DUA versi ekspor:
  (a) dengan kartu "Ketiga pemeran adalah tim di balik Phoenix."
  (b) tanpa kartu tersebut (kartu berikutnya maju sekitar 2 detik).
- E5-15: logo Phoenix dari assets/ di tengah, dengan tagline "Build FAST Ecosystem, Building The Future" di bawahnya. Latar #FF9000 dengan logo putih, atau latar hitam dengan aksen #FF9000. Pilih yang logonya paling jelas terbaca. Musik mencapai puncak di sini.
- E5-16: "Akses awal gratis untuk organisasi non-profit."
- E5-17: "Book a call → phoenix.ginalne.com". Tahan minimal 3 detik. Musik selesai dengan akhiran yang rapi, bukan fade terpotong.
- Kartu teks bertransisi dengan fade pendek (sekitar 0,3 detik) atau potongan bersih. Jangan memakai animasi berlebihan.
- Pastikan tidak ada bagian layar laptop yang terlihat di shot mana pun.
- Subtitle wajib untuk dialog.

Ekspor ke:
- output/E5_Satu_Malam_dengan_kartu_tim.mp4
- output/E5_Satu_Malam_tanpa_kartu_tim.mp4
Buat sampul "SATU MALAM · Part 5 · Satu Malam" dengan aksen #FF9000.
```

---

## Prompt pemeriksaan akhir (setelah kelima episode selesai)

```
Periksa kelima video di folder output/:
1. Spesifikasi teknis sesuai standar Prompt 0 (resolusi, fps, codec, loudness -14 LUFS, true peak ≤ -1 dBTP). Ukur dengan ffprobe dan filter loudnorm atau ebur128, lalu laporkan angkanya.
2. Semua teks layar dan subtitle sama persis dengan docs/01-script.md. Laporkan setiap perbedaan, termasuk salah ketik.
3. Kata "Phoenix" dan warna #FF9000 tidak muncul di Episode 1–4.
4. Semua teks berada di dalam area aman.
5. Durasi setiap episode sesuai target.
6. Buat satu gambar kontak (contact sheet) per episode berisi frame setiap 2 detik, supaya saya bisa memeriksa visual dengan cepat.
Laporkan hasilnya dalam tabel. Jangan mengubah video tanpa persetujuan saya.
```
