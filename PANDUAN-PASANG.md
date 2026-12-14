# Cara memakai paket ini

Sebelum mengunggah, buka README.md dan ganti semua LINK_WEBSITE_MINIM dengan alamat website resmi (lengkap dengan https://).

1. Di repo, pilih Add file > Upload files. Unggah README.md, LICENSE, folder assets, docs/catatan-rilis-v1.0.0.md, dan folder .github.
2. About (ikon roda gigi):
   - Description: Dynamic Island, Dock, dan Menu Bar untuk Windows 10 dan 11. Gratis, tanpa akun.
   - Website: alamat website MINIM
   - Topics: windows, dynamic-island, dock, menubar, desktop-customization, qt
3. Settings > General > Social preview: unggah assets/social-preview.png.
4. Hitung SHA-256 di PowerShell:
   Get-FileHash .\MINIM-Setup-1.0.0-Windows-x64.exe -Algorithm SHA256
5. Releases > Edit v1.0.0: tempel isi catatan rilis beserta hasil hash. Isi juga DL_SHA256 di src/content.py pada website.
6. Sebelum dipublikasikan, periksa kewajiban lisensi Qt (LGPL/GPL) dan komponen pihak ketiga lain.

File PANDUAN-PASANG.md ini tidak perlu diunggah.
