---
    status: release
    title: "Menggabungkan Table Row"
    description: Penjelasan cara menggabungkan beberapa Row pada halaman kerja Table lewat tombol Merge
    pageDecoration:
      tree:
        priority: 7
---
# Menggabungkan Table Row

Saat data dikumpulkan, sering ada [[Docs/Tipe Data/Row|Row]] ganda yang maksudnya sama, misalnya nomor pesanan yang tercatat dua kali. Fitur Merge pada [[Docs/Modul Data/Table/Apa itu Table|Table]] menggabungkan beberapa Row menjadi satu Row yang dijadikan acuan. Penjelasan tentang Row yang digabung ada di [[Docs/Modul Data/Table/Table Row/Menggabungkan|Menggabungkan Table Row]]. Halaman ini menjelaskan langkahnya di halaman kerja Table.

> **note** Hak akses Merge
> Tombol [[^button/merge|Merge]] dibatasi Function Access [[^field|Merge]] di Workspace. Selengkapnya lihat [[Docs/Modul Developer/Workspace/Function Access]].

## Melakukan Merge

1. Buka halaman kerja [[Docs/Modul Data/Table/Apa itu Table|Table]].
2. Klik [[^button/merge|Merge]] pada bilah navigasi. Mode Merge aktif: kolom [[^field|Merge]] berisi kotak centang muncul di awal setiap Row, dan bilah navigasi menampilkan [[^button/merge|Select Merge (0)]], [[^button/x|Cancel Merge]], dan [[^button/refresh|Refresh]].

![[Docs/Modul Data/Table/merge-table.png|Halaman kerja Table saat Mode Merge aktif]]

3. Centang Row yang ingin digabungkan. Angka pada [[^button/merge|Select Merge (*)]] menunjukkan jumlah Row yang dipilih.

![[Docs/Modul Data/Table/merge-select-table.png|Dua Row dipilih pada Mode Merge]]

4. Klik [[^button/merge|Select Merge (*)]]. Dialog Row Merge terbuka.

![[Docs/Modul Data/Table/merge-dialog-table.png|Dialog Row Merge]]

5. Periksa isi dialog:

| Bagian | Fungsi |
| --- | --- |
| [[^field|Select Table Row...]] dan [[^button/add|Add Row]] | Menambahkan Row lain yang ingin digabungkan. |
| Daftar Row yang digabung | Row yang akan digabungkan ke Row tujuan. Klik [[^button/x|Remove]] pada kolom [[^field|Action]] untuk mengeluarkan Row dari daftar. |
| [[^field|Merge Into]] | Row tujuan, yaitu Row yang dipertahankan. Isinya dapat diubah sebelum digabung. |

6. Klik [[^button|Merge]], atau [[^button|Cancel]] untuk membatalkan.

Anda dapat klik [[^button/x|Cancel Merge]] pada bilah navigasi untuk keluar dari Mode Merge tanpa menggabungkan.

>**success** Row berhasil digabungkan
> Row yang digabung dihapus dari Table, sedangkan Row pada [[^field|Merge Into]] tetap ada.

> **warning** Merge langsung dijalankan
> Setelah [[^button|Merge]] diklik, Row yang digabung langsung terhapus tanpa konfirmasi tambahan dan tidak dapat dikembalikan. Periksa isi [[^field|Merge Into]] sebelum melanjutkan.

## Lihat Juga

- [[Docs/Modul Data/Table/Table Row/Menggabungkan|Menggabungkan Table Row]]
- [[Docs/Modul Data/Table/Antarmuka|Antarmuka Table]]

<!--
  * [TODO] Dialog Row Merge pada aplikasi masih memuat label salinan dari Enum: "Add Enum Data" dan "Merge EnumData". Di dokumentasi ditulis sesuai fungsinya (menambah Row). Mohon konfirmasi apakah label akan diperbaiki.
  * [TODO] Konfirmasi dampak Merge pada komponen lain yang merujuk Row yang digabung (field berformat Row, Flow, Event Table Row Event delete) serta cara Row tujuan dipilih (pada percobaan, Row dengan ID terkecil menjadi Merge Into).
-->
