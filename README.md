<div align="center">

# 🖤 Dynaland

**Динамический нотч для Windows 11**

Музыка, лимиты ИИ, заряд устройств и уведомления в вырезе у верхнего края экрана

![Windows 11](https://img.shields.io/badge/Windows_11-0078D4?style=for-the-badge&logo=windows11&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white)
![Без прав админа](https://img.shields.io/badge/без_прав_админа-2ea44f?style=for-the-badge)

### [⬇️ Скачать Dynaland](../../releases/latest)

[🇷🇺 Русский](#-возможности) • [🇬🇧 English](#-english)

</div>

---

## ✨ Возможности

| | |
|---|---|
| 🎵 **Музыка** | Обложка, пауза, переключение треков, эквалайзер |
| 🤖 **Лимиты ИИ** | Claude и Codex: проценты и время до сброса, свои карточки |
| 🔔 **Уведомления** | «Claude готов» и «ждёт ответа», клик открывает приложение |
| 🔋 **Заряд** | Ноутбук, мышка, наушники |
| 🔊 **Звук и яркость** | HUD в стиле iOS, переключение выхода одной кнопкой |
| 🌤️ **Погода** | Прямо в открытой панели |
| 🔴 **Приватность** | Точка, когда работают микрофон или камера |
| 🌐 **Браузер** | Вырез сжимается в тонкую полоску и не мешает вкладкам |
| ⚡ **Быстрый старт** | Запускается сразу при входе в Windows |

## 📦 Установка

1. Скачай `Dynaland-Setup.exe` из [релизов](../../releases/latest) и запусти.
2. Нажми «Да». Готово.

> [!NOTE]
> Файл не подписан. Если Windows предупредит, нажми **Подробнее → Выполнить в любом случае**.

Удаление: **Параметры → Приложения → Dynaland**.

## 🎛️ Управление

| Действие | Результат |
|---|---|
| 🖱️ Навести на вырез | Открыть панель |
| 🖱️ Правый клик по вырезу | Настройки |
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
| 🌀 Карточка Codex | Показать или скрыть |
| 🔁 В свёрнутом лимит Codex | Вместо лимита Claude |
| ➕ Свои ИИ | Файл со своими карточками |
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

- Для лимитов программа читает твой вход Claude и Codex на этом ПК и отправляет запрос только в Anthropic и OpenAI.
- Уведомления берутся из локальных логов этих программ, текст сообщений не сохраняется.
- Для погоды используется местоположение из Windows и сервис open-meteo.

</details>

---

## 🇬🇧 English

A dynamic notch for Windows 11: music, AI limits, batteries and notifications in a cutout at the top of your screen. The interface is in Russian.

<details>
<summary><b>Read more</b></summary>

<br>

| | |
|---|---|
| 🎵 **Music** | Cover art, pause, track switching, equalizer |
| 🤖 **AI limits** | Claude and Codex usage and reset time, custom cards |
| 🔔 **Notifications** | "Done" and "waiting for you", click to open the app |
| 🔋 **Battery** | Laptop, mouse, headphones |
| 🔊 **Sound and brightness** | iOS-style HUD, one-button output switching |
| 🌤️ **Weather** | Right in the open panel |
| 🔴 **Privacy** | Dot while the microphone or camera is in use |
| 🌐 **Browser** | Shrinks to a thin strip, so tabs stay free |
| ⚡ **Fast start** | Launches right at Windows sign-in |

**Install:** download `Dynaland-Setup.exe` from [releases](../../releases/latest), run it, choose "Yes". No admin rights needed. The file is not signed: choose **More info → Run anyway** if Windows warns you.

**Controls:** hover to open, right-click for settings, `Ctrl` + `Alt` + `D` to toggle the panel.

**Privacy:** AI limits use your own sign-in on this PC and are requested only from Anthropic and OpenAI. Message text from local logs is not stored. Weather uses your Windows location and open-meteo.

</details>
