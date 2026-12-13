<p align="center"><img src="docs/assets/banner.svg" alt="MC SNIPER" width="100%" /></p>

<p align="center">
  <a href="https://github.com/notanlee/mc-sniper/releases/latest"><img src="https://img.shields.io/badge/Release-v1.2.0-ef4444?style=for-the-badge&labelColor=000000" alt="Release v1.2.0" /></a>
  <img src="https://img.shields.io/badge/Platform-Windows-ffffff?style=for-the-badge&labelColor=000000" alt="Platform Windows" />
  <a href="https://notanlee.github.io/mc-sniper/"><img src="https://img.shields.io/badge/Website-Live-ef4444?style=for-the-badge&labelColor=000000" alt="Website" /></a>
  <a href="#b%E1%BA%A3ng-gi%C3%A1"><img src="https://img.shields.io/badge/License-Key_Required-dc2626?style=for-the-badge&labelColor=000000" alt="Cần License Key" /></a>
  <a href="README.md"><img src="https://img.shields.io/badge/Language-English-1f1f1f?style=for-the-badge&labelColor=000000" alt="English" /></a>
</p>

<p align="center">
  Công cụ tìm kiếm username đa nền tảng (Minecraft, TikTok, Discord) tốc độ cao với 8 chế độ tìm kiếm (3C &amp; 4C), engine tối ưu proxy ~200+ checks/giây, giao diện terminal chia đôi trực tiếp, tự động lưu file và thông báo qua Discord.
</p>

> [!IMPORTANT]
> Bản thân công cụ (tool) sẽ **không phát hành phiên bản tiếng Việt** — tuy nhiên, nếu bạn có nhu cầu sử dụng bản tiếng Việt, hãy [liên hệ mình](#li%C3%AAn-h%E1%BB%87) trực tiếp.

---

## Giao diện & Video Demo

### Ảnh chụp giao diện (Phiên bản hiện tại `v1.2.0`)

#### Control Center (Trung tâm điều khiển)
<p align="center"><img src="docs/assets/control-center.svg" alt="MC SNIPER Control Center" width="100%" /></p>

#### Tìm kiếm chia đôi trực tiếp (Live Split-Pane)
<p align="center"><img src="docs/assets/split-pane.svg" alt="MC SNIPER Live Split-Pane Search" width="100%" /></p>

#### Quản lý Proxy & Benchmark (Proxy Manager)
<p align="center"><img src="docs/assets/proxy-manager.svg" alt="MC SNIPER Proxy Manager" width="100%" /></p>

#### Tạo danh sách tên hàng loạt (Batch Generator)
<p align="center"><img src="docs/assets/generator.svg" alt="MC SNIPER Batch Generator" width="100%" /></p>

#### Cài đặt & Discord Webhook (Settings)
<p align="center"><img src="docs/assets/settings.svg" alt="MC SNIPER Settings" width="100%" /></p>

### Video Demo (Bản nguyên mẫu)

> [!NOTE]
> Video dưới đây chỉ là **phiên bản đầu tiên (prototype)** của MC SNIPER để bạn tham khảo cách công cụ hoạt động. Phiên bản chính thức hiện tại (`v1.2.0`) đã được nâng cấp giao diện như trong các ảnh chụp màn hình ở trên.

<p align="center"><a href="https://notanlee.github.io/mc-sniper/assets/prototype-demo.mp4"><img src="docs/assets/prototype-demo.gif" alt="MC SNIPER Prototype Demo" width="100%" /></a></p>

<p align="center"><a href="https://notanlee.github.io/mc-sniper/assets/prototype-demo.mp4"><img src="https://img.shields.io/badge/Xem_Video_HD_Đầy_Đủ-MP4-ef4444?style=for-the-badge&labelColor=000000" alt="Xem Video HD" /></a></p>

## Tính năng

- **8 Chế độ tìm kiếm (3C & 4C)** — Săn username qua 2 nhóm cấu trúc: **3C** (`3c`, `3l`, `semi-3c`, `semi-3l`) và **4C** (`4c`, `4l`, `semi-4c`, `semi-4l`) với bộ sinh Feistel O(1).
- **Tìm kiếm đa nền tảng** — Kiểm tra username trên **Minecraft**, **TikTok** và **Discord** ngay trong Control Center hoặc CLI.
- **Engine tốc độ cao (~200+ checks/giây với proxy)** — Connection pool bền vững, giới hạn tốc độ theo proxy và xác minh đa tầng rút gọn sớm.
- **Giao diện Terminal chia đôi & Hiển thị hạn License** — Control Center hiển thị ngày hết hạn / đếm ngược license (`Lifetime` hoặc `YYYY-MM-DD (Xd Yh left)`), bảng chọn 3C/4C & nền tảng gọn gàng cùng giao diện 2 cột thời gian thực.
- **Tự động lưu file** — Các username còn trống được tự động lưu ngay vào máy ngay khi tìm thấy.
- **Hỗ trợ Proxy** — Tích hợp quản lý HTTP/SOCKS5 proxy và benchmark trực tiếp giúp chạy mượt mà với tốc độ cao.
- **Thông báo Discord (tùy chọn)** — Nhận thông báo tức thì trong kênh Discord mỗi khi tìm thấy username còn trống.

## Tải xuống (Releases)

Tải phiên bản Windows mới nhất từ GitHub:

- [Phiên bản mới nhất (`v1.2.0`)](https://github.com/notanlee/mc-sniper/releases/latest)

## Bảng giá

> [!IMPORTANT]
> Bạn cần có **license key** để sử dụng MC SNIPER. Bảng giá cập nhật cho license tool và username lẻ được đăng trực tiếp tại máy chủ Discord chính thức — hãy tham gia **[MC SNIPER Discord Server](https://discord.gg/RrvxR7kngx)** hoặc liên hệ **@notanlee** (xem mục [Liên hệ](#li%C3%AAn-h%E1%BB%87) bên dưới) để xem giá mới nhất.

### Phương thức thanh toán

- **Việt Nam:** Chuyển khoản ngân hàng (**VietQR**) và **ZaloPay**.
- **Quốc tế:** Sử dụng ứng dụng **LocalPay** (có sẵn trên **Apple App Store** và **Google Play Store**), cho phép người dùng quốc tế thanh toán mã QR Việt Nam (**VietQR**) mà không cần tài khoản ngân hàng Việt Nam.

> [!TIP]
> **Cách thanh toán quốc tế qua LocalPay:**
> 1. Tải **LocalPay** từ Apple App Store hoặc Google Play Store và tạo ví.
> 2. Nạp số dư vào ví trong ứng dụng (ví dụ: stablecoin USDT/USDC mạng Solana hoặc các phương thức nạp được hỗ trợ trong ứng dụng).
> 3. Tham gia **[MC SNIPER Discord Server](https://discord.gg/RrvxR7kngx)** hoặc liên hệ **@notanlee** (Discord `notanlee`, TikTok `@notanlee1`, hoặc Email `realanlee1@gmail.com`) kèm gói/tên bạn muốn mua để nhận mã VietQR.
> 4. Mở LocalPay và quét mã VietQR — ứng dụng sẽ tự động quy đổi số dư và thanh toán bằng VND.
> 5. Gửi xác nhận giao dịch để nhận license key hoặc username của bạn.

## Pháp lý

- [Điều khoản dịch vụ (Terms of Service)](TERMS.md) ([Web](https://notanlee.github.io/mc-sniper/tos.html))
- [Chính sách quyền riêng tư (Privacy Policy)](PRIVACY.md) ([Web](https://notanlee.github.io/mc-sniper/privacy.html))

## Liên hệ

- **TikTok:** [@notanlee1](https://www.tiktok.com/@notanlee1)
- **GitHub:** [@notanlee](https://github.com/notanlee)
- **Discord Server:** [discord.gg/RrvxR7kngx](https://discord.gg/RrvxR7kngx)
- **Discord:** `notanlee`
- **Email:** `realanlee1@gmail.com`

---

*MC SNIPER là một tiện ích độc lập và không liên kết, không được tài trợ hay chứng thực bởi Microsoft hoặc chủ sở hữu thương hiệu Minecraft.*
