# AOV META — Bách Khoa Toàn Thư, Luyện Cấm Chọn & Nhật Ký Trận Đấu

## 1. Website là gì?
**AOV META** là ứng dụng web một trang (Static SPA) hỗ trợ người chơi Liên Quân Mobile (Arena of Valor) cập nhật Meta mùa **Tác chiến sa hải — Phiên bản Giáng sinh (10/12/2026 – 12/01/2027)**, tra cứu **Bảng Phân Bậc Tướng (T0–T4 ngày 18/12/2026)**, **Từ điển Hiệu ứng**, **Biên niên sử Athanor (Lore)**, đồng thời cung cấp 3 công cụ thực chiến:
- **Luyện Draft với máy (Draft Helper):** Giả lập cấm chọn 5v5 có gợi ý khắc chế/tương sinh, AI 3 mức độ khó (Dễ / Trung bình / Khó) và chấm điểm đội hình.
- **Lưu & chia sẻ đội hình:** Tạo mã chia sẻ (`AOV-...`) để bạn bè nạp vào bàn Draft và bình chọn đội hình hay.
- **Nhật Ký Trận Đấu (Tính năng điểm nhấn):** Nhập kết quả trận thật, tự động phân loại cấu trúc đội hình (`classifyTeamComp`) và thống kê tỉ lệ thắng (Winrate) theo Tướng & Đội hình.

## 2. Website dành cho ai?
- Người chơi Liên Quân Mobile (mọi mức rank, đặc biệt là người chơi Đấu hạng đơn) muốn nắm bắt nhanh tướng mạnh, học cách cấm chọn hợp lý và theo dõi phong độ cá nhân.
- Học sinh/người yêu thích cốt truyện Athanor muốn đọc tóm tắt biên niên sử và mối quan hệ giữa các vị tướng.

## 3. Cách sử dụng
- **Truy cập trực tiếp:** Mở link website đã triển khai trên Vercel: `https://aovmetappp.vercel.app/`
- **Chạy trên máy cá nhân:** Tải file `index.html` về máy và nhấp đúp mở bằng trình duyệt (Chrome, Edge, Safari...). Không cần cài đặt thêm phần mềm.
- **Luồng trải nghiệm gợi ý:**
  1. Xem cơ chế mùa Giáng sinh ở **Trang chủ** và bảng **Phân bậc tướng (T0–T4)**.
  2. Sang **Từ điển Hiệu ứng** để tra cứu Khống chế, Buff, Debuff.
  3. Vào **Luyện Draft** → bật *Đấu với Máy* → kéo thả/nhấp chọn 5 tướng → bấm *Phân tích đội hình* hoặc *Lưu & tạo mã chia sẻ*.
  4. Bấm **Ghi sang Nhật ký** để chuyển thẳng đội hình vừa Draft sang **Nhật Ký Trận Đấu**, chọn Thắng/Thua rồi lưu lại để xem biểu đồ Winrate (hoặc bấm *Nạp trận mẫu* để xem thử ngay).

## 4. Công nghệ sử dụng
- **Giao diện & Cấu trúc:** HTML5, CSS3 (Dark Mode Glassmorphism: nền `#1e2a3a`, chữ `#f7f6f0`, điểm nhấn `#fbd366`, font `Anton` & `Arial`, Responsive chuẩn 390px và 1280px).
- **Xử lý logic & Lưu trữ:** Vanilla JavaScript, `localStorage` (lưu bền vững nhật ký trận đấu và mã đội hình chia sẻ trên trình duyệt, không cần backend hay đăng nhập).
- **Quản lý mã nguồn & Triển khai:** GitHub & Vercel.

## 5. Danh sách thành viên — Nhóm 4 (Lớp 10.2)
| STT | Thành viên | Vai trò / Phần phụ trách chính |
| :-: | :--- | :--- |
| 1 | **Từ Gia Thịnh** | Trang chủ, Điều hướng tab Nhật ký, Liên kết Draft → Nhật ký, Deploy GitHub/Vercel & nộp Spec |
| 2 | **Hưng** | Tier List, Trang thông tin tướng, Form nhập trận, Sub-tab thống kê Winrate & Kịch bản demo |
| 3 | **Hùng** | Từ điển Hiệu ứng, 4 thẻ KPI & Lịch sử trận, Bộ lọc Thắng/Thua, Nạp trận mẫu & Xóa hết |
| 4 | **Khang** | Tối ưu giao diện Mobile Responsive (390px/1280px), Kiểm thử luồng & Console 0 lỗi |
| 5 | **Nhân** | Rà soát Spec, Draft Helper & AI, Lưu trữ `localStorage`, thuật toán `classifyTeamComp` & Winrate |
| 6 | **Kevin** | Nhãn trạng thái & đồng bộ Dark Mode Glassmorphism, Xóa trận lẻ cập nhật KPI/Winrate, Test mobile |
