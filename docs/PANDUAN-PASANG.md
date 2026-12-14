# Cara memakai paket ini (untuk pemilik repo, tidak perlu diunggah)

1. Alamat website (https://minim-iridesensi.pages.dev/) sudah dipasang di README.
2. Unggah semua isi folder ini ke repo `iridesensi/minim`, kecuali file ini. Pastikan folder `.github` ikut (folder tersembunyi).
3. Buat rilis `v1.0.0` berisi `MINIM-Setup-1.0.0-Windows-x64.exe`. Nama berkas harus persis, karena tombol unduh website menunjuk ke sana.
4. Hitung SHA-256:
   `Get-FileHash .\MINIM-Setup-1.0.0-Windows-x64.exe -Algorithm SHA256`
5. Tempel isi `docs/catatan-rilis-v1.0.0.md` beserta hasil hash ke rilis. Isi juga `DL_SHA256` dan `DL_SIZE` di `src/content.py` website, lalu build ulang.
6. About repo (ikon roda gigi):
   - Description: Dynamic Island, Dock, dan Menu Bar untuk Windows 10 dan 11. Gratis, tanpa akun.
   - Website: https://minim-iridesensi.pages.dev/
   - Topics: windows, dynamic-island, dock, menubar, desktop-customization, qt
7. Settings > General > Social preview: unggah `assets/social-preview.png`.
8. Sebelum dipublikasikan, periksa kewajiban lisensi Qt (LGPL/GPL), komponen pihak ketiga, dan ketentuan pemakaian Open-Meteo.
