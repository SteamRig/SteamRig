# SteamRig

> 🇹🇷 Türkçe açıklama aşağıda mevcuttur. / 🇬🇧 English description below.

---

## 🇹🇷 Türkçe

Steam hesaplarını yönetmek, oyun saati kasımı (idle) ve kart farm işlemlerini otomatikleştirmek için geliştirilmiş açık kaynaklı masaüstü uygulaması.

### Özellikler

- 🎮 Birden fazla Steam hesabını aynı anda yönetme
- ⏱️ Oyun saati idle (kasım) sistemi
- 🃏 Akıllı kart farm algoritması (Bulk Mode / Solo Mode)
- 📦 Envanter görüntüleme
- 🔄 Hesaplar arası trade işlemi
- 🔐 QR kod ile giriş desteği
- 🎵 Discord Rich Presence entegrasyonu
- 🔔 Steam Guard desteği

### Kurulum

**Gereksinimler:**
- [Node.js](https://nodejs.org/) 18+
- [Rust](https://www.rust-lang.org/) (Tauri için)

```bash
# Repoyu klonla
git clone https://github.com/kullanici-adin/steamrig.git
cd steamrig

# Bağımlılıkları yükle
npm install
cd sidecar && npm install && cd ..

# Geliştirme modunda çalıştır
npm run dev

# Derle
npm run build
```

### ⚠️ Sorumluluk Reddi

Bu yazılım **yalnızca eğitim ve kişisel araştırma amaçlı** geliştirilmiştir.

- Bu yazılımın kullanımı, [Steam Abone Sözleşmesi (SSA)](https://store.steampowered.com/subscriber_agreement/) ve Steam Kullanım Koşulları'nı ihlal edebilir.
- Yazılımın kullanımı sonucunda oluşabilecek Steam hesap askıya alma, kalıcı ban veya diğer yaptırımlardan **geliştirici sorumlu tutulamaz**.
- Kullanım tamamen **kullanıcının kendi sorumluluğundadır**.
- Bu yazılım Valve Corporation ile hiçbir şekilde bağlantılı veya onaylı değildir.

### Destek / Bağış

Projeyi beğendiysen bağış yapabilirsin:

☕ [Ko-fi](https://ko-fi.com/) <!-- Kendi Ko-fi linkinle değiştir -->

---

## 🇬🇧 English

An open-source desktop application for managing Steam accounts, automating game hour idling, and card farming.

### Features

- 🎮 Manage multiple Steam accounts simultaneously
- ⏱️ Game hour idle system
- 🃏 Smart card farming algorithm (Bulk Mode / Solo Mode)
- 📦 Inventory viewer
- 🔄 Trade between accounts
- 🔐 QR code login support
- 🎵 Discord Rich Presence integration
- 🔔 Steam Guard support

### Installation

**Requirements:**
- [Node.js](https://nodejs.org/) 18+
- [Rust](https://www.rust-lang.org/) (for Tauri)

```bash
git clone https://github.com/your-username/steamrig.git
cd steamrig
npm install
cd sidecar && npm install && cd ..
npm run dev
```

### ⚠️ Disclaimer

This software is developed **for educational and personal research purposes only**.

- Usage of this software may violate the [Steam Subscriber Agreement (SSA)](https://store.steampowered.com/subscriber_agreement/) and Steam Terms of Service.
- The developer is **not responsible** for any Steam account suspensions, permanent bans, or other consequences resulting from the use of this software.
- Use at **your own risk**.
- This software is not affiliated with or endorsed by Valve Corporation.

### Support / Donate

If you find this project useful, consider buying me a coffee:

☕ [Ko-fi](https://ko-fi.com/) <!-- Replace with your Ko-fi link -->

---

## Teknolojiler / Technologies

- [Tauri](https://tauri.app/)
- [steam-user](https://github.com/nicklvsa/node-steamuser)
- [steamcommunity](https://github.com/nicklvsa/node-steamcommunity)
- [discord-rpc](https://github.com/discordjs/discord-rpc)

## Lisans / License

[MIT](LICENSE)
