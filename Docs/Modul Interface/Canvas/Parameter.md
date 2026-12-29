---
    status: release
    title: "Parameter Canvas"
    description: Penjelasan Parameter, yaitu nilai yang dapat diganti agar satu Canvas menampilkan data yang berbeda
    pageDecoration:
      tree:
        priority: 0.2
---
# Parameter Canvas

Parameter adalah nilai pada [[Docs/Modul Interface/Canvas/Apa itu Canvas|Canvas]] yang dapat diganti tanpa mengubah desainnya. Dengan Parameter, satu Canvas dapat dipakai untuk banyak data, misalnya satu desain rincian untuk semua pesanan.

Parameter baru berpengaruh setelah diikat ke [[Docs/Tipe Data/Query]] pada widget. Cara mengikatnya dijelaskan di [[Docs/Modul Interface/Canvas/Binding|Binding dalam Canvas]].

![[Docs/Modul Interface/Canvas/parameter-canvas.png|Pengaturan sebuah Parameter bertipe Row]]

## Membuat Parameter

1. Pindah ke [[Docs/Modul Interface/Canvas/Antarmuka#Mode View dan Edit|Edit Mode]].
2. Klik [[^button/empty|+ Parameter]] pada bilah Parameter di atas Canvas.
3. Isi [[^field|Label]]. [[^field|Name]] terisi otomatis dari Label.
4. Pilih [[^field|Source]], lalu lengkapi isian di bawahnya.
5. Klik [[^button|Save]].

Klik nama Parameter pada bilah untuk mengubahnya. Tombol ‹ dan › memindahkan urutannya.

## Atribut Parameter

| Atribut | Fungsi |
| --- | --- |
| [[^field|Label]] | Nama yang dilihat pembaca pada bilah Parameter. |
| [[^field|Name]] | Nama di dalam tautan dan Expression. Terdiri dari huruf kecil, angka, dan garis bawah, serta unik dalam satu Canvas. |
| [[^field|Source]] | Asal nilai Parameter. Lihat [[#Asal Nilai]]. |
| [[^field|In the bar]] | [[^field|Show]] menampilkan isian, [[^field|Read only]] hanya menampilkan nilainya, dan [[^field|Hide]] menyembunyikannya dari pembaca. |

> **warning** Mengganti Name memengaruhi tautan
> Tautan yang sudah dibagikan memakai Name lama tidak lagi mengisi Parameter tersebut. Widget pada Canvas yang sama tidak terpengaruh.

### Asal Nilai

| Source | Nilai Parameter |
| --- | --- |
| [[^field|Input, from the link or the person]] | Diisi oleh pembaca pada bilah Parameter atau dari tautan. |
| [[^field|Column of a Row]] | Diambil dari [[Docs/Tipe Data/Column]] milik Parameter lain yang bertipe [[Docs/Tipe Data/Row]], misalnya pelanggan dari pesanan yang dipilih. |
| [[^field|Expression]] | Dihitung dengan [[Docs/Tipe Data/Expression]], misalnya `TODAY() > pesanan.Tenggat`. |
| [[^field|Query with one value]] | Hasil [[Docs/Tipe Data/Query]] yang mengeluarkan satu nilai, misalnya total semua item. |

### Atribut untuk Input

| Atribut | Fungsi |
| --- | --- |
| [[^field|Type]] | [[Docs/Tipe Data/Row]], [[Docs/Tipe Data/EnumData]], [[Docs/Tipe Data/String]], [[Docs/Tipe Data/Number]], [[Docs/Tipe Data/Boolean]], [[Docs/Tipe Data/Date]], [[Docs/Tipe Data/DateTime]], [[Docs/Tipe Data/Time]], atau [[Docs/Tipe Data/Year]]. Untuk Row dan EnumData, pilih juga Table atau Enum-nya. |
| [[^field|Default Value]] | Nilai yang dipakai ketika Parameter tidak ditentukan. Dapat berupa Expression, misalnya `TODAY()`. |
| [[^field|Only some of the Rows]] | Membatasi Row yang dapat dipilih dengan Query. |
| [[^field|Show this Canvas in the right-click menu of a Row]] | Menambahkan Canvas ke menu [[^field|Open in]] pada Row di Table tersebut. |
| [[^field|Required]] | Widget yang memakai Parameter ini menunggu sampai nilainya diisi. |

## Memakai Bilah Parameter

| Tombol | Fungsi |
| --- | --- |
| Tombol kembali | Mengembalikan semua isian ke [[^field|Default Value]]. |
| [[^button/empty|Copy link]] | Menyalin tautan Canvas beserta nilai yang sedang dipakai. |
| [[^button/empty|View as user]] | Pada Edit Mode, menampilkan Canvas seperti yang dilihat pembaca. |

Nilai yang diisi pembaca ikut tertulis pada tautan, sehingga tombol kembali pada peramban mengembalikan nilai sebelumnya. Mengisi Parameter tidak mengubah desain Canvas.

## Membuka Canvas dengan Parameter

| Cara | Penjelasan |
| --- | --- |
| Tautan | Tambahkan nilainya di belakang tautan, misalnya `?pesanan=12`. Untuk Row, isi dengan [[^field|ID]] yang tampil pada Table. |
| Menu Row | Klik kanan Row pada [[Docs/Modul Data/Table/Apa itu Table|Table]] atau komponen lain yang menampilkannya ➜ [[^field|Open in]] ➜ pilih Canvas. |
| Klik pada widget | [[Docs/Modul Interface/Canvas/Widget/Basic/Button|Widget Button]] atau Row pada widget membuka Canvas lain dan mengisi Parameternya. Lihat [[Docs/Tipe Data/Action]]. |

Bila nilainya tidak ditentukan, Canvas memakai [[^field|Default Value]]. Bila nilai pada tautan tidak cocok dengan tipenya, isian tersebut menampilkan pesan kesalahan dan dianggap kosong.

Pada Canvas yang dipublikasikan, Row tidak dapat dibuka dengan [[^field|ID]]. Pakai [[^field|Copy public link]] pada menu Row. Lihat [[Docs/Modul Interface/Canvas/Mempublikasi#Parameter pada Tautan Publik|Parameter pada Tautan Publik]].

## Menghapus Parameter

Buka pengaturan Parameter, lalu klik [[^button/delete|Delete Parameter]]. Pengaturan menampilkan jumlah widget dan Parameter lain yang masih memakainya.

>**warning** Parameter yang masih dipakai
> Widget dan Parameter lain yang masih memakainya menampilkan error sampai Anda mengubahnya.

## Contoh Penggunaan

Anda membuat Canvas untuk menampilkan rincian satu [[Docs/Tipe Data/Row]] pesanan.

1. Buat Parameter `pesanan` bertipe Row dari Table pesanan. Aktifkan [[^field|Required]] dan [[^field|Show this Canvas in the right-click menu of a Row]].
2. Ikat Parameter itu ke Filter pada Query setiap widget lewat [[Docs/Modul Interface/Canvas/Binding|Binding]].
3. Buka Table pesanan, klik kanan sebuah pesanan, lalu pilih Canvas tersebut pada [[^field|Open in]].

Ketika Anda memilih pesanan lain, desain yang sama menampilkan informasi pesanan tersebut.

## Lihat Juga

- [[Docs/Modul Interface/Canvas/Binding|Binding dalam Canvas]]
- [[Docs/Expression/Operator|Expression Operator]]
- [[Docs/Query/Filter/Operand|Query Filter Operand]]
