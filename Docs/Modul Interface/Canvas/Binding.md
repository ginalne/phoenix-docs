---
    status: release
    title: "Binding dalam Canvas"
    description: Penjelasan Binding, yaitu cara mengikat Parameter Canvas ke widget
    pageDecoration:
      tree:
        priority: 0
---
# Binding dalam Canvas

Binding pada Canvas adalah pengikatan [[Docs/Modul Interface/Canvas/Parameter|Parameter]] ke [[Docs/Modul Interface/Canvas/Widget/Pengenalan|widget]]. Isi widget tidak lagi ditulis tetap, tetapi mengikuti nilai Parameter. Ketika Parameter diganti, widget ikut berubah.

> **note** Parameter dan Binding
> Parameter adalah nilai yang disiapkan pada Canvas. Binding adalah cara widget memakai nilai tersebut. Satu Parameter dapat diikat ke banyak widget.

| Yang diikat | Hasil |
| --- | --- |
| [[#Mengikat Parameter ke Query|Filter pada Query]] | Data widget disaring sesuai Parameter. |
| [[#Menampilkan Widget dengan Syarat|Visible]] | Widget atau Layout hanya tampil bila syaratnya terpenuhi. |
| [[#Menulis Nilai di Dalam Teks|Teks]] | Nilai Parameter tampil di dalam kalimat. |
| [[#Mengubah Parameter dari Widget|Klik]] | Pembaca mengubah Parameter dengan mengklik widget. |

## Mengikat Parameter ke Query

1. Siapkan [[Docs/Modul Interface/Canvas/Parameter|Parameter]] pada Canvas.
2. Pindah ke [[Docs/Modul Interface/Canvas/Antarmuka#Mode View dan Edit|Edit Mode]], lalu pilih widget.
3. Klik [[^button/nolabel/q]] untuk membuka konfigurasi Query.
4. Tambahkan [[^field|Filter]], lalu pilih Column dan operator.
5. Pilih Parameter pada [[^field|@ Use a Parameter…]]. Hanya Parameter yang tipe datanya cocok yang ditampilkan.

Untuk nilai yang perlu dihitung, klik `fx` lalu tulis [[Docs/Tipe Data/Expression]], misalnya `pesanan.Pelanggan` atau `mulai + 7`. Pilihan saat nilainya kosong dijelaskan di [[Docs/Query/Filter/Operand#Operand yang Dihitung|Operand yang Dihitung]].

## Menampilkan Widget dengan Syarat

1. Pada Edit Mode, pilih widget atau Layout.
2. Klik tombol [[^field|Visible]] pada Header Toolbar.
3. Tulis Expression yang menghasilkan [[Docs/Tipe Data/Boolean]], misalnya `status == Selesai`.

Data widget yang tersembunyi tidak dikirim ke pembaca. Layout yang tersembunyi menyembunyikan semua isinya.

## Menulis Nilai di Dalam Teks

Ketik `@` pada [[Docs/Modul Interface/Canvas/Widget/Basic/Text|Widget Text]], lalu pilih Parameter. Nilainya ditulis di antara kurung kurawal, misalnya `Pesanan {pesanan.Nomor} untuk {pesanan.Pelanggan}`.

## Mengubah Parameter dari Widget

[[Docs/Modul Interface/Canvas/Widget/Basic/Button|Widget Button]] dan widget yang menampilkan Row dapat mengisi Parameter ketika diklik. Contohnya, mengklik sebuah pelanggan pada Widget Table mengubah grafik di sebelahnya. Lihat [[Docs/Tipe Data/Action]].

## Contoh

| Widget | Filter pada Query | Hasil |
| --- | --- | --- |
| Table item pesanan | Pesanan sama dengan Parameter `pesanan` | Hanya item dari pesanan tersebut |
| Chart riwayat pelanggan | Pelanggan sama dengan `pesanan.Pelanggan` | Hanya riwayat pelanggan dari pesanan tersebut |

## Perbedaan dengan Binding pada Form

| Tempat | Yang diikat | Tujuannya |
| --- | --- | --- |
| Canvas | Query, Visible, dan teks pada widget ke [[Docs/Modul Interface/Canvas/Parameter|Parameter]] | Menampilkan data sesuai nilai Parameter |
| [[Docs/Modul Interface/Form/Elemen/Binding|Form]] | Elemen ke [[Docs/Modul Data/Table/Apa itu Table|Table]] atau [[Docs/Tipe Data/Column]] | Menyimpan isian menjadi [[Docs/Tipe Data/Row]] |

## Lihat Juga

- [[Docs/Modul Interface/Canvas/Parameter|Parameter Canvas]]
- [[Docs/Query/Filter/Operator|Query Filter Operator]]
