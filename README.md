<div align="center">

<img src="https://dimitriy1021.github.io/SystemGram/assets/banner.jpg" alt="SystemGram v8.3.1 — Telegram без VPN за 0.6 секунды" width="100%" />

# SystemGram

**Telegram без VPN за 0.6 секунды — на 4G/LTE и Wi-Fi.**  
Открытый приватный клиент для **Android (Universal 32+64 bit / ARM64)**, **Windows (x64)** и **iOS** под лицензией **GNU GPL v3**.

[![Release v8.3.1](https://img.shields.io/badge/Release-v8.3.1-38BDF8?style=for-the-badge)](https://github.com/Dimitriy1021/SystemGram/releases/tag/v8.3.1)
[![License GPL v3](https://img.shields.io/badge/License-GPL%20v3-10B981?style=for-the-badge)](https://www.gnu.org/licenses/gpl-3.0.html)
[![Website](https://img.shields.io/badge/Site-dimitriy1021.github.io-6366F1?style=for-the-badge)](https://dimitriy1021.github.io/SystemGram/)
[![Telegram Channel](https://img.shields.io/badge/Telegram-@systemgram__official-26A5E4?style=for-the-badge&logo=telegram)](https://t.me/systemgram_official)

**[Русская версия](#-главное-в-systemgram-v831)** · **[English](#-systemgram-v831-overview-english)** · **[Скачать релиз](https://github.com/Dimitriy1021/SystemGram/releases/tag/v8.3.1)** · **[Официальный сайт](https://dimitriy1021.github.io/SystemGram/)**

</div>

---

## ⚡ Главное в SystemGram v8.3.1

- **Мгновенный обход без VPN (< 0.6 с) на Wi-Fi и 4G/LTE:** параллельный старт через две подсети Cloudflare + ротация 7 доменов из белых списков (SNI-fronting), быстрое пробуждение после сна (Doze) и работа обхода ещё **до входа в аккаунт**.
- **Универсальный Android APK (32 + 64 бит) + Full ARM64:** поддержка старых 32-битных и всех современных Android-смартфонов (`Android 7.0+`).
- **Windows Desktop Studio (Liquid Glass + MD3E):** 4 стиля (`Glass + MD3E`, `MD3E`, `baseMD3`, `Telegram`), полноэкранный 3D-мастер первого запуска (15 шагов), 21 живые MP4-обои + YouTube, 9 форм аватарок, 6 иконок, до 240 FPS, Message Shot, Режим стримера, Лента каналов, кружки, встроенный PDF, мультидиалоговый AI-чат, экспорт `.json` и Лёгкий режим (`< 1% CPU` в простое).
- **Безопасные умолчания на всех платформах:** «Запретить снимки и запись экрана» и «Автоудаление своих сообщений» выключены по умолчанию на Android, Windows и iOS — пользователь включает их сам при желании.
- **Системные темы Monet и приватность:** `Monet Black` / `Monet Light`, клиентское E2EE (`SG1-Media v2`, `AES-256-GCM`, `X25519 OTR`), `Metadata-Shield 2.0`, Режим призрака, Decoy PIN, Kaboom, Peer Notes и верификация `Ed25519` (`@systemgram_verify`).

---

## 📥 Скачать v8.3.1 (Официальные сборки)

> Все файлы доступны на странице релиза: **[v8.3.1 Release](https://github.com/Dimitriy1021/SystemGram/releases/tag/v8.3.1)** · Официальный сайт: **[dimitriy1021.github.io/SystemGram](https://dimitriy1021.github.io/SystemGram/)**

| Платформа | Файл | Скачать |
| --- | --- | --- |
| **Android (Full ARM64)** | `SystemGram-8.3.1-full-arm64.apk` | [Скачать APK (83.4 MB)](https://github.com/Dimitriy1021/SystemGram/releases/download/v8.3.1/SystemGram-8.3.1-full-arm64.apk) |
| **Android (Universal 32+64 бит)** | `SystemGram-8.3.1-universal-32-64bit.apk` | [Скачать APK (68.9 MB)](https://github.com/Dimitriy1021/SystemGram/releases/download/v8.3.1/SystemGram-8.3.1-universal-32-64bit.apk) |
| **Windows x64 (Установщик)** | `SystemGramSetup-8.3.1-x64.exe` | [Скачать Setup (55.4 MB)](https://github.com/Dimitriy1021/SystemGram/releases/download/v8.3.1/SystemGramSetup-8.3.1-x64.exe) |
| **Windows x64 (Portable)** | `SystemGram-Portable-8.3.1-win64.zip` | [Скачать ZIP (75.5 MB)](https://github.com/Dimitriy1021/SystemGram/releases/download/v8.3.1/SystemGram-Portable-8.3.1-win64.zip) |
| **Windows x64 (Standalone EXE)** | `SystemGram-8.3.1-win64.exe` | [Скачать EXE (232.1 MB)](https://github.com/Dimitriy1021/SystemGram/releases/download/v8.3.1/SystemGram-8.3.1-win64.exe) |
| **iOS 16+ (Unsigned IPA)** | `SystemGram-8.3.1-ios-unsigned.ipa` | [Скачать IPA](https://github.com/Dimitriy1021/SystemGram/releases/download/v8.3.1/SystemGram-8.3.1-ios-unsigned.ipa) |
| **Исходный код (Source)** | `SystemGram-8.3.1-source.tar.gz` | [Скачать tar.gz](https://github.com/Dimitriy1021/SystemGram/releases/download/v8.3.1/SystemGram-8.3.1-source.tar.gz) |

### 🔐 Проверка подлинности (SHA-256)

Скачайте [`SHA256SUMS.txt`](https://github.com/Dimitriy1021/SystemGram/releases/download/v8.3.1/SHA256SUMS.txt) и сверьте контрольную сумму перед запуском (`Get-FileHash` в PowerShell или `sha256sum`):

```text
d7dc407d7d1db862fd57c6861e60a128a29886b60d78e3e93a068777bbb19246  SystemGram-8.3.1-full-arm64.apk
5afd7cb7abf85472b49740c5a8ba33c2877b4dfaa6100ca6b9534a17ae3713eb  SystemGram-8.3.1-universal-32-64bit.apk
fea7c263676d03fb4cdd1a82c656dfff8773192f09e80954d59eb5473ff92a6b  SystemGram-8.3.1-win64.exe
d7d5190adf781a13df9a211c63adc43f643065aacbd458554c4627f2424378b1  SystemGramSetup-8.3.1-x64.exe
bb9f45f49b8e482024fbff681e082cb872311b0a3fe6008535cf862990f2179c  SystemGram-Portable-8.3.1-win64.zip
a445d80f855f10d6ee1103b7bb1fe952ca0d47a85d504182a686aaf815203dfd  SystemGram-8.3.1-source.tar.gz
```

---

## 🌐 SystemGram v8.3.1 Overview (English)

**SystemGram** is an open-source, privacy-focused Telegram client (**GNU GPL v3**) for **Android (Universal 32+64 bit & ARM64)**, **Windows (x64)**, and **iOS** featuring **instant (< 0.6 s) built-in censorship bypass without a VPN** over **4G/LTE** and **Wi-Fi**, paired with **Liquid Glass + MD3E Desktop Studio**.

### Key Highlights
- **Instant No-VPN Bypass (< 0.6 s):** dual-subnet Cloudflare Happy-Eyeballs race, rotating whitelist SNI fronting, Doze-safe instant wake reconnect, and pre-login activation so sign-in works without an external VPN.
- **Universal 32+64 bit & Full ARM64 Android Builds:** covers both older 32-bit Android 7+ phones and modern 64-bit devices.
- **Desktop Liquid Glass + MD3E Studio:** 4 instant styles (`Glass + MD3E`, `MD3E`, `baseMD3`, `Telegram`), fullscreen 15-step 3D onboarding wizard, 21 built-in MP4 live wallpapers + YouTube backgrounds, 9 avatar shapes, 6 app icons, up to 240 FPS, Message Shot, Streamer Mode, Channels Feed, Round Video, WinRT PDF Viewer, multi-turn AI chat, `.json` sync, and `< 1% CPU` Lite Mode.
- **Non-Intrusive Defaults Across All Platforms:** Screenshot Blocking and Auto-Delete Own Messages default to OFF on fresh installs and upgrades.
- **On-Device Security:** `AES-256-GCM` + `X25519` OTR media encryption (`SG1-Media v2`), `Metadata-Shield 2.0`, Ghost Mode, Quiet Perimeter, Decoy PIN, Kaboom wipe, encrypted Peer Notes, and `Ed25519` verification badges (`@systemgram_verify`).

---

## 🔗 Официальные ссылки / Official Links

- 🌐 **Сайт / Website:** https://dimitriy1021.github.io/SystemGram/
- 📦 **Релизы / GitHub Releases:** https://github.com/Dimitriy1021/SystemGram/releases
- 💻 **Исходный код / Source Code:** https://github.com/Dimitriy1021/SystemGram-Source
- 📣 **Канал новостей / Telegram:** https://t.me/systemgram_official
- ✅ **Реестр подписей / Verification:** https://t.me/systemgram_verify
- 🐞 **Баг-репорты / Issues:** https://github.com/Dimitriy1021/SystemGram/issues
