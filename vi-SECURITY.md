**Languages:** [English](SECURITY) | [العربية](ar-SECURITY) | [Čeština](cs-SECURITY) | [Deutsch](de-SECURITY) | [Español](es-SECURITY) | [فارسی](fa-SECURITY) | [Français](fr-SECURITY) | [हिन्दी](hi-SECURITY) | [Bahasa Indonesia](id-SECURITY) | [Italiano](it-SECURITY) | [日本語](ja-SECURITY) | [한국어](ko-SECURITY) | [Nederlands](nl-SECURITY) | [Polski](pl-SECURITY) | [Português](pt-SECURITY) | [Русский](ru-SECURITY) | [Svenska](sv-SECURITY) | [ไทย](th-SECURITY) | [Türkçe](tr-SECURITY) | [Українська](uk-SECURITY) | Tiếng Việt | [中文](zh-SECURITY)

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

> **Languages:** [English](vi-SECURITY) · [العربية](vi-SECURITY) · [Čeština](vi-SECURITY) · [Deutsch](vi-SECURITY) · [Español](vi-SECURITY) · [فارسی](vi-SECURITY) · [Français](vi-SECURITY) · [हिन्दी](vi-SECURITY) · [Bahasa Indonesia](vi-SECURITY) · [Italiano](vi-SECURITY) · [日本語](vi-SECURITY) · [한국어](vi-SECURITY) · [Nederlands](vi-SECURITY) · [Polski](vi-SECURITY) · [Português](vi-SECURITY) · [Русский](vi-SECURITY) · [Svenska](vi-SECURITY) · [ไทย](vi-SECURITY) · [Türkçe](vi-SECURITY) · [Українська](vi-SECURITY) · Tiếng Việt · [中文](vi-SECURITY)

---

# Chính sách bảo mật

COPG-VD chạy với quyền root và được tiêm vào các tiến trình ứng dụng thông qua Zygisk. Chúng
tôi xem trọng vấn đề bảo mật.

## Báo cáo một lỗ hổng

- **Trang web:** https://vd171.ru
- **Trang web:** https://vd.priv8.ru
- **Issues:** https://github.com/VD171/COPG-VD/issues
- **GitHub:** [@VD171](https://github.com/VD171)
- **XDA-Developers:** [@VD171](https://xdaforums.com/m/vd171.4699873/)
- **Chủ đề XDA:** https://xdaforums.com/t/COPG-VD.4807698/
- **Telegram:** [@VD_Priv8](https://t.me/VD_Priv8)
- **Channel:** [@Priv8_VD](https://t.me/Priv8_VD)
- **Discord:** [@VD.Priv8](https://discord.com/users/1296831918989639721)
- **E-mail:** vd.priv8@pm.me

Hãy kèm theo một mô tả rõ ràng và, nếu có thể, các bước để tái hiện. Chúng tôi sẽ phản hồi
sớm nhất có thể và ghi nhận công lao của bạn nếu bạn muốn.

## Ghi chú về phạm vi

- Cấu hình nằm tại `/data/adb/COPG-VD/COPG-VD.json`, chỉ root mới đọc được. Mô-đun đọc nó từ tiến
  trình được tiêm thông qua một quy tắc SELinux chuyên dụng mà chính nó đi kèm, nó không giữ
  thông tin xác thực (credential) hay cụm mật khẩu nào.
- Các hook giả mạo được gắn vào các ứng dụng đang chạy và được kiểm tra null để một hồ sơ
  sai định dạng suy giảm nhẹ nhàng thay vì làm sập ứng dụng.
- **Không có telemetry và không có mạng** ngoại trừ việc tải hồ sơ tùy chọn, vốn tải xuống
  một hồ sơ Pixel công khai qua HTTPS từ
  [github.com/VictorGabriel7Dev/build.prop](https://github.com/VictorGabriel7Dev/build.prop)
  bằng trình tải xuống đi kèm của riêng mô-đun, không phải một `curl`/`wget` từ `PATH`.
- Mọi tệp nhị phân và thư viện được biên dịch sẵn đều có thể truy nguyên về một thượng nguồn
  (upstream) công khai được ghim, và được build trong CI từ mã nguồn mà bạn có thể kiểm tra.

<!-- doc-footer -->

---

> _Tài liệu này được tạo bằng Claude (Anthropic) và được duy trì bởi VD171. Chúng tôi hoan nghênh các chỉnh sửa và cải tiến, xem [CONTRIBUTING.md](vi-CONTRIBUTING)._
