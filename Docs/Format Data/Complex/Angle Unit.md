---
    status: release
    title: "Format Data : Angle Unit"
    description: Format Complex untuk rotasi pada sumbu x, y, dan z
    pageDecoration:
      tree:
        priority: 0
    tags:
      format
      data
---
# Format Data : Angle Unit

Angle Unit adalah [[Docs/Format Data/Pengenalan|Format Data]] dalam tipe data [[Docs/Tipe Data/Complex]] untuk menyimpan data rotasi *euler* pada sumbu x, y, dan z.

## Pengisian

| Isian | Penjelasan |
| --- | --- |
| x, y, z | Sudut rotasi pada setiap sumbu. |
| Satuan | [[^field|deg]] untuk derajat, atau [[^field|rad]] untuk radian. |

Format ini dipakai juga pada [[^field|Rotation]] di [[Docs/Modul Interface/Canvas/Widget/Interface/Space|Widget Space]].
