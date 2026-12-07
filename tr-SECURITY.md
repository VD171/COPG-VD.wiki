**Languages:** [English](SECURITY) | [العربية](ar-SECURITY) | [Čeština](cs-SECURITY) | [Deutsch](de-SECURITY) | [Español](es-SECURITY) | [فارسی](fa-SECURITY) | [Français](fr-SECURITY) | [हिन्दी](hi-SECURITY) | [Bahasa Indonesia](id-SECURITY) | [Italiano](it-SECURITY) | [日本語](ja-SECURITY) | [한국어](ko-SECURITY) | [Nederlands](nl-SECURITY) | [Polski](pl-SECURITY) | [Português](pt-SECURITY) | [Русский](ru-SECURITY) | [Svenska](sv-SECURITY) | [ไทย](th-SECURITY) | Türkçe | [Українська](uk-SECURITY) | [Tiếng Việt](vi-SECURITY) | [中文](zh-SECURITY)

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

> **Languages:** [English](tr-SECURITY) · [العربية](tr-SECURITY) · [Čeština](tr-SECURITY) · [Deutsch](tr-SECURITY) · [Español](tr-SECURITY) · [فارسی](tr-SECURITY) · [Français](tr-SECURITY) · [हिन्दी](tr-SECURITY) · [Bahasa Indonesia](tr-SECURITY) · [Italiano](tr-SECURITY) · [日本語](tr-SECURITY) · [한국어](tr-SECURITY) · [Nederlands](tr-SECURITY) · [Polski](tr-SECURITY) · [Português](tr-SECURITY) · [Русский](tr-SECURITY) · [Svenska](tr-SECURITY) · [ไทย](tr-SECURITY) · Türkçe · [Українська](tr-SECURITY) · [Tiếng Việt](tr-SECURITY) · [中文](tr-SECURITY)

---

# Güvenlik Politikası

COPG-VD root olarak çalışır ve Zygisk aracılığıyla uygulama süreçlerine enjekte edilir.
Güvenliği ciddiye alıyoruz.

## Bir güvenlik açığını bildirme

- **Site:** https://vd171.ru
- **Site:** https://vd.priv8.ru
- **Issues:** https://github.com/VD171/COPG-VD/issues
- **GitHub:** [@VD171](https://github.com/VD171)
- **XDA-Developers:** [@VD171](https://xdaforums.com/m/vd171.4699873/)
- **XDA konusu:** https://xdaforums.com/t/COPG-VD.4807698/
- **Telegram:** [@VD_Priv8](https://t.me/VD_Priv8)
- **Channel:** [@Priv8_VD](https://t.me/Priv8_VD)
- **Discord:** [@VD.Priv8](https://discord.com/users/1296831918989639721)
- **E-posta:** vd.priv8@pm.me

Açık bir açıklama ve mümkünse yeniden üretme adımlarını ekleyin. Elimizden geldiğince
çabuk yanıt vereceğiz ve isterseniz size itibar vereceğiz.

## Kapsam notları

- Yapılandırma `/data/adb/COPG-VD/COPG-VD.json` konumunda bulunur, yalnızca root tarafından
  okunabilir. Modül onu, kendisinin getirdiği özel bir SELinux kuralı aracılığıyla enjekte
  edilen süreçten okur, hiçbir kimlik bilgisi (credential) veya parola ifadesi tutmaz.
- Sahteleme hook'ları canlı uygulamalara bağlıdır ve null kontrolünden geçer, böylece bozuk
  bir profil uygulamayı çökertmek yerine zarifçe bozulur.
- İsteğe bağlı profil getirme dışında **telemetri ve ağ yoktur**, bu da modülün kendi
  birlikte gelen indiricisini kullanarak, `PATH`'ten bir `curl`/`wget` değil,
  [github.com/VictorGabriel7Dev/build.prop](https://github.com/VictorGabriel7Dev/build.prop)
  adresinden HTTPS üzerinden genel bir Pixel profilini indirir.
- Önceden derlenmiş her ikili ve kütüphane, sabitlenmiş genel bir yukarı akışa (upstream)
  kadar izlenebilir ve CI'da inceleyebileceğiniz kaynaktan derlenir.

<!-- doc-footer -->

---

> _Bu belgeler Claude (Anthropic) ile oluşturulmuş olup VD171 tarafından yürütülmektedir. Düzeltmeler ve iyileştirmeler memnuniyetle karşılanır, bkz. [CONTRIBUTING.md](tr-CONTRIBUTING)._
