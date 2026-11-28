# Notes

**A minimalist offline desktop notes app for Windows 10 & 11 built with C# and WinUI 3.**  
**Минималистичное офлайн-приложение заметок для Windows 10 и 11 на C# и WinUI 3.**

[English](#english) | [Русский](#русский)

---

## English

**Notes** is a fast, lightweight, and completely offline note-taking app for Windows. Designed with a clean modern interface, it combines rich-text formatting, a built-in sketchpad, file/audio attachments, password-protected folders, and local AI voice transcription powered by **Whisper.net**.

### Features

- **Rich-Text Editor & Structure**
  - Paragraph presets (*Title*, *Heading*, *Subheading*, *Body*, *Monospace*) with collapsible sections under headers.
  - Interactive checklists, bulleted and numbered lists, dynamic tables (add/remove rows and columns, `Tab` navigation), and instant Markdown shortcuts (`#`, `##`, `###`, `-`, `1.`, `[]`, `--`).
  - Full typography controls: 16 font families, font sizes (10–48 px), 12 text colors, alignment, indentation, and standard formatting shortcuts (`Ctrl+B/I/U`, `Ctrl+Shift+X/L`).
- **Built-in Sketchpad & Attachments**
  - Draw sketches directly inside notes with adjustable brush size and opacity, color palette, eraser, undo history, and the ability to re-edit saved drawings.
  - Paste images from clipboard, drag-and-drop, or attach files from disk with a built-in lightbox viewer (1:1 zoom), generic file cards, and an embedded audio player.
- **Voice Recording & Offline AI Transcription**
  - Record voice notes straight from your microphone.
  - Transcribe voice recordings or attached audio files into text completely offline using **Whisper.net** with automatic language detection (the `ggml-small.bin` model downloads once on first use).
- **Folders, Organization & Privacy**
  - Custom folders, note pinning, smart date grouping, multi-mode sorting, and instant search.
  - Password-protected folders (salted SHA-256 hash) with one-click session locking.
  - 100% local storage in `%LocalAppData%\Notes` — no cloud accounts, subscriptions, or telemetry.
- **Personalization**
  - Dark & Light themes, 18 accent colors, and 18 interface languages.

### Installation & Usage

1. Go to the **[Releases](../../releases)** page and download **`Notes.zip`**.
2. Extract the archive to any folder.
3. Run **`Notes.exe`**.

#### System Requirements
- **OS:** Windows 10 (version 1809 or later) or Windows 11 (**x64**).
- **Runtime:** [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/en-us/microsoft-edge/webview2/) (pre-installed on Windows 11 and up-to-date Windows 10).

> **Note on Windows SmartScreen:** Because the executable is distributed without a commercial code-signing certificate, Windows SmartScreen may show a warning on the first launch. Click **More info** → **Run anyway**.

## Support the Project

**Notes** is completely free, with no ads, tracking, or subscriptions. If you find the app useful, you can support the development of future updates and new tools on Boosty:

[![Boosty](https://img.shields.io/badge/Boosty-Support_the_Author-F15F2C?style=for-the-badge&logo=boosty&logoColor=white)](https://boosty.to/anklav_dev)

---

## Русский

**Notes** — быстрое, лёгкое и полностью автономное приложение для заметок под Windows с чистым минималистичным интерфейсом. Сочетает в себе форматирование текста, встроенный холст для рисования, вложения с аудиоплеером, папки с паролем и офлайн-расшифровку речи в текст на базе **Whisper.net**.

### Возможности

- **Редактор и структура**
  - Стили абзацев (*Название*, *Заголовок*, *Подзаголовок*, *Основной*, *Моноширинный*) и сворачиваемые секции под заголовками.
  - Интерактивные чек-листы, маркированные и нумерованные списки, динамические таблицы (добавление и удаление строк/столбцов, навигация по `Tab`) и быстрые Markdown-шорткаты (`#`, `##`, `###`, `-`, `1.`, `[]`, `--`).
  - Настройка типографики: 16 шрифтов, размеры от 10 до 48 px, 12 цветов текста, выравнивание, отступы и горячие клавиши (`Ctrl+B/I/U`, `Ctrl+Shift+X/L`).
- **Рисование и вложения**
  - Встроенный графический редактор для скетчей с настройкой толщины и прозрачности кисти, палитрой, ластиком, отменой действий и повторным редактированием готовых рисунков.
  - Вставка изображений из буфера обмена, перетаскиванием (drag-and-drop) или через проводник с просмотром в лайтбоксе (масштаб 1:1), прикрепление любых файлов и встроенный аудиоплеер.
- **Запись голоса и офлайн-расшифровка (Whisper AI)**
  - Запись голосовых заметок с микрофона прямо в документ.
  - Локальная расшифровка голосовых записей и аудиофайлов в текст без интернета на базе **Whisper.net** с автоопределением языка (модель `ggml-small.bin` автоматически скачивается один раз при первой расшифровке).
- **Папки, порядок и приватность**
  - Пользовательские папки, закрепление заметок, группировка по датам, настраиваемая сортировка и мгновенный поиск.
  - Защищённые паролем папки (хэширование SHA-256 с солью) и блокировка сессии в один клик.
  - Все заметки и файлы хранятся исключительно локально в `%LocalAppData%\Notes` без привязки к облаку.
- **Оформление**
  - Тёмная и светлая темы, 18 акцентных цветов и 18 языков интерфейса.

### Установка и запуск

1. Перейдите в раздел **[Releases](../../releases)** и скачайте архив **`Notes.zip`**.
2. Распакуйте архив в любую удобную папку.
3. Запустите **`Notes.exe`**.

#### Системные требования
- **ОС:** Windows 10 (версия 1809 и новее) или Windows 11 (**x64**).
- **Компоненты:** [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/en-us/microsoft-edge/webview2/) (в Windows 11 и актуальных версиях Windows 10 уже встроен).

> **Примечание о Windows SmartScreen:** Поскольку приложение распространяется без платной цифровой подписи, при первом запуске Windows может показать окно защиты. Нажмите **«Подробнее»** → **«Выполнить в любом случае»**.

## Поддержка проекта

**Notes** распространяется полностью бесплатно, без рекламы, слежки и подписок. Если программа оказалась полезной, поддержать разработку следующих обновлений и новых утилит можно на Boosty:

[![Boosty](https://img.shields.io/badge/Boosty-Поддержать_автора-F15F2C?style=for-the-badge&logo=boosty&logoColor=white)](https://boosty.to/anklav_dev)
