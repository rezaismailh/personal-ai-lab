# Instal Hermes di Ubuntu

Gunakan Ubuntu Server 24.04 LTS dengan systemd. Langkah ini mengasumsikan VPS baru. Jika penyedia sudah memasang Hermes, cek `hermes --version` dari akun pemilik instalasi sebelum menjalankan installer lagi.

## 1. Masuk dari PowerShell Windows

Ganti nama pengguna dan IP contoh dengan data dari penyedia. Cocokkan sidik jari SSH dengan konsol penyedia saat pertama terhubung.

```powershell
ssh ubuntu@203.0.113.10
```

Jika hanya mendapat akun root, buat pengguna biasa dari konsol administrator dengan `adduser operator` lalu `usermod -aG sudo operator`. Siapkan kunci SSH melalui penyedia dan uji login operator di jendela kedua sebelum menutup sesi awal. Gunakan pengguna biasa untuk langkah berikut.

## 2. Siapkan paket di terminal Ubuntu

```bash
whoami
sudo apt update
sudo apt install -y git curl tar coreutils ca-certificates libatomic1
```

Pastikan `whoami` tidak menampilkan root. Jika paket perlu dikompilasi, tambahkan `sudo apt install -y build-essential`.

## 3. Unduh dan periksa installer

```bash
curl -fsSL https://hermesagent.com/install.sh -o hermes-install.sh
less hermes-install.sh
```

Tekan q untuk keluar. Lanjutkan setelah memeriksa sumber. Jalankan tanpa sudo.

```bash
bash hermes-install.sh
source "$HOME/.bashrc"
hermes --version
hermes doctor
```

Jika perintah tidak ditemukan, jalankan `export PATH="$HOME/.local/bin:$PATH"`. Buka ulang sesi SSH dan cek `command -v hermes`.

## 4. Hubungkan satu model

Jalankan `hermes model`. Jika tersedia, pilih ChatGPT or Codex Subscription dan selesaikan login dari browser pribadi. Untuk penyedia API, masukkan kunci melalui menu penyedia. Periksa batas biaya akun. Jangan bagikan kode login.

Jalankan `hermes`, lalu kirim “Balas persis HERMES SIAP tanpa memakai alat.” Jika sudah mendapat jawaban, keluar dengan `/exit`. Selesaikan masalah autentikasi sebelum memasang Telegram.

[Instalasi resmi](https://hermesagent.com/docs/getting-started/installation) · [Pilihan model](https://hermesagent.com/docs/integrations/providers)
