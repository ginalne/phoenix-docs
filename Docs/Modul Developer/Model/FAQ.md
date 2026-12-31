---
    status: release
    title: "FAQ : Model"
    description: Pertanyaan yang sering diajukan pada komponen Model
    pageDecoration:
      tree:
        priority: -10
---
# FAQ : Model

Berikut adalah pertanyaan yang sering diajukan pada komponen Model:

> **faq**
> **Apakah saya harus dapat membuat model 3D sendiri?**
> Tidak. Anda dapat memakai file `.glb` dari orang lain atau dari perpustakaan model 3D, selama lisensinya mengizinkan.
> **File saya berformat OBJ, FBX, atau STL. Apa yang harus dilakukan?**
> Buka di program 3D seperti Blender, lalu ekspor sebagai glTF Binary. Lihat [[Docs/Modul Developer/Model/Menyiapkan File 3D]].
> **Mengapa bagian yang saya inginkan tidak ada di daftar?**
> Bagian itu menyatu dengan bagian lain di dalam file. Pisahkan menjadi objek sendiri, ekspor ulang, lalu klik [[^button/empty|Replace file]].
> **Mengapa baling-baling berputar di luar porosnya?**
> Titik pusat bagian itu tidak berada pada porosnya. Perbaiki di program 3D Anda lalu ganti filenya, atau tentukan titik putarnya lewat [[Docs/Modul Developer/Model/Menggerakkan Mesin#Memperbaiki Sendi dari File CAD|Joints]].
> **Dapatkah Model menggerakkan lengan robot atau ekskavator?**
> Ya. Sendinya dapat mengikuti perangkat, satu pose, atau gerakan yang tersimpan. Lihat [[Docs/Modul Developer/Model/Menggerakkan Mesin]].
> **Kapan saya memakai [[Docs/Tipe Data/Matrices]]?**
> Saat satu sel perlu menyimpan pose seluruh mesin atau rangkaian gerakannya. Untuk mesin yang sedang berjalan, satu Key [[^field|Number]] per sendi lebih tepat.
> **Mengapa lampu saya tidak menerangi ruangan?**
> Pastikan Behavior-nya [[^field|shine light]], bukan hanya [[^field|glow]]. Di Space, paling banyak 8 lampu yang benar-benar menerangi sekitarnya pada saat yang sama. Lampu lain tetap berpendar.
> **Mengapa suara tidak terdengar?**
> Suara mati sampai Anda klik [[^button/empty|Sound is off]]. Setiap orang yang membuka Space menyalakannya sendiri.
> **Apakah mengubah Model memengaruhi perangkat saya?**
> Tidak. Model hanya mengatur tampilan. Mengubah atau menghapusnya tidak mengirim apa pun ke perangkat.
> **Dapatkah dua Object dengan Model yang sama terlihat berbeda?**
> Ya. Isi Key-nya dengan nilai yang berbeda di masing-masing Object. Lihat [[Docs/Modul Interface/Space/Object/Pengenalan]].
