# BELU WTP & Utility Training Master

Hệ thống tài liệu đào tạo và quản lý kỹ thuật cho Water Treatment Plant (WTP), Boiler, Steam & Condensate, Cooling Tower và Grasso/Refrigeration.

## Mục tiêu
Xây dựng năng lực theo chuỗi: **Understand → Measure → Operate → Troubleshoot → Optimize**.

## Cấu trúc repository
- [Training Framework](docs/01-training-framework.md): chương trình đào tạo tổng thể 20 module.
- [Module Development Standard](docs/02-module-development-standard.md): cấu trúc chuẩn để biên soạn từng bài học.
- [Parameter Master Template](templates/parameter-master-template.md): mẫu quản lý thông số.
- [Technical Validation Rules](docs/03-technical-validation-rules.md): quy tắc xác minh công thức, giới hạn và dữ liệu.

## Phạm vi
Raw water, pretreatment, filtration, activated carbon, softener, RO, UV/disinfection, boiler, steam, condensate, cooling tower, Grasso/refrigeration, instrumentation, automation, safety, troubleshooting và utility optimization.

## Nguyên tắc kiểm soát tài liệu
1. Phân biệt Regulatory Limit, Design Limit, OEM Limit, Chemical Supplier Limit và Internal Operating Target.
2. Không sử dụng giá trị tham khảo làm giới hạn vận hành chính thức khi chưa xác minh.
3. Mọi công thức phải có định nghĩa biến, đơn vị, điều kiện áp dụng và ví dụ.
4. Mọi SOP phải được đối chiếu với P&ID, datasheet, hướng dẫn OEM, SDS/COA và quy trình EHS hiện hành.
5. Tài liệu hiện tại là khung đào tạo; cần technical review và site validation trước khi ban hành chính thức.

## Version
- Framework: Rev 00
- Status: Draft for technical development and site validation
