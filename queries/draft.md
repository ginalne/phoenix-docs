---
    status: draft
    pageDecoration:
      icon: check
      tree:
        priority: 0
---
# List of Queries

>**warning** Berikut adalah daftar halaman yang masih draft
>${query[[
  from p = index.contentPages()
  where string.startsWith(p.name, "Docs/") and p.status == "draft"
  order by p.name
  select "- " .. p.name .. "         [[" .. p.name .. "]]"
]]}

>**note** Dari mana daftar ini diambil?
>Daftar dibaca dari atribut `status: draft` pada [[frontmatter guidance#status|frontmatter]], jadi halaman otomatis hilang dari daftar setelah statusnya diubah menjadi `release`. Alasan sebuah halaman masih draft dapat dilihat di [[queries/todo]] atau [[Improvement/06 - Kesenjangan dan Perbaikan]].

