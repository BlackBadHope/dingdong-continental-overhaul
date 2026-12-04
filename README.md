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

## Installation (×10-ONLY `28000×7200`)

### Full 72-Mod Continental Overhaul (Requires DingDong Core Engine)

1. **Install Steam tModLoader** (App ID `1281930`, requires licensed Terraria) on version `2026.10.3.1`.
2. **Install the Required ×10 Core Engine** from **[BlackBadHope/dingdong-core-launcher](https://github.com/BlackBadHope/dingdong-core-launcher)** (MIT open-source runtime patcher, 0 Re-Logic bytes, isolated copy protected from Steam updates).
3. **Download Release Assets** from [Releases (`v0.29.0.8`)](https://github.com/BlackBadHope/dingdong-continental-overhaul/releases/tag/v0.29.0.8):
   - `DingDongBiomeHomes.tmod`
   - `DingDong-ModPack-v0.29.0.8.zip`
4. **Install the Anchor Mod**:
   - Place `DingDongBiomeHomes.tmod` into your tModLoader `Mods/` folder:
     - Windows: `Documents\My Games\Terraria\tModLoader\Mods\`
     - Linux: `~/.local/share/Terraria/tModLoader/Mods/`
     - macOS: `~/Library/Application Support/Terraria/tModLoader/Mods/`
5. **Import the 72-Mod Curated ModPack**:
   - Extract `DingDong-ModPack-v0.29.0.8.zip` into `ModPacks\DingDong-Continental-Overhaul\` (so `enabled.json`, `install.txt`, and `ModConfigs\` sit inside that folder).
   - Launch via **DingDong Core Engine** → **Workshop → Mod Packs → DingDong-Continental-Overhaul → Enable This Pack**.
   - tModLoader automatically downloads all 71 companion mods from the official Steam Workshop and applies the sanitized `ModConfigs/`.
6. **Reload Mods & Generate your ×10 (`28000×7200`) World!**

### Solo Mode (DingDong Alone on Stock tModLoader)

Running `DingDongBiomeHomes` solo (without the 71 companion mods) can also boot ×10 (`28000×7200`) using the built-in **built-in memory streaming** + the Steam Launch Options below:

```text
DOTNET_gcServer=0 DOTNET_GCConserveMemory=5 DOTNET_GCRetainVM=0
```

> **Windows Note:** Steam passes Launch Options as command arguments, not environment variables. On Windows, set these as User Environment Variables (or launch via a `.bat` script that runs `set DOTNET_gcServer=0`, `set DOTNET_GCConserveMemory=5`, `set DOTNET_GCRetainVM=0` before starting `tModLoader`). On Linux/Steam Deck, use `DOTNET_gcServer=0 DOTNET_GCConserveMemory=5 DOTNET_GCRetainVM=0 %command%`.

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
- **Solo-режим (только DingDong):** один мод `DingDongBiomeHomes` может запускать миры ×10 (`28000×7200`) благодаря встроенной системе built-in memory streaming (потоковые сохранения streaming save + automatic memory cleanup) и параметрам запуска Steam ниже. Для полной 72-модовой сборки требуется DingDong Core Engine.

### Что внутри и результаты QA

- **161/161 процедурных POI (`PASS`)** — замки, поместья, святилища и биомные аванпосты, прошедшие автоматическую проверку проходимости и рендера на реальных спрайтах Terraria.
- **61/61 лорных коттеджей NPC** — уникальные дома и сюжетные цепочки для ванильных и модовых жителей (Calamity, Thorium, Spirit Reforged, SOTS).
- **0/0 дефектов по гейтам A–E** и **0 сторонних third-party structure files** — все постройки сгенерированы оригинальным процедурным движком.
- **72 мода в сборке** — `DingDongBiomeHomes` + 71 официальный мод из Steam Workshop через `install.txt` и 6 очищенных пресетов `ModConfigs/`.

### Установка (полная 72-модовая сборка ×10)

1. Установите **tModLoader 2026.10.3.1** в Steam и установите обязательный **DingDong Core Engine** из [BlackBadHope/dingdong-core-launcher](https://github.com/BlackBadHope/dingdong-core-launcher).
2. Скачайте `DingDongBiomeHomes.tmod` и `DingDong-ModPack-v0.29.0.8.zip` со страницы [релиза `v0.29.0.8`](https://github.com/BlackBadHope/dingdong-continental-overhaul/releases/tag/v0.29.0.8).
3. Скопируйте `DingDongBiomeHomes.tmod` в папку `Documents\My Games\Terraria\tModLoader\Mods\`.
4. Распакуйте `DingDong-ModPack-v0.29.0.8.zip` в `Documents\My Games\Terraria\tModLoader\ModPacks\DingDong-Continental-Overhaul\`.
5. Запустите игру через **DingDong Core Engine**, откройте **Workshop → Mod Packs → DingDong-Continental-Overhaul → Enable This Pack** — 71 мод скачается из Steam Workshop, а конфиги применятся автоматически. Создайте мир ×10 (`28000×7200`).

### Параметры памяти для Solo-режима ×10

```text
DOTNET_gcServer=0 DOTNET_GCConserveMemory=5 DOTNET_GCRetainVM=0
```

Задайте эти переменные окружения перед запуском tModLoader (на Linux/Steam Deck добавьте `%command%` в конец строки параметров запуска Steam) для запуска Solo ×10 (`28000×7200`) со встроенной системой built-in memory streaming.

---

## License

MIT License — see [LICENSE](LICENSE).
