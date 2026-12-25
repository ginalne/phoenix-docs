---
    title: "Improvement 06: Kesenjangan dan Perbaikan"
    description: Daftar bug dan fitur yang sudah didokumentasikan tetapi belum ada di Phoenix v0.15
    pageDecoration:
      tree:
        priority: 6
    tags:
      - improvement
---
# 06. Kesenjangan dan Perbaikan

>**note** Cakupan pemeriksaan
> Diperiksa pada Phoenix v0.15, project Testing, 24 Desember 2026. Yang diperiksa: Query, Expression, Table, Variable, Form, Canvas, daftar Flow Block, dan impor. Kanban, Gallery, Timeline, Space, Tree, Group, dan Workspace belum dibandingkan secara menyeluruh, sehingga daftar ini belum tentu lengkap.

Kolom **Bukti** membedakan dua hal: *dicoba* berarti terlihat langsung di aplikasi, *kode* berarti disimpulkan dari kode frontend dan perlu dipastikan di kode sumber.

## Perbaikan Bug

### FIX-1: Filter dengan operator In tidak tersimpan

| | |
| --- | --- |
| **Langkah** | Buka Query di Table View ➜ + Filter ➜ pilih Column String ➜ In ➜ Add ➜ Data Type String ➜ isi satu nilai ➜ tutup. |
| **Yang terjadi** | Isian tetap `NULL`, pesan "Filter Value Must Not Empty Array" tetap tampil, dan tidak ada permintaan simpan. |
| **Seharusnya** | Query tersimpan dan hanya menampilkan Row yang nilainya ada di dalam Array. |
| **Bukti** | Dicoba. Di kode `app-modal-query`, cabang `array` selalu berhenti (`return`) walaupun nilainya valid, dan yang diperiksa adalah `type` Filter, bukan isi nilainya. |
| **Perbaikan** | Periksa isi Array. Hentikan hanya bila kosong. Tipe data Array sebaiknya terisi otomatis dari Column, supaya pengguna tidak memilihnya sendiri. |

### FIX-2: Impor CSV selalu gagal

| | |
| --- | --- |
| **Langkah** | Create Table ➜ Upload ➜ pilih file `.csv` dengan nama Column di baris pertama. |
| **Yang terjadi** | `data/table/import` menjawab status 500: "ValidationException : An error occurred!" |
| **Dicoba dengan** | Tiga file: pemisah koma, pemisah titik koma, serta teks berkutip dengan akhir baris CRLF. Semuanya gagal. File `.xlsx` dengan isi yang sama berhasil. |
| **Dugaan** | Validasi jenis file menolak CSV karena isinya dikenali sebagai `text/plain`. Perlu dipastikan di backend. |
| **Perbaikan** | Terima CSV dengan pemisah koma, titik koma, dan tab, termasuk UTF-8 dengan BOM. Bila tetap gagal, jawab dengan status 422 dan sebutkan alasannya. |

### FIX-3: Deteksi tipe data saat impor

| Isi Column di Excel | Terdeteksi | Seharusnya |
| --- | --- | --- |
| `120`, `75`, `40` | Date | Number |
| `"5000"`, `"2500"` (angka sebagai teks) | Date | Number |
| `TRUE`, `FALSE` | Short Text | Boolean |
| Tanggal | Date | Date |

- **Dampak.** Bila pengguna tidak memeriksa Format, harga dan jumlah tersimpan sebagai tanggal.
- **Perbaikan.** Untuk Excel, pakai tipe sel dan format selnya, bukan hanya nilainya. Urutan pemeriksaan untuk teks: Boolean, Number, Date dengan pola yang jelas, lalu String. Tetapkan sebuah tipe hanya bila **semua** nilai yang tidak kosong cocok.
- **Tambahan yang disarankan.** Tampilkan lima baris pertama sebagai pratinjau di dialog, dan beri tanda pada Column yang tipenya meragukan.
- **Bukti.** Dicoba dengan dua file `.xlsx`.

### FIX-4: New Table di dashboard membuka Create Enum

- **Langkah.** Dashboard ➜ New Table. Dialog yang terbuka berjudul "Create Enum".
- **Bukti.** Dicoba. Di kode, tombol New Table memanggil `addComponent("Enum")`.
- **Dampak.** Ini tindakan pertama banyak pengguna baru, jadi prioritasnya tinggi walaupun perbaikannya satu kata.

### FIX-5: Expression

1. Sel Header untuk format Expression di Create Table kosong dan tidak dapat diisi. *Dicoba.*
2. Ikon saklar pada State dan Validators di Form tidak bereaksi. *Dicoba.*
3. Angka 0 dianggap kosong sehingga hasil perhitungan hilang. *Kode.*

Butir 3 dapat diperbaiki sekarang. Butir 1 dan 2 selesai bersama [[Improvement/01 - Expression]] dan [[Improvement/03 - Alias dan State Form]].

### FIX-6: Widget Table berbagi pencarian dan halaman

- Semua widget Table dalam satu Canvas memakai `?search=` dan `?page=` yang sama di tautan. Mencari di satu Table ikut mencari di Table lain. *Kode.*
- **Perbaikan.** Simpan keduanya per widget. Bila tetap perlu ada di tautan, beri awalan kunci widget. Ini juga mencegah bentrok dengan nama Parameter.

### FIX-7: Teks antarmuka

| Lokasi | Saat ini | Seharusnya | Bukti |
| --- | --- | --- | --- |
| Table View, Data tanpa Query | Query column output is not valid! | Query table output is not valid! (keputusan penulis) | Dicoba |
| Dialog Row Merge pada Table | Add Enum Data, Merge EnumData | Add Row, Merge Row | Catatan di [[Docs/Modul Data/Table/Merge]] |
| Penyunting Expression, rujukan hilang | Column "x" not found, di semua tempat | Sesuai tempatnya: Column, Alias, atau Parameter | Kode |
| Menu `/chart` di Canvas | Polar Area Monochrome tampil dua kali | Satu kali | Kode |

## Sudah Didokumentasikan, Belum Ada di Aplikasi

Halaman yang sudah rilis tetap dibiarkan rilis sesuai keputusan pemilik produk. Kerjakan fitur di bawah agar aplikasi menyusul dokumentasinya.

### Canvas

| Kode | Fitur | Halaman | Status halaman | Kondisi di v0.15 |
| --- | --- | --- | --- | --- |
| GAP-1 | Widget Button | [[Docs/Modul Interface/Canvas/Widget/Basic/Button]] | Rilis | Tidak ada di menu widget |
| GAP-2 | Tipe Data Action | [[Docs/Tipe Data/Action]] | Draft | Tidak ada di daftar tipe data |
| GAP-3 | Parameter Canvas dan Binding ke Query widget | [[Docs/Modul Interface/Canvas/Parameter]], [[Docs/Modul Interface/Canvas/Binding]] | Rilis | Lihat [[Improvement/04 - Parameter Canvas]] dan [[Improvement/05 - Widget Canvas Dinamis]] |
| GAP-4 | Widget Interface lain: Gallery, Gantt, Kanban, Space, Timeline | Folder `Canvas/Widget/Interface` | Draft | Tidak ada di menu widget |
| GAP-5 | Template | [[Docs/Modul Interface/Canvas/Template/Pengenalan]] | Rilis | Perintah `/template` ada, isinya kosong |

[[Docs/Modul Interface/Canvas/Widget/Pengenalan]] sudah rilis dan mencantumkan seluruh widget di atas.

**Usulan pilihan awal untuk Action** (GAP-1 dan GAP-2), supaya Button langsung berguna: memicu Pulser, membuka komponen atau Canvas dengan Parameter, membuka tautan luar, membuka Row Form, dan mengisi Parameter. Untuk Canvas publik, setiap aksi yang mengubah data harus diizinkan satu per satu di dialog Publish.

### Form

| Kode | Fitur | Halaman | Status halaman | Kondisi di v0.15 |
| --- | --- | --- | --- | --- |
| GAP-6 | Alias dan As Title | [[Docs/Modul Interface/Form/Elemen/Binding]] | Rilis | Tidak ada di Properties Panel |
| GAP-7 | State dan Validator dengan Expression | [[Docs/Modul Interface/Form/Elemen/State]], [[Docs/Modul Interface/Form/Elemen/Validator]] | Draft | Lihat FIX-5 |
| GAP-8 | Elemen Tooltip | [[Docs/Modul Interface/Form/Elemen/Display/Tooltip]] | Draft | Komponennya ada di kode, tidak ada di menu `/display` |

### Data

| Kode | Fitur | Halaman | Status halaman | Kondisi di v0.15 |
| --- | --- | --- | --- | --- |
| GAP-9 | Event pada Variable | [[Docs/Modul Data/Variable/Mengotomasi]] | Rilis | Dialog Event hanya ada di kode Table, Enum, dan Tree |
| GAP-10 | Menghapus Variable Data | [[Docs/Modul Data/Variable/Menghapus Data]] | Rilis | Baris Variable hanya memiliki Save, dan Cancel untuk baris baru |
| GAP-11 | Operator Belong To, Have, dan Group | [[Docs/Query/Filter/Operator]] | Rilis, ditandai belum dapat dipakai | Lihat [[Improvement/02 - Query]] |
| GAP-12 | Fungsi perhitungan seperti Excel | [[Docs/Expression/Operator]] | Rilis, hanya memuat tiga fungsi yang ada | Lihat [[Improvement/01 - Expression#EXP-3: Fungsi]] |
| GAP-13 | Format ZIP Code, Vehicle VIN, SWIFT or BIC, dan Angle Unit | [[Docs/Format Data/Pengenalan]] | - | Tidak ada di pemilih Format, menurut catatan di halaman tersebut |

GAP-9 dan GAP-10 disimpulkan dari kode, karena akun uji tidak memiliki akses ke komponen Variable. Mohon dipastikan dengan akun yang memiliki akses.

### Flow Block

Daftar dibandingkan dengan respons `block/master`.

| Kode | Didokumentasikan | Ada di aplikasi | Usulan |
| --- | --- | --- | --- |
| GAP-14 | [[Docs/Modul Logic/Flow/Flow Block/Query/Condition/Add Table Filter|Add Table Filter]] (draft) | Equal Condition, hanya operator sama dengan | Ganti dengan Add Table Filter yang mendukung semua operator, Group, dan AND/OR |
| GAP-15 | [[Docs/Modul Logic/Flow/Flow Block/Query/Execute/Table Output|Table Output]] (draft) | Table Get Id | Tambahkan Table Output. Pertahankan Table Get Id untuk Flow lama |
| GAP-16 | [[Docs/Modul Logic/Flow/Flow Block/Data Enum/EnumData Value Setter|EnumData Value Setter]], [[Docs/Modul Logic/Flow/Flow Block/Data Enum/EnumData Header Setter|EnumData Header Setter]], [[Docs/Modul Logic/Flow/Flow Block/Data Enum/EnumData Selectable Setter|EnumData Selectable Setter]] (draft) | EnumData Setter saja | Tambahkan ketiganya, atau hapus halamannya |

## Urutan yang Disarankan

| Prioritas | Item | Alasan |
| --- | --- | --- |
| 1 | FIX-4, FIX-3, FIX-2 | Dialami pengguna baru pada menit pertama, dan FIX-3 dapat merusak data. |
| 2 | FIX-1, FIX-6, FIX-5 butir 3 | Menghalangi atau mengacaukan improvement berikutnya. |
| 3 | GAP-9, GAP-10 | Dokumentasinya sudah rilis dan fiturnya mendasar. |
| 4 | GAP-3, GAP-6, GAP-7, GAP-11, GAP-12 | Selesai bersama spesifikasi 01 sampai 05. |
| 5 | GAP-1, GAP-2, GAP-14, GAP-15 | Membuka otomasi dari Canvas dan Flow. |
| 6 | GAP-4, GAP-5, GAP-8, GAP-13, GAP-16, FIX-7 | Melengkapi. |

## Untuk Penulis Dokumentasi

- Banyak tautan mengarah ke bagian yang belum ada di [[Docs/Tipe Data/Query]], misalnya `#Series Output`, `#Single Output`, dan `#Timeline Output`. Buat halamannya di `Docs/Query/Output/`, seperti Table Output, lalu arahkan tautannya ke sana.
- Halaman [[Docs/Modul Interface/Form/Elemen/Validator]] menulis bahwa Expression merujuk Label. Halaman Binding menulis Alias.
