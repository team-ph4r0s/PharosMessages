<div align="center">

<p><img src="docs/assets/icons/messages.png" width="96" height="96" alt="PharosMessages icon"></p>
# PharosMessages

**Open-source Android SMS/MMS app: live incoming SMS, contact resolution, +7/8 dedup, Arca attachment verification, zero telemetry**

<a href="#русская-версия"><img src="https://img.shields.io/badge/Русский-2E7D6F?style=for-the-badge" alt="Русская версия"></a>
<a href="#english-version"><img src="https://img.shields.io/badge/English-1D1D1F?style=for-the-badge" alt="English version"></a>
<a href="https://github.com/team-ph4r0s/PharosMessages/actions"><img src="https://img.shields.io/github/actions/workflow/status/team-ph4r0s/PharosMessages/android.yml?branch=main&style=for-the-badge&label=CI" alt="CI"></a>
<a href="https://github.com/team-ph4r0s/PharosMessages/releases"><img src="https://img.shields.io/github/v/release/team-ph4r0s/PharosMessages?style=for-the-badge&label=RELEASE" alt="Releases"></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/license-GPL--3.0--or--later-315A9D?style=for-the-badge" alt="GPL-3.0-or-later"></a>
<a href="https://app.lava.top/pharosteam"><img src="https://img.shields.io/badge/Support-Lava.top-9C580C?style=for-the-badge" alt="Support"></a>

<p>
<a href="https://github.com/team-ph4r0s/PharosMessages/releases/latest/download/app-messages-standard-release.apk"><img src="https://img.shields.io/badge/Download-Standard%20APK-2563EB?style=for-the-badge" alt="Download Standard APK"></a>
<a href="https://github.com/team-ph4r0s/PharosMessages/releases/latest/download/app-messages-offline-release.apk"><img src="https://img.shields.io/badge/Download-Offline%20APK-0B7550?style=for-the-badge" alt="Download Offline APK"></a>
<a href="https://github.com/team-ph4r0s/PharosMessages/releases"><img src="https://img.shields.io/badge/All-Releases-334155?style=for-the-badge" alt="All Releases"></a>
<a href="docs/EDITIONS.md"><img src="https://img.shields.io/badge/Standard%20vs%20Offline-EDITIONS.md-475569?style=for-the-badge" alt="Standard vs Offline"></a>
<a href="https://github.com/team-ph4r0s/PharosSuite"><img src="https://img.shields.io/badge/Full%20Suite-PharosSuite-1D1D1F?style=for-the-badge" alt="Full Suite Monorepo"></a>
</p>

<p><a href="https://github.com/team-ph4r0s/PharosMessages/releases"><strong>Releases</strong></a> · <a href="docs/EDITIONS.md"><strong>Editions</strong></a> · <a href="PRIVACY_POLICY.md"><strong>Privacy</strong></a> · <a href="SECURITY_AUDIT.md"><strong>Security Audit</strong></a> · <a href="CHANGELOG.md"><strong>Changelog</strong></a> · <a href="CONTRIBUTING.md"><strong>Contributing</strong></a> · <a href="https://github.com/team-ph4r0s/PharosSuite"><strong>Pharos Suite</strong></a> · <a href="https://app.lava.top/pharosteam"><strong>Support</strong></a></p>

</div>

<div align="center">

| Spam filters and quarantine | Conversations list | Help and guide |
| :---: | :---: | :---: |
| <img src="docs/screenshots/messages-spam.png" width="220" alt="PharosMessages - Spam filters and quarantine"> | <img src="docs/screenshots/messages-threads.png" width="220" alt="PharosMessages - Conversations list"> | <img src="docs/screenshots/messages-help.png" width="220" alt="PharosMessages - Help and guide"> |

</div>

---

<a id="русская-версия"></a>

## Русская версия

<p><a href="https://github.com/team-ph4r0s/PharosMessages/releases"><strong>Релизы</strong></a> · <a href="docs/EDITIONS.md"><strong>Редакции</strong></a> · <a href="PRIVACY_POLICY.md"><strong>Конфиденциальность</strong></a> · <a href="SECURITY_AUDIT.md"><strong>Аудит безопасности</strong></a> · <a href="CHANGELOG.md"><strong>Журнал изменений</strong></a> · <a href="CONTRIBUTING.md"><strong>Участие</strong></a> · <a href="https://github.com/team-ph4r0s/PharosSuite"><strong>Pharos Suite</strong></a> · <a href="https://app.lava.top/pharosteam"><strong>Поддержать</strong></a></p>

**PharosMessages** (`team.pharos.messages`) — Открытое приложение SMS/MMS для Android: живой приём SMS, контакты, дедупликация +7/8, проверка вложений через Arca и ноль телеметрии.

PharosMessages — автономное приложение для SMS/MMS из открытого пакета Pharos Suite. Работает как приложение сообщений по умолчанию без рекламы, трекеров и облачной фильтрации: живое обновление входящих SMS, определение контактов, объединение дублирующихся диалогов +7/8, проверка MMS-вложений через Arca, извлечение OTP-кодов, скрытие на экране блокировки, инспектор ссылок и правила спама выполняются локально на устройстве.

<div align="center">

| Фильтры спама и карантин | Список диалогов | Справка и руководство |
| :---: | :---: | :---: |
| <img src="docs/screenshots/messages-spam.png" width="220" alt="PharosMessages - Фильтры спама и карантин"> | <img src="docs/screenshots/messages-threads.png" width="220" alt="PharosMessages - Список диалогов"> | <img src="docs/screenshots/messages-help.png" width="220" alt="PharosMessages - Справка и руководство"> |

</div>

### Основные возможности

- Роль приложения SMS/MMS по умолчанию, живой приём входящих сообщений через ContentObserver и поддержка Dual-SIM
- Автоматическое определение имён контактов и объединение дублирующихся диалогов с номерами +7/8
- Безопасное открытие MMS-вложений через изолированный просмотрщик Arca с проверкой подписи и баннером статуса (включено по умолчанию) плюс опциональная резервная проверка в isolatedProcess
- Локальное извлечение одноразовых кодов (OTP) с защищённым копированием и скрытие текстов на экране блокировки
- Офлайн-инспектор ссылок перед открытием в браузере и подсчёт сегментов GSM-7 / UCS-2
- Локальные правила спама, карантин нежелательных диалогов и живое переключение локали RU/EN с корректными формами множественного числа
- Межприложенное действие «Создать заметку» в PharosNotes через :core:interop
- Шифрованные резервные копии PHAR02, добровольная E2EE-синхронизация и Zero-PII проверка обновлений (standard)

### Редакции Standard и Offline

Полное сравнение доступно в [docs/EDITIONS.md](docs/EDITIONS.md).

| Редакция | Разрешения манифеста | Назначение |
| --- | --- | --- |
| `offline` | Без `INTERNET`, `ACCESS_NETWORK_STATE`, `USE_EXACT_ALARM`, `MANAGE_EXTERNAL_STORAGE` | Полностью локальная работа, изолированные устройства, F-Droid и IzzyOnDroid |
| `standard` | `INTERNET` и `ACCESS_NETWORK_STATE` только для добровольных функций; без `USE_EXACT_ALARM` и `MANAGE_EXTERNAL_STORAGE` | Добровольная E2EE-синхронизация (выключена по умолчанию) и проверка обновлений |

### E2EE-синхронизация и проверка обновлений (Zero-PII)

- Облачная E2EE-синхронизация в `standard` выключена по умолчанию: Google Drive (`appDataFolder`, OAuth 2.0 PKCE), Яндекс Диск (`app:/` или WebDAV), Nextcloud/WebDAV (обязательный TLS). Локальный экспорт/импорт `.phvault` и Proton Drive через Android SAF bridge доступны в обеих редакциях.
- Проверка обновлений в `standard` обращается только к публичному GitHub Releases API (HTTPS `GET`) без телеметрии, cookies и идентификаторов устройства. Интервал по умолчанию — **7 дней** (настраивается **7–30 дней**, ручная проверка или полное отключение). В `offline` сетевые запросы полностью отсутствуют.

> **Единый хаб и обновления (опционально):** установить и обновлять приложение можно вместе с остальным пакетом через **[PharosSuite](https://github.com/team-ph4r0s/PharosSuite)** ([скачать APK](https://github.com/team-ph4r0s/PharosSuite/releases/latest/download/app-suite-standard-release.apk)) — **даже редакция `offline` (без разрешения `INTERNET`) может обновляться через `PharosSuite`** с проверкой SHA-256 и сертификата подписи. Прямая загрузка APK из этого репозитория по-прежнему полностью поддерживается.

### Сборка и тестирование

Требования: JDK 17+, Android SDK (`compileSdk 36`, `targetSdk 36`, `minSdk 26`), Gradle Wrapper.

```bash
./gradlew :app-messages:testStandardDebugUnitTest :app-messages:testOfflineDebugUnitTest :app-messages:assembleOfflineRelease
```

Дополнительные задачи:

```bash
./gradlew :app-messages:assembleStandardRelease
./gradlew :app-messages:lintStandardDebug
```

Параметры подписи передаются только через переменные окружения (`SIGNING_KEYSTORE_PATH`, `SIGNING_STORE_PASSWORD`, `SIGNING_KEY_ALIAS`, `SIGNING_KEY_PASSWORD`). Ключи и пароли нельзя коммитить в репозиторий.

### Проверка контрольных сумм и подписи релиза

```bash
sha256sum -c SHA256SUMS.txt
apksigner verify --print-certs <apk>
```

Ожидаемый отпечаток SHA-256 публичного сертификата подписи релиза:

```text
C7:10:1F:23:D6:23:75:F7:3F:DB:CC:E8:18:C8:D0:6B:0E:DC:7C:B7:73:CB:58:A3:B1:DC:B4:E7:3C:92:3A:ED
```

### Непрерывная интеграция (CI)

Основной сборочный раннер — выделенный `[self-hosted, windows, x64, oneplus8pro]` с автоматическим резервированием на `ubuntu-latest` при недоступности. Проверки `pull_request` выполняются строго на `ubuntu-latest`.

### Лицензия, атрибуция (GPL-3.0 §7(b)) и поддержка

Проект распространяется по лицензии **GPL-3.0-or-later с дополнительными условиями Section 7(b)** — см. [LICENSE](LICENSE) и [NOTICE](NOTICE).

- Оригинальный монорепозиторий: [https://github.com/team-ph4r0s/PharosSuite](https://github.com/team-ph4r0s/PharosSuite)
- Аккаунты организации (2): @team-ph4r0s, @ph4r0s-team
- Разработчики (3): @Johnny-Wickky, @bezpaniki-arch, @ghostoftheeleven
- Форки, зеркала и производные работы должны сохранять уведомление об авторских правах, текст лицензии GPL-3.0-or-later, ссылку на оригинальный репозиторий и атрибуцию указанных аккаунтов и авторов.
- Добровольная поддержка (Lava.top): [https://app.lava.top/pharosteam](https://app.lava.top/pharosteam)

---

<a id="english-version"></a>

## English version

**PharosMessages** (`team.pharos.messages`) — Open-source Android SMS/MMS app: live incoming SMS, contact resolution, +7/8 dedup, Arca attachment verification, zero telemetry.

PharosMessages is a standalone SMS/MMS messaging app from the open-source Pharos Suite. It works as a default messaging app with zero ads, trackers, or cloud scanning: live incoming SMS updates, contact resolution, +7/8 thread deduplication, Arca MMS attachment verification, OTP extraction, lock-screen redaction, link inspection, and spam quarantine all run locally on the device.

### Key Features

- Default SMS/MMS role handler with live incoming SMS observers and Dual-SIM support
- Live contact resolution and automatic +7/8 duplicate thread deduplication and unified routing
- Arca-verified MMS attachment handoff with pinned-signature verification banner (on by default) plus optional isolatedProcess guest fallback
- On-device OTP code extraction with sensitive clipboard flagging and lock-screen notification redaction
- Offline link safety inspector before opening URLs in a browser and real-time GSM-7 / UCS-2 segment counter
- Local spam rules, quarantine folder, and live RU/EN locale switching with proper plural forms
- Cross-app Create note action targeting PharosNotes via :core:interop
- Encrypted PHAR02 backups, opt-in E2EE sync, and zero-PII update checker (standard)

### Standard vs Offline Editions

See [docs/EDITIONS.md](docs/EDITIONS.md) for the full comparison.

| Edition | Manifest Permissions | Intended Use |
| --- | --- | --- |
| `offline` | No `INTERNET`, `ACCESS_NETWORK_STATE`, `USE_EXACT_ALARM`, or `MANAGE_EXTERNAL_STORAGE` | Strictly local operation, air-gapped devices, F-Droid, and IzzyOnDroid |
| `standard` | `INTERNET` and `ACCESS_NETWORK_STATE` for opt-in features only; no `USE_EXACT_ALARM` or `MANAGE_EXTERNAL_STORAGE` | Opt-in E2EE sync (off by default) and release update checker |

### E2EE Sync and Zero-PII Update Checker

- Opt-in E2EE cloud sync in `standard` is off by default: Google Drive (`appDataFolder`, OAuth 2.0 PKCE), Yandex Disk (`app:/` or WebDAV), and Nextcloud/WebDAV (TLS required). Local `.phvault` export/import and Proton Drive via the Android SAF bridge work in both editions.
- The `standard` update checker sends a minimal HTTPS `GET` to the public GitHub Releases API with zero telemetry, cookies, or device identifiers. Interval defaults to **7 days** (configurable **7–30 days**, manual check, or completely off). Completely absent in `offline`.

> **Optional unified hub & verified updates:** you can install and update this app alongside the rest of the suite through **[PharosSuite](https://github.com/team-ph4r0s/PharosSuite)** ([download APK](https://github.com/team-ph4r0s/PharosSuite/releases/latest/download/app-suite-standard-release.apk)) — **even the `offline` edition (zero `INTERNET` permission) can be updated through `PharosSuite`** with SHA-256 and signing-certificate verification. Direct standalone downloads from this repository remain fully supported.

### Build and Test

Requirements: JDK 17+, Android SDK (`compileSdk 36`, `targetSdk 36`, `minSdk 26`), Gradle Wrapper.

```bash
./gradlew :app-messages:testStandardDebugUnitTest :app-messages:testOfflineDebugUnitTest :app-messages:assembleOfflineRelease
```

Additional tasks:

```bash
./gradlew :app-messages:assembleStandardRelease
./gradlew :app-messages:lintStandardDebug
```

Release signing credentials are supplied exclusively via environment variables (`SIGNING_KEYSTORE_PATH`, `SIGNING_STORE_PASSWORD`, `SIGNING_KEY_ALIAS`, `SIGNING_KEY_PASSWORD`). Keystores and passwords must never be committed.

### Checksum and Signing Verification

```bash
sha256sum -c SHA256SUMS.txt
apksigner verify --print-certs <apk>
```

Expected public release signing certificate SHA-256 fingerprint:

```text
C7:10:1F:23:D6:23:75:F7:3F:DB:CC:E8:18:C8:D0:6B:0E:DC:7C:B7:73:CB:58:A3:B1:DC:B4:E7:3C:92:3A:ED
```

### Continuous Integration (CI)

Primary runner: dedicated `[self-hosted, windows, x64, oneplus8pro]` with automatic failover to `ubuntu-latest` when unavailable. All `pull_request` jobs run strictly on `ubuntu-latest`.

### License, Attribution (GPL-3.0 §7(b)), and Support

This project is licensed under **GPL-3.0-or-later with Section 7(b) Additional Terms** — see [LICENSE](LICENSE) and [NOTICE](NOTICE).

- Original monorepo: [https://github.com/team-ph4r0s/PharosSuite](https://github.com/team-ph4r0s/PharosSuite)
- Organization accounts (2): @team-ph4r0s, @ph4r0s-team
- Developers (3): @Johnny-Wickky, @bezpaniki-arch, @ghostoftheeleven
- Forks, mirrors, and derivative works must preserve the copyright notice, the GPL-3.0-or-later license text, the original repository URL, and attribution to the listed accounts and developers.
- Voluntary support (Lava.top): [https://app.lava.top/pharosteam](https://app.lava.top/pharosteam)
