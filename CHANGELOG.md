# Changelog / История изменений

All notable changes to this project will be documented in this file.  
Все заметные изменения в этом проекте будут документироваться в этом файле.

## [0.1.1] - 2026-05-...

### Added (Добавлено)
- **Database (База данных):** Added all collections and images for several Legend classes: Orihm, Etis van Etina / *Добавлены все коллекции и изображения для нескольких Легендарных классов: Orihm, Etis van Etina*
- **Localization (Локализация):** Added Russian localization for all currently added to app.db classes and in-game stats / *Добавлена русская локализация для всех классов и внутриигровых статов, добавленных на данный момент в app.db*
- **Data Page (Страница Data):** Clicking a class or agathion now opens an L2M-style collections modal showing all collections requiring that item, collection count badges on rows, inventory-based completion status (`✓` or `met/total`), accordion requirement portraits (dimmed when unmet) with upgrade level badges, quick `Edit` action, and `All` / `Complete` / `Incomplete` filters / *На странице Data по клику на класс или агатион открывается модальное окно коллекций в стиле игры: счётчик коллекций в строках, статус выполнения по инвентарю (`✓` или `выполнено/всего`), аккордеон с портретами требований (невыполненные затемнены) и значками уровней улучшений, быстрая кнопка `Edit` и фильтры `All` / `Complete` / `Incomplete`*
- **Inventory Page (Страница My Inventory):** Classes and agathions now sort like in-game: owned items first from highest rarity (`Zenith`) to lowest (`Common`), followed by unowned items in the same order, with localized alphabetical tie-breaking (also preserved when filtering by rarity) / *Классы и агатионы теперь сортируются как в игре: сначала открытые от самой высокой редкости (`Zenith`) к самой низкой (`Common`), затем неоткрытые в том же порядке, внутри группы — по алфавиту на текущем языке (включая фильтр по конкретной редкости)*

### Fixed (Исправлено)
- **Database (База данных):** Fixed several typos in collections' names / *Исправлено несколько ошибок в названиях коллекций*
- **UI:** Fixed an issue with incorrect image name requests on certain pages, which could prevent images from displaying in the intended locations / *Исправлена проблема с неверными запросами имени изображения на некоторых страницах, из-за чего изображения могли не отображаться в нужных местах*

### Removed (Удалено)
- **Finder:** Removed the "Easiest collections" tab/section, the `/api/recommend` endpoint, and the associated collection unlock difficulty scoring system (`RARITY_W`, `K_UP`, `L_MULT`, `calc_upgrade_penalty`). `/api/finder` now sorts unlocked collections first, then by fewest missing requirements and name. "Top 10 upgrades" remains unchanged / *Удалена вкладка/раздел "Самые лёгкие коллекции", эндпоинт `/api/recommend` и связанная с ними система подсчёта сложности открытия коллекций (`RARITY_W`, `K_UP`, `L_MULT`, `calc_upgrade_penalty`). `/api/finder` теперь сортирует сначала открытые коллекции, затем по числу недостающих требований и названию. Раздел "Топ-10 улучшений" сохранён без изменений*

---

## [0.1.0] - 2026-05-09

### Added (Добавлено)
- **Database (База данных):** Added all classes from Zenith down to Unique. Added all collections for Zenith and Mythic classes, plus Legend classes Sedrick and Priscilla / *Добавлены все классы от Уникальных до Редких. Добавлены все коллекции для классов Уникального и Мифического уровней, а также Легендарные Sedrick и Priscilla*
- **Smart Finder (Умный поиск):** Search for stats and get a breakdown of exactly what items you are missing / *Умный поиск по статам с отображением недостающих предметов*
- **Recommendations (Рекомендации):** "Top 10 upgrades" and "Easiest collections" based on your current items / *Вкладки "Топ-10 улучшений" и "Самые лёгкие коллекции"*
- **Inventory Management (Управление инвентарем):** Track your personal items and upgrade levels (saved locally in `owned.db`) / *Управление личным инвентарем и улучшениями (сохраненные локально в `owned.db`)*
- **Import / Export (Импорт / Экспорт):** Full support for exporting and importing your database or personal inventory via JSON / *Поддержка импорта/экспорта баз и инвентаря в JSON*