# PROPOSAL JASA

## Technical & Financial Service Proposal

**Phoenix — Digital Ecosystem & Workflow Solutions**

**Software Implementation and Hosted SaaS Subscription Service**

---

**Ditujukan Kepada:** Komunitas Parsibo

**Disusun Oleh:** Harbi Martin

| Informasi | Keterangan |
|---|---|
| **Nomor Dokumen** | PHX-PP-2026-0001 |
| **Tanggal** | 11 November 2026 |
| **Berlaku Sampai** | 31 Desember 2026 |
| **Confidentiality** | Confidential |

---

## Kontrol Dokumen

| Elemen | Keterangan |
|---|---|
| Judul dokumen | Proposal Penawaran Jasa — Pilot Project Implementasi Phoenix dan Layanan Hosted SaaS untuk Sistem Data Silsilah dan Pendataan Anggota Komunitas Parsibo |
| Nomor dokumen | PHX-PP-2026-0001 |
| Versi / tanggal revisi | 0.1 / |
| Disusun oleh | Harbi Martin |
| Ditujukan kepada | Komunitas Parsibo |
| Status dokumen | Untuk ditinjau |
| Klasifikasi | Confidential |

---

## 1. Ringkasan Eksekutif

Parsibo membutuhkan solusi untuk mengatur dan mengelola seluruh data silsilah keturunan dari Parsibo sebagai marga.

Phoenix menawarkan solusi melalui platform teknologi yang memungkinkan organisasi membangun sistem data silsilah terintegrasi, mengelola data silsilah sesuai kebutuhan, merancang workflow data silsilah mulai dari pendaftaran sampai kategori kelompok, dan menghubungkan berbagai proses pendataan silsilah dalam satu ekosistem.

Melalui proposal ini, Phoenix mengajukan layanan Digital Platform yang bertujuan untuk membantu Parsibo mencapai:

- Keutuhan data silsilah keturunan Himpunan Parsibo.
- Himpunan data yang terorganisir sesuai kebutuhan.

Solusi ini akan dirancang berdasarkan kebutuhan dan kondisi operasional, dengan mempertimbangkan skalabilitas serta kemungkinan pengembangan di masa mendatang.

Phoenix adalah platform yang dikembangkan dan dimiliki oleh Phoenix — Ginalne, dan disediakan sebagai layanan Hosted SaaS. Phoenix di-host dan dikelola oleh Phoenix, sedangkan Komunitas Parsibo mengaksesnya melalui internet. Komunitas Parsibo tidak membeli atau memiliki software, tetapi memperoleh hak penggunaan selama layanan berlangganan aktif.

Kerja sama ini terdiri dari dua bagian: Implementation Fee, yaitu biaya sekali bayar untuk implementasi awal, dan Monthly SaaS Subscription Fee, yaitu biaya bulanan agar Phoenix tetap aktif dan dapat digunakan setelah implementasi selesai.

## 2. Pemahaman Kebutuhan

Berdasarkan diskusi dan kebutuhan awal, kami memahami beberapa kondisi berikut:

- Pencatatan silsilah yang masih tersebar.
- Pencatatan biodata anggota yang masih manual.
- Kebutuhan sistem pengumpulan, pemeliharaan, dan akses data.

## 3. Tujuan

Proyek ini memiliki beberapa tujuan utama:

- Memusatkan data Komunitas Parsibo pada satu platform.
- Menyatukan pengelolaan data dan workflow Komunitas Parsibo.
- Mengurangi pekerjaan manual dan repetitif.
- Memberikan pondasi basis data yang dapat dikembangkan sesuai pertumbuhan organisasi.

---

## 4. Pengajuan Solusi

### 4.1 Ringkasan Pengajuan Solusi

Phoenix akan membantu Komunitas Parsibo membangun ekosistem digital yang disesuaikan dengan kebutuhan pendataan silsilah dan anggota. Solusi dirancang agar tidak hanya menyimpan data, tetapi juga menjaga konsistensinya melalui otomasi penomoran anggota dan kenaikan kelas pendidikan anak.

| Ruang Lingkup | Pengajuan Solusi | Deskripsi |
|---|---|---|
| Manajemen Data | Tree untuk silsilah, Table untuk biodata anggota, Enum untuk data rujukan | Setiap individu menjadi Node pada Tree sehingga hubungan orang tua dan anak terjaga. Biodata lengkap disimpan di Table dan terhubung ke Node. Enum menyeragamkan pilihan seperti status, wilayah, dan jenis hubungan. |
| Interface | Canvas dashboard | Canvas untuk menampilkan ringkasan data anggota. |
| Otomasi Data | Flow untuk penomoran anggota dan otomasi naik kelas | Nomor anggota diberikan otomatis sesuai aturan penomoran yang disepakati. Data pendidikan anak (kelas dan jenjang) diperbarui otomatis ketika anak naik kelas, berdasarkan aturan yang disepakati pada tahap Requirement Analysis. |
| Manajemen Akses | Group dan Workspace per peran | Admin pusat, koordinator wilayah, dan pengurus memiliki ruang kerja dan hak akses (Data, Component, Function) yang berbeda. |

### 4.2 Ruang Lingkup Solusi

Agar nilai solusi dapat dibuktikan dengan risiko dan biaya yang terukur, pilot dibatasi sebagai berikut:

| Parameter | Batas Pilot |
|---|---|
| Cakupan data | Satu kelompok keluarga besar atau garis keturunan terpilih |
| Jumlah data awal | Hingga 4000 anggota |
| Pengguna aktif | Hingga 20 pengguna (admin, koordinator wilayah, pengurus) |
| Peran pengguna | 3 peran: Admin Pusat, Koordinator Wilayah, Pengurus |

Pengembangan lebih luas, seperti penambahan kelompok keluarga lain, dilakukan setelah evaluasi pilot sebagai tahap lanjutan dengan proposal tersendiri.

---

## 5. Ruang Lingkup Jasa

### 5.1 Implementasi Awal (One-time)

Pekerjaan implementasi awal dibayar melalui Implementation Fee dan meliputi:

| No. | Jasa | Deskripsi |
|---|---|---|
| 1 | Requirement Analysis | Analisis kebutuhan, proses pendataan, dan penyepakatan aturan bisnis |
| 2 | System Planning | Perancangan struktur data, alur kerja, dan hak akses |
| 3 | System Configuration | Konfigurasi Tree, Table, Enum, Form, Table View, Canvas, serta Group dan Workspace |
| 4 | Workflow Development | Pengembangan alur validasi, verifikasi, dan penempatan silsilah |
| 5 | Data Migration | Pemindahan data awal (hingga 4000 anggota) dari catatan yang ada |
| 6 | Testing | Pengujian sistem dan uji penerimaan pengguna (UAT) |
| 7 | Training & Deployment | Pelatihan pengguna dan administrator, serta implementasi ke lingkungan operasional |

### 5.2 Layanan Operasional Berkelanjutan

Setelah implementasi selesai dan layanan dinyatakan live, Phoenix menyediakan layanan operasional berikut melalui Monthly SaaS Subscription Fee:

| No. | Layanan | Deskripsi |
|---|---|---|
| 1 | Software access and usage rights | Hak penggunaan Phoenix selama subscription aktif |
| 2 | Cloud hosting and infrastructure | Phoenix di-host dan dikelola oleh Phoenix — Ginalne, diakses Komunitas Parsibo melalui internet |
| 3 | Database and storage | Penyimpanan data komunitas |
| 4 | Routine backup | Pencadangan data secara berkala |
| 5 | System monitoring | Pemantauan kondisi sistem |
| 6 | Routine maintenance | Pemeliharaan rutin sistem |
| 7 | Basic technical support | Bantuan teknis dasar (lihat Bagian 9) |

## 6. Hasil Kerja Proyek

Pada akhir proyek, klien akan menerima:

- Struktur data silsilah (Tree) dan data anggota (Table, Enum) yang telah dikonfigurasi.
- Form pendaftaran anggota, Table View pencarian anggota, dan Canvas dashboard ringkasan.
- Alur kerja otomatis untuk pendaftaran, validasi, verifikasi, dan penempatan pada silsilah.
- Pengaturan Group dan Workspace sesuai peran pengguna.
- Data awal yang telah dimigrasikan (hingga 4000 anggota).
- Dokumentasi penggunaan sistem.
- Sesi pelatihan dan serah terima.

Hasil implementasi berupa konfigurasi dan pengaturan sistem yang berjalan di atas Phoenix. Penyerahan hasil kerja tidak berarti pengalihan kepemilikan software, source code, arsitektur, maupun hak kekayaan intelektual Phoenix, yang tetap dimiliki Phoenix — Ginalne.

---

## 7. Investment & Pricing

> Biaya terdiri dari dua kategori: Implementation Fee (sekali bayar) dan Monthly SaaS Subscription Fee (berulang). Estimasi Implementation Fee didasarkan pada 37 hari kerja (man-days) dengan tarif Rp 300.000 per hari.

### 7.1 One-time Implementation Fee

| No. | Description | Estimasi Usaha | Amount |
|---|---|---|---|
| 1 | Requirement Analysis | 4 hari | Rp 1.200.000 |
| 2 | System Planning | 4 hari | Rp 1.200.000 |
| 3 | System Configuration | 10 hari | Rp 3.000.000 |
| 4 | Workflow Development | 8 hari | Rp 2.400.000 |
| 5 | Data Migration (hingga 4000 anggota) | 5 hari | Rp 1.500.000 |
| 6 | Testing & UAT | 3 hari | Rp 900.000 |
| 7 | Training & Deployment | 3 hari | Rp 900.000 |
| | **Subtotal (37 hari x Rp 300.000)** | | **Rp 11.100.000** |
| | Pajak (PPN 11%, jika berlaku) | | Rp 1.221.000 |
| | **Total Implementation Fee (termasuk PPN)** | | **Rp 12.321.000** |

Jika pajak tidak berlaku, total Implementation Fee adalah Rp 11.100.000.

### 7.2 Monthly SaaS Subscription Fee

Subscription adalah pembayaran atas layanan akses dan penggunaan Phoenix selama periode berlangganan, bukan pembelian software. Biaya ini dibayarkan Komunitas Parsibo agar Phoenix tetap aktif, dapat diakses, dan beroperasi setelah implementasi selesai.

| Item | Amount |
|---|---|
| Monthly SaaS Subscription Fee | [MONTHLY SAAS SUBSCRIPTION FEE] per bulan |

**Termasuk dalam subscription** (dalam batas pilot: hingga 4000 anggota dan 20 pengguna aktif):

| Komponen | Keterangan |
|---|---|
| Software access and usage rights | Hak penggunaan Phoenix selama subscription aktif |
| Cloud hosting and infrastructure | Hosting dan infrastruktur dikelola oleh Phoenix — Ginalne |
| Database and storage | Penyimpanan data komunitas |
| Routine backup | Pencadangan data berkala [frekuensi dikonfirmasi] |
| System monitoring | Pemantauan kondisi sistem |
| Routine maintenance | Pemeliharaan rutin sistem |
| Basic technical support | Bantuan teknis dasar (lihat Bagian 9) |

**Tidak termasuk dalam subscription:**

- Pengembangan fitur baru atau perubahan alur kerja di luar ruang lingkup yang disepakati.
- Penambahan pengguna, peran, atau kelompok keluarga di luar batas pilot.
- Migrasi data di atas 4000 anggota.
- Pelatihan tambahan.
- Integrasi dengan layanan eksternal.
- Langganan layanan pihak ketiga.
- Jaminan uptime atau SLA khusus, kecuali disepakati secara terpisah.

### 7.3 Ringkasan Biaya

| Kategori | Sifat | Nilai | Penagihan |
|---|---|---|---|
| Implementation Fee | Sekali bayar | Rp 11.100.000 (sebelum pajak) | Milestone 40% / 30% / 30% |
| Monthly SaaS Subscription Fee | Berulang, per bulan | [MONTHLY SAAS SUBSCRIPTION FEE] | Di muka setiap bulan, mulai setelah layanan live dan diterima |

Pajak, jika berlaku, ditambahkan pada masing-masing tagihan.

### 7.4 Founding Community Partner

Komunitas Parsibo adalah mitra awal Phoenix (Founding Community Partner). Harga pada proposal ini merupakan kesepakatan komersial khusus untuk mitra awal. Layanan tetap berbayar, harga khusus tidak otomatis berlaku untuk periode atau klien lain, dan tidak mengubah kewajiban berlangganan maupun kepemilikan software. Masa berlaku harga khusus subscription: [KONFIRMASI].

### 7.5 Additional Costs

Item berikut tidak termasuk kecuali disebutkan secara eksplisit dalam proposal ini:

- Langganan perangkat lunak dan layanan pihak ketiga.
- Pengembangan tambahan di luar ruang lingkup yang disepakati.
- Migrasi data melebihi volume atau kompleksitas yang disepakati (di atas 4000 anggota).
- Penambahan kelompok keluarga, peran, atau pengguna di luar batas pilot.
- Biaya perjalanan dan akomodasi, jika diperlukan.

## 8. Payment Terms

### 8.1 Implementation Fee

| Milestone | Payment | Amount (belum termasuk pajak) |
|---|---|---|
| Project Confirmation | 40% | Rp 4.440.000 |
| Development Completion | 30% | Rp 3.330.000 |
| Final Delivery | 30% | Rp 3.330.000 |

Pembayaran dilakukan sesuai milestone yang disepakati dan ketentuan faktur.

### 8.2 Monthly SaaS Subscription Fee

- Subscription dibayar di muka untuk setiap bulan berlangganan.
- Penagihan subscription dimulai setelah layanan resmi dinyatakan live dan diterima oleh Komunitas Parsibo untuk penggunaan operasional, sesuai kesepakatan kedua pihak. Tanggal live dan penerimaan dicatat secara tertulis.
- Faktur subscription dikirim [X] hari sebelum awal periode dan jatuh tempo [X] hari setelah diterima.
- Implementation Fee dan subscription ditagih terpisah untuk komponen yang berbeda, sehingga tidak ada penagihan ganda.

## 9. Support & Maintenance

Dukungan pasca-implementasi disediakan sebagai bagian dari Monthly SaaS Subscription selama subscription aktif.

| Support Area | Description | Termasuk Subscription |
|---|---|---|
| Technical Support | Bantuan dasar untuk kendala teknis penggunaan | Ya |
| System Maintenance | Pemeliharaan rutin dan pemantauan sistem | Ya |
| Bug Fixes | Perbaikan cacat pada fitur yang sudah disepakati dan diimplementasikan | Ya |
| Consultation | Panduan dasar penggunaan sistem | Ya (dasar) |
| Enhancement | Fitur baru, perubahan alur kerja, dan peningkatan di luar ruang lingkup | Tidak, biaya terpisah |

**Rencana Dukungan:** Meeting online dan offline

Pengembangan fitur baru berbeda dari basic support. Estimasi usaha dan biaya disampaikan terlebih dahulu, dan pekerjaan dimulai setelah disetujui kedua pihak. Acuan tarif pekerjaan tambahan: [KONFIRMASI].

Jam layanan dukungan: [KONFIRMASI]. Phoenix belum menyediakan dukungan 24/7 dan belum menetapkan SLA atau jaminan uptime. Hal tersebut dapat disepakati secara terpisah bila dibutuhkan.

## 10. License & Usage Terms

1. Phoenix memberikan limited, non-exclusive, non-transferable, non-sublicensable right to use, yaitu hak penggunaan yang terbatas, tidak eksklusif, tidak dapat dipindahtangankan, dan tidak dapat disublisensikan kepada Komunitas Parsibo.
2. Hak penggunaan hanya berlaku selama subscription aktif.
3. Komunitas Parsibo tidak memperoleh kepemilikan atas software, source code, arsitektur, maupun hak kekayaan intelektual Phoenix. Seluruhnya tetap dimiliki Phoenix — Ginalne.
4. Phoenix digunakan hanya untuk keperluan Komunitas Parsibo, dan tidak boleh disalin, dijual kembali, dibongkar (reverse engineering), atau diakses pihak di luar komunitas.
5. Konfigurasi yang dibuat selama implementasi dapat digunakan selama subscription aktif sebagai bagian dari hak penggunaan ini. [KONFIRMASI]
6. Komunitas Parsibo tetap memiliki hak atas data komunitas yang diberikan atau dikumpulkan melalui sistem. Phoenix memproses data tersebut hanya untuk menyediakan dan mengoperasikan layanan, dan tidak menggunakannya untuk tujuan lain tanpa persetujuan Komunitas Parsibo.

## 11. Service Continuity & Termination

### 11.1 Perpanjangan Subscription

Subscription berjalan per bulan dan diperpanjang untuk bulan berikutnya selama pembayaran diterima dan tidak ada pemberitahuan berhenti dari salah satu pihak. Proyek pilot tidak mewajibkan Komunitas Parsibo berlangganan secara otomatis. Subscription dimulai hanya setelah kedua pihak menyepakatinya sesuai Bagian 8.2.

### 11.2 Keterlambatan Pembayaran

Jika pembayaran melewati jatuh tempo, Phoenix mengirim pemberitahuan tertulis. Komunitas Parsibo diberi masa tenggang [X] hari untuk menyelesaikan pembayaran, dan layanan tetap berjalan selama masa tenggang.

### 11.3 Penangguhan Akses

Jika pembayaran belum diterima setelah masa tenggang, Phoenix mengirim pemberitahuan terakhir sebelum menangguhkan akses. Selama penangguhan, data tetap tersimpan dan tidak dihapus. Akses dipulihkan setelah pembayaran diterima.

### 11.4 Berhenti Berlangganan

Komunitas Parsibo maupun Phoenix dapat mengakhiri subscription dengan pemberitahuan tertulis paling lambat [X] hari sebelum periode berikutnya.

### 11.5 Ekspor dan Penghapusan Data

1. Saat subscription berakhir atau akses ditangguhkan, Komunitas Parsibo diberi waktu [X] hari untuk meminta ekspor data komunitas dalam format yang umum digunakan [format dikonfirmasi].
2. Phoenix menyediakan hasil ekspor tersebut kepada Komunitas Parsibo.
3. Sebelum data dihapus, Phoenix mengirim pemberitahuan tertulis paling lambat [X] hari sebelumnya.
4. Data dihapus setelah masa pengambilan data berakhir, atau lebih awal atas permintaan tertulis Komunitas Parsibo setelah data diterima. Salinan cadangan dihapus paling lambat [X] hari setelahnya.

## 12. Syarat & Ketentuan

### 12.1 Asumsi dan Ketergantungan

- Komunitas Parsibo menunjuk satu penanggung jawab yang berwenang mengambil keputusan.
- Data anggota adalah data pribadi. Komunitas Parsibo selaku pemilik data bertanggung jawab memperoleh persetujuan anggota dan memastikan pengelolaannya sesuai peraturan pelindungan data pribadi yang berlaku (UU No. 27 Tahun 2022).
- Tautan pendaftaran publik hanya digunakan untuk pengisian data pendaftaran. Data yang masuk melalui tautan tersebut wajib melalui verifikasi sebelum menjadi bagian dari silsilah.

### 12.2 Ketentuan

1. Proposal ini berlaku sampai tanggal yang tercantum pada sampul.
2. Dengan menyetujui proposal ini, Komunitas Parsibo menyatakan setuju bahwa penggunaan Phoenix mengikuti ketentuan lisensi pada Bagian 10.
3. Perubahan ruang lingkup dan pengembangan tambahan memerlukan persetujuan kedua pihak dan dapat memerlukan biaya tambahan.
4. Klien bertanggung jawab menyediakan informasi, akses, dan sumber daya yang dibutuhkan.
5. Seluruh deliverable diserahkan sesuai ruang lingkup yang disepakati.
6. Informasi rahasia yang dibagikan selama proyek wajib dilindungi oleh kedua belah pihak.
7. Ketentuan tambahan dituangkan secara tertulis dan disetujui kedua pihak.

---

**Phoenix — Build Your Ecosystem. Improve How You Work.**

Website: https://phoenix.ginalne.com | Email: phoenix@ginalne.com
