**Languages:** [English](SECURITY) | [العربية](ar-SECURITY) | [Čeština](cs-SECURITY) | [Deutsch](de-SECURITY) | [Español](es-SECURITY) | [فارسی](fa-SECURITY) | [Français](fr-SECURITY) | [हिन्दी](hi-SECURITY) | [Bahasa Indonesia](id-SECURITY) | [Italiano](it-SECURITY) | 日本語 | [한국어](ko-SECURITY) | [Nederlands](nl-SECURITY) | [Polski](pl-SECURITY) | [Português](pt-SECURITY) | [Русский](ru-SECURITY) | [Svenska](sv-SECURITY) | [ไทย](th-SECURITY) | [Türkçe](tr-SECURITY) | [Українська](uk-SECURITY) | [Tiếng Việt](vi-SECURITY) | [中文](zh-SECURITY)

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

> **Languages:** [English](ja-SECURITY) · [العربية](ja-SECURITY) · [Čeština](ja-SECURITY) · [Deutsch](ja-SECURITY) · [Español](ja-SECURITY) · [فارسی](ja-SECURITY) · [Français](ja-SECURITY) · [हिन्दी](ja-SECURITY) · [Bahasa Indonesia](ja-SECURITY) · [Italiano](ja-SECURITY) · 日本語 · [한국어](ja-SECURITY) · [Nederlands](ja-SECURITY) · [Polski](ja-SECURITY) · [Português](ja-SECURITY) · [Русский](ja-SECURITY) · [Svenska](ja-SECURITY) · [ไทย](ja-SECURITY) · [Türkçe](ja-SECURITY) · [Українська](ja-SECURITY) · [Tiếng Việt](ja-SECURITY) · [中文](ja-SECURITY)

---

# セキュリティポリシー

COPG-VD は root として実行され、Zygisk を通じてアプリプロセスに注入されます。私たちはセキュリティを
真剣に受け止めています。

## 脆弱性の報告

- **サイト:** https://vd171.ru
- **サイト:** https://vd.priv8.ru
- **Issues:** https://github.com/VD171/COPG-VD/issues
- **GitHub:** [@VD171](https://github.com/VD171)
- **XDA-Developers:** [@VD171](https://xdaforums.com/m/vd171.4699873/)
- **XDA スレッド:** https://xdaforums.com/t/COPG-VD.4807698/
- **Telegram:** [@VD_Priv8](https://t.me/VD_Priv8)
- **Channel:** [@Priv8_VD](https://t.me/Priv8_VD)
- **Discord:** [@VD.Priv8](https://discord.com/users/1296831918989639721)
- **E-mail:** vd.priv8@pm.me

明確な説明と、可能であれば再現手順を含めてください。できるだけ早く対応し、ご希望であれば
あなたをクレジットします。

## スコープに関する注記

- 設定は `/data/adb/COPG-VD/COPG-VD.json` にあり、root のみが読めます。モジュールは、それ自身が
  同梱する専用の SELinux ルールを通じて、注入されたプロセスからそれを読みます、認証情報や
  パスフレーズは保持しません。
- スプーフィングフックはライブアプリに取り付けられ、null チェックされているため、不正なプロファイルは
  アプリをクラッシュさせる代わりに優雅に劣化します。
- オプションのプロファイル取得を除いて、**テレメトリもネットワークもありません**。その取得は
  [github.com/VictorGabriel7Dev/build.prop](https://github.com/VictorGabriel7Dev/build.prop)
  から HTTPS 経由で公開 Pixel プロファイルをダウンロードします。モジュール自身の同梱ダウンローダーを
  使用し、`PATH` の `curl`/`wget` ではありません。
- すべてのビルド済みバイナリとライブラリは、固定された公開 upstream まで追跡可能で、あなたが
  検査できるソースから CI でビルドされます。

<!-- doc-footer -->

---

> _このドキュメントは Claude (Anthropic) で生成され、VD171 によって保守されています。修正や改善を歓迎します。[CONTRIBUTING.md](ja-CONTRIBUTING) を参照してください。_
