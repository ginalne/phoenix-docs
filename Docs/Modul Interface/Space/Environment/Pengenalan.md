---
    status: release
    title: "Space Environment"
    description: Environment menampilkan benda statis, misalnya bangunan dan perabot, sebagai latar di Space
    pageDecoration:
      tree:
        priority: 4
---
# Space Environment

Environment adalah benda 3D statis tanpa logika. Anda cukup mengunggah file 3D untuk menjadikannya latar di dalam ruang, misalnya bangunan, lantai, atau perabot. Untuk benda yang berubah mengikuti data, gunakan [[Docs/Modul Interface/Space/Object/Pengenalan|Object]].

## Atribut

| Atribut | Tipe Data | Penjelasan |
| --- | --- | --- |
| [[^field|Name]] | [[Docs/Tipe Data/String]] | Nama Environment. |
| [[^field|Description]] | [[Docs/Tipe Data/String]] | Keterangan Environment. |
| [[^field|Origin]] | [[Docs/Format Data/Complex/3D Vector|3D Vector]] | Letak Environment di ruang 3D. |
| [[^field|Scale]] | [[Docs/Format Data/Complex/3D Vector|3D Vector]] | Ukuran Environment pada sumbu x, y, dan z. |
| [[^field|Rotation]] | [[Docs/Format Data/Complex/3D Vector|3D Vector]] | Arah Environment dalam derajat. |
| [[^field|Select Model]] | - | File dari Environment lain yang sudah pernah diunggah. |
| [[^field|Upload New Model]] | File `.glb` | File 3D baru, paling besar 30 MB. |

## Mengelola Environment

1. [[Docs/Modul Interface/Space/Environment/Menambahkan]]
2. [[Docs/Modul Interface/Space/Environment/Mengubah]]
3. [[Docs/Modul Interface/Space/Environment/Menghapus]]
