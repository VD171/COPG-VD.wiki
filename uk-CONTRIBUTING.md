**Languages:** [English](CONTRIBUTING) | [العربية](ar-CONTRIBUTING) | [Čeština](cs-CONTRIBUTING) | [Deutsch](de-CONTRIBUTING) | [Español](es-CONTRIBUTING) | [فارسی](fa-CONTRIBUTING) | [Français](fr-CONTRIBUTING) | [हिन्दी](hi-CONTRIBUTING) | [Bahasa Indonesia](id-CONTRIBUTING) | [Italiano](it-CONTRIBUTING) | [日本語](ja-CONTRIBUTING) | [한국어](ko-CONTRIBUTING) | [Nederlands](nl-CONTRIBUTING) | [Polski](pl-CONTRIBUTING) | [Português](pt-CONTRIBUTING) | [Русский](ru-CONTRIBUTING) | [Svenska](sv-CONTRIBUTING) | [ไทย](th-CONTRIBUTING) | [Türkçe](tr-CONTRIBUTING) | Українська | [Tiếng Việt](vi-CONTRIBUTING) | [中文](zh-CONTRIBUTING)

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

> **Languages:** [English](uk-CONTRIBUTING) · [العربية](uk-CONTRIBUTING) · [Čeština](uk-CONTRIBUTING) · [Deutsch](uk-CONTRIBUTING) · [Español](uk-CONTRIBUTING) · [فارسی](uk-CONTRIBUTING) · [Français](uk-CONTRIBUTING) · [हिन्दी](uk-CONTRIBUTING) · [Bahasa Indonesia](uk-CONTRIBUTING) · [Italiano](uk-CONTRIBUTING) · [日本語](uk-CONTRIBUTING) · [한국어](uk-CONTRIBUTING) · [Nederlands](uk-CONTRIBUTING) · [Polski](uk-CONTRIBUTING) · [Português](uk-CONTRIBUTING) · [Русский](uk-CONTRIBUTING) · [Svenska](uk-CONTRIBUTING) · [ไทย](uk-CONTRIBUTING) · [Türkçe](uk-CONTRIBUTING) · Українська · [Tiếng Việt](uk-CONTRIBUTING) · [中文](uk-CONTRIBUTING)

---

# Внесок у COPG-VD

Дякуємо за допомогу! COPG-VD задуманий так, щоб у нього було легко робити внесок.
Цей посібник показує, де що лежить, і ті кілька домовленостей, яких ми дотримуємося.

## Проєкт коротко

COPG-VD це **підмінник пристрою на Zygisk**: невелика нативна бібліотека, яка
впроваджується в процеси застосунків, щоб переписати відбиток пристрою та build,
плюс WebUI на чистому JS для керування ним. Це форк COPG (від AlirezaParsi), який
супроводжує VD171 за ліцензією GNU AGPL-3.0-or-later. Див. [ARCHITECTURE.md](uk-ARCHITECTURE)
та [FILE-STRUCTURE.md](uk-FILE-STRUCTURE).

Типово він обмежує підміну стеком Google Play через Zygisk, тож це легша та
надійніша альтернатива PlayIntegrityFix.

## Контриб'ютори-ШІ вітаються

Асистенти та агенти на основі ШІ тут повноправні контриб'ютори, а не щось другорядне.

- Проєкт зроблено читабельним: конфігурація це єдиний файл JSON
  (`/data/adb/COPG-VD.json`, задокументований у [CONFIGURATION.md](uk-CONFIGURATION)),
  рушії малі й самодостатні, а розкладку описано в [FILE-STRUCTURE.md](uk-FILE-STRUCTURE).
- Патчі, створені за допомогою ШІ, переглядаються та приймаються на тих самих умовах,
  що й будь-які інші, за коректністю, ясністю та домовленостями нижче, а не за тим,
  хто (чи що) їх написав.
- Однакова планка для всіх: справжня функція ніколи не послаблюється, підміна
  лишається узгодженою, і нічого таємного чи специфічного для пристрою не потрапляє
  в репозиторій (див. [.gitignore](https://github.com/VD171/COPG-VD/blob/main/.gitignore)).

## Налаштування для розробки

- Вам потрібен пристрій або емулятор з root та Zygisk (KernelSU, APatch чи Magisk)
  для тестування.
- Зберіть нативну бібліотеку для кожного ABI за допомогою NDK (r29) та CMake, див.
  крок `Build zygisk libraries` у [`.github/workflows/COPG-VD.yml`](https://github.com/VD171/COPG-VD/blob/main/.github/workflows/COPG-VD.yml)
  щодо точної команди. CI збирає всі три ABI за вас.
- Зберіть прошиваний zip: скопіюйте зібраний `libspoof.so` у `module/zygisk/<abi>.so`,
  потім `cd module && zip -r9 ../COPG-VD-dev.zip .` і прошийте його.
- WebUI це `module/webroot/` (відкрийте його з root-менеджера). Логіка підміни це
  `zygisk/spoof_module.cpp`, завантажувач профілів це `module/fingerprint-update.sh`.

## Домовленості

- **Кожен вихідний файл модуля** (`.cpp`, `.sh`, `.js`, `.css`, `.html`) починається
  з банера-заголовка проєкту (скопіюйте його з будь-якого наявного файлу). Інструменти
  в `.github/` використовують короткий коментар замість нього.
- **Код і коментарі англійською.** Тримайте коментарі мінімальними й лише там, де треба.
- **Жодних em-dash чи en-dash**, завжди звичайний дефіс `-`.
- WebUI це **чистий JS** (один `scripts.js`), без фреймворків.
- **Ніколи не послаблюйте** справжню функцію: тримайте підміну узгодженою й не давайте
  хукам ронити застосунок, до якого вони під'єднані (вони навмисно перевіряються на null).

## Інтернаціоналізація (i18n)

- Рядки UI лежать у `module/webroot/lang/`. Англійська це канонічний запасний варіант
  (`en.js` + `en.json`), інші 20 мов це `<code>.json`.
- Щоб додати чи змінити рядок: відредагуйте `en.js` **та** `en.json`, потім оновіть
  кожен `<code>.json`. Зміна видимого підпису означає оновлення **всіх** мовних файлів
  та **всіх** `README.<code>.md`.
- Переклади це звичайний JSON, чудовий перший внесок.

## Коміти та PR

- Тримайте PR зосередженими. Опишіть що і чому.
- Підписуйте свої коміти (DCO): `git commit -s` (додає `Signed-off-by:`).
- CI має лишатися зеленим. Будьте доброзичливими в рев'ю, див.
  [CODE_OF_CONDUCT.md](uk-CODE_OF_CONDUCT).

## Гарні перші задачі

Шукайте мітки `good first issue` та `help wanted`. Переклади, документація та нові
профілі Pixel це чудові відправні точки.

<!-- doc-footer -->

---

> _Ця документація створена за допомогою Claude (Anthropic) і підтримується VD171. Виправлення та покращення вітаються, див. [CONTRIBUTING.md](uk-CONTRIBUTING)._
