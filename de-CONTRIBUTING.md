**Languages:** [English](CONTRIBUTING) | [العربية](ar-CONTRIBUTING) | [Čeština](cs-CONTRIBUTING) | Deutsch | [Español](es-CONTRIBUTING) | [فارسی](fa-CONTRIBUTING) | [Français](fr-CONTRIBUTING) | [हिन्दी](hi-CONTRIBUTING) | [Bahasa Indonesia](id-CONTRIBUTING) | [Italiano](it-CONTRIBUTING) | [日本語](ja-CONTRIBUTING) | [한국어](ko-CONTRIBUTING) | [Nederlands](nl-CONTRIBUTING) | [Polski](pl-CONTRIBUTING) | [Português](pt-CONTRIBUTING) | [Русский](ru-CONTRIBUTING) | [Svenska](sv-CONTRIBUTING) | [ไทย](th-CONTRIBUTING) | [Türkçe](tr-CONTRIBUTING) | [Українська](uk-CONTRIBUTING) | [Tiếng Việt](vi-CONTRIBUTING) | [中文](zh-CONTRIBUTING)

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

> **Languages:** [English](de-CONTRIBUTING) · [العربية](de-CONTRIBUTING) · [Čeština](de-CONTRIBUTING) · Deutsch · [Español](de-CONTRIBUTING) · [فارسی](de-CONTRIBUTING) · [Français](de-CONTRIBUTING) · [हिन्दी](de-CONTRIBUTING) · [Bahasa Indonesia](de-CONTRIBUTING) · [Italiano](de-CONTRIBUTING) · [日本語](de-CONTRIBUTING) · [한국어](de-CONTRIBUTING) · [Nederlands](de-CONTRIBUTING) · [Polski](de-CONTRIBUTING) · [Português](de-CONTRIBUTING) · [Русский](de-CONTRIBUTING) · [Svenska](de-CONTRIBUTING) · [ไทย](de-CONTRIBUTING) · [Türkçe](de-CONTRIBUTING) · [Українська](de-CONTRIBUTING) · [Tiếng Việt](de-CONTRIBUTING) · [中文](de-CONTRIBUTING)

---

# Beitragen zu COPG-VD

Danke für Ihre Hilfe! COPG-VD soll leicht beizutragen sein. Diese Anleitung sagt Ihnen,
wo die Dinge liegen, und die wenigen Konventionen, denen wir folgen.

## Das Projekt auf einen Blick

COPG-VD ist ein **Zygisk-Device-Spoofer**: eine kleine native Bibliothek, die in App-Prozesse
injiziert wird, um den Geräte-Fingerprint und den Build umzuschreiben, plus eine Vanilla-JS-WebUI zu dessen
Steuerung. Es ist ein Fork von COPG (von AlirezaParsi), gepflegt von VD171 unter der GNU AGPL-3.0-or-later-
Lizenz. Siehe [ARCHITECTURE.md](de-ARCHITECTURE) und [FILE-STRUCTURE.md](de-FILE-STRUCTURE).

Standardmäßig begrenzt es den Spoof über Zygisk auf den Google-Play-Stack, sodass es eine
leichtere, robustere Alternative zu PlayIntegrityFix ist.

## KI-Beitragende willkommen

KI-Assistenten und -Agenten sind hier erstklassige Beitragende, kein nachträglicher Gedanke.

- Das Projekt ist darauf ausgelegt, lesbar zu sein: die Konfiguration ist eine einzige JSON-Datei
  (`/data/adb/COPG-VD/COPG-VD.json`, dokumentiert in [CONFIGURATION.md](de-CONFIGURATION)),
  die Engines sind klein und eigenständig, und das Layout steht in [FILE-STRUCTURE.md](de-FILE-STRUCTURE).
- KI-gestützte Patches werden zu denselben Bedingungen geprüft und akzeptiert wie alle anderen: nach
  Korrektheit, Klarheit und den Konventionen unten, nicht danach, wer (oder was) sie geschrieben hat.
- Dieselbe Messlatte für alle: eine echte Funktion wird nie geschwächt, der Spoof bleibt kohärent, und
  nichts Geheimes oder Gerätespezifisches landet im Repo (siehe die [.gitignore](https://github.com/VD171/COPG-VD/blob/main/.gitignore)).

## Dev-Setup

- Sie brauchen ein gerootetes Gerät oder einen Emulator mit Zygisk (KernelSU, APatch oder Magisk) zum Testen.
- Bauen Sie die native Bibliothek pro ABI mit dem NDK (r29) und CMake: siehe den Schritt `Build zygisk
  libraries` in [`.github/workflows/COPG-VD.yml`](https://github.com/VD171/COPG-VD/blob/main/.github/workflows/COPG-VD.yml) für
  den genauen Befehl. CI baut alle drei ABIs für Sie.
- Bauen Sie ein flashbares Zip: kopieren Sie die gebaute `libspoof.so` in `module/zygisk/<abi>.so`, dann
  `cd module && zip -r9 ../COPG-VD-dev.zip .` und flashen Sie es.
- Die WebUI ist `module/webroot/` (öffnen Sie sie aus dem Root-Manager). Die Spoofing-Logik ist
  `zygisk/spoof_module.cpp`, der Profilabrufer ist `module/fingerprint-update.sh`.

## Konventionen

- **Jede Modul-Quelldatei** (`.cpp`, `.sh`, `.js`, `.css`, `.html`) beginnt mit dem
  Projekt-Banner-Header (kopieren Sie ihn aus einer beliebigen bestehenden Datei). Tooling unter `.github/` verwendet
  stattdessen einen kurzen Kommentar.
- **Code und Kommentare in Englisch.** Halten Sie Kommentare minimal und nur dort, wo nötig.
- **Kein Em-Dash oder En-Dash**, verwenden Sie immer einen einfachen Bindestrich `-`.
- Die WebUI ist **Vanilla JS** (eine `scripts.js`), keine Frameworks.
- **Schwächen Sie nie** eine echte Funktion: halten Sie den Spoof kohärent, und bringen Sie die Hooks
  nicht dazu, eine App zum Absturz zu bringen, an die sie angehängt sind (sie sind absichtlich null-geprüft).

## Internationalisierung (i18n)

- UI-Strings liegen in `module/webroot/lang/`. Englisch ist der kanonische Fallback
  (`en.js` + `en.json`), die anderen 20 Sprachen sind `<code>.json`.
- Um einen String hinzuzufügen oder zu ändern: bearbeiten Sie `en.js` **und** `en.json`, dann aktualisieren Sie jede
  `<code>.json`. Ein sichtbares Label anzufassen bedeutet, **alle** Sprachdateien und
  **alle** `README.<code>.md` zu aktualisieren.
- Übersetzungen sind reines JSON: ein großartiger erster Beitrag.

## Commits & PRs

- Halten Sie PRs fokussiert. Beschreiben Sie das Was und Warum.
- Signieren Sie Ihre Commits (DCO): `git commit -s` (fügt `Signed-off-by:` hinzu).
- CI muss grün bleiben. Seien Sie freundlich in Reviews: siehe [CODE_OF_CONDUCT.md](de-CODE_OF_CONDUCT).

## Gute erste Issues

Halten Sie Ausschau nach den Labels `good first issue` und `help wanted`. Übersetzungen, Dokumentation und neue
Pixel-Profile sind allesamt großartige Ausgangspunkte.

<!-- doc-footer -->

---

> _Diese Dokumentation wurde mit Claude (Anthropic) erstellt und wird von VD171 gepflegt. Korrekturen und Verbesserungen sind willkommen, siehe [CONTRIBUTING.md](de-CONTRIBUTING)._
