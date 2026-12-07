**Languages:** [English](SECURITY) | [العربية](ar-SECURITY) | [Čeština](cs-SECURITY) | [Deutsch](de-SECURITY) | [Español](es-SECURITY) | [فارسی](fa-SECURITY) | [Français](fr-SECURITY) | [हिन्दी](hi-SECURITY) | [Bahasa Indonesia](id-SECURITY) | [Italiano](it-SECURITY) | [日本語](ja-SECURITY) | [한국어](ko-SECURITY) | [Nederlands](nl-SECURITY) | Polski | [Português](pt-SECURITY) | [Русский](ru-SECURITY) | [Svenska](sv-SECURITY) | [ไทย](th-SECURITY) | [Türkçe](tr-SECURITY) | [Українська](uk-SECURITY) | [Tiếng Việt](vi-SECURITY) | [中文](zh-SECURITY)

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

> **Languages:** [English](pl-SECURITY) · [العربية](pl-SECURITY) · [Čeština](pl-SECURITY) · [Deutsch](pl-SECURITY) · [Español](pl-SECURITY) · [فارسی](pl-SECURITY) · [Français](pl-SECURITY) · [हिन्दी](pl-SECURITY) · [Bahasa Indonesia](pl-SECURITY) · [Italiano](pl-SECURITY) · [日本語](pl-SECURITY) · [한국어](pl-SECURITY) · [Nederlands](pl-SECURITY) · Polski · [Português](pl-SECURITY) · [Русский](pl-SECURITY) · [Svenska](pl-SECURITY) · [ไทย](pl-SECURITY) · [Türkçe](pl-SECURITY) · [Українська](pl-SECURITY) · [Tiếng Việt](pl-SECURITY) · [中文](pl-SECURITY)

---

# Polityka bezpieczeństwa

COPG-VD działa jako root i jest wstrzykiwany do procesów aplikacji poprzez Zygisk. Traktujemy bezpieczeństwo
poważnie.

## Zgłaszanie podatności

- **Strona:** https://vd171.ru
- **Strona:** https://vd.priv8.ru
- **Issues:** https://github.com/VD171/COPG-VD/issues
- **GitHub:** [@VD171](https://github.com/VD171)
- **XDA-Developers:** [@VD171](https://xdaforums.com/m/vd171.4699873/)
- **Wątek XDA:** https://xdaforums.com/t/COPG-VD.4807698/
- **Telegram:** [@VD_Priv8](https://t.me/VD_Priv8)
- **Channel:** [@Priv8_VD](https://t.me/Priv8_VD)
- **Discord:** [@VD.Priv8](https://discord.com/users/1296831918989639721)
- **E-mail:** vd.priv8@pm.me

Dołącz jasny opis oraz, jeśli to możliwe, kroki do odtworzenia. Odpowiemy tak szybko,
jak zdołamy, i podamy Ci kredyt, jeśli sobie tego życzysz.

## Uwagi o zakresie

- Konfiguracja znajduje się w `/data/adb/COPG-VD/COPG-VD.json`, czytelna tylko dla roota. Moduł
  odczytuje ją z wstrzykniętego procesu poprzez dedykowaną regułę SELinux, którą sam dostarcza, nie
  przechowuje żadnych poświadczeń ani haseł.
- Haki spoofujące są dołączane do żywych aplikacji i mają sprawdzanie null, więc wadliwy profil
  degraduje się łagodnie zamiast zawieszać aplikację.
- Nie ma **żadnej telemetrii ani sieci**, poza opcjonalnym pobieraniem profilu, które
  pobiera publiczny profil Pixela przez HTTPS z
  [github.com/VictorGabriel7Dev/build.prop](https://github.com/VictorGabriel7Dev/build.prop)
  za pomocą własnego dołączonego downloadera modułu, a nie `curl`/`wget` z `PATH`.
- Każdy prekompilowany binarny plik i biblioteka są śledzalne do przypiętego publicznego upstreamu i są budowane
  w CI ze źródła, które możesz sprawdzić.

<!-- doc-footer -->

---

> _Ta dokumentacja została wygenerowana za pomocą Claude (Anthropic) i jest utrzymywana przez VD171. Poprawki i ulepszenia są mile widziane, zobacz [CONTRIBUTING.md](pl-CONTRIBUTING)._
