---
    status: draft
    title: "Menghubungkan AI ke Workspace"
    description: Cara menghubungkan AI agent seperti Claude ke Workspace lewat MCP, memilih tingkat akses, dan memantau aktivitasnya.
    pageDecoration:
      tree:
        priority: 5
    tags:
      draft
---
# Menghubungkan AI ke Workspace

>**note** Menghubungkan AI merupakan salah satu kemampuan komponen [[Docs/Modul Developer/Workspace/Apa itu Workspace|Workspace]] di Phoenix.

Anda dapat menghubungkan AI agent, misalnya Claude, Claude Code, atau Cursor, ke Workspace. Setelah terhubung, AI agent dapat mencari, membaca, menghitung, dan mengubah data, serta membangun [[Docs/Dasar/Apa itu Komponen|komponen]] langsung di Phoenix tanpa membuka *browser*.

Koneksi ini memakai MCP (*Model Context Protocol*), standar terbuka yang dipakai banyak aplikasi AI. AI agent hanya melihat Workspace yang Anda pilih, dan tidak pernah memiliki akses lebih dari yang diizinkan Workspace dan [[Docs/Modul Developer/Group/Apa itu Group|Group]] Anda.

## Mengapa Menggunakan AI di Workspace?

- **Bertanya dengan bahasa sehari-hari.** AI agent mencari komponen, memfilter, dan menghitung data untuk Anda.
- **Perhitungan berjalan di Phoenix.** AI agent mengirim pertanyaan dan menerima hasilnya saja, bukan seluruh isi [[Docs/Modul Data/Table/Apa itu Table|Table]], sehingga lebih cepat dan hemat.
- **Membangun lebih cepat.** AI agent dapat membuat Table, [[Docs/Modul Interface/Form/Apa itu Form|Form]], [[Docs/Modul Interface/Canvas/Apa itu Canvas|Canvas]], hingga [[Docs/Modul Logic/Flow/Apa itu Flow|Flow]] dari penjelasan Anda.
- **Aturan akses tetap satu.** Hak akses yang sudah Anda atur di Workspace langsung berlaku untuk AI agent.
- **Tercatat.** Setiap pekerjaan AI agent dapat dilihat di [[#Memantau Aktivitas|Activity]].

## Konsep Utama

| Istilah | Penjelasan |
| --- | --- |
| [[#Cara Kerja|AI agent]] | Aplikasi AI yang bekerja di Phoenix atas nama Anda atau atas nama tamu. |
| [[#Menghubungkan lewat Halaman Masuk|Koneksi]] | Izin untuk satu AI agent. Satu koneksi berlaku untuk satu [[Docs/Dasar/Apa itu Pro|Pro]] dan dapat berisi beberapa Workspace. |
| [[#Tingkat Akses|Tingkat akses]] | Batas kemampuan AI agent pada setiap Workspace: [[^field|Read]], [[^field|Edit data]], [[^field|Build]], atau [[^field|Full]]. |
| [[#Menghubungkan lewat Token|Token]] | Kunci untuk aplikasi yang tidak mendukung halaman masuk. Perlakukan seperti kata sandi. |
| [[Docs/Modul Developer/Workspace/Membagikan Workspace|Tamu]] | Orang di luar Pro yang membuka Workspace lewat tautan. Tamu juga dapat menghubungkan AI agent miliknya. |

## Cara Kerja

```mermaid
flowchart LR
    U["Pengguna"] -->|&nbsp;Memberi izin&nbsp;| K["Koneksi"]
    T["Tamu"] -.->|&nbsp;Lewat tautan&nbsp;| K
    A["AI agent"] -->|&nbsp;Memakai&nbsp;| K
    K -->|&nbsp;Dibatasi tingkat akses&nbsp;| W["Workspace"]
    W -->|&nbsp;Dibatasi hak akses&nbsp;| D["Folder dan Komponen"]
    K -->|&nbsp;Dicatat&nbsp;| C["Activity"]
```

Garis putus-putus menandakan koneksi yang hanya tersedia jika Workspace [[Docs/Modul Developer/Workspace/Membagikan Workspace|dibagikan]].

Setiap permintaan AI agent diperiksa dari awal, dengan urutan berikut:

1. Koneksi masih berlaku dan belum dicabut.
2. Group Anda masih memiliki Workspace tersebut.
3. Tingkat akses koneksi mengizinkan jenis pekerjaannya.
4. Hak akses Workspace mengizinkan aksi pada komponen yang dituju.

Karena itu, perubahan hak akses di halaman kerja Workspace langsung berlaku untuk AI agent yang sedang terhubung.

### Tingkat Akses

Tingkat akses dipilih untuk setiap Workspace. Setiap tingkat mencakup kemampuan tingkat sebelumnya.

| Tingkat | Yang dapat dilakukan AI agent |
| --- | --- |
| [[^field|Read]] | Melihat komponen dan data, menghitung, dan mengekspor hasilnya. |
| [[^field|Edit data]] | Menambah, mengubah, mengimpor, dan menghapus data, misalnya [[Docs/Tipe Data/Row]], [[Docs/Tipe Data/EnumData]], dan [[Docs/Tipe Data/Node]]. |
| [[^field|Build]] | Membuat, mengubah, memindahkan, dan menghapus folder serta komponen modul [[Docs/Modul Data/Pengenalan|Data]] dan [[Docs/Modul Interface/Pengenalan|Interface]]. Termasuk menggabungkan data dan mengatur [[Docs/Dasar/Apa itu Event|Event]]. |
| [[^field|Full]] | Mengelola dan menjalankan [[Docs/Modul Logic/Flow/Apa itu Flow|Flow]], mengatur publikasi, serta mengelola [[Docs/Modul Developer/Group/Apa itu Group|Group]] dan Workspace. |

>**warning** Flow menjangkau seluruh Pro
>Flow yang dijalankan tidak dibatasi oleh Workspace. AI agent dengan tingkat [[^field|Full]] dapat memengaruhi data di luar Workspace yang dipilih lewat Flow. Berikan [[^field|Full]] hanya jika memang dibutuhkan.

## Menghubungkan lewat Halaman Masuk

Cara ini disarankan karena Anda tidak perlu menyimpan Token.

1. Buka halaman kerja [[Docs/Modul Developer/Workspace/Apa itu Workspace|Workspace]]
2. Klik [[^button/ai|Connect AI]]
3. Salin [[^field|Address]], atau salin perintah pada [[^field|Claude Code]] jika Anda memakainya
4. Tempelkan di aplikasi AI sebagai *custom connector* atau MCP server
5. Pada halaman Phoenix yang terbuka, pilih Workspace dan [[#Tingkat Akses|tingkat akses]] masing-masing
6. Klik [[^button|Allow]]

![[Docs/Modul Developer/Workspace/connect-ai-consent.png|Halaman izin untuk memilih Workspace dan tingkat akses AI agent]]

<!--
  * [TODO] Tempatkan gambar connect-ai-consent.png (halaman izin). Anotasi: 1 nama aplikasi, 2 tujuan jawaban, 3 daftar Workspace, 4 pilihan tingkat akses, 5 tombol Allow dan Don't allow.
  * [TODO] Tempatkan gambar interface-connect-ai.png (jendela AI and sharing, tab AI agents) di atas langkah 1.
-->

>**success** AI agent terhubung
>Koneksi baru tampil pada [[^field|Your connected agents]]. Coba minta AI agent menampilkan isi Workspace.

>**warning** Periksa aplikasi yang meminta izin
>Nama pada halaman izin ditulis sendiri oleh aplikasi dan tidak dapat diperiksa Phoenix. Klik [[^button|Allow]] hanya jika Anda baru saja memulai koneksi dari aplikasi yang Anda percaya. Jika tidak, klik [[^button|Don't allow]].

Tombol [[^button/ai|Connect AI]] juga tersedia pada popup [[Docs/Dasar/Berpindah Workspace|ganti Workspace]] di [[Docs/Dasar/Antarmuka#Area Manajemen Folder]].

## Menghubungkan lewat Token

Pakai Token untuk aplikasi yang tidak dapat membuka halaman masuk, misalnya program yang berjalan di server.

1. Klik [[^button/ai|Connect AI]], lalu klik [[^button/empty|Use a token instead]]
2. Isi [[^field|Name]] dengan nama perangkat atau aplikasi, dan pilih masa berlaku pada [[^field|Works for]]
3. Pilih Workspace dan [[#Tingkat Akses|tingkat akses]] masing-masing
4. Klik [[^button/empty|Make token]]
5. Salin Token atau konfigurasi yang tampil ke aplikasi AI

>**danger** Token hanya tampil sekali
>Phoenix tidak menyimpan Token dan tidak dapat menampilkannya lagi. Siapa pun yang memegang Token dapat bekerja di Workspace sesuai tingkat aksesnya, jadi jangan menempelkannya di percakapan atau repositori.

## Mengelola Koneksi

Daftar koneksi berada pada tab [[^field|AI agents]], bagian [[^field|Your connected agents]].

| Tombol | Fungsi |
| --- | --- |
| [[^button/empty|Change]] | Menambah atau mengurangi Workspace, dan mengubah tingkat aksesnya. |
| [[^button/empty|Remove]] | Mengakhiri koneksi. AI agent langsung kehilangan akses. |

## Memantau Aktivitas

Tab [[^field|Activity]] mencatat pekerjaan AI agent: waktu, pelaku, alat yang dipakai, komponen, jumlah baris, dan hasilnya. Isi data tidak ikut dicatat.

| Pilihan | Yang ditampilkan |
| --- | --- |
| [[^field|Everybody in this workspace]] | Aktivitas semua AI agent dan tamu di Workspace ini. Memerlukan [[^field|Component Access]] [[^field|Update]] pada Workspace. |
| [[^field|My AI agents, all workspaces]] | Aktivitas AI agent milik Anda di semua Workspace. |
| [[^field|Only changes]] | Hanya pekerjaan yang mengubah data atau komponen. |

## Contoh Penggunaan

**Menyiapkan laporan penjualan mingguan bersama AI**

Setiap Senin, tim penjualan menyiapkan ringkasan omzet per wilayah dan menandai pesanan yang terlambat. Data sudah ada di Phoenix, tetapi menyusunnya memakan waktu.

**Komponen yang terlibat**

| Komponen | Peran |
| --- | --- |
| [[^field/workspace|Penjualan]] | Batas kerja AI agent, dengan tingkat akses [[^field|Build]]. |
| [[^field/table|Pesanan]] | Sumber data. [[^field|Data Access]] hanya mengizinkan [[^field|Update]], sehingga AI agent tidak dapat menghapus pesanan. |
| [[^field/enum|Status Pesanan]] | Pilihan status, misalnya [[^value/enumdata|Terlambat]]. |
| [[^field/canvas|Laporan Mingguan]] | Tampilan ringkasan yang dibuat AI agent. |

**Permintaan kepada AI agent**

1. "Berapa omzet per wilayah minggu lalu dibanding minggu sebelumnya?" AI agent menghitungnya di Phoenix dan menampilkan ringkasannya.
2. "Tandai pesanan yang melewati tanggal kirim sebagai Terlambat." AI agent memperlihatkan jumlah baris yang cocok, lalu mengubah [[^field/column|Status]].
3. "Buatkan Canvas berisi omzet per wilayah dan daftar pesanan terlambat." AI agent membuat [[^field/canvas|Laporan Mingguan]] yang selalu mengikuti data terbaru.

**Hasil yang dirasakan**

- Laporan selesai dalam satu percakapan, dan tetap dapat dibuka tim di Phoenix.
- Data sumber terlindungi karena hak akses Workspace tetap berlaku.
- Manajer dapat memeriksa perubahan di [[^field|Activity]].

**Ide skenario lain**

| Kebutuhan | Tingkat akses |
| --- | --- |
| Menjawab pertanyaan dari data tanpa risiko perubahan. | [[^field|Read]] |
| Merapikan data pelanggan yang salah tulis. | [[^field|Edit data]] |
| Menggabungkan data pelanggan yang ganda. | [[^field|Build]] |
| Mengimpor berkas CSV menjadi Table baru lengkap dengan Form pengisian. | [[^field|Build]] |
| Membandingkan data dua divisi dalam satu percakapan. | Dua Workspace dalam satu koneksi, masing-masing [[^field|Read]] |

<!--
  * [TODO] Nama komponen pada contoh (Penjualan, Pesanan, Status Pesanan, Laporan Mingguan) adalah nama generik. Sesuaikan bila perlu.
-->

## Praktik Terbaik

- **Mulai dari tingkat terendah.** Pakai [[^field|Read]] untuk bertanya, lalu naikkan lewat [[^button/empty|Change]] saat dibutuhkan.
- **Buat Workspace khusus untuk AI** yang hanya menampilkan folder yang relevan. AI agent bekerja lebih cepat dan lebih tepat.
- **Satu koneksi untuk satu perangkat atau aplikasi**, agar mudah dicabut lewat [[^button/empty|Remove]] tanpa mengganggu yang lain.
- **Hubungkan beberapa Workspace hanya jika saling berkaitan.** Semakin banyak Workspace, semakin banyak pula yang harus dibaca AI agent.
- **Isi [[^field|Description]] komponen.** AI agent membacanya untuk memahami isi komponen.
- **Jelaskan istilah tim di [[Docs/Modul Developer/Workspace/Glossary|Glossary]]**, dan cara kerjanya di [[Docs/Modul Interface/Page/Apa itu Page|Page]]. AI agent membaca keduanya.
- **Tandai data pribadi sebagai [[Docs/Modul Data/Table/Column Sensitive|Sensitive]]** sebelum menghubungkan AI agent.
- **[[Docs/Dasar/Mengarsipkan dan Menandai Komponen|Arsipkan]] komponen yang tidak dipakai** agar AI agent tidak salah memilih.
- **Periksa [[^field|Activity]] secara berkala**, terutama dengan pilihan [[^field|Only changes]].

## Batasan dan Catatan

- AI agent tidak dapat mengubah Workspace yang sedang dipakainya sendiri, dan tidak dapat memberi akses yang lebih besar dari yang dimilikinya.
- Jika Workspace dilepas dari [[Docs/Modul Developer/Group/Apa itu Group|Group]] Anda, AI agent langsung kehilangan akses ke Workspace itu.
- [[Docs/Modul Logic/Flow/Apa itu Flow|Flow]] menjangkau seluruh Pro, sehingga hanya tersedia pada tingkat [[^field|Full]].
- Perubahan data oleh AI agent memicu [[Docs/Dasar/Apa itu Event|Event]] seperti perubahan oleh pengguna.
- Koneksi lewat halaman masuk berakhir jika tidak dipakai selama 30 hari. Koneksi lewat Token mengikuti [[^field|Works for]].
- Catatan pada [[^field|Activity]] disimpan selama 90 hari.
- Isi [[Docs/Modul Data/Table/Column Sensitive|Column Sensitive]] tampil sebagai [[^field|(hidden)]] bagi AI agent, kecuali Anda mengaktifkan [[^field|Also show values of columns marked as sensitive]] pada koneksinya.
- Penghapusan yang dilakukan AI agent tidak dapat dikembalikan, sama seperti penghapusan oleh pengguna.

<!--
  * [TODO] Konfirmasi lama penyimpanan Activity (90 hari), masa koneksi (30 hari), dan ketentuan paket Pro yang dapat memakai AI, jika ada.
-->

## TL:DR

- Klik [[^button/ai|Connect AI]] di halaman kerja Workspace untuk menghubungkan AI agent lewat MCP.
- Pilih Workspace dan [[#Tingkat Akses|tingkat akses]]: [[^field|Read]], [[^field|Edit data]], [[^field|Build]], atau [[^field|Full]].
- AI agent tidak pernah melampaui hak akses Workspace dan [[Docs/Modul Developer/Group/Apa itu Group|Group]] Anda.
- Cabut koneksi kapan saja dengan [[^button/empty|Remove]], dan pantau pekerjaannya di [[^field|Activity]].
- Berhati-hatilah dengan [[^field|Full]] karena [[Docs/Modul Logic/Flow/Apa itu Flow|Flow]] menjangkau seluruh Pro.

## FAQ : Pertanyaan yang Sering Diajukan

>**faq**
>**Apakah AI agent dapat melihat seluruh Pro saya?**
>Tidak. AI agent hanya melihat Workspace yang Anda pilih, dan komponen yang [[^field|Visible]]-nya [[^value/boolean/allow]] di Workspace itu.
>**Apakah satu AI agent dapat memakai beberapa Workspace?**
>Ya. Pilih beberapa Workspace saat memberi izin, atau tambahkan lewat [[^button/empty|Change]]. Setiap Workspace memiliki [[#Tingkat Akses|tingkat akses]] sendiri.
>**Bagaimana jika Workspace berada di Pro lain?**
>Buat koneksi baru dari Workspace di Pro tersebut. Satu koneksi hanya berlaku untuk satu [[Docs/Dasar/Apa itu Pro|Pro]].
>**Apakah Workspace aktif saya ikut berpindah?**
>Tidak. Pekerjaan AI agent tidak mengubah Workspace aktif Anda.
>**Saya kehilangan Token. Apa yang harus dilakukan?**
>Klik [[^button/empty|Remove]] pada koneksi lama, lalu buat Token baru.
>**Mengapa AI agent menolak mengubah data?**
>Periksa tingkat akses koneksi, lalu [[Docs/Modul Developer/Workspace/Data Access|Data Access]] komponen di Workspace tersebut. Keduanya harus mengizinkan.
