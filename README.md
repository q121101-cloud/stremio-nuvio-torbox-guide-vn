# Hướng dẫn cấu hình Stremio & Nuvio Player 4K tiếng Việt (Tương thích TorBox)

Tài liệu kỹ thuật độc lập do **Q-1208 Dev** biên soạn, hướng dẫn từng bước cách cấu hình addon JSON cho **Stremio** và **Nuvio Player** tương thích hệ sinh thái **TorBox** tại Việt Nam (Android Box / Google TV, điện thoại, macOS, Windows).

> **Tuyên bố độc lập (Disclaimer):** Đây là tài liệu và dịch vụ cấu hình addon bên thứ ba độc lập — **KHÔNG trực thuộc, không được tài trợ, chứng thực hay ủy quyền bởi TorBox (`torbox.app`)**, Stremio hay Nuvio.

---

## Mục lục

- [1. Tổng quan & Kiến trúc không cần cài file lạ](#1-tổng-quan--kiến-trúc-không-cần-cài-file-lạ)
- [2. Hướng dẫn thiết lập nhanh 4 bước](#2-hướng-dẫn-thiết-lập-nhanh-4-bước)
- [3. Tối ưu cho Android Box TV & mạng gia đình](#3-tối-ưu-cho-android-box-tv--mạng-gia-đình)
- [4. Bảo mật Dual-Mode BYOK (Bring Your Own Key)](#4-bảo-mật-dual-mode-byok-bring-your-own-key)
- [5. Tham khảo gói tương thích & Hỗ trợ VietQR](#5-tham-khảo-gói-tương-thích--hỗ-trợ-vietqr)
- [6. Câu hỏi thường gặp (FAQ)](#6-câu-hỏi-thường-gặp-faq)

---

## 1. Tổng quan & Kiến trúc không cần cài file lạ

- **Chỉ dùng cấu hình JSON chuẩn Addon:** Cài trực tiếp trong ứng dụng chính chủ **Stremio** hoặc **Nuvio Player** — không yêu cầu tải hay cài đặt tệp `.exe` / `.apk` từ website ngoài.
- **Tối ưu trải nghiệm tiếng Việt:** Hỗ trợ bộ lọc chất lượng (4K / 1080p / dung lượng), ưu tiên thuyết minh / phụ đề tiếng Việt và đồng bộ phụ đề tự động (**AutoSync 2 tầng**) trên Nuvio.
- **Tài liệu hướng dẫn đầy đủ (có hình minh họa):**
  👉 [Hướng dẫn cài TorBox & Addon Stremio / Nuvio 4K tiếng Việt](https://torbox.q-1208.fun/huong-dan)

---

## 2. Hướng dẫn thiết lập nhanh 4 bước

1. **Chuẩn bị gói / khóa tương thích:**
   - Nếu đã có sẵn khóa TorBox chính chủ, dùng chế độ BYOK (xem mục 4).
   - Nếu cần giải pháp trọn gói thanh toán nội địa bằng VietQR tại Việt Nam, xem [Bảng giá gói tương thích TorBox Việt Nam](https://torbox.q-1208.fun/mua-torbox-viet-nam).
2. **Tùy chỉnh bộ lọc cá nhân:**
   - Chọn độ phân giải ưu tiên (`2160p 4K`, `1080p FHD`).
   - Giới hạn dung lượng file theo tốc độ Wi-Fi / RAM của TV Box.
   - Bật ngôn ngữ âm thanh & phụ đề tiếng Việt cùng các tracker phim châu Á / quốc tế phù hợp.
3. **Thêm addon vào ứng dụng:**
   - **Stremio:** Mở mục `Addons → Add Addon`, dán URL cấu hình JSON riêng; addon sẽ tự đồng bộ giữa PC/điện thoại và Smart TV cùng tài khoản.
   - **Nuvio Player:** Mở mục quản lý nguồn / addon, dán URL cấu hình JSON và bật tùy chọn phụ đề AutoSync tiếng Việt.
4. **Kiểm tra phát thử:**
   - Chọn một phim 4K hoặc 1080p phổ biến để kiểm tra tốc độ tải, âm thanh và mốc phụ đề trên thiết bị của bạn.

---

## 3. Tối ưu cho Android Box TV & mạng gia đình

| Tình huống thường gặp | Khuyến nghị cấu hình |
| :--- | :--- |
| Box TV RAM thấp hoặc Wi-Fi 2.4GHz yếu | Loại trừ các bản `4K Remux` dung lượng lớn, ưu tiên `1080p FHD` hoặc `4K WEB-DL` gọn nhẹ. |
| Danh sách nguồn quá dài khi bấm bằng remote | Giới hạn số lượng kết quả mỗi nhóm độ phân giải và sắp xếp ưu tiên luồng tốc độ cao. |
| Phụ đề tiếng Việt bị lệch mốc thời gian | Bật **AutoSync 2 tầng** trên Nuvio Player hoặc chọn nguồn phụ đề khớp bản phát (`WEB-DL`/`BluRay`). |
| Xem nhiều phim bộ Hàn, Trung, Nhật, Anime | Kích hoạt nhóm tracker châu Á trong trang cấu hình trước khi tạo URL JSON. |

---

## 4. Bảo mật Dual-Mode BYOK (Bring Your Own Key)

Không bao giờ dán trực tiếp `TORBOX_API_KEY` vào các biểu mẫu mua hàng công khai. Nên tách riêng bước bảo mật theo một trong 2 mô hình:

- **Zero-Leak Self-Hosted Bridge (`torbox-bridge-client`):** Triển khai Worker gọn nhẹ trên tài khoản Cloudflare cá nhân để API Key không bao giờ rời khỏi Worker của bạn.
- **Hosted BYOK:** Cấu hình sau khi đăng nhập cổng quản trị riêng với mã hóa `AES-256-GCM` và tùy chọn xóa khóa 1 chạm.

Chi tiết kiến trúc bảo mật: [Bảo mật & Quyền riêng tư — Q-1208 Dev](https://torbox.q-1208.fun/security)

---

## 5. Tham khảo gói tương thích & Hỗ trợ VietQR

Trang tổng hợp dịch vụ độc lập (tương thích Stremio, Nuvio & TorBox Pro 80Gbps / Usenet 4K) với thanh toán chuyển khoản VietQR tự động 24/7 và chính sách hoàn tiền minh bạch 100% trong 24–48 giờ nếu lỗi dịch vụ:

- **Trang chủ cửa hàng:** [https://torbox.q-1208.fun/](https://torbox.q-1208.fun/)
- **Bảng giá chi tiết tại Việt Nam:** [https://torbox.q-1208.fun/mua-torbox-viet-nam](https://torbox.q-1208.fun/mua-torbox-viet-nam)
- **Hướng dẫn cài đặt A–Z:** [https://torbox.q-1208.fun/huong-dan](https://torbox.q-1208.fun/huong-dan)
- **Câu hỏi thường gặp (FAQ):** [https://torbox.q-1208.fun/cau-hoi-thuong-gap](https://torbox.q-1208.fun/cau-hoi-thuong-gap)

---

## 6. Câu hỏi thường gặp (FAQ)

- **Trang này có phải `torbox.app` chính thức không?**
  Không. Đây là tài liệu và dịch vụ cấu hình addon bên thứ ba độc lập do **Q-1208 Dev** vận hành.
- **Có cần thẻ Visa/Mastercard không?**
  Không. Các gói tại Việt Nam hỗ trợ chuyển khoản VietQR tự động 24/7.
- **Xem thêm giải đáp đầy đủ:** [FAQ TorBox Việt Nam, Stremio & Nuvio](https://torbox.q-1208.fun/cau-hoi-thuong-gap)

---

## Liên hệ & Hỗ trợ

- **Email hỗ trợ:** `support@q-1208.fun`
- **Báo cáo bảo mật:** `security@q-1208.fun`
- **Telegram hỗ trợ:** [@Q_1208](https://t.me/Q_1208)
