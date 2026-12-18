# Technical Validation Rules
## BELU WTP & Utility — Rev 00

## 1. Limit hierarchy
Không gộp các loại giới hạn thành một con số duy nhất:
1. Regulatory limit — yêu cầu pháp lý/giấy phép.
2. Design limit — giới hạn thiết kế hệ thống.
3. OEM limit — giới hạn do nhà sản xuất thiết bị quy định.
4. Chemical supplier limit — giới hạn của chương trình hóa chất.
5. Internal operating target — mục tiêu vận hành nội bộ đã phê duyệt.

Khi các giới hạn khác nhau, phải đánh giá phạm vi áp dụng và chọn giới hạn kiểm soát phù hợp; không mặc định giới hạn pháp lý là giới hạn bảo vệ thiết bị.

## 2. Calculation verification
Mọi phép tính phải kiểm tra:
- Basis: as CaCO3, as ion, active chemical, commercial product hay pure compound.
- Units: L, m3, kg, g, mg/L, meq/L, mmol/L, kPa, bar, kWh.
- Dimensional consistency.
- Boundary conditions and steady-state assumption.
- Flow and concentration measurement quality.
- Significant figures and uncertainty.
- Independent cross-check against mass balance or measured data.

## 3. Core equations and caveats

### 3.1 RO recovery
Recovery (%) = permeate flow / feed flow × 100.
Phải xác định rõ feed flow có bao gồm recycle hay không và dùng cùng thời điểm đo.

### 3.2 Apparent salt rejection
Salt rejection (%) = [1 − (permeate concentration / feed concentration)] × 100.
Conductivity có thể dùng làm chỉ báo thay thế trong điều kiện thành phần ion và nhiệt độ phù hợp; không đồng nhất conductivity với TDS tuyệt đối.

### 3.3 Softener hardness loading
Nếu hardness là mg/L as CaCO3 và volume là m3:
Equivalent load (eq) = hardness difference × volume / 50.
Nếu volume là L:
Equivalent load (eq) = hardness difference × volume / 50,000.
Phải dùng hardness thực tế trước/sau softener và xét volume đã xử lý.

### 3.4 Chemical dose
Product dosage (mg/L) = chemical product mass (kg) × 1,000 / water volume (m3).
Nếu cần active dosage, nhân với active mass fraction. Xác định rõ nồng độ dung dịch stock và khối lượng sản phẩm thương mại.

### 3.5 Charge balance error
CBE (%) = |sum cations − sum anions| / (sum cations + sum anions) × 100.
Tất cả ion phải quy đổi về meq/L; chỉ tính các ion đã được phân tích phù hợp.

### 3.6 Boiler blowdown
Ở trạng thái ổn định, blowdown có thể ước tính từ mass balance nước hoặc từ cycles of concentration khi giả định tracer phù hợp.
Không dùng conductivity ratio một cách máy móc nếu hóa chất xử lý, silica, phosphate hoặc chất rắn khác làm thay đổi quan hệ giữa conductivity và dissolved solids.

### 3.7 Cooling tower evaporation
Công thức kinh nghiệm E ≈ 0.00153 × C × ΔT (m3/h), với C là circulating flow (m3/h), ΔT là range (°C), chỉ là ước tính ban đầu. Drift, blowdown, windage và điều kiện vận hành phải được xét trong water balance.

## 4. Technical distinctions that must be taught
- pH vs alkalinity vs acidity.
- Hardness vs TDS vs conductivity.
- TSS vs turbidity.
- COD vs BOD vs TOC.
- Free chlorine vs combined chlorine vs total chlorine.
- DO vs ORP.
- Adsorption vs absorption.
- Coagulation vs flocculation.
- Softening vs demineralization.
- RO recovery vs salt rejection.
- Steam purity vs steam quality/dryness.
- Cooling tower range vs approach.
- Alarm vs trip/interlock.
- Calibration vs verification.

## 5. Known technical cautions
- Softener exchanges mainly Ca2+/Mg2+ for Na+; it does not remove chloride or sulfate anions.
- SDI15 is a particulate fouling tendency test, not a complete fouling or biofouling assessment.
- LSI/RSI are calcium carbonate saturation/stability indicators, not direct corrosion-rate measurements or universal scaling predictors.
- Free chlorine is primarily HOCl + OCl−; total chlorine includes free and combined chlorine.
- Steam dryness fraction and steam chemical purity are different properties.
- TDS meters commonly estimate TDS from conductivity using a conversion factor dependent on ionic composition.
- Empirical formulas must be labeled as estimates and validated against site measurements.
