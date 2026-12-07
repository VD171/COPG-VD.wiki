**Languages:** [English](SECURITY) | [العربية](ar-SECURITY) | [Čeština](cs-SECURITY) | [Deutsch](de-SECURITY) | [Español](es-SECURITY) | [فارسی](fa-SECURITY) | [Français](fr-SECURITY) | [हिन्दी](hi-SECURITY) | [Bahasa Indonesia](id-SECURITY) | [Italiano](it-SECURITY) | [日本語](ja-SECURITY) | [한국어](ko-SECURITY) | [Nederlands](nl-SECURITY) | [Polski](pl-SECURITY) | [Português](pt-SECURITY) | [Русский](ru-SECURITY) | [Svenska](sv-SECURITY) | [ไทย](th-SECURITY) | [Türkçe](tr-SECURITY) | Українська | [Tiếng Việt](vi-SECURITY) | [中文](zh-SECURITY)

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

> **Languages:** [English](uk-SECURITY) · [العربية](uk-SECURITY) · [Čeština](uk-SECURITY) · [Deutsch](uk-SECURITY) · [Español](uk-SECURITY) · [فارسی](uk-SECURITY) · [Français](uk-SECURITY) · [हिन्दी](uk-SECURITY) · [Bahasa Indonesia](uk-SECURITY) · [Italiano](uk-SECURITY) · [日本語](uk-SECURITY) · [한국어](uk-SECURITY) · [Nederlands](uk-SECURITY) · [Polski](uk-SECURITY) · [Português](uk-SECURITY) · [Русский](uk-SECURITY) · [Svenska](uk-SECURITY) · [ไทย](uk-SECURITY) · [Türkçe](uk-SECURITY) · Українська · [Tiếng Việt](uk-SECURITY) · [中文](uk-SECURITY)

---

# Політика безпеки

COPG-VD працює від root і впроваджується в процеси застосунків через Zygisk. Ми
ставимося до безпеки серйозно.

## Повідомлення про вразливість

- **Site:** https://vd171.ru
- **Site:** https://vd.priv8.ru
- **Issues:** https://github.com/VD171/COPG-VD/issues
- **GitHub:** [@VD171](https://github.com/VD171)
- **XDA-Developers:** [@VD171](https://xdaforums.com/m/vd171.4699873/)
- **XDA thread:** https://xdaforums.com/t/COPG-VD.4807698/
- **Telegram:** [@VD_Priv8](https://t.me/VD_Priv8)
- **Channel:** [@Priv8_VD](https://t.me/Priv8_VD)
- **Discord:** [@VD.Priv8](https://discord.com/users/1296831918989639721)
- **E-mail:** vd.priv8@pm.me

Додайте чіткий опис і, якщо можливо, кроки для відтворення. Ми відповімо щойно
зможемо та згадаємо вас у подяках, якщо ви цього бажаєте.

## Зауваження щодо області дії

- Конфігурація зберігається в `/data/adb/COPG-VD.json`, доступному для читання лише
  root. Модуль читає її з впровадженого процесу через власне правило SELinux, яке він
  сам постачає, вона не містить жодних облікових даних чи паролів.
- Хуки підміни під'єднані до живих застосунків і мають перевірки на null, тож
  некоректний профіль деградує плавно, а не роняє застосунок.
- Немає жодної телеметрії та жодної мережі, окрім необов'язкового завантаження
  профілю, яке тягне публічний профіль Pixel через HTTPS з
  [github.com/VictorGabriel7Dev/build.prop](https://github.com/VictorGabriel7Dev/build.prop)
  за допомогою власного вбудованого завантажувача модуля, а не `curl`/`wget` з `PATH`.
- Кожен попередньо зібраний бінарник і бібліотека простежуються до зафіксованого
  публічного upstream і збираються в CI з вихідного коду, який ви можете перевірити.

<!-- doc-footer -->

---

> _Ця документація створена за допомогою Claude (Anthropic) і підтримується VD171. Виправлення та покращення вітаються, див. [CONTRIBUTING.md](uk-CONTRIBUTING)._
