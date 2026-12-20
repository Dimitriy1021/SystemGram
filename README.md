<div align="center">

<img src="https://dimitriy1021.github.io/SystemGram/assets/banner.jpg" alt="SystemGram v8.4.4 — Telegram без VPN за 0.6 секунды" width="100%" />

# SystemGram

**Telegram без VPN за 0.6 секунды — независимый неофициальный клиент от Dimitriy1021.**  
Открытый код для **Android (Universal 32+64 bit / ARM64)**, **Windows (x64)** и **iOS** под лицензией **GNU GPL v3** (с дополнительными условиями по [`TRADEMARK_POLICY.md`](https://github.com/Dimitriy1021/SystemGram-Source/blob/main/TRADEMARK_POLICY.md)).

[![Release v8.4.4](https://img.shields.io/badge/Release-v8.4.4-38BDF8?style=for-the-badge)](https://github.com/Dimitriy1021/SystemGram/releases/tag/v8.4.4)
[![License GPL v3](https://img.shields.io/badge/License-GPL%20v3-10B981?style=for-the-badge)](https://www.gnu.org/licenses/gpl-3.0.html)
[![Website](https://img.shields.io/badge/Site-dimitriy1021.github.io-6366F1?style=for-the-badge)](https://dimitriy1021.github.io/SystemGram/)
[![Telegram Channel](https://img.shields.io/badge/Telegram-@systemgram__official-26A5E4?style=for-the-badge&logo=telegram)](https://t.me/systemgram_official)

**[Русская версия](#-главное-в-systemgram-v844)** · **[English](#-systemgram-v844-overview-english)** · **[Скачать релиз](https://github.com/Dimitriy1021/SystemGram/releases/tag/v8.4.4)** · **[Официальный сайт](https://dimitriy1021.github.io/SystemGram/)**

</div>

---

## ⚡ Главное в SystemGram v8.4.4

- **Редизайн Desktop Liquid Glass + MD3E:** спокойная дымчатая палитра без перенасыщения, новая Студия оформления с живым превью чата, 4 стиля, 6 пресетов акцента (включая «Дымчатую розу» `#A6979C`), сетка карточек модулей `2×3`, 6-иконочная боковая панель, стеклянные уведомления `18px` и обновлённый центр обновлений.
- **Оптимизация CPU в ~9×:** lock-free `Config::Revision()`, кэш токенов/палитры, 1:1 `QPixmap`-кэш фона с клиппингом и поштучный `QRegion` + 30 FPS для снегопада (нагрузка главного потока снижена с ~80–93% одного ядра до ~8–9%, `<1%` общего CPU), адаптивные профили производительности и автоочистка RAM.
- **AI-чат со стримингом SSE и Markdown:** ответы в реальном времени с блоками кода, списками, цитатами, сворачиваемыми настройками провайдера, остановкой генерации и копированием ответа.
- **Кроссплатформенное шифрование `🔒SG2:`, музыкальный мини-остров и режим стримера:** случайная 16-байтная соль + 200 000 PBKDF2-HMAC-SHA256 + AAD на Desktop, Android и iOS, мини-остров плеера с `.lrc`-текстами и реальный режим стримера с маскировкой чатов и аватарок.

---

## 📥 Скачать v8.4.4 (Официальные сборки)

| Платформа | Файл | Скачать |
| --- | --- | --- |
| **Android (Full ARM64)** | `SystemGram-8.4.4-full-arm64.apk` | [Скачать APK (84.2 MB)](https://github.com/Dimitriy1021/SystemGram/releases/download/v8.4.4/SystemGram-8.4.4-full-arm64.apk) |
| **Android (Universal 32+64 бит)** | `SystemGram-8.4.4-universal-32-64bit.apk` | [Скачать APK (110.0 MB)](https://github.com/Dimitriy1021/SystemGram/releases/download/v8.4.4/SystemGram-8.4.4-universal-32-64bit.apk) |
| **Windows x64 (Установщик)** | `SystemGramSetup-8.4.4-x64.exe` | [Скачать Setup (55.6 MB)](https://github.com/Dimitriy1021/SystemGram/releases/download/v8.4.4/SystemGramSetup-8.4.4-x64.exe) |
| **Windows x64 (Portable)** | `SystemGram-Portable-8.4.4-win64.zip` | [Скачать ZIP (75.7 MB)](https://github.com/Dimitriy1021/SystemGram/releases/download/v8.4.4/SystemGram-Portable-8.4.4-win64.zip) |
| **Windows x64 (Standalone EXE)** | `SystemGram-8.4.4-win64.exe` | [Скачать EXE (233.1 MB)](https://github.com/Dimitriy1021/SystemGram/releases/download/v8.4.4/SystemGram-8.4.4-win64.exe) |
| **iOS 16+ (Unsigned IPA)** | `SystemGram-8.4.4-ios-unsigned.ipa` | [Скачать IPA (18.1 MB)](https://github.com/Dimitriy1021/SystemGram/releases/download/v8.4.4/SystemGram-8.4.4-ios-unsigned.ipa) |
| **Исходный код (Source)** | `SystemGram-8.4.4-source.tar.gz` | [Скачать tar.gz (261.9 MB)](https://github.com/Dimitriy1021/SystemGram/releases/download/v8.4.4/SystemGram-8.4.4-source.tar.gz) |

### 🔐 Проверка подлинности (SHA-256)

```text
6f69bf4722919ee390a1e7413ac27e0c38c99e4f51435ed27674109ea7e24648  SystemGram-8.4.4-full-arm64.apk
4b7e73b976e55f8e3a2a8dc332951e15f69707d6caa94040e7c38b20ac0b0cb5  SystemGram-8.4.4-universal-32-64bit.apk
2e00e5049901ad4f5d31e131a2f4fb4d4859d352863a7a0153035766aaf2757e  SystemGram-8.4.4-win64.exe
f44e8ef43ae28c5415100d4d5f930841a001879669fe8a51180df7857987a39e  SystemGramSetup-8.4.4-x64.exe
8acc6190882a51aaa1ff7d85658a09a0bccfc1ff883a3e1ce14bb4972e088317  SystemGram-Portable-8.4.4-win64.zip
d05d35a0b0af17cd9b1d8a236abcdec2ef04cc9e3e19953ab5d903743941ee8c  SystemGram-8.4.4-ios-unsigned.ipa
94053c7544627030e78b66d152899c2d906ae55911662e870b3b19ba176fd5ff  SystemGram-8.4.4-source.tar.gz
```

---

## 🌐 SystemGram v8.4.4 Overview (English)

**SystemGram** is an independent unofficial Telegram client (**GNU GPL v3**) created by **Dimitriy1021** (`@Dimitriy1021`, not affiliated with Telegram FZ-LLC) for **Android**, **Windows**, and **iOS** featuring **instant no-VPN bypass**, **Liquid Glass + MD3E redesign**, **~9× Desktop CPU optimization**, **streaming SSE AI chat with Markdown**, **cross-platform `🔒SG2:` chat encryption**, **Music Island with local `.lrc` lyrics**, and **Auto-Updater 2.0**.

- 🌐 **Website:** https://dimitriy1021.github.io/SystemGram/
- 📦 **Releases:** https://github.com/Dimitriy1021/SystemGram/releases
- 💻 **Source Code:** https://github.com/Dimitriy1021/SystemGram-Source
- 📣 **Telegram:** https://t.me/systemgram_official
