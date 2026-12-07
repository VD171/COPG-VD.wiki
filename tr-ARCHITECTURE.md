**Languages:** [English](ARCHITECTURE) | [العربية](ar-ARCHITECTURE) | [Čeština](cs-ARCHITECTURE) | [Deutsch](de-ARCHITECTURE) | [Español](es-ARCHITECTURE) | [فارسی](fa-ARCHITECTURE) | [Français](fr-ARCHITECTURE) | [हिन्दी](hi-ARCHITECTURE) | [Bahasa Indonesia](id-ARCHITECTURE) | [Italiano](it-ARCHITECTURE) | [日本語](ja-ARCHITECTURE) | [한국어](ko-ARCHITECTURE) | [Nederlands](nl-ARCHITECTURE) | [Polski](pl-ARCHITECTURE) | [Português](pt-ARCHITECTURE) | [Русский](ru-ARCHITECTURE) | [Svenska](sv-ARCHITECTURE) | [ไทย](th-ARCHITECTURE) | Türkçe | [Українська](uk-ARCHITECTURE) | [Tiếng Việt](vi-ARCHITECTURE) | [中文](zh-ARCHITECTURE)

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

> **Languages:** [English](tr-ARCHITECTURE) · [العربية](tr-ARCHITECTURE) · [Čeština](tr-ARCHITECTURE) · [Deutsch](tr-ARCHITECTURE) · [Español](tr-ARCHITECTURE) · [فارسی](tr-ARCHITECTURE) · [Français](tr-ARCHITECTURE) · [हिन्दी](tr-ARCHITECTURE) · [Bahasa Indonesia](tr-ARCHITECTURE) · [Italiano](tr-ARCHITECTURE) · [日本語](tr-ARCHITECTURE) · [한국어](tr-ARCHITECTURE) · [Nederlands](tr-ARCHITECTURE) · [Polski](tr-ARCHITECTURE) · [Português](tr-ARCHITECTURE) · [Русский](tr-ARCHITECTURE) · [Svenska](tr-ARCHITECTURE) · [ไทย](tr-ARCHITECTURE) · Türkçe · [Українська](tr-ARCHITECTURE) · [Tiếng Việt](tr-ARCHITECTURE) · [中文](tr-ARCHITECTURE)

---

# Mimari

COPG-VD bir Zygisk modülüdür: Zygisk yükleyicisinin zygote'a ve oradan uygulama
süreçlerine enjekte ettiği küçük bir native kütüphane (`libspoof.so`). Yaptığı tek şey,
hedeflediğiniz süreçlere seçilen bir cihaz kimliğini sunmaktır. Bir uygulama yoktur ve
isteğe bağlı profil ve güncelleme getirmeleri dışında ağ yoktur.

## Yaşam döngüsü

1. **Zygote başlangıcı.** Zygote önyüklendiğinde, yükleyici modülün `onLoad`'ını çağırır.
   `/data/adb/COPG-VD/COPG-VD.json` dosyasını bir kez okur: kapsam yapılandırmasını ve profili.
2. **App fork.** Zygote'un fork ettiği her uygulama için, modül `preAppSpecialize` içinde
   bu sürecin kapsamda olup olmadığına karar verir:
   - **ana kapsamda** (`playstore` / `global` / `whitelist` / `blacklist`) veya
   - **DRM kapsamında** (`drm_targets` içinde listelenmiş).
   İkisi de değilse, modül o süreçten **ayrılır** (`dlclose`) ve içinde hiçbir iz
   bırakmaz.
3. **Specialize.** Kalan bir süreç için, süreç hâlâ ayrıcalıklıyken motorlar
   `postAppSpecialize` içinde uygulanır.

Fork'lar zygote'un copy-on-write bellek kopyasını miras aldığından, her uygulama
önyüklemede okunan yapılandırmadan başlar. Modül, dosyayı yalnızca gerçekten değiştiğinde
hedeflenen süreç başına yeniden okur, böylece yeni başlatılan veya yeniden açılan bir
uygulama düzenlenmiş bir profili alır: ancak kapsam kararının kendisi zygote başlangıcında
verilir, bu yüzden **kapsamı, motorları veya `drm_targets`'ı değiştirmek yeniden başlatma
gerektirir**.

## Motorlar

Her biri bağımsız ve değiştirilebilir.

- **Build alanları (`motor_jni`).** Hedeflenen süreçte `android.os.Build.*` (ve
  `Build.VERSION.*`) değerlerini JNI aracılığıyla yeniden yazar, böylece Java kodu sahte
  değerleri okur.
- **Property hook (`motor_prop_hook`).** Sahte sistem özelliklerini sürece, özellik
  alanının temiz-oda, süreç başına yeniden eşlemesi (`prop_virtualizer`) aracılığıyla
  sunar. Bu bir bellek yeniden eşlemesidir, fonksiyon hook'u değil, bu yüzden hook'lanmış
  fonksiyon izi yoktur.
- **resetprop (cihaz geneli).** Sistem özelliklerini gruplar halinde yazar: identity,
  version, boot state, SELinux, adb/usb, anti-emulator, artı bir temizleme geçişi.
  Önyükleme betikleri onu çalıştırır. Kapsamlı bir modda identity ve version grupları
  dışarıda bırakılır (Zygisk bunları süreç başına iletir), boot, lock ve SELinux grupları
  cihazın tutarlı olması için genel kalır.
- **DRM / Widevine (`motor_drm`).** Widevine güvenlik seviyesini bildiren `MediaDrm`
  metotlarını (`getSecurityLevel`, `getPropertyString`) hook'lar ve yapılandırılan
  seviyeyi döndürür. Hook'lar null kontrolünden geçer, bu yüzden bozuk bir profil
  uygulamayı çökertmek yerine zarifçe bozulur. `drm_targets`, bu motorun ana kapsamdan
  ayrışmış, kendi uygulama listesinde çalışmasını sağlar.

## Yapılandırmayı okuma

Enjekte edilen süreç, varsayılan olarak `/data/adb`'ye erişemeyen zygote SELinux alanında
çalışır. Modül buna izin vermek için kendi `sepolicy.rule`'unu getirir ve bir yedek
olarak, yapılandırmayı açık modül dizini (`getModuleDir`) aracılığıyla okuyabilir, böylece
bir Zygisk build'i yolu vermeyi durdursa bile çalışmaya devam eder. Dosya, küçük gömülü bir
JSON ayrıştırıcıyla (`jsmn`) ayrıştırılır, ayrıştırılamayan bir dosya, modülün hiçbir şey
sahtelememesi anlamına gelir.

## Profili güncel tutmak

`fingerprint-update.sh`, build alanlarını en yeni Google fabrika imajından, WebUI'den veya
önyükleme başına bir kez yeniler. Modülün kendi birlikte gelen indiricisini kullanır
(`PATH`'ten bir `curl`/`wget` değil), kullanmadan önce her değeri doğrular, asla geriye
gitmez ve farklı bir cihazı sahteleyen bir profili reddeder. `android.os.Build` zygote
başlangıcında yazılır, bu yüzden yeni değerler bir sonraki yeniden başlatmada uygulamalara
ulaşır. Kullanıcı tarafı için [USER-GUIDE.md](tr-USER-GUIDE) bölümüne ve alanlar için
[CONFIGURATION.md](tr-CONFIGURATION) bölümüne bakın.

## Android sürümü neden varsayılan olarak sahtelenmez

`SDK_INT` / `ANDROID_VERSION` değerini ROM'un framework'ünün gerçekte olduğundan daha
yükseğe çıkarmak, uygulamaların var olmayan API'leri çağırmasına neden olur, bu da
Google'ın uygulamalarını çökertir ve telefonu bir softloop'a sokar. Bu nedenle sürüm grubu
varsayılan olarak kapalıdır ve `spoof_version`'ın arkasında kapılıdır, ayrıca v6.19'dan beri SDK, **her** politika altında (Force dahil) gerçek framework değerinde ek olarak sınırlanır, bu yüzden zorlanmış daha yüksek SDK'lı bir profil bile softloop yapamaz (Force yine de dize sürüm alanlarını zorlar). Modül gerçek sürümü
`/system/build.prop` dosyasından okur, asla `getprop` üzerinden değil, çünkü `getprop` tam
olarak sahtelediği şeydir. Tuzak için [USER-GUIDE.md](tr-USER-GUIDE#the-android-version-trap)
bölümüne bakın.

<!-- doc-footer -->

---

> _Bu belgeler Claude (Anthropic) ile oluşturulmuş olup VD171 tarafından yürütülmektedir. Düzeltmeler ve iyileştirmeler memnuniyetle karşılanır, bkz. [CONTRIBUTING.md](tr-CONTRIBUTING)._
