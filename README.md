# MedBooking - Hệ thống Quản lý Đặt lịch Khám bệnh trực tuyến

## Thông tin dự án
- **Đề tài:** Hệ thống Quản lý Đặt lịch Khám bệnh trực tuyến (MedBook)
- **Mục đích:** Phục vụ minh họa cho quá trình Requirements Engineering
- **Thời gian dự kiến:** 6 tháng (3 Milestones: M1 - MVP, M2 - Core, M3 - Release)
- **Quy mô team giả định:** 8 người (2 BA, 3 Dev, 2 QA, 1 PO/RE Lead)
- **Mô hình:** Agile / Hybrid

## Cấu trúc quản lý yêu cầu
### Phân cấp yêu cầu
| Cấp độ | Cách biểu diễn trên GitHub | Ví dụ |
| :--- | :--- | :--- |
| **NEED** | Issue `[FEAT]` / Epic-like | `NEED-01`: Đặt lịch khám trực tuyến nhanh chóng |
| **FEAT** | Issue `[FEAT]` + label `feature` | `FEAT-01`: Tìm bác sĩ & khung giờ |
| **UC** | Issue `[UC]` + label `use-case` | `UC-DL-01`: Bệnh nhân đặt lịch khám |
| **SUPL** | Issue + label `non-functional` + `FURPS-*` | `SUPL-R-01`: Chống đặt trùng lịch |

### Trạng thái yêu cầu (GitHub Projects Kanban - 6 cột)
| Cột Projects | Ý nghĩa |
| :--- | :--- |
| `Backlog` | Yêu cầu đã ghi nhận, chưa đưa vào sprint/milestone hiện tại |
| `In Analysis` | BA đang phân tích, làm rõ nghiệp vụ |
| `Specified` | Đã có Acceptance Criteria, sẵn sàng bàn giao Dev |
| `In Development` | Developer đang triển khai |
| `In Review` | QA đang kiểm thử / PR đang được review |
| `Done` | Đã hoàn tất, đã merge và xác nhận |

### Traceability & Quy ước
- Mỗi issue `FEAT` chứa task list liên kết tới các issue `UC` con.
- Mỗi issue `UC` ghi rõ `NEED ID`, `FEAT ID` và cross-reference issue cha.
- Mỗi Pull Request phải mention ít nhất 1 issue (ví dụ: `Closes #5` hoặc `Refs #5`).

### Liên kết nhanh
- [Hướng dẫn thực hiện RE (GUIDE.md)](GUIDE.md)
- [Kanban Board](https://github.com/OWNER/medbook-requirements/projects/1)
- [Tạo Issue từ Template](https://github.com/OWNER/medbooking-requirements-engineering/issues/new/choose)
- [Traceability Matrix](docs/traceability-matrix.md)