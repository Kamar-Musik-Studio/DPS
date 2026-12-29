<div align="center">

<img src="assets/icon.png" width="64" alt="Ikon DPS" />

# DPS - Discord Phoenix Stereo

Mikrofon stereo asli untuk Discord Phoenix di Windows.

</div>

---

Versi lengkap dan terbaru ada di [README.md](README.md) (Bahasa Inggris).

**DPS** menjaga mikrofon tetap 2 channel stereo sampai ke Opus, bukan downmix mono bawaan Discord. Overlay-nya memuat EQ parametrik, compressor, limiter true-peak, gain, dan monitor balance.

## Klien yang didukung

| | |
| --- | --- |
| Klien | **Discord Phoenix** - Stable, PTB, Canary, Development |
| OS | Windows 10 / 11 x64 |

## Unduh dan pakai

1. Unduh `DPS.exe` dari halaman Releases.
2. Jalankan. Discord ditutup, payload dipasang, lalu Discord dibuka lagi.
3. Di Discord: **Settings → Voice & Video**, Input Profile: `Studio`.
4. Rejoin voice channel. `Alt+Shift+S` menampilkan atau menyembunyikan overlay.

## Menghapus

Tutup Discord, hapus entri startup `DiscordPhoenixStereo`, akhiri `phoenix-stereo.exe`, lalu hapus `%LOCALAPPDATA%\PhoenixStereo`. Tidak ada file Discord yang perlu diperbaiki karena tidak ada yang diubah - cukup jalankan Discord seperti biasa.

## Perbaikan screen share (encoder AV1 Intel yang rusak)

Beberapa driver iGPU Intel mendaftarkan "AV1 encoder" padahal hardware-nya hanya bisa *decode* AV1 (UHD 770/730, Iris Xe generasi 11, dst.). Discord Phoenix menawarkan AV1 untuk Go Live, gagal encode, lalu stutter di setiap awal share - kadang berhenti dengan pesan `No video encoder available`.

- Sejak v1.11.4 watcher menjaga cache encoder Discord tetap bersih otomatis (tanpa hak admin). Isi `fix_video_encoder=0` di `%LOCALAPPDATA%\PhoenixStereo\phoenix_stereo.ini` untuk mematikan.
- Sejak v1.11.5 `DPS.exe` juga mendeteksi registrasi rusak itu saat Discord tertutup dan menawarkan perbaikan sekali klik. Windows meminta izin administrator hanya setelah kamu setuju. Sebelum dihapus, semua key di-backup ke `%LOCALAPPDATA%\PhoenixStereo\av1-fix-backup\<timestamp>\key-N.reg` beserta `restore-encoder-fix.bat`.
- GPU Intel yang memang bisa AV1 encode (Arc, Meteor Lake) dan model yang tidak dikenal tidak pernah disentuh.
- Update driver bisa membuat registrasi itu kembali. Kalau screen share stutter lagi, jalankan `DPS.exe` sekali dan setujui dialog perbaikannya.

## Dokumen

- [SECURITY.md](SECURITY.md) - cara melaporkan masalah keamanan secara privat
- [PRIVACY.md](PRIVACY.md) - data yang disimpan lokal dan koneksi yang dibuat
- [TERMS.md](TERMS.md) - ketentuan penggunaan

## Koneksi jaringan

Hanya ke GitHub: daftar rilis (tiap 10 detik saat Discord berjalan) dan unduhan saat klik `UPDATE`. Tidak ada telemetri dan tidak ada akses ke akun Discord.

## Pemberitahuan risiko

> Aplikasi ini tidak dirancang untuk membaca, menyimpan, atau mengirim token, kata sandi, atau data akun Discord Anda. Aplikasi ini memodifikasi klien Discord (injeksi DLL) dan terhubung ke internet untuk pembaruan atau unduhan. Modifikasi klien dapat melanggar Ketentuan Layanan Discord, dan akun Anda bisa dibatasi atau diblokir. Gunakan atas risiko sendiri. Disediakan apa adanya, tanpa jaminan, dan tidak berafiliasi dengan Discord.

## Lisensi

Dokumentasi di repo ini MIT - lihat [LICENSE](LICENSE). Aplikasi DPS proprietary - lihat [NOTICE](NOTICE).
