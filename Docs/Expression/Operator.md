---
    status: release
    title: "Expression Operator"
    description: Nilai, operator, dan fungsi yang dapat dipakai dalam Expression
    pageDecoration:
      tree:
        priority: 0
---
# Expression Operator

[[Docs/Tipe Data/Expression]] ditulis seperti rumus di Excel, yaitu gabungan nilai, operator, dan fungsi. Bedanya, Expression tidak mengenal sel seperti `A1` atau `B2:B10`. Nilainya diambil dari [[Docs/Tipe Data/Column]] pada [[Docs/Modul Data/Table/Apa itu Table|Table]], dari [[Docs/Modul Interface/Form/Elemen/Binding#Alias|Alias]] pada [[Docs/Modul Interface/Form/Apa itu Form|Form]], atau dari [[Docs/Modul Interface/Canvas/Parameter|Parameter]] pada [[Docs/Modul Interface/Canvas/Apa itu Canvas|Canvas]].

Rumus yang sama menghasilkan nilai yang sama di layar dan di server.

## Nilai

| Nilai | Contoh | Keterangan |
| --- | --- | --- |
| [[Docs/Tipe Data/Number]] | `10`, `2.5`, `-3` | Gunakan titik untuk desimal. |
| Teks | `"Selesai"` | Diapit tanda kutip dua. |
| [[Docs/Tipe Data/Boolean]] | `TRUE`, `FALSE` | |
| [[Docs/Tipe Data/Date]] | `DATE(2026, 12, 24)`, `TODAY()` | |
| [[Docs/Tipe Data/EnumData]] | `Status == Selesai` | Pilih dari daftar yang muncul setelah operator. Tetap benar walaupun namanya diganti. |
| Column, Alias, atau Parameter | `Harga` | Ketik namanya, atau ketik `@` lalu pilih dari daftar. |
| Column milik Row yang dirujuk | `Pelanggan.Kota` | Untuk nilai bertipe [[Docs/Tipe Data/Row]]. Paling dalam tiga tingkat. |

Column, Alias, dan Parameter yang dipilih tampil sebagai label berwarna. Rumusnya tetap benar walaupun namanya diganti, termasuk nama yang memakai spasi.

## Operator

Operator di baris atas dihitung lebih dulu. Gunakan tanda kurung untuk mengubah urutannya, misalnya `(10 + 5) * 2`.

| Simbol | Fungsi | Contoh | Hasil |
| --- | --- | --- | --- |
| `-` | Negatif | `-5` | [[^value/number|-5]] |
| `*` | Perkalian | `10 * 5` | [[^value/number|50]] |
| `/` | Pembagian | `10 / 5` | [[^value/number|2]] |
| `%` | Sisa pembagian | `10 % 3` | [[^value/number|1]] |
| `+` | Penjumlahan | `10 + 5` | [[^value/number|15]] |
| `-` | Pengurangan | `10 - 5` | [[^value/number|5]] |
| `==` atau `=` | Sama dengan | `2 == 2` | [[^value/boolean/true]] |
| `!=` atau `<>` | Tidak sama dengan | `2 != 2` | [[^value/boolean/false]] |
| `>`, `<`, `>=`, `<=` | Lebih besar, lebih kecil | `5 > 3` | [[^value/boolean/true]] |
| `empty` | Tidak memiliki nilai | `Email empty` | [[^value/boolean/true]] bila kosong |
| `not empty` | Memiliki nilai | `Email not empty` | [[^value/boolean/true]] bila terisi |
| `NOT` | Kebalikan | `NOT (1 > 2)` | [[^value/boolean/true]] |
| `AND` | Keduanya benar | `1 < 2 AND 2 < 3` | [[^value/boolean/true]] |
| `OR` | Salah satu benar | `1 > 2 OR 2 < 3` | [[^value/boolean/true]] |

`NOT`, `AND`, dan `OR` juga dapat ditulis sebagai `!`, `&&`, dan `||`.

> **note** Perbedaan dengan Excel
> Di Expression, `%` menghasilkan sisa pembagian, bukan persen. Untuk menghitung 10 persen, tulis `Harga * 0.1`. Perbandingan teks juga membedakan huruf besar dan kecil. Agar tidak dibedakan, tulis `LOWER(Kota) == "cilegon"`.

## Fungsi

Nama fungsi sama dengan Excel. Setelah Anda memilih fungsi, petunjuk isiannya tampil di bawah kolom.

### Logika

| Fungsi | Kegunaan | Contoh |
| --- | --- | --- |
| `IF` | Memilih nilai berdasarkan satu kondisi. | `IF(Total > 100, "Besar", "Kecil")` |
| `IFS` | Memeriksa beberapa kondisi berurutan. | `IFS(Nilai >= 80, "A", Nilai >= 60, "B")` |
| `SWITCH` | Mencocokkan satu nilai dengan beberapa pilihan. | `SWITCH(Kode, 1, "Satu", 2, "Dua", "Lainnya")` |
| `IFERROR` | Memakai nilai pengganti bila perhitungannya error. | `IFERROR(Total / Jumlah, 0)` |
| `AND`, `OR`, `XOR`, `NOT` | Menggabungkan atau membalik kondisi. | `AND(Lunas, Total > 0)` |

### Angka

| Fungsi | Kegunaan | Contoh | Hasil |
| --- | --- | --- | --- |
| `SUM` | Menjumlahkan semua nilai. | `SUM(10, 5, 3)` | [[^value/number|18]] |
| `AVG` atau `AVERAGE` | Menghitung rata-rata. | `AVG(10, 5, 3)` | [[^value/number|6]] |
| `MIN`, `MAX` | Nilai terkecil dan terbesar. | `MAX(10, 5, 3)` | [[^value/number|10]] |
| `COUNT` | Banyaknya nilai yang terisi. | `COUNT(10, 5)` | [[^value/number|2]] |
| `MEDIAN`, `PRODUCT` | Nilai tengah dan hasil kali. | `MEDIAN(1, 5, 9)` | [[^value/number|5]] |
| `ROUND`, `ROUNDUP`, `ROUNDDOWN` | Membulatkan sampai sekian angka desimal. | `ROUND(2.345, 1)` | [[^value/number|2.3]] |
| `CEILING`, `FLOOR` | Membulatkan ke kelipatan di atas atau di bawahnya. | `CEILING(12, 5)` | [[^value/number|15]] |
| `INT`, `ABS`, `SIGN` | Bilangan bulat, nilai mutlak, dan tanda angka. | `ABS(-5)` | [[^value/number|5]] |
| `POW` atau `POWER` | Memangkatkan nilai pertama dengan nilai kedua. | `POW(2, 3)` | [[^value/number|8]] |
| `SQRT`, `MOD` | Akar kuadrat dan sisa pembagian. | `MOD(10, 3)` | [[^value/number|1]] |

`POW` menerima nilai ketiga yang bersifat opsional sebagai pembagi. Hasilnya menjadi sisa pembagian, misalnya `POW(2, 3, 5)` menghasilkan [[^value/number|3]].

### Tanggal

| Fungsi | Kegunaan | Contoh |
| --- | --- | --- |
| `TODAY`, `NOW` | Tanggal hari ini, dan waktu saat ini. | `TODAY()` |
| `DATE` | Menyusun tanggal dari tahun, bulan, dan hari. | `DATE(2026, 12, 24)` |
| `YEAR`, `MONTH`, `DAY`, `HOUR`, `MINUTE` | Mengambil satu bagian dari tanggal atau waktu. | `YEAR(Tanggal)` |
| `WEEKDAY` | Urutan hari dalam minggu. Isi `2` agar dimulai dari Senin. | `WEEKDAY(Tanggal, 2)` |
| `DAYS`, `NETWORKDAYS` | Jumlah hari, dan jumlah hari kerja Senin sampai Jumat. | `DAYS(Selesai, Mulai)` |
| `EDATE`, `EOMONTH` | Tanggal beberapa bulan kemudian, dan akhir bulannya. | `EDATE(Tanggal, 1)` |

Tanggal juga dapat dihitung langsung. `Tanggal + 7` menghasilkan tanggal tujuh hari kemudian, dan `Selesai - Mulai` menghasilkan jumlah hari.

### Teks

| Fungsi | Kegunaan | Contoh |
| --- | --- | --- |
| `CONCAT` | Menggabungkan teks. | `CONCAT(Nama, " - ", Kota)` |
| `CONTAINS` | Memeriksa apakah teks memuat teks lain. | `CONTAINS(Nama, "Budi")` |
| `LEN` | Panjang teks. | `LEN(Nama)` |
| `UPPER`, `LOWER`, `PROPER`, `TRIM` | Mengubah huruf, dan membuang spasi berlebih. | `UPPER(Kode)` |
| `LEFT`, `RIGHT`, `MID` | Mengambil sebagian teks. | `LEFT(Kode, 3)` |
| `SUBSTITUTE` | Mengganti bagian teks. | `SUBSTITUTE(Kode, "-", "")` |
| `TEXT` | Mengubah angka atau tanggal menjadi teks dengan format tertentu. | `TEXT(Tanggal, "dd/mm/yyyy")` |
| `VALUE` | Mengubah teks menjadi angka. | `VALUE("12")` |

## Menulis Expression

| Bagian | Fungsi |
| --- | --- |
| Daftar pilihan | Muncul saat Anda mengetik atau menekan `@`, berisi nilai yang tersedia dan fungsi. |
| Petunjuk | Menampilkan urutan isian fungsi yang sedang ditulis. |
| Baris hijau | Menampilkan tipe data hasil. Bila datanya tersedia, tampil juga [[^field|Result now]] berisi hasil saat ini. |
| Baris merah | Menampilkan kesalahan. |

## Nilai Kosong

[[^value/number|0]] dan [[^value/boolean/false]] bukan nilai kosong.

| Perhitungan | Hasil bila ada nilai kosong |
| --- | --- |
| `+`, `-`, `*`, `/`, `%` | Kosong. |
| `SUM`, `AVG`, `MIN`, `MAX`, `COUNT` | Nilai kosong dilewati. |
| `>`, `<`, `>=`, `<=` | [[^value/boolean/false]] |
| `==`, `!=` | Kosong hanya sama dengan kosong. |
| Kondisi | Dianggap [[^value/boolean/false]]. |

## Hal yang Perlu Diperhatikan

- Pembagian dengan nol dan tipe data yang tidak cocok menghasilkan error. Gunakan `IFERROR` bila hal itu wajar terjadi.
- Fungsi Excel yang bekerja pada sel atau rentang sel, seperti `VLOOKUP` dan `SUMIF`, tidak tersedia. Untuk mengambil data dari Table lain, tulis Column milik Row yang dirujuk, misalnya `Pelanggan.Kota`. Untuk meringkas banyak Row, gunakan [[^field|Aggregate]] pada [[Docs/Tipe Data/Query]].
- Pada [[Docs/Modul Logic/Flow/Flow Block/Operator/Boolean/If|If Operator Block]], operator dipilih pada block, bukan ditulis sebagai rumus. Contohnya ada di halaman block tersebut.

## Lihat Juga

- [[Docs/Tipe Data/Expression]]
- [[Docs/Modul Interface/Form/Elemen/State|State pada Elemen Form]]
- [[Docs/Modul Interface/Canvas/Binding|Binding dalam Canvas]]
- [[Docs/Modul Logic/Flow/Flow Block/Operator/Boolean/If|If Operator Block]]
