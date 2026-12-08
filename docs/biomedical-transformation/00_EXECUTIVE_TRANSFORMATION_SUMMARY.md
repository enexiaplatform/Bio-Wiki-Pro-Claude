# M00 | Hồ sơ quyết định của nhà sáng lập

**Dự thảo ngày 08/12/2026 · Phạm vi phê duyệt là thiết kế.** Văn bản hiện hành về sản phẩm và thương mại vẫn là [Product Source of Truth](../PRODUCT_SOURCE_OF_TRUTH.md). Các mô hình dưới đây là đề xuất. R001 là tình huống kiểm tra thiết kế trên giấy.

## A. Quyết định chiến lược

Atlas hiện giúp các đơn vị sản xuất chịu sự quản lý lập kế hoạch cho phòng kiểm nghiệm. Đề xuất 2.0 chuyển trọng tâm sang hạ tầng nghiên cứu y sinh. Kết quả đầu tiên cần tạo được là một hồ sơ nghiên cứu mà người thứ hai có thể lần ngược từ câu hỏi đến bài báo, bối cảnh, kết quả trái chiều và phần còn chưa rõ.

Đề nghị giữ cùng kho mã, tách miền nghiệp vụ nghiên cứu. Cách này tận dụng giao diện, kiểm thử và công cụ PostgreSQL hiện có, đồng thời cho phép vận hành các tuyến trả phí cũ trong lúc đánh giá miền mới. Đổi trực tiếp toàn bộ ứng dụng sẽ ràng buộc quá trình thử nghiệm với quyền lợi khách hàng. Tách ngay ứng dụng mới sẽ tăng chi phí vận hành trước khi chứng minh được nhu cầu. Nhà sáng lập có thể bắt đầu bằng một câu hỏi và một tập tài liệu nhỏ, dùng thời gian rà soát của chuyên gia làm giới hạn mở rộng.

## B. Xử lý tài sản hiện hữu

| Tài sản | Hiện trạng | Đề xuất | Lý do | Rủi ro cần kiểm soát |
|---|---|---|---|---|
| Nội dung Academy, Blog và Deliverables | 105 + 125 + 119 tệp được Git quản lý | Giữ nguyên bản, thẩm định từng mục trước tái sử dụng | Giữ liên kết, ngữ cảnh và quyền tải | Quyền tái phân phối và khả năng áp dụng vào y sinh |
| Công cụ lập kế hoạch phòng kiểm nghiệm | Quy tắc và đầu ra chuyên ngành sản xuất | Bảo tồn theo miền cũ | Khách hàng có thể còn phụ thuộc | Đổi ngữ nghĩa hoặc mất đầu ra |
| Danh tính, phiên và quyền mua | Express, PostgreSQL và tích hợp Stripe | Giữ hợp đồng hiện tại, thiết kế quyền nghiên cứu riêng | Tách quyền truy cập khỏi tư cách người duyệt khoa học | Nâng quyền ngoài ý muốn |
| Thành phần giao diện và tìm kiếm | React, Vite, danh mục nội dung | Tái sử dụng có chọn lọc | Giảm công xây dựng | Mang theo bộ lọc hoặc nhãn công nghiệp |
| Ánh xạ bằng chứng | Liên kết phục vụ quyết định chất lượng | Xây mới mô hình phát biểu khoa học có nguồn | Cần biểu diễn cả bất định và kết quả trái chiều | Hiểu nhầm quan hệ là nhân quả |

## C. Sáu góc nhìn kiến trúc đề xuất

| Góc nhìn | Luồng và điểm kiểm soát |
|---|---|
| Hệ sinh thái | Atlas dùng chung → BioBot (phát hiện sớm), BioDefense (phòng nhiễm khuẩn), BioRestore (bảo vệ và phục hồi chức năng) |
| Tri thức | Phân tử → tế bào → mô/cơ quan. Cơ chế bệnh nối các cấp độ này với kỹ thuật y sinh và nghiên cứu chuyển giao. |
| Sản phẩm | Library định danh đối tượng → Evidence kiểm tra phát biểu → Intelligence đối chiếu khoảng trống → Research Studio lập hồ sơ → Innovation theo dõi chương trình |
| Đồ thị | Thực thể ← phát biểu có ngữ cảnh → thực thể. Mỗi phát biểu nối tới bản ghi nguồn, phiên bản và lịch sử duyệt. |
| Nhập liệu | Khám phá → đối chiếu định danh → phân loại quyền → trích dẫn vị trí → hàng đợi kiểm tra → công bố theo trạng thái duyệt |
| Nghiên cứu | Câu hỏi → tiêu chí tìm và loại → bảng chứng cứ và mâu thuẫn → giả thuyết → phản biện → hồ sơ có phiên bản → quyết định tiếp tục hoặc dừng |

## D. Bảng giao tài liệu

“Có” nghĩa là đã có tài liệu thiết kế trong gói M00. Cột cuối ghi giới hạn của bằng chứng hoặc cổng kế tiếp.

| Tài liệu | Trạng thái | Bằng chứng để duyệt | Vấn đề còn lại |
|---|---|---|---|
| [00](00_EXECUTIVE_TRANSFORMATION_SUMMARY.md) | Có | Quyết định cấp sản phẩm | Nhà sáng lập duyệt |
| [01](01_EXISTING_PLATFORM_AUDIT.md) | Có | Kiểm kê từ Git | Dữ liệu vận hành thực tế |
| [02](02_LEGACY_PRESERVATION_PLAN.md) | Có | Phân loại và đường phục hồi | Diễn tập khôi phục |
| [03](03_PRODUCT_VISION_AND_SOURCE_OF_TRUTH.md) | Có | Định vị mới dạng dự thảo | Phê duyệt chính thức |
| [04](04_BIOMEDICAL_SCIENTIFIC_FRAMEWORK.md) | Có | Sáu miền tri thức | Phản biện chuyên ngành |
| [05](05_PRODUCT_ARCHITECTURE_AND_MODULES.md) | Có | Trách nhiệm năm mô-đun | Kiểm chứng nhu cầu |
| [06](06_INFORMATION_ARCHITECTURE_AND_UX.md) | Có | Luồng và khung màn hình | Kiểm thử người dùng |
| [07](07_BIOMEDICAL_ONTOLOGY.md) | Có | Định danh và từ vựng quan hệ | Đối chiếu phiên bản ontology |
| [08](08_KNOWLEDGE_GRAPH_AND_DATA_MODEL.md) | Có | Mô hình dữ liệu logic | Đo tải trên dữ liệu thật được phép |
| [09](09_SCIENTIFIC_EVIDENCE_AND_PROVENANCE.md) | Có | Quy trình duyệt phát biểu | Tìm chuyên gia |
| [10](10_DATA_SOURCE_AND_INGESTION_STRATEGY.md) | Có | Quyền và vòng đời nguồn | Xác nhận điều khoản trước nhập liệu |
| [11](11_AI_ARCHITECTURE_AND_GUARDRAILS.md) | Có | Quy tắc dùng AI | Đánh giá đầu ra trước kích hoạt |
| [12](12_RESEARCH_STUDIO_AND_WORKFLOWS.md) | Có | Luồng lập hồ sơ | Chạy thử có người dùng |
| [13](13_INNOVATION_PROGRAM_PORTFOLIO.md) | Có | Ranh giới ba chương trình | Quyền sở hữu tên |
| [14](14_R001_ICU_BIOPROTECTION_BLUEPRINT.md) | Có | R001 minh họa | Thẩm định khoa học |
| [15](15_TECHNICAL_ARCHITECTURE_AND_MIGRATION.md) | Có | Phương án di trú | Thử hoàn tác trong môi trường riêng |
| [16](16_SECURITY_PRIVACY_BIOSAFETY_AND_ETHICS.md) | Có | Ranh giới dữ liệu và an toàn | Đánh giá pháp lý theo thị trường |
| [17](17_BUSINESS_MODEL_AND_OPERATING_COSTS.md) | Có | Kịch bản chi phí | Xác nhận đơn giá và ngân sách |
| [18](18_MASTER_DEVELOPMENT_ROADMAP.md) | Có | Điều kiện ra từng mốc | Phê duyệt theo mốc |
| [19](19_DECISION_REGISTER.md) | Có | Sổ quyết định | Chủ sở hữu chốt quyết định mở |
| [20](20_M00_ACCEPTANCE_AND_QA_REPORT.md) | Có | Ma trận AC01–AC35 | Phê duyệt độc lập bên ngoài |

## E. Kết quả nghiệm thu thiết kế

35 tiêu chí đã đối chiếu, 33 đạt và 2 đạt một phần. Không có tiêu chí ở trạng thái thất bại, chưa kiểm hoặc chờ cổng bên ngoài trong ma trận. AC12 xác nhận phạm vi thay đổi qua Git, chưa đối chứng hệ thống đang vận hành. AC21 đã phân tích nguồn dữ liệu, còn phải xác minh điều khoản áp dụng tại thời điểm sử dụng. Phê duyệt của nhà sáng lập, quyền khai thác tài liệu cụ thể và phản biện khoa học là các cổng riêng. [Ma trận theo từng tiêu chí](20_M00_ACCEPTANCE_AND_QA_REPORT.md)

## F. Quyết định cần nhà sáng lập

D01 chặn khởi động M01. D10 chọn CAUTI, CLABSI hoặc hoãn chọn trước khi biên tập dữ liệu chuyên biệt. Có thể phê duyệt thiết kế tách miền, yêu cầu sửa hoặc tiếp tục định hướng hiện tại. Khuyến nghị phê duyệt thiết kế để thử nghiệm trong phạm vi nhỏ. Việc trì hoãn giữ dự án ở bước thiết kế. Với D02–D09, có thể lần lượt giữ các nghĩa vụ cũ, để trống vị trí chuyên gia, duy trì chi phí dịch vụ tăng thêm bằng 0, loại nguồn chưa rõ quyền, giới hạn mục đích nghiên cứu, dùng mô hình quan hệ, hoãn chọn cách thu tiền và biên tập thủ công. Sổ quyết định ghi người chịu trách nhiệm, lựa chọn, lý do và hệ quả của từng phương án. [Sổ quyết định D01–D10](19_DECISION_REGISTER.md)

## G. Rủi ro và điều kiện bên ngoài

| Nhóm | Tín hiệu phải dừng hoặc thu hẹp phạm vi |
|---|---|
| Kỹ thuật | Tuyến nghiên cứu làm đổi quyền tải hoặc quyền mua hiện hữu. Cô lập tính năng và kiểm tra lại các tuyến cũ. |
| Khoa học | Hai kết quả dùng tiêu chí đầu ra khác nhau bị gắn nhãn mâu thuẫn. Trả về hàng đợi duyệt và giữ cả hai nguồn. |
| Tài chính | Công biên tập vượt quỹ giờ. Giảm số bản ghi trước khi mua dịch vụ. |
| Quyền riêng tư | Bản ghi chứa thông tin bệnh nhân, khách hàng hoặc tài sản mật của bên thứ ba. Loại khỏi bộ dữ liệu nghiên cứu. |
| An toàn sinh học | Đề xuất cần thực nghiệm hoặc hướng dẫn thao tác sinh học. Dừng ở câu hỏi tổng quan và chuyển yêu cầu thẩm định đến người có thẩm quyền. |
| Pháp lý | Điều khoản dữ liệu không rõ hoặc đầu ra được dùng để chỉ định điều trị. Chặn xuất bản cho mục đích đó. |
| Thẩm định bên ngoài | Chưa có đối tác hoặc chuyên gia nhận trách nhiệm. Ghi trạng thái chờ cho từng hồ sơ. |

## H. Chứng cứ Git và kiểm tra

Nhánh tài liệu `docs/m00-biomedical-transformation-blueprint` xuất phát từ `e76bdf79865fcea4057ef1505cdcc046d5542a42`. M00 tạo 21 tài liệu. M00.1 bổ sung một commit CI riêng để cố định Ubuntu 24.04 và hiệu chỉnh hồ sơ thiết kế. Bản ghi kiểm tra mô tả rõ kết quả của commit nền và kiểm tra dành riêng cho hồ sơ. [Nhật ký QA](20_M00_ACCEPTANCE_AND_QA_REPORT.md)

## I. Bước tiếp theo đề nghị

Sau khi thiết kế được phê duyệt, đề nghị M01 xây một luồng Library cục bộ. Dùng một số bản ghi liên quan ICU có định danh, nguồn, quyền sử dụng, bối cảnh và phiên bản. Kiểm tra một người đọc có thể mở nguồn từ bản ghi, nhận biết mục chưa được duyệt và phân biệt tài liệu R001 với nội dung thương mại hiện hữu. Giữ các lần nhập dữ liệu tự động, dịch vụ AI trả phí và dữ liệu bệnh nhân ngoài phạm vi mốc này. Điều kiện mở M01 là **APPROVE M00 BIOMEDICAL TRANSFORMATION DESIGN FREEZE**.
