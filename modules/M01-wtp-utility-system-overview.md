# M01 — WTP & UTILITY SYSTEM OVERVIEW / TỔNG QUAN HỆ THỐNG WTP & UTILITY
**Document ID / Mã tài liệu:** BELU-WTP-M01 | **Revision / Phiên bản:** 00 | **Level / Cấp độ:** L1–L3 | **Status / Trạng thái:** Training draft / Dự thảo đào tạo

## 1. Learning objectives / Mục tiêu học tập
By the end, learners can / Sau bài học, học viên có thể:
1. Define WTP, WWTP, process water and utility water. / Định nghĩa WTP, WWTP, nước công nghệ và nước utility.
2. Trace water from source to point of use and discharge. / Truy vết dòng nước từ nguồn đến điểm sử dụng và xả thải.
3. Read a simplified PFD and identify system boundaries. / Đọc PFD đơn giản và xác định ranh giới hệ thống.
4. Explain the purpose of key WTP and utility units. / Giải thích chức năng các công đoạn WTP và utility.
5. Build a basic water balance and identify missing measurements. / Lập cân bằng nước cơ bản và xác định các điểm đo còn thiếu.

## 2. Key definitions / Định nghĩa trọng tâm
| English term | Tiếng Việt | Definition / Định nghĩa |
|---|---|---|
| WTP — Water Treatment Plant | Trạm xử lý nước cấp | A facility that treats source water to meet defined end-use requirements. / Công trình xử lý nước nguồn để đáp ứng yêu cầu chất lượng tại điểm sử dụng. |
| WWTP — Wastewater Treatment Plant | Trạm xử lý nước thải | A facility that treats wastewater before reuse or discharge. / Công trình xử lý nước thải trước khi tái sử dụng hoặc xả thải. |
| Raw water | Nước thô | Water entering a treatment system before the relevant treatment steps. / Nước đi vào hệ thống trước các công đoạn xử lý tương ứng. |
| Process water | Nước công nghệ | Water used directly in manufacturing or product-related operations. / Nước sử dụng trực tiếp trong sản xuất hoặc công đoạn liên quan sản phẩm. |
| Utility water | Nước utility | Water serving support systems such as boiler, cooling, cleaning or general utilities. / Nước phục vụ hệ thống phụ trợ như lò hơi, cooling, vệ sinh hoặc utility chung. |
| Permeate | Nước thấm qua màng | The stream passing through an RO membrane. / Dòng nước đi qua màng RO. |
| Concentrate / Reject | Nước cô đặc / nước thải RO | The stream retaining most rejected dissolved constituents. / Dòng nước chứa phần lớn cấu tử hòa tan bị màng giữ lại. |
| Makeup water | Nước bổ sung | Water added to replace losses from a system. / Nước cấp bù cho lượng thất thoát của hệ thống. |
| Condensate | Nước ngưng | Water formed when steam releases latent heat and condenses. / Nước hình thành khi hơi nhả nhiệt ẩn và ngưng tụ. |
| System boundary | Ranh giới hệ thống | Defined physical and accounting limits for a process or balance. / Ranh giới vật lý và ranh giới hạch toán được xác định cho quá trình hoặc cân bằng. |

## 3. Typical plant water architecture / Kiến trúc hệ thống nước điển hình
A manufacturing-site water system may include / Hệ thống nước nhà máy có thể gồm:
1. Source and intake / Nguồn và điểm tiếp nhận.
2. Pretreatment: multimedia filtration, activated carbon and chemical conditioning / Tiền xử lý: lọc đa vật liệu, than hoạt tính và điều chỉnh hóa chất.
3. Softening or other hardness control / Làm mềm hoặc công nghệ kiểm soát độ cứng khác.
4. RO and post-treatment / RO và xử lý sau RO.
5. UV or other disinfection / UV hoặc công nghệ khử trùng khác.
6. Distribution and storage / Lưu trữ và phân phối.
7. End uses: process, boiler, cooling, cleaning / Điểm sử dụng: công nghệ, boiler, cooling, vệ sinh.
8. Wastewater collection, treatment, reuse or discharge / Thu gom, xử lý, tái sử dụng hoặc xả nước thải.

The actual sequence must follow approved site PFD/P&ID. / Trình tự thực tế phải theo PFD/P&ID được phê duyệt tại nhà máy.

## 4. Process diagrams / Sơ đồ công nghệ
- **PFD — Process Flow Diagram / Sơ đồ dòng công nghệ:** shows major equipment and process streams. / Thể hiện thiết bị chính và các dòng công nghệ.
- **P&ID — Piping and Instrumentation Diagram / Sơ đồ đường ống và thiết bị đo:** shows piping, valves, instruments, control loops and equipment connections. / Thể hiện đường ống, van, thiết bị đo, vòng điều khiển và kết nối thiết bị.
- **Water flow diagram / Sơ đồ dòng nước:** maps sources, users, reuse routes, losses and discharge. / Mô tả nguồn, điểm dùng, tuyến tái sử dụng, thất thoát và xả thải.

Training diagrams must be marked as simplified and must not replace controlled engineering drawings. / Sơ đồ đào tạo phải ghi rõ là sơ đồ đơn giản hóa và không thay thế bản vẽ kỹ thuật kiểm soát.

## 5. Water balance / Cân bằng nước
General balance / Phương trình tổng quát:

**Input + Generation = Output + Consumption + Accumulation**

**Đầu vào + Phát sinh = Đầu ra + Tiêu thụ + Tích lũy**

For a steady-state tank with no generation or consumption inside the boundary / Với bồn ở trạng thái ổn định, không có phát sinh hoặc tiêu thụ bên trong ranh giới:

**Total inflow ≈ Total outflow**

**Tổng lưu lượng vào ≈ Tổng lưu lượng ra**

Example / Ví dụ:
A WTP receives 100 m3/h. RO permeate is 72 m3/h and concentrate is 28 m3/h.  
Một hệ WTP nhận 100 m3/h. RO permeate là 72 m3/h và concentrate là 28 m3/h.

Check / Kiểm tra: 72 + 28 = 100 m3/h. The balance closes, assuming no unmeasured recycle, drain or accumulation. / Cân bằng khép kín nếu không có dòng recycle, xả hoặc tích lũy chưa đo.

RO recovery / Tỷ lệ thu hồi RO:

**Recovery (%) = Permeate flow / RO feed flow × 100**

= 72/100 × 100 = **72%**.

This is a simple example, not a recommended operating target. / Đây là ví dụ đơn giản, không phải mục tiêu vận hành khuyến nghị.

## 6. Key performance indicators / Chỉ số hiệu suất chính
- Water intake (m3/day) / Lượng nước đầu vào (m3/ngày).
- Water consumption by end use (m3/day) / Tiêu thụ nước theo điểm dùng.
- RO recovery (%) / Tỷ lệ thu hồi RO (%).
- Reuse ratio (%) / Tỷ lệ tái sử dụng (%).
- Water intensity (m3/ton product) / Suất tiêu hao nước (m3/tấn sản phẩm).
- Unaccounted water (%) / Tỷ lệ nước chưa đối soát (%).
- Treated-water compliance (%) / Tỷ lệ nước sau xử lý đạt yêu cầu (%).
- Utility water cost (currency/m3) / Chi phí nước utility (đồng/m3).

Define numerator, denominator, time basis and boundary for every KPI. / Với mỗi KPI phải xác định tử số, mẫu số, cơ sở thời gian và ranh giới tính.

## 7. Common errors / Sai lầm thường gặp
- Mixing process water and utility water specifications. / Dùng chung tiêu chuẩn nước công nghệ và nước utility.
- Adding flowmeters with different time bases. / Cộng lưu lượng đo ở các khoảng thời gian khác nhau.
- Counting recycle as new water intake. / Tính dòng recycle thành nước đầu vào mới.
- Ignoring tank-level changes and intermittent drains. / Bỏ qua thay đổi mức bồn và các dòng xả gián đoạn.
- Treating RO recovery as salt rejection. / Nhầm recovery RO với salt rejection.
- Using a simplified training diagram as an approved P&ID. / Dùng sơ đồ đào tạo thay cho P&ID được duyệt.

## 8. Practical exercise / Bài tập thực hành
Draw a site water map from source to final users. Identify every major flowmeter, tank, bypass, recycle and discharge point. / Vẽ bản đồ nước nhà máy từ nguồn đến điểm dùng cuối. Đánh dấu lưu lượng kế, bồn, bypass, recycle và điểm xả chính.

Deliverable / Sản phẩm: annotated water flow diagram and a first-pass daily water balance. / Sơ đồ dòng nước có chú thích và cân bằng nước sơ bộ theo ngày.

## 9. Assessment / Đánh giá
1. Explain the difference between WTP and WWTP. / Giải thích khác biệt giữa WTP và WWTP.
2. Explain permeate and concentrate. / Giải thích permeate và concentrate.
3. Calculate recovery when feed = 120 m3/h and permeate = 90 m3/h. / Tính recovery khi feed = 120 m3/h và permeate = 90 m3/h.
4. Name three reasons a water balance may not close. / Nêu ba lý do cân bằng nước không khép kín.

**Answer key / Đáp án:** 75%; possible causes include meter error, unsynchronized readings, unmeasured drains/recycle or tank accumulation. / 75%; nguyên nhân có thể gồm sai số đồng hồ, số đo không đồng bộ, dòng xả/recycle chưa đo hoặc thay đổi tồn chứa trong bồn.

## 10. References and site validation / Tài liệu tham khảo và xác minh tại nhà máy
Use approved site PFD/P&ID, water balance, equipment list, meter register and operating records. / Sử dụng PFD/P&ID, cân bằng nước, danh mục thiết bị, danh mục đồng hồ và hồ sơ vận hành đã duyệt.
