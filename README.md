<div align="center">

<img src="public/favicon.svg" alt="Pantry & Plate logo" width="68" height="68" />

# Pantry & Plate

### Smart Recipe & Pantry Planner

**An offline-first, bilingual desktop & local web app that turns what is already in your kitchen into illustrated recipes, verified nutrition estimates, and combined shopping lists.**

[![V1 Checks](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/actions/workflows/test.yml/badge.svg)](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/actions/workflows/test.yml)
[![Lite Packages](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/actions/workflows/lite.yml/badge.svg)](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/actions/workflows/lite.yml)
[![Desktop Installers](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/actions/workflows/desktop.yml/badge.svg)](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/actions/workflows/desktop.yml)
[![Latest Release](https://img.shields.io/github/v/release/kekepepe/Smart-Recipe-Pantry-Planner?label=Release&color=245a42)](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/releases/latest)
[![Platforms](https://img.shields.io/badge/Platforms-macOS%20arm64%20%7C%20Windows%20x64%20%7C%20Web-245a42)](#download-desktop-app)
[![Node.js](https://img.shields.io/badge/Node.js-22.23.1-339933?logo=node.js&logoColor=white)](.nvmrc)
[![License: MIT](https://img.shields.io/badge/Code%20License-MIT-blue.svg)](LICENSE)

[**Download v1.0.4**](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/releases/latest) · [**Features**](#features) · [**Screenshots**](#interface-showcase) · [**Quick Start**](#run-from-source) · [**Architecture**](#architecture) · [**Documentation**](#documentation)

**English** | [简体中文](README.zh-CN.md)

</div>

---

## Why Pantry & Plate?

Home cooks frequently have ingredients on hand yet still spend time manually cross-checking recipes, guessing quantities, and scribbling shopping lists. **Pantry & Plate** connects your local kitchen inventory, a curated 100-recipe world catalog, sourced nutrition estimates, and a multi-recipe shopping list in one calm, private, offline-first workspace—no accounts, no cloud tracking, and no fabricated data.

<p align="center">
  <img src="docs/screenshots/v1-desktop-recipes.png" alt="Pantry & Plate desktop recipe discovery screen showing pantry bar, availability filters, verified calorie badges, and illustrated recipes" width="960" />
</p>

---

## Features

| Capability | What it does |
| --- | --- |
| **Local Pantry Management** | Track **286 canonical ingredients** split into **174 main foods** and **112 seasonings** with strict unit validation (`g`, `ml`, `piece`), instant search, edit/delete confirmation, and local SQLite persistence. |
| **100-Recipe Multi-Dimensional Discovery** | Filter **100 illustrated world recipes** across **16 countries**, **15 regional cuisines**, **6 tastes**, **3 meals**, category, availability status (`Any status`, `Can make now`, `Need ingredients`, `Check units`), and bilingual keyword search. URL-persisted queries survive reload and back navigation. |
| **Use What I Have (Staple Recommendations)** | Ranks matching dishes by **main food coverage** (`Main foods ready`, `Partial staple match`, `Check staple units`) with per-staple stock breakdowns, while surfacing missing seasonings separately so you never miss a dish for lack of one spice. |
| **Daily Inspiration** | Serves **3 deterministic daily picks** per `Asia/Shanghai` calendar day, completely independent of pantry inventory while respecting active cuisine/taste/meal filters. |
| **Verified USDA Nutrition Estimates** | Displays per-serving and whole-dish `kcal`, base servings, cooking-state assumptions, and expandable **USDA FoodData Central (SR Legacy)** source citations (**306 verified mappings** covering **all 100 recipes**). Any recipe missing a verified mapping or serving count explicitly displays `Unavailable`—never fabricated `0 kcal`. |
| **Multi-Recipe Shopping List & Purchased Marks** | Save multiple recipes into one combined list, sum shared ingredients before subtracting pantry stock once, and check off **Purchased** items that persist across refreshes/restarts without mutating pantry stock. Automatically flags quantity changes and unit conflicts. |
| **Full EN / 简体中文 Bilingual UI** | One-click language switcher persisted in `localStorage` with pre-paint `<html lang>` sync and 100% localized recipes, ingredients, taxonomy, nutrition labels, and status messages. |
| **Local Offline Sign-In** | Optional single-user local account per SQLite database with hashed password storage, "Remember me" auto-login (30-day revocable token), password change, and automatic preservation of existing pantry/shopping data on upgrade. |
| **Offline Lite & Desktop Editions** | **Lite native installers (`v1.0.4`, ~24–30 MB `.dmg` / `.exe`)** reuse your system Node.js (`22.14+` in `22.x`) and default browser with zero terminal window, menu-bar/tray controls, and one-click in-app incremental updates with automatic rollback. **Full standalone Electron installers (`v1.0.4`, ~155 MB `.dmg` / `.exe`)** are published on the same release for machines without Node.js. |

---

## Interface Showcase

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>Use What I Have (Staple Recommendations)</strong><br />
      <em>Ranks dishes by main foods on hand with per-ingredient stock breakdowns.</em>
      <img src="docs/screenshots/v1-desktop-staples.png" alt="Staple recommendations tab showing Main foods ready ranking and stock breakdown" />
    </td>
    <td width="50%" valign="top">
      <strong>Daily Inspiration</strong><br />
      <em>Deterministic daily 3-dish suggestions independent of pantry stock.</em>
      <img src="docs/screenshots/v1-desktop-inspiration.png" alt="Daily inspiration tab showing 3 daily picks with honest nutrition unavailable badges and pantry shortage summaries" />
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong>Verified USDA Nutrition &amp; Energy Provenance</strong><br />
      <em>Per-serving &amp; whole-dish kcal, assumptions, and expandable USDA FDC records.</em>
      <img src="docs/screenshots/v1-desktop-detail-nutrition.png" alt="Recipe detail nutrition panel with per-serving kcal, whole-dish kcal, assumptions, and USDA SR Legacy FDC source records" />
    </td>
    <td width="50%" valign="top">
      <strong>Multi-Recipe Shopping List &amp; Purchased Marks</strong><br />
      <em>Combines shared shortages across recipes with persistent purchased checkboxes.</em>
      <img src="docs/screenshots/v1-desktop-shopping.png" alt="Multi-recipe combined shopping list showing saved recipe count, remaining items, and interactive checkboxes" />
    </td>
  </tr>
</table>

<details>
<summary><strong>Preview Simplified Chinese (简体中文) Interface</strong></summary>

<p align="center">
  <img src="docs/screenshots/v1-desktop-zh-recipes.png" alt="Pantry & Plate Simplified Chinese interface showing localized recipes, taxonomy, pantry bar, and calorie badges" width="900" />
</p>

</details>

---

## Download Desktop App

### Latest: v1.0.4 Lite Native Installers (macOS DMG & Windows EXE)

Pre-built offline **Lite** native installers (~28 MB) for **macOS (Apple Silicon `.dmg`)** and **Windows (`x64` `.exe`)** are published on [**GitHub Releases (`v1.0.4`)**](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/releases/latest) along with `SHA256SUMS.txt`, `SOURCE_COMMIT.txt`, and the in-app update assets (`Pantry-and-Plate-1.0.4-Lite-Bundle.tar.gz`, `lite-update-manifest.json`).

| Platform | Target OS / Arch | Lite Installer Asset (`v1.0.4`) | Notes |
| --- | --- | --- | --- |
| **macOS** | macOS 15+ (`arm64` Apple Silicon) | `Pantry-and-Plate-1.0.4-Lite-mac-arm64.dmg` | Requires native `arm64` **Node.js `22.14+` (`22.x`)**. Drag **Pantry & Plate Lite** to *Applications* and launch directly (no terminal window; menu bar icon to open/quit). Ad-hoc signed: on first launch, use **Right-click → Open** if Gatekeeper prompts. |
| **Windows** | Windows 11 (`x64`) | `Pantry-and-Plate-1.0.4-Lite-win-x64.exe` | Requires `x64` **Node.js `22.14+` (`22.x`)**. Per-user NSIS installer (supports `/S` silent install), Desktop & Start Menu shortcuts, system tray icon, and uninstaller that preserves local SQLite data. |

> [!TIP]
> **In-App Incremental Updates (Lite `v1.0.2+`)**
> Lite stays offline by default. When online, click **Check updates** in the header to download and verify lightweight app bundles (`Pantry-and-Plate-1.0.4-Lite-Bundle.tar.gz`) via `lite-update-manifest.json` with SHA-256 verification and automatic rollback—stored in your writable user data directory while keeping the installed app and `pantry.sqlite` untouched.

### Standalone Electron Installers (`v1.0.4`, No Node.js Required)

If your machine does not have Node.js installed, full offline Electron installers (~155 MB) are published on the same [**`v1.0.4` Release**](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/releases/latest):

| Platform | Target OS / Arch | Standalone Installer Asset (`v1.0.4`) | Notes |
| --- | --- | --- | --- |
| **macOS** | macOS 15+ (`arm64` Apple Silicon) | `Pantry-and-Plate-1.0.4-mac-arm64.dmg` | Drag **Pantry & Plate** to *Applications*. Ad-hoc signed: on first launch, use **Right-click → Open** or allow in *System Settings → Privacy & Security*. |
| **Windows** | Windows 11 (`x64`) | `Pantry-and-Plate-1.0.4-win-x64.exe` | Run the NSIS installer (supports `/S /currentuser` silent install). Unsigned build: verify `SHA256SUMS.txt`, then choose **More info → Run anyway** if SmartScreen prompts. |

> [!NOTE]
> **Upgrading & Local Data Storage**
> All pantry items, shopping selections, purchased marks, and local account credentials stay strictly on your machine:
> - **Lite (macOS):** `~/Library/Application Support/Pantry & Plate Lite/pantry.sqlite`
> - **Lite (Windows):** `%LOCALAPPDATA%\Pantry & Plate Lite\pantry.sqlite`
> - **Electron (macOS):** `~/Library/Application Support/Pantry & Plate/pantry.sqlite`
> - **Electron (Windows):** `%APPDATA%\Pantry & Plate\pantry.sqlite`
>
> You can import an existing SQLite backup into Lite with `node lite/start.js --import "/path/to/backup.sqlite"`. Before applying a schema or catalog upgrade, the app automatically writes a timestamped backup (`pantry-before-upgrade-*.sqlite`) in the same folder.

---

## Run from Source

### Prerequisites

- **Node.js `22.23.1`** (pinned in [`.nvmrc`](.nvmrc); engine range `>=22.12.0 <23`)
- **npm** (bundled with Node.js)

### Quick Start (Local Web App)

```bash
git clone https://github.com/kekepepe/Smart-Recipe-Pantry-Planner.git
cd Smart-Recipe-Pantry-Planner
npm ci
npm run db:init
npm run dev
```

Open **[http://127.0.0.1:5173/](http://127.0.0.1:5173/)** in your browser.

### Production Local Server

```bash
npm run build
npm start
```

Serves the complete compiled app and SQLite API at **[http://127.0.0.1:3001/](http://127.0.0.1:3001/)**.

### Package Desktop Installer Locally

```bash
npm run package:desktop
```

See [docs/desktop-packaging.md](docs/desktop-packaging.md) for platform flags (`--mac --arm64`, `--win --x64`) and smoke-test instructions (`node desktop/smoke.js`).

### Database CLI Utilities

```bash
npm run db:init      # Initialize SQLite database, run migrations, and seed catalog
npm run db:migrate   # Apply pending SQLite schema migrations
npm run db:seed      # Re-sync recipe/ingredient catalog
npm run db:backup    # Create a local SQLite backup
npm run db:restore   # Restore from a backup snapshot
npm run db:repair    # Rebuild derived shopping cache while preserving user marks
```

---

## Architecture

```mermaid
flowchart LR
    subgraph Client["Frontend (React 19 + Vite 8)"]
        UI["Pages: Home · Pantry · Recipes · Detail · Shopping"]
        I18N["Bilingual i18n Provider (EN / ZH-CN)"]
    end

    subgraph Domain["Pure Domain Engine (src/)"]
        D1["discover-recipes · evaluate-recipe"]
        D2["recommend-by-staples · daily-inspiration"]
        D3["evaluate-shopping · purchased-marks · nutrition"]
    end

    subgraph Server["Local Backend (Express 5 · 127.0.0.1)"]
        API["REST API (/api/snapshot, /api/recipes, /api/recommendations, /api/inspiration, /api/nutrition)"]
        STORE["Transactional Store & Optimistic Revision Guard"]
    end

    subgraph Storage["Offline Local Persistence"]
        DB[("SQLite (better-sqlite3)\npantry.sqlite + migrations")]
        CAT["Bundled Catalog & Assets\n100 recipes · 286 ingredients · 306 USDA mappings"]
    end

    subgraph Desktop["Desktop Shell (Electron)"]
        EL["desktop/main.js\nSpawns loopback Express + BrowserWindow"]
    end

    UI <--> I18N
    UI <--> API
    UI -.shared pure logic.-> D1
    API --> STORE
    STORE --> D1
    STORE --> D2
    STORE --> D3
    STORE <--> DB
    CAT --> DB
    EL --> Server
    EL --> Client
```

### Tech Stack

| Layer | Technology |
| --- | --- |
| **Frontend** | React 19, Vite 8, custom accessible CSS, hash routing, zero runtime external API dependencies |
| **Backend** | Node.js 22 (ESM), Express 5 (loopback-only with same-origin CSRF protection), transactional `Store` with optimistic concurrency (`expectedRevision`) |
| **Database** | SQLite via `better-sqlite3` with versioned SQL migrations (`001`–`005`), foreign-key/check constraints, and backup/repair CLI |
| **Desktop** | Electron 45 + `electron-builder` 26 (`macOS arm64 DMG`, `Windows x64 NSIS`) |
| **Testing & CI** | Node built-in test runner (`node --test`), Playwright Chromium E2E, GitHub Actions 3-OS matrix (`Ubuntu`, `macOS`, `Windows`) |

### Project Layout

```text
Smart-Recipe-Pantry-Planner/
├── data/                  # 100-recipe catalog, 286 ingredients, USDA nutrition mappings & source snapshots
├── desktop/               # Electron main process, electron-builder config, packaged smoke test
├── docs/                  # Contracts, runbooks, PRD, nutrition audit, packaging guide & screenshots
├── public/                # App favicon and 100 bundled recipe illustrations
├── scripts/               # Dev runner, DB CLI (init/migrate/seed/backup/restore/repair), verifiers
├── server/                # Express loopback API, SQLite schema/migrations, transactional Store service
├── src/                   # Pure deterministic domain modules (matching, discovery, shopping, nutrition)
├── tests/                 # Unit/rules, API, DB integration, and Playwright E2E suites
└── web/                   # React UI pages, components, styles, and EN/ZH-CN i18n dictionary
```

---

## Testing & Quality Assurance

Run the full verification suite locally (install Playwright Chromium once if running E2E for the first time):

```bash
npx playwright install chromium
npm run check:v1   # Alias: npm run check:v2
```

`npm run check:v1` runs six sequential quality gates:

1. **`npm run test:final`** — Completion precheck + pure domain/rules unit tests (shortage math, multi-recipe aggregation, discovery filters, staple recommendations, daily inspiration, purchased marks, USDA nutrition math, and 286-ingredient / 100-recipe pure-Chinese i18n checks).
2. **`npm run demo`** — End-to-end deterministic shortage demonstration.
3. **`npm run test:api`** — Express REST API contract, validation, optimistic concurrency (`409`), and error-handling tests.
4. **`npm run test:integration`** — Real SQLite process-restart durability, migration (`003`→`004`), backup/restore, repair, and atomic rollback tests.
5. **`npm run build`** — Production Vite client bundle verification.
6. **`npm run test:e2e`** — Playwright Chromium browser tests across desktop & mobile viewports (onboarding, pantry CRUD, discovery, staple recommendations, daily inspiration, purchased marks, USDA nutrition UI, and strict EN/ZH-CN language isolation).

Continuous Integration runs automatically on GitHub Actions:
- [**V1 checks**](.github/workflows/test.yml): Ubuntu (full suite + Playwright Chromium), macOS, and Windows.
- [**Desktop installer candidates**](.github/workflows/desktop.yml): Builds and smoke-tests `macos-arm64` DMG and `windows-x64` NSIS installers.

---

## Honest Scope & Data Provenance

Pantry & Plate prioritizes **correctness and transparency** over inflated claims:

- **Strict Unit Integrity:** Pantry matching and shopping totals never silently guess conversions between `g`, `ml`, and `piece`. Incompatible units are explicitly flagged as **Check units** rather than producing misleading numbers.
- **Fail-Closed Nutrition Estimates:** Calorie estimates are computed strictly from verified **USDA FoodData Central (SR Legacy)** entries ([`docs/NUTRITION-SOURCES.md`](docs/NUTRITION-SOURCES.md)). All **100 of 100 recipes** now have complete verified coverage (**306 ingredient mappings**, with explicit oil-retention and bone-in edible-yield assumptions surfaced alongside estimates); any dish missing a verified mapping or serving count explicitly displays `Unavailable`—never partial totals or fabricated `0 kcal`.
- **No Silent Pantry Mutation:** Checking off an item as **Purchased** in the shopping list records your shopping progress without silently modifying pantry quantities.
- **No Cloud Dependency:** All data, catalog entries, nutrition tables, and 100 illustrations are bundled locally.

---

## Documentation

| Category | Document |
| --- | --- |
| **Operations & Packaging** | [V2 Source Runbook](docs/V2-RUNBOOK.md) · [Desktop Packaging Guide](docs/desktop-packaging.md) · [V1 Runbook](docs/V1-RUNBOOK.md) |
| **Feature Contracts** | [Staple Recommendations](docs/STAPLE-RECOMMENDATIONS-CONTRACT.md) · [Daily Inspiration](docs/DAILY-INSPIRATION-CONTRACT.md) · [Purchased Marks](docs/PURCHASED-MARKS-CONTRACT.md) · [Nutrition Contract](docs/NUTRITION-CONTRACT.md) · [Multi-Recipe Shopping](docs/V1-MULTI-RECIPE.md) |
| **Data & Provenance** | [USDA Nutrition Sources Audit](docs/NUTRITION-SOURCES.md) · [Recipe Catalog & Sources](docs/RECIPE-CATALOG.md) · [V2 Discovery Guide](docs/V2-DISCOVERY.md) |
| **Product & Planning** | [PRD (EN)](docs/PRD.md) · [PRD (ZH-CN)](docs/PRD.zh-CN.md) · [V2 Development Plan (ZH-CN)](docs/V2-DEVELOPMENT-PLAN.zh-CN.md) · [Iteration 1 Summary (ZH-CN)](docs/iteration-1-report.zh-CN.md) |

---

## Contributing

Contributions, bug reports, and verified USDA nutrition mappings are welcome! Please read **[CONTRIBUTING.md](CONTRIBUTING.md)** for setup instructions, branch/PR conventions, and verification requirements before opening a pull request.

### Project Team

Built collaboratively by:
- **Peng Ke** ([@kekepepe](https://github.com/kekepepe))
- **ChangPeng Shi** ([@Lsiav](https://github.com/Lsiav))
- **HaoZhe Feng** ([@fhhhz-todd](https://github.com/fhhhz-todd))
- **ZheKai Mao** ([@Justmao1](https://github.com/Justmao1))

---

## License & Acknowledgments

- **Source Code:** Licensed under the **[MIT License](LICENSE)**.
- **Third-Party Recipe & Nutrition Data (Separate Licenses & Provenance):**
  - 18 home-style recipes adapted from [Anduin2017/HowToCook](https://github.com/Anduin2017/HowToCook) (**Unlicense**, snapshots in `data/sources/howtocook/`).
  - 80 world recipes adapted from [UniTools Recipes](https://github.com/farcrak/unitools-recipes) (**CC BY-SA 4.0**, attribution: *UniTools — theunitools.com*; `data/world-recipes.json` remains under **CC BY-SA 4.0** and is not relicensed under MIT).
  - 306 nutrition mappings sourced from **USDA FoodData Central — SR Legacy** (Public Domain / CC0 1.0; full audit in [`docs/NUTRITION-SOURCES.md`](docs/NUTRITION-SOURCES.md)).
  - 100 bundled recipe illustrations generated for this project with provenance recorded in `data/world-image-manifest.json`.
