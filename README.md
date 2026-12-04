# DingDong: Continental Overhaul (`v0.29.0.8`)

> **Steam Workshop (Official):** [https://steamcommunity.com/sharedfiles/filedetails/?id=3849929136](https://steamcommunity.com/sharedfiles/filedetails/?id=3849929136) (`ID: 3849929136`)
> **1-Click 72-Mod Steam Collection (Subscribe to All):** [https://steamcommunity.com/sharedfiles/filedetails/?id=3849932230](https://steamcommunity.com/sharedfiles/filedetails/?id=3849932230) (`ID: 3849932230`)


**Live Showcase:** [https://blackbadhope.github.io/dingdong-continental-overhaul/](https://blackbadhope.github.io/dingdong-continental-overhaul/)  
**Download Release:** [v0.29.0.8 (×10-ONLY `28000×7200` + 72-Mod Pack)](https://github.com/BlackBadHope/dingdong-continental-overhaul/releases/tag/v0.29.0.8)  
**Required ×10 Core Engine (72-Mod Full Pack):** [BlackBadHope/dingdong-core-launcher](https://github.com/BlackBadHope/dingdong-core-launcher)

> **Strict ×10-ONLY World Doctrine (`28000×7200`)**  
> Every DingDong world is **×10 (`28000×7200` tiles) and ONLY ×10**. The entire continent — all 161 POIs, 61 Lore Cottages, deep oceans, and the Abyss — is engineered exclusively for `28000×7200`. Zero third-party `.tmod` redistribution and zero third-party third-party structure files assets.

---

![DingDong Continental Overhaul Hero Showcase](docs/assets/hero_showcase.png)


## x10 Continental World (`28,000 × 7,200`) & Custom Illustrated Quest / Chronicle UI

![Full x10 Continental World Map (28,000 x 7,200)](docs/assets/x10_world_map.jpg)

| Illustrated Quest Book & Reputation UI | World Chronicle & 3-Faction Storyline UI |
|---|---|
| ![Quest Book UI](docs/assets/ui_quests_book.png) | ![Chronicle UI](docs/assets/ui_chronicle_book.png) |

## Strict ×10-ONLY Doctrine & Required Core Engine

- **×10 (`28000×7200`) ONLY:** All DingDong worlds generate strictly at `28000×7200` continental scale.
- **Required ×10 Core Engine (72-Mod Full Pack):** **[BlackBadHope/dingdong-core-launcher](https://github.com/BlackBadHope/dingdong-core-launcher)** is **REQUIRED** to run the full 72-mod ×10 Continental Overhaul (Calamity, Thorium, SOTS, Fargo's Souls, Spirit Reforged, and 67+ curated mods).
  - **Why is it a separate MIT repository?** Strictly to comply with Steam Workshop & Re-Logic legal rules: zero Re-Logic bytes are redistributed, and the launcher runs against an isolated copy so Steam auto-updates never wipe your ×10 setup.
- **Solo Mode (DingDong Alone):** Running `DingDongBiomeHomes` solo can also boot ×10 (`28000×7200`) using the built-in built-in memory streaming (streaming world saves + LOH GC compaction safepoints) paired with the Steam Launch Options below. The full 72-mod pack requires DingDong Core Engine.

---

## Highlights & Verified QA Metrics

- **161/161 Procedural POIs Verified (`PASS`)** — handcrafted castles, coastal outposts, hill manors, sanctums, and biome landmarks built with clean procedural Terraria tile/wall architecture.
- **61/61 Resident Lore Cottages Verified** — bespoke themed homes and progression story chains across vanilla and cross-mod NPCs (including Calamity, Thorium, Spirit Reforged, and SOTS).
- **0/0 Walkability & Stair Defects** — every structure passes automated collision, door/stairs traversal, headroom, liquid containment, housing validity, and real Terraria sprite rendering QA.
- **0 Third-Party third-party structure files / 0 Third-Party `.tmod`** — all 161 structures are 100% original procedural builds, and all 71 companion mods install directly from their official Steam Workshop items via `modpack/install.txt`.
- **72-Mod Curated ModPack** — `DingDongBiomeHomes` + 71 curated content, QoL, fishing, and RPG mods ([full manifest](modpack/STEAM_COLLECTION_MANIFEST.md)) with 6 pre-tuned sanitized `ModConfigs/`.

---

## Real Terraria Sprite Gallery

| Royal Citadel (`Castle1`) | Tavernkeep's Inn (`DD2Bartender`) |
| :---: | :---: |
| ![Castle1](docs/assets/castle1.png) | ![Tavernkeep Residence](docs/assets/tavernkeep.png) |

| Guide's Timber Homestead (`Guide`) | Arcane Spire (`Wizard`) |
| :---: | :---: |
| ![Guide Residence](docs/assets/guide.png) | ![Wizard Residence](docs/assets/wizard.png) |

| Abyssal Sanctum (`SeaKing`) | Greaveil Hill Manor (`HillManor`) |
| :---: | :---: |
| ![SeaKing Residence](docs/assets/seaking.png) | ![Greaveil Hill Manor](docs/assets/hillmanor.png) |

---

## Installation — Zero Console, Zero Manual Setup (×10-ONLY `28000×7200`)

### Full 72-Mod Pack ×10 (2 Clicks — Recommended)

1. **Download [`DingDongLauncher-win-x64.zip`](https://github.com/BlackBadHope/dingdong-core-launcher/releases/latest)**, unzip, and run **`DingDongLauncher.exe`** (if Windows shows a blue "Windows protected your PC" pop-up, click **More info → Run anyway** — 100% open-source MIT, 0 Re-Logic bytes).
2. Click **"1. Subscribe to 72 Mods in Steam"** → **"Subscribe to all"** → wait for **`72 / 72`** and click **"2. PLAY DINGDONG ×10"**.

The launcher automatically finds Steam, enables all 72 mods, applies all 6 `ModConfigs/` (backing up your original `enabled.json`), builds the isolated ×10 engine without touching your Steam folder, applies optimal memory settings, and creates a Desktop shortcut. On Linux / Steam Deck, download **`DingDong-Play-Linux.sh`** from the same release.

### Solo ×10 Mode (1 Click — Steam Workshop Only)

Click **Subscribe** on [Steam Workshop (`3849929136`)](https://steamcommunity.com/sharedfiles/filedetails/?id=3849929136), launch **tModLoader** in Steam as usual, enable `DingDongBiomeHomes`, and create your ×10 (`28000×7200`) world. **No Steam Launch Options or console commands needed** — built-in memory streaming and automatic LOH GC safepoints handle Solo ×10 automatically.

---

## Repository Layout

```text
├── docs/                   # GitHub Pages live showcase & verified sprite renders
├── modpack/                # 72-mod pack manifest (enabled.json, install.txt, ModConfigs/)
├── LICENSE                 # MIT License
└── README.md               # Bilingual documentation (EN / RU)
```

---

<a id="russian"></a>
## Русский обзор (RU)

**DingDong: Continental Overhaul (`v0.29.0.8`)** — это строго **×10 (`28000×7200`)** континентальный оверхол и курируемая сборка из 72 модов для **tModLoader 2026.10.3.1** без сторонних `.tmod` и third-party structure files файлов.

- **Живая витрина:** [https://blackbadhope.github.io/dingdong-continental-overhaul/](https://blackbadhope.github.io/dingdong-continental-overhaul/)
- **Скачать релиз `v0.29.0.8`:** [GitHub Releases](https://github.com/BlackBadHope/dingdong-continental-overhaul/releases/tag/v0.29.0.8)
- **Обязательный движок ×10 (полная 72-модовая сборка):** [BlackBadHope/dingdong-core-launcher](https://github.com/BlackBadHope/dingdong-core-launcher)

### Строгая доктрина: ТОЛЬКО ×10 (`28000×7200`)

- **Все миры DingDong — ТОЛЬКО ×10 (`28000×7200` тайлов):** весь континент, 161 постройка POI, 61 лорный коттедж, глубокие океаны и Бездна созданы исключительно под масштаб `28000×7200`.
- **Обязательный движок ×10 (для полной 72-модовой сборки):** **[BlackBadHope/dingdong-core-launcher](https://github.com/BlackBadHope/dingdong-core-launcher)** — открытый MIT-патчер, **необходимый** для запуска полной 72-модовой сборки ×10. Размещён в отдельном репозитории строго по правилам Steam Workshop и Re-Logic (0 байт Re-Logic, изолированная копия, которую не затирают автообновления Steam).
- **Solo-режим (только DingDong):** один мод `DingDongBiomeHomes` запускает миры ×10 (`28000×7200`) в 1 клик прямо из Steam Workshop — без ручных параметров запуска. Для полной 72-модовой сборки используйте 2-клик лаунчер `DingDongLauncher.exe`.

### Что внутри и результаты QA

- **161/161 процедурных POI (`PASS`)** — замки, поместья, святилища и биомные аванпосты, прошедшие автоматическую проверку проходимости и рендера на реальных спрайтах Terraria.
- **61/61 лорных коттеджей NPC** — уникальные дома и сюжетные цепочки для ванильных и модовых жителей (Calamity, Thorium, Spirit Reforged, SOTS).
- **0/0 дефектов по гейтам A–E** и **0 сторонних third-party structure files** — все постройки сгенерированы оригинальным процедурным движком.
- **72 мода в сборке** — `DingDongBiomeHomes` + 71 официальный мод из Steam Workshop через `install.txt` и 6 очищенных пресетов `ModConfigs/`.

### Как установить и играть (без настроек и консоли)

**Полная сборка 72 модов ×10 (2 клика):**
1. Скачайте **[`DingDongLauncher-win-x64.zip`](https://github.com/BlackBadHope/dingdong-core-launcher/releases/latest)**, распакуйте и запустите **`DingDongLauncher.exe`** (если Windows покажет синее окно «Защита ПК» — нажмите **Подробнее → Выполнить в любом случае**; код полностью открыт, лицензия MIT).
2. В окне лаунчера нажмите **«1. Подписаться на 72 мода в Steam»** → **«Подписаться на всё»** → дождитесь **`72 / 72`** и жмите **«2. ИГРАТЬ В DINGDONG ×10»**.

Лаунчер сам найдёт Steam, включит все 72 мода, применит 6 конфигов, ускорит движок ×10 в отдельной папке (не трогая папку Steam) и создаст ярлык на Рабочем столе. Для Linux / Steam Deck в том же релизе есть скрипт **`DingDong-Play-Linux.sh`**.

**Solo ×10 (1 клик):**
Нажмите **«Подписаться»** в [Steam Workshop (`3849929136`)](https://steamcommunity.com/sharedfiles/filedetails/?id=3849929136), запустите **tModLoader** в Steam, включите мод и создайте мир ×10 — никаких параметров запуска вводить не нужно!

---

## License

MIT License — see [LICENSE](LICENSE).
