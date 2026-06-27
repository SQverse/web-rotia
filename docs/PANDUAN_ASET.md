# Panduan Mengganti Foto, Video & Audio

Semua file di `assets/` saat ini adalah **placeholder** (gambar/teks sementara).
Ganti dengan file asli hasil pemotretan. **Cara termudah: timpa file lama dengan
file baru bernama persis sama** — HTML tidak perlu diubah.

> Tips: simpan foto asli dengan ekstensi `.jpg`. Ukuran ideal foto produk
> persegi (mis. 1000×1000), foto hero melebar (mis. 1600×900). Kompres dulu
> (mis. di squoosh.app) agar website ringan.

## Daftar foto (folder `assets/img/`)

### Hero (gambar lebar di atas tiap halaman)
| Nama file | Isi foto yang disarankan |
|---|---|
| `hero-home.jpg` | Etalase / display roti yang menggugah selera |
| `hero-tentang.jpg` | Suasana gerai / pemilik usaha |
| `hero-produk.jpg` | Aneka roti tertata rapi |
| `hero-proses.jpg` | Proses pembuatan / oles roti |
| `hero-lokasi.jpg` | Tampak depan gerai |

### Produk (persegi)
| Nama file | Isi |
|---|---|
| `produk-keju-coklat.jpg` | Roti varian Keju Coklat |
| `produk-kacang.jpg` | Roti varian Kacang |
| `produk-srikaya.jpg` | Roti varian Srikaya |
| `produk-tiramisu.jpg` | Roti varian Tiramisu |
| `produk-durian.jpg` | Roti varian Durian |
| `produk-greentea.jpg` | Roti varian Greentea / Blueberry |
| `produk-coklat-crunchy.jpg` | Roti varian Coklat Crunchy |
| `produk-abon.jpg` | Roti varian Abon |

### Suasana & proses
| Nama file | Isi |
|---|---|
| `proses-olesan.jpg` | Tangan mengoles topping (made to order) |
| `proses-bahan.jpg` | Bahan baku / pengiriman harian |
| `toko-serdam.jpg` | Gerai cabang Serdam |
| `suasana-antri.jpg` | Pelanggan / antrian di gerai |
| `tentang-tim.jpg` | Pemilik / tim Roti A |
| `lokasi-map.jpg` | (opsional) foto lokasi; peta utama pakai Google Maps embed |

> Foto wajib minimal 10 — saat ini disediakan 19 slot, pilih & ganti yang
> paling bagus. Slot yang tidak dipakai boleh dibiarkan (tetap tampil sebagai
> placeholder) atau hapus referensinya di HTML.

## Video (folder `assets/video/`)
- `video-profil.mp4` — video profil usaha (mis. cuplikan gerai, proses, testimoni).
  Tampil di **Beranda** (`index.html`). Format `.mp4` (H.264) agar didukung semua browser.

## Audio / Backsound (folder `assets/audio/`)
- `backsound.mp3` — **lagu backsound toko** yang main otomatis (autoplay + loop) di
  semua halaman, lewat player melayang di pojok kanan bawah. Ganti file ini dengan
  lagu pilihanmu (nama tetap `backsound.mp3`).

> **Catatan autoplay:** browser modern (Chrome/Firefox/Safari) sering **memblokir
> autoplay bersuara** sebelum user mengklik halaman — ini kebijakan browser, tak bisa
> ditembus dengan HTML/CSS saja. Bila diblokir, musik mulai setelah pengunjung menekan
> tombol play pada player. Selain itu, karena situs multi-halaman tanpa JS, lagu
> **mulai ulang setiap pindah halaman**.

## Logo
- `logo.svg` dan `favicon.svg` sudah dibuat (vektor). Ganti bila ada logo resmi.

## Bagian teks yang perlu dicek tim
- **Sejarah** di `tentang.html`: sesuaikan tahun/tanggal pendirian dengan data resmi.
- **Alamat cabang** di `lokasi.html`: lengkapi alamat detail tiap cabang.
- **Kontak/WhatsApp**: tambahkan nomor bila ada (saat ini mengarah ke media sosial).
