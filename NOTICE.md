# Legal notices / Правовые уведомления

## Project status

This is an unofficial, non-commercial fan port of the **Source engine** and the
**Half-Life 2** game code to Apple iOS. It is **not affiliated with, sponsored by or
endorsed by Valve Corporation**. The purpose is preservation and platform availability —
Half-Life 2 has never had an official iOS release.

Проект — неофициальный, некоммерческий фан-порт движка **Source** и игрового кода
**Half-Life 2** на Apple iOS. Он **не связан с Valve Corporation, не спонсируется и
не одобряется ею**. Цель — сохранение и доступность игры на платформе: официального
iOS-релиза Half-Life 2 никогда не существовало.

## What this repository contains (and what it does not)

| Component | Owner | License / terms |
|---|---|---|
| Source engine source code (engine, game client/server code) | Valve Corporation | Source 1 SDK license (see `LICENSE`) |
| Modernisation / fixes / build system of the upstream codebase | nillerusr ([source-engine](https://github.com/nillerusr/source-engine)) and its contributors | distributed under the same Source 1 SDK license |
| iOS build scripts, launch dialog, iOS-specific patches | this project's authors and [IHateNumber3](https://github.com/IHateNumber3/source-engine-ios-render-build), mittorn (Xash3D launch dialog) | MIT-style, see below |
| `vscript/` runtime (Squirrel, Lua) | Valve Corporation / Squirrel / Lua authors | see `thirdpartylegalnotices.txt` |
| Vendored third-party libraries (`thirdparty/`): zlib, libpng, libjpeg, freetype, curl, SDL2, protobuf, openal and others | their respective authors | see `thirdpartylegalnotices.txt` and license files inside each library |
| ANGLE binaries (fetched at build time) | Google / The ANGLE Project / [kivy/angle-builder](https://github.com/kivy/angle-builder) | BSD-style (see ANGLE's LICENSE) |
| `extras_dir.vpk` (touch UI materials, fetched at build time) | nillerusr ([srceng-android](https://github.com/nillerusr/srceng-android)) | Source 1 SDK license |

**This repository does NOT contain, and must never contain, any Half-Life 2 game
content**: no maps (`.bsp`), no VPK archives with textures/models/sounds, no materials,
no voice-over, no game art. All such assets are © Valve Corporation. Players must copy
them from their own legally purchased Steam copy — see README for instructions.
The repository has no affiliation with piracy; it only builds the engine binary.

**Репозиторий НЕ содержит и не должен содержать игровой контент Half-Life 2**: ни карт
(`.bsp`), ни VPK-архивов с текстурами/моделями/звуками, ни материалов, ни озвучки, ни
игрового арта. Все такие ассеты — © Valve Corporation. Игроки обязаны скопировать их из
собственной легально купленной копии Steam — инструкции в README. Репозиторий не имеет
отношения к пиратству — он собирает только бинарник движка.

## Important notes on the engine code

- The codebase originates from the 2018 Source code leak (as maintained publicly by the
  upstream project). Valve has not formally licensed the leaked engine internals; this
  project uses the same publicly available code as dozens of other community ports and
  derives **no commercial benefit** from it. If Valve requests, the repository will be
  removed or brought into compliance immediately.
- Кодовая база происходит из утёкших в 2018 году исходников Source (в том виде, в котором
  их публично поддерживает верхний проект). Valve не лицензировала внутренности движка
  формально; этот проект использует тот же общедоступный код, что и десятки других
  портов сообщества, и **не извлекает из него коммерческой выгоды**. По запросу Valve
  репозиторий будет немедленно удалён или приведён в соответствие с её требованиями.

## License

The engine code in this repository is distributed under the **Valve Source 1 SDK license**
(`LICENSE`), as required by that license: distribution is free-of-charge only, and any
distribution must include `LICENSE` and `thirdpartylegalnotices.txt`.

Build scripts and iOS-specific patches authored for this port
(`scripts/ios/`, `.github/workflows/build-hl2-ios.yml`, iOS source fixes) are additionally
released under the MIT license:

Код движка в этом репозитории распространяется по **лицензии Valve Source 1 SDK**
(`LICENSE`), как того требует эта лицензия: распространение только безвозмездное, при
распространении должны прилагаться `LICENSE` и `thirdpartylegalnotices.txt`.

Скрипты сборки и iOS-специфичные правки, написанные для этого порта
(`scripts/ios/`, `.github/workflows/build-hl2-ios.yml`, фиксы исходников под iOS),
дополнительно выпущены под лицензией MIT:

```
MIT License

Copyright (c) 2026 dfilin787

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

**Scope:** the MIT grant covers only the files listed above. It does not change the
license of the Valve engine code (`LICENSE`) and grants no rights to any game content.
If any file combines engine code with port-specific code, the Source 1 SDK license
remains controlling for that combination as a whole.

**Область действия:** MIT покрывает только перечисленные файлы. Он не меняет лицензию
кода движка Valve (`LICENSE`) и не даёт никаких прав на игровой контент.
