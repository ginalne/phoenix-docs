---
    status: release
    title: "Mengubah Object"
    description: Penjelasan cara mengubah nilai satu benda dan pengaturan Object di Space
    pageDecoration: 
      tree: 
        priority: 1
---
# Mengubah Object

## Mengubah Satu Benda

1. Klik benda pada view 3D, atau namanya pada [[Docs/Modul Interface/Space/Antarmuka#Outliner|Outliner]]
2. Ubah nilainya pada [[Docs/Modul Interface/Space/Antarmuka#Panel Properti|Panel Properti]]

Perubahan langsung diterapkan. Nilai dari [[Docs/Tipe Data/Column]] tersimpan di [[Docs/Tipe Data/Row]], sedangkan nilai dari perangkat [[Docs/Modul Interface/Space/Object/Menghubungkan ke Perangkat#Mengendalikan Perangkat|dikirim ke perangkatnya]].

## Menggeser, Memutar, dan Mengubah Ukuran

1. Pilih benda
2. Klik [[^button/empty|Move]], [[^button/empty|Turn]], atau [[^button/empty|Size]] di kanan atas
3. Tarik alat yang tampil pada benda

Klik tombol yang sama sekali lagi, atau tekan Esc, untuk menyembunyikan alatnya. Tombol hanya tampil bila nilainya dapat diubah untuk benda tersebut. Lihat [[Docs/Modul Interface/Space/Object/Menambahkan#Menentukan Letak Setiap Benda|Menentukan Letak Setiap Benda]].

## Mengubah Semua Benda pada Object

1. Pilih salah satu bendanya, lalu klik [[^button/empty|Edit object]] pada panel. Anda juga dapat klik kanan Object pada Outliner ➜ [[^field|Edit object]]
2. Ubah [[^field|Name]], [[^field|Model]], Table, atau [[Docs/Modul Interface/Space/Object/Pengenalan#Pengisi Key|pengisi Key]]
3. Klik [[^button|Save]]

[[^field|Starts at]] dan Key bernilai tetap juga dapat diubah langsung pada bagian [[^field|All of]] di panel.

>**warning** Mengganti Table melepas pengisi dari Column
> Key yang diisi oleh Column atau perangkat dari Table sebelumnya perlu dipilih ulang. Nilai tetap tidak berubah.
