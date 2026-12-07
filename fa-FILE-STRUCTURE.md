**Languages:** [English](FILE-STRUCTURE) | [العربية](ar-FILE-STRUCTURE) | [Čeština](cs-FILE-STRUCTURE) | [Deutsch](de-FILE-STRUCTURE) | [Español](es-FILE-STRUCTURE) | فارسی | [Français](fr-FILE-STRUCTURE) | [हिन्दी](hi-FILE-STRUCTURE) | [Bahasa Indonesia](id-FILE-STRUCTURE) | [Italiano](it-FILE-STRUCTURE) | [日本語](ja-FILE-STRUCTURE) | [한국어](ko-FILE-STRUCTURE) | [Nederlands](nl-FILE-STRUCTURE) | [Polski](pl-FILE-STRUCTURE) | [Português](pt-FILE-STRUCTURE) | [Русский](ru-FILE-STRUCTURE) | [Svenska](sv-FILE-STRUCTURE) | [ไทย](th-FILE-STRUCTURE) | [Türkçe](tr-FILE-STRUCTURE) | [Українська](uk-FILE-STRUCTURE) | [Tiếng Việt](vi-FILE-STRUCTURE) | [中文](zh-FILE-STRUCTURE)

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

> **Languages:** [English](fa-FILE-STRUCTURE) · [العربية](fa-FILE-STRUCTURE) · [Čeština](fa-FILE-STRUCTURE) · [Deutsch](fa-FILE-STRUCTURE) · [Español](fa-FILE-STRUCTURE) · فارسی · [Français](fa-FILE-STRUCTURE) · [हिन्दी](fa-FILE-STRUCTURE) · [Bahasa Indonesia](fa-FILE-STRUCTURE) · [Italiano](fa-FILE-STRUCTURE) · [日本語](fa-FILE-STRUCTURE) · [한국어](fa-FILE-STRUCTURE) · [Nederlands](fa-FILE-STRUCTURE) · [Polski](fa-FILE-STRUCTURE) · [Português](fa-FILE-STRUCTURE) · [Русский](fa-FILE-STRUCTURE) · [Svenska](fa-FILE-STRUCTURE) · [ไทย](fa-FILE-STRUCTURE) · [Türkçe](fa-FILE-STRUCTURE) · [Українська](fa-FILE-STRUCTURE) · [Tiếng Việt](fa-FILE-STRUCTURE) · [中文](fa-FILE-STRUCTURE)

---

# ساختار فایل

جای همه چیز در مخزن.

```
COPG-VD/
├── zygisk/                     # native source (built into libspoof.so, per ABI)
│   ├── spoof_module.cpp        # the Zygisk module: scope, engines, config
│   ├── prop_virtualizer.cpp    # clean-room per-process property remap (prop hook)
│   ├── prop_virtualizer.hpp
│   ├── atexit.cpp              # vendored (AOSP)
│   ├── jsmn.h                  # vendored JSON parser (MIT)
│   └── CMakeLists.txt
│
├── module/                     # the flashable module
│   ├── module.prop             # id, name, version, versionCode, updateJson
│   ├── customize.sh            # install-time setup
│   ├── service.sh              # boot: applies the device-wide resetprop groups
│   ├── uninstall.sh            # removes the module and its transient state
│   ├── fingerprint-update.sh   # profile fetcher + Analyze
│   ├── sepolicy.rule           # lets the injected process read the config
│   ├── update.json             # in-app updater manifest
│   ├── COPG-VD.json.example     # a documented example config
│   ├── zygisk/<abi>.so         # built library (added by CI at package time)
│   ├── META-INF/               # installer stub
│   ├── system/                 # files mounted into the system
│   └── webroot/                # the WebUI
│       ├── index.html  scripts.js  i18n.js  styles.css  fonts.css  config.json
│       ├── marked.min.js  icon.png
│       └── lang/               # en.js + en.json + 20 <code>.json translations
│
├── .github/
│   ├── workflows/
│   │   ├── COPG-VD.yml          # build + release (workflow_dispatch)
│   │   ├── update-json.yml      # daily profile refresh
│   │   └── wiki-sync.yml        # mirror docs/ into the GitHub wiki
│   └── scripts/
│       ├── version.sh           # single source of the version (module.prop)
│       ├── gen_wiki.sh          # render the wiki from docs/
│       └── update_copg_json.py  # the daily refresh helper
│
├── tools/                      # documentation and i18n maintenance scripts
│   ├── fix-switchers.py        # set the language switcher on every doc
│   ├── fix-links.py            # normalize cross-doc links per location
│   ├── readme-docs.py          # refresh the README documentation section
│   └── sync-docs-example.py    # keep the docs example on the shipped profile
│
├── docs/                       # documentation (this folder)
│   ├── USER-GUIDE.md  CONFIGURATION.md  ARCHITECTURE.md  FILE-STRUCTURE.md
│   └── <code>/                 # the same docs in each of the 20 languages
│
├── README.md + README.<code>.md   # 21 languages
├── CHANGELOG.md
├── CONTRIBUTING.md  CODE_OF_CONDUCT.md  SECURITY.md
├── LICENSE                     # AGPL-3.0-or-later
└── screenshots/                # images used by the README
```

## config زمان-اجرا (در مخزن نیست)

`/data/adb/COPG-VD/` روی دستگاه دایرکتوری خودِ ماژول است: `COPG-VD.json` پروفایل و تنظیمات را
نگه می‌دارد (ببینید [CONFIGURATION.md](fa-CONFIGURATION))، در کنار `update.log`، `update.state`
و `update.status`. این config هرگز commit نمی‌شود؛ `module/COPG-VD.json.example` الگوی آن است.

<!-- doc-footer -->

---

> _این مستندات با Claude (Anthropic) تولید شده و توسط VD171 نگهداری می‌شود. اصلاحات و بهبودها خوش‌آمد است؛ به [CONTRIBUTING.md](fa-CONTRIBUTING) مراجعه کنید._
