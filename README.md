# SteamRig

> 🇹🇷 Türkçe açıklama aşağıda mevcuttur. / 🇬🇧 English description below.

---

## 🇹🇷 Türkçe

Birden fazla Steam hesabını aynı anda yönetmek, oyun saati idle ve kart farm işlemlerini otomatikleştirmek için geliştirilmiş masaüstü uygulaması.

### Özellikler

**Hesap Yönetimi**
- 👤 Birden fazla Steam hesabını aynı anda yönetme
- 🔐 QR kod ve kullanıcı adı/şifre ile giriş
- 🔄 Otomatik yeniden bağlanma
- 📋 Multi-hesap profil kaydetme ve yükleme
- 🔒 Hesap verilerini şifreli saklama (AES-256-GCM)
- 🗑️ Tek tıkla hesap kaldırma

**Idle & Farm**
- ⏱️ Oyun saati idle sistemi (32 oyuna kadar aynı anda)
- 🃏 Akıllı kart farm algoritması (Bulk Mode / Solo Mode)
- ⏰ Canlı idle süre sayacı
- 🎯 Oyun başına saat hedefi belirleme
- 📊 Kart fiyatı göstergesi (Steam Market fiyatları)
- 💰 Tahmini kart geliri hesaplama

**Kütüphane**
- 📚 Tüm sahip olunan oyunları görüntüleme
- 🔍 Oyun arama ve filtreleme (Oynandı / Kart Var / Hedefli)
- ▶️ Hover ile hızlı idle başlatma
- 🖱️ Sağ tıkla oyun menüsü

**Trade & Market**
- 🔄 Trade geçmişi görüntüleme
- 📦 Hesaplar arası envanter transferi
- 💰 Otomatik kart satışı (fiyat stratejisi seçimi)

**Discord & Bildirimler**
- 🎮 Discord Rich Presence entegrasyonu
- 🔔 Masaüstü bildirimleri (idle başlangıç, bağlantı kesilme)

**İstatistikler**
- 📊 Gerçek zamanlı idle istatistikleri
- 📈 Günlük/haftalık/aylık grafikler
- 📋 Session geçmişi

**Diğer**
- 🎨 4 farklı tema (Navy, Slate, AMOLED, Purple)
- ⚙️ Ayarlar kalıcı olarak kaydedilir
- 🔄 Otomatik güncelleme sistemi
- ⏰ Görev zamanlayıcı

### İndirme

[**Releases sayfasından**](https://github.com/YOUR_USERNAME/steamrig/releases) en son sürümü indirebilirsiniz.

### Kurulum

1. `SteamRig_x.x.x_x64-setup.exe` dosyasını indirin
2. Çalıştırın ve kurulum adımlarını takip edin
3. Uygulamayı açın ve Steam hesabınızla giriş yapın

### ⚠️ Sorumluluk Reddi

Bu yazılım **yalnızca eğitim ve kişisel araştırma amaçlı** geliştirilmiştir.

- Bu yazılımın kullanımı, [Steam Abone Sözleşmesi (SSA)](https://store.steampowered.com/subscriber_agreement/) ve Steam Kullanım Koşulları'nı ihlal edebilir.
- Yazılımın kullanımı sonucunda oluşabilecek Steam hesap askıya alma, kalıcı ban veya diğer yaptırımlardan **geliştirici sorumlu tutulamaz**.
- Kullanım tamamen **kullanıcının kendi sorumluluğundadır**.
- Bu yazılım Valve Corporation ile hiçbir şekilde bağlantılı veya onaylı değildir.

### Destek / Bağış

Projeyi beğendiysen destek olabilirsin:

☕ [Ko-fi](https://ko-fi.com/) <!-- Kendi Ko-fi linkinle değiştir -->

---

## 🇬🇧 English

A desktop application for managing multiple Steam accounts simultaneously, automating game hour idling and card farming.

### Features

**Account Management**
- 👤 Manage multiple Steam accounts at the same time
- 🔐 Login with QR code or username/password
- 🔄 Automatic reconnection
- 📋 Multi-account profile save & load
- 🔒 Encrypted account data storage (AES-256-GCM)
- 🗑️ One-click account removal

**Idle & Farm**
- ⏱️ Game hour idle system (up to 32 games simultaneously)
- 🃏 Smart card farming algorithm (Bulk Mode / Solo Mode)
- ⏰ Live idle time counter
- 🎯 Per-game hour goal setting
- 📊 Card price display (Steam Market prices)
- 💰 Estimated card revenue calculation

**Library**
- 📚 View all owned games
- 🔍 Search and filter games (Played / Has Cards / With Goals)
- ▶️ Quick idle on hover
- 🖱️ Right-click game menu

**Trade & Market**
- 🔄 Trade history viewer
- 📦 Inventory transfer between accounts
- 💰 Automatic card selling (price strategy selection)

**Discord & Notifications**
- 🎮 Discord Rich Presence integration
- 🔔 Desktop notifications (idle start, disconnect)

**Statistics**
- 📊 Real-time idle statistics
- 📈 Daily/weekly/monthly charts
- 📋 Session history

**Other**
- 🎨 4 themes (Navy, Slate, AMOLED, Purple)
- ⚙️ Persistent settings
- 🔄 Auto-update system
- ⏰ Task scheduler

### Download

Download the latest release from the [**Releases page**](https://github.com/YOUR_USERNAME/steamrig/releases).

### ⚠️ Disclaimer

This software is developed **for educational and personal research purposes only**.

- Usage of this software may violate the [Steam Subscriber Agreement (SSA)](https://store.steampowered.com/subscriber_agreement/) and Steam Terms of Service.
- The developer is **not responsible** for any Steam account suspensions, permanent bans, or other consequences resulting from the use of this software.
- Use at **your own risk**.
- This software is not affiliated with or endorsed by Valve Corporation.

### Support / Donate

If you find this project useful:

☕ [Ko-fi](https://ko-fi.com/) <!-- Replace with your Ko-fi link -->

---

## Teknolojiler / Technologies

- [Tauri v2](https://tauri.app/) — Desktop framework
- [steam-user](https://github.com/nicklvsa/node-steamuser) — Steam client
- [steam-session](https://github.com/DoctorMcKay/node-steam-session) — Steam authentication
- [steam-tradeoffer-manager](https://github.com/nicklvsa/node-steam-tradeoffer-manager) — Trade management
- [steamcommunity](https://github.com/nicklvsa/node-steamcommunity) — Steam community API
- [discord-rpc](https://github.com/discordjs/discord-rpc) — Discord integration

## Lisans / License

[MIT](LICENSE)
