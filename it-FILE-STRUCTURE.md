**Languages:** [English](FILE-STRUCTURE) | [العربية](ar-FILE-STRUCTURE) | [Čeština](cs-FILE-STRUCTURE) | [Deutsch](de-FILE-STRUCTURE) | [Español](es-FILE-STRUCTURE) | [فارسی](fa-FILE-STRUCTURE) | [Français](fr-FILE-STRUCTURE) | [हिन्दी](hi-FILE-STRUCTURE) | [Bahasa Indonesia](id-FILE-STRUCTURE) | Italiano | [日本語](ja-FILE-STRUCTURE) | [한국어](ko-FILE-STRUCTURE) | [Nederlands](nl-FILE-STRUCTURE) | [Polski](pl-FILE-STRUCTURE) | [Português](pt-FILE-STRUCTURE) | [Русский](ru-FILE-STRUCTURE) | [Svenska](sv-FILE-STRUCTURE) | [ไทย](th-FILE-STRUCTURE) | [Türkçe](tr-FILE-STRUCTURE) | [Українська](uk-FILE-STRUCTURE) | [Tiếng Việt](vi-FILE-STRUCTURE) | [中文](zh-FILE-STRUCTURE)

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

> **Languages:** [English](it-FILE-STRUCTURE) · [العربية](it-FILE-STRUCTURE) · [Čeština](it-FILE-STRUCTURE) · [Deutsch](it-FILE-STRUCTURE) · [Español](it-FILE-STRUCTURE) · [فارسی](it-FILE-STRUCTURE) · [Français](it-FILE-STRUCTURE) · [हिन्दी](it-FILE-STRUCTURE) · [Bahasa Indonesia](it-FILE-STRUCTURE) · Italiano · [日本語](it-FILE-STRUCTURE) · [한국어](it-FILE-STRUCTURE) · [Nederlands](it-FILE-STRUCTURE) · [Polski](it-FILE-STRUCTURE) · [Português](it-FILE-STRUCTURE) · [Русский](it-FILE-STRUCTURE) · [Svenska](it-FILE-STRUCTURE) · [ไทย](it-FILE-STRUCTURE) · [Türkçe](it-FILE-STRUCTURE) · [Українська](it-FILE-STRUCTURE) · [Tiếng Việt](it-FILE-STRUCTURE) · [中文](it-FILE-STRUCTURE)

---

# Struttura dei file

Dove si trova tutto nel repository.

```
COPG-VD/
├── zygisk/                     # sorgente nativo (compilato in libspoof.so, per ABI)
│   ├── spoof_module.cpp        # il modulo Zygisk: scope, motori, config
│   ├── prop_virtualizer.cpp    # remap clean-room delle proprietà per processo (prop hook)
│   ├── prop_virtualizer.hpp
│   ├── atexit.cpp              # vendored (AOSP)
│   ├── jsmn.h                  # parser JSON vendored (MIT)
│   └── CMakeLists.txt
│
├── module/                     # il modulo flashabile
│   ├── module.prop             # id, name, version, versionCode, updateJson
│   ├── customize.sh            # setup al momento dell'installazione
│   ├── service.sh              # boot: applica i gruppi resetprop device-wide
│   ├── uninstall.sh            # rimuove il modulo e il suo stato transitorio
│   ├── fingerprint-update.sh   # fetcher del profilo + Analyze
│   ├── sepolicy.rule           # permette al processo iniettato di leggere la config
│   ├── update.json             # manifest dell'updater in-app
│   ├── COPG-VD.json.example     # una config di esempio documentata
│   ├── zygisk/<abi>.so         # libreria compilata (aggiunta dalla CI al momento del packaging)
│   ├── META-INF/               # stub dell'installer
│   ├── system/                 # file montati nel system
│   └── webroot/                # la WebUI
│       ├── index.html  scripts.js  i18n.js  styles.css  fonts.css  config.json
│       ├── marked.min.js  icon.png
│       └── lang/               # en.js + en.json + 20 traduzioni <code>.json
│
├── .github/
│   ├── workflows/
│   │   ├── COPG-VD.yml          # build + release (workflow_dispatch)
│   │   ├── update-json.yml      # aggiornamento giornaliero del profilo
│   │   └── wiki-sync.yml        # specchia docs/ nella wiki di GitHub
│   └── scripts/
│       ├── version.sh           # sorgente unica della versione (module.prop)
│       ├── gen_wiki.sh          # genera la wiki da docs/
│       └── update_copg_json.py  # l'helper per l'aggiornamento giornaliero
│
├── tools/                      # documentation and i18n maintenance scripts
│   ├── fix-switchers.py        # set the language switcher on every doc
│   ├── fix-links.py            # normalize cross-doc links per location
│   ├── readme-docs.py          # refresh the README documentation section
│   └── sync-docs-example.py    # keep the docs example on the shipped profile
│
├── docs/                       # documentazione (questa cartella)
│   ├── USER-GUIDE.md  CONFIGURATION.md  ARCHITECTURE.md  FILE-STRUCTURE.md
│   └── <code>/                 # gli stessi documenti in ciascuna delle 20 lingue
│
├── README.md + README.<code>.md   # 21 lingue
├── CHANGELOG.md
├── CONTRIBUTING.md  CODE_OF_CONDUCT.md  SECURITY.md
├── LICENSE                     # AGPL-3.0-or-later
└── screenshots/                # immagini usate dal README
```

## La config di runtime (non nel repo)

`/data/adb/COPG-VD/` sul dispositivo è la directory propria del modulo: `COPG-VD.json` contiene il
profilo e le impostazioni (vedi [CONFIGURATION.md](it-CONFIGURATION)), insieme a `update.log`,
`update.state` e `update.status`. La configurazione non viene mai committata, `module/COPG-VD.json.example`
è il template.

<!-- doc-footer -->

---

> _Questa documentazione è stata generata con Claude (Anthropic) ed è gestita da VD171. Correzioni e miglioramenti sono benvenuti, vedi [CONTRIBUTING.md](it-CONTRIBUTING)._
