---
    status: release
    title: "Mengubah Model"
    description: Penjelasan cara mengubah nama, file 3D, Key, dan Behavior pada komponen Model
    pageDecoration:
      tree:
        priority: 6
---
# Mengubah Model

>**warning** Perubahan berlaku di semua Space
> Periksa [[^field|Used in]] pada halaman kerja untuk melihat Object dan Space mana saja yang memakai Model ini.

## Mengubah Nama

1. Buka halaman kerja Model
2. Klik [[^button/edit|Edit]]
3. Ubah [[^field|Name]] atau [[^field|Description]]
4. Klik [[^button|Update]]

## Mengubah Key dan Behavior

1. Ubah Key, Behavior, [[^field|Size ×]], atau [[^field|Turn]] di sisi kanan halaman kerja
2. Lihat hasilnya pada pratinjau
3. Klik [[^button/empty|Save]], atau [[^button/empty|Undo changes]] untuk kembali ke yang tersimpan

Selama tulisan [[^field|Not saved yet]] masih tampil, Space belum memakai perubahan Anda.

| Perubahan pada Key | Akibatnya di Space |
| --- | --- |
| Nama | Tidak ada. Pengisi Key tetap terhubung. |
| Rentang, satuan, atau nilai bawaan | Langsung berlaku. |
| Jenis nilai | Pengisi Key dilepas, karena tidak cocok lagi. Pilih ulang lewat [[Docs/Modul Interface/Space/Object/Mengubah|Edit object]]. |

## Mengganti File 3D

1. Pada bagian [[^field|3D file]], klik [[^button/empty|Replace file]]
2. Pilih file `.glb` yang baru

File baru langsung berlaku dan file lama dihapus. Key tetap ada. Behavior mencari bagian dengan nama yang sama. Bila bagian itu tidak ditemukan, tertulis [[^field|(not in the file)]] dan Anda perlu memilih bagian lain.
