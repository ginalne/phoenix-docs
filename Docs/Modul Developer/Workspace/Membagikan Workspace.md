---
    status: draft
    title: "Membagikan Workspace"
    description: Cara membagikan Workspace ke orang di luar Pro lewat tautan, beserta batas akses dan cara mengakhirinya.
    pageDecoration:
      tree:
        priority: 4
    tags:
      draft
---
# Membagikan Workspace

>**note** Membagikan Workspace merupakan salah satu kemampuan komponen [[Docs/Modul Developer/Workspace/Apa itu Workspace|Workspace]] di Phoenix.

Anda dapat membagikan Workspace lewat tautan kepada orang di luar [[Docs/Dasar/Apa itu Pro|Pro]], misalnya klien, vendor, atau auditor. Mereka membuka Workspace tanpa akun Phoenix, dan hanya dapat melakukan hal yang diizinkan Workspace tersebut.

Berbeda dengan [[Docs/Modul Developer/Workspace/Function Access#Publish dan View Publish|Publish]] yang membagikan satu komponen, tautan Workspace membagikan satu ruang kerja berisi banyak komponen. Pemegang tautan juga dapat menghubungkan AI agent miliknya jika Anda mengizinkan.

## Mengapa Membagikan Workspace?

- **Tanpa akun.** Penerima cukup membuka tautan di *browser*.
- **Satu tautan untuk banyak komponen.** Anda tidak perlu mempublikasikan komponen satu per satu.
- **Batas yang sama.** Hak akses yang Anda atur di halaman kerja Workspace juga berlaku untuk tamu.
- **Dipakai bersamaan.** Anggota, tamu, dan AI agent dapat bekerja di Workspace yang sama pada waktu yang sama.
- **Mudah diakhiri.** Menutup tautan mengakhiri akses semua tamu beserta AI agent miliknya.

## Konsep Utama

| Istilah | Penjelasan |
| --- | --- |
| [[#Cara Kerja|Tamu]] | Siapa pun yang membuka Workspace lewat tautan, tanpa perlu akun. |
| [[#Membagikan lewat Tautan|Tautan Workspace]] | Alamat berbentuk `/w/<tag Pro>/<kode>`. Setiap Workspace memiliki paling banyak satu tautan. |
| [[#Menentukan Batas Tamu|Batas tamu]] | Tingkat akses tertinggi bagi tamu: [[^field|Read]], [[^field|Edit data]], atau [[^field|Build]]. |

## Cara Kerja

Yang dapat dilakukan tamu ditentukan oleh dua hal, dan yang berlaku adalah yang lebih ketat:

1. Hak akses Workspace pada setiap komponen.
2. Batas tamu pada tautan.

| Data Access Update | Guests can | Tamu dapat mengubah data |
| --- | --- | --- |
| [[^value/boolean/allow]] | [[^field|Edit data]] | [[^value/boolean/allow]] |
| [[^value/boolean/allow]] | [[^field|Read]] | [[^value/boolean/disallow]] |
| [[^value/boolean/disallow]] | [[^field|Edit data]] | [[^value/boolean/disallow]] |

[[Docs/Modul Logic/Flow/Apa itu Flow|Flow]], [[Docs/Modul Developer/Group/Apa itu Group|Group]], dan Workspace selalu tertutup bagi tamu, meskipun [[^field|Visible]]-nya [[^value/boolean/allow]].

## Membagikan lewat Tautan

>**warning** Siapkan Workspace khusus
>Buat Workspace tersendiri untuk tamu dan atur hak aksesnya sebelum membagikan. Jangan membagikan [[^field/workspace|Origin]], karena seluruh hak aksesnya [[^value/boolean/allow]].

1. Buka halaman kerja [[Docs/Modul Developer/Workspace/Apa itu Workspace|Workspace]] yang akan dibagikan
2. Klik [[^button/share|Share]]
3. Centang [[^field|The link is open]]
4. Atur [[#Menentukan Batas Tamu|batas tamu]]
5. Klik [[^button/empty|Save]]
6. Salin tautan dengan [[^button/empty|Copy]], lalu kirimkan ke penerima

![[Docs/Modul Developer/Workspace/share-workspace.png|Tab Share link untuk membagikan Workspace]]

<!--
  * [TODO] Tempatkan gambar share-workspace.png (jendela AI and sharing, tab Share link). Anotasi: 1 The link is open, 2 tautan, 3 Guests can, 4 Last day, 5 Guests may connect their own AI agent.
  * [TODO] Tempatkan gambar guest-workspace.png (halaman tamu) pada bagian [[#Halaman Tamu]].
-->

### Menentukan Batas Tamu

| Isian | Fungsi |
| --- | --- |
| [[^field|Guests can]] | Tingkat akses tertinggi bagi tamu. Penjelasan setiap tingkat ada di [[Docs/Modul Developer/Workspace/Menghubungkan AI#Tingkat Akses|Tingkat Akses]]. |
| [[^field|Last day (empty: no end)]] | Hari terakhir tautan dapat dibuka. Kosongkan jika tanpa batas waktu. |
| [[^field|Guests may connect their own AI agent]] | Mengizinkan tamu menghubungkan AI agent. Jika dimatikan, AI agent tamu yang sudah terhubung ikut berhenti sampai isian ini dicentang lagi. |

### Syarat Membagikan

- [[^field|Component Access]] [[^field|Update]] dan [[^field|Function Access]] [[^field|Publish]] pada Workspace yang dibagikan bernilai [[^value/boolean/allow]] di Workspace aktif Anda.
- [[Docs/Modul Developer/Group/Apa itu Group|Group]] Anda memiliki Workspace yang dibagikan.

Anggota yang hanya memiliki [[^field|View Publish]] dapat melihat dan menyalin tautan, tetapi tidak dapat mengubahnya. Untuk mencegah anggota membagikan Workspace, atur [[^field|Publish]] pada baris Workspace menjadi [[^value/boolean/disallow]].

## Halaman Tamu

Tamu melihat nama Workspace, nama Pro, dan daftar komponen yang diizinkan.

| Komponen | Yang dapat dilakukan tamu |
| --- | --- |
| [[Docs/Modul Data/Table/Apa itu Table|Table]] | Mencari, mengurutkan, dan membuka halaman data. Menambah, mengubah, atau menghapus [[Docs/Tipe Data/Row]] jika diizinkan. |
| [[Docs/Modul Data/Enum/Apa itu Enum|Enum]] dan [[Docs/Modul Data/Tree/Apa itu Tree|Tree]] | Melihat isinya, serta mengelola [[Docs/Tipe Data/EnumData]] dan [[Docs/Tipe Data/Node]] jika diizinkan. |
| Komponen lainnya | Melihat keterangan komponen. Untuk membagikan tampilan [[Docs/Modul Interface/Canvas/Apa itu Canvas|Canvas]] atau [[Docs/Modul Interface/Form/Apa itu Form|Form]], gunakan [[Docs/Modul Developer/Workspace/Function Access#Publish dan View Publish|Publish]]. |

Jika diizinkan, tamu dapat klik [[^button/ai|Connect AI]] di halaman ini untuk menghubungkan AI agent miliknya. AI agent tamu memiliki batas yang sama dengan tamu.

## Mengakhiri Akses Tamu

| Kebutuhan | Cara | Dampak |
| --- | --- | --- |
| Menutup tautan | Hapus centang [[^field|The link is open]], lalu klik [[^button/empty|Save]] | Tautan tidak dapat dibuka, dan semua AI agent tamu dicabut. Jika dibuka kembali, alamat tautannya baru. |
| Mengganti tautan yang bocor | Klik [[^button/empty|Make a new link]] | Tautan lama berhenti bekerja, semua AI agent tamu dicabut, dan tautan baru tampil. |
| Mencabut satu AI agent tamu | Klik [[^button/empty|Remove]] pada [[^field|AI agents of guests]] | Hanya AI agent itu yang berhenti. Pemiliknya masih dapat membuka tautan. |

>**warning** Semua tamu ikut terputus
>Menutup atau mengganti tautan berlaku untuk semua tamu sekaligus. Kirim tautan baru kepada penerima yang masih membutuhkannya.

## Contoh Penggunaan

**Bekerja bersama vendor tanpa membuatkan akun**

Tim pengadaan perlu vendor memperbarui status pengiriman. Vendor tidak boleh melihat harga internal maupun data vendor lain.

**Komponen yang terlibat**

| Komponen | Peran |
| --- | --- |
| [[^field/workspace|Portal Vendor]] | Workspace khusus dengan tautan terbuka dan batas tamu [[^field|Edit data]]. |
| [[^field/table|Pengiriman]] | [[^field|Visible]] [[^value/boolean/allow]]. Pada [[^field|Data Access]] hanya [[^field|Update]] yang [[^value/boolean/allow]]. |
| [[^field/enum|Status Pengiriman]] | [[^field|Visible]] [[^value/boolean/allow]] dengan [[^field|Data Access]] [[^value/boolean/disallow]], sehingga vendor hanya dapat memilih status. |
| [[^field/table|Harga Internal]] | [[^field|Visible]] [[^value/boolean/disallow]]. |

**Hasil yang dirasakan**

- Vendor memperbarui status langsung di sumber data, tanpa berkas yang dikirim bolak-balik.
- Perubahan status dapat memicu [[Docs/Modul Logic/Flow/Apa itu Flow|Flow]] tim Anda, misalnya untuk memberi tahu gudang.
- Akses berakhir sendiri sesuai [[^field|Last day (empty: no end)]].

**Ide skenario lain**

| Kebutuhan | Pengaturan |
| --- | --- |
| Auditor memeriksa data selama satu minggu. | [[^field|Read]] dengan [[^field|Last day (empty: no end)]] satu minggu ke depan. |
| Konsultan menganalisis data dengan AI agent miliknya. | [[^field|Read]] dan [[^field|Guests may connect their own AI agent]] dicentang. |
| Mitra menyusun struktur data bersama tim Anda. | [[^field|Build]] pada Workspace di dalam folder khusus. |

<!--
  * [TODO] Nama komponen pada contoh (Portal Vendor, Pengiriman, Status Pengiriman, Harga Internal) adalah nama generik. Sesuaikan bila perlu.
-->

## Praktik Terbaik

- **Tempatkan Workspace di folder khusus.** Folder itu menjadi root, sehingga tamu tidak melihat isi folder lain.
- **Mulai dari [[^field|Read]]**, lalu naikkan jika penerima memang perlu mengubah data.
- **Isi [[^field|Last day (empty: no end)]]** untuk pekerjaan yang memiliki batas waktu.
- **Periksa [[^field|Visible]] setiap komponen**, termasuk komponen yang baru ditambahkan ke folder tersebut.
- **Pantau tab [[^field|Activity]].** Pekerjaan tamu dan AI agent miliknya ikut tercatat. Lihat [[Docs/Modul Developer/Workspace/Menghubungkan AI#Memantau Aktivitas|Memantau Aktivitas]].

## Batasan dan Catatan

- Siapa pun yang memiliki tautan dapat membuka Workspace, termasuk jika tautan itu diteruskan ke orang lain. Phoenix tidak mengetahui identitas tamu.
- Batas tamu paling tinggi adalah [[^field|Build]].
- Isi [[Docs/Modul Data/Table/Column Sensitive|Column Sensitive]] selalu tampil sebagai [[^field|(hidden)]] bagi tamu dan AI agent miliknya.
- [[Docs/Modul Logic/Flow/Apa itu Flow|Flow]], [[Docs/Modul Developer/Group/Apa itu Group|Group]], dan Workspace selalu tertutup bagi tamu.
- Perubahan data oleh tamu dapat memicu [[Docs/Dasar/Apa itu Event|Event]] yang terhubung ke Flow.
- Perubahan hak akses di halaman kerja Workspace langsung berlaku bagi tamu yang sedang membuka tautan.
- Menghapus Workspace juga mengakhiri tautannya.

## TL:DR

- Klik [[^button/share|Share]] di halaman kerja Workspace, centang [[^field|The link is open]], lalu klik [[^button/empty|Save]].
- Tamu dibatasi oleh hak akses Workspace **dan** [[^field|Guests can]]. Yang lebih ketat yang berlaku.
- Siapkan Workspace khusus untuk tamu, jangan membagikan [[^field/workspace|Origin]].
- Tutup tautan atau klik [[^button/empty|Make a new link]] untuk mengakhiri akses semua tamu beserta AI agent miliknya.

## FAQ : Pertanyaan yang Sering Diajukan

>**faq**
>**Apakah penerima perlu akun Phoenix?**
>Tidak. Tautan dapat dibuka langsung di *browser*.
>**Apa bedanya dengan Publish?**
>[[^field|Publish]] membagikan satu komponen. Tautan Workspace membagikan satu ruang kerja dengan hak akses yang diatur di Workspace.
>**Mengapa tombol Share menolak permintaan saya?**
>Anda memerlukan [[^field|Update]] dan [[^field|Publish]] [[^value/boolean/allow]] pada Workspace tersebut, dan [[Docs/Modul Developer/Group/Apa itu Group|Group]] Anda harus memilikinya. Lihat [[#Syarat Membagikan]].
>**Dapatkah saya membuat tautan berbeda untuk setiap penerima?**
>Satu Workspace hanya memiliki satu tautan. Buat Workspace terpisah jika setiap penerima memerlukan akses atau masa berlaku yang berbeda.
>**Apakah tamu dapat mengubah hak akses?**
>Tidak. Workspace dan [[Docs/Modul Developer/Group/Apa itu Group|Group]] selalu tertutup bagi tamu.
