# Hướng dẫn thực hiện quá trình Requirements Engineering (RE) — MedBooking

Tài liệu này hướng dẫn từng bước đầy đủ để thiết lập, vận hành, kiểm soát thay đổi, truy vết và tự động hóa quản lý yêu cầu (Requirements Management - RM) cho dự án **MedBooking (Hệ thống Quản lý Đặt lịch Khám bệnh trực tuyến)** trên GitHub Issues, Projects và Actions.

---

## 1. Chuẩn bị & thông tin dự án
- **Hệ thống:** MedBooking (mô hình Agile/Hybrid, thời gian dự kiến 6 tháng, quy mô giả định 8 người: 2 BA, 3 Dev, 2 QA, 1 PO/RE Lead).
- **Phân cấp yêu cầu:** `NEED -> FEAT -> UC -> SUPL`.
- **Công cụ sử dụng:** GitHub Repository, Issue Templates, Labels, Milestones, GitHub Projects (Kanban 6 cột), GitHub Actions (`check-traceability.yml`).
- **Tài liệu liên quan:**
  - Trang chủ dự án: [README.md](README.md)
  - Ma trận truy vết: [docs/traceability-matrix.md](docs/traceability-matrix.md)
  - Danh sách issue mẫu: [docs/seed-issues.md](docs/seed-issues.md)
  - Bộ nhãn: [.github/labels.json](.github/labels.json)

---

## 2. Quy trình thực hiện từng bước

### Bước 1: Khởi tạo Repository và chuẩn hóa `README.md`
1. Tạo repository mới trên GitHub (ví dụ `medbooking-requirements-engineering`) và bật `README.md`.
2. Cập nhật `OWNER` và tên repository trong các đường dẫn của `README.md` và `.github/ISSUE_TEMPLATE/config.yml`.
3. **Kiểm chứng:** Mở tab `Code`; các liên kết tới Kanban Board, Issue Templates, `GUIDE.md` và Traceability Matrix đều đúng cấu trúc.

### Bước 2: Thiết lập bộ Issue Templates & `config.yml`
1. Đảm bảo thư mục `.github/ISSUE_TEMPLATE/` có đủ 5 file:
   - `feature-request.md` (dùng cho `NEED` và `FEAT`)
   - `user-story.md` (dùng cho `UC`)
   - `bug-report.md` (dùng cho `BUG`)
   - `change-request.md` (dùng cho `CR`)
   - `config.yml` (đặt `blank_issues_enabled: false` và cấu hình `contact_links`)
2. **Kiểm chứng:** Vào `Issues -> New issue`; chỉ hiển thị 4 mẫu chuẩn, không cho tạo issue trống.

### Bước 3: Đồng bộ bộ Labels
1. Tạo đầy đủ nhãn theo `.github/labels.json` (nhóm Loại, `NEED-01`/`NEED-02`, Ưu tiên `P0-Critical`..`P3-Low`, Trạng thái `needs-analysis`/`ready-for-dev`/`in-progress`/`blocked`, `FURPS-*`).
2. Nếu dùng GitHub CLI (`gh`), đồng bộ nhanh qua API hoặc tạo trực tiếp tại `Issues -> Labels`.
3. **Kiểm chứng:** Bộ lọc nhãn hiển thị đủ 5 nhóm nhãn với mã màu thống nhất.

### Bước 4: Thiết lập Milestones (Baselines theo giai đoạn)
1. Vào `Issues -> Milestones -> New milestone`, tạo 3 mốc:
   - `M1 - MVP` (Tháng 1–2): Đặt lịch cơ bản, chống trùng khung giờ.
   - `M2 - Core` (Tháng 3–4): Hủy/đổi lịch, quản lý hồ sơ & nhắc hẹn.
   - `M3 - Release` (Tháng 5–6): Hoàn thiện báo cáo, tối ưu hiệu năng và bàn giao.
2. **Kiểm chứng:** Trang `Milestones` hiển thị đủ 3 mốc và thanh tiến độ.

### Bước 5: Nhập yêu cầu khởi tạo (Seed Issues)
1. Tạo tối thiểu 8–9 issue theo `docs/seed-issues.md` (2 `NEED`, 3 `FEAT`, 3 `UC`, 1+ `SUPL`).
2. Điền đầy đủ `NEED ID`, `FEAT ID`, User Story, Acceptance Criteria, Main/Exception Flow và gán Milestone phù hợp.
3. **Kiểm chứng:** Mọi issue đều có tiền tố đúng (`[FEAT]`, `[UC]`, `[SUPL-R-01]`) và không thiếu nhãn phân loại.

### Bước 6: Thiết lập Traceability hai chiều
1. **Từ trên xuống (`FEAT -> UC`):** Trong mỗi issue `FEAT`, thêm task list liên kết tới các issue `UC` con (ví dụ `- [ ] #6 UC-DL-01`).
2. **Từ dưới lên (`UC -> FEAT/NEED`):** Trong mỗi issue `UC`, ghi rõ `NEED ID`, `FEAT ID` và cross-reference số issue cha.
3. **Yêu cầu phi chức năng (`SUPL`):** Liên kết tới `FEAT` và `UC` chịu tác động, gắn nhãn `non-functional` + `FURPS-*`.
4. **Cập nhật ma trận:** Ghi nhận ánh xạ vào [docs/traceability-matrix.md](docs/traceability-matrix.md).
5. **Kiểm chứng:** Mở 1 issue `FEAT` thấy trạng thái checkbox của `UC` con; mở 1 issue `UC` thấy liên kết ngược về `FEAT`.

### Bước 7: Cấu hình GitHub Projects Kanban (6 cột)
1. Tạo Project dạng Kanban, đặt tên `MedBooking Requirement Tracker`.
2. Cấu hình đủ 6 cột: `Backlog`, `In Analysis`, `Specified`, `In Development`, `In Review`, `Done`.
3. Thêm toàn bộ issue vào board.
4. **Kiểm chứng:** Kéo thử 1 thẻ sang cột khác và tải lại trang; vị trí được giữ nguyên.

### Bước 8: Vận hành vòng đời & Change Control
- **Phân tích & đặc tả:** BA chuyển issue từ `Backlog -> In Analysis -> Specified` sau khi hoàn thiện Acceptance Criteria.
- **Triển khai & kiểm thử:** Dev/QA chuyển qua `In Development -> In Review -> Done`.
- **Kiểm soát thay đổi (Change Control):** Khi có thay đổi phạm vi sau khi chốt baseline, mở issue bằng `change-request.md`, làm Impact Analysis, chờ CCB duyệt rồi mới cập nhật `FEAT`/`UC` và ghi lại lịch sử chỉnh sửa (Versioning).

### Bước 9: Tích hợp Git/PR & Tự động hóa (Built-in + GitHub Actions)
1. Trong Project `Workflows`, bật:
   - Auto-add issue `use-case` vào `Backlog`
   - Item closed -> `Done`
   - Pull request merged -> `In Review`
   - Item reopened -> `In Analysis`
2. Kích hoạt `.github/workflows/check-traceability.yml` để rà soát định kỳ (hoặc chạy thủ công bằng `workflow_dispatch`) các issue `use-case` thiếu `FEAT ID`.
3. Khi mở PR, luôn ghi `Closes #<id>` hoặc `Refs #<id>` trong mô tả.
4. **Kiểm chứng:** Chạy thử `Check Traceability` trên tab `Actions` và kiểm tra log không báo lỗi cú pháp.

### Bước 10: Báo cáo, giao tiếp stakeholder & nghiệm thu
1. Tạo các view lọc nhanh trên Project (theo `blocked`, `ready-for-dev`, `P0-Critical`, theo Milestone).
2. Chụp ảnh minh họa phục vụ tự kiểm tra: tổng số issue mỗi cột, danh sách issue `blocked`, danh sách issue sẵn sàng cho Dev.
3. Rà soát lại toàn bộ GAP trong [docs/traceability-matrix.md](docs/traceability-matrix.md).