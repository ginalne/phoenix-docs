---
    status: release
    title: "Menambahkan Object"
    description: Penjelasan cara menempatkan Model di Space sebagai satu benda atau satu benda untuk setiap Row
    pageDecoration: 
      tree: 
        priority: 3
---
# Menambahkan Object

Siapkan [[Docs/Modul Developer/Model/Membuat Baru|Model]] terlebih dahulu.

1. Buka halaman kerja Space
2. Klik [[^button/empty|Add object]] pada [[Docs/Modul Interface/Space/Antarmuka#Outliner|Outliner]]
3. Isi [[^field|Name]] dan pilih [[^field|Model]]
4. Pilih Table pada [[^field|One for every row of]]. Kosongkan bila Anda hanya memerlukan satu benda
5. Bila tidak semua Row perlu tampil, atur [[^field|Only some rows]]
6. Pada [[^field|What fills it]], periksa pengisi setiap Key (lihat [[Docs/Modul Interface/Space/Object/Pengenalan#Pengisi Key|Pengisi Key]])
7. Klik [[^button|Add]]

![[Docs/Modul Interface/Space/Object/add-object.png|Menambahkan satu lampu untuk setiap ruangan. Baris yang bertitik dipilih oleh Phoenix]]

>**success** Object berhasil ditambahkan
> Setiap Row tampil sebagai satu benda. Klik [[^button/empty|See all]] bila bendanya berada di luar pandangan.

## Menentukan Letak Setiap Benda

Agar setiap benda berada di tempatnya, simpan letaknya di Table.

1. Tambahkan [[Docs/Tipe Data/Column]] dengan format [[Docs/Format Data/Complex/3D Vector|3D Vector]] pada Table, misalnya bernama Posisi
2. Pilih Column itu pada [[^field|Position]] saat menambahkan atau mengubah Object
3. Pilih sebuah benda, klik [[^button/empty|Move]], lalu tarik panahnya

Letak yang baru tersimpan di Row tersebut. Anda juga dapat mengetik angkanya pada [[Docs/Modul Interface/Space/Antarmuka#Panel Properti|Panel Properti]].

Selama benda belum memiliki letak, tombol [[^button/empty|Move]] tetap tampil bila Column-nya sudah dipilih. Tanpa Column, benda berjajar otomatis dan tidak dapat digeser satu per satu.
