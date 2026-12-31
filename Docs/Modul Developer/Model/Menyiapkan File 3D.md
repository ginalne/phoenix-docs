---
    status: release
    title: "Menyiapkan File 3D"
    description: Panduan menyiapkan file GLB agar bagian-bagiannya dapat bersinar, berputar, dan bergerak di Phoenix
    pageDecoration:
      tree:
        priority: 7.5
---
# Menyiapkan File 3D

Phoenix memakai file `.glb`, yaitu glTF versi 2 dalam satu file. Hampir semua program 3D dapat membuatnya, misalnya Blender dan SketchUp. Anda juga dapat memakai file dari perpustakaan model 3D di internet, selama lisensinya mengizinkan.

## Mengekspor dari Blender

1. Buka menu File ➜ Export ➜ glTF 2.0
2. Pilih format **glTF Binary (.glb)**
3. Simpan, lalu [[Docs/Modul Developer/Model/Membuat Baru#Mengunggah File 3D|unggah ke Model]]

## Agar Bagiannya Dapat Bergerak

Behavior bekerja pada bagian, yaitu objek terpisah di dalam file. Periksa empat hal berikut sebelum mengekspor.

| Yang perlu diperiksa | Alasannya |
| --- | --- |
| Pisahkan bagian yang berubah menjadi objek sendiri | Baling-baling yang menyatu dengan tiang tidak dapat berputar sendiri. |
| Beri nama setiap bagian | Nama itu tampil pada daftar pilihan, misalnya `Bulb` atau `Blades`. |
| Letakkan titik pusat (*origin*) bagian pada porosnya | Bagian berputar mengelilingi titik pusatnya sendiri. |
| Susun bagian sebagai induk dan anak | Bagian anak ikut bergerak bersama induknya. Contohnya, lengan bawah ikut saat lengan atas berputar. |

### File dengan Kerangka

Bila bagian yang bergerak harus melengkung halus, misalnya lengan ekskavator beserta selangnya, gunakan kerangka (*skeleton* atau *armature*). Beri nama setiap tulangnya, misalnya `Boom` dan `Bucket`. Setelah diunggah, semua tulang dapat digerakkan lewat satu [[Docs/Modul Developer/Model/Menggerakkan Mesin#Menyimpan Pose|pose]].

### File dari Program CAD

Program CAD sering menyimpan setiap bagian secara terpisah dengan titik pusat yang sama. Anda tidak harus memperbaiki filenya. Susun hubungan antarbagian di Phoenix lewat [[Docs/Modul Developer/Model/Menggerakkan Mesin#Memperbaiki Sendi dari File CAD|Joints]].

>**note** Mengganti file tanpa mengatur ulang Behavior
> Bila nama bagian tetap sama, Behavior yang sudah dibuat tetap berlaku setelah file diganti.

## Syarat File

| Syarat | Bila tidak terpenuhi |
| --- | --- |
| Berakhiran `.glb` | Muncul pesan [[^field|Choose a .glb file.]] |
| Paling besar 30 MB | File ditolak. Kurangi detail atau ukuran gambarnya. |
| Semua tekstur berada di dalam file | File ditolak karena memerlukan file lain di sampingnya. Ekspor ulang menjadi satu file. |
| Tekstur PNG atau JPEG, bukan KTX2 (Basis Universal) | File ditolak. Ekspor ulang dengan PNG atau JPEG. |
| Paling banyak 1.000 bagian | Gabungkan bagian yang tidak perlu dipisah. |

Bila file memiliki lebih dari 200.000 segitiga, muncul peringatan [[^field|This is a heavy model.]] File tetap dapat dipakai, tetapi Space dengan banyak salinannya dapat menjadi lambat.

>**note** Batas unggah dapat lebih kecil di server Anda
> Pengelola server Phoenix perlu mengizinkan unggahan sampai 32 MB. Bila file di bawah 30 MB ditolak karena terlalu besar, hubungi pengelola server Anda.
