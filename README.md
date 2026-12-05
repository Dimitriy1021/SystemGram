# SystemGram

**SystemGram (`v7.2.9`)** — защищённый клиент Telegram для **Windows x64** и **Android**, разработанный **@Dimitriy1021** · *Privacy-focused Telegram client for Windows x64 and Android.*

> Исходный код проекта закрыт. В этом официальном репозитории публикуются только релизы, контрольные суммы (`SHA256SUMS.txt`), каталог тем оформления и декларация приватности.  
> *Note: Official project links are only `github.com/Dimitriy1021/SystemGram`, `dimitriy1021.github.io/SystemGram`, `t.me/systemgram_official` and `t.me/systemgram_verify`. Any unrelated domains (e.g. `.com`) do not belong to SystemGram.*

🌐 **Официальная страница / Website:** https://dimitriy1021.github.io/SystemGram/  
📦 **Релизы / Releases:** https://github.com/Dimitriy1021/SystemGram/releases/tag/v7.2.9  
📢 **Telegram-канал / Channel:** https://t.me/systemgram_official  
🛡 **Реестр верификации / Verification:** https://t.me/systemgram_verify  

---

## Скачать последнюю версию (`v7.2.9`) / Download

👉 **[Открыть все файлы релиза v7.2.9 / Open Release v7.2.9](https://github.com/Dimitriy1021/SystemGram/releases/tag/v7.2.9)**

| Платформа / Platform | Файл / File | Описание / Notes |
|---|---|---|
| **Windows (Установщик / Installer)** | [`SystemGramSetup-7.2.9-x64.exe`](https://github.com/Dimitriy1021/SystemGram/releases/download/v7.2.9/SystemGramSetup-7.2.9-x64.exe) | Установка с ярлыками, регистрацией ссылок `tg://` и опциональным портативным режимом |
| **Windows (Standalone)** | [`SystemGram-7.2.9-win64.exe`](https://github.com/Dimitriy1021/SystemGram/releases/download/v7.2.9/SystemGram-7.2.9-win64.exe) | Отдельный исполняемый файл без установки |
| **Windows (Portable ZIP)** | [`SystemGram-Portable-7.2.9-win64.zip`](https://github.com/Dimitriy1021/SystemGram/releases/download/v7.2.9/SystemGram-Portable-7.2.9-win64.zip) | Готовый портативный архив (`TelegramForcePortable` внутри) |
| **Android (ARM64)** | [`SystemGram-7.2.9-full-arm64.apk`](https://github.com/Dimitriy1021/SystemGram/releases/download/v7.2.9/SystemGram-7.2.9-full-arm64.apk) | Установочный пакет для Android |
| **Контрольные суммы / Checksums** | [`SHA256SUMS.txt`](https://github.com/Dimitriy1021/SystemGram/releases/download/v7.2.9/SHA256SUMS.txt) | SHA-256 хеши всех файлов релиза |

### Контрольные суммы (`SHA-256`)

```text
c9aadd459a1480161141584311cf396715eab820b96fc18ecd11f32933d5f036  SystemGram-7.2.9-full-arm64.apk
eaf46c77309d0eaaf422d43ec7081b852dc9fe196aaeb414f8701f55c9786ab2  SystemGram-7.2.9-win64.exe
69a653ce55b277c0e1adbdd6057fa38fcc956f10c7972e4bbf153933326f6b25  SystemGramSetup-7.2.9-x64.exe
52cab1bc3c56c6272f0bbd96a89b556d5d8159c8adc5f6ce17b344987c1a2d93  SystemGram-Portable-7.2.9-win64.zip
```

Проверка в Windows PowerShell:

```powershell
Get-FileHash .\SystemGramSetup-7.2.9-x64.exe -Algorithm SHA256
```

---

## Основные возможности (`v7.2.9`)

- **Сквозное шифрование чатов (`AES-256-GCM`)**: шифрование текста, фото, файлов, голосовых и видеосообщений на устройстве перед отправкой (`🔒SG1:` / `.sgenc`).
- **OTR / Perfect Forward Secrecy (`X25519` + `HKDF-SHA256`)**: режим с эфемерным храповиком сообщений (`🔒SG2O_H:` / `🔒SG2O:`), сверкой отпечатков ключа и защитой от повтора пакетов.
- **Обмен ключами по QR и `ECDH P-256`**: безопасная настройка общего ключа между ПК и телефоном без ручной пересылки пароля.
- **Взаимные исчезающие сообщения (`SG1T`)**: согласование режима эфемерности с отключением сохранения истории на время сессии.
- **Скрытые чаты (`*777#`) и Zero-Trace режим**: сокрытие выбранных диалогов из списка, поиска, меню пересылки и уведомлений.
- **Экстренная защита (`PIN`, `Decoy Mode`, `Kaboom`)**: основной и ложный PIN-код с маскировкой, защита от скриншотов и записи экрана (`FLAG_SECURE` на Android, исключение из захвата экрана на Windows), **Streamer Mode**.
- **Анти-вайп «Сейф удалённых сообщений 🛡» и история правок**: зашифрованное локальное хранение (`AndroidKeyStore` / `Windows DPAPI` + `AES-256-GCM`).
- **Режим призрака и выборочное прочтение**: гибкое управление онлайн-статусом, чтением, набором текста и просмотром историй на ПК и Android.
- **Оформление из коробки (`SystemGram Полночь OLED` + Liquid Glass)**: единая тёмная сапфирово-циан палитра сразу после установки с каталогом тем в [`themes/`](themes/themes.json).
- **Кроссплатформенный бэкап `.tgsm` и Tor SOCKS5 (`127.0.0.1:9050`)**: перенос настроек и скрытых чатов в шифрованном контейнере `TGSM1` (`PBKDF2-HMAC-SHA256` + `AES-256-GCM`).

---

## English Overview

**SystemGram** (`v7.2.9`) is a privacy-hardened Telegram client for **Windows x64** and **Android** created by **@Dimitriy1021**.

Key highlights:
- **Zero-Telemetry Policy**: third-party analytics, crash-reporting SDKs and hidden telemetry endpoints are removed; network traffic goes strictly to official Telegram MTProto servers (directly or via user proxy / Tor SOCKS5).
- **Device-Side Encryption**: client-side `AES-256-GCM` (`SG1`) and `X25519` + `HKDF-SHA256` OTR (`SG2O`) messaging with QR / `ECDH P-256` key exchange.
- **Operational Privacy**: Hidden Chats, Decoy PIN / Emergency Wipe (`Kaboom`), Anti-Screenshot protection (`FLAG_SECURE` / Windows capture exclusion), Streamer Mode, granular Ghost Mode, encrypted Anti-Wipe Vault and `.tgsm` encrypted backups.
- **Signature Design Out of the Box**: *SystemGram Midnight OLED* sapphire & ice-cyan theme with Liquid Glass styling on Android and built-in GitHub theme sync ([`themes/themes.json`](themes/themes.json)).

---

## Политика нулевой телеметрии (Zero-Telemetry Policy)

1. **Полное удаление аналитических SDK и трекеров**: в **SystemGram** отключены и исключены все сторонние библиотеки телеметрии, аналитики и сбора отчётов о сбоях.
2. **Отсутствие скрытых сетевых эндпоинтов**: клиент не отправляет фоновых телеметрических запросов, диагностических дампов, списков чатов, контактов или идентификаторов устройства на сторонние серверы. Трафик направляется исключительно на официальные дата-центры Telegram **MTProto** (напрямую или через выбранный прокси / Tor SOCKS5).
3. **Изоляция приватных чатов от облачных утилит**: облачный перевод и внешний поиск по изображению технически заблокированы для скрытых чатов, E2EE-сообщений (`SG1` / `SG2O`), одноразовых медиа и локальных секретов.
4. **Шифрование чувствительных данных на устройстве**: ключи, PIN-данные, матрица призрака, скрытые чаты, база Anti-Wipe и резервные контейнеры `.tgsm` хранятся в зашифрованном виде (`AES-256-GCM` под `AndroidKeyStore` или `Windows DPAPI`).
5. **Чистые релизные сборки**: в Release-версиях **SystemGram** отключена запись отладочных логов на диск, а содержимое чувствительных сообщений и ключей не попадает в логи.
