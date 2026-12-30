---
    status: release
    title: "FAQ : Canvas"
    description: Pertanyaan yang sering diajukan pada komponen Canvas
    pageDecoration:
      tree:
        priority: -10
---
# FAQ : Canvas

Berikut adalah pertanyaan yang sering diajukan pada komponen Canvas:

> **faq**
> **Apa bedanya tombol Edit dengan mode Edit?**
> Tombol [[^button/edit|Edit]] mengubah atribut Canvas (Name dan Description), lalu disimpan dengan [[^button|Update]]. Mode [[^value/radio|Edit]] pada toggle [[^field|mode]] dipakai untuk menyusun isi Canvas seperti Layout dan widget.
> **Mengapa saya tidak dapat berpindah ke Edit Mode?**
> Berpindah ke Edit Mode memerlukan salah satu Data Access Canvas (Add, Update, atau Delete) bernilai [[^value/boolean/allow]] pada [[Docs/Modul Developer/Workspace/Apa itu Workspace|Workspace]]. Jika ketiganya [[^value/boolean/disallow]], Canvas hanya dapat dilihat. Hubungi pengelola Workspace Anda untuk memeriksanya.
> **Apakah saya harus menekan Save?**
> [[^button/save|Save]] aktif ketika ada perubahan. Anda dapat menekannya secara manual atau menunggu sekitar 3 detik hingga tersimpan otomatis.
> **Apakah menghapus Canvas menghapus data sumber?**
> Tidak. Menghapus Canvas hanya menghapus template dan propertinya, termasuk [[Docs/Tipe Data/Query]] pada widget. Namun tautan yang sudah dibagikan melalui [[#Mempublikasikan Canvas|Publish]] menjadi tidak valid.
> **Apakah widget dapat dipakai untuk mengubah data sumber?**
> Sebagian. Pembaca dapat mengubah satu Row lewat [[Docs/Modul Data/Table/Row Form|Row Form]] bila [[^field|On click]] berisi [[^field|Open the Row Form]], dan memindahkan kartu pada [[Docs/Modul Interface/Canvas/Widget/Interface/Kanban|Kanban]] bila [[^field|Move cards]] aktif. Untuk mengelola data sepenuhnya, gunakan [[Docs/Modul Data/Table/Apa itu Table|Table]] atau [[Docs/Modul Interface/Table View/Apa itu Table View|Table View]].
> **Untuk apa Parameter pada Canvas?**
> [[Docs/Modul Interface/Canvas/Parameter|Parameter]] adalah nilai yang dapat diganti dan dipakai oleh widget. Dengan Parameter, satu desain Canvas dapat menampilkan informasi berbeda, misalnya dari satu pesanan ke pesanan lain, tanpa membuat Canvas baru.
> **Apa bedanya Parameter dengan Binding?**
> Parameter adalah nilai yang disiapkan pada Canvas, sedangkan [[Docs/Modul Interface/Canvas/Binding|Binding]] adalah pengikatan nilai tersebut ke widget, misalnya pada Query, teks, dan [[^field|Visible]].
> **Apa itu Template Canvas?**
> [[#Template Canvas|Template]] adalah gabungan banyak widget yang sudah didesain dan siap dipakai. Tambahkan melalui perintah `/template` pada Edit Mode.
> **Apakah Canvas yang dipublikasikan dapat dibuka siapa saja?**
> Ya. Tautan [[^field|Link]] dengan Status [[^value/radio|Active]] dapat dibuka publik dalam View Mode. Nilai Parameter dan Flow pada widget Button hanya dapat dipakai publik setelah Anda izinkan di konfigurasi [[Docs/Modul Interface/Canvas/Mempublikasi|Publish]].
> **Apa yang dapat dilakukan widget Button?**
> Widget [[#Widget Canvas|Button]] dapat memicu [[Docs/Modul Logic/Flow/Apa itu Flow|Flow]] melalui Flow Block [[Docs/Modul Logic/Flow/Flow Block/Event/Pulser|Pulser]], mengisi [[Docs/Modul Interface/Canvas/Parameter|Parameter]], atau membuka Canvas dan tautan lain.

