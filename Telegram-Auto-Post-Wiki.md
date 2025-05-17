# 🏠 Home — Telegram Auto Post Wiki

Selamat datang di dokumentasi proyek **Telegram Auto Post Bot** 🚀  
Bot ini secara otomatis mengirim berita seputar Android, iOS, dan Flutter ke grup Telegram developer setiap hari.

---

## 📌 Tentang Proyek Ini

Proyek ini dibuat agar komunitas developer mobile tetap update dengan konten terbaru tanpa harus mencari secara manual. Semua proses berjalan otomatis via GitHub Actions, tanpa perlu server atau biaya tambahan.

---

## ⚙️ Teknologi yang Digunakan

- **Python** untuk logic pengambilan dan pengiriman berita
- **Telegram Bot API** untuk mengirim pesan ke grup
- **GitHub Actions** sebagai scheduler otomatis harian
- **Sumber berita** dari:
  - Dev.to
  - Hacker News
  - Medium Flutter
  - Reddit AndroidDev

---

## 🪜 Panduan Setup Cepat

1. Buat bot Telegram via [@BotFather](https://t.me/BotFather)
2. Tambahkan bot ke grup dan nonaktifkan privacy mode
3. Dapatkan `BOT_TOKEN` dan `CHAT_ID` via `/getUpdates`
4. Tambahkan `TELEGRAM_BOT_TOKEN` dan `TELEGRAM_CHAT_ID` ke GitHub Secrets
5. Jalankan workflow manual atau tunggu otomatis jalan tiap jam 9 pagi WIB

---

## 📚 Halaman Wiki Lainnya

- [⚙️ Konfigurasi GitHub Actions](./Konfigurasi-GitHub-Actions)
- [📦 Sumber Berita Tambahan](./Sumber-Berita-Tambahan)
- [💡 Tips Pengembangan](./Tips-Pengembangan)
- [📈 Roadmap](./Roadmap)

---

## 🙋‍♂️ Dibuat oleh

[@elnasio](https://www.linkedin.com/in/elnasio)

Silakan forking, eksplorasi, dan pakai untuk komunitasmu sendiri ✨
