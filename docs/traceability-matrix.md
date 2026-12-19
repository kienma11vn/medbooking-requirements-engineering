# Traceability Matrix — MedBooking

| REQ ID | NEED | FEAT | UC | SUPL | Milestone | Trạng thái | Ghi chú liên kết hai chiều |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| #1 | NEED-01 | - | - | - | M1 - MVP | Specified | Task list trỏ tới `#3`, `#4`, `#6`, `#7` |
| #2 | NEED-02 | - | - | - | M2 - Core | In Analysis | Task list trỏ tới `#5`, `#8` |
| #3 | NEED-01 | FEAT-01 | - | - | M1 - MVP | Specified | Task list trỏ tới `#6`; tham chiếu `#9` |
| #4 | NEED-01 | FEAT-02 | - | - | M1 - MVP | In Development | Task list trỏ tới `#6`, `#7`; tham chiếu `#9` |
| #5 | NEED-02 | FEAT-03 | - | - | M2 - Core | Backlog | Task list trỏ tới `#8` |
| #6 | NEED-01 | FEAT-01, FEAT-02 | UC-DL-01 | SUPL-R-01 | M1 - MVP | In Development | Liên kết cha `#1`, `#3`, `#4`; FURPS `#9` |
| #7 | NEED-01 | FEAT-02 | UC-DL-02 | SUPL-R-01 | M1 - MVP | In Review | Liên kết cha `#1`, `#4`; FURPS `#9` |
| #8 | NEED-02 | FEAT-03 | UC-DL-03 | - | M2 - Core | Backlog | Liên kết cha `#2`, `#5` |
| #9 | NEED-01 | FEAT-01, FEAT-02 | UC-DL-01, UC-DL-02 | SUPL-R-01 | M1 - MVP | Specified | Ràng buộc `FURPS-R` cho `#3`, `#4`, `#6`, `#7` |
