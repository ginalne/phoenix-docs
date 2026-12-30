---
    status: release
    title: "Hak Akses dalam Page"
    description: Penjelasan hak akses komponen Page dan yang dilihat pembacanya
    pageDecoration:
      tree:
        priority: -2
---
# Hak Akses Page

Page hanya memakai [[Docs/Modul Developer/Workspace/Component Access|Component Access]] di [[Docs/Modul Developer/Workspace/Apa itu Workspace|Workspace]].

| Component Access | Pengaruh pada Page |
| --- | --- |
| [[^field|Visible]] | Page tampil dan dapat dibaca, termasuk versinya. |
| [[^field|Add]] | Membuat Page baru di dalam folder. |
| [[^field|Update]] | Menulis isi, mengembalikan versi, serta mengubah Name dan Description. |
| [[^field|Delete]] | Menghapus Page. |

## Nilai dan Tautan di Dalam Page

Membuka Page tidak memberi akses ke data di dalamnya. [[Docs/Modul Interface/Page/Nilai Langsung|Nilai langsung]] dan tautan hanya tampil bila komponen sumbernya [[^field|Visible]] di Workspace pembaca.

## Membagikan ke Luar Pro

Page tidak memiliki [[^button/publish|Publish]]. [[Docs/Modul Developer/Workspace/Membagikan Workspace|Bagikan Workspace]] yang memuat Page beserta Table sumbernya agar nilai di dalamnya ikut tampil. Tamu tidak melihat nilai dari [[Docs/Modul Data/Table/Column Sensitive|Column Sensitive]].
