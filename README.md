# Sicepos

Aplikasi web video pendek bergaya mobile, dibuat dengan HTML, CSS, dan JavaScript tanpa build tools atau dependensi.

## Menjalankan

Buka `index.html` di browser, atau jalankan server lokal:

```sh
python3 -m http.server 8000
```

Lalu buka `http://localhost:8000`.

## Fitur demo

- Feed video, pencarian, filter populer, dan jadwal
- Unggah video URL atau file kecil, status, suka, favorit, komentar, dan edit profil
- Chat demo, pratinjau kamera, serta berbagi tautan aplikasi
- Preferensi dan konten demo disimpan di `localStorage` browser

Ini adalah prototipe frontend: akun, konten, chat, jadwal, dan siaran tidak disinkronkan antarperangkat. Video file disimpan pada browser yang digunakan; gunakan URL video publik bila video harus dapat dilihat oleh pengunjung lain.

## Publikasi

Aplikasi dipublikasikan melalui GitHub Pages:

https://muhammadthoriqalbasa-debug.github.io/sicepos.com/
