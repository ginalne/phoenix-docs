---
    status: release
    title: "Matrices"
    description: Matrices menyimpan angka dalam baris dan kolom, misalnya pose atau gerakan sebuah mesin
    pageDecoration:
      tree:
        priority: 0
---
# Matrices

Matrices adalah [[Docs/Tipe Data/Pengenalan|Tipe Data]] yang menyimpan angka dalam baris dan kolom. Ukurannya ditentukan pada setiap sel, misalnya 4 x 3.

## Menggerakkan Mesin 3D

Di [[Docs/Modul Developer/Model/Apa itu Model|Model]], satu sel Matrices dapat menyimpan sikap atau gerakan seluruh mesin.

| Kegunaan | Arti satu baris |
| --- | --- |
| [[Docs/Modul Developer/Model/Menggerakkan Mesin#Menyimpan Pose|Pose]] | Satu tulang atau bagian, dengan sudutnya terhadap sumbu x, y, dan z. |
| [[Docs/Modul Developer/Model/Menggerakkan Mesin#Memutar Motion|Motion]] | Satu saat, dengan waktunya dalam detik dan nilai setiap sendi. |

Baris dari spreadsheet dapat ditempel pada jendela pengisian sel.

## Format
>**note** Tipe data ini tidak memiliki format khusus.

