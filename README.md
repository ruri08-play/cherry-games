# Cherry Games — Cherry mini app

Tiga game santai bertema buah dalam satu halaman (Teka-Teki Silang buah,
Puzzle Geser 1–8, Merge Buah 2048), diintegrasikan sebagai Cherry mini
app. Game ini **gratis, tanpa backend, tanpa transaksi, tanpa pembayaran,
tanpa dompet** — tidak ada uang yang bergerak di sini.

- App ID: `f092af52-7adf-4d93-8fc1-eefc9d45562e`
- Project ID: `app_66c6828562e8`
- Live: https://ruri08-play.github.io/cherry-games/
- Domain proof: https://ruri08-play.github.io/.well-known/cherry-app.json

## Struktur

- `app/` — sumber Vite (entry `app/index.html`, integrasi Cherry di
  `app/src/main.ts`, file publik di `app/public/`).
- `dist/` — hasil build (diabaikan git, hanya staging).
- Repo root — berisi **situs yang sudah di-build** (`index.html`, `assets/`,
  `.well-known/`, `.nojekyll`) supaya GitHub Pages (source: branch `main`,
  path `/`) bisa langsung menyajikannya.
- `transform.py` — skrip yang mengubah ekspor game asli
  (`~/workspace/your_files/puzzle/puzzle.html`)
  menjadi `app/index.html` (hanya penambahan Cherry; skrip game
  diverifikasi tetap byte-identical lewat sha256).

## Deploy ulang

```bash
npm run build        # -> dist/
cp -r dist/. .       # salin hasil build ke repo root
git add -A && git commit -m "..." && git push
```

GitHub Pages menerbitkan ulang otomatis dalam 1–2 menit.

## Integrasi Cherry (ringkas)

- `isInsideCherry()` + `CherryMiniApp.init()` — sapaan pengguna yang
  sudah masuk (nama/avatar dari launch token, hanya untuk tampilan).
- `readCherryDisplayContext()` + `applyCherryContextToDocument()` —
  locale / colorScheme / safeArea Cherry menggerakkan tema & bahasa
  chrome (konten game tetap Bahasa Indonesia).
- Negara yang diblokir (CU, IR, KP, SD) — pemeriksaan IP best-effort
  setelah first paint, fail-open.
- Syarat Layanan & Kebijakan Privasi Cherry ditautkan di footer.
- **Tidak ada backend**: `backend_verifies_token` tidak berlaku untuk
  aplikasi statis ini. Kalau pembayaran ditambahkan suatu hari nanti,
  backend yang memverifikasi launch token (`verifyLaunchToken`, aud +
  app_id = App ID di atas) wajib dibuat dulu.
- **Tidak ada transaksi**: tidak ada label transaksi, tidak ada
  reference key — tidak ada yang ditandatangani.
- Header `frame-ancestors` ada di `vercel.json` (Vercel) dan `_headers`
  (Cloudflare Pages) untuk host berikutnya. GitHub Pages tidak bisa
  mengirim header kustom — framing di sana tidak dibatasi secara
  default, jadi aplikasi tetap bisa dimuat di frame Cherry (portal
  menampilkannya sebagai peringatan saja, bukan kegagalan).
- Bukti domain (`.well-known/cherry-app.json`) tinggal di root origin
  `ruri08-play.github.io` (repo `ruri08-play/ruri08-play.github.io`),
  karena portal mengeceknya di root origin, bukan di bawah path proyek.
  Satu origin hanya untuk satu aplikasi — jangan deploy aplikasi Cherry
  lain ke origin ini.
