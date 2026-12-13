# Tema komunitas 2FA

**[Coba tema secara online](https://2fa-themes.pages.dev/)**

Repositori publik ini menampung tema komunitas [2FA](https://github.com/wuzf/2fa). Pembuat tema mengirimkan paket lengkap melalui pull request (PR). Setelah pengelola meninjau dan menggabungkan PR, pengguna dapat langsung memilih tema tersebut di versi 2FA yang mendukung katalog komunitas.

<!-- README_LANGUAGE_NAV_START -->

[English](../../README.md) · [简体中文](../zh-CN/README.md) · [繁體中文](../zh-TW/README.md) · [日本語](../ja/README.md) · [한국어](../ko/README.md) ·
[Deutsch](../de/README.md) · [Français](../fr/README.md) · [Español](../es/README.md) · [Português (Brasil)](../pt-BR/README.md) · [Italiano](../it/README.md) ·
[Русский](../ru/README.md) · [Türkçe](../tr/README.md) · **[Bahasa Indonesia](README.md)** · [Tiếng Việt](../vi/README.md) · [ไทย](../th/README.md)

<!-- README_LANGUAGE_NAV_END -->

Paket tema disimpan di repositori ini. Pembuat tema boleh mencantumkan alamat repositori pribadi sebagai referensi. Jika pembuat tema menghapus, mengganti nama, membatasi akses ke repositori, atau berhenti merawatnya, tema yang sudah diterima tetap tersedia di sini. Tema yang sudah terpasang juga tidak terpengaruh.

## Menggunakan tema

Di 2FA, buka **Pengaturan → Tampilan dan tema → Tema → Tema komunitas**. Pilih tema, lihat pratinjaunya, lalu terapkan. Fitur tema tersedia mulai 2FA 2.0.0. Perbarui 2FA terlebih dahulu jika Anda menggunakan versi yang lebih lama. Jika katalog sementara tidak dapat diakses, unduh `themes/<manifest.id>/2fa-theme.zip` lalu impor berkas tersebut melalui **Tampilan dan tema**.

Anda dapat mengimpor tema pribadi dari berkas atau URL repositori sendiri tanpa memublikasikannya di katalog.

Untuk membuat tema sendiri, mulailah dengan templat [wuzf/2fa-theme-template](https://github.com/wuzf/2fa-theme-template). Format dan antarmuka dijelaskan dalam panduan [Tema kustom](https://github.com/wuzf/2fa/blob/main/docs/THEMES.md) dan [Tema untuk seluruh antarmuka dan SDK](https://github.com/wuzf/2fa/blob/main/docs/THEME_APP_SDK.md) di proyek utama. Kedua panduan tersebut berbahasa Mandarin.

## Mengirim dan memperbarui tema

Baca [panduan kontribusi](../../CONTRIBUTING.md) (dalam bahasa Mandarin) untuk langkah lengkapnya. Simpan hanya berkas versi terkini di setiap direktori tema.

```text
themes/<manifest.id>/
├── 2fa-theme.zip   Paket tema lengkap yang siap dipasang
├── theme.json      ID lisensi dan URL repositori pembuat tema (opsional)
└── LICENSE         Teks lengkap lisensi asli
```

Untuk memperbarui tema, ganti berkas ZIP di direktori yang sama dan buat ulang `catalog.json`. Jangan tambahkan direktori bernama nomor versi, ZIP versi lama, submodul, atau penunjuk Git LFS. Pengelola menggunakan riwayat Git untuk meninjau perubahan. Katalog aplikasi hanya menampilkan versi terkini.

Nama, pembuat, deskripsi, versi, ID paket, ukuran, dan hash SHA-256 dalam `catalog.json` diperoleh langsung dari berkas ZIP. Aplikasi mengunduh paket dari repositori ini. Aplikasi tidak mengakses repositori pembuat tema yang tercantum dalam metadata atau menjalankan skrip build pembuat tema di server.

## Pemeriksaan repositori

Jalankan perintah berikut dengan Node.js 22 atau versi yang lebih baru.

```sh
npm ci --ignore-scripts
npm run catalog
npm run check
npm test
```

CI menggunakan `pull_request_target` untuk menjalankan alur kerja dari cabang tujuan. Validator dan dependensinya diambil dari commit yang menjadi dasar PR di cabang tujuan. Cabang yang diajukan hanya dibaca sebagai data. Validator membandingkan setiap berkas dengan struktur direktori tepercaya dari commit dasar. PR tema biasa hanya boleh mengubah `themes/**` dan `catalog.json`. Pemeriksaan gagal jika PR menambah, mengubah, atau menghapus alur kerja, validator, pengujian, manifes dependensi, dokumentasi, atau berkas lain. Tautan dan direktori `node_modules` dalam kiriman juga ditolak. Berkas `.gitignore` dari cabang yang diajukan tidak memengaruhi cakupan pemeriksaan.

Validator juga memeriksa format berkas, daftar aset, hash, kecocokan nama direktori dengan ID tema, lisensi, dan konsistensi katalog. Alur kerja hanya memiliki izin `contents: read`. Alur kerja tidak membaca rahasia, menjalankan JavaScript atau skrip instalasi dari cabang yang diajukan, memasang dependensi dari repositori pembuat tema, maupun menggabungkan PR secara otomatis. Pengelola tetap meninjau fungsi, tampilan, hak penggunaan aset pihak ketiga, dan perilaku tema saat dijalankan.

Kode alat di repositori ini menggunakan lisensi [MIT](../../LICENSE). Setiap tema mengikuti lisensi dalam direktori dan paketnya. Fon, gambar, dan aset pihak ketiga lainnya tetap menggunakan lisensi aslinya.
