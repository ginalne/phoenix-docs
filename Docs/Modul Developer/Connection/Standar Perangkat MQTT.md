---
    status: release
    title: "Standar Perangkat MQTT"
    description: Format topic dan pesan MQTT yang dipakai perangkat IoT agar dapat dibaca Phoenix, lengkap dengan contoh yang bisa langsung dicoba
    pageDecoration:
      tree:
        priority: 0
    tags:
      - iot
      - mqtt
---
# Standar Perangkat MQTT

>**note** Standar ini berlaku mulai Phoenix v0.17
> Dengan standar ini, Phoenix dapat membaca nilai dari perangkat dan mengubahnya, misalnya menyalakan lampu dari sebuah sel.

Halaman ini menjelaskan cara sebuah perangkat berbicara dengan Phoenix lewat MQTT, protokol pesan ringan yang umum dipakai perangkat IoT. Siapa pun boleh memakainya, baik untuk perangkat rakitan sendiri maupun produk yang dijual.

Perangkat yang mengikuti standar ini dapat ditautkan ke [[Docs/Tipe Data/Thing]] tanpa pemetaan manual. Phoenix langsung mengenali nama nilai, satuan, dan batasnya.

## Ringkasan

Perangkat mengirim tiga jenis pesan. Ketiganya dikirim dengan *retain*, sehingga broker menyimpan pesan terakhirnya.

| Topic | Isi | Kapan dikirim |
| --- | --- | --- |
| `{prefix}/{device}/info` | [[#Pesan info]]: perkenalan perangkat, berisi nama, model, dan daftar properti. | Setiap kali terhubung ke broker. |
| `{prefix}/{device}/state` | [[#Pesan state]]: nilai terbaru dari properti. | Setelah terhubung, lalu setiap kali ada nilai yang berubah. |
| `{prefix}/{device}/online` | [[#Pesan online]]: tanda hidup, `1` atau `0`. | `1` setelah terhubung, `0` saat dimatikan atau terputus. |

Perangkat yang boleh diubah dari Phoenix juga mendengarkan satu topic:

| Topic | Isi | Kapan diterima |
| --- | --- | --- |
| `{prefix}/{device}/set` | [[#Pesan set]]: nilai yang diminta Phoenix. | Saat pengguna atau Flow mengubah nilai. |

Contoh untuk lampu dengan Device ID `lamp-1`:

```
devices/lamp-1/info
{"name": "Lampu Meja", "properties": {"power": {"type": "boolean"}}}

devices/lamp-1/state
{"power": true}

devices/lamp-1/online
1
```

## Cara Kerja

```mermaid
flowchart LR
    P["Perangkat"] -->|&nbsp;info, state, online&nbsp;| B["Broker MQTT"]
    B -->|&nbsp;Diteruskan&nbsp;| C["Connection"]
    C -.->|&nbsp;set&nbsp;| B
    B -.->|&nbsp;set&nbsp;| P
    C -->|&nbsp;Nilai terbaru&nbsp;| T["Thing"]
```

1. Perangkat terhubung ke broker MQTT dan mengirim pesannya di sana, bukan langsung ke Phoenix.
2. Phoenix terhubung ke broker yang sama lewat komponen Connection, lalu mendengarkan ketiga topic.
3. Nilai yang diterima tampil pada [[Docs/Tipe Data/Thing]] yang ditautkan ke perangkat tersebut.

Garis putus-putus menandakan permintaan perubahan dari Phoenix, yang hanya berlaku untuk perangkat yang mendukungnya.

## Topic

Setiap topic terdiri dari tiga bagian: `{prefix}/{device}/{jenis}`.

| Bagian | Aturan |
| --- | --- |
| `{prefix}` | Awalan yang sama dengan [[^field|Topic prefix]] pada Connection. Nilai bawaannya `devices`. Awalan boleh memuat garis miring, misalnya `gedung-a/lantai-2`. |
| `{device}` | Device ID, penanda unik perangkat di bawah satu awalan. Pakai 1 sampai 64 karakter dari `A-Z`, `a-z`, `0-9`, `_`, dan `-`. Huruf besar dan kecil dibedakan. |
| `{jenis}` | `info`, `state`, `online`, atau `set`, ditulis dengan huruf kecil. |

- Buat awalan sebagai **pengaturan** di perangkat, bukan nilai tetap di dalam kode, karena setiap broker dapat memakai awalan yang berbeda.
- Jangan mengganti Device ID setelah perangkat dipakai. Phoenix menganggap Device ID baru sebagai perangkat lain, dan riwayat nilainya dimulai dari awal.

## Pesan info

Pesan `info` memperkenalkan perangkat. Isinya satu objek JSON.

```json
{
  "name": "Lampu Meja",
  "model": "Lampu 1",
  "properties": {
    "power": { "type": "boolean", "name": "Daya", "writable": true },
    "brightness": {
      "type": "number",
      "name": "Kecerahan",
      "unit": "%",
      "min": 0,
      "max": 100,
      "writable": true
    },
    "temperature": {
      "type": "number",
      "name": "Suhu",
      "unit": "°C",
      "min": -40,
      "max": 125
    }
  }
}
```

| Atribut | Wajib | Keterangan |
| --- | --- | --- |
| `name` | Tidak | Nama perangkat, membantu pengguna mengenalinya saat menautkan. Paling panjang 100 karakter. |
| `model` | Tidak | Model atau tipe perangkat. Paling panjang 100 karakter. |
| `properties` | Ya | Daftar properti, yaitu nilai yang dapat dilaporkan perangkat. Berisi 1 sampai 50 properti. |

Kunci di dalam `properties` adalah nama properti, misalnya `brightness`. Pakai 1 sampai 64 karakter dari `A-Z`, `a-z`, `0-9`, `_`, `.`, dan `-`. Setiap properti memiliki atribut berikut:

| Atribut | Wajib | Keterangan |
| --- | --- | --- |
| `type` | Ya | `boolean`, `number`, atau `string`. |
| `name` | Tidak | Nama yang tampil kepada pengguna. Paling panjang 100 karakter. |
| `unit` | Tidak | Satuan, misalnya `%` atau `°C`. Paling panjang 20 karakter. |
| `min` dan `max` | Tidak | Batas nilai untuk `number`. Nilai di luar batas ditolak. |
| `writable` | Tidak | `true` bila properti boleh diubah dari Phoenix. Lihat [[#Pesan set]]. |

>**warning** Satu kesalahan membatalkan seluruh info
> Bila ada properti tanpa `type` yang benar atau dengan nama yang tidak sesuai aturan, seluruh pesan `info` ditolak dan Phoenix tetap memakai `info` yang terakhir diterima.

Pesan `info` yang baru menggantikan daftar properti yang lama seluruhnya. Selalu kirim daftar yang lengkap.

## Pesan state

Pesan `state` berisi nilai terbaru dalam satu objek JSON. Kuncinya adalah nama properti yang sudah diperkenalkan di [[#Pesan info]].

```json
{ "power": true, "brightness": 80, "temperature": 24.5 }
```

| Tipe properti | Nilai yang dikirim | Juga diterima |
| --- | --- | --- |
| `boolean` | `true` atau `false` | `1` atau `0`, serta teks `"on"`, `"off"`, `"true"`, dan `"false"` |
| `number` | Angka, misalnya `24.5` | Teks berisi angka, misalnya `"24.5"` |
| `string` | Teks, paling panjang 255 karakter | Angka dan boolean, disimpan sebagai teks |

- **Kirim semua properti sekaligus.** Phoenix juga menerima pesan yang hanya berisi properti yang berubah. Namun, broker hanya menyimpan pesan terakhir, sehingga Thing yang baru ditautkan hanya mendapat nilai dari pesan itu.
- **Lewati nilai yang belum diketahui.** Nilai `null`, array, dan objek di dalam objek ditolak.
- **Jangan menyertakan waktu.** Phoenix mencatat waktu saat pesan diterima.
- Bila satu nilai ditolak, nilai lain dalam pesan yang sama tetap diterima.
- Nilai yang sama dengan sebelumnya tidak dicatat ulang di riwayat.

## Pesan online

Pesan `online` berisi `1` saat perangkat terhubung dan `0` saat tidak. Isinya bukan objek JSON.

Perangkat yang kehilangan listrik atau jaringan tidak sempat mengirim `0`. Karena itu, daftarkan `0` sebagai *last will*, yaitu pesan yang dititipkan ke broker saat perangkat terhubung. Broker mengirimkannya bila perangkat terputus tanpa pamit.

| Pengaturan *last will* | Nilai |
| --- | --- |
| Topic | `{prefix}/{device}/online` |
| Pesan | `0` |
| QoS | `1` |
| *Retain* | Ya |

Bila perangkat dimatikan dengan sengaja, kirim `0` sebelum memutus koneksi, karena broker tidak mengirim *last will* pada koneksi yang ditutup dengan benar.

>**warning** Tanpa last will, perangkat yang mati tetap tampil Online
> Phoenix tidak menebak dari lamanya perangkat diam, karena banyak sensor memang jarang mengirim nilai.

## Pesan set

Bagian ini hanya untuk perangkat yang boleh diubah dari Phoenix. Sensor yang hanya melaporkan nilai tidak memerlukannya.

Tandai properti yang boleh diubah dengan `"writable": true` di [[#Pesan info]], lalu dengarkan topic `{prefix}/{device}/set`. Phoenix mengirim nilai yang diminta dengan bentuk yang sama seperti [[#Pesan state]]:

```json
{ "brightness": 40 }
```

Nilai `boolean` selalu dikirim sebagai `true` atau `false`.

### Menjawab Permintaan

Jawabannya adalah pesan `state`. Tidak ada pesan konfirmasi lain.

1. Periksa nama properti, tipe, dan batas nilainya
2. Terapkan nilai tersebut
3. Segera kirim `state` yang berisi nilai itu, **termasuk bila nilainya sama dengan sebelumnya**

Selama menunggu, sel di Phoenix menampilkan perubahan itu sebagai belum selesai. Hasilnya bergantung pada jawaban perangkat:

| Jawaban perangkat | Hasil di Phoenix |
| --- | --- |
| `state` dengan nilai yang diminta | Perubahan berhasil. |
| `state` dengan nilai lain, misalnya `40` untuk permintaan `43` | Sel menampilkan `40`, dengan keterangan bahwa perangkat memilih nilai lain. |
| Tidak ada jawaban dalam 10 detik | Perubahan gagal, dan sel kembali ke nilai terakhir dari perangkat. |

### Aturan Pengiriman

- Setiap permintaan dikirim **satu kali**, dengan QoS 0 dan tanpa *retain*. Phoenix tidak mengulanginya.
- Dengarkan `set` **sebelum** mengirim `online` berisi `1`, agar tidak ada permintaan yang terlewat.
- Phoenix menolak perubahan selama perangkat [[^field|Offline]], dan tidak mengirimkannya setelah perangkat kembali. Lampu tidak akan menyala di malam hari karena permintaan di siang hari.
- Abaikan properti yang tidak dikenal atau tidak boleh diubah.

>**warning** Perangkat tetap harus memeriksa nilainya
> Phoenix memeriksa tipe, `min`, dan `max` sebelum mengirim. Namun, siapa pun yang boleh mengirim ke topic `set` di broker Anda dapat mengirim nilai apa saja. Batasi hak kirim di broker, dan jangan mengandalkan Phoenix untuk keamanan alat seperti pemanas atau motor.

## Terhubung ke Broker

| Pengaturan | Anjuran |
| --- | --- |
| Versi MQTT | 3.1.1 |
| QoS | `1` untuk `info`, `state`, dan `online` |
| *Retain* | Ya, untuk `info`, `state`, dan `online` |
| Ukuran pesan | Paling besar 65.536 byte. Pesan yang lebih besar ditolak. |
| Frekuensi `state` | Saat nilai berubah atau saat menjawab `set`. Untuk nilai yang terus berubah, sebaiknya tidak lebih dari sekali per detik |
| Koneksi terputus | Sambungkan kembali secara otomatis, dengarkan `set` bila dipakai, lalu kirim ulang `info`, `state`, dan `online` |

### Broker Milik Anda

Anda dapat memakai broker sendiri, misalnya Mosquitto, atau layanan broker di internet. Isi alamat, port, TLS, [[^field|Username]], [[^field|Password]], dan [[^field|Topic prefix]] pada Connection sesuai broker tersebut.

>**note** Broker harus dapat dijangkau dari internet
> Server Phoenix yang menghubungi broker Anda. Broker yang hanya dapat dibuka dari jaringan rumah atau kantor tidak dapat dijangkau. Pakai TLS dan kata sandi pada broker yang terbuka ke internet.

### Phoenix Hub

Phoenix Hub adalah broker siap pakai dari Phoenix, sehingga Anda tidak perlu memasang broker sendiri.

Format pesan di Phoenix Hub sama persis dengan halaman ini. Setiap perangkat memiliki akun sendiri, serta hanya dapat mengirim dan mendengarkan topic miliknya.

1. Buat Connection dengan pilihan [[^field|Phoenix hub]]
2. Pada halaman kerja Connection, isi Device ID lalu klik [[^button/empty|Add device]]
3. Salin nilai yang tampil ke pengaturan perangkat
4. Tautkan perangkat ke sel bertipe [[Docs/Tipe Data/Thing]]. Lihat [[#Memeriksa Perangkat di Phoenix]]

| Yang tampil | Kegunaan |
| --- | --- |
| [[^field|Server]] dan [[^field|Port (TLS)]] | Alamat broker, yaitu `mqtt.ginalne.com` dengan port `8883`. Perangkat harus mendukung TLS. |
| [[^field|Username]] dan [[^field|Password]] | Akun untuk satu perangkat. |
| [[^field|Topics start with]] | Awal topic yang sudah memuat Device ID, misalnya `phoenix/ab12cd34ef56/lamp-1`. Tambahkan `/info`, `/state`, `/online`, atau `/set` di belakangnya. |

>**warning** Password hanya tampil sekali
> Phoenix tidak menyimpan password perangkat. Bila hilang, klik [[^button/empty|New password]] pada perangkat tersebut. Perangkat terputus sampai diisi dengan password yang baru.

- **Satu akun hanya untuk satu perangkat.** Bila dua perangkat memakai akun yang sama, yang masuk belakangan memutus yang pertama.
- **Tambahkan perangkat di Connection terlebih dahulu.** Device ID yang belum ditambahkan tidak dapat ditautkan.
- Satu Connection dapat memuat paling banyak 200 perangkat.
- [[^button/empty|Remove]] mencabut akun perangkat, sehingga perangkat tidak dapat masuk lagi.

## Mencoba Tanpa Perangkat

Contoh berikut memakai broker di komputer Anda sendiri, sehingga pesannya dapat dilihat tanpa Phoenix. Ganti alamat, port, dan akun untuk memakai broker lain.

### Dengan Baris Perintah

Pasang Mosquitto beserta `mosquitto_pub`, lalu kirim ketiga pesan. Opsi `-r` berarti *retain* dan `-q 1` berarti QoS 1.

```bash
mosquitto_pub -h localhost -q 1 -r \
  -t devices/lamp-1/info \
  -m '{"name": "Lampu Meja", "properties": {"power": {"type": "boolean"}}}'

mosquitto_pub -h localhost -q 1 -r \
  -t devices/lamp-1/state \
  -m '{"power": true}'

mosquitto_pub -h localhost -q 1 -r \
  -t devices/lamp-1/online \
  -m 1
```

Lihat pesan yang disimpan broker dengan perintah berikut:

```bash
mosquitto_sub -h localhost -v -t 'devices/#'
```

### Dengan Python

Program ini berperan sebagai lampu dengan pengukur suhu, lengkap dengan *last will*. Lampunya dapat diubah lewat `set`. Pasang pustakanya dengan `pip install "paho-mqtt>=2"`.

```python
import json
import random
import time

import paho.mqtt.client as mqtt

HOST, PORT, TLS = "localhost", 1883, False
USERNAME, PASSWORD = None, None
PREFIX, DEVICE = "devices", "lamp-2"
TOPIC = f"{PREFIX}/{DEVICE}"

INFO = {
    "name": "Lampu Gudang",
    "model": "Contoh Python",
    "properties": {
        "power": {"type": "boolean", "name": "Daya", "writable": True},
        "brightness": {
            "type": "number",
            "name": "Kecerahan",
            "unit": "%",
            "min": 0,
            "max": 100,
            "writable": True,
        },
        "temperature": {
            "type": "number",
            "name": "Suhu",
            "unit": "°C",
            "min": -40,
            "max": 125,
        },
    },
}
state = {"power": True, "brightness": 80, "temperature": 24.0}


def send(kind, message):
    topic = f"{TOPIC}/{kind}"
    return client.publish(topic, message, qos=1, retain=True)


def on_connect(client, userdata, flags, reason_code, properties):
    # Juga dijalankan setiap kali koneksi pulih
    if reason_code.is_failure:
        print("Broker menolak:", reason_code)
        return
    # Mendengarkan dulu, baru menyatakan diri hidup
    client.subscribe(f"{TOPIC}/set", qos=1)
    send("info", json.dumps(INFO))
    send("state", json.dumps(state))
    send("online", "1")


def on_message(client, userdata, message):
    try:
        wanted = json.loads(message.payload)
    except ValueError:
        return
    if not isinstance(wanted, dict):
        return
    print("Diminta:", wanted)
    power = wanted.get("power")
    if isinstance(power, bool):
        state["power"] = power
    level = wanted.get("brightness")
    if type(level) in (int, float) and 0 <= level <= 100:
        state["brightness"] = level
    # Jawaban untuk Phoenix, juga bila tidak ada yang berubah
    send("state", json.dumps(state))


client = mqtt.Client(mqtt.CallbackAPIVersion.VERSION2)
client.on_connect = on_connect
client.on_message = on_message
client.will_set(f"{TOPIC}/online", "0", qos=1, retain=True)
if USERNAME:
    client.username_pw_set(USERNAME, PASSWORD)
if TLS:
    client.tls_set()
client.connect(HOST, PORT)
client.loop_start()

try:
    while True:
        time.sleep(5)
        new = state["temperature"] + random.choice([-0.5, 0, 0.5])
        if new != state["temperature"]:
            state["temperature"] = new
            send("state", json.dumps(state))
except KeyboardInterrupt:
    send("online", "0").wait_for_publish(5)
    client.disconnect()
    client.loop_stop()
```

Selama program berjalan, minta perubahan seperti yang dilakukan Phoenix:

```bash
mosquitto_pub -h localhost -t devices/lamp-2/set -m '{"brightness": 40}'
```

Program mencetak permintaan itu, lalu mengirim `state` dengan `brightness` bernilai `40`.

Hentikan dengan `Ctrl+C` untuk mematikan lampu dengan benar. Tutup paksa prosesnya untuk melihat *last will* bekerja.

## Memeriksa Perangkat di Phoenix

1. Buka [[Docs/Modul Data/Table/Apa itu Table|Table]] yang memiliki [[Docs/Tipe Data/Column]] bertipe [[Docs/Tipe Data/Thing]]
2. Klik sel pada Column tersebut
3. Pilih Connection yang memakai broker perangkat Anda
4. Klik [[^button/empty|Find devices]], lalu pilih perangkat Anda. Anda juga dapat mengetik [[^field|Device ID]] secara langsung
5. Klik [[^button/empty|Save]]

[[^button/empty|Find devices]] hanya mendengarkan sebentar. Perangkat yang mengirim pesan dengan *retain* selalu ditemukan, sedangkan yang tidak hanya ditemukan bila kebetulan sedang mengirim.

### Mengubah Perangkat dari Phoenix

Properti dapat ditampilkan di Column lain pada [[Docs/Tipe Data/Row]] yang sama, dan Column itu dapat dipakai untuk mengubah perangkat.

1. Buka Table yang memiliki Column bertipe [[Docs/Tipe Data/Thing]]
2. Klik [[^button/edit|Edit]]
3. Pada Column yang akan mengikuti perangkat, ganti [[^field|Filled in by people]] menjadi [[^field|Follows]] diikuti nama Column Thing. Column ini harus bertipe [[Docs/Tipe Data/Number]], [[Docs/Tipe Data/Boolean]], [[Docs/Tipe Data/String]], atau [[Docs/Tipe Data/Text]]
4. Isi nama propertinya, misalnya `brightness`
5. Pilih cara kerjanya, lalu klik [[^button|Update]]

| Pilihan | Fungsi |
| --- | --- |
| [[^field|Read-only]] | Sel hanya diisi oleh perangkat. |
| [[^field|Two-way (changes the device)]] | Mengubah sel mengirim permintaan ke perangkat. Berlaku untuk pengguna yang boleh mengubah Table dan untuk [[Docs/Modul Logic/Flow/Apa itu Flow|Flow]]. |

### Status Perangkat

| Status | Arti |
| --- | --- |
| [[^field|Waiting for the device]] | Perangkat sudah ditautkan, tetapi belum memberi tanda hidup. Nilai yang disimpan broker mungkin sudah tampil. |
| [[^field|Online]] | Perangkat terhubung. |
| [[^field|Offline]] | Perangkat mengirim `0`, atau broker mengirim *last will*-nya. Nilai terakhir tetap tampil. |
| [[^field|No connection]] | Phoenix tidak terhubung ke broker, sehingga keadaan perangkat tidak diketahui. |

### Pesan Kesalahan

Bila ada pesan yang ditolak, alasannya tampil saat Anda membuka Thing dan pada halaman kerja Connection. Alasan itu hilang setelah pesan `info` atau `state` berikutnya diterima tanpa masalah.

| Yang tampil | Penyebab |
| --- | --- |
| `"brightness" is 250, which is outside of 0 to 100.` | Nilai melewati `min` atau `max` di `info`. |
| `"wifi" is not a property that this device introduced.` | Properti dikirim di `state`, tetapi tidak ada di `info`. |
| `"temperature" is not a number.` | Tipe nilai tidak sesuai, atau nilainya `null`. |
| `The property "power" needs a type: boolean, number, string.` | `type` tidak ditulis atau salah tulis. |
| `The device introduced itself without properties.` | `info` tidak memiliki `properties`, atau isinya kosong. |
| `The device sent a state that is not a JSON object.` | JSON rusak, atau isinya bukan objek. |
| `The device says whether it is online with something other than 1 or 0.` | Isi `online` tidak dikenali. |

Pesan berikut tampil bila perubahan dari Phoenix tidak berhasil:

| Yang tampil | Penyebab |
| --- | --- |
| `"temperature" of "Lampu Meja" can only be read.` | Properti tidak memiliki `"writable": true` di `info`. |
| `"Lampu Meja" is offline, so it can't be changed now.` | Perangkat sedang tidak terhubung ke broker. |
| `The device did not confirm this in 10 seconds.` | Perangkat tidak mendengarkan `set`, atau tidak mengirim `state` setelahnya. |
| `The device chose 40 instead of 43.` | Perangkat menerapkan nilai yang berbeda. |

## Praktik Terbaik

- **Selalu kirim `info`.** Tanpa `info`, Phoenix menebak tipe dari nilai yang diterima, dan satuan serta batasnya tidak diketahui.
- **Pakai nama properti yang jelas dan tetap**, misalnya `temperature`, bukan `t1`. Teks yang ramah bagi pengguna ditulis di `name`.
- **Isi `min` dan `max` sesuai kemampuan sensor**, agar pembacaan yang rusak tidak masuk ke riwayat.
- **Bulatkan nilai sensor** secukupnya, agar perubahan kecil yang tidak berarti tidak memenuhi riwayat.
- **Jangan menaruh rahasia di dalam pesan**, misalnya kata sandi Wi-Fi. Siapa pun yang dapat membaca topic di broker dapat melihat isinya.

## Batasan dan Catatan

- Perubahan yang dikirim Phoenix tidak dijamin sampai. Hanya `state` dari perangkat yang membuktikan bahwa nilainya sudah diterapkan.
- Impor data, [[Docs/Modul Interface/Form/Apa itu Form|Form]] publik, dan AI agent tidak dapat mengubah perangkat lewat Column yang mengikutinya.
- Satu perangkat memiliki paling banyak 50 properti, dengan tipe `boolean`, `number`, atau `string`.
- Nilai bertingkat seperti `{"sensor": {"temperature": 24}}` tidak didukung. Kirim sebagai `{"temperature": 24}`.
- Perangkat dengan format lain, misalnya Home Assistant *discovery*, belum dikenali secara otomatis.

## FAQ : Pertanyaan yang Sering Diajukan

>**faq**
>**Apakah perangkat harus dibuat khusus untuk Phoenix?**
>Tidak. Perangkat apa pun yang dapat mengirim pesan MQTT dengan topic dan isi seperti di halaman ini dapat dipakai.
>**Apakah saya boleh hanya mengirim `state`?**
>Boleh. Phoenix menebak tipe setiap nilai, tetapi satuan, batas, dan nama yang ramah tidak tersedia. Setiap pesan `state` yang baru juga menandai perangkat sebagai [[^field|Online]], tetapi tanpa `online` dan *last will*, perangkat tidak pernah menjadi [[^field|Offline]].
>**Apakah beberapa perangkat boleh memakai Device ID yang sama?**
>Tidak di bawah awalan yang sama, karena nilainya akan saling menimpa.
>**Bagaimana jika Phoenix sedang tidak terhubung ke broker?**
>Phoenix membaca pesan terakhir yang disimpan broker setelah terhubung kembali. Nilai yang sempat berubah di antaranya tidak tercatat di riwayat.
>**Apakah saya dapat menyalakan perangkat dari Phoenix?**
>Dapat, bila perangkat mendukung [[#Pesan set]] dan Column-nya diatur sebagai [[^field|Two-way (changes the device)]].
>**Bagaimana jika perangkat saya tidak mengirim `info`?**
>Phoenix tetap dapat mencoba mengubahnya, karena tidak diketahui apakah perangkat mendengarkan. Bila tidak ada jawaban, perubahan dianggap gagal.

<!--
  * [TODO] Tautkan kata Connection ke halaman komponennya setelah halaman itu ditulis (usulan: Docs/Modul Developer/Connection/Apa itu Connection).
-->

