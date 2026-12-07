**Languages:** [English](CONTRIBUTING) | [العربية](ar-CONTRIBUTING) | [Čeština](cs-CONTRIBUTING) | [Deutsch](de-CONTRIBUTING) | [Español](es-CONTRIBUTING) | [فارسی](fa-CONTRIBUTING) | [Français](fr-CONTRIBUTING) | [हिन्दी](hi-CONTRIBUTING) | [Bahasa Indonesia](id-CONTRIBUTING) | [Italiano](it-CONTRIBUTING) | 日本語 | [한국어](ko-CONTRIBUTING) | [Nederlands](nl-CONTRIBUTING) | [Polski](pl-CONTRIBUTING) | [Português](pt-CONTRIBUTING) | [Русский](ru-CONTRIBUTING) | [Svenska](sv-CONTRIBUTING) | [ไทย](th-CONTRIBUTING) | [Türkçe](tr-CONTRIBUTING) | [Українська](uk-CONTRIBUTING) | [Tiếng Việt](vi-CONTRIBUTING) | [中文](zh-CONTRIBUTING)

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

> **Languages:** [English](ja-CONTRIBUTING) · [العربية](ja-CONTRIBUTING) · [Čeština](ja-CONTRIBUTING) · [Deutsch](ja-CONTRIBUTING) · [Español](ja-CONTRIBUTING) · [فارسی](ja-CONTRIBUTING) · [Français](ja-CONTRIBUTING) · [हिन्दी](ja-CONTRIBUTING) · [Bahasa Indonesia](ja-CONTRIBUTING) · [Italiano](ja-CONTRIBUTING) · 日本語 · [한국어](ja-CONTRIBUTING) · [Nederlands](ja-CONTRIBUTING) · [Polski](ja-CONTRIBUTING) · [Português](ja-CONTRIBUTING) · [Русский](ja-CONTRIBUTING) · [Svenska](ja-CONTRIBUTING) · [ไทย](ja-CONTRIBUTING) · [Türkçe](ja-CONTRIBUTING) · [Українська](ja-CONTRIBUTING) · [Tiếng Việt](ja-CONTRIBUTING) · [中文](ja-CONTRIBUTING)

---

# COPG-VD への貢献

手伝ってくれてありがとう! COPG-VD は貢献しやすいことを目指しています。このガイドは、
物事がどこにあるか、そして私たちが従う少数の慣習を伝えます。

## 一目で分かるプロジェクト

COPG-VD は **Zygisk デバイススプーファー** です: デバイスの fingerprint と build を書き換えるために
アプリプロセスに注入される小さなネイティブライブラリと、それを操作するバニラ JS の WebUI です。
COPG(AlirezaParsi による)のフォークで、VD171 が GNU AGPL-3.0-or-later ライセンスのもとで保守しています。
[ARCHITECTURE.md](ja-ARCHITECTURE) と [FILE-STRUCTURE.md](ja-FILE-STRUCTURE) を参照してください。

デフォルトでは Zygisk を通じてスプーフを Google Play スタックに限定するため、PlayIntegrityFix より
軽量でより堅牢な代替手段です。

## AI 貢献者を歓迎します

AI アシスタントとエージェントは、ここでは後付けではなく、一流の貢献者です。

- プロジェクトは読みやすいように作られています: 設定は単一の JSON ファイル
  (`/data/adb/COPG-VD/COPG-VD.json`、[CONFIGURATION.md](ja-CONFIGURATION) に文書化)、
  エンジンは小さく自己完結的で、レイアウトは [FILE-STRUCTURE.md](ja-FILE-STRUCTURE) にあります。
- AI 支援によるパッチは、他のものと同じ条件でレビューされ受け入れられます: 誰が(または何が)
  書いたかではなく、正確さ、明瞭さ、そして下記の慣習によって。
- 全員に同じ基準: 本物の機能は決して弱められず、スプーフは一貫性を保ち、秘密のものや
  デバイス固有のものは何もリポジトリに入りません([.gitignore](https://github.com/VD171/COPG-VD/blob/main/.gitignore) を参照)。

## 開発セットアップ

- テストには Zygisk(KernelSU、APatch または Magisk)を備えた root 化されたデバイスまたはエミュレーターが必要です。
- NDK(r29)と CMake で ABI ごとにネイティブライブラリをビルドします: 正確なコマンドについては
  [`.github/workflows/COPG-VD.yml`](https://github.com/VD171/COPG-VD/blob/main/.github/workflows/COPG-VD.yml) の `Build zygisk
  libraries` ステップを参照してください。CI はあなたのために 3 つの ABI すべてをビルドします。
- フラッシュ可能な zip をビルドします: ビルドされた `libspoof.so` を `module/zygisk/<abi>.so` にコピーし、
  次に `cd module && zip -r9 ../COPG-VD-dev.zip .` してフラッシュします。
- WebUI は `module/webroot/` です(root マネージャーから開きます)。スプーフィングロジックは
  `zygisk/spoof_module.cpp` です、プロファイル取得は `module/fingerprint-update.sh` です。

## 慣習

- **すべてのモジュールソースファイル**(`.cpp`、`.sh`、`.js`、`.css`、`.html`)はプロジェクトの
  バナーヘッダーで始まります(既存のファイルからコピーしてください)。`.github/` 以下のツーリングは
  代わりに短いコメントを使用します。
- **コードとコメントは英語で。** コメントは最小限に、必要な場所だけにしてください。
- **em-dash や en-dash は使わない**、常に単純なハイフン `-` を使用してください。
- WebUI は **バニラ JS**(1 つの `scripts.js`)です、フレームワークはありません。
- 本物の機能を **決して弱めない**: スプーフを一貫させ、フックが取り付けられているアプリを
  クラッシュさせないでください(意図的に null チェックされています)。

## 国際化(i18n)

- UI 文字列は `module/webroot/lang/` にあります。英語が正規のフォールバック
  (`en.js` + `en.json`)です、他の 20 言語は `<code>.json` です。
- 文字列を追加または変更するには: `en.js` **と** `en.json` を編集し、次にすべての
  `<code>.json` を更新します。可視ラベルに触れることは、**すべての**言語ファイルと
  **すべての** `README.<code>.md` を更新することを意味します。
- 翻訳はプレーンな JSON です: 素晴らしい最初の貢献です。

## コミットと PR

- PR を集中させてください。何をなぜかを説明してください。
- コミットにサインオフしてください(DCO): `git commit -s`(`Signed-off-by:` を追加)。
- CI はグリーンのままである必要があります。レビューでは親切に: [CODE_OF_CONDUCT.md](ja-CODE_OF_CONDUCT) を参照してください。

## 良い最初の issue

`good first issue` と `help wanted` ラベルを探してください。翻訳、ドキュメント、新しい
Pixel プロファイルはすべて素晴らしい出発点です。

<!-- doc-footer -->

---

> _このドキュメントは Claude (Anthropic) で生成され、VD171 によって保守されています。修正や改善を歓迎します。[CONTRIBUTING.md](ja-CONTRIBUTING) を参照してください。_
