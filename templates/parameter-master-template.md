# PARAMETER MASTER TEMPLATE / BIỂU MẪU DANH MỤC THÔNG SỐ
## BELU WTP & Utility | Rev 01

Use this controlled template for WTP, boiler, steam, cooling tower and Grasso parameters. Every parameter requires a unique ID and traceable limit source. / Dùng biểu mẫu này cho thông số WTP, boiler, hơi, cooling tower và Grasso. Mỗi thông số phải có mã duy nhất và nguồn giới hạn truy xuất được.

## 1. Parameter record / Hồ sơ thông số
| Field / Trường | Required content / Nội dung bắt buộc |
|---|---|
| Parameter ID / Mã | Unique identifier / Mã định danh duy nhất |
| System / Hệ thống | Raw water, filter, softener, RO, boiler, cooling, Grasso / Nước thô, lọc, softener, RO, boiler, cooling, Grasso |
| Process point / Điểm công nghệ | Sampling or measurement location / Vị trí lấy mẫu hoặc đo |
| English name / Tên Anh | Standard technical name / Tên kỹ thuật chuẩn |
| Vietnamese name / Tên Việt | Approved equivalent / Tên tương đương được thống nhất |
| Definition / Định nghĩa | Precise bilingual definition / Định nghĩa chính xác song ngữ |
| Scientific principle / Nguyên lý | Measurement or process mechanism / Nguyên lý đo hoặc cơ chế quá trình |
| Formula/species / Công thức | Relevant formula or species / Công thức hoặc dạng hóa học |
| Unit and basis / Đơn vị | e.g. mg/L as CaCO3 / ví dụ mg/L tính theo CaCO3 |
| Method / Phương pháp | Analytical or test method / Phương pháp phân tích hoặc kiểm tra |
| Instrument / Thiết bị | Online, portable or laboratory / Online, cầm tay hoặc phòng lab |
| Sampling / Lấy mẫu | Grab/composite and conditioning / Mẫu tức thời/mẫu tổ hợp và điều kiện mẫu |
| Frequency / Tần suất | Online, shift, daily, weekly, monthly or event-based / Online, theo ca, ngày, tuần, tháng hoặc sự kiện |
| Normal target / Mục tiêu | Approved operating target / Mục tiêu đã duyệt |
| Alert limit / Cảnh báo | Early warning threshold / Ngưỡng cảnh báo sớm |
| Action limit / Hành động | Required intervention threshold / Ngưỡng phải can thiệp |
| Shutdown/interlock / Dừng-liên động | Approved safety/design threshold only / Chỉ dùng ngưỡng an toàn/thiết kế đã duyệt |
| Limit source / Nguồn giới hạn | Regulatory, design, OEM, supplier or internal / Pháp lý, thiết kế, OEM, nhà cung cấp hoặc nội bộ |
| Process impact / Ảnh hưởng | Product, equipment, safety, environment, cost / Sản phẩm, thiết bị, an toàn, môi trường, chi phí |
| Failure mechanisms / Cơ chế lỗi | Scaling, corrosion, fouling, biological, hydraulic, instrument / Cáu cặn, ăn mòn, fouling, sinh học, thủy lực, thiết bị đo |
| Root causes / Nguyên nhân | Evidence-based causes / Nguyên nhân dựa trên bằng chứng |
| Control/treatment / Kiểm soát | Approved response / Hành động đã duyệt |
| Verification / Xác minh | Method to confirm effectiveness / Cách xác nhận hiệu quả |
| Owner / Phụ trách | Responsible role / Vị trí chịu trách nhiệm |
| Record / Hồ sơ | Logsheet, historian tag, lab report / Nhật ký, historian, báo cáo lab |
| Reference / Tham chiếu | P&ID, OEM manual, standard, method, SDS/COA / P&ID, OEM, tiêu chuẩn, phương pháp, SDS/COA |
| Revision / Phiên bản | Revision and approval status / Phiên bản và trạng thái phê duyệt |

## 2. Parameter ID convention / Quy ước mã
- WTP-PH-### physical / vật lý.
- WTP-CH-### chemical / hóa học.
- WTP-MB-### microbiological / vi sinh.
- WTP-PR-### process performance / hiệu suất quá trình.
- BLR-### boiler and steam / lò hơi và hơi.
- CWT-### cooling tower / tháp giải nhiệt.
- GRS-### Grasso and refrigeration / Grasso và hệ thống lạnh.
- INS-### instrumentation and control / thiết bị đo và điều khiển.

## 3. Example — Total Hardness / Ví dụ — Tổng độ cứng
| Field / Trường | Example / Ví dụ |
|---|---|
| Parameter ID / Mã | WTP-CH-001 |
| System / Hệ thống | Raw water / softener outlet — Nước thô / đầu ra softener |
| English name / Tên Anh | Total Hardness |
| Vietnamese name / Tên Việt | Tổng độ cứng |
| Definition / Định nghĩa | Concentration of hardness-forming ions, mainly calcium and magnesium, reported as CaCO3. / Nồng độ các ion gây độ cứng, chủ yếu calcium và magnesium, quy đổi theo CaCO3. |
| Unit / Đơn vị | mg/L as CaCO3 |
| Method / Phương pháp | EDTA titration or validated equivalent / Chuẩn độ EDTA hoặc phương pháp tương đương đã xác nhận |
| Principle / Nguyên lý | Complexometric chelation of Ca2+/Mg2+ by EDTA. / Tạo phức chelate giữa EDTA với Ca2+/Mg2+. |
| Impact / Ảnh hưởng | Scale formation, heat-transfer loss and softener loading. / Cáu cặn, giảm truyền nhiệt và tăng tải softener. |
| Control / Kiểm soát | Ion exchange softening or validated alternative. / Làm mềm trao đổi ion hoặc công nghệ thay thế đã xác nhận. |
| Verification / Xác minh | Compare inlet/outlet hardness, leakage trend and resin capacity. / So sánh độ cứng đầu vào/ra, xu hướng leakage và dung lượng resin. |
| Limit source / Nguồn giới hạn | Assign by actual point of use; no universal limit assumed. / Xác định theo điểm sử dụng; không giả định giới hạn chung. |

## 4. Data quality rules / Quy tắc chất lượng dữ liệu
Record date/time, operator, instrument ID and sample point. Record temperature when required. Record detection limit and dilution factor. Do not replace below-detection results with zero without a defined rule. Keep raw and normalized data separately. Flag invalid, estimated, missing and manually entered data. Maintain calibration and reagent expiry records. / Ghi ngày giờ, người thực hiện, mã thiết bị và điểm lấy mẫu. Ghi nhiệt độ khi cần. Ghi giới hạn phát hiện và hệ số pha loãng. Không tự thay kết quả dưới giới hạn phát hiện bằng số 0. Lưu riêng dữ liệu gốc và dữ liệu chuẩn hóa. Đánh dấu dữ liệu lỗi, ước tính, thiếu hoặc nhập thủ công. Duy trì hồ sơ hiệu chuẩn và hạn dùng thuốc thử.

## 5. Review checklist / Danh sách kiểm tra
- [ ] Definition and unit basis are unambiguous / Định nghĩa và cơ sở đơn vị rõ ràng.
- [ ] Method suits expected range and matrix / Phương pháp phù hợp dải đo và nền mẫu.
- [ ] Sampling point is representative / Điểm lấy mẫu đại diện.
- [ ] Frequency is risk-based / Tần suất dựa trên rủi ro.
- [ ] Limits have traceable source and approval / Giới hạn có nguồn và phê duyệt truy xuất được.
- [ ] Response is safe and documented / Hành động an toàn và có hồ sơ.
- [ ] KPI and verification are defined / KPI và cách xác minh được xác định.
