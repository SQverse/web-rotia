# Website Roti A — Pontianak

Website studi kasus UMKM untuk mata kuliah **Pemrograman Web Dasar**.
Dibangun **hanya dengan HTML & CSS** (tanpa JavaScript).

**Kelompok:** Abid Syauqi Rabbani • Duta Pasha Febrian • Farel Martio

---

## Struktur

```
web-rotia/
├── index.html        # Beranda (hero, keunggulan, produk unggulan, video, CTA)
├── tentang.html      # Tentang: Profil + Sejarah/History + Nilai + Audio
├── produk.html       # Produk/Jasa: varian Rp1.000 & Rp1.500 + galeri
├── proses.html       # Proses bisnis: alur produksi, made-to-order, pre-order
├── lokasi.html       # Lokasi 9 cabang + peta + kontak
├── css/
│   └── style.css     # Satu stylesheet untuk semua halaman
├── assets/
│   ├── img/          # Foto (placeholder) + logo.svg + favicon.svg
│   ├── video/        # video-profil.mp4 (placeholder)
│   └── audio/        # audio-suasana.mp3 (placeholder)
└── docs/             # Profil usaha & requirement
```

## Pemenuhan kriteria tugas

| Kriteria | Status |
|---|---|
| Minimal 4 halaman `.html` | ✅ 5 halaman |
| Minimal 10 file foto | ✅ 19 foto |
| Minimal 1 audio + 1 video | ✅ 1 audio, 1 video |
| History | ✅ `tentang.html` (timeline) |
| Profil | ✅ `tentang.html` |
| Proses bisnis | ✅ `proses.html` |
| Produk/Jasa | ✅ `produk.html` |
| Lokasi | ✅ `lokasi.html` (peta + cabang) |
| Web Design Principle (warna, ukuran, tata letak) | ✅ design system konsisten, responsif |

## Cara melihat

Buka `index.html` langsung di browser (klik dua kali). Tidak perlu server.

## Mengganti foto / video / audio

Semua aset di folder `assets/` saat ini **placeholder**. Untuk mengganti dengan
foto/video asli: **timpa file dengan nama yang sama** (atau ubah `src` di HTML).
Lihat panduan lengkap di **`docs/PANDUAN_ASET.md`**.

## Hosting (gratis)

Karena situs statis (HTML/CSS saja), bisa di-hosting gratis di:

- **GitHub Pages** — push repo ini, aktifkan Pages dari branch `main`.
- **Netlify / Cloudflare Pages** — drag-and-drop folder ini.

Domain gratis bawaan (mis. `username.github.io`) sudah cukup untuk tugas;
bisa pasang domain kustom bila diperlukan.
