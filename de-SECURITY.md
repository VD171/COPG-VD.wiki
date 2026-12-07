**Languages:** [English](SECURITY) | [العربية](ar-SECURITY) | [Čeština](cs-SECURITY) | Deutsch | [Español](es-SECURITY) | [فارسی](fa-SECURITY) | [Français](fr-SECURITY) | [हिन्दी](hi-SECURITY) | [Bahasa Indonesia](id-SECURITY) | [Italiano](it-SECURITY) | [日本語](ja-SECURITY) | [한국어](ko-SECURITY) | [Nederlands](nl-SECURITY) | [Polski](pl-SECURITY) | [Português](pt-SECURITY) | [Русский](ru-SECURITY) | [Svenska](sv-SECURITY) | [ไทย](th-SECURITY) | [Türkçe](tr-SECURITY) | [Українська](uk-SECURITY) | [Tiếng Việt](vi-SECURITY) | [中文](zh-SECURITY)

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

> **Languages:** [English](de-SECURITY) · [العربية](de-SECURITY) · [Čeština](de-SECURITY) · Deutsch · [Español](de-SECURITY) · [فارسی](de-SECURITY) · [Français](de-SECURITY) · [हिन्दी](de-SECURITY) · [Bahasa Indonesia](de-SECURITY) · [Italiano](de-SECURITY) · [日本語](de-SECURITY) · [한국어](de-SECURITY) · [Nederlands](de-SECURITY) · [Polski](de-SECURITY) · [Português](de-SECURITY) · [Русский](de-SECURITY) · [Svenska](de-SECURITY) · [ไทย](de-SECURITY) · [Türkçe](de-SECURITY) · [Українська](de-SECURITY) · [Tiếng Việt](de-SECURITY) · [中文](de-SECURITY)

---

# Sicherheitsrichtlinie

COPG-VD läuft als root und wird über Zygisk in App-Prozesse injiziert. Wir nehmen Sicherheit
ernst.

## Melden einer Schwachstelle

- **Website:** https://vd171.ru
- **Website:** https://vd.priv8.ru
- **Issues:** https://github.com/VD171/COPG-VD/issues
- **GitHub:** [@VD171](https://github.com/VD171)
- **XDA-Developers:** [@VD171](https://xdaforums.com/m/vd171.4699873/)
- **XDA-Thread:** https://xdaforums.com/t/COPG-VD.4807698/
- **Telegram:** [@VD_Priv8](https://t.me/VD_Priv8)
- **Channel:** [@Priv8_VD](https://t.me/Priv8_VD)
- **Discord:** [@VD.Priv8](https://discord.com/users/1296831918989639721)
- **E-Mail:** vd.priv8@pm.me

Fügen Sie eine klare Beschreibung und, wenn möglich, Schritte zur Reproduktion bei. Wir antworten so bald
wir können und nennen Sie als Finder, wenn Sie das wünschen.

## Hinweise zum Geltungsbereich

- Die Konfiguration liegt unter `/data/adb/COPG-VD/COPG-VD.json`, nur von root lesbar. Das Modul
  liest sie aus dem injizierten Prozess über eine dedizierte SELinux-Regel, die es selbst mitliefert, es
  hält keine Zugangsdaten oder Passphrasen.
- Die Spoofing-Hooks sind an laufende Apps angehängt und null-geprüft, sodass ein fehlerhaftes Profil
  anmutig degradiert, statt die App zum Absturz zu bringen.
- Es gibt **keine Telemetrie und kein Netzwerk**, außer dem optionalen Profilabruf, der
  ein öffentliches Pixel-Profil über HTTPS von
  [github.com/VictorGabriel7Dev/build.prop](https://github.com/VictorGabriel7Dev/build.prop)
  mit dem eigenen gebündelten Downloader des Moduls herunterlädt, nicht mit einem `curl`/`wget` aus `PATH`.
- Jede vorkompilierte Binärdatei und Bibliothek ist auf einen gepinnten öffentlichen Upstream zurückverfolgbar und wird
  in CI aus Quellcode gebaut, den Sie inspizieren können.

<!-- doc-footer -->

---

> _Diese Dokumentation wurde mit Claude (Anthropic) erstellt und wird von VD171 gepflegt. Korrekturen und Verbesserungen sind willkommen, siehe [CONTRIBUTING.md](de-CONTRIBUTING)._
