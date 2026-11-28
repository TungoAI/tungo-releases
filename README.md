<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/logo-dark.svg">
    <img src=".github/logo.svg" alt="Tungo" width="220">
  </picture>
</p>

<p align="center"><b>Русский</b> · <a href="README.kk.md">Қазақша</a> · <a href="README.en.md">English</a></p>

# Tungo — файлы для скачивания

Официальные выпуски программ [Tungo](https://tungo.kz) — ИИ-бухгалтера для «1С:Бухгалтерии для Казахстана»:
**расширение Tungo для 1С** и **Tungo Connector** для Windows и Mac.

## Скачать последнюю версию

<!-- Номера версий в таблице обновляют сами скрипты выпуска (tungo-1c: tools/release.sh, tungo-connector:
     scripts/release.sh) — между метками onec-extension и connector; метки не удаляйте. -->

| Программа | Версия | Скачать |
|---|---|---|
| Расширение Tungo для 1С | <!--onec-extension-->[0.4.14](https://github.com/TungoAI/tungo-releases/releases/tag/onec-extension-v0.4.14)<!--/onec-extension--> | [**Скачать Tungo.cfe**](https://api.tungo.kz/v1/public/downloads/onec-extension) |
| Tungo Connector для Windows | <!--connector-->[1.1.5](https://github.com/TungoAI/tungo-releases/releases/tag/connector-v1.1.5)<!--/connector--> | [**Скачать для Windows**](https://api.tungo.kz/v1/public/downloads/connector?os=windows&arch=amd64) |
| Tungo Connector для Mac (Apple M и Intel) | <!--connector-->[1.1.5](https://github.com/TungoAI/tungo-releases/releases/tag/connector-v1.1.5)<!--/connector--> | [**Скачать для Mac**](https://api.tungo.kz/v1/public/downloads/connector?os=darwin&arch=arm64) |

Кнопки всегда ведут на файл из последнего выпуска в этом репозитории. Та же страница на сайте —
[tungo.kz/download](https://tungo.kz/download). Все версии:
[расширение](https://github.com/TungoAI/tungo-releases/releases?q=onec-extension-v&expanded=true) ·
[Tungo Connector](https://github.com/TungoAI/tungo-releases/releases?q=connector-v&expanded=true).

## Что это

- **Расширение Tungo для 1С** (`Tungo.cfe`) — Tungo прямо в окне 1С: чат с ИИ-бухгалтером, кнопки «Проверить в Tungo»
  и «Спросить Tungo» в документах, одобрение предложений Tungo, не выходя из 1С.
- **Tungo Connector** — программа для компьютера в офисе. Нужна, если база 1С стоит у вас, а не в облаке: соединяет
  её с Tungo без белого IP-адреса и настройки сети. Обновляется сама.

Если ваша 1С в 1С:Фреш или в облаке провайдера, программа в офисе не нужна —
см. [«Подключить 1С: какой способ выбрать»](https://docs.tungo.kz/1c/overview).

## Системные требования

**Расширение**
- «1С:Бухгалтерия для Казахстана», редакция 3.0 ([как проверить свою 1С](https://docs.tungo.kz/1c/supported)).
- Платформа 1С:Предприятие 8.3.14 или новее.
- Ставит администратор 1С.

**Tungo Connector**
- Windows 10/11 или Windows Server 2016 и новее (64 бит); или macOS 12 и новее (Apple M и Intel).
- Компьютер в офисе с доступом к базе 1С и выходом в интернет.

## Установка расширения

1. Скачайте [`Tungo.cfe`](https://api.tungo.kz/v1/public/downloads/onec-extension).
2. В 1С откройте «Администрирование» → «Печатные формы, отчёты и обработки» → «Расширения».
3. Нажмите «Добавить из файла» и выберите файл. Если Tungo уже стоит — выберите его и «Обновить из файла».
4. Снимите у расширения Tungo флажок «Безопасный режим» — иначе 1С не даст ему связаться с Tungo.
5. Дайте пользователям роль «Использование Tungo» и перезапустите 1С.

В облаке 1С расширение устанавливает поддержка провайдера — передайте им файл или ссылку.

## Установка Tungo Connector

1. Скачайте установщик: [Windows](https://api.tungo.kz/v1/public/downloads/connector?os=windows&arch=amd64) ·
   [Mac](https://api.tungo.kz/v1/public/downloads/connector?os=darwin&arch=arm64).
2. **Windows:** запустите `.exe` и ответьте «Да» на вопрос о правах. **Mac:** откройте `.pkg` → «Продолжить» →
   «Установить». Откроется окно программы.
3. Отметьте базу 1С и проверьте имя, под которым входите в 1С.
4. Нажмите «Подключить к Tungo» — откроется Tungo в браузере. Выберите компанию и нажмите число, которое показано
   в окне программы.

**Если система предупреждает.** У программы пока нет сертификата подписи кода, поэтому Windows и macOS спрашивают
подтверждение. Windows: в окне «Система Windows защитила ваш компьютер» нажмите «Подробнее» → «Выполнить в любом
случае». Mac: «Системные настройки» → «Конфиденциальность и безопасность» → «Всё равно открыть».

## Обновление

- **Tungo Connector обновляется сам**: проверяет обновления через минуту после запуска и затем раз в 6 часов
  и ставит только выпуск с подписью Tungo. Ничего скачивать вручную не нужно.
- **Расширение** обновляет администратор 1С: «Расширения» → Tungo → «Обновить из файла» → новый `Tungo-<версия>.cfe`,
  затем перезапустить 1С. Что изменилось — в заметках к выпуску.

## Что в выпуске

Теги: `onec-extension-v<версия>` — расширение, `connector-v<версия>` — Tungo Connector.

| Файл | Для чего |
|---|---|
| `Tungo-<версия>.cfe` | расширение для 1С |
| `TungoConnector-<версия>.exe` | установщик для Windows |
| `TungoConnector-<версия>.pkg` | установщик для Mac (Apple M и Intel) |
| `TungoConnector-<версия>-mac.zip` | то же приложение для Mac в zip — запасной вариант |
| `tungo-connector-<версия>-darwin-*` | для самообновления на Mac, скачивать не нужно |
| `manifest.json` | служебное описание выпуска для Tungo |

Выпуски с тегами `v1.0.0` и `v1.1.4` — архивные, из первой схемы раздачи.

## Поддержка

Вопросы и проблемы — через личный кабинет Tungo ([app.tungo.kz](https://app.tungo.kz)): «Центр помощи» →
«Написать нам». Сообщения о проблемах в этом репозитории не принимаются.

## Условия

Программы предоставляются для работы с сервисом Tungo на [условиях использования (публичной оферте)](https://tungo.kz/legal/terms);
все документы — на [tungo.kz/legal](https://tungo.kz/legal). Исходный код в этом репозитории не публикуется.
