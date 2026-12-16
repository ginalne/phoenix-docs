---
    status: draft
    title: "Membuat Akun Ginalne"
    description: "Cara membuat akun Ginalne dari awal, mengonfirmasi email, lalu memakainya untuk masuk ke Phoenix."
    pageDecoration:
      icon: x
      tree:
        priority: 10
    tags:
      draft
---
# Membuat Akun Ginalne

>**note** Phoenix memakai akun Ginalne untuk masuk. Anda tidak perlu membuat akun terpisah di Phoenix.

Halaman ini memandu Anda sejak belum memiliki akun sampai masuk ke Phoenix untuk pertama kali. Jika sudah memiliki akun Ginalne, lanjutkan ke [[#Langkah 3: Masuk ke Phoenix]].

## Yang Perlu Disiapkan

- Alamat email yang aktif, karena tautan konfirmasi dikirim ke sana.
- Username yang belum dipakai orang lain.

## Langkah 1: Mendaftar di Ginalne

![[Docs/Inisialisasi/formulir-pendaftaran-ginalne.png|Formulir pendaftaran akun Ginalne]]

1. Buka [halaman pendaftaran Ginalne](https://ginalne.com/join).
2. Isi [[^field|Username]] dan [[^field|Email]].
3. Isi [[^field|Password]], lalu ulangi di [[^field|Re-Password]].
4. Baca [EULA](https://ginalne.com/legal/eula) dan [Policy Rules](https://ginalne.com/legal/policy), lalu centang persetujuannya.
5. Klik [[^button|Register]].

| Isian | Aturan |
| --- | --- |
| [[^field|Username]] | 6 sampai 16 karakter: huruf kecil, angka, garis bawah, dan tanda hubung. |
| [[^field|Password]] | 8 sampai 24 karakter. |

Username tidak boleh diawali angka atau garis bawah, tidak boleh diakhiri garis bawah, dan tidak boleh memuat dua garis bawah berurutan.

>**warning** Pilih username dengan teliti
> Username tidak dapat diubah dari halaman akun setelah terdaftar. Username tampil di Ginalne dan di [[Docs/Dasar/Antarmuka#Bilah Navigasi|bilah navigasi]] Phoenix, jadi pakai nama yang mudah dikenali rekan tim Anda.

## Langkah 2: Mengonfirmasi Email

Setelah mendaftar, halaman [[^field|Email Verification Sent]] tampil dan Ginalne mengirim email konfirmasi.

1. Buka email dari Ginalne. Periksa juga folder spam.
2. Klik tautan konfirmasinya.
3. Tunggu sampai muncul tulisan [[^field|Your email has been successfully verified!]]
4. Tutup halaman tersebut, lalu lanjutkan ke [[#Langkah 3: Masuk ke Phoenix]].

>**note** Mendaftar lewat tombol di Phoenix
> Jika Anda membuka Ginalne dari tombol [[^button|Log in to Ginalne]] di Phoenix lalu mendaftar, Anda langsung kembali ke Phoenix tanpa melihat halaman [[^field|Email Verification Sent]]. Email tetap perlu dikonfirmasi lewat langkah di atas.

### Email Tidak Masuk

1. Di halaman [[^field|Email Verification Sent]], klik [[^field|I didn't receive an email for verification]].
2. Klik [[^button|Resend Email]]. Halaman masuk akan tampil.
3. Isi [[^field|Username/Email]] dan [[^field|Password]], lalu klik [[^button|Log In]]. Email baru dikirim setelah Anda masuk.

Jika halaman [[^field|Email Verification Sent]] sudah tertutup, masuk lewat [halaman masuk Ginalne](https://ginalne.com/login) untuk menampilkannya kembali.

## Langkah 3: Masuk ke Phoenix

![[Docs/Inisialisasi/tombol-masuk-phoenix.png|Tombol masuk di halaman utama Phoenix]]

1. Buka [halaman utama Phoenix](https://phoenix.ginalne.com) di browser yang sama. Biasanya Anda sudah langsung masuk.
2. Jika tombol [[^button|Log in to Ginalne]] masih tampil, klik tombol tersebut.
3. Isi [[^field|Username/Email]] dan [[^field|Password]], lalu klik [[^button|Log In]]. Anda akan kembali ke Phoenix.

>**success** Akun Anda siap dipakai
> Phoenix menyapa Anda dengan nama akun dan menampilkan [[^field|Your Pro List]]. Pada akun baru, daftarnya masih bertuliskan [[^field|You have no Pro]] karena Anda belum memiliki [[Docs/Dasar/Apa itu Pro|Pro]] yang terhubung ke Phoenix.

## Langkah Selanjutnya

Lanjutkan ke [[Docs/Inisialisasi/2 - Membuat Pro|Membuat Pro]]. Seluruh tahap sebelum Anda dapat mulai membangun dirangkum di [[Docs/Persyaratan#Inisialisasi|Persyaratan]].

## FAQ : Pertanyaan yang Sering Diajukan

> **faq**
> **Tombol [[^button|I've verified it.]] atau [[^button|To Login]] tidak membuka halaman lain. Apa yang harus saya lakukan?**
> Abaikan tombolnya. Selama tulisan [[^field|Your email has been successfully verified!]] sudah muncul, email Anda telah dikonfirmasi dan Anda dapat langsung [[#Langkah 3: Masuk ke Phoenix|masuk ke Phoenix]].
> **Dapatkah saya mendaftar dengan akun Google atau Facebook?**
> Daftar lewat [[#Langkah 1: Mendaftar di Ginalne|formulir pendaftaran]] terlebih dahulu. Akun Google atau Facebook dapat dipakai untuk masuk setelah terhubung dengan akun Ginalne Anda.
> **Saya lupa password. Bagaimana cara masuk?**
> Di [halaman masuk Ginalne](https://ginalne.com/login), klik [[^field|Forgot your password? Click Here]] lalu ikuti petunjuknya.
> **Bagaimana cara mengganti nama dan avatar saya di Phoenix?**
> Keduanya diambil dari profil Ginalne. Buka profil Anda di Ginalne, klik [[^button|Edit Profile]], lalu simpan perubahannya. Phoenix memperbaruinya ketika Anda masuk kembali.

<!--
  * [TODO] Pendaftaran, konfirmasi email, dan masuk ke Phoenix sudah dicoba dengan akun baru di Ginalne versi baru yang belum rilis. Coba juga di situs yang sudah rilis, dan coba Resend Email yang belum pernah dicoba.
  * [TODO] Di versi baru, tombol I've verified it. membuka halaman Welcome to Ginalne untuk mengisi Avatar, Name, dan Bio. Setelah versi itu rilis, hapus pertanyaan pertama di FAQ, tambahkan pengisian profil setelah [[#Langkah 2: Mengonfirmasi Email]], dan periksa ulang catatan "Mendaftar lewat tombol di Phoenix".
  * [TODO] Rilis kelima halaman Inisialisasi bersama Dasar/Apa itu Pro, karena semuanya saling menautkan dan masih draft.
  * [TODO] Tambahkan cara masuk dari aplikasi seluler (tombol Login on Ginalne) setelah alurnya dicoba.
  * [TODO] Perbarui gambar formulir setelah Ginalne versi baru rilis, dan tambahkan cara bergabung lewat undangan email yang tersedia di versi tersebut.
-->
