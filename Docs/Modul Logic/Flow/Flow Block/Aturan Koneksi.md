---
    status: release
    title: "Aturan Koneksi"
    description: Aturan jumlah koneksi dan kecocokan tipe data antara Output, Input, dan Trigger pada Flow Block.
    pageDecoration:
      tree:
        priority: 5
---
# Aturan Koneksi

Koneksi menghubungkan [[Docs/Modul Logic/Flow/Flow Block/Antarmuka#Output|Output]] sebuah block ke [[Docs/Modul Logic/Flow/Flow Block/Antarmuka#Input|Input]] atau [[Docs/Modul Logic/Flow/Flow Block/Antarmuka#Trigger|Trigger]] block lain. Jumlah koneksi yang diizinkan berbeda untuk setiap bagian:

| Bagian | Jumlah koneksi |
| --- | --- |
| [[Docs/Modul Logic/Flow/Flow Block/Antarmuka#Output|Output]] | Hanya terhubung dengan satu Input atau Trigger block lain |
| [[Docs/Modul Logic/Flow/Flow Block/Antarmuka#Input|Input]] | Dapat menerima koneksi sebanyak mungkin |
| [[Docs/Modul Logic/Flow/Flow Block/Antarmuka#Trigger|Trigger]] | Dapat menerima koneksi sebanyak mungkin |

Setiap koneksi harus memiliki tipe data yang cocok antara Output dan Input. Output dapat menghasilkan beberapa kemungkinan tipe data, dan Input yang lebih ketat tetap dapat menerimanya. Namun, jika data yang mengalir ternyata tidak cocok, error akan muncul di [[Docs/Modul Logic/Flow/Flow Activity|Flow Activity]].

Langkah menghubungkan dan memutus koneksi ada di [[Docs/Modul Logic/Flow/Flow Block/Menghubungkan Koneksi]] dan [[Docs/Modul Logic/Flow/Flow Block/Menghapus Koneksi]].