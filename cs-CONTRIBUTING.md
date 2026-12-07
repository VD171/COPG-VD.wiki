**Languages:** [English](CONTRIBUTING) | [العربية](ar-CONTRIBUTING) | Čeština | [Deutsch](de-CONTRIBUTING) | [Español](es-CONTRIBUTING) | [فارسی](fa-CONTRIBUTING) | [Français](fr-CONTRIBUTING) | [हिन्दी](hi-CONTRIBUTING) | [Bahasa Indonesia](id-CONTRIBUTING) | [Italiano](it-CONTRIBUTING) | [日本語](ja-CONTRIBUTING) | [한국어](ko-CONTRIBUTING) | [Nederlands](nl-CONTRIBUTING) | [Polski](pl-CONTRIBUTING) | [Português](pt-CONTRIBUTING) | [Русский](ru-CONTRIBUTING) | [Svenska](sv-CONTRIBUTING) | [ไทย](th-CONTRIBUTING) | [Türkçe](tr-CONTRIBUTING) | [Українська](uk-CONTRIBUTING) | [Tiếng Việt](vi-CONTRIBUTING) | [中文](zh-CONTRIBUTING)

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

> **Languages:** [English](cs-CONTRIBUTING) · [العربية](cs-CONTRIBUTING) · Čeština · [Deutsch](cs-CONTRIBUTING) · [Español](cs-CONTRIBUTING) · [فارسی](cs-CONTRIBUTING) · [Français](cs-CONTRIBUTING) · [हिन्दी](cs-CONTRIBUTING) · [Bahasa Indonesia](cs-CONTRIBUTING) · [Italiano](cs-CONTRIBUTING) · [日本語](cs-CONTRIBUTING) · [한국어](cs-CONTRIBUTING) · [Nederlands](cs-CONTRIBUTING) · [Polski](cs-CONTRIBUTING) · [Português](cs-CONTRIBUTING) · [Русский](cs-CONTRIBUTING) · [Svenska](cs-CONTRIBUTING) · [ไทย](cs-CONTRIBUTING) · [Türkçe](cs-CONTRIBUTING) · [Українська](cs-CONTRIBUTING) · [Tiếng Việt](cs-CONTRIBUTING) · [中文](cs-CONTRIBUTING)

---

# Přispívání do COPG-VD

Díky za pomoc! COPG-VD má být snadný k přispívání. Tato příručka vám řekne, kde co leží,
a těch pár konvencí, které dodržujeme.

## Projekt v kostce

COPG-VD je **Zygisk spoofer zařízení**: malá nativní knihovna, která je injektována do
procesů aplikací, aby přepsala otisk zařízení a build, plus vanilla-JS WebUI pro jeho
ovládání. Je to fork COPG (od AlirezaParsi), udržovaný VD171 pod licencí GNU AGPL-3.0-or-later. Viz
[ARCHITECTURE.md](cs-ARCHITECTURE) a [FILE-STRUCTURE.md](cs-FILE-STRUCTURE).

Ve výchozím stavu omezuje spoof na stack Google Play přes Zygisk, takže je to lehčí,
robustnější alternativa k PlayIntegrityFix.

## AI přispěvatelé vítáni

AI asistenti a agenti jsou zde prvotřídní přispěvatelé, ne dodatečný nápad.

- Projekt je postaven tak, aby byl čitelný: konfigurace je jediný JSON soubor
  (`/data/adb/COPG-VD/COPG-VD.json`, dokumentovaný v [CONFIGURATION.md](cs-CONFIGURATION)),
  enginy jsou malé a soběstačné a rozvržení je v [FILE-STRUCTURE.md](cs-FILE-STRUCTURE).
- Patche s pomocí AI jsou posuzovány a přijímány za stejných podmínek jako jakékoli jiné -
  podle správnosti, srozumitelnosti a konvencí níže, ne podle toho, kdo (nebo co) je napsal.
- Stejná laťka pro všechny: skutečná funkce se nikdy neoslabuje, spoof zůstává koherentní a
  nic tajného nebo specifického pro zařízení nepřistane v repozitáři (viz [.gitignore](https://github.com/VD171/COPG-VD/blob/main/.gitignore)).

## Nastavení pro vývoj

- Pro testování potřebujete rootnuté zařízení nebo emulátor se Zygiskem (KernelSU, APatch
  nebo Magisk).
- Sestavte nativní knihovnu per ABI pomocí NDK (r29) a CMake: přesný příkaz viz krok
  `Build zygisk libraries` v [`.github/workflows/COPG-VD.yml`](https://github.com/VD171/COPG-VD/blob/main/.github/workflows/COPG-VD.yml).
  CI sestaví všechny tři ABI za vás.
- Sestavte flashovatelný zip: zkopírujte sestavené `libspoof.so` do `module/zygisk/<abi>.so`,
  pak `cd module && zip -r9 ../COPG-VD-dev.zip .` a nahrajte jej.
- WebUI je `module/webroot/` (otevřete jej z root manageru). Logika spoofingu je
  `zygisk/spoof_module.cpp`, stahovač profilu je `module/fingerprint-update.sh`.

## Konvence

- **Každý zdrojový soubor modulu** (`.cpp`, `.sh`, `.js`, `.css`, `.html`) začíná hlavičkou
  s bannerem projektu (zkopírujte ji z libovolného existujícího souboru). Nástroje pod
  `.github/` používají místo toho krátký komentář.
- **Kód a komentáře anglicky.** Udržujte komentáře minimální a jen tam, kde je potřeba.
- **Žádný em-dash ani en-dash**, vždy používejte prostou pomlčku `-`.
- WebUI je **vanilla JS** (jeden `scripts.js`), žádné frameworky.
- **Nikdy neoslabujte** skutečnou funkci: udržujte spoof koherentní a nenechte hooky shodit
  aplikaci, ke které jsou připojeny (mají záměrně kontrolu na null).

## Internacionalizace (i18n)

- Řetězce UI leží v `module/webroot/lang/`. Angličtina je kanonický fallback
  (`en.js` + `en.json`), ostatních 20 jazyků je `<code>.json`.
- Pro přidání nebo změnu řetězce: upravte `en.js` **a** `en.json`, pak aktualizujte každý
  `<code>.json`. Dotknout se viditelného popisku znamená aktualizovat **všechny** jazykové
  soubory a **všechny** `README.<code>.md`.
- Překlady jsou prostý JSON: skvělý první příspěvek.

## Commity a PR

- Udržujte PR zaměřené. Popište co a proč.
- Podepište své commity (DCO): `git commit -s` (přidá `Signed-off-by:`).
- CI musí zůstat zelené. Buďte laskaví v recenzích: viz [CODE_OF_CONDUCT.md](cs-CODE_OF_CONDUCT).

## Dobré první úkoly

Hledejte štítky `good first issue` a `help wanted`. Překlady, dokumentace a nové profily
Pixelů jsou skvělé výchozí body.

<!-- doc-footer -->

---

> _Tato dokumentace byla vytvořena pomocí Claude (Anthropic) a spravuje ji VD171. Opravy a vylepšení jsou vítány, viz [CONTRIBUTING.md](cs-CONTRIBUTING)._
