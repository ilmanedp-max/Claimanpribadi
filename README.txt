PANDUAN HOSTING & INSTALL KE ANDROID (PWA)
===========================================

Isi paket:
- index.html      : Aplikasi utama Claiman Pribadi EDP
- manifest.json   : Konfigurasi aplikasi Android (PWA)
- sw.js           : Cache offline agar tetap bisa dibuka tanpa sinyal
- icon.svg        : Ikon aplikasi untuk layar utama Android

Cara Hosting Gratis (Paling Mudah):
1. Extract file ZIP ini.
2. Buka https://app.netlify.com/drop (atau Vercel / GitHub Pages / cPanel).
3. Upload folder hasil extract.
4. Anda akan langsung mendapatkan URL HTTPS aktif.

Cara Jadikan Aplikasi di HP Android:
1. Buka URL hasil hosting menggunakan Google Chrome di Android.
2. Ketuk ikon titik tiga (⋮) di kanan atas.
3. Pilih "Tambahkan ke Layar Utama" / "Install app".
4. Ikon "Claiman EDP" akan muncul seperti aplikasi Android biasa dan berjalan fullscreen.

Catatan Data:
- Semua data claiman tersimpan di penyimpanan lokal perangkat (localStorage).
- Gunakan fitur "Backup JSON" di tab Laporan sebelum mengganti HP atau menghapus data browser.
