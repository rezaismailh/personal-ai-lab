# Sambungkan Telegram

Mulai dengan satu bot untuk profil utama. Gunakan data uji sampai akses dan penyimpanan terbukti sesuai.

## 1. Buat bot

Di Telegram buka [BotFather resmi](https://t.me/BotFather). Kirim `/newbot`, isi nama dan username unik berakhiran `bot`. Simpan token di pengelola kata sandi. Dapatkan ID numerik akun Telegram sendiri, misalnya melalui [userinfobot](https://t.me/userinfobot). Jangan kirim token ke bot pencari ID.

## 2. Batasi akses di VPS

```bash
hermes gateway setup
```

Pilih Telegram. Masukkan token saat diminta dan isi daftar pengguna yang diizinkan dengan ID numerik milikmu. Pastikan `TELEGRAM_ALLOWED_USERS` terisi dan akses untuk semua pengguna tidak aktif. Mulai di chat privat. Mode polling tidak memerlukan dashboard publik.

## 3. Jalankan sebagai layanan

```bash
hermes gateway install
hermes gateway start
hermes gateway status
loginctl show-user "$USER" -p Linger
```

Bila keluar `Linger=no`, jalankan `sudo loginctl enable-linger "$USER"` lalu cek lagi. Kirim “Balas OK” ke bot, tutup SSH dengan `exit`, kemudian uji ulang lewat HP. Bila gagal, masuk kembali dan periksa log secara lokal.

```bash
journalctl --user -u hermes-gateway -n 40 --no-pager
```

Jika bot diam, cek status, ID pengguna, token, dan apakah token dipakai proses lain. Jika token tersebar, cabut di BotFather, ganti lewat setup dan jalankan `hermes gateway restart`.

## 4. Tambahkan profil bila perlu

```bash
hermes profile create branding
hermes -p branding setup
hermes -p branding chat
hermes profile list
```

Gunakan token Telegram berbeda jika menambahkan bot lain. Profil memisahkan memori tetapi dapat berbagi login dan akses file. Gunakan akun Linux terpisah atau sandbox untuk memisahkan pekerjaan dan data pribadi. Cadangkan data Hermes secara terenkripsi di luar Git sebelum menjalankan `hermes update`.

[Telegram](https://hermesagent.com/docs/user-guide/messaging/telegram) · [Profil](https://hermesagent.com/docs/user-guide/profiles) · [Gateway](https://hermesagent.com/docs/user-guide/messaging)
