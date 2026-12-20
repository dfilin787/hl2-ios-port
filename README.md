# Half-Life 2 for iOS
Updates & discussion: https://t.me/dfilin787_works_github

**English** | [Русский](#русский)

---

## English

Unofficial port of the Source engine and **Half-Life 2** to **iOS** (iPhone / iPad, arm64).
The engine renders through ANGLE (OpenGL ES → Metal) and runs the full HL2 game code —
map loading, physics, AI and the touch controls all work natively on the device.

> **This project does not include any game content.** No maps, textures, models, sounds or
> other Valve assets are shipped here. You must supply them from your own legally purchased
> copy of Half-Life 2 on Steam. See [Installation](#installation).

### Features

- Native **arm64** build of the Source engine (Source 2018 codebase)
- Renders via **ANGLE** — OpenGL ES 3.0 on top of **Metal** (Apple A-series GPUs)
- **Touch controls** with on-screen buttons (jump, attack, use, quicksave, …) — configurable in-game
- Works with the full single-player campaign; loads `.bsp` maps directly from your game folder
- Full engine feature set from the upstream project: VTF 7.5, PBR, BSP v19–v21, MDL v46–v49,
  achievements without Steam, server browser without Steam
- Builds entirely in the cloud via GitHub Actions — no Mac required to produce an `.ipa`

### Status

| | |
|---|---|
| Engine | boots, renders, audio works |
| Game (HL2) | campaign playable on-screen |
| Tested on | iPhone 14 Pro Max, iOS 27.0.1 |
| Resolution | native device resolution (e.g. 2796×1290) |

### Installation

1. **Get an `.ipa`** — download it from the [Releases](../../releases) page.
   (Rebuilding from source is optional: run the **"HL2 iOS Build (unsigned IPA)"**
   workflow in the *Actions* tab, or build locally on a Mac with
   `./scripts/ios/build-deps.sh && ./scripts/ios/fetch-angle.sh && ./scripts/ios/package-ipa.sh`.)
2. **Sign and install** the unsigned `.ipa` with any sideloading tool
   (AltStore, Sideloadly, lcsign, GBox, Xcode, TrollStore, …) and your own certificate.
3. **Copy the game content** to the device (see the next section).
4. Launch the app and press *Start* in the launch dialog.
   The default command line is `-dev 2 -log`; keep it for useful logs while setting things up.

### Game content (required, not included)

The app reads content from its **Documents** folder (exposed via Files.app through
`UIFileSharingEnabled`):

```
<app>/Documents/hl2/         ← your Half-Life 2 game folder
<app>/Documents/platform/    ← engine platform folder
```

Steps on your PC:

1. In **Steam** → *Half-Life 2* → *Properties* → *Betas* → select **`steam_legacy`**
   (Pre-April 2024 build). This content layout matches the engine version — the current
   Anniversary build has different shader combos and **will not render correctly**.
2. Wait for Steam to download the branch, then copy **onto the device** (via Files.app,
   iTunes/Finder file sharing, or any file-manager app):
   - `Steam/steamapps/common/Half-Life 2/hl2/` → `Documents/hl2/`
     (you can skip `hl2/bin/`, `hl2/save/` — Windows binaries and PC saves are not needed)
   - `Steam/steamapps/common/Half-Life 2/platform/` → `Documents/platform/`

You need roughly **5 GB** of free space on the device.

### Language: interface and voice-over

The game boots in English by default. You can switch the interface (menus, subtitles,
HUD) and the voice-over separately:

**Interface / subtitles (Russian example):**
add `-language russian` to the *Command-line arguments* field in the app's launch
dialog (it is persisted — you only type it once). Any language shipped with your
Steam copy works (`_russian.txt`, `_french.txt`, … localization files).

**Voice-over (Russian example):**
voice lines are mounted through an explicit VPK line in `gameinfo.txt`, and Steam
normally swaps it for the installed language — on iOS there is no Steam, so edit it
once by hand:

1. Open the *Files* app on the device → the app's folder → `Documents/hl2/gameinfo.txt`
2. Find the line:
   ```
   game+mod			hl2/hl2_sound_vo_english.vpk
   ```
3. Change `_english` to your language:
   ```
   game+mod			hl2/hl2_sound_vo_russian.vpk
   ```
4. Save and start the game. The `hl2_sound_vo_russian_dir.vpk` archive must be present
   in `Documents/hl2/` (it is, if you copied the whole folder).

Do both steps and the game runs fully in Russian: text *and* voice.

### Reporting problems

The app writes logs into its Documents folder:
- `boot_diag.log` — early boot stages
- `engine.log` — engine spew (console output)

iOS crash reports for the app are in *Settings → Privacy & Security → Analytics & Improvements
→ Analytics Data* (`hl2_launcher-*.ips`).

Open an issue with those files attached — they pinpoint the failure immediately.

### Building

Everything is automated:

| Script | What it does |
|---|---|
| `scripts/ios/build-deps.sh` | cross-compiles zlib/libpng/libjpeg/freetype/curl + SDL2 framework for iOS arm64 |
| `scripts/ios/fetch-angle.sh` | downloads a prebuilt ANGLE (libEGL/libGLESv2) for iOS from [kivy/angle-builder](https://github.com/kivy/angle-builder) releases |
| `scripts/ios/package-ipa.sh` | builds the engine + game with waf (`--ios --togles --angle`), assembles the `.app`, ad-hoc signs it and zips an unsigned `.ipa` |

CI workflow: [`.github/workflows/build-hl2-ios.yml`](.github/workflows/build-hl2-ios.yml)
(manual trigger, produces an unsigned IPA artifact).

### Credits

- **nillerusr** — [source-engine](https://github.com/nillerusr/source-engine) (modernised Source codebase this port is built on)
- **IHateNumber3** — [source-engine-ios-render-build](https://github.com/IHateNumber3/source-engine-ios-render-build) (initial iOS build scripts and render fixes)
- **mittorn** — iOS launch dialog (from the Xash3D project)
- **kivy/angle-builder** — prebuilt ANGLE binaries for iOS
- Valve Corporation — Source engine and Half-Life 2

### Legal

See [NOTICE.md](NOTICE.md). In short: this repository contains only engine source code under
the Valve Source 1 SDK license; **all game content belongs to Valve and must be supplied by
the player** from their own purchased copy. Not affiliated with, endorsed by or connected to
Valve in any way.

---

## Русский

Неофициальный порт движка Source и **Half-Life 2** на **iOS** (iPhone / iPad, arm64).
Движок рендерит через ANGLE (OpenGL ES → Metal) и выполняет полноценный игровой код HL2 —
загрузка карт, физика, AI и сенсорное управление работают нативно на устройстве.

> **Проект не содержит игрового контента.** Ни карт, ни текстур, ни моделей, ни звуков и
> прочих ассетов Valve здесь нет. Вы должны скопировать их из собственной легально
> приобретённой копии Half-Life 2 в Steam. См. [Установка](#установка).

### Возможности

- Нативная **arm64**-сборка движка Source (кодовая база Source 2018)
- Рендер через **ANGLE** — OpenGL ES 3.0 поверх **Metal** (GPU Apple A-серии)
- **Сенсорное управление** с экранными кнопками (прыжок, атака, использование,
  быстрый сейв и т.д.) — настраивается в игре
- Работает с полноценной одиночной кампанией; карты `.bsp` читаются прямо из папки игры
- Полный набор возможностей верхнеуровневого проекта: VTF 7.5, PBR, BSP v19–v21,
  MDL v46–v49, достижения без Steam, серверный браузер без Steam
- Сборка целиком в облаке через GitHub Actions — для получения `.ipa` Mac не нужен

### Статус

| | |
|---|---|
| Движок | запускается, рендерит, звук работает |
| Игра (HL2) | кампания играбельна на экране |
| Протестировано на | iPhone 14 Pro Max, iOS 27.0.1 |
| Разрешение | нативное разрешение устройства (напр. 2796×1290) |

### Установка

1. **Получите `.ipa`** — скачайте его со страницы [Релизы](../../releases).
   (Пересборка из исходников опциональна: запустите воркфлоу **"HL2 iOS Build (unsigned IPA)"**
   во вкладке *Actions* или соберите локально на Mac командами
   `./scripts/ios/build-deps.sh && ./scripts/ios/fetch-angle.sh && ./scripts/ios/package-ipa.sh`.)
2. **Подпишите и установите** unsigned-`.ipa` любым инструментом сидлоадинга
   (AltStore, Sideloadly, lcsign, GBox, Xcode, TrollStore, …) со своим сертификатом.
3. **Скопируйте игровой контент** на устройство (см. следующий раздел).
4. Запустите приложение и нажмите *Start* в стартовом диалоге.
   Командная строка по умолчанию — `-dev 2 -log`; оставьте её для полезных логов на время настройки.

### Игровой контент (обязателен, не включён)

Приложение читает контент из папки **Documents** (доступна через приложение «Файлы»
благодаря `UIFileSharingEnabled`):

```
<приложение>/Documents/hl2/         ← ваша папка игры Half-Life 2
<приложение>/Documents/platform/    ← папка platform движка
```

Порядок действий на ПК:

1. В **Steam** → *Half-Life 2* → *Свойства* → *Бета-версии* → выберите **`steam_legacy`**
   (сборка до апрельской 2024). Эта раскладка контента соответствует версии движка —
   актуальная Anniversary-сборка имеет другие комбо шейдеров и **не отрисуется корректно**.
2. Дождитесь загрузки ветки Steam, затем скопируйте **на устройство** (через «Файлы»,
   iTunes/Finder или любой файловый менеджер):
   - `Steam/steamapps/common/Half-Life 2/hl2/` → `Documents/hl2/`
     (можно пропустить `hl2/bin/` и `hl2/save/` — виндовые бинарники и ПК-сейвы не нужны)
   - `Steam/steamapps/common/Half-Life 2/platform/` → `Documents/platform/`

Понадобится примерно **5 ГБ** свободного места на устройстве.

### Язык: интерфейс и озвучка

Игра стартует на английском. Интерфейс (меню, субтитры, HUD) и озвучка
переключаются раздельно:

**Интерфейс / субтитры (пример для русского):**
добавьте `-language russian` в поле *Command-line arguments* в стартовом диалоге
приложения (значение сохраняется — вводится один раз). Работает любой язык из вашей
Steam-копии (файлы локализации `_russian.txt`, `_french.txt`, …).

**Озвучка (пример для русского):**
озвучка монтируется отдельной строкой VPK в `gameinfo.txt` — обычно её подменяет сам
Steam под язык установки, но на iOS Steam нет, поэтому правим один раз руками:

1. Откройте на устройстве приложение «Файлы» → папку приложения → `Documents/hl2/gameinfo.txt`
2. Найдите строку:
   ```
   game+mod			hl2/hl2_sound_vo_english.vpk
   ```
3. Замените `_english` на свой язык:
   ```
   game+mod			hl2/hl2_sound_vo_russian.vpk
   ```
4. Сохраните и запустите игру. Файл `hl2_sound_vo_russian_dir.vpk` должен лежать
   в `Documents/hl2/` (он там есть, если вы копировали папку целиком).

Выполните оба шага — и игра полностью на русском: и текст, и озвучка.

### Сообщение о проблемах

Приложение пишет логи в свою папку Documents:
- `boot_diag.log` — ранние стадии загрузки
- `engine.log` — вывод движка (консоль)

Крэш-репорты iOS для приложения лежат в *Настройки → Конфиденциальность и безопасность →
Аналитика и улучшения → Данные аналитики* (`hl2_launcher-*.ips`).

Откройте issue с приложенными файлами — они сразу указывают на место сбоя.

### Сборка

Всё автоматизировано:

| Скрипт | Что делает |
|---|---|
| `scripts/ios/build-deps.sh` | кросс-компилирует zlib/libpng/libjpeg/freetype/curl + SDL2-фреймворк под iOS arm64 |
| `scripts/ios/fetch-angle.sh` | скачивает готовый ANGLE (libEGL/libGLESv2) для iOS из релизов [kivy/angle-builder](https://github.com/kivy/angle-builder) |
| `scripts/ios/package-ipa.sh` | собирает движок и игру через waf (`--ios --togles --angle`), формирует `.app`, подписывает ad-hoc и упаковывает unsigned-`.ipa` |

CI-воркфлоу: [`.github/workflows/build-hl2-ios.yml`](.github/workflows/build-hl2-ios.yml)
(ручной запуск, артефакт — unsigned IPA).

### Благодарности

- **nillerusr** — [source-engine](https://github.com/nillerusr/source-engine) (модернизированная кодовая база Source, на которой построен порт)
- **IHateNumber3** — [source-engine-ios-render-build](https://github.com/IHateNumber3/source-engine-ios-render-build) (начальные скрипты iOS-сборки и фиксы рендера)
- **mittorn** — iOS-диалог запуска (из проекта Xash3D)
- **kivy/angle-builder** — готовые ANGLE-бинарники для iOS
- Valve Corporation — движок Source и Half-Life 2

### Правовая информация

См. [NOTICE.md](NOTICE.md). Коротко: репозиторий содержит только исходный код движка
под лицензией Valve Source 1 SDK; **весь игровой контент принадлежит Valve и должен
предоставляться игроком** из собственной купленной копии. Проект никак не связан с Valve,
не одобрен и не спонсируется ей.
