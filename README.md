<div align="center">

<img src="https://dimitriy1021.github.io/SystemGram/assets/banner.jpg" alt="SystemGram v8.4.3 — Telegram без VPN за 0.6 секунды" width="100%" />

# SystemGram

**Telegram без VPN за 0.6 секунды — независимый неофициальный клиент от Dimitriy1021.**  
Открытый код для **Android (Universal 32+64 bit / ARM64)**, **Windows (x64)** и **iOS** под лицензией **GNU GPL v3** (с дополнительными условиями по [`TRADEMARK_POLICY.md`](https://github.com/Dimitriy1021/SystemGram-Source/blob/main/TRADEMARK_POLICY.md)).

[![Release v8.4.3](https://img.shields.io/badge/Release-v8.4.3-38BDF8?style=for-the-badge)](https://github.com/Dimitriy1021/SystemGram/releases/tag/v8.4.3)
[![License GPL v3](https://img.shields.io/badge/License-GPL%20v3-10B981?style=for-the-badge)](https://www.gnu.org/licenses/gpl-3.0.html)
[![Website](https://img.shields.io/badge/Site-dimitriy1021.github.io-6366F1?style=for-the-badge)](https://dimitriy1021.github.io/SystemGram/)
[![Telegram Channel](https://img.shields.io/badge/Telegram-@systemgram__official-26A5E4?style=for-the-badge&logo=telegram)](https://t.me/systemgram_official)

**[Русская версия](#-главное-в-systemgram-v843)** · **[English](#-systemgram-v843-overview-english)** · **[Скачать релиз](https://github.com/Dimitriy1021/SystemGram/releases/tag/v8.4.3)** · **[Официальный сайт](https://dimitriy1021.github.io/SystemGram/)**

</div>

---

## ⚡ Главное в SystemGram v8.4.3

- **Фикс MTS 5G LTE без VPN (Android):** кэш мёртвых TCP IP (`45` с), мгновенный переход с plain WSS на `MTProto-TLS` при TCP-blackhole, закрытие висящих сокетов и пропуск `hiddenapi setHostname` на SDK ≥ 24.
- **Стабильный Desktop под системным VPN (`tun0` / `sing-tun`):** автопереключение `FirstAutoRoute` / `NextAutoRoute`, хеджированный DoH (`1.5` с, cooldown `30` с), запрет даунгрейда на `ws://:80` при TLS-ошибках и строгая проверка HTTP 101 / RFC 6455.
- **Русский старт и спокойный синий UI на Desktop:** автовыбор русского языка на `ru-RU` с русскими строками экрана входа с первого кадра, ускоренная заставка (`0.9` с, `Esc`/`Space`), исправления выделения пузырей, antialiasing аватарок, кнопки эмодзи, прозрачных папок и 15-шагового мастера.
- **Безопасность и стабильность (Android / Desktop / iOS):** `LocalVault/DPAPI` для AI-ключей, `X-SG-NONCE` в `presence_worker.js`, Keychain AES-256-GCM + монотонный uptime в iOS `PinManager`, фикс `offset` загрузок и гонок в PDF/обоях/AI.

---

## 📥 Скачать v8.4.3 (Официальные сборки)

| Платформа | Файл | Скачать |
| --- | --- | --- |
| **Android (Full ARM64)** | `SystemGram-8.4.3-full-arm64.apk` | [Скачать APK (84.2 MB)](https://github.com/Dimitriy1021/SystemGram/releases/download/v8.4.3/SystemGram-8.4.3-full-arm64.apk) |
| **Android (Universal 32+64 бит)** | `SystemGram-8.4.3-universal-32-64bit.apk` | [Скачать APK (110.0 MB)](https://github.com/Dimitriy1021/SystemGram/releases/download/v8.4.3/SystemGram-8.4.3-universal-32-64bit.apk) |
| **Windows x64 (Установщик)** | `SystemGramSetup-8.4.3-x64.exe` | [Скачать Setup (55.5 MB)](https://github.com/Dimitriy1021/SystemGram/releases/download/v8.4.3/SystemGramSetup-8.4.3-x64.exe) |
| **Windows x64 (Portable)** | `SystemGram-Portable-8.4.3-win64.zip` | [Скачать ZIP (75.6 MB)](https://github.com/Dimitriy1021/SystemGram/releases/download/v8.4.3/SystemGram-Portable-8.4.3-win64.zip) |
| **Windows x64 (Standalone EXE)** | `SystemGram-8.4.3-win64.exe` | [Скачать EXE (232.8 MB)](https://github.com/Dimitriy1021/SystemGram/releases/download/v8.4.3/SystemGram-8.4.3-win64.exe) |
| **iOS 16+ (Unsigned IPA)** | `SystemGram-8.4.3-ios-unsigned.ipa` | [Скачать IPA (18.1 MB)](https://github.com/Dimitriy1021/SystemGram/releases/download/v8.4.3/SystemGram-8.4.3-ios-unsigned.ipa) |
| **Исходный код (Source)** | `SystemGram-8.4.3-source.tar.gz` | [Скачать tar.gz (261.9 MB)](https://github.com/Dimitriy1021/SystemGram/releases/download/v8.4.3/SystemGram-8.4.3-source.tar.gz) |

### 🔐 Проверка подлинности (SHA-256)

```text
135c2876e91fcbd2987fe565aa3d9e725bf2d589fcf46225a673d50cffc2f07d  SystemGram-8.4.3-full-arm64.apk
8a3bbbec446c7ce0ded5d1fd78ad61c4f7c526face482436b1bb3e8d8a98f343  SystemGram-8.4.3-universal-32-64bit.apk
95dda8b4c062772bc48573ec40ce409c7fe15f773557cb737af6c74560578962  SystemGram-8.4.3-win64.exe
37c950efb7222940f0022b380717f03fa5e5ad575acb2468c552d79876dbccd6  SystemGramSetup-8.4.3-x64.exe
6a3dba8807c959efd0178f5b72fc69c152fd85e14f7d9bd781fdc2504be9520f  SystemGram-Portable-8.4.3-win64.zip
9fe8f880100de21978b38f75c968d4ad9f9d2a8ff10895eb44161028216208e0  SystemGram-8.4.3-ios-unsigned.ipa
41afe596606dd6a80ba8be98845642dbc68c31f16cf881865c8b4e5023768dc4  SystemGram-8.4.3-source.tar.gz
```

---

## 🌐 SystemGram v8.4.3 Overview (English)

**SystemGram** is an independent unofficial Telegram client (**GNU GPL v3**) created by **Dimitriy1021** (`@Dimitriy1021`, not affiliated with Telegram FZ-LLC) for **Android**, **Windows**, and **iOS** featuring **instant no-VPN bypass**, **MTS 5G LTE & VPN auto-route recovery**, **hardened WSS/DoH/Vault security**, **Liquid Glass + MD3E Studio**, and **Auto-Updater 2.0**.

- 🌐 **Website:** https://dimitriy1021.github.io/SystemGram/
- 📦 **Releases:** https://github.com/Dimitriy1021/SystemGram/releases
- 💻 **Source Code:** https://github.com/Dimitriy1021/SystemGram-Source
- 📣 **Telegram:** https://t.me/systemgram_official