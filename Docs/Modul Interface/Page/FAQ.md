---
    status: release
    title: "FAQ : Page"
    description: Pertanyaan yang sering diajukan pada komponen Page
    pageDecoration:
      tree:
        priority: -10
---
# FAQ : Page

Berikut adalah pertanyaan yang sering diajukan pada komponen Page:

> **faq**
> **Apa bedanya Page dengan Canvas?**
> Page dipakai untuk menulis dan membaca dokumen. [[Docs/Modul Interface/Canvas/Apa itu Canvas|Canvas]] dipakai untuk memantau data lewat grafik, tabel, dan tombol dalam satu layar.
> **Apakah saya harus bisa menulis kode?**
> Tidak. Nilai dari Table disusun lewat [[^field|Query Configuration]], sama seperti pada Canvas. Lihat [[Docs/Modul Interface/Page/Nilai Langsung|Nilai Langsung]].
> **Apakah saya harus menekan Save?**
> Ya. Isi Page tidak tersimpan otomatis. Klik [[^button/save|Save]] atau tekan `Ctrl` + `S`.
> **Mengapa pembaca tidak melihat angkanya?**
> Table sumbernya tidak [[^field|Visible]] di [[Docs/Modul Developer/Workspace/Apa itu Workspace|Workspace]] pembaca, atau nilainya memakai [[Docs/Modul Data/Table/Column Sensitive|Column Sensitive]] dan pembacanya adalah tamu atau AI agent.
> **Mengapa penyimpanan saya ditolak?**
> Orang lain sudah menyimpan Page saat Anda menulis. Ikuti langkah di [[Docs/Modul Interface/Page/Menulis Isi#Ketika Dua Orang Mengubah Page|Ketika Dua Orang Mengubah Page]].
> **Dapatkah saya kembali ke isi yang lama?**
> Ya. Buka [[^button/history|Versions]], pilih versinya, lalu klik [[^button/empty|Restore this version]].
> **Dapatkah Page dibuka orang di luar Pro?**
> Ya, lewat [[Docs/Modul Developer/Workspace/Membagikan Workspace|Workspace yang dibagikan]]. Page tidak memiliki tautan Publish sendiri.
> **Apakah AI agent dapat menulis Page?**
> Ya, bila [[Docs/Modul Developer/Workspace/Menghubungkan AI#Tingkat Akses|tingkat aksesnya]] mengizinkan. Versinya ditandai [[^field|with an AI agent]].
