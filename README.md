<div align="center">

<img src="https://dimitriy1021.github.io/SystemGram/assets/banner.jpg" alt="SystemGram v8.3.0 — Telegram без VPN на 4G и Wi-Fi одной кнопкой" width="100%" />

# SystemGram

**Telegram без VPN — работает на 4G/LTE и Wi-Fi одной кнопкой.**  
Открытый приватный клиент для **Android (ARM64)**, **Windows (x64)** и **iOS** под лицензией **GNU GPL v3**.

[![Release v8.3.0](https://img.shields.io/badge/Release-v8.3.0-38BDF8?style=for-the-badge)](https://github.com/Dimitriy1021/SystemGram/releases/tag/v8.3.0)
[![License GPL v3](https://img.shields.io/badge/License-GPL%20v3-10B981?style=for-the-badge)](https://www.gnu.org/licenses/gpl-3.0.html)
[![Website](https://img.shields.io/badge/Site-dimitriy1021.github.io-6366F1?style=for-the-badge)](https://dimitriy1021.github.io/SystemGram/)
[![Telegram Channel](https://img.shields.io/badge/Telegram-@systemgram__official-26A5E4?style=for-the-badge&logo=telegram)](https://t.me/systemgram_official)

**[Русская версия](#-возможности-systemgram-v830)** · **[English](#-systemgram-v830-overview)** · **[Скачать релиз](https://github.com/Dimitriy1021/SystemGram/releases/tag/v8.3.0)** · **[Официальный сайт](https://dimitriy1021.github.io/SystemGram/)**

</div>

---

## ⚡ Главное в SystemGram v8.3.0

- **Обход блокировок без VPN одной кнопкой («Автоматически без VPN»):** включён сразу после установки на Android и Windows. Больше никаких запутанных тумблеров `WSS`, DPI и автоподбора на главном экране — клиент сам выбирает рабочий маршрут.
- **Стабильная связь на 4G/LTE и при смене сетей:** раздельный runtime-кэш маршрута для Wi-Fi и мобильного интернета, плавное переключение между сетями без циклов обрывов, неблокирующая DPI-фрагментация, WebSocket `PING/PONG` и TCP `SO_KEEPALIVE`.
- **Никаких самоотключений:** настройки пользователя и ваш прокси никогда не перезаписываются и не сбрасываются автоматически.
- **Системные темы Monet из коробки:**
  - **Android 12+ & Windows Desktop:** `Monet Black` и `Monet Light` автоматически следуют за системной темой и акцентом.
  - **Android < 12:** `SystemGram Arctic` (светлая) и `Полночь OLED` (тёмная).
- **Чистый интерфейс и раздел «Дополнительно»:** в шапке только аккуратный индикатор `Авто / Прокси / Сеть`; ручной выбор режима, DoH, свой Cloudflare Worker, Tor и **«Диагностика сети»** убраны в «Дополнительно».
- **Приватность, шифрование и скорость:** клиентское E2EE (`SG1-Media v2`, `AES-256-GCM`, `X25519 OTR`), `Metadata-Shield 2.0` (удаление EXIF/GPS/MP4-атомов), Режим призрака, Ночной периметр, Decoy PIN, Kaboom, зашифрованные заметки (`Peer Notes`), галочки верификации `SGB2` (`Ed25519`, `@systemgram_verify`), ускоренная выгрузка медиа.

---

## 📥 Скачать v8.3.0 (Официальные сборки)

> Все файлы доступны на странице релиза: **[v8.3.0 Release](https://github.com/Dimitriy1021/SystemGram/releases/tag/v8.3.0)** · Официальный сайт: **[dimitriy1021.github.io/SystemGram](https://dimitriy1021.github.io/SystemGram/)**

| Платформа | Файл | Скачать |
| --- | --- | --- |
| **Android (ARM64)** | `SystemGram-8.3.0-full-arm64.apk` | [Скачать APK](https://github.com/Dimitriy1021/SystemGram/releases/download/v8.3.0/SystemGram-8.3.0-full-arm64.apk) |
| **Windows x64 (Установщик)** | `SystemGramSetup-8.3.0-x64.exe` | [Скачать Setup](https://github.com/Dimitriy1021/SystemGram/releases/download/v8.3.0/SystemGramSetup-8.3.0-x64.exe) |
| **Windows x64 (Portable)** | `SystemGram-Portable-8.3.0-win64.zip` | [Скачать ZIP](https://github.com/Dimitriy1021/SystemGram/releases/download/v8.3.0/SystemGram-Portable-8.3.0-win64.zip) |
| **Windows x64 (Standalone EXE)** | `SystemGram-8.3.0-win64.exe` | [Скачать EXE](https://github.com/Dimitriy1021/SystemGram/releases/download/v8.3.0/SystemGram-8.3.0-win64.exe) |
| **Исходный код (Source)** | `SystemGram-8.3.0-source.tar.gz` | [Скачать tar.gz](https://github.com/Dimitriy1021/SystemGram/releases/download/v8.3.0/SystemGram-8.3.0-source.tar.gz) |

### 🔐 Проверка подлинности (SHA-256)

Скачайте [`SHA256SUMS.txt`](https://github.com/Dimitriy1021/SystemGram/releases/download/v8.3.0/SHA256SUMS.txt) и сверьте контрольную сумму перед запуском (`Get-FileHash` в PowerShell или `sha256sum`):

```text
4a4c2654147185821858f812c64f60e0520e5cf88cdc673eebf33adca326db8f  SystemGram-8.3.0-full-arm64.apk
43f0f738f5eeb1226ee4227916e7440de5b26b4d2f39575aede62248e1721798  SystemGram-8.3.0-win64.exe
03cd77f346f6dd1fd42c2aaeecc2bfa452103966a73894a62bf218191d0f79a8  SystemGramSetup-8.3.0-x64.exe
18302eb2aa7822ea991560fec6e9a0b8a5d4714b25a1f970530e66a4f06d1d8c  SystemGram-Portable-8.3.0-win64.zip
266c6b425b133867eb289d60aa58b368011c13d7c7de8c4e14bd147df69265c2  SystemGram-8.3.0-source.tar.gz
```

---

## 🌐 SystemGram v8.3.0 Overview (English)

**SystemGram** is an open-source, privacy-focused Telegram client (**GNU GPL v3**) for **Android (ARM64)**, **Windows (x64)**, and **iOS** featuring **built-in automatic censorship bypass without a VPN** over both **4G/LTE** mobile data and **Wi-Fi**.

### Key Features
- **One-Tap Automatic Bypass (No VPN Required):** enabled by default with zero confusing `WSS`/DPI toggles exposed on the main screen. Never overwrites user preferences or manual proxies.
- **4G/LTE & Network-Switch Resilience:** non-blocking DPI ClientHello fragmentation, WebSocket `PING/PONG` + TCP keepalives, active IPv4/IPv6 LinkProperties DoH, and per-network-family runtime route caching.
- **System Monet Themes by Default:** dynamic **Monet Black** and **Monet Light** on **Android 12+** and **Windows Desktop**, plus **SystemGram Arctic / Midnight OLED** on older Android versions.
- **Advanced Toolkit in "Дополнительно":** manual transport mode, DNS-over-HTTPS (DoH), self-hosted Cloudflare Worker relay, Tor support, and exportable DC1–DC5 Network Diagnostics.
- **On-Device Security:** `AES-256-GCM` + `X25519` OTR media encryption (`SG1-Media v2`), `Metadata-Shield 2.0` (EXIF/XMP/GPS/MP4 stripping), Ghost Mode, Quiet Perimeter, Decoy PIN, Kaboom wipe, encrypted Peer Notes, and `Ed25519` verification badges (`@systemgram_verify`).

---

## 🔗 Официальные ссылки / Official Links

- 🌐 **Сайт / Website:** https://dimitriy1021.github.io/SystemGram/
- 📦 **Релизы / GitHub Releases:** https://github.com/Dimitriy1021/SystemGram/releases
- 💻 **Исходный код / Source Code:** https://github.com/Dimitriy1021/SystemGram-Source
- 📣 **Канал новостей / Telegram:** https://t.me/systemgram_official
- ✅ **Реестр подписей / Verification:** https://t.me/systemgram_verify
- 🐞 **Баг-репорты / Issues:** https://github.com/Dimitriy1021/SystemGram/issues
