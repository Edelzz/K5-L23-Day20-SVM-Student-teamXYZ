# Báo cáo pre-label

- Model: YOLOE-26s-seg; Ultralytics 8.4.215; CPU; imgsz=1280; conf=0.25; schema defaults unverified before review
- Pre-label: TEAMXYZ_clip_354_model.xml (17 track)
- Đã sửa: TEAMXYZ_clip_354_review.xml (3 track)
- Đã review: 17/17 track pre-label

| Accept | Edit | Delete | Missed |
|---|---|---|---|
| 0 (0%) | 1 (6%) | 16 (94%) | 2 |

Tỉ lệ accept / edit / delete tính trên số track pre-label đã review.
Missed là số track chỉ có trong bản đã sửa. Số này phản ánh các track bỏ sót mà nhóm đã bổ sung.

## Model bỏ sót (dài nhất trước, chọn tối đa 3 điểm cho báo cáo)

| Track | Lớp | Frame | Số frame |
|---|---|---|---|
| #1 | traffic_light | f0–f49 | 50 |
| #2 | traffic_sign | f5–f49 | 40 |

## Chi tiết theo track

| Trạng thái | Track model | Track đã sửa | Lớp | Lý do sửa |
|---|---|---|---|---|
| edit | 0 | 0 | traffic_light | hình, thuộc tính |
| delete | 1 | — | traffic_light | — |
| delete | 2 | — | traffic_light | — |
| delete | 3 | — | traffic_light | — |
| delete | 4 | — | lane | — |
| delete | 5 | — | lane | — |
| delete | 6 | — | traffic_light | — |
| delete | 7 | — | traffic_light | — |
| delete | 8 | — | traffic_light | — |
| delete | 9 | — | lane | — |
| delete | 10 | — | road_curb | — |
| delete | 11 | — | traffic_light | — |
| delete | 12 | — | lane | — |
| delete | 13 | — | traffic_light | — |
| delete | 14 | — | road_curb | — |
| delete | 15 | — | lane | — |
| delete | 16 | — | traffic_light | — |

## Phạm vi đo và kiểm tệp

- TV2 đã xác nhận review toàn bộ 17 track gốc trên 50 frame; phép đo dùng đủ 17 track, không giới hạn `--reviewed-ids`.
- Tỷ lệ với 2 chữ số thập phân: Accept 0.00% · Edit 5.88% · Delete 94.12%. Bảng chính do script làm tròn từng tỷ lệ đến số nguyên.
- Missed là số track trong bản review không ghép được với bản model theo thuật toán; không coi các ID giống nhau ở hai lần xuất là bằng chứng cùng đối tượng.
- Bản review mới: 3 track, 140 track-frame hiện diện, đủ 50 frame, 1280×720; 0 lớp/thuộc tính sai schema.
- Làm sạch 4 trường metadata cá nhân ở bản review. Chuẩn hóa metadata Job33 theo Task33 đã đối chiếu; 0 thay đổi hình học, thuộc tính hoặc Track ID do xử lý metadata.
- Kết quả Accept/Edit/Delete/Missed trước và sau chuẩn hóa/scrub hoàn toàn giống nhau.
- XML model gốc được giữ nguyên từng byte; SHA-256: `571178a79facd7c687b622552d2d1b4304c7c00eaa3d9f02e5be59939c5d2a39`.
- XML cuối: `cvat_export/v1/TEAMXYZ_clip_354_thang.xml`, giống từng byte bản review đã làm sạch.
- Kiểm track tự động: 2 ứng viên; chi tiết theo mã: QCV-21=0, QCV-22=1, QCV-23=0, QCV-24=1. Đây chưa phải lỗi QC đã xác nhận; không tự suy ra quyết định nhóm.
- Bản sao trước cập nhật và báo cáo QC hiện tại được lưu cục bộ tại `out/tv2/review_354_update_01`.

### SHA-256 XML đầu vào sau làm sạch

- `TEAMXYZ_clip_354_model.xml`: `571178a79facd7c687b622552d2d1b4304c7c00eaa3d9f02e5be59939c5d2a39`
- `TEAMXYZ_clip_354_review.xml`: `efdafc97419189baf83dee1d11ab48a4472c31bbc903b18b70b836ba9d4a75b2`

### Lưu ý khi diễn giải phép ghép

- Track review `#1 traffic_light` không ghép được với track model: độ giống cao nhất theo script là 0.1520, dưới ngưỡng ghép `0.50`. Vì vậy script tính track này vào Missed; không suy ra từ con số này rằng model hoàn toàn chưa từng phát hiện đối tượng đó.
- Missed còn lại là `#2 traffic_sign`, không có track cùng lớp trong XML model. Giữ nguyên kết quả mặc định của script, không điều chỉnh số liệu thủ công.
