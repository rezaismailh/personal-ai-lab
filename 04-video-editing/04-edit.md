# Edit klip pertama

Gunakan klip horizontal dengan suara. Salin ke folder VideoLab di dalam folder pengguna Windows, dengan nama `raw\kamera.mp4`. Semua perintah berikut dijalankan dari VideoLab.

## 1. Buat potongan latihan

```powershell
Set-Location "$HOME\VideoLab"
ffmpeg -n -i raw/kamera.mp4 -t 30 -c:v libx264 -preset veryfast -crf 21 -c:a aac work/tes.mp4
```

Buka Shotcut, pilih mode video HD 1080p 30 fps dan aktifkan Settings > Preview Scaling > 540p serta Proxy bila perlu. Tarik tes.mp4 ke timeline. Putar, tekan S di awal dan akhir bagian salah ucap, lalu hapus potongan dan rapatkan celah. Dengarkan transisinya.

## 2. Buat kartu judul di HyperFrames

Di VS Code, buka Extensions, pasang [Codex dari OpenAI](https://developers.openai.com/codex/ide/) dan masuk dengan akun yang didukung. Buka hanya folder `VideoLab\judul`. Gunakan [prompt kartu judul](../templates/PROMPTS.md). Cek preview dan render ulang dari folder judul. Impor MP4 grafis ke Shotcut, letakkan sebelum rekaman pada jalur V1. Kartu judul berlatar solid akan menutupi wajah jika ditaruh di atasnya.

Simpan proyek .mlt. Ekspor timeline sebagai H.264/AAC ke `final\episode.mp4`. Selesaikan susunan video sebelum membuat subtitle agar waktunya cocok.

## 3. Buat subtitle Indonesia lewat CPU

Unduh paket Windows x64 CPU dari [rilis whisper.cpp](https://github.com/ggml-org/whisper.cpp/releases). Ekstrak sehingga whisper-cli.exe dan DLL pendamping berada di `VideoLab\tools`. Unduh [ggml-base.bin multibahasa](https://huggingface.co/ggerganov/whisper.cpp/blob/main/ggml-base.bin) ke folder tools. Hindari varian .en untuk bahasa Indonesia.

```powershell
ffmpeg -n -i final/episode.mp4 -vn -ac 1 -ar 16000 -c:a pcm_s16le work/suara.wav
.\tools\whisper-cli.exe -m tools/ggml-base.bin -f work/suara.wav -l id -osrt -of final/episode
```

Periksa `final\episode.srt` di editor teks. Koreksi nama dan angka. Putar bersama MP4 di VLC, lalu unggah SRT sebagai subtitle terpisah di YouTube Studio. Jika timeline berubah, buat ulang WAV dan SRT dengan nama revisi baru. Opsi -n mencegah FFmpeg menimpa file lama.
