# PANTAU

App PWA untuk **PANTAU - Sistem Pemantauan Projek BPKj Pulau Pinang** (Jabatan Kesihatan Negeri Pulau Pinang).

Repo ini hanya mengandungi halaman pelancar yang dipasang sebagai ikon app di telefon. Sistem sebenar (data, log masuk dan modul) berjalan di Google Apps Script dalam akaun MOH.

- `index.html`: halaman pelancar. Bila dibuka dari ikon di skrin utama, ia terus membuka sistem. Bila dibuka dalam pelayar, ia menunjukkan cara memasang app.
- `manifest.json`, `sw.js`: tetapan PWA dan service worker (simpan halaman pelancar dan ikon sahaja, tiada data).
- Ikon: `icon.svg`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png`, `favicon-32.png`.

Jika URL deployment Apps Script berubah, kemas kini `APP_URL` dalam `index.html`.

Dihoskan melalui GitHub Pages (Settings > Pages > Deploy from a branch > `main` / root).
