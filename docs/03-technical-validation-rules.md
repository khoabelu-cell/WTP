# TECHNICAL VALIDATION RULES / QUY TẮC THẨM ĐỊNH KỸ THUẬT
## BELU WTP & Utility | Rev 01

## 1. Limit hierarchy / Phân cấp giới hạn
Never combine different limit types into one value. / Không gộp các loại giới hạn thành một giá trị:
1. **Regulatory Limit / Giới hạn pháp lý:** Statutory, permit or regulatory requirement. / Yêu cầu pháp luật, giấy phép hoặc quy chuẩn.
2. **Design Limit / Giới hạn thiết kế:** Approved process/equipment design limit. / Giới hạn theo thiết kế công nghệ/thiết bị đã duyệt.
3. **OEM Limit / Giới hạn OEM:** Manufacturer's permitted operating envelope. / Vùng vận hành cho phép của nhà sản xuất.
4. **Chemical Supplier Limit / Giới hạn nhà cung cấp hóa chất:** Limit for a specific product/program. / Giới hạn của sản phẩm/chương trình hóa chất cụ thể.
5. **Internal Operating Target / Mục tiêu nội bộ:** Approved site operating target. / Mục tiêu vận hành nội bộ đã duyệt.

A discharge limit is not automatically an equipment-protection limit. / Giới hạn xả thải không mặc nhiên là giới hạn bảo vệ thiết bị.

## 2. Calculation verification / Xác minh phép tính
Check basis (as CaCO3, as ion, active chemical, commercial product or pure compound), units, dimensional consistency, boundary conditions, steady-state assumptions, measurement quality, significant figures and uncertainty. Cross-check with mass balance or independent data. / Kiểm tra cơ sở quy đổi, đơn vị, thứ nguyên, điều kiện biên, giả định ổn định, chất lượng phép đo, chữ số có nghĩa và độ không đảm bảo. Đối chiếu bằng cân bằng khối lượng hoặc dữ liệu độc lập.

## 3. Core equations and caveats / Công thức cốt lõi và lưu ý

### 3.1 RO recovery / Tỷ lệ thu hồi RO
Recovery (%) = permeate flow / feed flow × 100. / Recovery (%) = lưu lượng permeate / lưu lượng feed × 100. Define whether feed includes recycle and use synchronized readings. / Xác định feed có bao gồm recycle hay không và dùng số đo đồng bộ.

### 3.2 Apparent salt rejection / Tỷ lệ loại muối biểu kiến
Salt rejection (%) = [1 − (permeate concentration / feed concentration)] × 100. / Salt rejection (%) = [1 − (nồng độ permeate / nồng độ feed)] × 100. Conductivity is only a proxy when ionic composition and temperature make comparison valid; conductivity is not absolute TDS. / Conductivity chỉ là chỉ báo thay thế khi thành phần ion và nhiệt độ phù hợp; conductivity không phải TDS tuyệt đối.

### 3.3 Softener hardness loading / Tải độ cứng softener
For hardness in mg/L as CaCO3 and volume in m3: Equivalent load (eq) = hardness difference × volume / 50. / Với độ cứng mg/L as CaCO3 và thể tích m3: tải tương đương (eq) = chênh lệch độ cứng × thể tích / 50.  
For volume in litres, divide by 50,000. / Nếu thể tích tính bằng lít, chia cho 50.000. Use actual inlet/outlet hardness and treated volume. / Dùng chênh lệch độ cứng thực tế và thể tích đã xử lý.

### 3.4 Chemical dosage / Liều hóa chất
Product dosage (mg/L) = chemical product mass (kg) × 1,000 / water volume (m3). / Liều sản phẩm (mg/L) = khối lượng hóa chất thương phẩm (kg) × 1.000 / thể tích nước (m3). For active dosage, multiply by active mass fraction. / Muốn tính liều hoạt chất, nhân với phần khối lượng hoạt chất. State stock concentration and mass basis. / Nêu nồng độ stock và cơ sở khối lượng.

### 3.5 Charge balance error / Sai số cân bằng điện tích
CBE (%) = |sum cations − sum anions| / (sum cations + sum anions) × 100. Convert all included ions to meq/L. / Quy đổi tất cả ion tham gia về meq/L.

### 3.6 Boiler blowdown / Xả đáy lò hơi
At steady state, estimate using water mass balance or cycles of concentration only when tracer assumptions are valid. Do not blindly use conductivity ratios if treatment chemicals, silica or phosphate distort the relationship. / Ở trạng thái ổn định, ước tính bằng cân bằng nước hoặc COC khi giả định chất chỉ thị phù hợp. Không dùng máy móc tỷ lệ conductivity nếu hóa chất xử lý, silica hoặc phosphate làm sai lệch quan hệ.

### 3.7 Cooling tower evaporation / Bay hơi tháp giải nhiệt
Empirical estimate / Công thức kinh nghiệm: **E ≈ 0.00153 × C × ΔT (m3/h)**, where C is circulating flow (m3/h) and ΔT is range (°C). This is an initial estimate; include drift, blowdown, windage and actual conditions in the water balance. / Trong đó C là lưu lượng tuần hoàn (m3/h), ΔT là range (°C). Đây chỉ là ước tính ban đầu; cân bằng nước phải xét drift, blowdown, thất thoát do gió và điều kiện thực tế.

## 4. Critical distinctions / Các phân biệt trọng yếu
- pH vs alkalinity vs acidity / pH, độ kiềm và tính acid.
- Hardness vs TDS vs conductivity / Độ cứng, TDS và conductivity.
- TSS vs turbidity / TSS và độ đục.
- COD vs BOD vs TOC / COD, BOD và TOC.
- Free vs combined vs total chlorine / Chlorine tự do, kết hợp và tổng.
- DO vs ORP / DO và ORP.
- Adsorption vs absorption / Hấp phụ và hấp thụ.
- Coagulation vs flocculation / Keo tụ và tạo bông.
- Softening vs demineralization / Làm mềm và khử khoáng.
- RO recovery vs salt rejection / Recovery và salt rejection RO.
- Steam purity vs dryness / Độ tinh khiết và độ khô hơi.
- Cooling range vs approach / Range và approach cooling.
- Alarm vs trip/interlock / Cảnh báo và dừng bảo vệ/liên động.
- Calibration vs verification / Hiệu chuẩn và xác minh.

## 5. Technical cautions / Lưu ý kỹ thuật
- A softener primarily exchanges Ca2+/Mg2+ for Na+; it does not remove chloride or sulfate anions. / Softener chủ yếu trao đổi Ca2+/Mg2+ lấy Na+; không loại bỏ anion chloride hoặc sulfate.
- SDI15 indicates particulate fouling tendency, not all scaling, organic fouling or biofouling. / SDI15 phản ánh xu hướng fouling do hạt, không phản ánh đầy đủ cáu cặn, fouling hữu cơ hoặc sinh học.
- LSI/RSI indicate calcium-carbonate saturation/stability, not direct corrosion rates or universal scaling predictions. / LSI/RSI phản ánh xu hướng bão hòa/ổn định CaCO3, không phải tốc độ ăn mòn trực tiếp hoặc dự báo cáu cặn cho mọi hệ.
- Free chlorine is primarily HOCl + OCl−; total chlorine includes free and combined chlorine. / Chlorine tự do chủ yếu gồm HOCl + OCl−; chlorine tổng gồm chlorine tự do và kết hợp.
- Steam dryness fraction differs from chemical steam purity. / Độ khô hơi khác độ tinh khiết hóa học của hơi.
- TDS meters commonly estimate TDS from conductivity using composition-dependent factors. / Máy TDS thường ước tính TDS từ conductivity bằng hệ số phụ thuộc thành phần ion.
- Empirical formulas are estimates and require site validation. / Công thức kinh nghiệm là ước tính và cần xác minh tại nhà máy.
