**Languages:** [English](FILE-STRUCTURE) | [العربية](ar-FILE-STRUCTURE) | [Čeština](cs-FILE-STRUCTURE) | [Deutsch](de-FILE-STRUCTURE) | [Español](es-FILE-STRUCTURE) | [فارسی](fa-FILE-STRUCTURE) | [Français](fr-FILE-STRUCTURE) | [हिन्दी](hi-FILE-STRUCTURE) | [Bahasa Indonesia](id-FILE-STRUCTURE) | [Italiano](it-FILE-STRUCTURE) | [日本語](ja-FILE-STRUCTURE) | [한국어](ko-FILE-STRUCTURE) | Nederlands | [Polski](pl-FILE-STRUCTURE) | [Português](pt-FILE-STRUCTURE) | [Русский](ru-FILE-STRUCTURE) | [Svenska](sv-FILE-STRUCTURE) | [ไทย](th-FILE-STRUCTURE) | [Türkçe](tr-FILE-STRUCTURE) | [Українська](uk-FILE-STRUCTURE) | [Tiếng Việt](vi-FILE-STRUCTURE) | [中文](zh-FILE-STRUCTURE)

---

<!--
  ======================================================================
   COPG-VD  ::  global device spoofer
   Spoof your device fingerprint and build.

   Copyright (C) 2026  AlirezaParsi & VD171 (Fork by VD171)
   SPDX-License-Identifier: AGPL-3.0-or-later

   Licensed under the GNU AGPL v3.0 or later. You may obtain a copy at
   https://www.gnu.org/licenses/agpl-3.0.html

   Site           : https://vd171.ru
   Site           : https://vd.priv8.ru
   Site           : https://vd171.github.io/VD-Modules/
   Source         : https://github.com/VD171/COPG-VD
   GitHub         : @VD171 https://github.com/VD171
   XDA-Developers : @VD171 https://xdaforums.com/m/vd171.4699873/
   XDA thread     : https://xdaforums.com/t/COPG-VD.4807698/
   Telegram       : @VD_Priv8 https://t.me/VD_Priv8
   Channel        : @Priv8_VD https://t.me/Priv8_VD
   Discord        : @VD.Priv8 https://discord.com/users/1296831918989639721
   E-mail         : vd.priv8@pm.me
  ======================================================================
-->

> **Languages:** [English](nl-FILE-STRUCTURE) · [العربية](nl-FILE-STRUCTURE) · [Čeština](nl-FILE-STRUCTURE) · [Deutsch](nl-FILE-STRUCTURE) · [Español](nl-FILE-STRUCTURE) · [فارسی](nl-FILE-STRUCTURE) · [Français](nl-FILE-STRUCTURE) · [हिन्दी](nl-FILE-STRUCTURE) · [Bahasa Indonesia](nl-FILE-STRUCTURE) · [Italiano](nl-FILE-STRUCTURE) · [日本語](nl-FILE-STRUCTURE) · [한국어](nl-FILE-STRUCTURE) · Nederlands · [Polski](nl-FILE-STRUCTURE) · [Português](nl-FILE-STRUCTURE) · [Русский](nl-FILE-STRUCTURE) · [Svenska](nl-FILE-STRUCTURE) · [ไทย](nl-FILE-STRUCTURE) · [Türkçe](nl-FILE-STRUCTURE) · [Українська](nl-FILE-STRUCTURE) · [Tiếng Việt](nl-FILE-STRUCTURE) · [中文](nl-FILE-STRUCTURE)

---

# Bestandsstructuur

Waar alles zich bevindt in de repository.

```
COPG-VD/
├── zygisk/                     # native bron (gebouwd tot libspoof.so, per ABI)
│   ├── spoof_module.cpp        # de Zygisk-module: scope, engines, config
│   ├── prop_virtualizer.cpp    # clean-room property-remap per proces (prop hook)
│   ├── prop_virtualizer.hpp
│   ├── atexit.cpp              # vendored (AOSP)
│   ├── jsmn.h                  # vendored JSON-parser (MIT)
│   └── CMakeLists.txt
│
├── module/                     # de flashbare module
│   ├── module.prop             # id, name, version, versionCode, updateJson
│   ├── customize.sh            # setup tijdens installatie
│   ├── service.sh              # boot: past de apparaatbrede resetprop-groepen toe
│   ├── uninstall.sh            # verwijdert de module en zijn tijdelijke status
│   ├── fingerprint-update.sh   # profiel-fetcher + Analyze
│   ├── sepolicy.rule           # laat het geïnjecteerde proces de config lezen
│   ├── update.json             # manifest van de in-app updater
│   ├── COPG-VD.json.example     # een gedocumenteerde voorbeeldconfig
│   ├── zygisk/<abi>.so         # gebouwde library (toegevoegd door CI bij het packagen)
│   ├── META-INF/               # installer-stub
│   ├── system/                 # bestanden gemount in het system
│   └── webroot/                # de WebUI
│       ├── index.html  scripts.js  i18n.js  styles.css  fonts.css  config.json
│       ├── marked.min.js  icon.png
│       └── lang/               # en.js + en.json + 20 <code>.json-vertalingen
│
├── .github/
│   ├── workflows/
│   │   ├── COPG-VD.yml          # build + release (workflow_dispatch)
│   │   ├── update-json.yml      # dagelijkse profielverversing
│   │   └── wiki-sync.yml        # spiegelt docs/ naar de GitHub-wiki
│   └── scripts/
│       ├── version.sh           # enkele bron van de versie (module.prop)
│       ├── gen_wiki.sh          # rendert de wiki vanuit docs/
│       └── update_copg_json.py  # de helper voor de dagelijkse verversing
│
├── tools/                      # documentation and i18n maintenance scripts
│   ├── fix-switchers.py        # set the language switcher on every doc
│   ├── fix-links.py            # normalize cross-doc links per location
│   ├── readme-docs.py          # refresh the README documentation section
│   └── sync-docs-example.py    # keep the docs example on the shipped profile
│
├── docs/                       # documentatie (deze map)
│   ├── USER-GUIDE.md  CONFIGURATION.md  ARCHITECTURE.md  FILE-STRUCTURE.md
│   └── <code>/                 # dezelfde docs in elk van de 20 talen
│
├── README.md + README.<code>.md   # 21 talen
├── CHANGELOG.md
├── CONTRIBUTING.md  CODE_OF_CONDUCT.md  SECURITY.md
├── LICENSE                     # AGPL-3.0-or-later
└── screenshots/                # afbeeldingen die de README gebruikt
```

## De runtime-config (niet in de repo)

`/data/adb/COPG-VD/` op het apparaat is de eigen map van de module: `COPG-VD.json` bevat het profiel
en de instellingen (zie [CONFIGURATION.md](nl-CONFIGURATION)), naast `update.log`, `update.state` en
`update.status`. De config wordt nooit gecommit, `module/COPG-VD.json.example`
is het sjabloon.

<!-- doc-footer -->

---

> _Deze documentatie is gegenereerd met Claude (Anthropic) en wordt onderhouden door VD171. Correcties en verbeteringen zijn welkom, zie [CONTRIBUTING.md](nl-CONTRIBUTING)._
