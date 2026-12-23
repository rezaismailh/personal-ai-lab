# Personal AI Lab

Panduan berbahasa Indonesia • 23 Desember 2026

Bangun asisten yang bisa menerima pesan Telegram saat laptop mati. Lalu ubah rekaman HP menjadi video YouTube dengan subtitle dan grafis yang bisa dipakai ulang.

## Pilih jalur

1. [Hermes di Ubuntu](01-hermes/01-hermes.md) — instalasi, login model, dan tes percakapan.
2. [Telegram dan profil](01-hermes/02-telegram.md) — pembatasan akses, layanan otomatis, dan pengujian.
3. [Studio lokal Windows](04-video-editing/03-windows.md) — Node.js, FFmpeg, Shotcut, dan HyperFrames.
4. [Dari rekaman ke video](04-video-editing/04-edit.md) — transkripsi Indonesia, grafis, dan ekspor.
5. [Proyek 15 menit](04-video-editing/05-workflow.md) — alur kerja berulang, anggaran, dan pengecekan hasil.

[Unduh panduan PDF](Panduan-Hermes-Video.pdf) · [Salin brief episode](templates/BRIEF.md) · [Prompt editing](templates/PROMPTS.md)

## Mulai kecil

Untuk editing saja, mulai dari langkah 3. Gunakan rekaman uji 30 detik tanpa informasi pribadi. Target pertama berupa MP4 1080p dengan suara, satu judul dan subtitle yang waktunya tepat.

VPS menangani percakapan dan perencanaan. Laptop menyimpan rekaman asli dan menjalankan render. Kedua perangkat tidak otomatis berbagi file. Transfer manual cukup untuk percobaan pertama.

## Batas biaya dan privasi

Framework lokal gratis. Biaya VPS, layanan AI, penyimpanan, listrik dan internet terpisah. Contoh kapasitas awal untuk satu agen ringan dengan model cloud adalah 2 vCPU dan RAM 4 GB. Pertimbangkan 8 GB bila sering memakai browser. Ini perkiraan, bukan syarat resmi.

Simpan proyek asli di luar repo publik. Periksa setiap perubahan sebelum mengunggah. Jangan unggah token, riwayat chat, dokumen kerja, foto orang tanpa izin atau hasil transkrip privat.

## Setelah percobaan pertama

| Kebutuhan | Panduan |
| --- | --- |
| Memisahkan tugas asisten pribadi, branding dan coding | [Pilih profil](02-agents/README.md) |
| Melanjutkan episode di sesi baru | [Atur konteks dengan ICM](03-icm/README.md) |
| Menyiapkan bahan subtitle secara berulang | [Otomatisasi audio](05-automation/README.md) |
| Menentukan kapan perlu menyewa server | [Simulasi biaya](06-costs/README.md) |

PDF memuat lima langkah utama dan dua template. Panduan tambahan tersedia di GitHub. Gunakan Markdown sebagai acuan saat memperbarui instruksi.
