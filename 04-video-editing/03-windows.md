# Siapkan studio Windows

Jalankan di PowerShell Windows, bukan di terminal SSH. Untuk laptop 16 GB dengan GPU 2 GB, mulai dari 1080p 30 fps, preview 540p dan satu render pada satu waktu. Kecepatan sebenarnya perlu diuji.

## 1. Pasang aplikasi

Jalankan tiap perintah secara terpisah. Bila winget belum ada, gunakan tautan unduhan resmi di bawah. Pilih Node.js LTS versi 22.19 atau lebih baru.

```powershell
winget install --id OpenJS.NodeJS.LTS -e
winget install --id Gyan.FFmpeg -e
winget install --id Meltytech.Shotcut -e
```

Tutup lalu buka lagi PowerShell. Periksa apakah setiap alat dikenali.

```powershell
node --version
npx.cmd --version
ffmpeg -version
ffprobe -version
```

Gunakan `npx.cmd` agar tidak perlu mengubah kebijakan eksekusi PowerShell. Jika FFmpeg tidak dikenali, cek `where.exe ffmpeg` dan tambahkan folder bin FFmpeg ke PATH pengguna melalui pengaturan Windows.

## 2. Buat proyek lokal

```powershell
New-Item -ItemType Directory -Force "$HOME\VideoLab"
Set-Location "$HOME\VideoLab"
New-Item -ItemType Directory -Force raw,work,final
npx.cmd hyperframes doctor
npx.cmd hyperframes init judul
Set-Location judul
npx.cmd hyperframes preview
```

Pada pemakaian pertama, periksa nama paket sebelum menyetujui unduhan. Pilih contoh sederhana jika diminta. Buka alamat lokal yang muncul. Setelah preview terlihat, tekan Ctrl+C untuk menutup server preview.

## 3. Uji render lokal

```powershell
npx.cmd hyperframes render
```

Buka MP4 di lokasi yang dicetak terminal. Jika tersendat, gunakan `npx.cmd hyperframes render --quality draft` untuk pratinjau. Untuk produksi, render grafis per bagian. Jangan memasukkan rekaman 15 menit hanya untuk membuat satu judul.

[Node.js](https://nodejs.org/en/download) · [FFmpeg](https://ffmpeg.org/download.html) · [Shotcut](https://shotcut.org/download/) · [HyperFrames](https://github.com/heygen-com/hyperframes)
