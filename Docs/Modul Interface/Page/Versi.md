---
    status: release
    title: "Versi Page"
    description: Penjelasan cara melihat dan mengembalikan versi Page sebelumnya
    pageDecoration:
      tree:
        priority: 2
---
# Versi Page

Setiap kali Anda klik [[^button/save|Save]], Phoenix menyimpan isi Page sebagai versi baru. Anda dapat membuka versi lama, melihat siapa yang menyimpannya, dan mengembalikannya.

![[Docs/Modul Interface/Page/versions-page.png|Daftar versi di sisi kanan Page]]

## Mengembalikan Versi

1. Klik [[^button/history|Versions]] pada bilah navigasi
2. Pilih versi pada daftar. Isinya tampil di sisi kiri
3. Klik [[^button/empty|Restore this version]]

Isi yang dikembalikan disimpan sebagai versi baru, sehingga versi yang ada sekarang tidak hilang.

>**note** Simpan perubahan terlebih dahulu
> [[^button/empty|Restore this version]] tidak aktif selama ada perubahan yang belum disimpan. Klik [[^button/save|Save]] atau [[^button/empty|Discard changes]] lebih dulu.

## Catatan

- Daftar menampilkan paling banyak 200 versi terakhir.
- Versi yang ditulis lewat AI agent ditandai [[^field|with an AI agent]] di samping nama anggota.
- [[Docs/Modul Interface/Page/Nilai Langsung|Nilai langsung]] pada versi lama tetap menampilkan data hari ini, bukan data saat versi itu disimpan.
- Mengubah [[^field|Name]] atau [[^field|Description]] tidak membuat versi baru.
