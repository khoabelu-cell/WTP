# Parameter Master Template
## BELU WTP & Utility — Rev 00

Dùng mẫu này cho từng thông số trong WTP, Boiler, Steam, Cooling Tower và Grasso. Mỗi parameter phải có ID duy nhất và nguồn giới hạn có thể truy xuất.

## 1. Parameter record

| Field | Required content |
|---|---|
| Parameter ID | Unique ID, e.g. WTP-CH-001 |
| System | Raw water / Filter / Softener / RO / Boiler / Cooling / Grasso |
| Process point | Sampling or measurement location |
| English name | Standard technical name |
| Vietnamese name | Tên tiếng Việt |
| Definition | Định nghĩa chính xác |
| Scientific principle | Nguyên lý đo hoặc cơ chế |
| Formula / chemical species | Công thức hoặc dạng tồn tại liên quan |
| Unit and basis | Unit and reporting basis, e.g. mg/L as CaCO3 |
| Method | Analytical/test method |
| Instrument | Online analyzer or portable/lab instrument |
| Sampling method | Grab/composite, sample conditioning |
| Frequency | Online / shift / daily / weekly / monthly / event-based |
| Normal target | Approved operating target |
| Alert limit | Early warning threshold |
| Action limit | Required intervention threshold |
| Shutdown/interlock | Only if approved and safety/design justified |
| Limit source | Regulation / Design / OEM / Supplier / Internal target |
| Process impact | Product, equipment, safety, environment, cost |
| Failure mechanisms | Scaling / corrosion / fouling / biological / hydraulic / instrument |
| Root causes | Evidence-based causes |
| Control/treatment | Operational or treatment response |
| Verification | How effectiveness is confirmed |
| Owner | Responsible role |
| Record | Logsheet, historian tag, lab report |
| Reference | P&ID, OEM manual, standard, method, SDS/COA |
| Revision | Revision and approval status |

## 2. Suggested parameter ID convention
- WTP-PH-###: physical parameters.
- WTP-CH-###: chemical parameters.
- WTP-MB-###: microbiological parameters.
- WTP-PR-###: process performance.
- BLR-###: boiler and steam.
- CWT-###: cooling tower.
- GRS-###: Grasso/refrigeration.
- INS-###: instrumentation and control.

## 3. Example — Total Hardness

| Field | Example |
|---|---|
| Parameter ID | WTP-CH-001 |
| System | Raw water / Softener outlet |
| English name | Total Hardness |
| Vietnamese name | Tổng độ cứng |
| Definition | Concentration of hardness-forming ions, mainly calcium and magnesium, reported as CaCO3 |
| Unit and basis | mg/L as CaCO3 |
| Method | EDTA titration or validated equivalent method |
| Scientific principle | Complexometric chelation of Ca2+/Mg2+ by EDTA |
| Process impact | Scale formation, heat-transfer loss, softener loading |
| Control/treatment | Ion exchange softening or another validated hardness-removal process |
| Verification | Compare inlet/outlet hardness, leakage trend and resin operating capacity |
| Limit source | Must be assigned for the actual point of use; no universal limit assumed |

## 4. Data quality rules
- Record date/time, operator, instrument ID and sample point.
- Record temperature when method or compensation requires it.
- Record detection limit and dilution factor when relevant.
- Never replace below-detection results with zero without a defined data rule.
- Keep raw readings and corrected/normalized results separately.
- Flag invalid, estimated, missing and manually entered values.
- Maintain calibration and reagent expiry records.

## 5. Review checklist
- [ ] Definition and unit basis are unambiguous.
- [ ] Method is suitable for expected range and matrix.
- [ ] Sampling point is representative.
- [ ] Frequency is risk-based.
- [ ] Limits have traceable source and approval.
- [ ] Response action is safe and documented.
- [ ] KPI and verification method are defined.
