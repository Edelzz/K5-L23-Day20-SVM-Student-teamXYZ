# Báo cáo đồng thuận (IAA) · v0 và v1

## IAA v0

- File: TEAMXYZ_clip_086_loc.xml, TEAMXYZ_clip_086_thang.xml
- Frame dùng: tất cả 50
- Ghép box/polygon khi IoU ≥ 0,50; polyline khi lệch ≤ 20 px

### loc ↔ thang

| Lớp | Kiểu | TP | FP | FN | Precision | Recall | F1 | Lệch TB (px) | ≤ 5 px |
|---|---|---|---|---|---|---|---|---|---|
| lane | polyline | 69 | 1 | 41 | 0,99 | 0,63 | 0,77 | 2,4 | 0,90 |
| road_curb | polyline | 0 | 0 | 50 | 0,00 | 0,00 | 0,00 | — | — |
| traffic_sign | rectangle | 0 | 10 | 0 | 0,00 | 0,00 | 0,00 | — | — |

F1 gộp (micro): **0,57**

| Thuộc tính | Số cặp | Kappa | Đọc |
|---|---|---|---|
| traffic_light.color | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.style | 69 | 0,00 | cần sửa quy tắc (< 0,6) |
| lane.color | 69 | 0,00 | cần sửa quy tắc (< 0,6) |
| traffic_sign.group | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |

ID switch: **5** trên 69 track-frame đã khớp → **7,25 / 100 track-frame**

### Krippendorff α (nominal, gộp mọi annotator)

| Thuộc tính | Số đơn vị | Số annotator | % thô | α | CI 95% (bootstrap, seed 20) | Đọc |
|---|---|---|---|---|---|---|
| traffic_light.color | 0 | 2 | — | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| lane.style | 69 | 2 | 69,6% | -0,171 | [-0,245; -0,105] | không dùng (< 0,667) |
| lane.color | 69 | 2 | 30,4% | -0,522 | [-0,651; -0,412] | không dùng (< 0,667) |
| traffic_sign.group | 0 | 2 | — | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |

α có thể thấp dù % thô cao khi một giá trị áp đảo (vd. phần lớn đèn đỏ).
CI bootstrap lấy mẫu lại theo track-frame trong clip này. Các frame liền nhau có thể phụ thuộc nhau.

### Flicker (thuộc tính đổi giữa frame liền kề mà không phải đổi thật)

| Annotator | Flicker | Track-frame | Track có flicker |
|---|---|---|---|
| loc | 0 | 160 | — |
| thang | 0 | 80 | — |

Đổi thật được ước lượng bằng cách bỏ đoạn ngắn hơn `--min-run` frame; nếu có file `--real-changes`, dùng file đó.

### Tệp đầu vào (SHA-256)

- `TEAMXYZ_clip_086_loc.xml` · `634baa8561260ff5b7b42cc2fc4f2be841bfbc76e5629d02d59c149982abce26`
- `TEAMXYZ_clip_086_thang.xml` · `b2d04308c7fbe679ad4c76e7f7b78cd6eb5d7abad1ecc813f01d198165f3a7f5`

## IAA v1

- File: TEAMXYZ_clip_086_loc.xml, TEAMXYZ_clip_086_thang.xml
- Frame dùng: tất cả 50
- Ghép box/polygon khi IoU ≥ 0,50; polyline khi lệch ≤ 20 px

### loc ↔ thang

| Lớp | Kiểu | TP | FP | FN | Precision | Recall | F1 | Lệch TB (px) | ≤ 5 px |
|---|---|---|---|---|---|---|---|---|---|
| lane | polyline | 70 | 0 | 23 | 1,00 | 0,75 | 0,86 | 2,4 | 0,90 |
| road_curb | polyline | 0 | 0 | 50 | 0,00 | 0,00 | 0,00 | — | — |
| traffic_sign | rectangle | 0 | 10 | 0 | 0,00 | 0,00 | 0,00 | — | — |

F1 gộp (micro): **0,63**

| Thuộc tính | Số cặp | Kappa | Đọc |
|---|---|---|---|
| traffic_light.color | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.style | 70 | 1,00 | tốt (≥ 0,8) |
| lane.color | 70 | 1,00 | tốt (≥ 0,8) |
| traffic_sign.group | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |

ID switch: **2** trên 70 track-frame đã khớp → **2,86 / 100 track-frame**

### Krippendorff α (nominal, gộp mọi annotator)

| Thuộc tính | Số đơn vị | Số annotator | % thô | α | CI 95% (bootstrap, seed 20) | Đọc |
|---|---|---|---|---|---|---|
| traffic_light.color | 0 | 2 | — | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| lane.style | 70 | 2 | 100,0% | 1,000 | [1,000; 1,000] | tin dùng (≥ 0,800) |
| lane.color | 70 | 2 | 100,0% | 1,000 | [1,000; 1,000] | tin dùng (≥ 0,800) |
| traffic_sign.group | 0 | 2 | — | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |

α có thể thấp dù % thô cao khi một giá trị áp đảo (vd. phần lớn đèn đỏ).
CI bootstrap lấy mẫu lại theo track-frame trong clip này. Các frame liền nhau có thể phụ thuộc nhau.

### Flicker (thuộc tính đổi giữa frame liền kề mà không phải đổi thật)

| Annotator | Flicker | Track-frame | Track có flicker |
|---|---|---|---|
| loc | 0 | 143 | — |
| thang | 0 | 80 | — |

Đổi thật được ước lượng bằng cách bỏ đoạn ngắn hơn `--min-run` frame; nếu có file `--real-changes`, dùng file đó.

### Tệp đầu vào (SHA-256)

- `TEAMXYZ_clip_086_loc.xml` · `fb9265d6f989535124580d001ac56697bf7c734d1ffe4966fe57b5fa2c2385b2`
- `TEAMXYZ_clip_086_thang.xml` · `b2d04308c7fbe679ad4c76e7f7b78cd6eb5d7abad1ecc813f01d198165f3a7f5`

## Phân tích bất đồng


TV2 giữ nguyên nhãn sau khi nhóm rà vòng 2. XML của TV2 ở hai vòng có cùng SHA-256. Kết quả v1 phản ánh đồng thuận sau khi nhóm đã thảo luận.

- EC-TV4-01, clip_086 f0: TV1 sửa kiểu vạch track 0 từ solid sang dashed.
- EC-TV4-02, clip_086 f0: TV1 sửa màu vạch track 1 từ white sang yellow. Kappa của kiểu và màu vạch tăng từ 0,00 trên 69 cặp lên 1,00 trên 70 cặp.
- EC-TV4-03, clip_086 f37–f38: TV1 dùng một ID cho vạch L1 ở v1. Số lần đổi ID giảm từ 5 xuống 2.
