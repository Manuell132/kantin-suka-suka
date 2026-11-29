# Kantin Suka-Suka

Kantin Suka Suka adalah kantin fiktif yang berasal dari ide kelompok 1 untuk projek SAS PWD. Website kantin ini dibuat dengan HTML 5, CSS, VS Code serta Git dan Github tanpa menggunakan JavaScript yang dibuat sekreatif dan semenarik mungkin. Nama Kantin Suka-Suka ini awalnya terlintas oleh pikiran Valentino dan berujung digunakan dalam projek ini.

---

## Lembar Konsep Usaha

- **Jenis Usaha & Ciri Khas:** Kantin sekolah dengan ciri khas nuansa dapur yang hangat, pilihan makanan berat, minuman, dan camilan terjangkau, serta layanan yang tertib dan ramah untuk warga sekolah.
- **Lokasi & Tahun Berdiri (Fiktif):** Jl. Sukacita Sejahtera 2 No.5 (SMK Kristen Sejahtera), berdiri tahun 2026, jam buka 06.30 - 16.00 WIB
- **Anggota Pembuat:** Manuel J. F., Valentino V. L., Kevan T. Y. A.
- **Target Pelanggan:** Seluruh warga sekolah dan tamu sekolah
- **Tiga Warna Utama:** Jingga, Krem, dan Coklat  
   **Alasan Memilihnya:** Karena kombinasi 3 warna ini menghadirkan nuansa dapur dan area makan yang hangat, akrab, serta nyaman dipandang seperti suasana masakan rumahan di kantin

---

## Anggota Kelompok & Pembagian Halaman

- **Manuel J. F. (Anggota 1):** Halaman Beranda `index.html`, halaman kontak `pages/contact.html`, mengatur gaya universal `styles/global.css`, serta dokumentasi `README.md`.
- **Kevan T. Y. A. (Anggota 2):** Halaman daftar menu `pages/products.html`.
- **Valentino V. L. (Anggota 3):** Halaman tentang kami `pages/about.html` dan halaman galeri `pages/gallery.html`

---

## Fitur & Halaman

- **Beranda (`index.html`):** Halaman utama (*landing page*) yang memperkenalkan Kantin Suka-Suka, menampilkan cuplikan menu unggulan, serta menyediakan akses cepat ke seluruh halaman.
- **Tentang Kami (`pages/about.html`):** Menyajikan profil singkat, latar belakang, visi misi, serta nilai pelayanan Kantin Suka-Suka.
- **Produk / Menu (`pages/products.html`):** Menampilkan daftar lengkap makanan dan minuman yang tersedia di kantin beserta deskripsi dan kategori menunya.
- **Harga dan Paket (`pages/pricing.html`):** Memuat rincian harga menu satuan, paket hemat, serta penawaran spesial untuk pelanggan.
- **Galeri (`pages/gallery.html`):** Menampilkan dokumentasi foto suasana kantin, penyajian hidangan, dan aktivitas di Kantin Suka-Suka.
- **Kontak (`pages/contact.html`):** Menyediakan informasi lokasi, jam operasional, formulir pesan, serta daftar pertanyaan yang sering diajukan (FAQ).
- **Kios (`pages/stalls.html`):** Menampilkan daftar kios atau stan makanan yang beroperasi di dalam Kantin Suka-Suka beserta informasi menu utamanya.

---

## Cara Menjalankan Website

Lihat hasil tampilan dari website yang dibuat dengan membuka [index.html](index.html) menggunakan browser.

---

## Struktur Folder

```text
kantin-suka-suka/
├── index.html
├── README.md
├── assets/
│   ├── fonts/
│   │   └── .gitkeep
│   └── images/
│       ├── logo/
│       │   ├── .gitkeep
│       │   └── company-logo-image.png
│       ├── hero/
│       │   ├── .gitkeep
│       │   └── hero-meals.jpg
│       ├── about/
│       │   ├── .gitkeep
│       │   ├── canteen-atmosphere.jpg
│       │   └── canteen-facillities.jpg
│       ├── products/
│       │   ├── .gitkeep
│       │   ├── chicken-noodles-image.jpeg
│       │   ├── chips-image.jpg
│       │   ├── fried-food-image.jpg
│       │   ├── fried-rice-image.jpeg
│       │   ├── ice-orange-image.jpg
│       │   ├── ice-tea-image.jpg
│       │   ├── meat-balls.jpg
│       │   ├── toast-image.jpg
│       │   └── water-minerale-image.jpg
│       └── gallery/
│           ├── .gitkeep
│           ├── canteen-facillities.jpg
│           ├── canteen.jpg
│           ├── chef.jpg
│           ├── ice-orange.jpg
│           ├── kitchen.jpg
│           └── menu-favorite.jpeg
├── pages/
│   ├── about.html
│   ├── contact.html
│   ├── gallery.html
│   ├── pricing.html
│   └── products.html
└── styles/
    └── global.css
    ├── index.css
    ├── about.css
    ├── products.css
    ├── pricing.css
    ├── gallery.css
    └── contact.css
```


---

## Catatan Proses & Kendala

### Kendala dan Solusi

| No  | Kendala                                                                                                                                                                                            | Solusi                                                                                                                                                                                                             |
| :-- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | Terjadi _merge conflict_ pada _navbar_ di `pages/contact.html` saat menggabungkan _branch_ fitur ke `main` karena penambahan tautan navigasi baru (`Kios`) berbenturan dengan isi _branch_ target. | Menyelesaikan konflik langsung melalui _conflict resolver_, memilih perubahan terbaru yang mempertahankan tautan navigasi dan struktur tag yang tepat, lalu melakukan _commit merge_ sebelum _merge pull request_. |

### Catatan Penggunaan AI

Kami menggunakan AI untuk membuat format universal untuk semua halaman seperti header, sidebar, dan footer agar semua halaman terjamin konsistensinya. Selain itu kami juga menggunakan AI untuk melihat template yang dia pakai dalam CSS yang menjadi inspirasi bagi kami untuk mendesain halaman website yang menarik.

---

## Refleksi Tiap Anggota

- **Manuel J. F.:** Menurut saya, hal yang paling sulit adalah ketika ingin memikirkan ide untuk membuat website Beranda serta bagaimana isi dari footer. Sehingga saya mencoba melihat-lihat di website lain untuk mencari referensi. Dari situ saya belajar bagaimana membuat halaman beranda yang menarik serta isi dari footer yang menjadikan halaman beranda mirip seperti website umumnya.
- **Kevan T. Y. A.:** Bagian tersulit bagi saya adalah mengatur jarak kolom tabel agar tidak berdempetan serta menyelaraskan gaya CSS dengan halaman lain. Dari proses ini, saya belajar mengatur layout dan spasi tabel pada HTML/CSS serta bekerja sama dalam tim.
- **Valentino V. L.:** Bagian yang menurut saya paling sulit adalah bagian menghias galeri.html dan css nya. Saya harus memikirkan konsep yang sesuai untuk memuat fotonya agar terlihat rapi dan bagus. Saya mempelajari tentang cara membuat website sederhana bersama sama.
