# Module Development Standard
## BELU WTP & Utility Training — Rev 00

## 1. Purpose
Chuẩn hóa cách biên soạn 20 module để đảm bảo mỗi bài học có logic thống nhất, có thể giảng dạy, thực hành và đánh giá.

## 2. Required module template

### 2.1 Document control
- Module ID:
- Module title:
- Revision:
- Owner:
- Technical reviewer:
- Approver:
- Effective date:
- Target roles/levels:
- Prerequisites:

### 2.2 Learning objectives
Viết bằng động từ có thể đánh giá: define, explain, calculate, identify, measure, operate, diagnose, verify, optimize. Tránh mục tiêu chung chung như “understand well”.

### 2.3 Definitions
Mỗi thuật ngữ phải gồm:
- English term / Vietnamese term.
- Precise definition.
- Unit or symbol (if applicable).
- Related terms and common confusion.
- Industrial example.

### 2.4 Scientific principles
- Governing law/equation.
- Assumptions and boundary conditions.
- Mechanism and cause-effect chain.
- Limitations and uncertainty.
- Relevant diagram or process illustration.

### 2.5 Process and equipment
- Process flow and system boundary.
- Equipment function and construction.
- Design basis and operating envelope.
- Critical components and failure modes.
- Safety-critical elements.

### 2.6 Parameter register
Mỗi parameter phải mô tả: definition, significance, unit, measurement method, sampling point, frequency, instrument, normal/alert/action limit, source of limit, impact, response and record.

### 2.7 Calculation standard
Mỗi công thức bắt buộc có:
1. Equation.
2. Variable definitions.
3. Units and conversion.
4. Assumptions.
5. Validity range.
6. Worked example.
7. Reasonableness check.
8. Common calculation errors.

### 2.8 Measurement and QA/QC
- Sampling procedure and representativeness.
- Instrument suitability and range.
- Calibration/verification requirements.
- Blank/duplicate/standard checks as relevant.
- Result validation and data rejection criteria.
- Recordkeeping and traceability.

### 2.9 Troubleshooting
Dùng trình tự:
1. Confirm symptom and instrument validity.
2. Establish baseline and operating conditions.
3. Identify plausible failure mechanisms.
4. Rank hypotheses by evidence/risk.
5. Perform safe discriminating checks.
6. Correct root cause under approved procedure.
7. Verify performance recovery.
8. Record CAPA and prevent recurrence.

### 2.10 Practical and assessment
- Classroom knowledge check.
- Calculation exercise.
- Field demonstration.
- Abnormal scenario.
- Safety-critical pass/fail criteria.
- Trainer observation sheet.

## 3. Required diagrams
Tùy module, bổ sung:
- PFD/P&ID excerpt.
- Mass/energy balance diagram.
- Chemical reaction pathway.
- Equipment cutaway or operating schematic.
- Control loop / cause-and-effect diagram.
- Troubleshooting decision tree.

Chỉ sử dụng bản vẽ được phép phát hành; đánh dấu “training copy” nếu không phải bản kiểm soát.

## 4. Writing and technical quality rules
- Dùng SI units; ghi rõ basis, ví dụ mg/L as CaCO3.
- Không dùng ppm thay mg/L khi chưa nêu giả định về dung dịch.
- Phân biệt concentration, load, dosage, residual và consumption.
- Phân biệt removal efficiency, recovery và rejection.
- Phân biệt alarm, action limit, trip và regulatory limit.
- Nêu rõ mọi empirical formula là công thức ước tính.
- Không tự đặt operating limit nếu chưa có design/OEM/chemical/site basis.
- Không khuyến nghị thao tác hóa chất nguy hiểm nếu thiếu SDS, PPE, compatibility và approved SOP.

## 5. Review checklist
- [ ] Learning objectives are measurable.
- [ ] Definitions are technically correct and consistent.
- [ ] Equations, units and dimensional consistency checked.
- [ ] Assumptions and limitations disclosed.
- [ ] Parameters have traceable limit sources.
- [ ] Sampling and measurement methods are specified.
- [ ] Troubleshooting follows safe diagnostic logic.
- [ ] Practical exercises reflect actual equipment.
- [ ] Assessment criteria are measurable.
- [ ] References and revision history are complete.
