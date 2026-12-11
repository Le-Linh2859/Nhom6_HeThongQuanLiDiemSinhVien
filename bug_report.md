---
name: Báo cáo lỗi (Bug Report) - LumiDress
about: Ghi nhận lỗi phát sinh trong quá trình phát triển và kiểm thử hệ thống LumiDress
title: "[BUG] - [Mã yêu cầu RTM] - Mô tả ngắn gọn lỗi"
labels: ["Bug"]
assignees: ""
---

## 1. Thông tin chung & Truy xuất
* **Mã yêu cầu liên quan (RTM):** `R...` *(Ví dụ: R15 - Đặt thuê & Khóa lịch trống)*
* **Phân hệ gặp lỗi:**
  - [ ] Trang bán hàng (Khách hàng)
  - [ ] Trang vận hành (Nhân viên / Chủ cửa hàng)
  - [ ] Trang quản trị (Admin)
* **Mức độ nghiêm trọng (Severity):** *(Chọn 1 và gắn Label tương ứng ở cột bên phải)*
  - [ ] **Mức 1 – Critical / Blocker** *(Xử lý trong 4 – 8 giờ: Sập hệ thống, tính sai tiền thuê/cọc/hoàn cọc, không khóa lịch gây đụng đơn, lộ thông tin bảo mật)*
  - [ ] **Mức 2 – Major** *(Xử lý trong 24 giờ: Chức năng chính lỗi nhưng có phương án thủ công tạm thời)*
  - [ ] **Mức 3 – Minor** *(Xử lý trong 48 giờ: Lỗi giao diện nhỏ, sai định dạng, thông báo chưa rõ ràng nhưng không gián đoạn luồng)*
  - [ ] **Mức 4 – Cosmetic / Suggestion** *(Sắp xếp theo đợt cập nhật: Lỗi chính tả, sai lệch màu sắc nút bấm, đề xuất cải thiện UX)*

---

## 2. Mô tả chi tiết lỗi
* **Các bước tái hiện lỗi (Steps to Reproduce):**
  1. Truy cập trang...
  2. Thao tác nhập / bấm nút...
  3. Quan sát lỗi xảy ra...
* **Kết quả mong đợi (Expected Result):**
  *(Mô tả đúng theo SRS / Acceptance Criteria)*
* **Kết quả thực tế (Actual Result):**
  *(Mô tả hành vi sai hoặc thông báo lỗi thực tế xuất hiện)*

---

## 3. Môi trường kiểm thử & Bằng chứng
* **Thiết bị / Trình duyệt:** *(Ví dụ: Desktop - Chrome / Edge / Firefox / Safari; Mobile - Responsive)*
* **Ảnh chụp màn hình / Video minh họa:**
  *(Kéo thả ảnh chụp màn hình lỗi trực tiếp vào đây)*

---

## 4. Theo dõi xử lý (Dành cho Dev & Tester)
- [ ] Đã đối chiếu mã yêu cầu và cập nhật lên **RTM & Bug Tracking Log (Google Sheets)**
- [ ] Developer đã sửa lỗi và hoàn tất **Code Review**
- [ ] Tester đã kiểm thử lại (bao gồm kiểm thử hồi quy) trước khi **Close** issue
