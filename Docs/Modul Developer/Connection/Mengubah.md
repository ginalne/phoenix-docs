---
    status: release
    title: "Mengubah Connection"
    description: Penjelasan cara mengubah nama, alamat broker, dan akun pada komponen Connection
    pageDecoration:
      tree:
        priority: 6
---
# Mengubah Connection

1. Buka halaman kerja Connection
2. Klik [[^button/edit|Edit]]
3. Perbarui isian yang diperlukan
4. Klik [[^button|Update]]

| Jenis Connection | Yang dapat diubah |
| --- | --- |
| [[^field|Phoenix hub]] | [[^field|Name]] dan [[^field|Description]]. |
| [[^field|My own MQTT broker]] | [[^field|Name]], [[^field|Description]], dan seluruh [[Docs/Modul Developer/Connection/Membuat Baru#Mengisi Broker Milik Anda|data broker]]. |

>**note** Password perlu diisi ulang
> Bila [[^field|MQTT broker]], [[^field|Port]], [[^field|Secure connection (TLS)]], atau [[^field|Username]] berubah, isi kembali [[^field|Password]]. Untuk perubahan lain, biarkan [[^field|Password]] kosong agar yang tersimpan tetap dipakai.

>**warning** Topic prefix menentukan perangkat mana yang terdengar
> Bila [[^field|Topic prefix]] diubah tanpa mengubah pengaturan perangkat, Phoenix tidak lagi menerima nilainya.

Setelah menyimpan, klik [[^button/empty|Test connection]] pada halaman kerja untuk memastikan broker menerima koneksi.
