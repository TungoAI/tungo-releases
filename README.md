<div align="center">

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/logo-dark.svg" />
  <img alt="Tungo" src=".github/logo.svg" width="240" />
</picture>

<br />
<br />

<b>Русский</b> · <a href="README.kk.md">Қазақша</a> · <a href="README.en.md">English</a>

<br />

**Расширение для 1С и Tungo Connector — официальные файлы для скачивания**

<br />

| Программа | Версия | Скачать |
| :--- | :---: | :---: |
| **Расширение Tungo для 1С** | <!--onec-extension-->[1.0.2](https://github.com/TungoAI/tungo-releases/releases/tag/onec-extension-v1.0.2)<!--/onec-extension--> | [**Скачать .cfe**](https://api.tungo.kz/v1/public/downloads/onec-extension) |
| **Tungo Connector · Windows** | <!--connector-->[1.1.10](https://github.com/TungoAI/tungo-releases/releases/tag/connector-v1.1.10)<!--/connector--> | [**Скачать .exe**](https://api.tungo.kz/v1/public/downloads/connector?os=windows&arch=amd64) |
| **Tungo Connector · Mac** | <!--connector-->[1.1.10](https://github.com/TungoAI/tungo-releases/releases/tag/connector-v1.1.10)<!--/connector--> | [**Скачать .pkg**](https://api.tungo.kz/v1/public/downloads/connector?os=darwin&arch=arm64) |

<sub>Ссылки всегда ведут на последний выпуск · [все версии](https://github.com/TungoAI/tungo-releases/releases) · [tungo.kz/download](https://tungo.kz/download)</sub>

</div>

---

## Что это

- **Расширение Tungo для 1С** — Tungo прямо в окне «1С:Бухгалтерии для Казахстана»: чат с ИИ-бухгалтером и одобрение его предложений, не выходя из 1С.
- **Tungo Connector** — программа для компьютера в офисе, если база 1С стоит у вас, а не в облаке. Соединяет 1С с Tungo без белого IP и настройки сети, обновляется сама.

Если 1С в 1С:Фреш или в облаке провайдера — Connector не нужен: [какой способ выбрать](https://docs.tungo.kz/1c/overview).

## Установка

<details>
<summary><b>Как установить расширение</b></summary>

<br />

1. В 1С: «Администрирование» → «Печатные формы, отчёты и обработки» → «Расширения».
2. «Добавить из файла» и выберите `Tungo.cfe` (если Tungo уже стоит — «Обновить из файла»).
3. Снимите у расширения флажок «Безопасный режим».
4. Дайте пользователям роль «Использование Tungo» и перезапустите 1С.

Нужны «1С:Бухгалтерия для Казахстана» 3.0 и платформа 8.3.14 или новее. В облаке 1С расширение ставит поддержка провайдера.

</details>

<details>
<summary><b>Как установить Tungo Connector</b></summary>

<br />

1. Запустите установщик: Windows — `.exe`, Mac — `.pkg`.
2. В окне программы отметьте базу 1С.
3. Нажмите «Подключить к Tungo», выберите компанию в браузере и подтвердите число из окна программы.

Windows 10/11 или Server 2016+ (64 бит), macOS 12+. Если система предупреждает о неизвестном издателе: Windows — «Подробнее» → «Выполнить в любом случае»; Mac — «Системные настройки» → «Конфиденциальность и безопасность» → «Всё равно открыть».

</details>

## Обновление

Tungo Connector обновляется сам. Расширение обновляет администратор 1С: «Расширения» → Tungo → «Обновить из файла».

## Поддержка

Через личный кабинет Tungo — [app.tungo.kz](https://app.tungo.kz) → «Центр помощи». Условия — [tungo.kz/legal](https://tungo.kz/legal).
