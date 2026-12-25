---
    status: release
    title: "Query Filter Operand"
    description: Penjelasan nilai pembanding pada Filter dalam Query dan tipe data yang diterima setiap operator
    pageDecoration:
      tree:
        priority: 0
---
# Query Filter Operand

Operand adalah nilai pembanding pada bagian [[^field|Filter]] di [[Docs/Tipe Data/Query]]. Nilai [[Docs/Tipe Data/Column]] dibandingkan dengan Operand memakai [[Docs/Query/Filter/Operator|Operator]] yang dipilih.

## Tipe Data Operand

Isian Operand muncul setelah Anda memilih operator, dan bentuknya menyesuaikan operator tersebut.

| Operator | Tipe data Operand |
| --- | --- |
| `==`, `!=`, `>`, `<`, `>=`, `<=` | Sama dengan tipe data Column. |
| `%%`, `!%` | [[Docs/Tipe Data/String]], apa pun tipe data Column. |
| `[]` | Hanya [[Docs/Tipe Data/Array]], dengan isi bertipe data sama dengan Column. |
| `∅`, `!∅` | Tidak memerlukan Operand. Isian tidak ditampilkan. |

Contoh berikut memakai Column pada Table pesanan.

| Column | Tipe data Column | Isian Operand |
| --- | --- | --- |
| [[^field/column|Penerima]] | [[Docs/Tipe Data/String]] | Isian teks |
| [[^field/column|Status]] | [[Docs/Tipe Data/EnumData]] | Pilihan EnumData dari Enum pada Header Column |
| [[^field/column|Diambil]] | [[Docs/Tipe Data/DateTime]] | Pemilih tanggal dan waktu |

## Hal yang Perlu Diperhatikan

- Operand yang wajib tetapi dibiarkan kosong menampilkan pesan [[^field|Filter Value Must Be Filled]], dan perubahan Query belum disimpan.
- Untuk mencari [[Docs/Tipe Data/Row]] yang nilainya kosong, gunakan operator `∅` ([[^field|Is Empty]]), bukan `==` dengan Operand kosong.
- Pada [[Docs/Modul Interface/Canvas/Apa itu Canvas|Canvas]], Operand dapat diikat ke [[Docs/Modul Interface/Canvas/Parameter|Parameter]] lewat [[Docs/Modul Interface/Canvas/Binding|Binding]], sehingga nilainya mengikuti Parameter Canvas.

## Lihat Juga

- [[Docs/Query/Filter/Operator|Query Filter Operator]]
- [[Docs/Tipe Data/Query]]
- [[Docs/Modul Logic/Flow/Flow Block/Query/Condition/Add Table Filter|Add Table Filter Block]]
