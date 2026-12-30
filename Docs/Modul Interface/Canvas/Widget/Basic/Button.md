---
    status: release
    title: Widget Button
    description: Widget Button menambahkan tombol pada Canvas yang dapat menjalankan aksi, memicu Flow, atau membuka komponen lain.
    pageDecoration:
      tree:
        priority: 0
---
# Widget Button

>**note** Widget Button merupakan salah satu widget pada [[Docs/Modul Interface/Canvas/Apa itu Canvas|Canvas]]. Daftar widget lainnya ada di [[Docs/Modul Interface/Canvas/Widget/Pengenalan|Widget Canvas]].

Widget Button adalah [[Docs/Modul Interface/Canvas/Widget/Pengenalan|Widget]] untuk menambahkan tombol di dalam [[Docs/Modul Interface/Canvas/Apa itu Canvas|Canvas]]. Aksi tombol diatur melalui [[^field|On click]] pada Header Toolbar. Tombol dapat mengisi [[Docs/Modul Interface/Canvas/Parameter|Parameter]], membuka Canvas atau tautan lain, dan memulai [[Docs/Modul Logic/Flow/Apa itu Flow|Flow]].

## Menambahkan Widget Button

Ketik `/button` dalam [[^field|Type something here to add...]] untuk menambahkan tombol. Langkah lengkapnya ada di [[Docs/Modul Interface/Canvas/Widget/Menambahkan|Menambahkan Widget]].

## Antarmuka Widget Button

![[Docs/Modul Interface/Form/Widget/Button/interface-widget-button.png]]
Pada [[^mode/edit|Edit]], klik kiri widget untuk menampilkan [[Docs/Modul Interface/Canvas/Widget/Mengonfigurasi#Header Toolbar]] di atas widget, [[Docs/Modul Interface/Canvas/Widget/Mengonfigurasi#Layout Panel]] di bawah widget.

### Header Toolbar

| Elemen | Fungsi |
| --- | --- |
| Ikon Button (paling kiri) | Menandai jenis widget. |
| Ikon pegangan ⋮⋮ | Memindahkan widget ke posisi atau Layout lain. |
| [[^field|Text]] | Tulisan pada tombol. |
| Tampilan | [[^value/radio|Filled]], [[^value/radio|Outline]], atau [[^value/radio|Link]]. |
| [[^field|On click]] | Menentukan aksi tombol. Lihat [[#Fungsi Button]]. |
| [[^field|Visible]] | Menampilkan tombol hanya bila syaratnya terpenuhi. |
| [[^button/delete|Remove]] | Menghapus widget dari Canvas. Lihat [[#Menghapus Widget Button]]. |

### Layout Panel

Mengubah ukuran, *padding*, dan *margin* pada widget dilakukan lewat Layout Panel (ikon kecil di bawah Elemen yang difokuskan). Lihat [[Docs/Modul Interface/Canvas/Widget/Mengonfigurasi#Layout Panel]].

### Fungsi Button

| Fungsi | Penjelasan |
| --- | --- |
| [[^field|Fill Parameters]] | Mengisi [[Docs/Modul Interface/Canvas/Parameter|Parameter]] pada Canvas ini. |
| [[^field|Open a Canvas]] | Membuka [[Docs/Modul Interface/Canvas/Apa itu Canvas|Canvas]] lain dan mengisi Parameternya. |
| [[^field|Open a link]] | Membuka tautan `https://`, `mailto:`, atau `tel:`. |
| [[^field|Start a Flow]] | Memulai [[Docs/Modul Logic/Flow/Apa itu Flow|Flow]] melalui Flow Block [[Docs/Modul Logic/Flow/Flow Block/Event/Pulser|Pulser]]. Pilih [[^field|Row from]] bila Flow membutuhkan sebuah [[Docs/Tipe Data/Row]]. |
| [[^field|Open the Row Form]] | Membuka [[Docs/Modul Data/Table/Row Form|Row Form]] untuk Row pada Parameter yang dipilih di [[^field|Row from]]. |

Cara mengisinya dijelaskan di [[Docs/Tipe Data/Action]].

>**warning** Siapa yang dapat memulai Flow
> Semua orang yang dapat membuka Canvas dapat memulai Flow lewat tombol. Pada tautan publik, Flow tetap tidak aktif sampai Anda mengizinkannya di konfigurasi [[Docs/Modul Interface/Canvas/Mempublikasi#Button pada Tautan Publik|Publish]].

## Menghapus Widget Button

Langkah menghapus Widget Button sama dengan menghapus widget lain. Lihat [[Docs/Modul Interface/Canvas/Widget/Menghapus|Menghapus Elemen]].

>**danger** Dampak penghapusan
> Menghapus widget akan menghapus semua konfigurasi yang ada, termasuk aksi tombol yang sudah didefinisikan. Flow dan komponen yang dipicu tetap aman. Setelah terhapus, aksi tidak bisa dikembalikan.

## Praktik Terbaik

- **Berhati-hati dengan Canvas publik.** Setelah Flow diizinkan di konfigurasi Publish, siapa pun yang memiliki tautan dapat memulainya, jadi pastikan [[Docs/Modul Logic/Flow/Flow Block/Event/Pulser|Pulser]] dan Flow yang dipicu aman dijalankan publik.
- **Gunakan satu tombol untuk satu tujuan.** Tombol yang jelas fungsinya memudahkan pembaca memahami hasil dari menekannya.
- **Atur [[^field|min.]] tinggi dan lebar.** Beri ruang cukup agar tombol mudah ditekan dan tidak terpotong oleh widget lain pada Canvas.

## FAQ : Pertanyaan yang Sering Diajukan

> **faq**
> **Di mana aksi tombol diatur?**
> Pada [[^field|On click]] di [[Docs/Modul Interface/Canvas/Widget/Mengonfigurasi#Header Toolbar|Header Toolbar]]. Lihat [[Docs/Tipe Data/Action]].
> **Apa yang dapat dilakukan widget Button?**
> Mengisi [[Docs/Modul Interface/Canvas/Parameter|Parameter]], membuka Canvas atau tautan lain, dan memulai [[Docs/Modul Logic/Flow/Apa itu Flow|Flow]].
> **Flow Block apa yang menerima pemicu dari Button?**
> Flow Block Event yang menerima pemicu dari Button adalah [[Docs/Modul Logic/Flow/Flow Block/Event/Pulser|Pulser]].
> **Komponen apa saja yang dapat dibuka oleh Button?**
> [[Docs/Modul Interface/Canvas/Apa itu Canvas|Canvas]] dapat dipilih langsung beserta nilai [[Docs/Modul Interface/Canvas/Parameter|Parameter]]-nya. Komponen lain dibuka lewat [[^field|Open a link]] dengan alamat halamannya.
> **Apakah Button dapat ditekan oleh publik?**
> Ya, bila Canvas dipublikasikan dengan Status [[^value/radio|Active]]. Khusus tombol yang memulai Flow, izinkan dulu di konfigurasi [[Docs/Modul Interface/Canvas/Mempublikasi|Publish]].
> **Apakah menghapus widget menghapus Flow yang dipicunya?**
> Tidak. Menghapus widget hanya menghapus tampilan dan konfigurasinya. Flow dan komponen yang dipicu tetap aman.

