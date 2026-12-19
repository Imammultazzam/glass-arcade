# GlassArcade — Portal Game Liquid Glass 3D

Paket siap upload untuk **GitHub Pages**, **Netlify**, **Vercel**, atau **Cloudflare Pages**.

## Struktur Folder
- `index.html` — Halaman utama **GlassArcade** (latar belakang 3D *liquid glass* dengan Three.js)
- `games.json` — Daftar game yang dibaca otomatis oleh `index.html`
- `games/voxel-dash.html` — File game **Voxel Dash** (terpisah agar loading cepat & mudah di-update)

## Cara Deploy (Gratis & Auto-Update)
1. Buat repositori publik baru di [GitHub](https://github.com/new), misalnya `glass-arcade`.
2. Upload semua file dan folder di dalam arsip ini (`index.html`, `games.json`, `README.md`, dan folder `games/`) ke repositori tersebut.
3. Aktifkan **GitHub Pages**:
   - Buka **Settings → Pages**
   - Pada *Branch*, pilih `main` lalu `/ (root)` → klik **Save**.
   - Tunggu ~1 menit, kamu akan mendapat URL publik HTTPS (misalnya `https://username.github.io/glass-arcade/`).
4. *(Opsional)* Sematkan URL tersebut di **Google Sites**:
   - Pilih **Sisipkan (Insert) → Sematkan (Embed) → Dengan URL**, tempel link GitHub Pages, lalu pilih **Seluruh halaman (Whole page)**.

## Cara Update atau Tambah Game Nanti
- **Update game lama:** cukup timpa file di `games/` (misalnya `games/voxel-dash.html`) di GitHub. Website & Google Sites otomatis ter-update.
- **Tambah game baru:** upload file baru ke folder `games/` (misalnya `games/neon-drift.html`), lalu ubah `"status": "coming_soon"` menjadi `"active"` dan isi `"url": "games/neon-drift.html"` di `games.json`.
