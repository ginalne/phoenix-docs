---
    status: release
    title: Apa itu Model?
    description: Model adalah komponen untuk menyiapkan benda 3D yang bentuk, cahaya, gerak, dan suaranya mengikuti data atau perangkat.
    pageDecoration:
      tree:
        priority: 10
      icon: '<svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" fill="#aaa" viewBox="0 0 16 16">
    <path fill-rule="evenodd" d="M7.75.4a.5.5 0 0 1 .5 0l6 3.43a.5.5 0 0 1 .25.44v6.86a.5.5 0 0 1-.25.43l-6 3.43a.5.5 0 0 1-.5 0l-6-3.43a.5.5 0 0 1-.25-.43V4.27a.5.5 0 0 1 .25-.44zM8 1.41 3 4.27l5 2.86 5-2.86zm5.5 3.72-5 2.86v5.71l5-2.86zM7.5 13.7V7.99l-5-2.86v5.71z"/>
  </svg>'
---
# Apa itu Model?

>**note** Model merupakan salah satu komponen dalam modul [[Docs/Modul Developer/Pengenalan|Developer]] di Phoenix, tersedia mulai v0.17.

Model adalah komponen yang dapat digunakan untuk menyiapkan sebuah benda 3D, misalnya lampu, kipas, atau mesin, beserta cara benda itu berubah. Model yang sudah jadi ditempatkan di [[Docs/Modul Interface/Space/Apa itu Space|Space]], lalu diisi dengan data atau [[Docs/Tipe Data/Thing|perangkat]] Anda.

Anda tidak perlu menulis kode. Perubahan benda disusun sebagai kalimat, misalnya "While On is on, let Bulb shine light", dan hasilnya langsung terlihat di halaman yang sama.

## Mengapa Menggunakan Model?

- **Kondisi terlihat tanpa membaca angka.** Lampu yang menyala, kipas yang berputar, atau mesin yang memerah dapat dikenali sekilas.
- **Dibuat satu kali, dipakai di mana saja.** Satu Model lampu dapat mewakili semua lampu di beberapa Space.
- **Mesin bergerak seperti aslinya.** Lengan robot atau ekskavator dapat mengikuti sudut sendi dari perangkat, pose di Table, atau gerakan yang tersimpan.
- **Dapat dicoba tanpa perangkat.** Setiap nilai dapat dicoba di halaman kerja sebelum Model dipakai.
- **Tidak bergantung pada satu merek.** Model tidak mengenal perangkat mana pun. Perangkat dipilih saat Model ditempatkan di Space.

## Mulai dalam 5 Langkah

1. [[Docs/Modul Developer/Model/Membuat Baru|Buat Model]] dan unggah file 3D-nya.
2. [[Docs/Modul Developer/Model/Mengatur Key dan Behavior#Menambahkan Key|Tambahkan Key]] untuk setiap hal yang dapat berubah, atau klik [[^button/empty|Start as a lamp]] bila benda itu lampu.
3. [[Docs/Modul Developer/Model/Mengatur Key dan Behavior#Menambahkan Behavior|Tambahkan Behavior]] yang menentukan akibat dari setiap Key.
4. [[Docs/Modul Developer/Model/Mengatur Key dan Behavior#Mencoba Model|Coba nilainya]], lalu klik [[^button/empty|Save]].
5. [[Docs/Modul Interface/Space/Object/Menambahkan|Tempatkan Model di Space]] dan pilih perangkat atau Column yang mengisi setiap Key.

## Konsep Utama

| Istilah | Penjelasan |
| --- | --- |
| [[Docs/Modul Developer/Model/Menyiapkan File 3D|File 3D]] | File `.glb` yang menjadi wujud Model. |
| Bagian | Potongan di dalam file 3D, misalnya bohlam atau baling-baling. Dalam aplikasi disebut *part*. |
| [[Docs/Modul Developer/Model/Mengatur Key dan Behavior#Menambahkan Key|Key]] | Hal yang dapat berubah pada Model, misalnya menyala atau tidak, dan seberapa terang. |
| [[Docs/Modul Developer/Model/Mengatur Key dan Behavior#Menambahkan Behavior|Behavior]] | Akibat dari sebuah Key pada satu bagian, misalnya bersinar, berputar, atau berubah warna. |
| [[Docs/Modul Interface/Space/Object/Pengenalan|Object]] | Model yang ditempatkan di Space, dengan pengisi untuk setiap Key. |

## Cara Kerja

```mermaid
flowchart LR
    F["File 3D"] -->|"&nbsp;Wujud&nbsp;"| M["Model<br/>Key dan Behavior"]
    M -->|"&nbsp;Dipakai oleh&nbsp;"| O["Object<br/>di Space"]
    T["Thing"] -->|"&nbsp;Nilai perangkat&nbsp;"| O
    K["Column"] -->|"&nbsp;Nilai sel&nbsp;"| O
    N["Nilai tetap"] -.->|"&nbsp;Sama untuk semua&nbsp;"| O
```

1. Model menentukan **apa yang dapat berubah** (Key) dan **seperti apa perubahannya** (Behavior).
2. Object di Space menentukan **dari mana nilainya datang**: perangkat, [[Docs/Tipe Data/Column]], atau nilai tetap.
3. Saat nilai berubah, benda 3D ikut berubah.

Key yang tidak diisi memakai nilai bawaannya, sehingga Model selalu dapat ditampilkan.

## Mengelola Model

1. [[Docs/Modul Developer/Model/Membuat Baru]]
2. [[Docs/Modul Developer/Model/Menyiapkan File 3D]]
3. [[Docs/Modul Developer/Model/Mengatur Key dan Behavior]]
4. [[Docs/Modul Developer/Model/Menggerakkan Mesin]]
5. [[Docs/Modul Developer/Model/Mengubah]]
6. [[Docs/Modul Developer/Model/Menghapus]]

Bagian halaman kerja dijelaskan di [[Docs/Modul Developer/Model/Antarmuka]].

## Hak Akses

Hak akses Model diatur di [[Docs/Modul Developer/Workspace/Apa itu Workspace|Workspace]].

| Hak akses | Yang diizinkan |
| --- | --- |
| [[Docs/Modul Developer/Workspace/Component Access|Component Access]] [[^field|Visible]] | Membuka halaman kerja dan memilih Model saat membuat Object. |
| [[Docs/Modul Developer/Workspace/Component Access|Component Access]] [[^field|Add]] pada folder | Membuat Model baru di folder tersebut. |
| [[Docs/Modul Developer/Workspace/Component Access|Component Access]] [[^field|Update]] | Mengubah nama, file, Key, Behavior, dan suara. |
| [[Docs/Modul Developer/Workspace/Component Access|Component Access]] [[^field|Delete]] | Menghapus Model. |

>**note** Melihat benda di Space tidak memerlukan akses ke Model
> Anggota yang dapat membuka Space tetap melihat bendanya, walaupun komponen Model disembunyikan.

## Praktik Terbaik

- **Beri nama setiap bagian di program 3D Anda** sebelum mengekspor, agar mudah dipilih pada Behavior.
- **Beri Key nama yang umum**, misalnya On, Level, atau Temperature. Phoenix memakai nama itu untuk mengusulkan perangkat yang cocok di Space.
- **Gunakan file yang ringan.** Satu file dengan banyak detail tetap lancar, tetapi puluhan salinannya di satu Space dapat menjadi lambat, terutama di ponsel.
- **Coba juga keadaan [[^field|As if the device is offline]]**, agar Anda tahu tampilannya saat perangkat mati.

## Batasan dan Catatan

- File 3D harus berformat `.glb` dengan ukuran paling besar 30 MB. Suara paling besar 5 MB per file, dan paling banyak 10 suara per Model.
- Satu Model memuat paling banyak 50 Key dan 100 Behavior.
- Suara diputar di aplikasi orang yang membuka Space, bukan di perangkat.
- [[Docs/Modul Interface/Canvas/Widget/Interface/Space|Widget Space]] pada Canvas menampilkan bentuk Model tanpa Behavior-nya.
- AI agent dapat mengisi Object di Space, tetapi belum dapat membuka Model.

## TL:DR

- Model adalah benda 3D yang siap mengikuti data, tanpa menulis kode.
- [[Docs/Modul Developer/Model/Mengatur Key dan Behavior#Menambahkan Key|Key]] menentukan apa yang berubah, [[Docs/Modul Developer/Model/Mengatur Key dan Behavior#Menambahkan Behavior|Behavior]] menentukan akibatnya.
- Untuk lampu, [[^button/empty|Start as a lamp]] menyiapkan semuanya. Untuk mesin yang memiliki sendi, lihat [[Docs/Modul Developer/Model/Menggerakkan Mesin]].
- Model tidak mengenal perangkat. Perangkat dipilih di [[Docs/Modul Interface/Space/Object/Menghubungkan ke Perangkat|Space]].
- Perubahan pada Model berlaku di semua Space yang memakainya.
