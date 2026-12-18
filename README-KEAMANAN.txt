# KampusKu — Website/PWA

## Deploy ke GitHub Pages
1. Upload seluruh isi folder ini ke root repository GitHub (bukan folder di dalam folder).
2. Pastikan `index.html`, `manifest.json`, `service-worker.js`, ikon, dan `_headers` berada sejajar.
3. Buka Settings → Pages.
4. Pilih Deploy from a branch → `main` → `/(root)` → Save.
5. Tunggu GitHub Pages selesai menerbitkan situs, lalu buka alamat Pages melalui Chrome.
6. Di Chrome Android pilih menu ⋮ → Tambahkan ke layar utama / Install app.

## Catatan keamanan penting
- Website ini adalah PWA statis. Data akun, jadwal, tugas, profil, dan catatan disimpan di penyimpanan browser perangkat (localStorage/IndexedDB), bukan database server. Tidak ada login atau sinkronisasi akun.
- Jangan masukkan kata sandi, nomor rekening, atau data sangat rahasia. Gunakan kunci layar perangkat dan jangan meminjamkan perangkat dalam keadaan terbuka.
- File `_headers` memberi header keamanan jika hosting mendukung format Netlify/Cloudflare Pages. GitHub Pages tidak menerapkan file `_headers`; meta CSP di HTML tetap digunakan sebagai lapisan tambahan.
- Untuk kompatibilitas fitur lama, kebijakan CSP masih mengizinkan inline JavaScript dan inline CSS (`unsafe-inline`) serta dua CDN yang dipakai PDF.js/OCR. Ini bukan CSP paling ketat. Untuk hardening lebih lanjut, pindahkan seluruh script/style inline ke file terpisah, hilangkan event handler inline, dan host library pihak ketiga secara lokal.
- Service worker hanya meng-cache shell aplikasi dari origin sendiri; tidak meng-cache file pribadi atau respons lintas-origin.
- Selalu gunakan HTTPS. Jangan bagikan link/file data pribadi ke publik.

## File
- `index.html` — aplikasi KampusKu
- `manifest.json` — metadata instalasi PWA
- `service-worker.js` — cache offline shell
- `icon-192.png`, `icon-512.png` — ikon aplikasi
- `_headers` — contoh security headers untuk hosting yang mendukungnya
