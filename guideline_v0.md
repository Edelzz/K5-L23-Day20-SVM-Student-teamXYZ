# Guideline v0 · teamXYZ · Road v2.0

**Bản làm việc để xác nhận nội dung v0.** Bảng quy tắc phân biệt quyết định đã ghi, đề xuất và điểm còn thiếu bằng chứng. Khi nhóm xác nhận nội dung đã dùng ở vòng 1, TV4 xuất `submission/guideline_v0.pdf` (tối đa 1 trang).

## 1. Phạm vi lớp đã thấy trong XML

Dùng cùng phạm vi lớp ở cả hai vòng. Bảy XML hiện có trong [thư mục v1](submission/cvat_export/v1/) chỉ dùng 4 lớp dưới đây. Số clip được tính từ nhãn thực tế trong XML. Cột `main_elements` trong [siêu dữ liệu](submission/clip_metadata.csv) mô tả phần tử chính của cảnh.

| Lớp | Kiểu hình trong CVAT | Thuộc tính | Căn cứ từ XML |
|---|---|---|---|
| `lane` | Polyline | `position`, `style`, `color`, `kind` | Có nhãn ở 5/7 clip, gồm clip chung `clip_086`. |
| `road_curb` | Polyline | — | Có nhãn ở 5/7 clip, ví dụ `clip_089` và `clip_421`. |
| `traffic_light` | Rectangle | `color` thay đổi theo thời gian, `type` cố định | Có nhãn ở 2/7 clip là `clip_092` và `clip_354`. |
| `traffic_sign` | Rectangle | `group` | Có nhãn ở 5/7 clip, ví dụ `clip_092` và `clip_421`. |

Đối chiếu kiểu hình và giá trị thuộc tính với [taxonomy Road v2.0](svmlab/taxonomy.py). Chỉ gán các phần tử đường thuộc phạm vi nhóm chốt.

### Quy ước hình học cho vạch đứt

Khi gán `lane` cho vạch đứt, vẽ polyline theo từng nét sơn nhìn thấy và dừng ở đầu, cuối mỗi nét. Để trống khoảng cách giữa các nét. Đặt `style=dashed` cho vạch đứt. Khi kiểm tra từng khung hình, đường polyline không được bắc qua khoảng trống giữa hai nét sơn.

Nhóm xác nhận đã áp dụng quy ước này từ vòng 1. Quy ước mô tả cách vẽ hình học trong một khung hình. Cách giữ ID qua các khung hình được ghi ở phần quy tắc track.

## 2. Quy tắc vòng 1 và bằng chứng cần đối chiếu

Với mỗi Rule ID, ghi tình huống quan sát được, thao tác nhóm đã dùng và tiêu chí kiểm tra. Đối chiếu trạng thái và ví dụ với [nhật ký ca khó](submission/edge_cases.csv).

**Bước gán track ở vòng 1.** Khi gán nhãn video, nhóm di chuyển **2–3 khung hình mỗi bước** để đặt hoặc chỉnh nhãn. Ghi riêng khung hình bắt đầu và kết thúc của track khi kiểm tra vòng đời.

| Rule ID | Nội dung đã ghi nhận | Cần nhóm xác nhận |
|---|---|---|
| `R-TRK-1` · Giữ ID | Ở ca `EC-TV4-03`, TV1 chốt theo TV2 dùng một ID cho vạch `L1`. XML v1 của TV1 có track 1 từ f0 đến f49. | Ghi tiêu chí nhận diện cùng một phần tử mà nhóm đã dùng ở vòng 1. Kết quả xử lý ca này là bằng chứng cho vòng 2. |
| `R-TRK-2` · Che khuất | TV2 đề xuất giữ cùng ID cho cùng vạch và chỉ vẽ phần nhìn rõ ở `clip_086` f0 (`EC-TV2-01`). | Xác nhận đề xuất có được cả hai annotator dùng ở vòng 1 hay không. Ghi rõ cách xử lý khi phần tử bị che hoàn toàn. |
| `R-TRK-3` · Kết thúc track | Nhóm gán theo bước 2–3 khung hình. Ví dụ: track `lane` số 4 trong XML v0 của Lộc có nhãn lần cuối tại `clip_086` f22. | Xem f22–f23 để đối chiếu thời điểm phần tử rời cảnh hoặc không còn nhìn thấy. |
| `R-TRK-4` · Bắt đầu track | Nhóm gán theo bước 2–3 khung hình. Ví dụ: cùng track có nhãn đầu tiên tại `clip_086` f3. | Xem f2–f3 để đối chiếu thời điểm phần tử xuất hiện và xác nhận thời điểm tạo track. |
| `R-LIGHT-5` · Đèn tín hiệu | Nhật ký ghi quyết định của nhóm khi review `clip_354` f0: loại các track bảng đếm ngược và giữ đối tượng là cụm đèn tín hiệu (`EC-TV2-02`). | Xác nhận thời điểm quyết định này được áp dụng. Tìm khung hình minh họa cách đổi `color` và tiêu chí phân biệt `off` với `unknown` nếu nhóm gặp tình huống đó. |

## 3. Thử 3 khung hình và ghi ca khó

- `clip_086` f0: TV1 chốt theo TV2 và sửa thành `dashed` ở track 0, `yellow` ở track 1 (`EC-TV4-01`, `EC-TV4-02`).
- `clip_086` f38: TV1 giữ một ID cho vạch `L1` theo cách xử lý của TV2 (`EC-TV4-03`).
- `clip_354` f0: nhóm ghi nhận loại bảng đếm ngược trong lần review nhãn gợi ý (`EC-TV2-02`).

Ba mốc trên có bằng chứng trong nhật ký ca khó. Các thay đổi quy tắc sau vòng 1 cần có CR. Hiện `cr_form.csv` chưa có đề xuất được ghi nhận, nên chưa có thay đổi nào để đưa vào bản v1 theo CR.
