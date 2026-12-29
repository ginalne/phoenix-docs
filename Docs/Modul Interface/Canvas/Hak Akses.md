---
    status: release
    title: "Hak Akses dalam Canvas"
    description: "Penjelasan hak akses dalam Canvas dengan Elemen"
    pageDecoration:
      tree:
        priority: -2
---
# Hak Akses Canvas

Canvas mengikuti Component Access, Data Access, dan Function Access di [[Docs/Modul Developer/Workspace/Apa itu Workspace|Workspace]] seperti komponen lain.

| Akses                                                                                                  | Pengaruh pada Canvas                                                                                                                              |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| [[Docs/Modul Developer/Workspace/Apa itu Workspace#Component Access|Component Access]]                        | Mengatur apakah Canvas terlihat, dapat ditambahkan, diubah atributnya (Name dan Description), dan dihapus.                                        |
| [[Docs/Modul Developer/Workspace/Data Access|Data Access]] Add                                        | Menambahkan widget ke dalam Canvas.                                                                                                               |
| [[Docs/Modul Developer/Workspace/Data Access|Data Access]] Update                                     | Mengubah Query, atribut, styling, dan aksi klik widget, serta mengelola [[Docs/Modul Interface/Canvas/Parameter|Parameter]].                                                                                                     |
| [[Docs/Modul Developer/Workspace/Data Access|Data Access]] Delete                                     | Menghapus widget dari Canvas.                                                                                                                     |
| [[Docs/Modul Developer/Workspace/Apa itu Workspace#Function Access|Function Access]] View Publish     | Hanya melihat konfigurasi publikasi, misalnya menyalin tautan.                                                                                    |
| [[Docs/Modul Developer/Workspace/Apa itu Workspace#Function Access|Function Access]] Publish          | Memperbarui konfigurasi publikasi, yaitu mengubah Status, izin [[Docs/Modul Interface/Canvas/Mempublikasi#Parameter pada Tautan Publik|Parameter]], dan izin Button.                                                                                         |

Data Access pada Canvas mengatur setiap perubahan widget dan atributnya di dalam Canvas. Jika salah satu dari Add, Update, atau Delete bernilai [[^value/boolean/allow]], toggle [[^field|mode]] dapat dipindahkan ke Edit Mode. Jika ketiganya [[^value/boolean/disallow]], Canvas hanya dapat dilihat.

## Hak Akses dan Parameter

- Mengganti nilai Parameter tidak memerlukan Data Access. Siapa pun yang dapat membuka Canvas dapat memakai bilah Parameter.
- Parameter dan [[Docs/Modul Interface/Canvas/Binding#Menampilkan Widget dengan Syarat|Visible]] mengatur tampilan, bukan hak akses. Batasi data yang rahasia lewat hak akses Table.
- Siapa pun yang dapat membuka Canvas dapat memulai Flow lewat [[Docs/Modul Interface/Canvas/Widget/Basic/Button|Widget Button]]. Pada tautan publik, Flow harus diizinkan lebih dulu.
