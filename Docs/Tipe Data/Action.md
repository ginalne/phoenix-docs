---
    status: release
    title: "Action"
    description: Penjelasan aksi yang dijalankan saat Button atau Row pada Canvas diklik
    pageDecoration:
      tree:
        priority: 0
---
# Action

Action menentukan apa yang terjadi saat pembaca mengklik [[Docs/Modul Interface/Canvas/Widget/Basic/Button|Widget Button]] sebuah [[Docs/Tipe Data/Row]], atau bagian dari chart pada [[Docs/Modul Interface/Canvas/Apa itu Canvas|Canvas]].

## Penggunaan

| Widget | Yang diklik |
| --- | --- |
| [[Docs/Modul Interface/Canvas/Widget/Basic/Button|Button]] | Tombol |
| [[Docs/Modul Interface/Canvas/Widget/Interface/Table|Table]] | Row |
| [[Docs/Modul Interface/Canvas/Widget/Interface/Gallery|Gallery]] dan [[Docs/Modul Interface/Canvas/Widget/Interface/Kanban|Kanban]] | Kartu |
| [[Docs/Modul Interface/Canvas/Widget/Interface/Timeline|Timeline]] dan [[Docs/Modul Interface/Canvas/Widget/Interface/Gantt|Gantt]] | Bilah |
| [[Docs/Modul Interface/Canvas/Widget/Interface/Space|Space]] | Objek |
| [[Docs/Modul Interface/Canvas/Widget/Chart/Bar|Chart Bar]], [[Docs/Modul Interface/Canvas/Widget/Chart/Line|Chart Line]], dan [[Docs/Modul Interface/Canvas/Widget/Chart/Pie|Chart Pie]] | Batang, titik, atau irisan |

## Pilihan Aksi

| Aksi | Hasil |
| --- | --- |
| [[^field|Nothing]] | Tidak terjadi apa-apa. |
| [[^field|Fill Parameters]] | Mengisi [[Docs/Modul Interface/Canvas/Parameter|Parameter]] pada Canvas yang sedang dibuka. |
| [[^field|Open a Canvas]] | Membuka Canvas lain dan mengisi Parameternya. |
| [[^field|Open a link]] | Membuka tautan `https://`, `mailto:`, atau `tel:`. |
| [[^field|Start a Flow]] | Memulai [[Docs/Modul Logic/Flow/Apa itu Flow|Flow]] melalui [[Docs/Modul Logic/Flow/Flow Block/Event/Pulser|Pulser]] yang dipilih. Row yang diklik keluar dari output [[^output|Row]]. |
| [[^field|Open the Row Form]] | Membuka [[Docs/Modul Data/Table/Row Form|Row Form]] untuk melihat dan mengubah Row. Tidak tersedia pada chart. |

## Mengatur Action

1. Pada [[Docs/Modul Interface/Canvas/Antarmuka#Mode View dan Edit|Edit Mode]], pilih widget.
2. Klik tombol [[^field|On click]] pada Header Toolbar.
3. Pilih aksi, lalu lengkapi isiannya.

Pada [[^field|Fill Parameters]] dan [[^field|Open a Canvas]], tentukan nilai untuk setiap Parameter. Pilihannya hanya yang cocok dengan tipe Parameter tersebut.

| Nilai | Penjelasan |
| --- | --- |
| [[^field|Leave as it is]] | Parameter tidak diubah. |
| [[^field|The Row that is clicked]] | Row yang diklik. |
| [[^field|What is clicked]] | Kelompok data dari bagian chart yang diklik, misalnya pelanggan pada chart penjualan per pelanggan. |
| Column | Nilai Column pada Row yang diklik. |
| Parameter | Nilai Parameter pada Canvas yang sedang dibuka. |
| Teks | Nilai yang Anda tulis. |

Button tidak memiliki Row sendiri. Pada [[^field|Open the Row Form]] dan [[^field|Start a Flow]], pilih Parameter bertipe [[Docs/Tipe Data/Row]] di [[^field|Row from]].

## Hal yang Perlu Diperhatikan

- Aksi berjalan di View Mode. Di Edit Mode, klik dipakai untuk memilih widget.
- Mengklik bagian chart yang sama sekali lagi mengosongkan Parameter.
- Bagian chart hanya dapat mengisi Parameter bila Query dikelompokkan berdasarkan [[Docs/Tipe Data/Row]], [[Docs/Tipe Data/EnumData]], atau [[Docs/Tipe Data/String]]. Chart yang dikelompokkan berdasarkan waktu belum dapat mengisi Parameter.
- [[^field|Open the Row Form]] memerlukan hak akses untuk mengubah Row pada Table sumber, dan tidak tersedia pada tautan publik.
- Pada tautan publik, [[^field|Start a Flow]] harus diizinkan di konfigurasi [[Docs/Modul Interface/Canvas/Mempublikasi#Button pada Tautan Publik|Publish]].

## Format

>**note** Action tidak dapat dipilih sebagai tipe data [[Docs/Tipe Data/Column]]. Action hanya diatur pada widget Canvas.
