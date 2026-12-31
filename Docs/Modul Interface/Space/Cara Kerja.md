---
    status: release
    title: "Cara Kerja Space"
    description: Penjelasan cara kerja komponen Space
    pageDecoration:
      tree:
        priority: 9
---
# Cara Kerja Space

Space menampilkan [[Docs/Modul Interface/Space/Object/Pengenalan|Object]] dan [[Docs/Modul Interface/Space/Environment/Pengenalan|Environment]] bersama dalam satu ruang 3D. Object memakai wujud dari [[Docs/Modul Developer/Model/Apa itu Model|Model]] dan nilainya dari [[Docs/Tipe Data/Row]] atau [[Docs/Tipe Data/Thing|perangkat]], sedangkan Environment memakai file 3D.

```mermaid
flowchart LR
  W["Workspace"] -->|"&nbsp;Data Access&nbsp;"| S["Space"]
  S --> B["Environment"]
  S --> C["Object"]
  T["Table"] -.->|"&nbsp;Satu benda per Row&nbsp;"| C
  D["Thing"] -.->|"&nbsp;Nilai perangkat&nbsp;"| C
  C -.->|"&nbsp;Permintaan perubahan&nbsp;"| D
  M["Model<br/>(modul Developer)"] -->|"&nbsp;Wujud dan Key&nbsp;"| C
  F["File 3D"] -->|"&nbsp;Upload&nbsp;"| B
```

1. Setiap Object memakai satu Model. Bila Anda memilih Table, setiap Row hasil [[Docs/Tipe Data/Query]] tampil sebagai satu benda.
2. Setiap Key pada Model diisi oleh nilai tetap, [[Docs/Tipe Data/Column]], atau properti perangkat.
3. Space memeriksa nilai terbaru setiap 5 detik selama halamannya terbuka, atau setiap detik selama ada mesin yang bergerak, lalu mengubah benda sesuai [[Docs/Modul Developer/Model/Mengatur Key dan Behavior|Behavior]] pada Model.
4. Saat Anda mengubah nilai milik perangkat, Phoenix mengirim permintaan ke perangkat tersebut. Benda berubah setelah perangkat mengonfirmasi.
