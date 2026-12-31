---
    status: release
    title: "Menghubungkan Column ke Perangkat"
    description: Penjelasan cara menampilkan nilai perangkat di Column Table dan mengubah perangkat langsung dari sel
    pageDecoration:
      tree:
        priority: 4.5
---
# Menghubungkan Column ke Perangkat

Column pada [[Docs/Modul Data/Table/Apa itu Table|Table]] dapat mengikuti perangkat yang tertaut di [[Docs/Tipe Data/Row]] yang sama. Suhu dari sebuah sensor, misalnya, tampil di Column Suhu tanpa ada yang mengetiknya. Bila perangkat mendukung, mengubah selnya juga mengubah perangkat.

Isi Column tersebut adalah nilai biasa. Anda dapat memakainya di [[Docs/Tipe Data/Expression]], [[Docs/Tipe Data/Query]], [[Docs/Modul Interface/Canvas/Apa itu Canvas|Canvas]], dan [[Docs/Modul Logic/Flow/Apa itu Flow|Flow]] seperti Column lain.

## Read-only atau Two-way

| Pilihan | Yang mengisi sel | Cocok untuk |
| --- | --- | --- |
| [[^field|Read-only]] | Hanya perangkat. | Hasil pengukuran, misalnya suhu dan daya listrik. |
| [[^field|Two-way (changes the device)]] | Perangkat, serta anggota dan Flow yang mengirim permintaan ke perangkat. | Hal yang dapat diatur, misalnya lampu dan kecerahan. |

Pilih [[^field|Read-only]] bila ragu. Pilihan ini dapat diganti kapan saja.

## Menghubungkan Column

Table harus memiliki satu Column bertipe [[Docs/Tipe Data/Thing]]. Sebaiknya [[Docs/Tipe Data/Thing#Menautkan Perangkat|tautkan satu perangkat]] lebih dahulu, agar nama propertinya muncul sebagai saran.

![[Docs/Modul Data/Table/link-column-table.png|Dialog Update Table dengan Column yang mengikuti perangkat]]

1. Buka halaman kerja Table
2. Klik [[^button/edit|Edit]]
3. Siapkan Column yang akan mengikuti perangkat. Tipenya harus [[Docs/Tipe Data/Number]], [[Docs/Tipe Data/Boolean]], [[Docs/Tipe Data/String]], atau [[Docs/Tipe Data/Text]]
4. Pada [[^field|Header]] Column tersebut, ganti [[^field|Filled in by people]] menjadi [[^field|Follows]] diikuti nama Column Thing
5. Isi nama properti di bawahnya, misalnya `temperature`. Penulisannya harus sama persis dengan yang dikirim perangkat
6. Pilih [[^field|Read-only]] atau [[^field|Two-way (changes the device)]]
7. Klik [[^button|Update]]

Setiap Row menampilkan nilai perangkatnya masing-masing. Satu Column Thing dapat diikuti beberapa Column sekaligus.

>**warning** Isi lama Column diganti
> Setelah dihubungkan, isi Column pada semua Row diganti dengan nilai perangkat. Sel pada Row tanpa perangkat menjadi kosong. Gunakan Column baru bila isi lamanya masih diperlukan.

| Jenis nilai perangkat | Tipe Column yang disarankan |
| --- | --- |
| Angka, misalnya suhu | [[Docs/Tipe Data/Number]]. Satuannya tampil di sebelah angka. |
| Nyala atau mati | [[Docs/Tipe Data/Boolean]] |
| Teks, misalnya mode kerja | [[Docs/Tipe Data/String]] |

## Mengubah Perangkat dari Sel

![[Docs/Modul Data/Table/two-way-table.png|Kecerahan lampu yang sedang menunggu jawaban perangkat]]

1. Buka halaman kerja Table
2. Klik sel pada Column [[^field|Two-way (changes the device)]]
3. Nilai [[Docs/Tipe Data/Boolean]] langsung berganti. Untuk tipe lain, ketik nilainya lalu tekan `Enter`, atau `Esc` untuk membatalkan

Permintaan dikirim saat itu juga, tanpa klik [[^button/save|Save]]. Selama menunggu jawaban perangkat, nilai yang baru tampak pudar dengan tanda berputar di sampingnya.

| Yang terjadi | Yang tampil di sel |
| --- | --- |
| Perangkat menerapkan nilainya | Nilai baru. |
| Perangkat tidak menjawab dalam 10 detik | Nilai terakhir dari perangkat, dengan alasan berwarna merah. |
| Perangkat memilih nilai lain | Nilai dari perangkat, misalnya `40` untuk permintaan `43`, beserta keterangannya. |

>**warning** Perubahan memengaruhi alat yang sebenarnya
> Anggota dengan [[Docs/Modul Developer/Workspace/Data Access|Data Access]] [[^field|Update]] pada Table dapat mengubah perangkat. Jangan mengandalkan Phoenix sebagai satu-satunya pengaman untuk alat seperti pemanas atau motor.

## Mengapa Sel Tidak Dapat Diubah?

Arahkan kursor ke sel untuk melihat keterangannya.

| Penyebab | Yang dapat dilakukan |
| --- | --- |
| Belum ada perangkat di Row tersebut | [[Docs/Tipe Data/Thing#Menautkan Perangkat|Tautkan perangkat]]. |
| Perangkat [[^field|Offline]] atau [[^field|No connection]] | Tunggu sampai perangkat terhubung. Phoenix tidak menyimpan permintaan untuk dikirim nanti. |
| Properti hanya dapat dibaca pada perangkat ini | Perangkatnya memang tidak menerima perubahan. |
| Column diatur [[^field|Read-only]] | Ganti menjadi [[^field|Two-way (changes the device)]] bila perangkat mendukungnya. |
| Terlalu banyak perubahan dalam waktu singkat | Tunggu beberapa detik. Batasnya 30 perubahan dalam 10 detik per perangkat. |

## Mengubah Perangkat dari Flow

Gunakan [[Docs/Modul Logic/Flow/Flow Block/Data Table/TableData Setter|TableData Setter Block]] pada Column [[^field|Two-way (changes the device)]].

- Flow langsung berlanjut lewat [[^output|Pass]] setelah permintaan diterima Phoenix, tanpa menunggu jawaban perangkat.
- Bila permintaan ditolak, misalnya karena perangkat [[^field|Offline]] atau Column-nya [[^field|Read-only]], alur berlanjut lewat [[^output|Value Conflict]].
- Untuk mengetahui bahwa perangkat benar-benar berubah, gunakan [[Docs/Modul Logic/Flow/Flow Block/Event/Thing Event|Thing Event]] pada [[^field|A value changes]].

## Melepas Hubungan

Buka [[^button/edit|Edit]], kembalikan [[^field|Header]] menjadi [[^field|Filled in by people]], lalu klik [[^button|Update]]. Nilai terakhirnya tetap tersimpan dan dapat diisi manual lagi.

Hubungan juga berakhir bila Column Thing dihapus atau tipe salah satu Column diganti.

## Batasan dan Catatan

- [[Docs/Modul Data/Table/Row Form|Row Form]], [[Docs/Modul Data/Table/Mengimpor|Import]], [[Docs/Modul Interface/Form/Apa itu Form|Form]] publik, dan AI agent tidak dapat mengisi Column yang mengikuti perangkat.
- Perubahan dari perangkat tidak memicu [[Docs/Modul Logic/Flow/Flow Block/Event/Table Row Event|Table Row Event]] dan tidak masuk ke riwayat Row. Riwayatnya ada di [[Docs/Tipe Data/Thing#Membaca Nilai dan Riwayat|Thing]].
- Halaman kerja Table memperbarui nilainya sendiri. Komponen lain perlu [[^button/refresh|Refresh]].

## Lihat Juga

- [[Docs/Tipe Data/Thing]]
- [[Docs/Modul Developer/Connection/Apa itu Connection|Connection]]
- [[Docs/Modul Data/Table/Mengubah|Mengubah Table]]
