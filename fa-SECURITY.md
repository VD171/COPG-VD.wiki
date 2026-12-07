**Languages:** [English](SECURITY) | [العربية](ar-SECURITY) | [Čeština](cs-SECURITY) | [Deutsch](de-SECURITY) | [Español](es-SECURITY) | فارسی | [Français](fr-SECURITY) | [हिन्दी](hi-SECURITY) | [Bahasa Indonesia](id-SECURITY) | [Italiano](it-SECURITY) | [日本語](ja-SECURITY) | [한국어](ko-SECURITY) | [Nederlands](nl-SECURITY) | [Polski](pl-SECURITY) | [Português](pt-SECURITY) | [Русский](ru-SECURITY) | [Svenska](sv-SECURITY) | [ไทย](th-SECURITY) | [Türkçe](tr-SECURITY) | [Українська](uk-SECURITY) | [Tiếng Việt](vi-SECURITY) | [中文](zh-SECURITY)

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

> **Languages:** [English](fa-SECURITY) · [العربية](fa-SECURITY) · [Čeština](fa-SECURITY) · [Deutsch](fa-SECURITY) · [Español](fa-SECURITY) · فارسی · [Français](fa-SECURITY) · [हिन्दी](fa-SECURITY) · [Bahasa Indonesia](fa-SECURITY) · [Italiano](fa-SECURITY) · [日本語](fa-SECURITY) · [한국어](fa-SECURITY) · [Nederlands](fa-SECURITY) · [Polski](fa-SECURITY) · [Português](fa-SECURITY) · [Русский](fa-SECURITY) · [Svenska](fa-SECURITY) · [ไทย](fa-SECURITY) · [Türkçe](fa-SECURITY) · [Українська](fa-SECURITY) · [Tiếng Việt](fa-SECURITY) · [中文](fa-SECURITY)

---

# سیاست امنیتی

COPG-VD به عنوان روت اجرا می‌شود و از طریق Zygisk به درون پردازه‌های اپ تزریق می‌شود. ما
امنیت را جدی می‌گیریم.

## گزارش یک آسیب‌پذیری

- **سایت:** https://vd171.ru
- **سایت:** https://vd.priv8.ru
- **Issues:** https://github.com/VD171/COPG-VD/issues
- **GitHub:** [@VD171](https://github.com/VD171)
- **XDA-Developers:** [@VD171](https://xdaforums.com/m/vd171.4699873/)
- **رشته XDA:** https://xdaforums.com/t/COPG-VD.4807698/
- **Telegram:** [@VD_Priv8](https://t.me/VD_Priv8)
- **Channel:** [@Priv8_VD](https://t.me/Priv8_VD)
- **Discord:** [@VD.Priv8](https://discord.com/users/1296831918989639721)
- **ایمیل:** vd.priv8@pm.me

یک توصیف روشن و، در صورت امکان، گام‌هایی برای بازتولید را بگنجانید. در اسرع وقت پاسخ خواهیم
داد و در صورت تمایل شما اعتبار را به شما خواهیم داد.

## نکات scope

- پیکربندی در `/data/adb/COPG-VD/COPG-VD.json` قرار دارد، که فقط توسط روت قابل خواندن است. ماژول آن
  را از پردازه تزریق‌شده از طریق یک قاعده اختصاصی SELinux که خودش عرضه می‌کند می‌خواند؛ هیچ
  اعتبارنامه یا عبارت عبوری نگه نمی‌دارد.
- hook های spoofing به اپ‌های زنده متصل‌اند و null-check شده‌اند تا یک پروفایل بدشکل به جای
  کرش کردن اپ به آرامی تنزل یابد.
- هیچ **telemetry و هیچ شبکه‌ای** وجود ندارد به جز دریافت اختیاری پروفایل، که یک پروفایل
  عمومی Pixel را از طریق HTTPS از
  [github.com/VictorGabriel7Dev/build.prop](https://github.com/VictorGabriel7Dev/build.prop)
  با استفاده از downloader همراه خود ماژول دانلود می‌کند، نه یک `curl`/`wget` از `PATH`.
- هر باینری و کتابخانه از پیش‌ساخته‌شده قابل ردیابی به یک upstream عمومی پین‌شده است و در CI
  از منبعی که می‌توانید بازرسی کنید ساخته می‌شود.

<!-- doc-footer -->

---

> _این مستندات با Claude (Anthropic) تولید شده و توسط VD171 نگهداری می‌شود. اصلاحات و بهبودها خوش‌آمد است؛ به [CONTRIBUTING.md](fa-CONTRIBUTING) مراجعه کنید._
