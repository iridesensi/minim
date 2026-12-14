# Privasi

[← Kembali ke README](../README.md)

MINIM tidak memiliki akun atau telemetri. Ringkasan ini disusun dari kode dan dokumen aplikasi, bukan hasil audit independen. Diperbarui 14 Desember 2026.

## Diproses di PC kamu

| Data | Penyimpanan | Kendali |
|---|---|---|
| Info lagu, nama proses, volume (Now Playing) | Hanya di memori | Matikan modulnya |
| Nama aplikasi yang memakai kamera/mikrofon (lampu privasi) | Dibaca dari registri Windows | Matikan modul privacy |
| Gambar satu jendela (efek genie) | Di memori sekitar setengah detik | Matikan Minimize effect |
| Isi notifikasi dan daftar blokir | Isi di memori, daftar blokir disimpan | Mati secara bawaan |
| Acara, tugas, catatan, fokus | Berkas di PC | Dibuat olehmu |

## Dikirim ke pihak ketiga

| Fitur | Status | Yang dikirim | Tujuan | Cara mematikan |
|---|---|---|---|---|
| Lirik | **Aktif bawaan** | Judul, artis, album, durasi | lrclib.net | Settings > Dynamic Island > Lyrics |
| Cuaca | Mati bawaan | Koordinat kota yang dibulatkan, tiap 30 menit | Open-Meteo | Matikan modul weather |
| Kalender iCal | Opsional | Permintaan ke tautan `.ics` milikmu, tiap 6 jam | Alamat kalendermu | Hapus tautannya |
| Kurs | Mati bawaan | Permintaan harian | api.frankfurter.dev | Biarkan mati |
| Pembaruan | Mati bawaan | Cek manifest harian, unduhan hanya atas persetujuan | Alamat pembaruan | Biarkan mati |
| Pencarian web | Hanya saat dipilih | Kueri | Layanan pencarian web | Jangan pilih hasil web, atau matikan `search.web` |

## Penyimpanan

Data ada di `%APPDATA%\IRIDESENSI\MINIM`, termasuk log dan maksimal 5 laporan crash yang berisi memori proses.

Kontak: iridesensi.co@gmail.com
