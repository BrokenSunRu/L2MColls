# AGENTS.md

## 1. Project Overview & Tech Stack

**Lineage 2M Collections Tracker (`L2MColls`)** is a local web app for tracking Lineage 2M Classes, Agathions, Collections, personal inventory/upgrades, stat lookup, and upgrade recommendations.

- **Backend:** Python 3.8+, FastAPI, Pydantic v2, Uvicorn, stdlib `sqlite3` (monolith in `main.py`).
- **Database:** Dual local SQLite files in WAL mode:
  - `app.db` (tracked in git) — shared game catalog.
  - `owned.db` (gitignored, attached per connection as `user_db`) — personal inventory.
- **Frontend:** Vanilla HTML5, CSS3, ES6+ JS (Fetch API). Multi-page app with inline page scripts, shared `static/app.js`, and `static/style.css`. No bundler, framework, or build step.

---

## 2. Project Structure & Architecture

```text
L2MColls/
├── main.py              # FastAPI app, DB init/migration, Pydantic schemas, REST API, Finder/scoring logic
├── app.db               # Static game data (classes, agathions, collections, collection_requirements)
├── owned.db             # Personal user progress (user_db.owned) — gitignored
├── run.bat              # Windows dev launcher
└── static/
    ├── app.js           # Shared helpers: apiGet/apiSend, escapeHtml, i18n, theme, navbar, owned import/export
    ├── style.css        # L2M dark/light fantasy theme (CSS variables, Cinzel + Open Sans)
    ├── index.html       # Route `/` — landing page
    ├── data.html        # Route `/data` — CRUD for classes/agathions/collections, full import/export, missing i18n check
    ├── inventory.html   # Route `/inventory` — owned checkboxes, upgrade levels, rarity bulk toggle, owned import/export
    ├── finder.html      # Route `/finder` — multi-stat search, bonus sums, Top 10 upgrades & Easiest collections tabs
    ├── ru.json          # Russian translation dictionary (flat key -> value JSON)
    └── pics/*.png       # Item portraits (`<lowercase_underscore>.png`) and upgrade icons (`ascendN.png`, `elevateN.png`)
```

### Routing, Tabs & Navigation
- **Page routes (`main.py`):** `GET /`, `/data`, `/inventory`, `/finder` serve raw HTML via `FileResponse`; `/static/*` mounted via `StaticFiles`.
- **Navigation:** Each page has `<div id="nav"></div>` populated by `await mountNav()` in `static/app.js`, which loads i18n, applies theme, and renders header links + theme/language toggles.
- **Tabs:** Only `finder.html` uses client-side tabs (`#tabTopUpgrades` / `#tabEasiest`), shown when the stat search input is empty and hidden during stat search.

### State Management
- **Persistent state:** SQLite (`app.db` + `owned.db`) is the source of truth; UI mutations call REST endpoints and re-fetch updated lists.
- **Per-page client caches:**
  - `data.html`: `metaCache`, `cache` (`classes`, `agathions`, `reqs`, `collections`, `bonus`), `editState` (`classId`, `agId`, `colId`).
  - `inventory.html`: `invCache` (`classes`, `agathions`, `owned: Map` keyed by `${req_type}:${req_id}`).
  - `finder.html`: `availableStatsCache`.
- **Browser `localStorage`:** `theme` (`"dark"` default | `"light"`), `lang` (`"en"` default | `"ru"`; toggling reloads page).

### REST API Surface (`main.py`)
- **Meta/Stats/i18n:** `GET /api/meta`, `GET /api/stats`, `GET /api/missing_translations`
- **Catalog CRUD:** `GET|POST /api/classes`, `PUT|DELETE /api/classes/{id}`; `GET|POST /api/agathions`, `PUT|DELETE /api/agathions/{id}`; `GET|POST /api/collections`, `PUT|DELETE /api/collections/{id}`; `POST /api/collections/{id}/requirements`; `DELETE /api/requirements/{req_row_id}`
- **Inventory:** `GET|DELETE /api/owned`, `POST /api/owned/set`, `POST /api/owned/set_bulk`, `POST /api/owned/levels`
- **Tracker/Recs:** `GET /api/finder?stat=<key>`, `GET /api/recommend`, `GET /api/top_upgrades`
- **Import/Export:** `GET /api/export`, `POST /api/import`, `GET /api/export_owned`, `POST /api/import_owned`

### Tracker Calculation Logic
- **Collection unlock:** Every row in `collection_requirements` must exist in `user_db.owned` and satisfy all `min_*` thresholds (`class_ascend`, `class_elevate` for `class`; `ag_meld`, `ag_elevate`, `ag_spiritualize` for `agathion`).
- **Difficulty scoring (`/api/finder`, `/api/recommend`):**
  - `RARITY_W`: `Common=1, Rare=10, Unique=100, Epic=1500, Legend=15000, Mythic=150000, Zenith=1000000`.
  - `K_UP`: `Common=0.2, Rare=0.3, Unique=0.5, Epic=0.8, Legend=0.4, Mythic=0.5, Zenith=0.6`.
  - `L_MULT`: `{1: 1.0, 2: 3.0, 3: 8.0}`; for `lvl > 3`: `8.0 + (lvl - 3) * 5.0`.
  - Unowned item adds `RARITY_W[rarity] * 10`.
  - Owned item missing levels adds `calc_upgrade_penalty(rarity, current, needed)` = `sum(w * k * L_MULT[lvl])` for `lvl` in `(current + 1 .. needed)` per unmet upgrade track.
  - `/api/finder?stat=X` returns matching collections sorted by `(score, collection_name)`. Multi-stat search in `finder.html` fans out parallel `/api/finder` calls, merges by `collection_id`, re-sorts by `(missing.length, collection_name)`, splits into unlocked/missing, and aggregates flat/percent totals.
  - `/api/recommend` returns top 10 locked non-empty collections sorted ascending by `score` with full `bonus` dict in `provides`.
- **Top 10 upgrades (`/api/top_upgrades`):**
  - Distance per requirement: unowned = `1 + sum(min_*)`; owned = `sum(max(0, min_* - have_*))`.
  - Collections with total distance `== 1` credit the single blocking action `(req_type, req_id, action)` where `action` is one of `"acquire"`, `"ascend"`, `"elevate"`, `"meld"`, `"elevate_ag"`, `"spiritualize"`.
  - Aggregates `collections_count` and summed `bonuses`, sorted by `(-collections_count, -len(bonuses), name)`, top 10 returned.

---

## 3. Data Model & Persistence

### Valid Rarities
- **Classes:** `Common`, `Rare`, `Unique`, `Epic`, `Legend`, `Mythic`, `Zenith`
- **Agathions:** `Common`, `Rare`, `Unique`, `Epic`, `Legend`, `Mythic` (no `Zenith`)

### SQLite Schema (`db_init()` in `main.py`)
- **`main.classes` (`app.db`):** `id` PK, `name` TEXT UNIQUE, `rarity` TEXT, `can_ascend` INT(0/1), `can_elevate` INT(0/1)
- **`main.agathions` (`app.db`):** `id` PK, `name` TEXT UNIQUE, `rarity` TEXT, `can_meld` INT(0/1), `can_elevate` INT(0/1), `can_spiritualize` INT(0/1)
- **`main.collections` (`app.db`):** `id` PK, `name` TEXT UNIQUE, `bonus_json` TEXT DEFAULT `'{}'`
- **`main.collection_requirements` (`app.db`):** `id` PK, `collection_id` FK -> `collections(id)` ON DELETE CASCADE, `req_type` (`'class'|'agathion'`), `req_id` INT, `min_class_ascend`, `min_class_elevate`, `min_ag_meld`, `min_ag_elevate`, `min_ag_spiritualize` (INT DEFAULT 0), `UNIQUE(collection_id, req_type, req_id)`
- **`user_db.owned` (`owned.db`):** `req_type` (`'class'|'agathion'`), `req_id` INT, `class_ascend`, `class_elevate`, `ag_meld`, `ag_elevate`, `ag_spiritualize` (INT DEFAULT 0), `PRIMARY KEY(req_type, req_id)`
- **Startup migration:** If legacy `main.owned` exists in `app.db`, `db_init()` copies rows into `user_db.owned` and drops `main.owned`.
- **Integrity note:** `PRAGMA foreign_keys` is not explicitly enabled on connections; `DELETE /api/classes/{id}` and `DELETE /api/agathions/{id}` manually purge `collection_requirements` and `user_db.owned`.

### Bonus Representation (`bonus_json`)
`normalize_bonus()` accepts legacy floats/ints (`{"Stat": 2}`), typed dicts (`{"Stat": {"value": 2, "type": "flat" | "percent"}}`), or string numbers/percents (`"2%"`). Stored as normalized JSON object; both numeric and typed values may exist in DB and exports.

### Import / Export JSON Format (`version: 1`)
Items are referenced by **canonical English `name`** (not numeric `id`). Exports use `response_model_exclude_none=True` so class rows omit `ag_*`/`min_ag_*` and agathion rows omit `class_*`/`min_class_*`.

- **Full backup (`GET /api/export`, `POST /api/import`):**
  ```json
  {
    "version": 1,
    "classes": [{ "name": "Raoul", "rarity": "Zenith", "can_ascend": true, "can_elevate": true }],
    "agathions": [{ "name": "Antharas", "rarity": "Mythic", "can_meld": true, "can_elevate": true, "can_spiritualize": true }],
    "collections": [{
      "name": "Example",
      "bonus": { "Damage Reduction": { "value": 2.0, "type": "flat" } },
      "requirements": [
        { "req_type": "class", "name": "Raoul", "min_class_ascend": 1, "min_class_elevate": 0 }
      ]
    }],
    "owned": [
      { "req_type": "class", "name": "Raoul", "class_ascend": 1, "class_elevate": 0 }
    ]
  }
  ```
  - `POST /api/import` upserts classes/agathions/collections (replacing requirements of each imported collection) and upserts `owned` rows; does not delete unmentioned records.
- **Inventory-only (`GET /api/export_owned`, `POST /api/import_owned`):**
  ```json
  {
    "version": 1,
    "owned": [{ "req_type": "class", "name": "Raoul", "class_ascend": 1, "class_elevate": 0 }]
  }
  ```
  - `POST /api/import_owned` **wipes `user_db.owned` first**, then inserts items whose `name` exists in `app.db` (unknown names are silently skipped).

### Localization (`i18n`)
- Canonical DB keys (entity names, collection names, stat names, rarities) and UI source strings are in **English**.
- `initLang()` in `static/app.js` loads `/static/${currentLang}.json` when `currentLang !== "en"`. Currently only `static/ru.json` exists.
- `t(key)` returns `i18n[key] || key`. `sortTranslated(arr)` sorts by translated label using `localeCompare(..., currentLang, { sensitivity: 'base' })`.
- `GET /api/missing_translations` compares all DB classes, agathions, collections, and stats against keys in `static/ru.json` to help maintain translations.

---

## 4. Dev Workflow

- **Install dependencies (no `requirements.txt`):**
  ```bash
  pip install fastapi uvicorn pydantic
  ```
- **Run locally:**
  ```bash
  python -m uvicorn main:app --reload
  ```
  Or double-click `run.bat` on Windows. App runs at `http://localhost:8000`; OpenAPI Swagger UI at `http://localhost:8000/docs`.
- **Build:** None (static files served directly).
- **Testing / Linting:** No automated test suite or linter configured. Verify changes manually via `/docs`, UI pages (`/`, `/data`, `/inventory`, `/finder`), and `GET /api/missing_translations`.

---

## 5. Conventions & Guardrails

- **English-only code & comments:** All code comments, docstrings, identifiers, and API error messages MUST be strictly in English. Do not add Russian comments or hardcoded Russian UI text in HTML/JS/Python (legacy Russian comments/alerts exist in the repo; keep all new/modified code English-only and route user-facing text through `t("English key")` + `static/ru.json`).
- **Canonical English DB data:** Store class/agathion/collection/stat/rarity names in English and normalize with `normalize_name()` (trim + collapse internal whitespace). Translate only on display.
- **JSON backward compatibility:** Do not break `version: 1` `ExportPayload` / `ExportOwnedPayload` schemas. Never rename or remove existing fields; any new fields must be optional with safe defaults. Preserve dual support for legacy scalar bonuses (`2.0`) and typed bonuses (`{"value": 2.0, "type": "flat"|"percent"}`) across backend and frontend.
- **DB separation:** Never commit `owned.db` (or `-wal`/`-shm` files). Keep all inventory queries targeting `user_db.owned` via `Depends(get_db)`.
- **Frontend & UI consistency:**
  - Keep vanilla HTML/JS/CSS without introducing build tools or frameworks unless requested.
  - Reuse `apiGet`, `apiSend`, `escapeHtml`, `t`, `getRarityColor`, and `mountNav` from `static/app.js`. Always escape dynamic values interpolated into `innerHTML` with `escapeHtml()`.
  - Preserve the existing L2M dark/light fantasy theme in `static/style.css` (CSS variables, `.card`, `.row`, `.list`, `.pill`, `Cinzel`/`Open Sans` typography, rarity palette) and verify both dark and light themes when adding UI elements.
  - Follow image naming `<name.toLowerCase().replace(/\s+/g, '_')>.png` under `static/pics/` with `onerror="this.style.display='none'"`.
