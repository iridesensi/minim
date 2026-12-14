<div align="center">

# MINIM

**Windows kamu, sudut pandang baru.**

Desktop shell dari IRIDESENSI yang menaruh aplikasi, kontrol, dan info penting di tempat yang gampang dijangkau.

Windows 10 / 11 (64-bit) · Versi 1.0.0 · Gratis · Tanpa akun

[**Unduh MINIM**](https://github.com/iridesensi/minim/releases/latest) · [Website resmi](https://minim-iridesensi.pages.dev/) · [Panduan](docs/PANDUAN.md) · [Lapor masalah](https://github.com/iridesensi/minim/issues/new/choose)

![Tampilan desktop dengan MINIM](assets/hero.png)

</div>

## Daftar isi

- [Apa itu MINIM](#apa-itu-minim)
- [Fitur](#fitur)
- [Syarat sistem](#syarat-sistem)
- [Cara pasang](#cara-pasang)
- [Pintasan keyboard](#pintasan-keyboard)
- [Kalau ada masalah](#kalau-ada-masalah)
- [Privasi](#privasi)
- [Dokumentasi](#dokumentasi)
- [Pertanyaan umum](#pertanyaan-umum)
- [Lisensi dan kontak](#lisensi-dan-kontak)

## Apa itu MINIM

MINIM (sebelumnya bernama MacShell) adalah lapisan antarmuka di atas Windows. Ia **tidak mengganti Windows**: aplikasi dan berkasmu tetap seperti semula. Dibuat dengan C++, Qt 6 Quick (QML), dan Win32, tanpa Electron atau WebView.

> [!NOTE]
> Taskbar Windows disembunyikan secara bawaan. Kamu bisa [mengembalikannya kapan saja](docs/PEMECAHAN-MASALAH.md#taskbar-windows-tidak-muncul).

## Fitur

| Fitur | Kegunaan | Cara akses |
|---|---|---|
| MINIM Island | Musik, timer, notifikasi, dan status sistem | Arahkan kursor atau klik notch |
| Dock | Aplikasi favorit dan yang sedang berjalan | Tepi bawah layar |
| Menu Bar | Menu aplikasi aktif, baterai, volume, Wi-Fi, jam | Tepi atas layar |
| Pencarian | Membuka aplikasi, menghitung, konversi | `Alt+Space` |
| Control Center | Volume, kecerahan, Wi-Fi, Bluetooth, mode malam | Dari Menu Bar |
| Mission Control | Melihat semua jendela | Antarmuka MINIM |
| Widget | Jam, kalender, cuaca, tugas, catatan, jam dunia | Settings > Widget |
| Theme Studio dan ekstensi | Warna, material, dan plugin | Settings |
| Notifikasi | Menampilkan notifikasi Windows (perlu izin) | Settings > Modules |
| Today | Kalender, libur nasional, jadwal sholat, cuaca | Klik jam di Menu Bar |
| Produktivitas | Tugas, catatan, Pomodoro, stopwatch, File Shelf | Menu MINIM |

Rincian tiap fitur ada di [docs/FITUR.md](docs/FITUR.md).

## Tangkapan layar

### MINIM Island
![MINIM Island](assets/screenshots/notch.webp)

| Pencarian | Control Center |
|---|---|
| ![Pencarian](assets/screenshots/search.webp) | ![Control Center](assets/screenshots/control.webp) |

| Mission Control | Galeri widget |
|---|---|
| ![Mission Control](assets/screenshots/mission.webp) | ![Galeri widget](assets/screenshots/widget.webp) |

<details>
<summary><b>Kenali MINIM lewat enam poster</b></summary>
<br>
<p align="center">
<img src="assets/poster/01-apa-itu-minim.png" alt="Poster: Apa itu MINIM" width="400">
<img src="assets/poster/02-minim-island.png" alt="Poster: MINIM Island" width="400">
<img src="assets/poster/03-dock-menu-bar.png" alt="Poster: Dock dan Menu Bar" width="400">
<img src="assets/poster/04-pencarian-control-center.png" alt="Poster: Pencarian dan Control Center" width="400">
<img src="assets/poster/05-widget-mission-control.png" alt="Poster: Widget dan Mission Control" width="400">
<img src="assets/poster/06-semua-fitur.png" alt="Poster: Semua fitur" width="400">
</p>
</details>

## Syarat sistem

- Windows 10 atau Windows 11, 64-bit
- Internet hanya untuk fitur tertentu (cuaca, lirik, kurs, pencarian web)
- Kecerahan monitor eksternal memerlukan dukungan DDC/CI
- Now Playing memerlukan pemutar yang didukung sesi media Windows

## Cara pasang

1. Buka [halaman rilis](https://github.com/iridesensi/minim/releases/latest), unduh `MINIM-Setup-1.0.0-Windows-x64.exe`.
2. Jalankan installer.
3. Buka MINIM, lalu ikuti layar sambutan.

> [!WARNING]
> Windows SmartScreen mungkin memperingatkan installer karena belum ditandatangani atau belum punya reputasi. Pastikan berkasnya dari halaman rilis resmi ini. Kalau ragu, jangan dijalankan.

**Menghapus MINIM:** buka pintasan *Restore Windows Taskbar* di grup MINIM, lalu hapus lewat Settings Windows > Apps.

## Pintasan keyboard

| Tombol | Fungsi |
|---|---|
| `Alt+Space` | Pencarian |
| `Ctrl+Alt+Space` | Cadangan pencarian |
| `Ctrl+F2` | Fokus Menu Bar |
| `Ctrl+F3` | Fokus Dock |
| `Shift+F10` | Menu konteks Dock |
| `Esc` | Keluar atau tutup |

## Kalau ada masalah

| Keadaan | Yang bisa dilakukan |
|---|---|
| Taskbar Windows tidak muncul | `MINIM.exe --restore-taskbar` |
| MINIM crash atau sulit dibuka | `MINIM.exe --safe-mode` |
| `Alt+Space` tidak membuka pencarian | Pakai `Ctrl+Alt+Space` |

Selengkapnya di [Pemecahan masalah](docs/PEMECAHAN-MASALAH.md). Belum selesai? [Buat laporan](https://github.com/iridesensi/minim/issues/new/choose).

## Privasi

Tidak ada akun dan telemetri. Beberapa fitur menghubungi layanan pihak ketiga, dan **lirik aktif secara bawaan** (info lagu dikirim ke lrclib.net). Lihat [docs/PRIVASI.md](docs/PRIVASI.md).

## Dokumentasi

| Dokumen | Isi |
|---|---|
| [Panduan](docs/PANDUAN.md) | Dari pemasangan sampai pemakaian tiap fitur |
| [Fitur](docs/FITUR.md) | Rincian dan contoh pemakaian |
| [Pengaturan](docs/PENGATURAN.md) | Kunci pengaturan dan nilai bawaan |
| [Pemecahan masalah](docs/PEMECAHAN-MASALAH.md) | Solusi kendala umum |
| [Privasi](docs/PRIVASI.md) | Data yang diproses dan dikirim |
| [Catatan rilis](CHANGELOG.md) | Perubahan per versi |

## Pertanyaan umum

**Apakah MINIM gratis?** Ya, gratis dipakai sesuai [LICENSE](LICENSE).

**Apakah MINIM menggantikan Windows?** Tidak. MINIM berjalan di atas Windows.

**Perlu akun?** Tidak.

**Apakah tampilannya bisa disesuaikan?** Ya, lewat Theme Studio, Widget, dan Settings.

**Apakah kode sumbernya ada di sini?** Tidak. Repo ini untuk unduhan, dokumentasi, dan laporan masalah.

## Lisensi dan kontak

Lihat [LICENSE](LICENSE). Komponen pihak ketiga mengikuti lisensinya masing-masing.

Dibuat oleh **IRIDESENSI**, studio kreatif digital independen di Indonesia.
Email: iridesensi.co@gmail.com · [Website resmi](https://minim-iridesensi.pages.dev/)
