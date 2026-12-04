---
name: phoenix-example-skill
description: Menulis, menguji di browser, dan mereview satu tutorial Phoenix utuh di folder Example/ (format Silverbullet, Bahasa Indonesia, menyapa pembaca dengan "Anda"). Pakai skill ini setiap kali pengguna meminta tutorial, contoh kasus, atau panduan langkah demi langkah Phoenix untuk pengguna non-teknis, termasuk saat pengguna mengetik "lanjutkan" pada tutorial yang sedang berjalan. Skill ini mandiri bersama /phoenix-docs-knowledge (sumber perilaku produk dan label antarmuka).
---

# Tutorial Phoenix (folder Example)

Skill ini membuat satu tutorial Phoenix yang utuh, dapat diikuti langsung di aplikasi oleh pengguna non-teknis, dan sudah diuji di browser. Phoenix dirancang untuk memudahkan pengembangan ekosistem dengan dasar pemahaman manajemen data dan pengelolaannya, jadi setiap tutorial berangkat dari masalah pengelolaan data yang nyata dan berakhir pada hasil yang dapat dipakai.

## Sumber dan pembagian peran

| Kebutuhan | Sumber |
|-|-|
| Perilaku produk, aturan akses, dampak penghapusan, label antarmuka persis, status error | `/phoenix-docs-knowledge` (baca file referensi yang relevan sebelum menulis) |
| Struktur tutorial, frontmatter, konvensi tautan, gambar, TODO, callout, mermaid, prosedur uji, catatan QA | Skill ini |
| Fakta yang berbeda antara knowledge dan aplikasi nyata | Aplikasi nyata menang. Tulis sesuai aplikasi, lalu catat selisihnya di `note/anomali.md` atau `note/saran.md` |

Skill ini tidak memakai `/phoenix-docs-silverbullet`. Bagian teknis yang dibutuhkan sudah disalin apa adanya di bawah (konvensi tautan, catatan label, gambar, TODO, callout, mermaid).

## Aturan eksekusi

1. **Jangan bertanya dan jangan menunggu jawaban.** Jika ragu, ambil asumsi terbaik, catat di `note/asumsi.md`, dan sebutkan di chat.
2. **Root kerja adalah folder `Example/`.** Di disk, tulis file sebagai `./<Judul Tutorial>/...` relatif terhadap `Example/` dan jangan membuat folder `Example` lagi di dalamnya. Di dalam isi markdown (wikilink dan gambar), path selalu ditulis lengkap dari akar space: `Example/<Judul Tutorial>/...`.
3. **Skill ini dokumen hidup.** Perbarui segera setiap kali ada pelajaran baru (jangan menunggu review akhir) dan catat di [[#Riwayat perubahan skill]].
4. **Progres selalu ditulis ke disk** (`note/progress.md`) agar pekerjaan dapat dilanjutkan dengan perintah "lanjutkan". Lihat [[#Progres dan mekanisme lanjutkan]].
5. File di folder `note/` diberi frontmatter `status: draft` agar tidak ikut terbit.

## Prinsip penulisan

- Tulis dalam **Bahasa Indonesia baku** dan sapa pembaca dengan **"Anda"** (selalu huruf kapital).
- Kalimat aktif, singkat, konkret. Satu langkah satu aksi. Pembaca adalah pengguna non-teknis: hindari istilah pemrograman, jelaskan manfaat sebelum langkah.
- **Label antarmuka ditulis persis seperti di aplikasi** (tidak diterjemahkan, termasuk huruf besar-kecil dan titik tiga placeholder) memakai konvensi tautan: `[[^field|...]]`, `[[^button|...]]`, `[[^button/<icon>|...]]`, `[[^field/<slug>|<Nama>]]`, `[[^value/...]]`, `[[^input|...]]`, `[[^output|...]]`, dan seterusnya. Nama tombol, field, dan menu tidak dicetak tebal.
- Nama komponen, folder, dan data contoh yang dibuat pembaca ditulis `[[^field/<slug>|<Nama>]]` (slug: folder, variable, enum, table, tree, canvas, form, gallery, kanban, space, tableview, timeline, flow, group, workspace, model).
- Istilah asing yang bukan nama fitur ditulis miring (`*drag and drop*`).
- Tautkan halaman dokumentasi yang relevan sesuai [[#Konvensi tautan]] setiap kali sebuah konsep atau komponen pertama kali muncul di suatu bagian, agar pembaca dapat mendalami tanpa tutorial menjadi panjang.
- **Tutorial tidak memakai aturan "contoh generik".** Tutorial memakai satu organisasi (boleh fiktif) dengan nama konkret, dan nama itu dipakai konsisten di semua halaman, tabel data contoh, dan screenshot.
- Data contoh dibuat kecil agar dapat diuji (sekitar 10 baris per Table), lalu jelaskan bahwa data penuh dapat dimasukkan lewat impor ([[Docs/Modul Data/Table/Mengimpor]]).
- Angka contoh (misalnya batas nilai) ditulis jelas sebagai contoh dan disebut dapat diganti.

## Struktur folder dan file

Setiap tutorial utuh berada dalam satu folder yang dinamai sesuai judul tutorial.

```
Example/
├── <Judul Tutorial>.md                  ← file group (frontmatter + gambar sampul)
├── <slug-judul-tutorial>.png            ← sampul (screenshot hasil akhir)
└── <Judul Tutorial>/
    ├── Ringkasan.md                     ← halaman pertama (priority 100)
    ├── <Judul Tahapan 1>.md             ← priority 90
    ├── <Judul Tahapan 1>/               ← screenshot tahapan 1
    │   ├── <file-gambar>.png
    │   └── note/<file-gambar>.png       ← gambar untuk catatan QA
    ├── <Judul Tahapan 2>.md             ← priority 80, dan seterusnya
    ├── Panduan Penggunaan.md            ← halaman terakhir (priority 10)
    └── note/                            ← catatan kerja (status: draft)
        ├── progress.md
        ├── asumsi.md
        ├── anomali.md
        ├── saran.md
        └── error.md                     ← hanya bila ada error penghenti
```

- Urutan halaman: `Ringkasan`, halaman-halaman tahapan secara berurutan, lalu `Panduan Penggunaan`.
- **Jumlah tahapan maksimal 8** (priority 90 sampai 20) agar Panduan Penggunaan (priority 10) tetap paling bawah. Jika butuh lebih, gabungkan tahapan yang objektifnya berdekatan.
- Judul tahapan tidak diberi nomor (urutan diatur `priority`), bebas tetapi mudah dipahami, diawali kata kerja (contoh: "Membuat Data Induk Siswa").
- Nama file gambar huruf kecil dipisah tanda hubung (`table-siswa-terisi.png`).

## Frontmatter

Tulis sebagai YAML valid **tanpa indentasi di kolom pertama** (berbeda dengan halaman Docs lama yang memakai indentasi 4 spasi).

**Ringkasan, setiap Halaman Tahapan, dan Panduan Penggunaan:**

```yaml
---
status: release
title: <judul halaman>
description: <deskripsi halaman>
pageDecoration:
  tree:
    priority: <angka; semakin besar semakin atas>
---
```

Penomoran priority: Ringkasan `100`, tahapan `90`, `80`, `70`, dan seterusnya (turun 10 per tahapan), Panduan Penggunaan `10`.

**File group** `Example/<Judul Tutorial>.md` (sejajar dengan folder-nya) berisi hanya frontmatter dan gambar sampul:

```yaml
---
status: group
title: <judul tutorial yang tampil pada pencarian>
description: <deskripsi tutorial>
user: <Enterprise | Education | Government | Community | Non-profit>
level: <Beginner | Intermediate | Advanced>
minutes: <estimasi lama menyelesaikan tutorial, angka menit>
pageDecoration:
  icon: folder
  tree:
    priority: 100
components: <daftar komponen yang digunakan, pisah spasi, contoh: enum table timeline>
updated: <yyyy-mm-dd>
tags:
  - <Tag>
  - <Tag>
---
![[Example/<slug-judul-tutorial>.png]]
```

- `tags`: satu tag per baris (daftar YAML), satu kata, bahasa Inggris. Tambahkan `Featured` hanya bila tutorial ingin tampil di halaman depan.
- `components`: memakai slug komponen huruf kecil (variable, enum, table, tree, tableview, kanban, gallery, timeline, form, canvas, space, flow, group, workspace, model).
- `updated`: tanggal terakhir halaman tutorial diubah.
- Jika ada tutorial lain di root `Example/`, periksa frontmatter-nya. Bila formatnya berbeda dari templat ini, ikuti format aktual untuk `tags` dan sisa frontmatter, lalu catat selisihnya di `note/asumsi.md`. (Lihat [[#Riwayat perubahan skill]] untuk temuan pada tutorial pertama.)

## Halaman Ringkasan

Subjudul berurutan dan persis:

1. `## Abstrak`: ringkasan singkat, padat, jelas yang merangkum inti tutorial (2 sampai 4 kalimat).
2. `## Masalah`: situasi, kondisi, dan kasus yang akan diperbaiki (daftar poin dengan frasa kunci tebal).
3. `## Tujuan`: apa yang dicapai dari masalah tersebut (daftar bernomor, satu tujuan menjawab satu masalah bila memungkinkan).
4. `## Solusi`: diawali callout `> **steps**`, lalu setiap baris ditulis manual:
   ```markdown
   > **steps**
   > [[Example/<Judul Tutorial>/<Judul Tahapan>]] <Deskripsi Singkat Tahapan>
   > [[Example/<Judul Tutorial>/<Judul Tahapan>]] <Deskripsi Singkat Tahapan>
   ```
5. `## Struktur Hasil`: daftar komponen hasil tutorial **per role** (tanpa struktur *tree*), berupa tabel. Satu subjudul `###` per role, atau satu tabel dengan baris pemisah per role:
   ```markdown
   | Komponen | Akses | Penjelasan |
   |-|-|-|
   | [[^field/table|Siswa]] | Lihat dan ubah | <penjelasan> |
   ```
   Judul komponen ditulis `[[^field/<slug>|<Nama>]]`. Kolom Akses memakai bahasa sehari-hari yang konsisten (contoh: "Kelola penuh", "Lihat dan ubah", "Hanya lihat", "Lewat tautan publik").

Callout `> **note**` organisasi fiktif (lihat [[#Organisasi fiktif]]) diletakkan tepat setelah Abstrak.

## Halaman Tahapan

- Jumlahnya sebanyak yang dibutuhkan agar tutorial dapat diikuti (maksimal 8).
- **Setiap halaman memiliki satu objektif yang tidak melebar** (contoh: membuat 2 Enum dan 1 Table sebagai satu kesatuan; atau mengubah konfigurasi beberapa Table untuk dikoneksikan ke satu Flow). Tulis objektif itu di paragraf pembuka.
- Susunan halaman:
  1. Paragraf pembuka: objektif dan alasannya (menghubungkan ke Masalah di Ringkasan).
  2. `## Sebelum Memulai` (opsional): prasyarat (tahapan sebelumnya selesai, hak akses yang dibutuhkan).
  3. Substep `## <Kata kerja + objek>` berurutan. **Setiap substep berisi tiga bagian dengan urutan tetap:**
     - **Penjelasan**: satu atau dua kalimat mengapa langkah ini perlu, dengan tautan ke halaman dokumentasi komponen.
     - **Proses**: langkah bernomor, satu aksi per langkah, label antarmuka persis. Data contoh yang harus diketik ditulis dalam tabel bila lebih dari tiga isian.
     - **Ekspektasi hasil**: callout `>**success** <Judul singkat>` berisi apa yang Anda lihat setelah langkah berhasil (nama, jumlah baris, tampilan).
  4. Gambar di tempat yang membantu (lihat [[#Gambar]]).
  5. Checkpoint di akhir halaman:
     ```markdown
     > **checkpoint**
     > [  ] <deskripsi tahapan yang sudah selesai>
     > [  ] <deskripsi tahapan yang sudah selesai>
     ```
- Langkah yang berisiko (menghapus, mengganti Table sumber, mematikan akses) diberi callout `>**warning**` atau `>**danger**` sesuai knowledge.
- Sebelum diuji, sarankan gambar yang perlu disisipkan dengan placeholder `![[Example/<Judul Tutorial>/<Judul Tahapan>/<file-gambar>.png|<keterangan>]]` dan TODO penempatan beserta saran anotasi. Setelah diuji, placeholder diganti screenshot nyata dan TODO-nya dihapus.

## Halaman Panduan Penggunaan

Subjudul berurutan dan persis:

1. `## Skenario`: skenario penggunaan hasil tutorial dalam keseharian organisasi, per role atau per alur kerja. Boleh memakai diagram mermaid (lihat [[#Diagram mermaid]]).
2. `## Sebelum dan Sesudah`: tabel perbandingan tanpa Phoenix vs dengan Phoenix (kolom: Aspek, Tanpa Phoenix, Dengan Phoenix).
3. `## Tips dan Trik`: hal yang bisa dilakukan dari hasil tutorial (impor data penuh, menambah Data baru, menyesuaikan angka contoh, dan seterusnya).
4. `## Batasan dan Catatan`: hal yang perlu dipertimbangkan pengguna dan pengembangan lanjutan (batasan produk dari knowledge, risiko akses, hal yang belum diuji).

Callout `> **note**` organisasi fiktif diletakkan di awal halaman (sebelum Skenario).

## Organisasi fiktif

Tutorial yang memakai organisasi fiktif **wajib** menyatakannya dalam callout `> **note**` di Ringkasan dan di Panduan Penggunaan. Contoh:

```markdown
>**note** Organisasi fiktif
><Nama organisasi> adalah <jenis organisasi> fiktif. Nama orang, data, dan angka pada tutorial ini hanya contoh dan tidak mewakili lembaga mana pun.
```

## Konvensi tautan

|Konteks|Format|Variasi|Contoh|
|-|-|-|-|
| Halaman konsep umum | - | `[[Inisialisasi/Apa itu Pro?|Pro]]`, `[[Docs/Apa itu Komponen?|Komponen]]`, `[[Docs/Folder/Apa itu Folder?]]` | - |
| Penjelasan Antarmuka Utama |`[[Docs/Antar Muka#<Anchor>]]` | Bilah Navigasi (Header Navigation Phoenix), Area Manajemen Folder (bagian pengelolaan folder dan komponen), Halaman Kerja (antarmuka kerja komponen)| `[[Docs/Antarmuka#Area Manajemen Folder]]` |
| Penjelasan Modul |`[[Docs/Modul <Nama>/Pengenalan|<Nama>]]`  | Data, Interface, Logic, Developer | `[[Docs/Modul Developer/Pengenalan|Developer]]` |
| Halaman Styling | - |`[[Docs/Styling/Styling Class]]`| - |
| Komponen | `[[Docs/Modul <Nama>/<Komponen>/Apa itu <Nama>|<Nama>]]` | Data: Variable, Enum, Table, Tree. Interface: Table View, Gallery, Canvas, Kanban, Space, Timeline, Form. Logic: Flow. Developer: Group, Workspace, Model|`[[Docs/Modul Logic/Flow/Apa itu Flow|Flow]]`|
| Data dalam Komponen | `[[Docs/Modul <Modul>/<Komponen>/<Nama>/Pengenalan|<"Alias">]]` | Data: Enum (Enum Data “Enum Data”), Table (Table Row “Table Row”), Tree (Node “Tree Node”). Interface: Canvas (Template “Canvas Template”, Widget “Canvas Widget”), Form (Elemen “Elemen Form”), Space (Weather “Space Weather”, Environment “Space Environment”, Object “Space Object”), Table View (Table View Data “Table View Data”), Timeline (Timeline Event “Timeline Event”, Timeline Data “Timeline Data”). Logic : Flow (Flow Block “Flow Block”) | `[[Docs/Modul Interface/Canvas/Template/Pengenalan|Canvas Template]]`|
| Subhalaman Komponen Variable | `[[Docs/Modul Data/Variable/<Sub Halaman>]]` | Cara Kerja, Menambahkan Data, Mengubah Data, Menghapus Data, Antarmuka, Mengotomasi, Contoh Penggunaan, FAQ | `[[Docs/Modul Data/Variable/Cara Kerja]]` |
| Subhalaman Komponen Enum | `[[Docs/Modul Data/Enum/<Sub Halaman>]]` | Cara Kerja, Membuat Baru, Mengubah, Menghapus, Antarmuka, Strict On Field, Contoh Penggunaan, FAQ | `[[Docs/Modul Data/Enum/Cara Kerja]]` |
| Pengelolaan Enum Data | `[[Docs/Modul Data/Enum/Enum Data/<Halaman>}]]` | Menambahkan, Mengubah, Menggabungkan, Menghapus | `[[Docs/Modul Data/Enum/Enum Data/Pengenalan]]` |
| Subhalaman Komponen Table | `[[Docs/Modul Data/Table/<Sub Halaman>]]` | Cara Kerja, Membuat Baru, Mengubah, Menghapus, Antarmuka, Mengimpor, Mengotomasi, Row Form, Contoh Penggunaan, FAQ | `[[Docs/Modul Data/Table/Cara Kerja]]` |
| Pengelolaan Table Row | `[[Docs/Modul Data/Table/Table Row/<Halaman>}]]` | Menambahkan, Mengubah, Menggabungkan, Menghapus | `[[Docs/Modul Data/Table/Table Row/Pengenalan]]` |
| Subhalaman Komponen Canvas | `[[Docs/Modul Interface/Canvas/<Sub Halaman>]]` | Cara Kerja, Membuat Baru, Mengubah, Menghapus, Antarmuka, Binding, Layout, Mempublikasi, Hak Akses, Contoh Penggunaan, FAQ | `[[Docs/Modul Interface/Canvas/Cara Kerja]]` |
| Halaman Umum Canvas Widget | `[[Docs/Modul Interface/Canvas/Widget/<Halaman>}]]` | Menambahkan, Menghapus, Mengonfigurasi | `[[Docs/Modul Data/Canvas/Template/Pengenalan]]` |
| Widget Canvas | `[[Docs/Modul Interface/Canvas/Widget/<Grup>/<Nama>|Widget <Alias>` | Basic : Button (Button), Text (Text). Chart : Bar (Chart Bar), Line (Chart Line), Linear (Chart Linear), Pie (Chart Pie), Radial (Chart Radial). Interface : Gallery (Gallery), Gantt (Gantt), Kanban (Kanban), Space (Space), Table (Table), Timeline (Timeline) | `[[Docs/Modul Interface/Form/Widget/Chart/Pie|Widget Chart Pie]]` |
| Subhalaman Komponen Form | `[[Docs/Modul Interface/Form/<Sub Halaman>]]` | Cara Kerja, Membuat Baru, Mengubah, Menghapus, Antarmuka, Form Page, Submission, Mempublikasi, Hak Akses, Contoh Penggunaan, FAQ | `[[Docs/Modul Interface/Form/Cara Kerja]]` |
| Halaman Umum Elemen Form | `[[Docs/Modul Interface/Form/Elemen/<Halaman>}]]` | Menambahkan, Menghapus, Mengonfigurasi | `[[Docs/Modul Data/Form/Elemen/Pengenalan]]` |
| Halaman pendamping Properties Panel Elemen | `[[Docs/Modul Interface/Form/Elemen/<Property>|Form <Property>]]` |, State, Validators, Binding | `[[Docs/Modul Interface/Form/Elemen/State|Form State]]`|
| Pengenalan Grup Elemen Form | `[[Docs/Modul Interface/Form/Elemen/<Grup>/Pengenalan|Elemen <Grup>]]` | Layout, Display, Input | `[[Docs/Modul Data/Form/Elemen/Layout/Pengenalan|Elemen Layout]]` |
| Elemen Form | `[[Docs/Modul Interface/Form/Elemen/<Grup>/<Nama>}]]` | Layout: Accordion, Card, Full, Split. Display: Chrono, QR, Table, Text, Tooltip. Input: Basic, List, List Column, Quiz, Table, Table Column | `[[Docs/Modul Interface/Form/Elemen/Layout/Accordion]]` |
| Subhalaman Komponen Gallery | `[[Docs/Modul Interface/Gallery/<Sub Halaman>]]` | Cara Kerja, Membuat Baru, Mengubah, Menghapus, Antarmuka, Mengatur Templat, Contoh Penggunaan, FAQ | `[[Docs/Modul Interface/Gallery/Cara Kerja]]` |
| Subhalaman Komponen Kanban | `[[Docs/Modul Interface/Kanban/<Sub Halaman>]]` | Cara Kerja, Membuat Baru, Mengubah, Menghapus, Antarmuka, Mengatur Templat, Contoh Penggunaan, FAQ | `[[Docs/Modul Interface/Kanban/Cara Kerja]]` |
| Subhalaman Komponen Space | `[[Docs/Modul Interface/Space/<Sub Halaman>]]` | Cara Kerja, Membuat Baru, Mengubah, Menghapus, Antarmuka, Hak Akses, Contoh Penggunaan, FAQ | `[[Docs/Modul Interface/Space/Cara Kerja]]` 
| Penjelasan Lanjut Data Komponen Space | `[[Docs/Modul Interface/Space/<Jenis>/<Halaman>|<Halaman> Space <Jenis>]]` | Weather: Menambahkan, Menghapus, Mengubah. Environment: Menambahkan, Menghapus, Mengubah. Object: Menambahkan, Menghapus, Mengubah. | `[[Docs/Modul Interface/Space/Weather/Menambahkan|Menambahkan Space Weather]]` |
| Subhalaman Komponen Table View | `[[Docs/Modul Interface/Table View/<Sub Halaman>]]` | Cara Kerja, Membuat Baru, Mengubah, Menghapus, Antarmuka, Hak Akses, Contoh Penggunaan, FAQ | `[[Docs/Modul Interface/Table View/Cara Kerja]]` |
| Halaman Table View Data | `[[Docs/Modul Interface/Table View/Table View Data/<Halaman>]]` | Menambahkan Data, Mengatur Tampilan, Mengatur Query, Mengelola Row, Mengubah Nama, Menghapus | `[[Docs/Modul Interface/Table View/Table View Data/Menambahkan Data]]` |
| Subhalaman Komponen Timeline | `[[Docs/Modul Interface/Timeline/<Sub Halaman>]]` | Cara Kerja, Membuat Baru, Mengubah, Menghapus, Antarmuka, Contoh Penggunaan, FAQ | `[[Docs/Modul Interface/Timeline/Cara Kerja]]` |
| Halaman Data Komponen Timeline | `[[Docs/Modul Interface/Timeline/<Nama>/<Halaman>]]` | Timeline Event: Menambahkan, Mengubah, Menghapus. Timeline Data: Menambahkan, Mengatur Query, Mengganti Nama, Menghapus, Mengelola Row | `[[Docs/Modul Interface/Timeline/Timeline Event/Menambahkan]]` |
| Subhalaman Komponen Flow | `[[Docs/Modul Logic/Flow/<Sub Halaman>]]` | Cara Kerja, Membuat Baru, Mengubah, Menghapus, Antarmuka, Flow Activity, Contoh Penggunaan, FAQ | `[[Docs/Modul Logic/Flow/Cara Kerja]]` |
| Halaman Pengelolaan Flow Block | `[[Docs/Modul Logic/Flow/Flow Block/<Halaman>]]` | Menambahkan, Menghapus, Antarmuka, Menghubungkan Koneksi, Menghapus Koneksi, Aturan Koneksi, Syarat Koneksi | `[[Docs/Modul Logic/Flow/Flow Block/Menambahkan]]` |
| Pengenalan kelompok Flow Block | `[[Docs/Modul Logic/Flow/Flow Block/<Grup>/Pengenalan|Flow Block <Grup>]]` | Event, Input dan Output, Query, Operator, Modular, Chrono, Error | `[[Docs/Modul Logic/Flow/Flow Block/Event/Pengenalan|Flow Block Event]]` |
| Pengenalan kelompok Flow Block Data | `[[Docs/Modul Logic/Flow/Flow Block/Data <Grup>/Pengenalan|Flow Block Data <Grup>]]` | Variable, Enum, Table, Tree | `[[Docs/Modul Logic/Flow/Flow Block/Data Table/Pengenalan|Flow Block Data Table]]` |
| Flow Block Event | `[[Docs/Modul Logic/Flow/Flow Block/Event/<Nama>|<Alias> Block]]` | Pulser (Pulser Event), Variable Event (Variable Event), Enum Data Event (Enum Data Event), Table Row Event (Table Row Event), Tree Node Event (Tree Node Event) | `[[Docs/Modul Logic/Flow/Flow Block/Event/Pulser|Pulser Event Block]]` |
| Flow Block Data | `[[Docs/Modul Logic/Flow/Flow Block/Data <Grup>/<Nama>|<Nama> Block]]` | Variable : Add Variable, Delete Variable, Variable, Variable Getter, Variable Setter, Variable Value. Enum : Add EnumData, Delete EnumData, Enum, EnumData, EnumData Getter, EnumData Setter, EnumData Value. Table : Add Row, Delete Row, Table, Table Column, Table Row, TableData Getter, TableData Setter. Tree : Add Node, Assign Node, Delete Node, Node, Node Get Ancestor, Node Get Children, Node Get Parent, Node Setter, Tree, Tree Get Origin | `[[Docs/Modul Logic/Flow/Flow Block/Data Table/Table Row|Table Row Block]]` |
| Flow Block I/O | `[[Docs/Modul Logic/Flow/Flow Block/Input dan Output/<Nama>|<Name> Block]]` | Branch, Passer | `[[Docs/Modul Logic/Flow/Flow Block/Input dan Output/Branch|Branch Block]]` |
| Flow Block Query | `[[Docs/Modul Logic/Flow/Flow Block/Query/<Nama>|<Nama> Query Block]]` | Condition, Execute | `[[Docs/Modul Logic/Flow/Flow Block/Query/Condition|Condition Query Block]]` |
| Flow Block Operator | `[[Docs/Modul Logic/Flow/Flow Block/Operator/<Grup>/<Nama>|<Nama> Operator Block]]` | Number : Increment. String : Concatenate, Implode, Pad Left, Pad Right. Table : TableRow Parse. Object : Assign, Merge, Parse, Stringify. Boolean : If. Tree : Node Parse | `[[Docs/Modul Logic/Flow/Flow Block/Operator/Number/Increment|Increment Operator Block]]` |
| Flow Block Modular | `[[Docs/Modul Logic/Flow/Flow Block/Modular/<Grup>/<Nama>|<Alias> <Grup> Block]]` | API : HTTP Request. AI : OpenAI 4 | `[[Docs/Modul Logic/Flow/Flow Block/Modular/API/HTTP Request|HTTP Request API Block]]` |
| Flow Block Misc | `[[Docs/Modul Logic/Flow/Flow Block/<Grup>/<Nama>|<Alias> Block]]` | Chrono : Delay (Delay Chrono). Error : Error Message (Error Message) | `[[Docs/Modul Logic/Flow/Flow Block/Chrono/Delay|Delay Chrono Block]]` |
| Subhalaman Komponen Group | `[[Docs/Modul Developer/Group/<Sub Halaman>]]` | Cara Kerja, Membuat Baru, Mengubah, Menghapus, Antarmuka, Mengatur Anggota, Mengelola Akses Workspace, Contoh Penggunaan, FAQ | `[[Docs/Modul Developer/Group/Cara Kerja]]` |
| Subhalaman Komponen Workspace | `[[Docs/Modul Developer/Workspace/<Sub Halaman>]]` | Cara Kerja, Membuat Baru, Mengubah, Menghapus, Antarmuka, Mengatur Hak Akses, Contoh Penggunaan, FAQ | `[[Docs/Modul Developer/Workspace/Cara Kerja]]` 
| Subhalaman Komponen Model | `[[Docs/Modul Developer/Model/<Sub Halaman>]]` | Cara Kerja, Membuat Baru, Mengubah, Menghapus, Antarmuka, Binding, Animation, SFX, Sound Effect, Contoh Penggunaan, FAQ | `[[Docs/Modul Developer/Model/Cara Kerja]]` |
| Event | - | `[[Docs/Event/Apa itu Event|Event]]`, `[[Docs/Event/Menghubungkan Event]]` | - |
| Tipe Data|`[[Docs/Tipe Data/<Nama>]]`|Color, Tree, Expression, Mixed, Array, Boolean, Column, Number, Enum, EnumData, Complex, Month, Thing, Year, MonthYear, Text, Matrices, Node, Object, File, Query, Row, String, Table, TableData, Variable, Date, Time, DateTime, DateTimeZone|`[[Docs/Tipe Data/String]]` |
| Format Data|`[[Docs/Format Data/<Tipe Data>/<Nama>]]`|String: Short Text, Password, Email, Phone Number, Mobile Number, URL, Slug, Username, Full Name, First Name, Initial, Country Code, Postal Code, License Plate, National ID, Passport Number, Tax ID, Bank Account, IBAN, Credit Card, MAC Address, IPv4, IPv6, UUID, Emoji. Number: Number, Integer, Decimal, Percentage, Rating. Text: Long Text, Rich Text, Markdown, Note, Chat. Complex: Numeration Unit, Length Unit, Area Unit, Volume Unit, Euler Angle, Quaternion Unit, 1D Vector, 2D Vector, 3D Vector, 4D Vector, Geo, Currency. File: Attachment, Document, Media, Image, Photo, Audio, Video, Icon. Array: Popup List, Checkboxes, Direct List, Multiple Select. EnumData: Dropdown, Multiple Choices.|`[[Docs/Format Data/String/Short Text]]`      |
| Anchor di halaman yang sama|`[[#Nama Bagian]]`| - | `[[#Flow]]`       |
| Gambar|`![[Docs/Modul <Nama>/<Komponen>/<nama-gambar>.png|keterangan]]`|Nama file huruf kecil dipisah tanda hubung, ditaruh di folder komponen|`![[Docs/Modul Logic/Flow/blueprint-flow.png|Halaman kerja untuk mengelola flow block dalam komponen flow]]` |
| Menu atau contextmenu antarmuka|`[[^field/<icon>|<Label>]]`    | icon: add, delete, edit, save, copy, paste, eye, collapse, expand, import, export, [slug komponen]. Kategori dan item menu tanpa icon memakai`[[^field|<Label>]]`     |`[[^field/add|Add]]`, `[[^field|Event]]`, `[[^field|Pulser]]`  |
| Label isian, kolom isian dan teks informasi antarmuka|`[[^field|<Label>]]`|Berlaku untuk kolom isian, kolom pencarian, dan teks yang tampil di antarmuka (misalnya keterangan kosong atau informasi koordinat)|`[[^field|Name]]`, `[[^field|Search]]`, `[[^field|No Activity]]`         |
| Tombol besar |`[[^button|<Label>]]`     | Create, Update, Delete (konfirmasi)        | `[[^button|Create]]` |
| Tombol kecil dengan ikon | `[[^button/<icon>|<Label>]]` | icon: add, edit, delete, merge, publish, refresh, save, submission, event, activity, left (Prev), right (Next), x (Cancel), upload, ok (Ok), setting (Binding). | `[[^button/edit|Edit]]` |
| Tombol kecil tanpa ikon| `[[^button/empty|<Label>]]` | trigger  | `[[^button/empty|Trigger]]` |
| Tombol ikon kecil tanpa label| `[[^button/nolabel/<icon>]]` | gear, q (Query)  | `[[^button/nolabel/gear]]` |
| Nama komponen/folder/data pada baris tabel|`[[^field/<slug>|<Nama>]]`|slug: folder, variable, enum, table, canvas, form, gallery, kanban, space, tableview, timeline, flow, group, workspace, model|`[[^field/tableview|Daftar Pelanggan]]`|
| Nilai Boolean|`[[^value/boolean/allow]]`, `[[^value/boolean/disallow]]`, `[[^value/boolean/true]]`, `[[^value/boolean/disallow]]`|Gunakan di dalam tabel dan kalimat, bukan teks tebal|`[[^value/boolean/false]]`  |
| Pilihan radio atau toggle | `[[^value/radio|<Label>]]`|full, half, quarter pada Table View, static, bind pada Space|`[[^value/radio|full]]`|
| Nama Column pada baris tabel atau kalimat| `[[^field/column|<Nama>]]`|Dipakai di tabel Komponen yang terlibat|`[[^field/column|Status]]`|
| Nilai EnumData pada baris tabel atau kalimat| `[[^value/enumdata|<Nama>]]`|Nilai dari Enum, bukan nama Enum|`[[^value/enumdata|Menunggu]]`|
| Nilai Contoh bertipedata | `[[^value/<Tipe>|<Nama atau Nilai>]]`|boolean, color, column, complex, date, datetime, datetimezone, enum, enumdata, expression, file, matrices, month, monthyear, node, number, object, query, row, string, table, tabledata, text, thing, time, tree, variable, year |`[[^value/enumdata|Menunggu]]`|
| Toggle mode pada bilah navigasi | `[[^mode/view|View]]` dan `[[^mode/edit|Edit]]`, satu baris per mode, deskripsi menjelaskan fungsi saklar saat mode itu tampil | - | `[[^mode/view|View]]` |
| Menu konteks Elemen | `[[^field/copy|Copy Layout Style]]`, `[[^field/paste|Paste Layout Style]]`, `[[^field/up|Move Back]]`, `[[^field/down|Move Next]]` | - | `[[^field/up|Move Back]]` |
| Kontrol ukuran | `[[^field/resize]]` | Layout Panel | `[[^field/resize]]` |
| Tombol toggle | `[[^toggle/<icon>]]` | 123, search (kaca pembesar) |`[[^toggle/123]]`| 
| Nilai pilihan tetap dan perintah ketik ditulis dalam kode inline, bukan wikilink |`` `right` ``, `` `/chart` ``|-|-|
| Kaidah Query | `[[Docs/Query/Output/<kaidah>|<kaidah> Output]]` | Single, Series, Multi Series, Table | `[[Docs/Query/Output/Series|Series Output]]`|
| Label input dalam Flow Block | `[[^input|<Label>]]` | Nama label dalam input antarmuka Flow Block | `[[^output|Conflict Name]]`|
| Label output dalam Flow Block | `[[^output|<Label>]]` | Nama label dalam output antarmuka Flow Block | `[[^output|Conflict Name]]`|
| Status Activity | `[[^flowstate/<Status>]]` | Succeed, Error, Fatal Error, Waiting | `[[^flowstate/Succeed]]`|

Catatan label: bila label field berupa placeholder di antarmuka, tulis persis termasuk titik tiga (contoh: `[[^field|Select Data Format...]]`, `[[^field|Search Table Data...]]`). Nama kolom, tombol, atau elemen antarmuka tidak dicetak tebal; selalu pakai `[[^field|...]]` atau `[[^button|...]]`.

Tautkan komponen lain di sebuah halaman (misalnya Workspace di halaman Group). Label menu dan field ditulis persis seperti yang tampil di aplikasi, bukan diterjemahkan.

### Catatan pemakaian tabel di tutorial

Tabel di atas disalin apa adanya dari skill dokumentasi. Saat menulis tutorial, periksa path aktual di repositori (`Docs/...`) dan **pakai path halaman yang benar-benar ada**. Selisih yang sudah ditemukan:

| Di tabel | Path aktual di repositori |
|-|-|
| `[[Docs/Antarmuka#Area Manajemen Folder]]` | `[[Docs/Dasar/Antarmuka#Area Manajemen Folder]]` (juga `#Bilah Navigasi`, `#Halaman Kerja`) |
| `[[Inisialisasi/Apa itu Pro?|Pro]]` | `[[Docs/Dasar/Apa itu Pro|Pro]]` |
| `[[Docs/Apa itu Komponen?|Komponen]]` | `[[Docs/Dasar/Apa itu Komponen|Komponen]]` |
| `[[Docs/Folder/Apa itu Folder?]]` | `[[Docs/Dasar/Apa itu Folder|Folder]]`, `[[Docs/Dasar/Membuat Folder]]`, `[[Docs/Dasar/Merancang Struktur Folder]]` |
| `[[Docs/Event/Apa itu Event|Event]]`, `[[Docs/Event/Menghubungkan Event]]` | `[[Docs/Dasar/Apa itu Event|Event]]`, `[[Docs/Dasar/Menghubungkan Event]]` |
| Subhalaman Group: Mengatur Anggota, Mengelola Akses Workspace | `Docs/Modul Developer/Group/Mengelola User`, `Mengelola Workspace`, `Mengelola Group Anak` |
| Subhalaman Workspace: Mengatur Hak Akses | `Docs/Modul Developer/Workspace/Component Access`, `Data Access`, `Function Access` |
| Subhalaman Table: Mempublikasi, Mengimpor, Mengotomasi | ada: `Docs/Modul Data/Table/Mempublikasi`, `Mengimpor`, `Mengotomasi` |
| Berpindah Workspace aktif | `[[Docs/Dasar/Berpindah Workspace]]` |
| Kaidah Query | `[[Docs/Query/Output/Table|Table Output]]` (halaman ada); kaidah lain memakai anchor `[[Docs/Tipe Data/Query#Series Output]]` |

Cara memeriksa cepat: `ls "Docs/<folder>"` atau `grep -rho "\[\[Docs/[^]|]*" Docs | sort | uniq -c | sort -rn` untuk melihat path yang paling sering dipakai penulis.

## Gambar

Salinan aturan gambar dari skill dokumentasi (apa adanya):

6. Gambar dan contoh penamaan: nama folder, komponen, atau data pada gambar/screenshot yang diberikan penulis adalah kasus pribadi penulis dan tidak boleh disebut di dokumentasi. Jika perlu contoh penamaan, buat penamaan generik sendiri dan tandai dengan TODO agar penulis menyesuaikan gambarnya. Sisipkan placeholder gambar dengan sintaks`![[...png]]` pada tempat yang tepat, lalu tambahkan TODO penempatan gambar beserta anotasi yang disarankan (nomor penanda untuk setiap bagian yang dijelaskan). Screenshot dialog Create diletakkan di awal bagian Membuat dengan nama file `add-<slug>.png`, dan screenshot halaman kerja diletakkan di bagian Antarmuka dengan nama `interface-<slug>.png`. Bila penulis sendiri menambah keterangan di bawah screenshot (contoh: "Contoh gambar diatas merupakan halaman kerja <Komponen> dengan dua Data bernama `[[^field|...]]`"), pertahankan. Jika Claude yang membuat draf, sarankan kalimat keterangan dengan nama generik dan tandai TODO. Jika screenshot memuat salah ketik pada label aplikasi (misalnya "Pubilsh" yang seharusnya "Publish"), tulis label yang benar di dokumentasi dan sebutkan temuan itu di daftar cek penulis.

Baris Gambar pada tabel konvensi: `![[Docs/Modul <Nama>/<Komponen>/<nama-gambar>.png|keterangan]]`, nama file huruf kecil dipisah tanda hubung, ditaruh di folder komponen.

**Penerapan pada tutorial** (menggantikan lokasi folder komponen dan aturan nama generik di atas, karena tutorial memakai organisasi konkret):

- Di disk: `./<Judul Tutorial>/<Judul Tahapan>/<file-gambar>.png`. Di markdown: `![[Example/<Judul Tutorial>/<Judul Tahapan>/<file-gambar>.png|<keterangan>]]`.
- Pola nama file: `add-<slug>-<nama>.png` untuk dialog Create (contoh `add-table-siswa.png`), `<slug>-<nama>-<keadaan>.png` untuk hasil (contoh `table-siswa-terisi.png`, `flow-deteksi-remedial.png`).
- Keterangan gambar (teks setelah `|`) menjelaskan isi gambar dengan nama konkret tutorial.
- Sampul tutorial: `./<slug-judul-tutorial>.png` (di root `Example/`), ditulis `![[Example/<slug-judul-tutorial>.png]]` pada file group.
- Gambar untuk catatan QA: `./<Judul Tutorial>/<Judul Tahapan>/note/<file-gambar>.png`, ditulis `![[Example/<Judul Tutorial>/<Judul Tahapan>/note/<file-gambar>.png]]`.
- Placeholder sebelum pengujian diberi TODO penempatan dan saran anotasi (nomor penanda per bagian). Setelah screenshot tersimpan, TODO itu dihapus.

## Callout

Salinan aturan callout dari skill dokumentasi (apa adanya):

* **Callout peringatan.** Ditempatkan setelah langkah Menghapus bila ada dampak. Format: `>**warning** <Judul singkat>` lalu isi pada baris`>` berikutnya.
* **Callout berhasil.** Ditempatkan setelah konfirmasi berhasil pengguna, panduan atau hasil yang selesai sempurna, pemberitahuan status positif, dan Praktik Terbaik. Format: `>**success** <Judul singkat>` lalu isi pada baris`>` berikutnya.
- Callout memakai judul: `>**note** Judul` atau `>**warning** Judul`, lalu isi pada baris `>` berikutnya.

```markdown
> **warning** <Judul singkat>
> Dampak penghapusan: apa yang hilang dan apa yang terputus.
> **danger** <Judul singkat>
> Dampak penghapusan tidak bisa dikembalikan
```

Ringkasan jenis callout yang dipakai tutorial:

| Callout | Dipakai untuk |
|-|-|
| `>**note** <Judul>` | Informasi tambahan, organisasi fiktif, keterbatasan yang perlu diketahui |
| `>**warning** <Judul>` | Dampak yang dapat dipulihkan atau perlu kehati-hatian (akses terkunci, data terputus) |
| `>**danger** <Judul>` | Dampak yang tidak dapat dikembalikan (penghapusan permanen) |
| `>**success** <Judul>` | Ekspektasi hasil setiap substep |
| `> **steps**` | Daftar tahapan pada Solusi (khusus Ringkasan) |
| `> **checkpoint**` | Daftar centang di akhir halaman tahapan |

## Penjelasan TODO

Penulisan TODO sebagai catatan untuk diperhatikan kepada penulis harus dibuat dalam bentuk comment, dengan format sebagai berikut:

<!--
  * [TODO] Deskripsi Task
  * [TODO] lainnya...
-->

Pembuka`<!--` dan penutup`-->` harus dalam line nya sendiri, serta tambahkan baris kosong agar memastikan format terbaca dengan baik.

Deskripsi Task harus jelas, dan jika comment ini letak cukup jauh dari tulisan yang dimaksud, silahkan buat link dengan tagar untuk seperti ini: [[#Penjelasan TODO]].

Untuk asumsi halaman baru yang ditautkan, kumpulkan dalam satu TODO per halaman: sebutkan path yang diusulkan dan isi yang diharapkan dari tiap halaman, tidak perlu satu TODO per tautan. TODO untuk konfirmasi fungsi block, perilaku, atau istilah ditulis terpisah supaya penulis bisa menjawab satu per satu.

Penulis menjawab langsung di bawah TODO dengan baris Jawaban : ..., mengganti [TODO] menjadi [DONE] untuk TODO yang sudah selesai (misalnya penempatan gambar), dan menghapus TODO yang sudah terselesaikan. Jangan membuat ulang TODO yang sudah dijawab.

## Diagram alur saat menjelasakan alur Logic Flow

Gaya diagram mermaid :
bentuk node`database`, `rounded`, `circle`, `processes`;
label garis diapit`&nbsp;`.

## Diagram mermaid

Ada dua jenis diagram. Pilih sesuai isi bagian.

**A. Diagram relasi (Cara Kerja):** hubungan konseptual antar konteks. Boleh memakai bentuk node sederhana `A["teks"]`. Label garis tetap diberi padding`&nbsp;`.
**B. Diagram alur Flow (halaman Flow dan Contoh Penggunaan):** urutan blok Flow. Wajib memakai gaya di bawah:
1. Gunakan flowchart LR. Diagram panjang memakai flowchart TB.
2.  Table: `@{ shape: database, label: "**Table**<br/><Nama Table>" } -.->|&nbsp;<Event Name>&nbsp;|`
3. Flow Block:  `@{ shape: rounded, label: "**<Jenis Flow Block>**" }`
4. Flow Block Khusus Operator: `@{ shape: rounded, label: "**<Jenis Flow Block>**<br><keterangan>" }`
5. Flow Block dengan output tipe data : `@{ shape: rounded, label: "**<Jenis Flow Block>**" }-->|"&nbsp;**[<Tipe Data>]**&nbsp;"|`
6. Flow Block dengan informasi output : `@{ shape: rounded, label: "**<Jenis Flow Block>**" }-->|"&nbsp;**[Text]**&nbsp;<br>Hasil Ringkasan"|`
7. Selesai: `@{ shape: circle, label: "Selesai" }
8. Sistem lainnya `{ shape: processes, label: "Sistem lain<br/>menerima data" }`
9. Garis utuh: `-->`
10. Garis putus-putus: `-.->
11. Blok kondisi dapat memakai Flow Block Operator If dengan keterangan: @{ shape: rounded, label: "**If**<br><Kondisi>?" }.

## Alur kerja satu tutorial

| Tahap | Isi | Selesai bila |
|-|-|-|
| 1. Menulis | Rancang komponen, tahapan, dan data contoh; tulis Ringkasan, halaman tahapan, Panduan Penggunaan, file group | Semua halaman ada, placeholder gambar diberi TODO |
| 2. Pemeriksaan awal | Cek terhadap knowledge dan skill ini ([[#Checklist review]]) | Tidak ada pelanggaran yang tersisa |
| 3. Pengujian di browser | [[#Prosedur pengujian di browser]] | Semua checkpoint di `progress.md` bertanda done, atau berhenti karena error penghenti |
| 4. Review akhir | Bandingkan catatan proses dengan tutorial, perbarui skill | Tidak ada TODO tersisa di halaman tutorial (atau dilaporkan) |

## Prosedur pengujian di browser

1. Baca `note/progress.md` dan `note/asumsi.md` bila ada.
2. Buka URL Pro uji yang diberikan pengguna (contoh `https://phoenix.ginalne.com/testing`), atur ukuran tampilan 1920x1080.
3. Buat **Folder baru di root Pro** dengan nama persis judul tutorial. Semua komponen tutorial dibuat di dalam folder ini. Jangan mengubah atau menghapus folder dan komponen lain di Pro uji.
4. Ikuti halaman tutorial **langkah demi langkah sebagai pengguna non-teknis**, tahapan demi tahapan. Jangan memakai jalan pintas yang tidak ditulis di tutorial; jika jalan pintas itu ternyata lebih mudah, tulis ke tutorial.
5. Setiap tahapan selesai diuji:
   - perbarui halaman tahapannya agar **persis sesuai aplikasi nyata** (label, urutan, ekspektasi hasil, pesan yang tampil);
   - ganti placeholder gambar dengan screenshot (lihat [[#Aturan screenshot]]) dan hapus TODO penempatannya;
   - centang checkpoint tahapan itu di `progress.md` (bukan di halaman tutorial; checkpoint di halaman tetap `[  ]` untuk pembaca);
   - sinkronkan Ringkasan (Solusi, Struktur Hasil) dan Panduan Penggunaan bila ada perubahan.
6. **Akun peran lain:** cek apakah tersedia akun untuk setiap peran. Jika tidak, verifikasi akses lewat pengaturan Group dan Workspace (halaman kerja Workspace dan daftar Workspace pada Group), lalu catat keterbatasan ini di `saran.md` dan `progress.md`. Ini bukan penghenti.
7. **Error penghenti** (respons error atau *stopper bug* yang membuat tutorial tidak dapat dilanjutkan): tulis `note/error.md`, pastikan `progress.md` terbarui, berhenti, lalu jalankan review akhir hanya untuk bagian yang sudah selesai.
8. **Anomali** (bug atau keganjilan tampilan yang tidak menghentikan proses): catat di `note/anomali.md`, lalu lanjutkan.
9. **Saran:** sebagai QA profesional, catat saran perbaikan dan kritik UI/UX untuk tim perencanaan Phoenix di `note/saran.md`.
10. Data yang diketik di aplikasi harus sama dengan tabel data contoh di tutorial. Jika aplikasi memaksa nilai lain (misalnya format tanggal), ubah tutorial.
11. Sebelum mengubah atau menghapus apa pun di Pro uji, pastikan itu milik folder tutorial. Uji coba yang menghasilkan sampah (komponen percobaan) dihapus kembali dan dicatat di `progress.md`.

## Format catatan QA

Semua file di `note/` diawali frontmatter berikut agar tidak ikut terbit:

```yaml
---
status: draft
title: <Judul catatan> - <Judul Tutorial>
---
```

### error.md

```markdown
# Error Penghenti

## <Judul singkat error>
- **Tahapan dan langkah:** [[Example/<Judul Tutorial>/<Judul Tahapan>]], substep "<nama substep>", langkah <n>
- **Waktu:** <yyyy-mm-dd hh:mm>
- **Yang terjadi:** <pesan atau perilaku persis, termasuk teks error>
- **Yang diharapkan:** <perilaku menurut knowledge atau tutorial>
- **Dampak:** <bagian tutorial yang tidak dapat dilanjutkan>
- **Yang perlu diperbaiki:** <perbaikan di aplikasi atau di knowledge>
- **Cara melanjutkan setelah diperbaiki:** ketik "lanjutkan". Claude akan membaca progress.md dan asumsi.md, memeriksa Pro uji, lalu meneruskan dari <substep>.

![[Example/<Judul Tutorial>/<Judul Tahapan>/note/<file-gambar>.png]]
```

### anomali.md

```markdown
# Anomali

| No | Tahapan | Lokasi di aplikasi | Yang terlihat | Yang diharapkan | Dampak ke pengguna | Bukti |
|-|-|-|-|-|-|-|
| 1 | <Judul Tahapan> | <komponen / dialog> | <deskripsi> | <deskripsi> | Rendah / Sedang / Tinggi | ![[...note/<file>.png]] |
```

### saran.md

```markdown
# Saran untuk Tim Perencanaan Phoenix

## <Area: misalnya Workspace, Flow, Table>
### <Judul saran>
- **Temuan:** <apa yang dialami pengguna non-teknis>
- **Dampak:** <mengapa penting>
- **Usulan:** <perbaikan konkret>
- **Prioritas:** Tinggi / Sedang / Rendah
```

### asumsi.md

```markdown
# Asumsi

| No | Tahap | Asumsi | Alasan | Status |
|-|-|-|-|-|
| 1 | Tahap 1 | <keputusan> | <mengapa> | terbuka / terkonfirmasi di browser / diganti |
```

## Aturan screenshot

- Ambil screenshot untuk setiap hal penting atau yang perlu diketahui pengguna: dialog Create yang sudah terisi, hasil setelah langkah berhasil, menu yang harus dipilih, pesan peringatan, dan hasil akhir tahapan.
- **Potong area yang relevan** (dialog, tabel, panel), tidak perlu seluruh halaman. Sertakan sedikit konteks (judul halaman kerja) bila membantu orientasi.
- **Tanpa kredensial atau data pribadi:** jangan memotret nama akun, email, avatar pengguna, token, atau tautan Publish yang dapat disalahgunakan. Potong atau samarkan area itu.
- Simpan di disk sebagai `./<Judul Tutorial>/<Judul Tahapan>/<file-gambar>.png` (huruf kecil, dipisah tanda hubung) dan tulis di markdown `![[Example/<Judul Tutorial>/<Judul Tahapan>/<file-gambar>.png|<keterangan>]]`.
- Screenshot hasil akhir tutorial disimpan sebagai `./<slug-judul-tutorial>.png` untuk sampul.
- Catat setiap screenshot yang tersimpan di `progress.md`.
- Cara teknis menyimpan screenshot ke disk lihat [[#Catatan teknis pengujian]].

## Progres dan mekanisme lanjutkan

`note/progress.md` dibuat di awal penulisan tutorial (skill dianggap selesai bila `SKILL.md` ada) dan diperbarui setiap kali status berubah. Isinya:

```markdown
---
status: draft
title: Progres - <Judul Tutorial>
---
# Progres

## Status tahap
- [x] Tahap 1: Skill (done)
- [ ] Tahap 2: Menulis tutorial (todo | done | blocked)
- [ ] Tahap 3: Pemeriksaan awal
- [ ] Tahap 4: Pengujian di browser
- [ ] Tahap 5: Review akhir

## Halaman dan substep
### <Judul Tahapan> (todo | done | blocked)
- [ ] <substep> (todo | done | blocked)
- Checkpoint: [ ] <butir checkpoint>

## Komponen di Phoenix
| Nama | Jenis | Folder | Status |
|-|-|-|-|

## Screenshot tersimpan
- `<path di disk>`: <isi>

## Akun peran
<tersedia atau tidak, dan cara verifikasi>

## Error terakhir
<kosong atau ringkasan + tautan ke error.md>
```

**Saat pengguna mengetik "lanjutkan":**

1. Baca `progress.md` dan `asumsi.md` (dan `error.md` bila ada).
2. Periksa di browser apa yang sudah ada di Phoenix (folder tutorial, komponen, isi data). Cocokkan dengan tabel Komponen di Phoenix.
3. **Jangan membuat ulang folder atau komponen yang sudah ada.** Jika komponen ada tetapi isinya belum lengkap, lengkapi saja.
4. Teruskan dari substep pertama yang statusnya bukan done. Jika `error.md` ada, uji ulang langkah yang error terlebih dahulu; bila sudah teratasi, tandai error tersebut "teratasi" beserta tanggalnya.

## Checklist review

Dipakai pada pemeriksaan awal (sebelum uji browser) dan review akhir.

**Terhadap knowledge (`/phoenix-docs-knowledge`):**
- [ ] Perilaku komponen sesuai (contoh: Flow tidak memicu Flow lain, satu output satu input, Query tersimpan saat popup ditutup).
- [ ] Aturan akses sesuai (satu user satu Group, Group anak tidak mewarisi Workspace, akses berlapis Data `editable` + Data Access sumber, Visible tidak berjenjang).
- [ ] Dampak penghapusan ditulis sebagai warning/danger dan sesuai knowledge.
- [ ] Label antarmuka persis (huruf besar-kecil, titik tiga placeholder, nama tombol Create/Update/Cancel).
- [ ] Status error Flow (Succeed, Error, Fatal Error, Abort, Waiting) dipakai dengan benar.
- [ ] Butir `[asumsi]` dan "Belum terkonfirmasi" tidak disajikan sebagai fakta sebelum diuji; setelah diuji, ditulis sesuai aplikasi.

**Terhadap skill ini:**
- [ ] Struktur folder dan nama file sesuai; file group sejajar folder; sampul ada.
- [ ] Frontmatter valid (YAML tanpa indentasi kolom pertama, priority 100/90.../10, file group lengkap).
- [ ] Ringkasan: Abstrak, Masalah, Tujuan, Solusi (`> **steps**` + baris tautan), Struktur Hasil (tabel per role, `[[^field/<slug>|<Nama>]]`).
- [ ] Callout organisasi fiktif ada di Ringkasan dan Panduan Penggunaan.
- [ ] Setiap halaman tahapan punya satu objektif; setiap substep punya penjelasan, proses, ekspektasi hasil; halaman diakhiri `> **checkpoint**`.
- [ ] Panduan Penggunaan: Skenario, Sebelum dan Sesudah (tabel), Tips dan Trik, Batasan dan Catatan.
- [ ] Konvensi tautan dipakai untuk semua label, komponen, dan nilai; path Docs benar-benar ada.
- [ ] Ringkasan, Solusi, tahapan, Struktur Hasil, dan Panduan Penggunaan selaras (nama komponen, jumlah, akses).
- [ ] Data contoh konsisten di semua halaman dan sama dengan yang diketik di aplikasi.
- [ ] Tidak ada TODO tersisa di halaman tutorial setelah review akhir (yang belum selesai dilaporkan).


## Catatan teknis pengujian

Bagian ini diisi dari pengalaman pengujian nyata (lihat [[#Riwayat perubahan skill]]).

- **Tulis langsung di folder `Example/` checkout utama.** Jangan bekerja di *git worktree*: worktree yang dibuat dari folder `Example/` muncul sebagai salinan phoenix-docs bersarang di `Example/.claude/worktrees/`. Jika sesi ternyata berjalan di worktree, tulis file ke path absolut checkout utama (misalnya `D:/Ginalne/Phoenix/phoenix-docs/Example/`). Jangan commit atau push kecuali diminta.
- **Pilih browser yang sudah login.** Browser bawaan aplikasi (built-in) dapat berada di halaman login Ginalne. Bila pengguna menyebut browser "sudah terhubung dan terlogin", pakai Claude in Chrome (ekstensi). Jangan pernah mengetik kata sandi.
- **Menyimpan screenshot ke disk:** pada Claude in Chrome, pakai `computer` aksi `zoom` dengan `region` area yang relevan dan `save_to_disk: true` (tanpa `scale`, agar resolusi penuh). Hasilnya PNG di folder `tool-results` sesi; salin ke `./<Judul Tutorial>/<Judul Tahapan>/<file>.png` dengan skrip kecil. Gerakkan kursor menjauh (`hover`) sebelum zoom agar kursor tidak ikut terekam.
- **Matikan garis merah pemeriksa ejaan** sebelum memotret isian berbahasa Indonesia: jalankan `document.documentElement.setAttribute("spellcheck","false")` lewat `javascript_tool` (hanya memengaruhi tampilan di browser uji).
- **Ukuran 1920x1080** diatur dengan `resize_window`; koordinat screenshot tetap mengikuti viewport CSS (pada layar ber-*scaling* 125% sekitar 1568x665).
- **Jangan menumpuk klik kanan beruntun dalam satu batch tanpa jeda.** Setelah klik [[^button|Create]], tunggu sekitar 2 detik sebelum klik kanan berikutnya, lalu periksa menu terbuka (zoom kecil) sebelum mengklik itemnya. Menu yang belum muncul membuat klik jatuh ke folder lain.
- **Pro uji dipakai bersama.** Jangan membuka, mengubah, atau menghapus folder milik orang lain; bila tidak sengaja membuka (expand) folder lain, tutup kembali.
- **Variable tidak ada di sidebar.** Halaman [[^field/variable|Variable]] dibuka dari kartu New Variable di halaman Welcome Pro (`/<pro>/dashboard`), bukan dari menu Add folder. Isian tersimpan otomatis saat Type dipilih atau Value ditinggalkan dan sering memunculkan "Error : Failed to save data" walaupun data sudah tersimpan. Selalu tekan Refresh untuk memastikan, lalu tulis perilaku ini sebagai warning di tutorial.
- **Flow baru berisi block contoh** (Pulser → Error Message). Hapus lewat klik kanan judul block › Delete; yang muncul modal in-app "Delete Block" dengan tombol Remove, bukan dialog JavaScript. Tulis langkah penghapusan ini di tutorial.
- **Menambah Flow Block:** klik kanan area kosong Blueprint › Add › kategori (Event, Data, I/O, Query, Operator, Modular, Misc) › grup › block. Block muncul di titik klik kanan, jadi pilih area kosong yang cukup luas. Posisi menu berubah-ubah; selalu ambil screenshot setelah klik kanan sebelum mengklik item. Koneksi dibuat dengan menyeret titik hijau output ke segitiga input. Semua perubahan tersimpan otomatis.
- **Change Type** pada field input block ada di klik kanan field (Copy Value, Paste Value, Change Type). Daftar tipenya panjang; pakai `find` lalu `scroll_to` bila opsi tidak terlihat. Field pemilih (misalnya Column) tidak punya Change Type.
- **Event Table** diatur dari tombol Event pada Table: dialog "<Nama Table>'s Table Event" memisahkan Create, Update, dan Delete. Karena itu rancangan Flow tidak perlu If untuk memeriksa jenis Event. Pilihan Flow berformat "<Nama Flow> : Table Row Event" dan berasal dari seluruh Pro.
- **Jangan mengisi data yang memicu Flow sebelum Flow lengkap.** Setelah Event dihubungkan, setiap baris baru langsung menjalankan Flow.
- **Diagnosis pemilih kosong:** bila dropdown atau picker tidak menampilkan pilihan, periksa `read_network_requests` (pola `/api/`). Respons 404/500 atau ID `undefined` adalah bukti untuk `error.md`. Jangan mencoba lebih dari tiga cara sebelum menetapkannya sebagai error penghenti.
- **Skrip penyunting file** yang memuat apostrof (misalnya "Nilai's") ditulis ke file `.js` di scratchpad lalu dijalankan dengan `node`, bukan lewat string satu baris di bash.
- **Berhenti lebih awal:** halaman yang belum diuji tetap memakai placeholder dan TODO, lalu dilaporkan di review akhir. Halaman yang diuji sebagian diberi satu TODO konsolidasi di awal yang menunjuk ke `note/error.md`. Bila sampul belum bisa diambil dari hasil akhir, pakai screenshot terbaik yang sudah ada sebagai sampul sementara dan catat di `asumsi.md`.

## Riwayat perubahan skill

| Versi | Tanggal | Perubahan |
|-|-|-|
| 1 | 2026-12-04 | Versi pertama: struktur tutorial, frontmatter, salinan konvensi teknis (tautan, label, gambar, TODO, callout, mermaid), prosedur uji browser, format catatan QA, mekanisme progres, checklist review. Tambahan dari pemeriksaan repositori: tabel path aktual Docs (`Docs/Dasar/...`), batas maksimal 8 tahapan karena priority Panduan Penggunaan 10, tutorial lama `How to Create Job` memakai frontmatter berindentasi tanpa title/description/tags. |
| 2 | 2026-12-04 | Dari pengujian "Satu Tempat untuk Data Akademik Sekolah" (berhenti di halaman 4 karena pemilih Column Flow Block 404): catatan teknis baru untuk jalan masuk Variable dan autosave-nya, block contoh Flow dan modal Delete Block, cara menambah block dan koneksi di Blueprint, Change Type, dialog Event Table (Create/Update/Delete terpisah), larangan mengisi data pemicu sebelum Flow lengkap, diagnosis picker kosong lewat network, skrip berapostrof, serta penanganan TODO dan sampul sementara saat berhenti lebih awal. |
| 3 | 2026-12-04 | Koreksi pengguna: file tutorial dan skill ditulis langsung di folder `Example/` checkout utama, bukan di git worktree yang bersarang di `Example/.claude/worktrees/`. |
