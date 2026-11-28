<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/logo-dark.svg">
    <img src=".github/logo.svg" alt="Tungo" width="220">
  </picture>
</p>

<p align="center"><a href="README.md">Русский</a> · <a href="README.kk.md">Қазақша</a> · <b>English</b></p>

# Tungo — downloads

Official releases of [Tungo](https://tungo.kz), the AI accountant for 1С:Бухгалтерия для Казахстана (1C:Accounting
for Kazakhstan): the **Tungo extension for 1C** and **Tungo Connector** for Windows and Mac.

## Download the latest version

<!-- Version numbers in this table are updated by the release scripts (tungo-1c: tools/release.sh, tungo-connector:
     scripts/release.sh) between the onec-extension and connector markers; do not remove the markers. -->

| Program | Version | Download |
|---|---|---|
| Tungo extension for 1C | <!--onec-extension-->[0.4.14](https://github.com/TungoAI/tungo-releases/releases/tag/onec-extension-v0.4.14)<!--/onec-extension--> | [**Download Tungo.cfe**](https://api.tungo.kz/v1/public/downloads/onec-extension) |
| Tungo Connector for Windows | <!--connector-->[1.1.5](https://github.com/TungoAI/tungo-releases/releases/tag/connector-v1.1.5)<!--/connector--> | [**Download for Windows**](https://api.tungo.kz/v1/public/downloads/connector?os=windows&arch=amd64) |
| Tungo Connector for Mac (Apple silicon and Intel) | <!--connector-->[1.1.5](https://github.com/TungoAI/tungo-releases/releases/tag/connector-v1.1.5)<!--/connector--> | [**Download for Mac**](https://api.tungo.kz/v1/public/downloads/connector?os=darwin&arch=arm64) |

The buttons always point to the file from the latest release in this repository. The same page on the website:
[tungo.kz/download](https://tungo.kz/download). All versions:
[extension](https://github.com/TungoAI/tungo-releases/releases?q=onec-extension-v&expanded=true) ·
[Tungo Connector](https://github.com/TungoAI/tungo-releases/releases?q=connector-v&expanded=true).

## What is this

- **Tungo extension for 1C** (`Tungo.cfe`) — Tungo right inside the 1C window: chat with the AI accountant,
  «Проверить в Tungo» (check in Tungo) and «Спросить Tungo» (ask Tungo) buttons in documents, and approval of Tungo's
  suggestions without leaving 1C.
- **Tungo Connector** — a program for an office computer. You need it if your 1C database runs on your own computer
  or server rather than in the cloud: it connects the database to Tungo without a public IP address or network setup.
  It updates itself.

If your 1C runs in 1С:Фреш (1C:Fresh) or in a provider's cloud, you do not need the office program — see
[«Подключить 1С: какой способ выбрать»](https://docs.tungo.kz/1c/overview) (Russian).

## System requirements

**Extension**
- 1С:Бухгалтерия для Казахстана, edition 3.0 ([which 1C is supported](https://docs.tungo.kz/1c/supported), Russian).
- 1С:Предприятие platform 8.3.14 or later.
- Installed by the 1C administrator.

**Tungo Connector**
- Windows 10/11 or Windows Server 2016 and later (64-bit); or macOS 12 and later (Apple silicon and Intel).
- An office computer with access to the 1C database and to the internet.

## Installing the extension

1. Download [`Tungo.cfe`](https://api.tungo.kz/v1/public/downloads/onec-extension).
2. In 1C, open «Администрирование» → «Печатные формы, отчёты и обработки» → «Расширения»
   (Administration → Print forms, reports and data processors → Extensions).
3. Click «Добавить из файла» (Add from file) and select the file. If Tungo is already installed, select it and click
   «Обновить из файла» (Update from file).
4. Clear the «Безопасный режим» (Safe mode) checkbox for the Tungo extension — otherwise 1C will not let it reach Tungo.
5. Give users the «Использование Tungo» (Tungo usage) role and restart 1C.

If your 1C is in the cloud, the provider's support team installs the extension — send them the file or the link.

## Installing Tungo Connector

1. Download the installer: [Windows](https://api.tungo.kz/v1/public/downloads/connector?os=windows&arch=amd64) ·
   [Mac](https://api.tungo.kz/v1/public/downloads/connector?os=darwin&arch=arm64).
2. **Windows:** run the `.exe` and answer “Yes” to the permission prompt. **Mac:** open the `.pkg` and follow
   the installer steps. The program window opens afterwards.
3. Tick the 1C database and check the user name you sign in to 1C with.
4. Click «Подключить к Tungo» (Connect to Tungo) — Tungo opens in your browser. Choose the company and click the number
   shown in the program window.

**If the system shows a warning.** The program does not have a code signing certificate yet, so Windows and macOS ask
for confirmation. Windows: in the “Windows protected your PC” window click “More info” → “Run anyway”. Mac: open
“System Settings” → “Privacy & Security” and click “Open Anyway”.

## Updates

- **Tungo Connector updates itself**: it checks for updates one minute after start and then every 6 hours, and installs
  only a release signed by Tungo. You do not need to download anything by hand.
- **The extension** is updated by the 1C administrator: «Расширения» → Tungo → «Обновить из файла» → the new
  `Tungo-<version>.cfe`, then restart 1C. What changed is in the release notes.

## What a release contains

Tags: `onec-extension-v<version>` — the extension, `connector-v<version>` — Tungo Connector.

| File | Purpose |
|---|---|
| `Tungo-<version>.cfe` | extension for 1C |
| `TungoConnector-<version>.exe` | Windows installer |
| `TungoConnector-<version>.pkg` | Mac installer (Apple silicon and Intel) |
| `TungoConnector-<version>-mac.zip` | the same Mac app as a zip — fallback option |
| `tungo-connector-<version>-darwin-*` | used for self-update on Mac, no need to download |
| `manifest.json` | service description of the release for Tungo |

Releases tagged `v1.0.0` and `v1.1.4` are archived copies from the first distribution scheme.

## Support

Questions and problems — through your Tungo account ([app.tungo.kz](https://app.tungo.kz)): «Центр помощи» (Help
center) → «Написать нам» (Write to us). Issues in this repository are not accepted.

## Terms

The programs are provided for use with the Tungo service under the [terms of use (public offer)](https://tungo.kz/legal/terms);
all documents are at [tungo.kz/legal](https://tungo.kz/legal). Source code is not published in this repository.
