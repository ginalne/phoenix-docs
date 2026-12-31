---
    status: release
    title: "Hak Akses dalam Space"
    description: "Penjelasan hak akses dalam Space dengan Data"
    pageDecoration:
      tree:
        priority: -2
---
# Hak Akses Space

Space mengikuti pengaturan di [[Docs/Modul Developer/Workspace/Apa itu Workspace|Workspace]]:

| Hak Akses | Pengaruh pada Space |
| --- | --- |
| [[Docs/Modul Developer/Workspace/Component Access|Component Access]] | Mengatur apakah Space terlihat ([[^field|Visible]]), serta dapat diubah ([[^field|Update]]) atau dihapus ([[^field|Delete]]). |
| [[Docs/Modul Developer/Workspace/Data Access|Data Access]] | Satu pengaturan mewakili seluruh isi Space, untuk menambah ([[^field|Add]]), mengubah ([[^field|Update]]), dan menghapus ([[^field|Delete]]) Object dan Environment. |
| Data Access pada Table | Mengubah Row atau perangkat dari Space memerlukan [[^field|Update]] pada Space **dan** pada Table-nya. |

Untuk membuat Object, Anda juga perlu dapat melihat [[Docs/Modul Developer/Model/Apa itu Model|Model]] dan Table yang dipilih.

>**warning** Isi Table dapat terlihat lewat Space
> Siapa pun yang dapat membuka Space melihat benda, nama, dan nilai yang dipakai di dalamnya, walaupun Table-nya disembunyikan. Batasi [[^field|Visible]] pada Space bila isinya tidak untuk semua orang.
