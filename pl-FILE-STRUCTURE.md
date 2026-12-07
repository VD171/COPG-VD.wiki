**Languages:** [English](FILE-STRUCTURE) | [العربية](ar-FILE-STRUCTURE) | [Čeština](cs-FILE-STRUCTURE) | [Deutsch](de-FILE-STRUCTURE) | [Español](es-FILE-STRUCTURE) | [فارسی](fa-FILE-STRUCTURE) | [Français](fr-FILE-STRUCTURE) | [हिन्दी](hi-FILE-STRUCTURE) | [Bahasa Indonesia](id-FILE-STRUCTURE) | [Italiano](it-FILE-STRUCTURE) | [日本語](ja-FILE-STRUCTURE) | [한국어](ko-FILE-STRUCTURE) | [Nederlands](nl-FILE-STRUCTURE) | Polski | [Português](pt-FILE-STRUCTURE) | [Русский](ru-FILE-STRUCTURE) | [Svenska](sv-FILE-STRUCTURE) | [ไทย](th-FILE-STRUCTURE) | [Türkçe](tr-FILE-STRUCTURE) | [Українська](uk-FILE-STRUCTURE) | [Tiếng Việt](vi-FILE-STRUCTURE) | [中文](zh-FILE-STRUCTURE)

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

> **Languages:** [English](pl-FILE-STRUCTURE) · [العربية](pl-FILE-STRUCTURE) · [Čeština](pl-FILE-STRUCTURE) · [Deutsch](pl-FILE-STRUCTURE) · [Español](pl-FILE-STRUCTURE) · [فارسی](pl-FILE-STRUCTURE) · [Français](pl-FILE-STRUCTURE) · [हिन्दी](pl-FILE-STRUCTURE) · [Bahasa Indonesia](pl-FILE-STRUCTURE) · [Italiano](pl-FILE-STRUCTURE) · [日本語](pl-FILE-STRUCTURE) · [한국어](pl-FILE-STRUCTURE) · [Nederlands](pl-FILE-STRUCTURE) · Polski · [Português](pl-FILE-STRUCTURE) · [Русский](pl-FILE-STRUCTURE) · [Svenska](pl-FILE-STRUCTURE) · [ไทย](pl-FILE-STRUCTURE) · [Türkçe](pl-FILE-STRUCTURE) · [Українська](pl-FILE-STRUCTURE) · [Tiếng Việt](pl-FILE-STRUCTURE) · [中文](pl-FILE-STRUCTURE)

---

# Struktura plików

Gdzie wszystko znajduje się w repozytorium.

```
COPG-VD/
├── zygisk/                     # natywne źródło (budowane do libspoof.so, per ABI)
│   ├── spoof_module.cpp        # moduł Zygisk: zakres, silniki, konfiguracja
│   ├── prop_virtualizer.cpp    # clean-room remapowanie właściwości per proces (hak prop)
│   ├── prop_virtualizer.hpp
│   ├── atexit.cpp              # vendored (AOSP)
│   ├── jsmn.h                  # vendored parser JSON (MIT)
│   └── CMakeLists.txt
│
├── module/                     # moduł do flashowania
│   ├── module.prop             # id, name, version, versionCode, updateJson
│   ├── customize.sh            # konfiguracja w czasie instalacji
│   ├── service.sh              # rozruch: stosuje grupy resetprop obejmujące całe urządzenie
│   ├── uninstall.sh            # usuwa moduł i jego stan przejściowy
│   ├── fingerprint-update.sh   # pobieranie profilu + Analyze
│   ├── sepolicy.rule           # pozwala wstrzykniętemu procesowi odczytać konfigurację
│   ├── update.json             # manifest aktualizatora w aplikacji
│   ├── COPG-VD.json.example     # udokumentowana przykładowa konfiguracja
│   ├── zygisk/<abi>.so         # zbudowana biblioteka (dodawana przez CI przy pakowaniu)
│   ├── META-INF/               # stub instalatora
│   ├── system/                 # pliki montowane do systemu
│   └── webroot/                # WebUI
│       ├── index.html  scripts.js  i18n.js  styles.css  fonts.css  config.json
│       ├── marked.min.js  icon.png
│       └── lang/               # en.js + en.json + 20 tłumaczeń <code>.json
│
├── .github/
│   ├── workflows/
│   │   ├── COPG-VD.yml          # build + release (workflow_dispatch)
│   │   ├── update-json.yml      # codzienne odświeżanie profilu
│   │   └── wiki-sync.yml        # lustrzanie docs/ do wiki GitHub
│   └── scripts/
│       ├── version.sh           # jedyne źródło wersji (module.prop)
│       ├── gen_wiki.sh          # renderowanie wiki z docs/
│       └── update_copg_json.py  # pomocnik codziennego odświeżania
│
├── tools/                      # documentation and i18n maintenance scripts
│   ├── fix-switchers.py        # set the language switcher on every doc
│   ├── fix-links.py            # normalize cross-doc links per location
│   ├── readme-docs.py          # refresh the README documentation section
│   └── sync-docs-example.py    # keep the docs example on the shipped profile
│
├── docs/                       # dokumentacja (ten folder)
│   ├── USER-GUIDE.md  CONFIGURATION.md  ARCHITECTURE.md  FILE-STRUCTURE.md
│   └── <code>/                 # te same dokumenty w każdym z 20 języków
│
├── README.md + README.<code>.md   # 21 języków
├── CHANGELOG.md
├── CONTRIBUTING.md  CODE_OF_CONDUCT.md  SECURITY.md
├── LICENSE                     # AGPL-3.0-or-later
└── screenshots/                # obrazy używane przez README
```

## Konfiguracja runtime (nie w repozytorium)

`/data/adb/COPG-VD/` na urządzeniu to własny katalog modułu: `COPG-VD.json` przechowuje profil
i ustawienia (zobacz [CONFIGURATION.md](pl-CONFIGURATION)), obok `update.log`, `update.state` i
`update.status`. Konfiguracja nigdy nie jest commitowana, `module/COPG-VD.json.example` to szablon.

<!-- doc-footer -->

---

> _Ta dokumentacja została wygenerowana za pomocą Claude (Anthropic) i jest utrzymywana przez VD171. Poprawki i ulepszenia są mile widziane, zobacz [CONTRIBUTING.md](pl-CONTRIBUTING)._
