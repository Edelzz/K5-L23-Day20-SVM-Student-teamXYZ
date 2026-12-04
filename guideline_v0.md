# Guideline v0 · teamXYZ · Road v2.0

**Bản làm việc của nhóm.** TV4 điều phối TV1 và TV2 xem clip, thử gán 3 khung hình và chốt nội dung trước khi xuất `submission/guideline_v0.pdf` (tối đa 1 trang).

## 1. Phạm vi lớp cần xác nhận trên clip

Chọn 4–5 lớp và dùng cùng phạm vi ở cả hai vòng. Bảng dưới đây dựa trên cột `main_elements` trong [siêu dữ liệu của 7 clip bắt buộc](submission/clip_metadata.csv).

| Lớp đề xuất | Kiểu hình trong CVAT | Thuộc tính | Căn cứ từ CSV |
|---|---|---|---|
| `lane` | Polyline | `position`, `style`, `color`, `kind` | Vạch làn là phần tử chính của clip chung `clip_086` (cảnh đêm). |
| `road_curb` | Polyline | — | Mép bó vỉa là phần tử chính trong `clip_024` và `clip_089`. |
| `traffic_light` | Rectangle | `color` thay đổi theo thời gian, `type` cố định | Có trong phần tử chính của `clip_092` và `clip_354`. |
| `traffic_sign` | Rectangle | `group` | Có trong phần tử chính của `clip_092`, `clip_308` và `clip_421`. |

Đối chiếu kiểu hình và giá trị thuộc tính với [taxonomy Road v2.0](svmlab/taxonomy.py). Chỉ gán các phần tử đường thuộc phạm vi nhóm chốt.

## 2. Năm quy tắc nhóm cần viết sau khi xem video

Khuôn cho mỗi dòng: `[Rule ID] Khi <tình huống quan sát được>, thì <thao tác gán nhãn>, đạt <tiêu chí có thể kiểm tra>.` Ghi thêm clip và khung hình minh họa.

| Rule ID dự kiến | Câu hỏi để nhóm chốt | Tiêu chí và ví dụ thực tế |
|---|---|---|
| `R-TRK-1` | Dựa vào dấu hiệu nào để xác định đây vẫn là cùng một phần tử và giữ ID? | … |
| `R-TRK-2` | Khi phần tử bị che một phần hoặc hoàn toàn, xử lý track trên các frame đó thế nào? | … |
| `R-TRK-3` | Tại khung hình nào kết thúc track khi phần tử rời khỏi cảnh? | … |
| `R-TRK-4` | Khi phần tử xuất hiện hoặc xuất hiện lại, dấu hiệu nào đủ để bắt đầu track mới? | … |
| `R-LIGHT-5` | Chọn khung hình đổi màu đèn thế nào? Xử lý ra sao khi khó phân biệt `off` với `unknown`? | … |

## 3. Thử 3 khung hình và ghi ca khó

TV1 và TV2 chọn 3 khung hình thực tế, ưu tiên clip chung `clip_086` và một clip có đèn giao thông. Sau khi thử gán, nhóm ghi ít nhất 3 dòng vào [nhật ký ca khó](submission/edge_cases.csv), kèm mã clip, số khung hình, lựa chọn đang cân nhắc và Rule ID liên quan.
