# Seri "Satu Malam" — Brief Kreatif

> Paket produksi konten pendek Phoenix untuk Instagram Reels dan TikTok.
> Versi 1.0 · disusun 2 Desember 2026

## Isi paket

| No | Dokumen | Untuk siapa |
|-|-|-|
| 00 | Brief kreatif (dokumen ini) | Semua |
| 01 | [Script 5 episode](01-script.md) | Pemeran, kameramen |
| 02 | [Shot list](02-shot-list.md) | Kameramen |
| 03 | [Call sheet, properti, kostum, izin](03-call-sheet.md) | Semua, terutama penanggung jawab produksi |
| 04 | [Caption, hashtag, jadwal tayang](04-caption-dan-jadwal-tayang.md) | Admin media sosial |
| 05 | [Prompt editing dan musik untuk Claude Code](05-prompt-editing-claude-code.md) | Editor |

---

## 1. Ringkasan

| Item | Keputusan |
|-|-|
| Produk | Phoenix — phoenix.ginalne.com |
| Tujuan | Awareness (orang kenal Phoenix) dan membangun komunitas atau pengikut akun |
| Penonton | Komunitas dan panitia acara, mahasiswa dan organisasi kampus |
| Platform | Instagram Reels dan TikTok, vertikal 9:16 |
| Format | Seri 5 episode. Episode 1–4 berdurasi 35–45 detik, Episode 5 sekitar 60 detik |
| Gaya | Episode 1–2 sketsa komedi yang relate, Episode 3–4 drama mini, Episode 5 *plot twist* ala iklan Thailand |
| Bahasa | Santai Jakarta (gue/lo) |
| Suara | Dialog dan teks di layar. Episode 1 tanpa dialog karena syuting di area baca perpustakaan |
| Ajakan | **Book a call** di phoenix.ginalne.com, promo **akses awal gratis untuk organisasi non-profit** |
| Tagline | Build FAST Ecosystem, Building The Future |
| Warna brand | `#FF9000` |

## 2. Konsep besar

**Penonton tidak tahu sedang menonton iklan sampai detik terakhir Episode 5.**

Episode 1–4 adalah cerita tiga panitia komunitas baca yang menyiapkan festival kecil di Taman Ismail Marzuki. Tidak ada logo, nama produk, atau warna brand yang menonjol. Masalah yang muncul adalah masalah sehari-hari panitia: pendaftaran berantakan, tugas dobel, dan data peserta bocor. Masalahnya memuncak sampai sang ketua ingin membatalkan acara.

Episode 5 menyelesaikan semua masalah itu dalam satu malam, lalu dibuka dengan kalimat:

> **"Kamu baru saja menonton 5 episode iklan."**

### Kenapa formatnya begini

- Iklan Thailand berhasil karena penonton lebih dulu peduli pada tokohnya, baru kemudian tahu mereknya. Kita meniru urutan itu.
- Setiap masalah di Episode 1–3 dipasangkan dengan satu jawaban di Episode 5. Penonton yang mengikuti seri akan merasakan "oh, itu toh jawabannya".
- Seri 5 episode mendorong orang membuka profil untuk mencari episode lain. Ini mendukung tujuan menambah pengikut.

### Peta masalah dan jawaban

| Episode | Masalah | Jawaban di Episode 5 | Fitur Phoenix |
|-|-|-|-|
| 1 | Pendaftaran lewat chat dan file "FINAL" berlapis | "Satu link. Yang ngisi langsung masuk ke satu tabel." | **Form** yang di-*Publish*, isiannya menjadi Row di **Table** |
| 2 | Tugas dobel (3 banner), tugas penting terlewat (*sound system*) | "Ada di papan. Kartu siapa, ngerjain apa. Beres, tinggal geser." | **Kanban** dari Table dengan kolom Enum status |
| 3 | Link data peserta tersebar ke grup publik | "Cuma panitia yang dikasih akses yang bisa buka." | Hak akses lewat **Group** dan **Workspace** |
| 4 | Ketua hampir menyerah | "Kasih gue satu malam." | (jembatan emosi) |

> **Catatan akurasi.** Dialog Episode 5 hanya menyebut kemampuan yang sudah pasti ada di Phoenix: Form yang di-*Publish* menghasilkan tautan publik dan setiap pengisian menambah Row baru di Table; kartu Kanban dapat digeser antarkolom dan mengubah nilai status di data sumber; akses data diatur lewat Group dan Workspace. Script sengaja **tidak** menjanjikan deteksi data dobel, notifikasi WhatsApp, atau batas kuota pendaftar. **Jangan menambah klaim fitur saat syuting atau edit tanpa konfirmasi tim produk.**

## 3. Tokoh

Pemeran memakai nama asli supaya akting terasa natural. Cerita dan komunitasnya fiktif.

| Pemeran | Tokoh | Usia | Sifat | Arah akting |
|-|-|-|-|-|
| **Yohan** | Ketua dan pendiri komunitas | 32 | Bertanggung jawab, gampang panik, sangat sayang pada komunitasnya | Komedi: muka capek dan tahan sabar. Drama: suara pelan, jangan menangis. Emosinya lebih kuat kalau ditahan. |
| **Harbi** | Koordinator perlengkapan | 28 | Pendiam, praktis, merasa bersalah di Episode 3 | Paling sedikit bicara. Kalimat "Kasih gue satu malam" harus terasa tenang, bukan heroik. |
| **Vianney** | Admin pendaftaran dan media sosial | 25 | Ramah, teliti, kewalahan | Penggerak komedi di Episode 1. Hatinya paling terluka di Episode 3. |

**Komunitas fiktif:** Kolektif Lembar, komunitas baca yang berkumpul tiap Sabtu sore di TIM sejak lima tahun lalu.
**Acara fiktif:** Festival Lembar, Sabtu ini di TIM.

> Sebelum syuting, cek di Instagram dan TikTok bahwa "Kolektif Lembar" dan "Festival Lembar" bukan nama akun atau komunitas yang aktif. Kalau ternyata ada, ganti dengan nama lain di semua dokumen dan properti.

## 4. Aturan visual

| Aturan | Alasan |
|-|-|
| **Layar aplikasi Phoenix tidak pernah terlihat.** Di Episode 5, layar laptop menghadap pemeran. Kamera hanya menangkap pantulan cahaya oranye di wajah mereka. | Menjaga misteri, sesuai keputusan tanpa rekaman layar. Penonton penasaran lalu membuka situs. |
| Episode 1–4 **tanpa warna `#FF9000` yang mencolok** pada kostum dan properti. | Warna oranye adalah "hadiah" visual di Episode 5. |
| Episode 5 memakai aksen oranye: cahaya layar, gelas kopi atau buku bersampul oranye di meja. | Penanda halus bahwa ada yang berubah. |
| Kamera di tangan (*handheld*) dan sedikit goyang di Episode 1–2, lebih stabil dan pelan di Episode 3–5. | Komedi terasa spontan, drama terasa serius. |
| Semua tangkapan layar HP dan laptop memakai **data palsu**. | Tidak boleh ada nama atau nomor HP orang sungguhan. |

## 5. Pesan akhir (Episode 5)

Urutan kartu teks di akhir Episode 5:

1. Kamu baru saja menonton 5 episode iklan.
2. Ceritanya fiksi. Masalahnya nyata.
3. *(opsional, lihat catatan)* Ketiga pemeran adalah tim di balik Phoenix.
4. Logo Phoenix + **Build FAST Ecosystem, Building The Future**
5. Akses awal **gratis untuk organisasi non-profit**.
6. **Book a call → phoenix.ginalne.com**

> **Kartu 3 hanya dipakai jika ketiga pemeran memang tim Phoenix dan bersedia disebut begitu di depan publik.** Jika ada yang bukan tim, hapus kartu ini.
>
> **Syarat promo non-profit** (siapa yang memenuhi syarat, sampai kapan, dan apa yang gratis) harus tertulis di halaman book a call atau di caption sebelum Episode 5 tayang. Jangan sampai penonton mendaftar lalu kecewa karena syaratnya berbeda.

## 6. Etika dan kepatuhan

- **Unggah seri ini dari akun resmi Phoenix.** Konten dari akun merek sendiri tidak perlu label kemitraan berbayar. Penonton dari FYP atau Explore umumnya tidak memeriksa nama akun, jadi *twist*-nya tetap bekerja.
- Jika episode juga diunggah ulang di akun pribadi pemeran, aktifkan label konten bermerek atau kemitraan berbayar sesuai aturan platform, setidaknya di Episode 5. Lebih aman lagi di semua episode.
- Episode 5 secara jujur memberi tahu bahwa ini iklan. Episode 1–4 tidak memakai klaim palsu tentang orang atau organisasi nyata.
- Pengunjung perpustakaan dan TIM **tidak boleh terlihat jelas wajahnya** tanpa izin. Gunakan framing sempit atau latar *blur*.
- Masing-masing pemeran menandatangani izin penggunaan wajah dan suara (lihat dokumen 03).
