# Produksi YouTube 15 menit

Gunakan satu folder per episode. Setelah latihan sukses, buat folder baru dengan subfolder raw, work, judul dan final. Sesuaikan lokasi di perintah dan simpan tools di lokasi yang tetap. Perintah -t 30 hanya untuk tes.

## 1. Susun alur

Contoh topik “Apa yang memengaruhi harga panel?” Gunakan aset yang boleh dipublikasikan. Hindari harga modal, identitas pelanggan, dan gambar proyek rahasia.

- 00:00–00:30 • Perlihatkan dua contoh panel dan ajukan pertanyaan pembuka.
- 00:30–04:00 • Jelaskan kebutuhan pengguna, sambil menampilkan foto sendiri.
- 04:00–10:00 • Bandingkan tiga komponen dengan kartu grafis HyperFrames.
- 10:00–14:30 • Berikan contoh ilustratif dan jelaskan asumsi.
- 14:30–15:00 • Rangkum dan ajak penonton memberikan pertanyaan.

## 2. Bagi pekerjaan

Hermes menyusun naskah dan daftar gambar. Salin hasilnya ke brief episode secara manual. Shotcut menangani rekaman panjang. HyperFrames membuat grafis 3–10 detik yang dapat digunakan ulang. Whisper membuat SRT setelah video terkunci. Render lokal tetap memerlukan laptop menyala.

Jika butuh analisis berbasis transkrip sebelum memotong video, jalankan tahap transkripsi pada rekaman awal dengan nama berbeda. Timestamp transkrip awal hanya berlaku untuk rekaman awal.

## 3. Periksa sebelum publikasi

- Dengarkan menggunakan headphone. Periksa sinkronisasi di awal, tengah dan akhir.
- Pastikan grafis terbaca di layar HP dan subtitle tidak menutupi informasi utama.
- Verifikasi nama, angka, satuan, izin musik dan persetujuan narasumber.
- Cek properti file dengan perintah di bawah. Tinjau hasil unggahan privat sebelum publikasi.

```powershell
ffprobe -v error -show_entries stream=codec_name,width,height,r_frame_rate -show_entries format=duration -of json final/episode.mp4
```

## 4. Kendalikan biaya

Render lokal HyperFrames tidak memakai kredit cloud. Pro opsional untuk ekspor cloud Studio dan fitur premium. Biaya AI, VPS dan penyimpanan mengikuti akun masing-masing. Mulai tanpa VPS bila hanya mengedit video. Lihat [paket HyperFrames](https://hyperframes.studio/pricing).
