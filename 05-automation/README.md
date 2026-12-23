# Siapkan audio untuk subtitle

Setelah [latihan manual](../04-video-editing/04-edit.md) berhasil, simpan blok berikut sebagai `audio.ps1` di folder VideoLab. Skrip menerima satu MP4 dan membuat WAV mono 16 kHz di folder yang sama dengan MP4. File asli tetap utuh.

```powershell
param([Parameter(Mandatory)][string]$Video)
$ErrorActionPreference = 'Stop'
$src = Get-Item -LiteralPath $Video
if ($src.Extension -ne '.mp4') { throw 'Pilih MP4.' }
$wav = [IO.Path]::ChangeExtension($src.FullName, '.wav')
if (Test-Path -LiteralPath $wav) { throw 'WAV sudah ada. Gunakan nama revisi baru.' }
ffmpeg -n -i $src.FullName -vn -ac 1 -ar 16000 -c:a pcm_s16le $wav
if ($LASTEXITCODE -ne 0) { throw 'Periksa audio sumber dan ruang disk.' }
Write-Output $wav
```

Buka PowerShell dari VideoLab dan jalankan setelah menginstal FFmpeg dan whisper.cpp.

```powershell
.\audio.ps1 -Video .\final\episode.mp4
.\tools\whisper-cli.exe -m tools/ggml-base.bin -f final/episode.wav -l id -osrt -of final/episode-rev1
```

Pastikan WAV berhasil dibuat sebelum menjalankan perintah kedua. Pilih nama SRT baru setiap revisi. Jika kebijakan Windows melarang skrip, pakai perintah manual di panduan latihan. Periksa nama, angka dan sinkronisasi sebelum mengunggah.

[Kembali ke awal](../README.md)
