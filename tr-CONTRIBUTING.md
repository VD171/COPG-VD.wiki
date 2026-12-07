**Languages:** [English](CONTRIBUTING) | [العربية](ar-CONTRIBUTING) | [Čeština](cs-CONTRIBUTING) | [Deutsch](de-CONTRIBUTING) | [Español](es-CONTRIBUTING) | [فارسی](fa-CONTRIBUTING) | [Français](fr-CONTRIBUTING) | [हिन्दी](hi-CONTRIBUTING) | [Bahasa Indonesia](id-CONTRIBUTING) | [Italiano](it-CONTRIBUTING) | [日本語](ja-CONTRIBUTING) | [한국어](ko-CONTRIBUTING) | [Nederlands](nl-CONTRIBUTING) | [Polski](pl-CONTRIBUTING) | [Português](pt-CONTRIBUTING) | [Русский](ru-CONTRIBUTING) | [Svenska](sv-CONTRIBUTING) | [ไทย](th-CONTRIBUTING) | Türkçe | [Українська](uk-CONTRIBUTING) | [Tiếng Việt](vi-CONTRIBUTING) | [中文](zh-CONTRIBUTING)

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

> **Languages:** [English](tr-CONTRIBUTING) · [العربية](tr-CONTRIBUTING) · [Čeština](tr-CONTRIBUTING) · [Deutsch](tr-CONTRIBUTING) · [Español](tr-CONTRIBUTING) · [فارسی](tr-CONTRIBUTING) · [Français](tr-CONTRIBUTING) · [हिन्दी](tr-CONTRIBUTING) · [Bahasa Indonesia](tr-CONTRIBUTING) · [Italiano](tr-CONTRIBUTING) · [日本語](tr-CONTRIBUTING) · [한국어](tr-CONTRIBUTING) · [Nederlands](tr-CONTRIBUTING) · [Polski](tr-CONTRIBUTING) · [Português](tr-CONTRIBUTING) · [Русский](tr-CONTRIBUTING) · [Svenska](tr-CONTRIBUTING) · [ไทย](tr-CONTRIBUTING) · Türkçe · [Українська](tr-CONTRIBUTING) · [Tiếng Việt](tr-CONTRIBUTING) · [中文](tr-CONTRIBUTING)

---

# COPG-VD'ye katkıda bulunma

Yardım ettiğiniz için teşekkürler! COPG-VD'nin katkıda bulunması kolay olacak şekilde
tasarlandı. Bu kılavuz size şeylerin nerede olduğunu ve izlediğimiz birkaç kuralı anlatır.

## Projeye bir bakış

COPG-VD bir **Zygisk cihaz sahteleyicisidir (Zygisk device spoofer)**: cihaz parmak izini
ve build bilgisini yeniden yazmak için uygulama süreçlerine enjekte edilen küçük bir native
kütüphane, artı onu yönetmek için saf-JS (vanilla-JS) bir WebUI. COPG'nin (AlirezaParsi
tarafından) bir fork'udur, GNU AGPL-3.0-or-later lisansı altında VD171 tarafından sürdürülür. Bkz.
[ARCHITECTURE.md](tr-ARCHITECTURE) ve [FILE-STRUCTURE.md](tr-FILE-STRUCTURE).

Varsayılan olarak sahtelemeyi Zygisk aracılığıyla Google Play yığınına kapsar, bu yüzden
PlayIntegrityFix'e göre daha hafif, daha sağlam bir alternatiftir.

## AI katkıda bulunanlar hoş karşılanır

AI asistanları ve ajanları burada birinci sınıf katkıda bulunanlardır, sonradan akla gelen
bir şey değil.

- Proje okunabilir olacak şekilde inşa edilmiştir: yapılandırma tek bir JSON dosyasıdır
  (`/data/adb/COPG-VD/COPG-VD.json`, [CONFIGURATION.md](tr-CONFIGURATION) içinde belgelenmiş),
  motorlar küçük ve kendi kendine yeterlidir ve düzen [FILE-STRUCTURE.md](tr-FILE-STRUCTURE)
  içindedir.
- AI destekli yamalar, herhangi bir diğeriyle aynı koşullarda incelenir ve kabul edilir -
  doğruluk, netlik ve aşağıdaki kurallara göre, kim (ya da ne) yazdığına göre değil.
- Herkes için aynı çıta: gerçek bir özellik asla zayıflatılmaz, sahteleme tutarlı kalır ve
  depoya gizli veya cihaza özgü hiçbir şey girmez (bkz. [.gitignore](https://github.com/VD171/COPG-VD/blob/main/.gitignore)).

## Geliştirme kurulumu

- Test etmek için Zygisk'li (KernelSU, APatch veya Magisk) root'lanmış bir cihaza veya
  emülatöre ihtiyacınız var.
- Native kütüphaneyi ABI başına NDK (r29) ve CMake ile derleyin: tam komut için
  [`.github/workflows/COPG-VD.yml`](https://github.com/VD171/COPG-VD/blob/main/.github/workflows/COPG-VD.yml) içindeki `Build zygisk
  libraries` adımına bakın. CI her üç ABI'yi sizin için derler.
- Flash edilebilir bir zip derleyin: derlenen `libspoof.so` dosyasını `module/zygisk/<abi>.so`
  içine kopyalayın, ardından `cd module && zip -r9 ../COPG-VD-dev.zip .` yapın ve flash edin.
- WebUI `module/webroot/` içindedir (root yöneticisinden açın). Sahteleme mantığı
  `zygisk/spoof_module.cpp`'dir, profil getirici `module/fingerprint-update.sh`'dir.

## Kurallar

- **Her modül kaynak dosyası** (`.cpp`, `.sh`, `.js`, `.css`, `.html`) proje başlık afişi
  (banner header) ile başlar (herhangi bir mevcut dosyadan kopyalayın). `.github/`
  altındaki araçlar bunun yerine kısa bir yorum kullanır.
- **Kod ve yorumlar İngilizce.** Yorumları minimumda ve yalnızca gerektiğinde tutun.
- **em-dash veya en-dash yok**, her zaman düz bir tire `-` kullanın.
- WebUI **saf JS**'dir (tek bir `scripts.js`), framework yok.
- Gerçek bir özelliği **asla zayıflatmayın**: sahtelemeyi tutarlı tutun ve hook'ların bağlı
  oldukları bir uygulamayı çökertmesine izin vermeyin (bilerek null kontrolünden geçerler).

## Uluslararasılaştırma (i18n)

- UI dizeleri `module/webroot/lang/` içinde yaşar. İngilizce, kanonik yedektir (`en.js` +
  `en.json`), diğer 20 dil `<code>.json`'dur.
- Bir dize eklemek veya değiştirmek için: `en.js` **ve** `en.json` dosyalarını düzenleyin,
  ardından her `<code>.json` dosyasını güncelleyin. Görünür bir etikete dokunmak, **tüm**
  dil dosyalarını ve **tüm** `README.<code>.md` dosyalarını güncellemek anlamına gelir.
- Çeviriler düz JSON'dur: harika bir ilk katkı.

## Commit'ler ve PR'lar

- PR'ları odaklı tutun. Neyi ve neden yaptığınızı açıklayın.
- Commit'lerinizi onaylayın (DCO): `git commit -s` (`Signed-off-by:` ekler).
- CI yeşil kalmalıdır. İncelemelerde nazik olun: bkz. [CODE_OF_CONDUCT.md](tr-CODE_OF_CONDUCT).

## İyi ilk konular (good first issues)

`good first issue` ve `help wanted` etiketlerine bakın. Çeviriler, belgeler ve yeni Pixel
profilleri harika başlangıç noktalarıdır.

<!-- doc-footer -->

---

> _Bu belgeler Claude (Anthropic) ile oluşturulmuş olup VD171 tarafından yürütülmektedir. Düzeltmeler ve iyileştirmeler memnuniyetle karşılanır, bkz. [CONTRIBUTING.md](tr-CONTRIBUTING)._
