---
    status: release
    title: "Menulis Isi Page"
    description: Penjelasan cara menulis isi Page dengan Markdown, menautkan komponen, dan menyimpannya
    pageDecoration:
      tree:
        priority: 3
---
# Menulis Isi Page

1. Buka halaman kerja Page
2. Pindahkan toggle [[^field|mode]] ke [[^value/radio|Edit]], atau klik [[^button/empty|Start writing]] bila Page masih kosong
3. Tulis di sisi kiri. Hasilnya langsung tampil di sisi kanan
4. Klik [[^button/save|Save]]

>**warning** Isi Page tidak tersimpan otomatis
> Selama [[^button/save|Save]] masih aktif, perubahan Anda belum tersimpan. Untuk membuangnya, pindahkan toggle [[^field|mode]] ke [[^value/radio|View]], lalu klik [[^button/empty|Discard changes]].

## Mengatur Teks

Page memakai Markdown, yaitu tanda sederhana di dalam teks.

| Yang ditulis | Hasil |
| --- | --- |
| `# Judul` | Judul besar. Tambahkan tanda `#` untuk judul yang lebih kecil, misalnya `## Bagian`. |
| `**tebal**` | Huruf **tebal**. |
| `*miring*` | Huruf *miring*. |
| `- butir` | Daftar dengan titik. |
| `1. langkah` | Daftar bernomor. |
| `> catatan` | Kutipan atau catatan. |
| `[teks](https://contoh.com)` | Tautan ke alamat di luar Phoenix. |

Beri satu baris kosong di antara dua paragraf.

## Menautkan Komponen

Tulis jenis komponen dan nomornya di dalam dua kurung siku:

```
Buka [[table:12]], lalu periksa [[table:12|pesanan hari ini]].
```

- `[[table:12]]` menampilkan nama komponen dan ikut berubah bila namanya diubah.
- `[[table:12|pesanan hari ini]]` menampilkan teks pilihan Anda.

Jenis dan nomor komponen ada di bilah alamat *browser* saat Anda membuka komponennya, misalnya alamat yang berakhir dengan `/table/12`.

Komponen yang tidak dapat dibuka pembaca di Workspace-nya tampil sebagai [[^field|something you can not open here]].

## Menampilkan Angka dari Table

Pakai [[^button/empty|Insert live value]] agar angka selalu mengikuti data terbaru. Langkahnya ada di [[Docs/Modul Interface/Page/Nilai Langsung|Nilai Langsung]].

## Ketika Dua Orang Mengubah Page

Bila orang lain menyimpan Page saat Anda masih menulis, Phoenix menolak penyimpanan Anda agar tulisannya tidak tertimpa. Salin tulisan Anda, buang perubahannya dengan [[^button/empty|Discard changes]], lalu klik [[^button/refresh|Refresh]]. Setelah isi terbaru tampil, masukkan kembali bagian yang Anda ubah.
