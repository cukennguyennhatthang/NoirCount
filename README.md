<p align="center">
  <img src="./assets/logo.png" width="120" alt="NoirCount Logo" />
</p>

<h1 align="center">NoirCount — NoirSuite</h1>

<p align="center">
  Ứng dụng web đếm ngược năm mới (và mọi mốc thời gian) theo phong cách <strong>Liquid Glass & OLED</strong> thuộc hệ sinh thái <strong>NoirSuite</strong>.<br />
  Đóng gói trong <strong>một file HTML duy nhất</strong>, không phụ thuộc CDN, chạy mượt 100% ngoại tuyến (offline).
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Single--File-HTML-000000?style=flat-square" alt="Single-File HTML" />
  <img src="https://img.shields.io/badge/Offline-100%25-16a34a?style=flat-square" alt="Offline Ready" />
  <img src="https://img.shields.io/badge/Languages-43%20%2B%20RTL-2563eb?style=flat-square" alt="43 Languages" />
  <img src="https://img.shields.io/badge/UI-Liquid%20Glass%20%26%20OLED-52525b?style=flat-square" alt="Liquid Glass" />
</p>

---

## Hình ảnh giao diện (Screenshots)

<p align="center">
  <img src="./assets/preview.png" alt="NoirCount — Giao diện mặc định (Chia ngang & Dock trên)" width="100%" />
</p>

| Chế độ Chỉ Năm (OLED) | Tùy chỉnh Noir Studio |
| :---: | :---: |
| <img src="./assets/preview-year-only.png" alt="Chế độ Chỉ Năm" width="100%" /> | <img src="./assets/preview-studio.png" alt="Bảng tùy chỉnh Noir Studio" width="100%" /> |

> **Lưu ý cấu trúc thư mục ảnh:** Tạo thư mục `assets/` cùng cấp với `README.md` và đặt các ảnh tương ứng (`logo.png`, `preview.png`, `preview-year-only.png`, `preview-studio.png`) để hiển thị đầy đủ trên GitHub.

---

## Tính năng nổi bật

### 1. Đếm ngược tự động cho mọi năm

* **Tự động mãi mãi (`NĂM KẾ`):** Mặc định đếm ngược tới `00:00:00 ngày 01/01` của năm tiếp theo. Khi qua giao thừa sẽ tự động bắn pháo hoa Canvas, phát chuông chúc mừng (nếu bật âm thanh) và chuyển sang năm sau nữa.
* **Lưới tất cả các năm đang tự chạy:** Hiển thị đồng thời nhiều mốc năm tương lai (`+1` đến `+10 năm`, `2050`, `2100`...) chạy trực tiếp từng giây. Có nút **`ẨN` / `HIỆN CÁC NĂM`** riêng biệt ngay trên giao diện và trên thanh Dock.
* **Chế độ `TỰ CHẠY` (Auto-Cycle):** Tự động luân phiên qua lần lượt từng năm theo chu kỳ tùy chỉnh (2–15 giây).
* **Thanh tiến độ động:** Tự tính phần trăm tiến độ theo đúng mốc năm đang chọn (ví dụ `2026 → 2050`) hoặc mốc sự kiện tùy chỉnh.
* **Sự kiện tùy chỉnh:** Hỗ trợ nhập năm bất kỳ (`1 – 9999`) hoặc chọn ngày giờ cụ thể kèm tiêu đề/ghi chú riêng.

### 2. Giao diện Liquid Glass & Noir Studio

* **43 ngôn ngữ toàn cầu (hỗ trợ RTL):** Nút chọn ngôn ngữ đặt trực tiếp bên ngoài màn hình kèm ô tìm kiếm nhanh, hỗ trợ đầy đủ tiếng Việt, tiếng Anh, Trung, Nhật, Hàn, Pháp, Đức, Tây Ban Nha, Nga, Thái... và 4 ngôn ngữ RTL (Ả Rập, Do Thái, Ba Tư, Urdu).
* **Chế độ hiển thị tập trung (Focus Mode):** Chuyển nhanh giữa `ĐẦY ĐỦ`, `CHỈ NĂM`, `CHỈ ĐẾM`, `NĂM + ĐẾM`, `CHỈ %` hoặc bật/tắt riêng từng thành phần.
* **Chỉnh Dọc / Ngang linh hoạt:**
  * Hướng sân khấu: `NGANG` (mặc định), `DỌC`, `ĐẢO DỌC`.
  * Xếp thẻ đếm ngược: `4×1`, `2×2`, `1×4`.
  * Vị trí Dock: `TRÊN` (mặc định), `DƯỚI`, `TRÁI`, `PHẢI`.
  * Căn lề nội dung và xoay sân khấu `0° / 90° / -90°` cho màn hình phụ đặt dọc.
* **Tùy biến sâu (Noir Studio):** 5 Preset giao diện 1 chạm, chế độ màu `AUTO / OLED / LIGHT`, màu nhấn Accent tự do, 5 kiểu chữ số năm (`Specular`, `Solid`, `Outline`, `Glow`, `Liquid Glass`), 5 hiệu ứng nền (`Radial`, `OLED`, `Grid`, `Aurora`, `Dots`), 4 phông chữ số, độ mờ kính (Blur), độ đục, bo góc thẻ, Mili-giây (MS).
* **Tiện ích NoirSuite:** Âm thanh tích tắc Web Audio ngoại tuyến, chống Burn-in OLED (Pixel Shift), chế độ **ZEN** ẩn toàn bộ UI, toàn màn hình (**FULL**), và **Sao lưu / Khôi phục cấu hình bằng JSON**.

## Cách sử dụng

1. Tải file `NoirCount.html` về máy.
2. Mở trực tiếp bằng bất kỳ trình duyệt nào (Firefox, Chrome, Safari, Edge) — không cần cài đặt hay kết nối mạng.
3. Nhấn **`TÙY CHỈNH`** (hoặc phím `S`) để mở bảng **Noir Studio** và cá nhân hóa giao diện. Mọi thiết lập sẽ tự động lưu vào trình duyệt.

## Phím tắt nhanh

| Phím tắt | Chức năng |
| :--- | :--- |
| `←` / `→` | Lùi / Tiến năm mục tiêu |
| `R` | Quay về chế độ tự động năm tiếp theo (`NĂM KẾ`) |
| `C` | Bật / Tắt chế độ tự chạy luân phiên các năm (`TỰ CHẠY`) |
| `M` | Chuyển nhanh chế độ hiển thị tập trung (`ĐẦY ĐỦ` / `CHỈ NĂM` / ...) |
| `O` | Đổi hướng sân khấu (`NGANG` / `DỌC` / `ĐẢO`) |
| `Y` | Ẩn / Hiện thanh tất cả các năm ở dưới |
| `L` | Đổi bố cục phong cách (`GIANT` / `POSTER` / `CLASSIC` / `MINIMAL`) |
| `T` | Chuyển nhanh chế độ màu (`AUTO` / `OLED` / `LIGHT`) |
| `S` | Mở / Đóng bảng Tùy chỉnh (**Noir Studio**) |
| `H` | Bật / Tắt chế độ **ZEN** (ẩn toàn bộ UI; chạm đúp màn hình để thoát) |
| `F` | Bật / Tắt toàn màn hình (**FULL**) |
| `Space` | Bắn pháo hoa |
| `Esc` | Đóng hộp thoại / bảng tùy chỉnh đang mở |

## Phản hồi & Báo lỗi

Nếu bạn gặp lỗi hoặc có ý tưởng cải tiến cho **NoirCount**, hãy bấm nút **`GÓP Ý`** ngay trên màn hình chính hoặc gửi email trực tiếp về:

* **Email:** `noirsuite@hotmail.com`

---

<p align="center"><em>Một sản phẩm thuộc hệ sinh thái <strong>NoirSuite</strong>.</em></p>
