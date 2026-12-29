---
    status: release
    title: "Format Data : SWIFT/BIC"
    description: Format String untuk kode identifikasi bank internasional
---
# Format Data : SWIFT/BIC

SWIFT/BIC adalah [[Docs/Format Data/Pengenalan|Format Data]] dalam tipe data [[Docs/Tipe Data/String]] untuk menyimpan kode identifikasi unik berstandar internasional (ISO 9362) yang digunakan untuk mengidentifikasi bank atau lembaga keuangan saat melakukan transfer uang antarnegara (internasional).

## Penulisan

| Aturan | Contoh |
| --- | --- |
| 8 atau 11 huruf dan angka: 4 huruf kode bank, 2 huruf kode negara, 2 karakter lokasi, lalu 3 karakter cabang yang bersifat opsional. Huruf kecil otomatis menjadi huruf besar. | [[^value/string|BANKIDJA]], [[^value/string|BANKIDJAXXX]] |
