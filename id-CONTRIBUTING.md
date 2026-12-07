**Languages:** [English](CONTRIBUTING) | [العربية](ar-CONTRIBUTING) | [Čeština](cs-CONTRIBUTING) | [Deutsch](de-CONTRIBUTING) | [Español](es-CONTRIBUTING) | [فارسی](fa-CONTRIBUTING) | [Français](fr-CONTRIBUTING) | [हिन्दी](hi-CONTRIBUTING) | Bahasa Indonesia | [Italiano](it-CONTRIBUTING) | [日本語](ja-CONTRIBUTING) | [한국어](ko-CONTRIBUTING) | [Nederlands](nl-CONTRIBUTING) | [Polski](pl-CONTRIBUTING) | [Português](pt-CONTRIBUTING) | [Русский](ru-CONTRIBUTING) | [Svenska](sv-CONTRIBUTING) | [ไทย](th-CONTRIBUTING) | [Türkçe](tr-CONTRIBUTING) | [Українська](uk-CONTRIBUTING) | [Tiếng Việt](vi-CONTRIBUTING) | [中文](zh-CONTRIBUTING)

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

> **Languages:** [English](id-CONTRIBUTING) · [العربية](id-CONTRIBUTING) · [Čeština](id-CONTRIBUTING) · [Deutsch](id-CONTRIBUTING) · [Español](id-CONTRIBUTING) · [فارسی](id-CONTRIBUTING) · [Français](id-CONTRIBUTING) · [हिन्दी](id-CONTRIBUTING) · Bahasa Indonesia · [Italiano](id-CONTRIBUTING) · [日本語](id-CONTRIBUTING) · [한국어](id-CONTRIBUTING) · [Nederlands](id-CONTRIBUTING) · [Polski](id-CONTRIBUTING) · [Português](id-CONTRIBUTING) · [Русский](id-CONTRIBUTING) · [Svenska](id-CONTRIBUTING) · [ไทย](id-CONTRIBUTING) · [Türkçe](id-CONTRIBUTING) · [Українська](id-CONTRIBUTING) · [Tiếng Việt](id-CONTRIBUTING) · [中文](id-CONTRIBUTING)

---

# Berkontribusi ke COPG-VD

Terima kasih telah membantu! COPG-VD dimaksudkan agar mudah untuk dikontribusikan. Panduan ini
memberi tahu Anda di mana segala sesuatu berada dan beberapa konvensi yang kami ikuti.

## Proyek sekilas

COPG-VD adalah **spoofer perangkat Zygisk**: sebuah library native kecil yang disuntikkan ke
proses aplikasi untuk menulis ulang fingerprint dan build perangkat, ditambah WebUI
vanilla-JS untuk mengendalikannya. Ini adalah fork dari COPG (oleh AlirezaParsi), dikelola
oleh VD171 di bawah lisensi GNU AGPL-3.0-or-later. Lihat [ARCHITECTURE.md](id-ARCHITECTURE) dan
[FILE-STRUCTURE.md](id-FILE-STRUCTURE).

Secara default ia membatasi spoof ke stack Google Play melalui Zygisk, sehingga menjadi
alternatif yang lebih ringan dan lebih tangguh daripada PlayIntegrityFix.

## Kontributor AI dipersilakan

Asisten dan agen AI di sini adalah kontributor kelas satu, bukan sekadar pelengkap.

- Proyek ini dibuat agar mudah dibaca: konfigurasinya adalah satu file JSON
  (`/data/adb/COPG-VD/COPG-VD.json`, didokumentasikan di [CONFIGURATION.md](id-CONFIGURATION)),
  mesin-mesinnya kecil dan mandiri, dan tata letaknya ada di [FILE-STRUCTURE.md](id-FILE-STRUCTURE).
- Patch yang dibantu AI ditinjau dan diterima dengan ketentuan yang sama seperti lainnya -
  berdasarkan kebenaran, kejelasan, dan konvensi di bawah ini, bukan berdasarkan siapa (atau
  apa) yang menulisnya.
- Standar yang sama untuk semua: fitur yang nyata tidak pernah dilemahkan, spoof tetap
  koheren, dan tidak ada yang rahasia atau spesifik perangkat yang masuk ke repositori (lihat
  [.gitignore](https://github.com/VD171/COPG-VD/blob/main/.gitignore)).

## Penyiapan dev

- Anda memerlukan perangkat atau emulator yang di-root dengan Zygisk (KernelSU, APatch atau
  Magisk) untuk menguji.
- Bangun library native per ABI dengan NDK (r29) dan CMake: lihat langkah `Build zygisk
  libraries` di [`.github/workflows/COPG-VD.yml`](https://github.com/VD171/COPG-VD/blob/main/.github/workflows/COPG-VD.yml) untuk
  perintah yang tepat. CI membangun ketiga ABI untuk Anda.
- Bangun zip yang dapat di-flash: salin `libspoof.so` yang sudah dibangun ke
  `module/zygisk/<abi>.so`, lalu `cd module && zip -r9 ../COPG-VD-dev.zip .` dan flash.
- WebUI adalah `module/webroot/` (buka dari root manager). Logika spoofing ada di
  `zygisk/spoof_module.cpp`, pengambil profil adalah `module/fingerprint-update.sh`.

## Konvensi

- **Setiap file sumber modul** (`.cpp`, `.sh`, `.js`, `.css`, `.html`) dimulai dengan header
  banner proyek (salin dari file mana pun yang sudah ada). Perkakas di bawah `.github/`
  menggunakan komentar pendek sebagai gantinya.
- **Kode dan komentar dalam bahasa Inggris.** Jaga komentar tetap minimal dan hanya di tempat
  yang diperlukan.
- **Tanpa em-dash atau en-dash**, selalu gunakan hyphen biasa `-`.
- WebUI adalah **vanilla JS** (satu `scripts.js`), tanpa framework.
- **Jangan pernah melemahkan** fitur yang nyata: jaga spoof tetap koheren, dan jangan membuat
  hook membuat aplikasi yang mereka tempeli crash (mereka null-checked dengan sengaja).

## Internasionalisasi (i18n)

- String UI berada di `module/webroot/lang/`. Bahasa Inggris adalah fallback kanonik
  (`en.js` + `en.json`), 20 bahasa lainnya adalah `<code>.json`.
- Untuk menambah atau mengubah string: edit `en.js` **dan** `en.json`, lalu perbarui setiap
  `<code>.json`. Menyentuh label yang terlihat berarti memperbarui **semua** file bahasa dan
  **semua** `README.<code>.md`.
- Terjemahan adalah JSON biasa: kontribusi pertama yang bagus.

## Commit & PR

- Jaga PR tetap fokus. Jelaskan apa dan mengapa.
- Sign off commit Anda (DCO): `git commit -s` (menambahkan `Signed-off-by:`).
- CI harus tetap hijau. Bersikaplah baik dalam review: lihat [CODE_OF_CONDUCT.md](id-CODE_OF_CONDUCT).

## Good first issues

Cari label `good first issue` dan `help wanted`. Terjemahan, dokumentasi, dan profil Pixel
baru semuanya merupakan titik awal yang bagus.

<!-- doc-footer -->

---

> _Dokumentasi ini dibuat dengan Claude (Anthropic) dan dikelola oleh VD171. Koreksi dan perbaikan dipersilakan, lihat [CONTRIBUTING.md](id-CONTRIBUTING)._
