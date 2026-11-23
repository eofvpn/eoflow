# EOFLOW — официальные сборки приложения

Официальные установочные файлы приложения **EOFLOW** от **EOF YOMI LABS LTD**.

Сайт: [eofvpn.app](https://eofvpn.app) · Поддержка: [user@eof.support](mailto:user@eof.support) · Telegram: [@eofvpncc](https://t.me/eofvpncc)

Все файлы публикуются только в разделе [Releases](https://github.com/eofvpn/eoflow/releases). Релизы разделены по платформам:

- `android-vX.Y.Z` — Android и Android TV;
- `windows-vX.Y.Z` — Windows;
- `linux-vX.Y.Z` — Linux (Ubuntu, Debian).

## Актуальные версии

| Платформа | Устройства | Версия | Файл |
|---|---|---|---|
| Android | Любые смартфоны, планшеты и Android TV, Android 8.0+ | 6.1.15 (сборка 6042) | [EOFLOW-6.1.15-android-universal.apk](https://github.com/eofvpn/eoflow/releases/download/android-v6.1.15/EOFLOW-6.1.15-android-universal.apk) |
| Android | 64-битный процессор ARM (ARM64): большинство современных смартфонов, планшетов и телевизоров | 6.1.15 (сборка 6042) | [EOFLOW-6.1.15-android-arm64-v8a.apk](https://github.com/eofvpn/eoflow/releases/download/android-v6.1.15/EOFLOW-6.1.15-android-arm64-v8a.apk) |
| Android | 32-битный процессор ARM (ARMv7): старые и бюджетные смартфоны и TV-приставки | 6.1.15 (сборка 6042) | [EOFLOW-6.1.15-android-armeabi-v7a.apk](https://github.com/eofvpn/eoflow/releases/download/android-v6.1.15/EOFLOW-6.1.15-android-armeabi-v7a.apk) |
| Android | Процессор x86_64 (Intel/AMD): Chromebook, эмуляторы, некоторые планшеты и приставки | 6.1.15 (сборка 6042) | [EOFLOW-6.1.15-android-x86_64.apk](https://github.com/eofvpn/eoflow/releases/download/android-v6.1.15/EOFLOW-6.1.15-android-x86_64.apk) |
| Windows | Компьютеры и ноутбуки | 6.1.15 | [EOFLOW-6.1.15-windows-setup.exe](https://github.com/eofvpn/eoflow/releases/download/windows-v6.1.15/EOFLOW-6.1.15-windows-setup.exe) |
| Linux | Ubuntu 24.04+ и Debian 13+, процессоры Intel/AMD (x86_64) | 6.1.15 (сборка 6042) | [EOFLOW-6.1.15-linux-amd64.deb](https://github.com/eofvpn/eoflow/releases/download/linux-v6.1.15/EOFLOW-6.1.15-linux-amd64.deb) |
| Linux | Ubuntu 24.04+ и Debian 13+, процессоры ARM64 | 6.1.15 (сборка 6042) | [EOFLOW-6.1.15-linux-arm64.deb](https://github.com/eofvpn/eoflow/releases/download/linux-v6.1.15/EOFLOW-6.1.15-linux-arm64.deb) |

Предыдущие версии доступны в разделе [Releases](https://github.com/eofvpn/eoflow/releases).

## Android

**Какой файл выбрать**

- `EOFLOW-…-android-universal.apk` — универсальная сборка для любого устройства. Если не уверены — берите её.
- `EOFLOW-…-android-arm64-v8a.apk` — облегчённая сборка для 64-битных процессоров ARM. Подходит большинству смартфонов, планшетов и телевизоров последних лет.
- `EOFLOW-…-android-armeabi-v7a.apk` — облегчённая сборка для 32-битных процессоров ARM: старые и бюджетные устройства. Если сборка ARM64 не устанавливается — попробуйте эту.
- `EOFLOW-…-android-x86_64.apk` — сборка для устройств на процессорах Intel и AMD.

Облегчённые сборки занимают примерно в три раза меньше места, чем универсальная.

**Android TV**

Все сборки работают на Android TV. Для большинства телевизоров и приставок подходит `arm64-v8a`. Если она не устанавливается — используйте `armeabi-v7a` или универсальную сборку.

**Установка из файла**

1. Скачайте APK на устройство.
2. Откройте файл и разрешите установку из этого источника, если система попросит.
3. Нажмите «Установить».

Приложение также доступно в магазинах:

- [Google Play](https://play.google.com/store/apps/details?id=cc.eofvpn.app)
- [Huawei AppGallery](https://appgallery.huawei.ru/app/C113896727)

## Windows

1. Скачайте `EOFLOW-…-windows-setup.exe`.
2. Запустите установщик и следуйте инструкциям.

## Linux

Пакеты .deb для Ubuntu 24.04+ и Debian 13+.

- `EOFLOW-…-linux-amd64.deb` — компьютеры и ноутбуки с процессорами Intel/AMD. Если не уверены — берите его.
- `EOFLOW-…-linux-arm64.deb` — устройства с 64-битным процессором ARM.

1. Скачайте пакет для своей архитектуры. Узнать её можно командой `dpkg --print-architecture`.
2. Установите его, находясь в папке с файлом:

```
sudo apt install ./EOFLOW-6.1.15-linux-amd64.deb
```

Недостающие зависимости apt установит сам.

## Проверка подлинности

Все Android-сборки подписаны одним сертификатом разработчика (идентификатор приложения `cc.eofvpn.app`):

```
SHA-256: 07:E5:C2:FA:BF:18:CA:FE:71:ED:6A:A5:A9:59:1C:57:BD:57:C0:A7:0E:40:42:86:55:EA:FA:55:8C:57:98:FA
```

Установщик для Windows подписан цифровой подписью компании **EOF YOMI LABS LTD** (сертификат выдан SSL.com). Проверить: правый клик по файлу → «Свойства» → «Цифровые подписи».

```
Отпечаток сертификата (SHA-1): E8F8C859814A60C3C6D513DF61A9D1895813E8C1
```

Контрольные суммы SHA-256 файлов:

| Файл | SHA-256 |
|---|---|
| EOFLOW-6.1.15-android-universal.apk | `0006c4ef01d13d97efbbef5d8bda624c4ae7c66c4216091b545a8301b5ee3dc4` |
| EOFLOW-6.1.15-android-arm64-v8a.apk | `4f6ca8c1abcbb5bf90abb8aeea9459f5fbebcd10aad63b3d0433b9466e28c4a0` |
| EOFLOW-6.1.15-android-armeabi-v7a.apk | `40a8e0bfbf2cd01a4a4e09b72cbb2bca235db9101245e0a1916229f557db9b45` |
| EOFLOW-6.1.15-android-x86_64.apk | `29db885270128b3ffb399e0c03bc332cbefffba0fa3cbf669b2f15229c3e667a` |
| EOFLOW-6.1.15-windows-setup.exe | `98b08ebe338b0be53dc170531bc79c416dd957f6b9586e2dd772468d62c0b447` |
| EOFLOW-6.1.15-linux-amd64.deb | `a8c84e1a03f49c2cd0d0983bc549d9b034ed6bb7626ebe5a11ae346c381a7c5b` |
| EOFLOW-6.1.15-linux-arm64.deb | `a044384205faa4a155be4b64fb60d34aef0b71ad3566831edc8dbd1e346adb53` |

Проверить сумму скачанного файла:

- macOS / Linux: `shasum -a 256 <файл>`
- Windows (PowerShell): `Get-FileHash <файл> -Algorithm SHA256`

Скачивайте EOFLOW только из этого репозитория, с сайта [eofvpn.app](https://eofvpn.app) или из официальных магазинов приложений.
