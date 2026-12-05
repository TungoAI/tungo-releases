<div align="center">

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/logo-dark.svg" />
  <img alt="Tungo" src=".github/logo.svg" width="240" />
</picture>

<br />
<br />

<a href="README.md">Русский</a> · <a href="README.kk.md">Қазақша</a> · <b>English</b>

<br />

**1C extension and Tungo Connector — official downloads**

<br />

| Program | Version | Download |
| :--- | :---: | :---: |
| **Tungo extension for 1C** | <!--onec-extension-->[1.0.2](https://github.com/TungoAI/tungo-releases/releases/tag/onec-extension-v1.0.2)<!--/onec-extension--> | [**Download .cfe**](https://api.tungo.kz/v1/public/downloads/onec-extension) |
| **Tungo Connector · Windows** | <!--connector-->[1.1.14](https://github.com/TungoAI/tungo-releases/releases/tag/connector-v1.1.14)<!--/connector--> | [**Download .exe**](https://api.tungo.kz/v1/public/downloads/connector?os=windows&arch=amd64) |
| **Tungo Connector · Mac** | <!--connector-->[1.1.14](https://github.com/TungoAI/tungo-releases/releases/tag/connector-v1.1.14)<!--/connector--> | [**Download .pkg**](https://api.tungo.kz/v1/public/downloads/connector?os=darwin&arch=arm64) |

<sub>Links always point to the latest release · [all versions](https://github.com/TungoAI/tungo-releases/releases) · [tungo.kz/download](https://tungo.kz/download)</sub>

</div>

---

## What it is

- **Tungo extension for 1C** — Tungo right inside 1C:Accounting for Kazakhstan: chat with the AI accountant and approve its proposals without leaving 1C.
- **Tungo Connector** — an app for an office computer when your 1C database runs on your own server, not in the cloud. Connects 1C to Tungo without a public IP or network setup and updates itself.

If your 1C is in 1C:Fresh or a provider's cloud, you don't need the Connector: [which option to choose](https://docs.tungo.kz/1c/overview).

## Installation

<details>
<summary><b>How to install the extension</b></summary>

<br />

1. In 1C: Administration → Print forms, reports and data processors → Extensions.
2. Click Add from file and choose `Tungo.cfe` (if Tungo is already installed — Update from file).
3. Clear the Safe mode checkbox for the extension.
4. Give users the Tungo usage role and restart 1C.

Requires 1C:Accounting for Kazakhstan 3.0 and platform 8.3.14 or later. In a 1C cloud, the provider's support installs the extension.

</details>

<details>
<summary><b>How to install Tungo Connector</b></summary>

<br />

1. Run the installer: Windows — `.exe`, Mac — `.pkg`.
2. Select your 1C database in the app window.
3. Click Connect to Tungo, choose the company in the browser and confirm the number shown in the app.

Windows 10/11 or Server 2016+ (64-bit), macOS 12+. If the system warns about an unknown publisher: Windows — More info → Run anyway; Mac — System Settings → Privacy & Security → Open Anyway.

</details>

## Updates

Tungo Connector updates itself. The 1C administrator updates the extension: Extensions → Tungo → Update from file.

## Support

Through your Tungo account — [app.tungo.kz](https://app.tungo.kz) → Help center. Terms — [tungo.kz/legal](https://tungo.kz/legal).
