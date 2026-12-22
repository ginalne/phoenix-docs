---
    status: draft
    title: "Mengotomasi Variable"
    description: Penjelasan cara menghubungkan Variable Data dengan Event agar perubahan Value memicu Flow
    pageDecoration:
      tree:
        priority: 5
---
# Mengotomasi Variable

Perubahan pada Variable Data di komponen [[Docs/Modul Data/Variable/Apa itu Variable|Variable]] dapat memicu [[Docs/Modul Logic/Flow/Apa itu Flow|Flow]] secara otomatis lewat [[Docs/Dasar/Apa itu Event|Event]]. Dengan begitu, perubahan pengaturan global, seperti batas nilai atau tautan layanan, dapat langsung ditindaklanjuti tanpa Anda memeriksanya secara manual.

## Event pada Variable

Variable dihubungkan ke [[Docs/Modul Logic/Flow/Flow Block/Event/Variable Event|Variable Event]] di Flow. Berbeda dengan komponen Data lain, Variable hanya memiliki dua peristiwa.

| Peristiwa | Terpicu ketika |
| --- | --- |
| [[^field|Update]] | [[^field|Value]] Variable Data berubah. Menyimpan tanpa perubahan [[^field|Value]] tidak memicu Event. |
| [[^field|Delete]] | Variable Data dihapus. |

Variable Data baru yang ditambahkan tidak memicu Event karena Variable tidak memiliki peristiwa [[^field|Create]].

## Menghubungkan Variable dengan Event

1. Buat [[Docs/Modul Logic/Flow/Flow Block/Event/Variable Event|Variable Event]] di [[Docs/Modul Logic/Flow/Apa itu Flow|Flow]] yang akan dipicu.
2. Buka halaman kerja [[Docs/Modul Data/Variable/Apa itu Variable|Variable]].
3. Klik [[^button/event|Event]] pada baris Variable Data yang diinginkan, atau klik kanan pada daftar Variable ➜ [[^field|Setup Event]].
4. Pilih Variable Event untuk peristiwa yang ingin Anda tangani, lalu simpan.

> **note** Hak akses Modify Event
> Menghubungkan Event dibatasi Function Access [[^field|Modify Event]] di Workspace. Selengkapnya lihat [[Docs/Modul Developer/Workspace/Function Access]].

## Hal yang Perlu Diperhatikan

> **note** Perubahan oleh Flow tidak memicu Flow kembali
> Perubahan Variable Data yang dilakukan oleh Flow, misalnya lewat [[Docs/Modul Logic/Flow/Flow Block/Data Variable/Variable Setter|Variable Setter Block]], tidak memicu Flow mana pun.

## Lihat Juga

- [[Docs/Dasar/Apa itu Event|Apa itu Event]]
- [[Docs/Dasar/Menghubungkan Event|Menghubungkan Event]]
- [[Docs/Modul Logic/Flow/Flow Block/Event/Variable Event|Variable Event]]

<!--
  * [TODO] Komponen Variable tidak terlihat oleh akun yang dipakai untuk verifikasi, sehingga dialog Event Variable belum diperiksa langsung. Mohon lengkapi screenshot dialog Event pada baris Variable (event-variable.png di folder Variable) dan pastikan nama field pada dialog.
-->
