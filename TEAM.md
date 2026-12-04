# Nhóm Day 20

- Cấp độ (L2/L3): …
- Hình thức: nhóm
- Mã nhóm Coach cấp: teamXYZ
- Dữ liệu phân clip: [Pool chính thức](data/pool.txt) gồm 30 mã từ cột `clip_id` của CSV Coach cấp. Xem [bảng phân công theo phiên](submission/session.md) và [siêu dữ liệu 7 clip bắt buộc](submission/clip_metadata.csv).

| Tài khoản GitHub | Vai trò từ vòng 1 sang vòng 2 | Phần việc hoặc tệp phụ trách |
|---|---|---|
| nguyenloc2004 (TV1) | Người gán nhãn A → kiểm tra chéo | Gán nhãn độc lập trên clip chung `clip_086` và phụ trách các clip riêng `clip_024`, `clip_089`, `clip_092` theo [bảng phân clip](submission/session.md). Kiểm tra chéo các clip riêng của TV2. |
| leminhthang96 (TV2) | Người gán nhãn B → kiểm tra chéo | Gán nhãn độc lập trên clip chung `clip_086` và phụ trách các clip riêng `clip_308`, `clip_354`, `clip_421` theo [bảng phân clip](submission/session.md). Dùng [siêu dữ liệu clip](submission/clip_metadata.csv) để tìm nguồn nhãn gợi ý và kiểm tra chéo các clip riêng của TV1. |
| trananhtung1 (TV3) | Người rà soát → phụ trách chất lượng (QA) | Đo độ đồng thuận (IAA), phân xử để tạo bản chuẩn của nhóm (team-gold), tổng hợp [phiếu QC](submission/qc2_sheet.csv), lập báo cáo Gold và [bản ghi quyết định](submission/decision.md). |
| Edelzz (TV4) | Phụ trách hướng dẫn và dữ liệu → kiểm tra hồ sơ | Phân clip từ [pool chính thức](data/pool.txt), đối chiếu [siêu dữ liệu](submission/clip_metadata.csv), quản lý hướng dẫn gán nhãn, [đề xuất thay đổi (CR)](submission/cr_form.csv) và [nhật ký thay đổi](submission/changelog.md), chuẩn bị slide và xác minh gói nộp. |

Nếu lớp yêu cầu đối chiếu mã số sinh viên (MSSV), gửi thông tin qua kênh nộp của lớp.
