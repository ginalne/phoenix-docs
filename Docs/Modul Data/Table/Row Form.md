---
    status: release
    title: "Row Form"
    description: Penjelasan Row Form, yaitu dialog untuk melihat, menambah, dan mengubah satu Row dalam bentuk form
    pageDecoration:
      tree:
        priority: 4
---
# Row Form

Row Form adalah dialog yang menampilkan satu [[Docs/Tipe Data/Row]] dari [[Docs/Modul Data/Table/Apa itu Table|Table]] dalam bentuk form. Setiap [[Docs/Tipe Data/Column]] tampil sebagai satu isian, sehingga Anda dapat membaca dan mengubah seluruh isi Row tanpa membuka halaman kerja Table.

![[Docs/Modul Data/Table/row-form-table.png|Row Form untuk satu Row pada Table pesanan]]

## Isi Row Form

| Bagian | Fungsi |
| --- | --- |
| Judul | [[^field|Name]] dan [[^field|Description]] dari Table sumber. |
| Isian | Satu isian untuk setiap Column. Bentuknya mengikuti tipe data Column, misalnya daftar pilihan untuk [[Docs/Tipe Data/EnumData]] dan pemilih tanggal untuk [[Docs/Tipe Data/DateTime]]. Isian yang belum memiliki nilai menampilkan [[^field|Empty]]. |
| [[^button/empty|Cancel]] | Menutup Row Form tanpa menyimpan. |
| [[^button|Update]] | Menyimpan isi Row Form. |

## Membuka Row Form

Row Form dibuka dari komponen Interface yang menampilkan Row.

| Komponen | Melihat atau mengubah Row | Menambah Row |
| --- | --- | --- |
| [[Docs/Modul Interface/Kanban/Antarmuka|Kanban]] | Klik kartu, atau klik kanan kartu ➜ [[^field|Detail]] | Klik [[^button/add|Add Row]] pada kolom, atau klik kanan ➜ [[^field/add|Add Row]] |
| [[Docs/Modul Interface/Gallery/Antarmuka|Gallery]] | Klik kartu, atau klik kanan kartu ➜ [[^field|Detail]] | Klik kanan kartu ➜ [[^field/add|Add Row]] |
| [[Docs/Modul Interface/Timeline/Timeline Data/Mengelola Row|Timeline]] | Klik kanan Row ➜ [[^field|Edit]] | Klik kanan Row ➜ [[^field/add|Add Row]] |
| [[Docs/Modul Interface/Canvas/Apa itu Canvas|Canvas]] | Klik Row atau [[Docs/Modul Interface/Canvas/Widget/Basic/Button|Button]] yang aksinya [[^field|Open the Row Form]]. Lihat [[Docs/Tipe Data/Action]] | - |

## Mengubah Row

1. Buka Row Form dari salah satu komponen di atas.
2. Ubah isian yang diperlukan.
3. Klik [[^button|Update]].

Anda dapat klik [[^button/empty|Cancel]] untuk membatalkan perubahan Row.

## Menambahkan Row

1. Pilih [[^field/add|Add Row]] pada komponen. Row Form terbuka dengan isian kosong.
2. Lengkapi isian. Pada Kanban, Column yang menjadi kolom Kanban sudah terisi sesuai kolom tempat Anda menambahkan Row.
3. Klik [[^button|Update]]. Tombol yang sama dipakai untuk Row baru maupun Row yang sudah ada.

> **note** Perubahan berlaku pada Table sumber
> Row Form mengubah [[Docs/Tipe Data/Row]] pada Table sumber, bukan salinannya. Komponen lain yang memakai Table yang sama menampilkan nilai terbaru.

> **note** Hak akses
> Menambah dan mengubah Row mengikuti [[Docs/Modul Developer/Workspace/Data Access|Data Access]] Table di Workspace.

> **note** Column yang mengikuti perangkat
> Column yang [[Docs/Modul Data/Table/Menghubungkan Column ke Perangkat|mengikuti perangkat]] hanya dapat dibaca di Row Form. Ubah perangkatnya dari halaman kerja Table.

## Lihat Juga

- [[Docs/Modul Data/Table/Table Row/Mengubah|Mengubah Table Row]]
- [[Docs/Modul Data/Table/Table Row/Menambahkan|Menambahkan Table Row]]
- [[Docs/Modul Interface/Kanban/Antarmuka|Antarmuka Kanban]]
