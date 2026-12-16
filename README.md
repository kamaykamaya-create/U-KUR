# U-Kur — UMKM Siap KUR (PWA)

Aplikasi Rapor Kelayakan Usaha & Persiapan Pengajuan Kredit Usaha Rakyat (KUR) untuk UMKM dan Koperasi Desa/Kelurahan Merah Putih.

## Isi Paket Repositori
- `index.html` — Aplikasi utama U-Kur (offline-first).
- `manifest.webmanifest` — Konfigurasi instalasi Progressive Web App (PWA).
- `sw.js` — Service Worker untuk penyimpanan cache offline penuh.
- `icons/` — Paket ikon resmi U-Kur (`favicon-32.png`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`).
- `.github/workflows/deploy-pages.yml` — GitHub Actions untuk auto-ekstrak & otomatis publish ke GitHub Pages (`https://`).
- `.nojekyll` — Memastikan seluruh aset PWA dimuat tanpa filter Jekyll.

## Cara Aktivasi GitHub Pages (HTTPS)
1. Ekstrak dan upload isi ZIP ini ke repositori utama GitHub Anda (branch `main`).
2. Masuk ke menu **Settings** > **Pages** di repositori GitHub Anda.
3. Pada bagian **Build and deployment** > **Source**, pilih **GitHub Actions**.
4. Tunggu sekitar 30–60 detik di tab **Actions** hingga status centang hijau, lalu URL `https://<username>.github.io/<nama-repo>/` siap dibuka dan di-install sebagai aplikasi PWA di HP.
