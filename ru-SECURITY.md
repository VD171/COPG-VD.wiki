**Languages:** [English](SECURITY) | [العربية](ar-SECURITY) | [Čeština](cs-SECURITY) | [Deutsch](de-SECURITY) | [Español](es-SECURITY) | [فارسی](fa-SECURITY) | [Français](fr-SECURITY) | [हिन्दी](hi-SECURITY) | [Bahasa Indonesia](id-SECURITY) | [Italiano](it-SECURITY) | [日本語](ja-SECURITY) | [한국어](ko-SECURITY) | [Nederlands](nl-SECURITY) | [Polski](pl-SECURITY) | [Português](pt-SECURITY) | Русский | [Svenska](sv-SECURITY) | [ไทย](th-SECURITY) | [Türkçe](tr-SECURITY) | [Українська](uk-SECURITY) | [Tiếng Việt](vi-SECURITY) | [中文](zh-SECURITY)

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

> **Languages:** [English](ru-SECURITY) · [العربية](ru-SECURITY) · [Čeština](ru-SECURITY) · [Deutsch](ru-SECURITY) · [Español](ru-SECURITY) · [فارسی](ru-SECURITY) · [Français](ru-SECURITY) · [हिन्दी](ru-SECURITY) · [Bahasa Indonesia](ru-SECURITY) · [Italiano](ru-SECURITY) · [日本語](ru-SECURITY) · [한국어](ru-SECURITY) · [Nederlands](ru-SECURITY) · [Polski](ru-SECURITY) · [Português](ru-SECURITY) · Русский · [Svenska](ru-SECURITY) · [ไทย](ru-SECURITY) · [Türkçe](ru-SECURITY) · [Українська](ru-SECURITY) · [Tiếng Việt](ru-SECURITY) · [中文](ru-SECURITY)

---

# Политика безопасности

COPG-VD работает от root и внедряется в процессы приложений через Zygisk. Мы относимся к безопасности
серьёзно.

## Сообщение об уязвимости

- **Сайт:** https://vd171.ru
- **Сайт:** https://vd.priv8.ru
- **Issues:** https://github.com/VD171/COPG-VD/issues
- **GitHub:** [@VD171](https://github.com/VD171)
- **XDA-Developers:** [@VD171](https://xdaforums.com/m/vd171.4699873/)
- **Тема на XDA:** https://xdaforums.com/t/COPG-VD.4807698/
- **Telegram:** [@VD_Priv8](https://t.me/VD_Priv8)
- **Channel:** [@Priv8_VD](https://t.me/Priv8_VD)
- **Discord:** [@VD.Priv8](https://discord.com/users/1296831918989639721)
- **E-mail:** vd.priv8@pm.me

Приложите ясное описание и, если возможно, шаги для воспроизведения. Мы ответим так скоро,
как сможем, и упомянем вас, если вы того пожелаете.

## Замечания об области действия

- Конфигурация находится в `/data/adb/COPG-VD/COPG-VD.json`, читаемая только root. Модуль
  читает её из внедрённого процесса через выделенное правило SELinux, которое он поставляет сам, он
  не хранит никаких учётных данных или паролей.
- Хуки подмены присоединяются к работающим приложениям и проверяются на null, так что некорректный профиль
  деградирует плавно, а не обрушивает приложение.
- Нет **ни телеметрии, ни сети**, кроме опциональной загрузки профиля, которая
  скачивает публичный профиль Pixel по HTTPS с
  [github.com/VictorGabriel7Dev/build.prop](https://github.com/VictorGabriel7Dev/build.prop)
  с помощью собственного встроенного загрузчика модуля, а не `curl`/`wget` из `PATH`.
- Каждый предкомпилированный бинарник и библиотека прослеживаются до закреплённого публичного upstream и собираются
  в CI из исходного кода, который вы можете проверить.

<!-- doc-footer -->

---

> _Эта документация создана с помощью Claude (Anthropic) и поддерживается VD171. Исправления и улучшения приветствуются, см. [CONTRIBUTING.md](ru-CONTRIBUTING)._
