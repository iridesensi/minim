# Pemecahan masalah

[← Kembali ke README](../README.md)

## Taskbar Windows tidak muncul

Kemungkinan penyebab: MINIM berhenti tidak normal.

1. Tutup MINIM.
2. Buka pintasan **Restore Windows Taskbar**, atau jalankan `MINIM.exe --restore-taskbar`.

Ingin selalu memakai taskbar asli? Matikan **Sembunyikan taskbar** di Settings.

## MINIM crash atau gagal dibuka

Kemungkinan penyebab: ekstensi atau konfigurasi bermasalah.

1. Jalankan `MINIM.exe --safe-mode`.
2. Periksa ekstensi. Di Safe Mode taskbar tidak disembunyikan.

## Crash setelah mengizinkan notifikasi

Bug pada versi pengembangan lama yang sudah ditangani. Bila masih terjadi:

1. Jalankan Safe Mode.
2. Matikan **Notifikasi** di Settings > Modules.
3. Laporkan.

## Alt+Space tidak membuka pencarian

Kemungkinan penyebab: pintasan dipakai aplikasi lain, misalnya PowerToys.

1. Coba `Ctrl+Alt+Space`.
2. Ubah pintasan di aplikasi yang bentrok.

## SmartScreen memperingatkan installer

Installer belum ditandatangani atau belum punya reputasi. Pastikan sumbernya resmi IRIDESENSI. Bila ragu, jangan jalankan.

## Widget cuaca kosong

Nyalakan modul cuaca, pilih kota, dan periksa internet.

## Kecerahan tidak berubah

Monitor eksternal memerlukan dukungan DDC/CI.

## Masih bermasalah?

[Buat laporan](https://github.com/iridesensi/minim/issues/new/choose) atau kirim email ke iridesensi.co@gmail.com. Sertakan versi MINIM, versi Windows, dan langkah sebelum masalah muncul.

> [!CAUTION]
> Data MINIM ada di `%APPDATA%\IRIDESENSI\MINIM`. Laporan crash di sana berisi memori proses. **Jangan unggah ke issue publik.**
