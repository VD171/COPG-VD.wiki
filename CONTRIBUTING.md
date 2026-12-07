**Languages:** English | [العربية](ar-CONTRIBUTING) | [Čeština](cs-CONTRIBUTING) | [Deutsch](de-CONTRIBUTING) | [Español](es-CONTRIBUTING) | [فارسی](fa-CONTRIBUTING) | [Français](fr-CONTRIBUTING) | [हिन्दी](hi-CONTRIBUTING) | [Bahasa Indonesia](id-CONTRIBUTING) | [Italiano](it-CONTRIBUTING) | [日本語](ja-CONTRIBUTING) | [한국어](ko-CONTRIBUTING) | [Nederlands](nl-CONTRIBUTING) | [Polski](pl-CONTRIBUTING) | [Português](pt-CONTRIBUTING) | [Русский](ru-CONTRIBUTING) | [Svenska](sv-CONTRIBUTING) | [ไทย](th-CONTRIBUTING) | [Türkçe](tr-CONTRIBUTING) | [Українська](uk-CONTRIBUTING) | [Tiếng Việt](vi-CONTRIBUTING) | [中文](zh-CONTRIBUTING)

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

> **Languages:** English · [العربية](CONTRIBUTING) · [Čeština](CONTRIBUTING) · [Deutsch](CONTRIBUTING) · [Español](CONTRIBUTING) · [فارسی](CONTRIBUTING) · [Français](CONTRIBUTING) · [हिन्दी](CONTRIBUTING) · [Bahasa Indonesia](CONTRIBUTING) · [Italiano](CONTRIBUTING) · [日本語](CONTRIBUTING) · [한국어](CONTRIBUTING) · [Nederlands](CONTRIBUTING) · [Polski](CONTRIBUTING) · [Português](CONTRIBUTING) · [Русский](CONTRIBUTING) · [Svenska](CONTRIBUTING) · [ไทย](CONTRIBUTING) · [Türkçe](CONTRIBUTING) · [Українська](CONTRIBUTING) · [Tiếng Việt](CONTRIBUTING) · [中文](CONTRIBUTING)

---

# Contributing to COPG-VD

Thanks for helping! COPG-VD is meant to be easy to contribute to. This guide tells you
where things live and the few conventions we follow.

## Project at a glance

COPG-VD is a **Zygisk device spoofer**: a small native library that is injected into app
processes to rewrite the device fingerprint and build, plus a vanilla-JS WebUI to drive
it. It is a fork of COPG (by AlirezaParsi), maintained by VD171 under the GNU AGPL-3.0-or-later
license. See [ARCHITECTURE.md](ARCHITECTURE) and [FILE-STRUCTURE.md](FILE-STRUCTURE).

By default it scopes the spoof to the Google Play stack through Zygisk, so it is a
lighter, more robust alternative to PlayIntegrityFix.

## AI contributors welcome

AI assistants and agents are first-class contributors here, not an afterthought.

- The project is built to be readable: the configuration is a single JSON file
  (`/data/adb/COPG-VD.json`, documented in [CONFIGURATION.md](CONFIGURATION)),
  the engines are small and self-contained, and the layout is in [FILE-STRUCTURE.md](FILE-STRUCTURE).
- AI-assisted patches are reviewed and accepted on the same terms as any other, by
  correctness, clarity and the conventions below, not by who (or what) wrote them.
- Same bar for everyone: a real feature is never weakened, the spoof stays coherent, and
  nothing secret or device-specific lands in the repo (see the [.gitignore](https://github.com/VD171/COPG-VD/blob/main/.gitignore)).

## Dev setup

- You need a rooted device or emulator with Zygisk (KernelSU, APatch or Magisk) to test.
- Build the native library per ABI with the NDK (r29) and CMake, see the `Build zygisk
  libraries` step in [`.github/workflows/COPG-VD.yml`](https://github.com/VD171/COPG-VD/blob/main/.github/workflows/COPG-VD.yml) for
  the exact command. CI builds all three ABIs for you.
- Build a flashable zip: copy the built `libspoof.so` into `module/zygisk/<abi>.so`, then
  `cd module && zip -r9 ../COPG-VD-dev.zip .` and flash it.
- The WebUI is `module/webroot/` (open it from the root manager). The spoofing logic is
  `zygisk/spoof_module.cpp`, the profile fetcher is `module/fingerprint-update.sh`.

## Conventions

- **Every module source file** (`.cpp`, `.sh`, `.js`, `.css`, `.html`) starts with the
  project banner header (copy it from any existing file). Tooling under `.github/` uses a
  short comment instead.
- **Code and comments in English.** Keep comments minimal and only where needed.
- **No em-dash or en-dash**, always use a plain hyphen `-`.
- The WebUI is **vanilla JS** (one `scripts.js`), no frameworks.
- **Never weaken** a real feature: keep the spoof coherent, and do not make the hooks
  crash an app they are attached to (they are null-checked on purpose).

## Internationalization (i18n)

- UI strings live in `module/webroot/lang/`. English is the canonical fallback
  (`en.js` + `en.json`), the other 20 languages are `<code>.json`.
- To add or change a string: edit `en.js` **and** `en.json`, then update every
  `<code>.json`. Touching a visible label means updating **all** language files and
  **all** `README.<code>.md`.
- Translations are plain JSON, a great first contribution.

## Commits & PRs

- Keep PRs focused. Describe what and why.
- Sign off your commits (DCO): `git commit -s` (adds `Signed-off-by:`).
- CI must stay green. Be kind in reviews, see [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT).

## Good first issues

Look for the `good first issue` and `help wanted` labels. Translations, docs, and new
Pixel profiles are all great starting points.

<!-- doc-footer -->

---

> _This documentation was generated with Claude (Anthropic) and is maintained by VD171. Corrections and improvements are welcome, see [CONTRIBUTING.md](CONTRIBUTING)._
