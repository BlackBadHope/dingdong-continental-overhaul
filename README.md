# DingDong: Continental Overhaul (`v0.29.0.8`)

**Live Showcase:** [https://blackbadhope.github.io/dingdong-continental-overhaul/](https://blackbadhope.github.io/dingdong-continental-overhaul/)  
**Download Release:** [v0.29.0.8 (Stock tModLoader + ModPack)](https://github.com/BlackBadHope/dingdong-continental-overhaul/releases/tag/v0.29.0.8)  
**Optional ×10 Core Engine (Track B):** [BlackBadHope/dingdong-core-launcher](https://github.com/BlackBadHope/dingdong-core-launcher)

> **Track A — Stock tModLoader Edition (`2026.10.3.1`)**  
> Built for standard Steam **tModLoader 2026.10.3.1** with zero client patches, zero third-party `.tmod` redistribution, and zero third-party `.shstruct` assets.

---

![DingDong Continental Overhaul Hero Showcase](docs/assets/hero_showcase.png)

## Highlights & Verified QA Metrics

- **161/161 Procedural POIs Verified (`PASS`)** — handcrafted castles, coastal outposts, hill manors, sanctums, and biome landmarks built with clean procedural Terraria tile/wall architecture.
- **61/61 Resident Lore Cottages Verified** — bespoke themed homes and progression story chains across vanilla and cross-mod NPCs (including Calamity, Thorium, Spirit Reforged, and SOTS).
- **0/0 Playability Defects** — every structure passes automated collision, door/stairs traversal, housing validity, and real Terraria sprite rendering QA.
- **0 Third-Party `.shstruct` / 0 Third-Party `.tmod`** — all 161 structures are 100% original procedural builds, and all 71 companion mods install directly from their official Steam Workshop items via `modpack/install.txt`.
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

## 2-Minute Installation (Stock tModLoader 2026.10.3.1)

1. **Install Steam tModLoader** (App ID `1281930`, requires licensed Terraria) on version `2026.10.3.1`.
2. **Download the Release Assets** from [Releases (`v0.29.0.8`)](https://github.com/BlackBadHope/dingdong-continental-overhaul/releases/tag/v0.29.0.8):
   - `DingDongBiomeHomes.tmod`
   - `DingDong-ModPack-v0.29.0.8.zip`
3. **Install the Anchor Mod**:
   - Place `DingDongBiomeHomes.tmod` into your local tModLoader `Mods/` folder:
     - Windows: `Documents\My Games\Terraria\tModLoader\Mods\`
     - Linux: `~/.local/share/Terraria/tModLoader/Mods/`
     - macOS: `~/Library/Application Support/Terraria/tModLoader/Mods/`
4. **Import the Curated ModPack**:
   - Extract `DingDong-ModPack-v0.29.0.8.zip` into your tModLoader `ModPacks\DingDong-Continental-Overhaul\` folder (so `enabled.json`, `install.txt`, and `ModConfigs\` sit inside that folder).
   - Launch tModLoader → **Workshop → Mod Packs → DingDong-Continental-Overhaul → Enable This Pack**.
   - tModLoader automatically downloads all 71 companion mods directly from the official Steam Workshop and applies the sanitized `ModConfigs/`.
5. **Reload Mods & Generate a Large World** — enjoy the Continental Overhaul!

---

## Recommended Steam Launch Options (16 GB RAM)

Running a 72-mod pack (Calamity + Thorium + Spirit Reforged + SOTS + Fargo's) on a 16 GB RAM system is dramatically smoother with .NET Server GC disabled and memory conservation enabled.

In Steam: **Right-click tModLoader → Properties → General → Launch Options**:

```text
DOTNET_gcServer=0 DOTNET_GCConserveMemory=5 DOTNET_GCRetainVM=0
```

> **Windows Note:** Steam passes Launch Options as command arguments, not environment variables. On Windows, set these as User Environment Variables (or launch via a `.bat` script that runs `set DOTNET_gcServer=0`, `set DOTNET_GCConserveMemory=5`, `set DOTNET_GCRetainVM=0` before starting `tModLoader`). On Linux/Steam Deck, use `DOTNET_gcServer=0 DOTNET_GCConserveMemory=5 DOTNET_GCRetainVM=0 %command%`.

---

## Optional Track B: ×10 Continental World Engine

Want massive ×10 continental worlds (`42,000 × 6,000+` tiles) beyond stock tModLoader world size limits? Check out the optional companion Track B launcher:

- **[BlackBadHope/dingdong-core-launcher](https://github.com/BlackBadHope/dingdong-core-launcher)** — standalone Track B ×10 Core Engine & launcher.

---

## Repository Layout

```text
├── docs/                   # GitHub Pages live showcase & verified Wave 6 sprite renders
├── modpack/                # Track A ModPack manifest (enabled.json, install.txt, ModConfigs/)
├── LICENSE                 # MIT License
└── README.md               # Bilingual documentation (EN / RU)
```

---

<a id="russian"></a>
## Русский обзор (RU)

**DingDong: Continental Overhaul (`v0.29.0.8`)** — это контентный оверхол и курируемая сборка из 72 модов для стандартного **Steam tModLoader 2026.10.3.1** (Track A) без модификаций клиента и без сторонних `.tmod` или `.shstruct` файлов.

- **Живая витрина:** [https://blackbadhope.github.io/dingdong-continental-overhaul/](https://blackbadhope.github.io/dingdong-continental-overhaul/)
- **Скачать релиз `v0.29.0.8`:** [GitHub Releases](https://github.com/BlackBadHope/dingdong-continental-overhaul/releases/tag/v0.29.0.8)
- **Опциональный движок ×10 (Track B):** [BlackBadHope/dingdong-core-launcher](https://github.com/BlackBadHope/dingdong-core-launcher)

### Что внутри и результаты QA

- **161/161 процедурных POI (`PASS`)** — замки, поместья, святилища и биомные аванпосты, прошедшие автоматическую проверку проходимости и рендера на реальных спрайтах Terraria.
- **61/61 лорных коттеджей NPC** — уникальные дома и сюжетные цепочки для ванильных и модовых жителей (Calamity, Thorium, Spirit Reforged, SOTS).
- **0/0 дефектов играбельности** и **0 сторонних `.shstruct`** — все постройки сгенерированы оригинальным процедурным движком.
- **72 мода в сборке** — `DingDongBiomeHomes` + 71 официальный мод из Steam Workshop через `install.txt` и 6 очищенных пресетов `ModConfigs/`.

### Установка за 2 минуты (Stock tModLoader)

1. Установите **tModLoader 2026.10.3.1** в Steam.
2. Скачайте `DingDongBiomeHomes.tmod` и `DingDong-ModPack-v0.29.0.8.zip` со страницы [релиза `v0.29.0.8`](https://github.com/BlackBadHope/dingdong-continental-overhaul/releases/tag/v0.29.0.8).
3. Скопируйте `DingDongBiomeHomes.tmod` в папку `Documents\My Games\Terraria\tModLoader\Mods\`.
4. Распакуйте `DingDong-ModPack-v0.29.0.8.zip` в `Documents\My Games\Terraria\tModLoader\ModPacks\DingDong-Continental-Overhaul\`.
5. В игре откройте **Workshop → Mod Packs → DingDong-Continental-Overhaul → Enable This Pack** — tModLoader сам загрузит 71 мод из Steam Workshop и применит конфиги.

### Рекомендуемые параметры памяти для 16 ГБ ОЗУ

```text
DOTNET_gcServer=0 DOTNET_GCConserveMemory=5 DOTNET_GCRetainVM=0
```

Задайте эти переменные окружения перед запуском tModLoader (на Linux/Steam Deck добавьте `%command%` в конец строки параметров запуска Steam), чтобы снизить пиковое потребление ОЗУ и убрать микрофризы сборщика мусора.

---

## License

MIT License — see [LICENSE](LICENSE).
