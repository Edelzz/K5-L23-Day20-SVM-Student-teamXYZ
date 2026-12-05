# So với team-gold và quyết định

Team-gold: `TEAMXYZ_clip_086_team-gold.xml`

| Annotator | F1 (micro) | Điểm F1 /15 | ID switch | IDsw/100 track-frame |
|---|---|---|---|---|
| TEAMXYZ_clip_086_loc | 1,00 | 15,0 | 0 | 0,00 |
| TEAMXYZ_clip_086_thang | 0,63 | 5,5 | 2 | 2,86 |

F1 theo lớp:

| Annotator | Lớp | TP | FP | FN | F1 |
|---|---|---|---|---|---|
| TEAMXYZ_clip_086_loc | lane | 93 | 0 | 0 | 1,00 |
| TEAMXYZ_clip_086_loc | road_curb | 50 | 0 | 0 | 1,00 |
| TEAMXYZ_clip_086_thang | lane | 70 | 0 | 23 | 0,86 |
| TEAMXYZ_clip_086_thang | road_curb | 0 | 0 | 50 | 0,00 |
| TEAMXYZ_clip_086_thang | traffic_sign | 0 | 10 | 0 | 0,00 |

Kappa thuộc tính trên cặp khớp với gold (n = số cặp):

| Annotator | Thuộc tính | n | kappa |
|---|---|---|---|
| TEAMXYZ_clip_086_loc | lane.style | 93 | 1,00 |
| TEAMXYZ_clip_086_loc | lane.color | 93 | 1,00 |
| TEAMXYZ_clip_086_thang | lane.style | 70 | 1,00 |
| TEAMXYZ_clip_086_thang | lane.color | 70 | 1,00 |

## Phiếu QC 2

Mẫu kiểm: 64 nhãn (≥ 60) · lỗi nặng: 0 · lỗi chính: 4 (6,2%) · lỗi nhẹ: 0 · ca mơ hồ chờ duyệt: 0

**Quyết định: ↻ Rework** — lý do: lỗi chính 4/64 = 6,2% > 5%.

| Clip | Nhãn đã kiểm | Nhãn trong XML | Trạng thái mẫu |
|---|---:|---:|---|
| clip_086 | 8 | 143 | Đã lấy mẫu |
| clip_024 | 15 | 102 | Đã lấy mẫu |
| clip_089 | 6 | 148 | Đã lấy mẫu |
| clip_092 | 12 | 393 | Đã lấy mẫu |
| clip_308 | 10 | 231 | Đã lấy mẫu |
| clip_354 | 5 | 140 | Đã lấy mẫu |
| clip_421 | 8 | 350 | Đã lấy mẫu |

Chép số liệu vào memo 5 dòng (templates/decision.md). Rủi ro còn lại lấy từ thẻ metadata clip.

## Tệp đầu vào (SHA-256)

- `TEAMXYZ_clip_024_loc.xml` · `56f97522dedb2fb99f6c3bf4a616e0bd523c4aaab0504548a2bec0bf5511e454`
- `TEAMXYZ_clip_086_loc.xml` · `fb9265d6f989535124580d001ac56697bf7c734d1ffe4966fe57b5fa2c2385b2`
- `TEAMXYZ_clip_086_team-gold.xml` · `37f21801b01dd48c4ec002a21f06a0e5333fa33a2a9065e71e3e96296888442a`
- `TEAMXYZ_clip_086_thang.xml` · `b2d04308c7fbe679ad4c76e7f7b78cd6eb5d7abad1ecc813f01d198165f3a7f5`
- `TEAMXYZ_clip_089_loc.xml` · `f579c25ff66d9cfdac4fcec915531afd59ca74adb6559e0068996239781ad199`
- `TEAMXYZ_clip_092_loc.xml` · `5ef831ffbef8d1cf5781c538f7d337918d523f9af36c84a5601c0d584ecca452`
- `TEAMXYZ_clip_308_thang.xml` · `4f404f60657adc70aaa0a9f5a4b8396a8efb923022ead1cbeaf77401b71c10b9`
- `TEAMXYZ_clip_354_thang.xml` · `7e7177572b0c8c0a255e277fd8166facee88e4d64f7173613ebc394f282d145c`
- `TEAMXYZ_clip_421_thang.xml` · `5f817c57e94b013a9ea6f7db8d55607c4f47553916e03d5add262f9338e7e781`
- `qc2_sheet.csv` · `e0a18cbda093ec2085195934c2dd25ad7a26b8cdf766cf5a31a387236d248f97`
