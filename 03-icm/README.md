# ICM untuk proyek video

ICM di sini dipakai sebagai cara menata konteks dalam berkas. Satu orang atau agen cukup menyiapkan struktur awal. Agen berikutnya membaca petunjuk sesuai tugasnya. Tidak perlu melatih ulang model untuk setiap episode.

## Contoh folder pribadi

Buat folder di luar repo publik. Jalankan di PowerShell.

```powershell
$root = Join-Path $HOME 'StudioPribadi'
'aturan','episode/001','hasil/001' | ForEach-Object {
  New-Item -ItemType Directory -Force (Join-Path $root $_)
}
```

1. Buat `aturan/channel.md` berisi target penonton, gaya bahasa dan warna.
2. Salin [brief](../templates/BRIEF.md) sebagai `episode/001/brief.md`. Isi topik dan status terakhir.
3. Tulis instruksi berikut di `MULAI.md` di dalam StudioPribadi. Saat sesi baru, minta agen membaca file itu atau tempel isinya beserta berkas terkait.

> Baca aturan/channel.md dan episode/001/brief.md. Bila ada berkas yang belum tersedia, sebutkan namanya. Buat draf di hasil/001/naskah.md. Jangan ubah aturan channel. Setelah saya setujui, catat status dan langkah berikutnya di brief.

Jika Hermes berada di VPS, kirim hanya salinan teks yang sudah disamarkan. Folder lokal Windows tidak otomatis tersedia di server.

## Uji sesi baru

Tutup percakapan dan minta agen berikutnya menyebut topik, keputusan terakhir dan pekerjaan tersisa dari berkas. Bila jawabannya masih membutuhkan chat lama, lengkapi brief.

[Referensi ICM Architect](https://github.com/RinDig/icm-architect) · [Kembali ke awal](../README.md)
