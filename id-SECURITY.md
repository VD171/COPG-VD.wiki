**Languages:** [English](SECURITY) | [العربية](ar-SECURITY) | [Čeština](cs-SECURITY) | [Deutsch](de-SECURITY) | [Español](es-SECURITY) | [فارسی](fa-SECURITY) | [Français](fr-SECURITY) | [हिन्दी](hi-SECURITY) | Bahasa Indonesia | [Italiano](it-SECURITY) | [日本語](ja-SECURITY) | [한국어](ko-SECURITY) | [Nederlands](nl-SECURITY) | [Polski](pl-SECURITY) | [Português](pt-SECURITY) | [Русский](ru-SECURITY) | [Svenska](sv-SECURITY) | [ไทย](th-SECURITY) | [Türkçe](tr-SECURITY) | [Українська](uk-SECURITY) | [Tiếng Việt](vi-SECURITY) | [中文](zh-SECURITY)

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

> **Languages:** [English](id-SECURITY) · [العربية](id-SECURITY) · [Čeština](id-SECURITY) · [Deutsch](id-SECURITY) · [Español](id-SECURITY) · [فارسی](id-SECURITY) · [Français](id-SECURITY) · [हिन्दी](id-SECURITY) · Bahasa Indonesia · [Italiano](id-SECURITY) · [日本語](id-SECURITY) · [한국어](id-SECURITY) · [Nederlands](id-SECURITY) · [Polski](id-SECURITY) · [Português](id-SECURITY) · [Русский](id-SECURITY) · [Svenska](id-SECURITY) · [ไทย](id-SECURITY) · [Türkçe](id-SECURITY) · [Українська](id-SECURITY) · [Tiếng Việt](id-SECURITY) · [中文](id-SECURITY)

---

# Kebijakan Keamanan

COPG-VD berjalan sebagai root dan disuntikkan ke proses aplikasi melalui Zygisk. Kami
menanggapi keamanan dengan serius.

## Melaporkan kerentanan

- **Situs:** https://vd171.ru
- **Situs:** https://vd.priv8.ru
- **Issues:** https://github.com/VD171/COPG-VD/issues
- **GitHub:** [@VD171](https://github.com/VD171)
- **XDA-Developers:** [@VD171](https://xdaforums.com/m/vd171.4699873/)
- **Thread XDA:** https://xdaforums.com/t/COPG-VD.4807698/
- **Telegram:** [@VD_Priv8](https://t.me/VD_Priv8)
- **Channel:** [@Priv8_VD](https://t.me/Priv8_VD)
- **Discord:** [@VD.Priv8](https://discord.com/users/1296831918989639721)
- **E-mail:** vd.priv8@pm.me

Sertakan deskripsi yang jelas dan, jika memungkinkan, langkah-langkah untuk mereproduksi. Kami
akan merespons secepat mungkin dan memberi Anda kredit jika Anda mau.

## Catatan scope

- Konfigurasi berada di `/data/adb/COPG-VD/COPG-VD.json`, hanya dapat dibaca oleh root. Modul
  membacanya dari proses yang disuntikkan melalui aturan SELinux khusus yang disertakannya
  sendiri, ia tidak menyimpan kredensial atau frasa sandi.
- Hook spoofing ditempelkan ke aplikasi yang aktif dan null-checked sehingga profil yang
  salah bentuk menurun dengan anggun alih-alih membuat aplikasi crash.
- Tidak ada **telemetri dan tidak ada jaringan** kecuali pengambilan profil opsional, yang
  mengunduh profil Pixel publik melalui HTTPS dari
  [github.com/VictorGabriel7Dev/build.prop](https://github.com/VictorGabriel7Dev/build.prop)
  menggunakan downloader bawaan modul sendiri, bukan `curl`/`wget` dari `PATH`.
- Setiap biner dan library prebuilt dapat ditelusuri ke upstream publik yang dipin dan
  dibangun di CI dari sumber yang dapat Anda periksa.

<!-- doc-footer -->

---

> _Dokumentasi ini dibuat dengan Claude (Anthropic) dan dikelola oleh VD171. Koreksi dan perbaikan dipersilakan, lihat [CONTRIBUTING.md](id-CONTRIBUTING)._
