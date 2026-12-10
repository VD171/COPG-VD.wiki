**Languages:** [English](AI-AGENTS) | [العربية](ar-AI-AGENTS) | [Čeština](cs-AI-AGENTS) | [Deutsch](de-AI-AGENTS) | [Español](es-AI-AGENTS) | [فارسی](fa-AI-AGENTS) | [Français](fr-AI-AGENTS) | [हिन्दी](hi-AI-AGENTS) | [Bahasa Indonesia](id-AI-AGENTS) | [Italiano](it-AI-AGENTS) | [日本語](ja-AI-AGENTS) | [한국어](ko-AI-AGENTS) | [Nederlands](nl-AI-AGENTS) | [Polski](pl-AI-AGENTS) | [Português](pt-AI-AGENTS) | [Русский](ru-AI-AGENTS) | [Svenska](sv-AI-AGENTS) | [ไทย](th-AI-AGENTS) | Türkçe | [Українська](uk-AI-AGENTS) | [Tiếng Việt](vi-AI-AGENTS) | [中文](zh-AI-AGENTS)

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

> **Languages:** [English](tr-AI-AGENTS) · [العربية](tr-AI-AGENTS) · [Čeština](tr-AI-AGENTS) · [Deutsch](tr-AI-AGENTS) · [Español](tr-AI-AGENTS) · [فارسی](tr-AI-AGENTS) · [Français](tr-AI-AGENTS) · [हिन्दी](tr-AI-AGENTS) · [Bahasa Indonesia](tr-AI-AGENTS) · [Italiano](tr-AI-AGENTS) · [日本語](tr-AI-AGENTS) · [한국어](tr-AI-AGENTS) · [Nederlands](tr-AI-AGENTS) · [Polski](tr-AI-AGENTS) · [Português](tr-AI-AGENTS) · [Русский](tr-AI-AGENTS) · [Svenska](tr-AI-AGENTS) · [ไทย](tr-AI-AGENTS) · Türkçe · [Українська](tr-AI-AGENTS) · [Tiếng Việt](tr-AI-AGENTS) · [中文](tr-AI-AGENTS)

---

# AI ajanları: denetim yüzeyi

COPG-VD, AI ve ajan katkıda bulunanları memnuniyetle karşılar ve tüm modül, WebUI'yi kazımadan başsız
olarak yönetilecek şekilde oluşturulmuştur. İki yüzey vardır ve root olarak çalışan bir ajan (WebUI'nin
yaptığı gibi) her ikisini de kullanır:

1. **Yapılandırma dosyası** `/data/adb/COPG-VD/COPG-VD.json` - tek doğruluk kaynağı. Her profil alanı ve
   her ayar burada bulunur, bu dosyayı okumak ve yazmak, modülün neyi sahtelediğini değiştirme
   biçiminizdir.
2. **Kabuk giriş noktası** `fingerprint-update.sh` - profilleri kontrol etmek, uygulamak ve getirmek
   için kararlı fiillere sahip tek bir betik.

## Yapılandırma dosyası

`/data/adb/COPG-VD/COPG-VD.json` düz bir JSON nesnesidir. Modül, onu enjekte edilen işlemlerden, kendi
sağladığı özel bir SELinux kuralı aracılığıyla okur, hiçbir kimlik bilgisi tutmaz. Birlikte gelen bir
örnek `module/COPG-VD.json.example` konumunda bulunur ve en yeni Google fabrika imajından her gün
yenilenir.

Bir ajanın uyması gereken kurallar:

- **Dizeler yalnızca çift tırnak kullanır**, JSON'daki gibi.
- **Her alan isteğe bağlıdır.** Sağlanmayan bir alan atlanır ve ROM'un kendi değeri korunur.
- Modülü yönlendiren üst düzey anahtarlar şunlardır: `scope_mode`, `scope_whitelist`, `scope_blacklist`,
  `motor_drm`, `drm_targets`, `global_fields`, `process_overrides`, `COPG-VD` nesnesi (Build alanları),
  bir `COPG-VD-Delete` listesi ve bir `COPG-VD-Settings` nesnesi (`resetprop`, `autoupdate`,
  `spoof_version`). [Yapılandırma referansı](tr-CONFIGURATION) her birini belgeler.
- `"spoof_version": "force"`, diskteki dosyadan geldiğinde reddedilir ve okunduğunda düşürülür, böylece
  eski bir yedeği geri yüklemek onu sessizce yeniden etkinleştiremez. Sürüm politikasını `force`
  değerini elle yazarak değil, ayarlar aracılığıyla belirleyin.
- Dosyayı düzenledikten sonra **`analyze`** çalıştırın (aşağıda): ayrıştırılamayan bir dosya, modülün
  **hiçbir şeyi** sahtelememesine neden olur ve bunu yalnızca logcat söyler.

Değiştirilen bir yapılandırma, bir sonraki işlem başlangıcında uygulamalara ulaşır. `resetprop` ile
iletilen özellikler yeniden başlatma olmadan yeniden uygulanabilir (`service.sh --props-only`), ancak
`android.os.Build.*` alanları zygote başladığında Zygisk kütüphanesi tarafından yazılır, bu nedenle
bunların uygulamalara ulaşması için **yeniden başlatma gereklidir**.

## Kabuk sözleşmesi

```
sh /data/adb/modules/COPG-VD/fingerprint-update.sh <verb> [arg]
```

Betik, insan tarafından okunabilir satırlar yazdırır, makine tarafından okunabilir olanlar `status:` ile
başlar. Çıkış kodu başarıda `0` ve başarısızlıkta sıfırdan farklıdır.

| Fiil | Ne yapar | Tipik çıktı |
|---|---|---|
| `check` | Yüklü profili en yeni upstream build ile karşılaştırır, hiçbir şey yazmaz. | `status: update-available` \| `status: up-to-date` \| `status: local-newer` \| `status: no-config` |
| `apply` | En yeni profili getirir ve yapılandırmaya birleştirir (yalnızca build alanları, diğer anahtarlarınız korunur). | `status: applied` \| `status: up-to-date` \| `status: local-newer` \| `status: analyze-red` \| `status: skipped-custom-device` \| `status: failed` |
| `analyze` | Yapılandırmayı olduğu haliyle denetler (ayrıştırma, sürüm ve ROM karşılaştırması, fingerprint tutarlılığı, bilinmeyen anahtarlar, tarihler, props). Bir rapor yazdırır, çıkış kodu red/warn bulgularını yansıtır. | bir metin raporu |
| `fetch-index` | İmzalı cihaz dizinini indirir ve doğrular, ardından yazdırır (`index.json`). | dizin JSON'u \| `status: sig-failed` \| `status: download-failed` |
| `fetch <path>` | Bir cihazın `build.prop` dosyasını indirir (dizinden gelen yol, örn. `pixel-9a/latest.prop`) ve build alanlarını yapılandırmaya yazar. | `status: fetched` \| `status: bad-path` \| `status: map-failed` \| `status: write-failed` |
| `sync-settings` | Durumu/yapılandırmayı eski düz yerleşimden `/data/adb/COPG-VD/` konumuna taşır. | - |
| `migrate` | Modül sürümleri arasında tek seferlik yapılandırma taşıma. | `status: migrated` \| `status: nothing-to-migrate` |
| `boot` | Önyükleme başına bir kez otomatik güncelleme, `service.sh` için tasarlanmıştır, etkileşimli kullanım için değil. | `update.status` yazar |

Her indirme, kullanılmadan önce doğrulanır (cihazdaki tek indirici, TLS'yi doğrulayamayan busybox
`wget`'tir) ve profil güncelleyicisi asla geriye gitmez: yüklü olandan daha eski bir upstream build
reddedilir. Besleme dizini ve her `.prop`, içerik okunmadan önce doğrulanan ayrı bir ed25519 imzası
taşır.

## Tipik ajan akışları

- **Profili taze tutun:** `check`. `status: update-available` ise `apply`. Ardından yeni `Build.*`
  değerlerinin uygulamalara ulaşması için yeniden başlatın.
- **Başka bir Pixel profiline geçin:** `fetch-index`, dizinden bir cihaz yolu seçin, `fetch <path>`,
  yapılandırmanın tutarlı olduğunu doğrulamak için `analyze` çalıştırın, ardından yeniden başlatın.
- **Kapsamı veya bir motoru değiştirin:** yapılandırma dosyasında `scope_mode` (veya bir motor anahtarı)
  düzenleyin, `analyze` çalıştırın, ardından özellik ile iletilen değişiklikler için `service.sh
  --props-only` çalıştırın veya Build alanları için yeniden başlatın.

## Güvenlik bariyerleri

- Yapılandırmayı değiştirmek veya bir profil uygulamak, hedeflenen her uygulamanın gördüğünü değiştirir;
  yazmadan önce, WebUI'nin yaptığı gibi niyeti doğrulayın.
- Gerçek bir tutarlılık korumasını asla gevşetmeyin: SDK her politika altında gerçek framework ile
  sınırlandırılır, üretici profilin geri kalanıyla uyumlu kalır ve farklı bir cihaza ait profil
  reddedilir. Bunlar bilinçlidir ve atlanmamalıdır.
- Yapılandırma, desteklenen yüzeydir. WebUI'nin kendisini kazımayın veya otomatikleştirmeyin.

<!-- doc-footer -->

---

> _Bu belgeler Claude (Anthropic) ile oluşturulmuş olup VD171 tarafından yürütülmektedir. Düzeltmeler ve iyileştirmeler memnuniyetle karşılanır, bkz. [CONTRIBUTING.md](tr-CONTRIBUTING)._
