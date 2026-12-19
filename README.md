<div align="center">

# 🖤 DynaNotch (dynamic notch)

**Динамический нотч для Windows 11**

Музыка, лимиты ИИ, заряд устройств и уведомления в вырезе у верхнего края экрана

![Windows 11](https://img.shields.io/badge/Windows_11-0078D4?style=for-the-badge&logo=windows11&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white)
![Без прав админа](https://img.shields.io/badge/без_прав_админа-2ea44f?style=for-the-badge)

### [⬇️ Скачать DynaNotch](../../releases/latest)

[🇷🇺 Русский](#-возможности) • [🇬🇧 English](#-english)

</div>

---

## ✨ Возможности

| | |
|---|---|
| 🎵 **Музыка** | Обложка, пауза, переключение треков, эквалайзер |
| 🤖 **Лимиты ИИ** | Claude, Codex и Antigravity: проценты и время до сброса, предупреждение на 80% и 95%, свои карточки |
| 🔔 **Уведомления** | «Claude готов» и «ждёт ответа», клик открывает приложение |
| ❓ **Вопросы Claude** | Вопрос с 2–3 вариантами приходит в вырез кнопками: нажми, и ответ уйдёт в Claude |
| 📞 **Звонки Telegram** | Карточка звонка: принять, отклонить, микрофон, демонстрация экрана |
| ⬇️ **Загрузки** | Сколько скачано, осталось, скорость и папка |
| 📋 **Буфер и заряд** | «Скопирован текст» и «Заряжено 100%» |
| 🔋 **Заряд** | Ноутбук, мышка, клавиатура, наушники |
| 🔊 **Звук и яркость** | HUD в стиле iOS, переключение выхода одной кнопкой |
| 🌤️ **Погода** | Прямо в открытой панели |
| 🔴 **Приватность** | Точка, когда работают микрофон или камера |
| 🌐 **Браузер** | Вырез сжимается в тонкую полоску и не мешает вкладкам |
| ⚡ **Быстрый старт** | Запускается сразу при входе в Windows |

## 📦 Установка

1. Скачай `DynaNotch-Setup.exe` из [релизов](../../releases/latest) и запусти.
2. Нажми «Да». Готово.

> [!NOTE]
> Файл не подписан. Если Windows предупредит, нажми **Подробнее → Выполнить в любом случае**.

Удаление: **Параметры → Приложения → DynaNotch**.

## 🔌 Подключение Claude, Codex и Antigravity

Отдельных настроек нет: программа сама находит вход, который уже есть на компьютере. Нужен вход именно в консольной версии (CLI), одного входа в приложении Claude мало.

**Claude** (подписка Pro или Max). Выполни в PowerShell по очереди:

```powershell
irm https://claude.ai/install.ps1 | iex
```

```powershell
claude auth login
```

**Codex** (аккаунт ChatGPT, нужен [Node.js](https://nodejs.org)):

```powershell
npm install -g @openai/codex
```

```powershell
codex login
```

**Antigravity** (аккаунт Google, консольная версия `agy`):

```powershell
irm https://antigravity.google/cli/install.ps1 | iex
```

```powershell
agy login
```

Лимиты программа спрашивает у самого `agy` (`agy usage --json`), токены Antigravity она не читает.

Открой панель: на карточке появятся проценты. Обычно это занимает несколько секунд, максимум 5 минут. Если на карточке написано **«нажми, чтобы войти»**, нажми на неё и заверши вход в браузере.

Уведомления «готов» и «ждёт ответа» приходят от сессий Claude Code и Codex на этом ПК. Обычный чат в приложении их не даёт.

Другой агент добавляется карточкой, см. **«Как добавить свой ИИ»** ниже. Для него доступны открытие по клику и лимиты из твоей команды, уведомлений нет.

---

## 🎛️ Управление

| Действие | Результат |
|---|---|
| 🖱️ Навести на вырез | Открыть панель |
| ⚙️ Шестерёнка в открытой панели | Настройки |
| ⌨️ `Ctrl` + `Alt` + `D` | Открыть или закрыть панель |
| 👆 Клик по карточке ИИ | Открыть это приложение |

<details>
<summary><b>⚙️ Все настройки</b></summary>

<br>

| Настройка | Что делает |
|---|---|
| 🚀 Запускать с Windows | Старт при входе в систему |
| 🔔 Уведомления Claude и Codex | «Готов» и «ждёт ответа» |
| 🔊 Громкость и яркость в вырезе | Вместо стандартных окошек Windows |
| 🌤️ Погода | Погода в открытой панели |
| 🔋 Заряд устройств | Ноутбук, мышка, наушники |
| 📏 Узкий вырез | Короче в свёрнутом виде |
| 🤖 Лимиты ИИ | Кольцо в вырезе и карточки в панели |
| ✴️ Карточка Claude | Показать или скрыть |
| 🤖 Лимиты ИИ… | Страница с плитками Claude, Codex и Antigravity: включай нужные карточки и выбирай, чей лимит виден в свёрнутом вырезе |
| ➕ Свои ИИ | Файл со своими карточками |
| ⬆️ Проверить обновления | Проверяет и ставит новую версию |
| 🇬🇧 Английский интерфейс | Надписи в настройках на английском |
| 🚪 Выход | Закрыть программу |

</details>

<details>
<summary><b>➕ Как добавить свой ИИ</b></summary>

<br>

Нажми **Свои ИИ** в настройках. Одна строка на один ИИ, до четырёх:

```text
Имя | что открыть | команда для лимитов (необязательно)

Gemini | https://gemini.google.com
Мой | https://example.com | python C:\scripts\my_limits.py
```

Команда должна печатать строки вида `5ч|40`: метка и сколько процентов потрачено.

</details>

<details>
<summary><b>🔒 Приватность</b></summary>

<br>

- Для лимитов программа читает твой вход Claude и Codex на этом ПК и отправляет запрос только в Anthropic и OpenAI; лимиты Antigravity даёт его же `agy`.
- Уведомления берутся из локальных логов этих программ. Текст сообщений не сохраняется; единственное исключение: вопрос Claude с вариантами ответа держится в памяти, пока он открыт.
- Буфер обмена: показывается только тип (текст, файл, картинка), содержимое не читается.
- Загрузки: программа смотрит папку «Загрузки» и копию истории браузера (на минуту, затем удаляет), чтобы узнать размер файла.
- Для погоды используется местоположение из Windows, округлённое примерно до 1 км, и сервис open-meteo.
- Проверка обновлений: раз в 6 часов программа запрашивает `latest.json` и установщик с GitHub. Больше ничего не отправляется.
- Других сетевых запросов нет. Заряд мышки и наушников читается с устройств напрямую.

</details>

---

## 🇬🇧 English

A dynamic notch for Windows 11: music, AI limits, batteries and notifications in a cutout at the top of your screen. The interface is in Russian by default; an English switch is in settings (the notices are still Russian).

<details>
<summary><b>Read more</b></summary>

<br>

| | |
|---|---|
| 🎵 **Music** | Cover art, pause, track switching, equalizer |
| 🤖 **AI limits** | Claude, Codex and Antigravity usage and reset time, custom cards; pick the cards and the collapsed-notch limit on the AI limits page in settings |
| 🔔 **Notifications** | "Done" and "waiting for you", click to open the app |
| 🔋 **Battery** | Laptop, mouse, headphones |
| 🔊 **Sound and brightness** | iOS-style HUD, one-button output switching |
| 🌤️ **Weather** | Right in the open panel |
| 🔴 **Privacy** | Dot while the microphone or camera is in use |
| 🌐 **Browser** | Shrinks to a thin strip, so tabs stay free |
| ⚡ **Fast start** | Launches right at Windows sign-in |

**Install:** download `DynaNotch-Setup.exe` from [releases](../../releases/latest), run it, choose "Yes". No admin rights needed. The file is not signed: choose **More info → Run anyway** if Windows warns you.

**Connect Claude / Codex / Antigravity:** sign in with the CLI and DynaNotch picks it up by itself. Claude (Pro or Max): `irm https://claude.ai/install.ps1 | iex`, then `claude auth login`. Codex (ChatGPT account, needs Node.js): `npm install -g @openai/codex`, then `codex login`. Antigravity (Google account): `irm https://antigravity.google/cli/install.ps1 | iex`, then `agy login`; limits come from `agy usage --json`. Signing in to the desktop app alone is not enough. Notifications come from Claude Code and Codex sessions on this PC. Other agents can be added as custom cards (no notifications).

**Controls:** hover to open, the gear in the open panel for settings, `Ctrl` + `Alt` + `D` to toggle the panel.

**Privacy:** AI limits use your own sign-in on this PC and are requested only from Anthropic and OpenAI. Message text from local logs is not stored (only an open Claude question with its answers is held in memory). The clipboard is never read, only its kind is shown. Weather uses your Windows location, rounded to about 1 km, and open-meteo. Update checks ask GitHub every 6 hours for `latest.json` and the setup. Nothing else is sent. Mouse and headphone batteries are read from the devices directly.

</details>
