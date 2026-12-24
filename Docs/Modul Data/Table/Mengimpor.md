---
    status: release
    title: "Mengimpor Table"
    description: Penjelasan cara membuat Table dari file Excel atau CSV lewat tombol Upload
    pageDecoration:
      tree:
        priority: 5
---
# Mengimpor Table

Anda dapat membuat [[Docs/Modul Data/Table/Apa itu Table|Table]] langsung dari file, sehingga [[Docs/Tipe Data/Column|Column]] dan [[Docs/Tipe Data/Row|Row]] tidak perlu dibuat satu per satu. Cara ini berguna bila data Anda sudah tersimpan di Excel.

## Format File yang Didukung

Tombol [[^button/upload|Upload]] menerima file dengan ekstensi `.xlsx`, `.xls`, dan `.csv`. Susunan isinya sama untuk semua format:

- **Baris pertama** berisi nama Column.
- **Baris berikutnya** berisi data, satu baris untuk satu [[Docs/Tipe Data/Row]].

Contoh isi file CSV:

```
Nama Barang,Jumlah,Tanggal Masuk
Buku Tulis,120,2026-12-01
Pensil,75,2026-12-03
```

Tipe data setiap Column dideteksi otomatis oleh Phoenix dari isinya.

> **note** File CSV ditolak
> Bila muncul pesan [[^field|ValidationException : An error occurred!]] saat mengunggah CSV, simpan file sebagai `.xlsx` lalu unggah kembali.

## Membuat Table dari File

![[Docs/Modul Data/Table/import-table.png|Dialog Create Table setelah file diunggah]]
1. Buka dialog [[^field|Create Table]] (lihat [[Docs/Modul Data/Table/Membuat Baru|Membuat Table Baru]]).
2. Klik [[^button/upload|Upload]] di pojok kanan atas dialog.
3. Pilih file Anda.
4. Periksa hasilnya pada dialog. [[^field|Name]] Table terisi otomatis dari nama file, dan bagian [[^field|Column]] terisi dari file: baris pertama menjadi [[^field|Name]] Column dan [[^field|Format]] ditentukan otomatis.
5. Ubah [[^field|Name]], [[^field|Format]], atau [[^field|Description]] bila perlu, lalu pilih satu Column sebagai [[^field|Alias]] dengan mengklik ikon bintang.
6. Klik [[^button|Create]].

>**success** Table berhasil dibuat
> Baris data pada file ikut dibuat menjadi [[Docs/Tipe Data/Row|Row]] pada Table.

>**warning** Periksa Format sebelum Create
> Format Column ditentukan otomatis dari isi file dan tidak selalu tepat. Pada contoh di atas, Column berisi angka terbaca sebagai [[^field|Date]], sehingga nilainya tampil sebagai tanggal. Ubah [[^field|Format]] Column yang keliru sebelum mengklik [[^button|Create]].

## Hal yang Perlu Diperhatikan

- Import dan Upload memicu Event [[^field|Create]] pada Row yang dibuat, bila Table sudah terhubung dengan [[Docs/Dasar/Apa itu Event|Event]].
- Aturan lain pada Table tetap berlaku, misalnya Table minimal memiliki satu Column dan satu Alias.

## Lihat Juga

- [[Docs/Modul Data/Table/Membuat Baru|Membuat Table Baru]]
- [[Docs/Modul Data/Table/Mengotomasi|Mengotomasi Table]]
