# Kopi Sudut Kota - Company Profile Kedai Kopi

Tugas pembuatan website *company profile* kedai kopi satu halaman (*One Page Website*) menggunakan kerangka kerja Bootstrap 5, CSS kustom, dan JavaScript dengan tema warna cokelat espresso, krem, dan aksen terakota.

---

## Ringkasan Pengerjaan

Website *Kopi Sudut Kota* dirancang dalam bentuk *One Page Website* menggunakan Bootstrap 5 dengan identitas visual bernuansa kedai kopi yang hangat. Komponen yang diimplementasikan meliputi navbar *sticky* responsif dengan *hamburger toggle*, hero section, alert informasi penyajian, tiga kartu ringkasan, enam kartu menu dengan filter kategori, modal konfirmasi pesanan, formulir pemesanan dengan validasi, serta footer dengan navigasi. Styling eksternal menggunakan CSS Variables untuk menjaga konsistensi warna, tipografi, radius, dan bayangan, serta dilengkapi fitur aksesibilitas seperti *skip link*, indikator fokus keyboard, target sentuh minimal 44px, dan dukungan *reduced motion*.

Selama proses perancangan, kendala yang dihadapi adalah menjaga tinggi kartu menu dan ukuran gambar tetap seragam saat panjang deskripsi berbeda, serta warna bawaan Bootstrap yang kurang mencerminkan identitas kedai kopi. Selain itu, data dari kartu menu dan formulir perlu ditampilkan secara dinamis pada satu modal konfirmasi yang sama.

Solusi yang diterapkan adalah menggunakan `h-100`, `d-flex flex-column`, dan `mt-auto` agar tinggi kartu proporsional dan tombol sejajar di bagian bawah, serta membungkus gambar dalam `.card-img-frame` dengan `aspect-ratio: 4 / 3` dan `object-fit: cover`. Untuk identitas visual, variabel Bootstrap di-*override* dan kelas kustom ditambahkan pada tombol, navbar, kartu, dan modal. Untuk interaktivitas, JavaScript mengisi isi modal sesuai sumber pesanan, dengan `bootstrap.bundle.min.js` dipanggil sebelum script kustom. Hasil akhirnya adalah antarmuka yang bersih, fungsional, dan responsif: kartu menu tampil 1 kolom di mobile, 2 kolom di tablet, dan 3 kolom di desktop.

---

## Checklist Kelengkapan Komponen

| No | Komponen Wajib | Implementasi pada Kode | Keterangan |
|---|---|---|---|
| 1 | Navbar Responsif | `<nav class="navbar navbar-expand-lg ...">` | Collapse ke hamburger menu di bawah breakpoint `lg` |
| 2 | Hero Section | `<section id="beranda" class="hero-section">` | Headline utama + 2 tombol call-to-action |
| 3 | Minimal 3 Card | 3 `.stat-card` dan 6 `.menu-card` | Ringkasan sajian dan daftar menu |
| 4 | Minimal 1 Alert | `.alert.custom-alert.alert-dismissible` | Info penyajian harian yang bisa ditutup |
| 5 | Minimal 1 Modal | Modal konfirmasi (`#modalKonfirmasi`) | Menampilkan detail pesanan sebelum dikonfirmasi |
| 6 | Form Kontak | `#form-pemesanan` | Input nama, email, menu, jumlah porsi, dan catatan |
| 7 | Footer | `<footer class="site-footer">` | Nama usaha, nama penyusun, dan navigasi |
| 8 | Custom CSS | `css/style.css` | Branding warna, tipografi, dan hover effect |

---

## Fitur Interaktif

- **Filter Menu**: Menampilkan semua menu, kategori Kopi, atau Non-Kopi & Pastry.
- **Pesan dari Kartu**: Tombol pesan membuka modal dan otomatis memilih menu tersebut di formulir.
- **Validasi Form**: Kolom wajib diperiksa sebelum modal konfirmasi muncul.
- **Notifikasi Konfirmasi**: Ringkasan pesanan tampil di atas formulir setelah dikonfirmasi (simulasi, belum terhubung ke server).

---

## Struktur Folder Project

```text
kopi-sudut-kota/
│
├── index.html        # File HTML utama (struktur, komponen Bootstrap, & JavaScript)
├── README.md         # Dokumentasi ringkasan dan panduan tugas
└── css/
    └── style.css     # Custom CSS eksternal (variabel warna, layout, efek hover)
```

---

## Teknologi yang Digunakan

- **HTML5**: Semantik struktur website.
- **Bootstrap 5.3.3**: Grid system, layout responsif, dan komponen UI interaktif.
- **Custom CSS3**: CSS Variables, palet warna, tipografi, dan transisi visual.
- **JavaScript**: Filter menu, validasi formulir, dan pengisian modal konfirmasi.
- **Google Fonts**: Fraunces (judul) dan Plus Jakarta Sans (teks).

---

## Informasi Mahasiswa

- **Nama:** Saka Laksmana Harimurti
- **NPM:** 4525210067