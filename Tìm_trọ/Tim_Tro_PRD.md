# **Product Requirements Document (PRD)**

## **Ứng dụng Tìm Trọ Bản Đồ Tích Hợp AI (MVP – Khu vực Yên Xá, Mỗ Lao quanh PTIT)**

**Nền tảng:** Web (PC) | **Quy mô triển khai:** 1 nhân sự trong 3–4 tuần

---

## **1. Tóm tắt sản phẩm**

Ứng dụng là nền tảng Web trên PC giúp sinh viên PTIT và người đi làm tìm phòng trọ trực quan trên bản đồ tại khu vực Yên Xá và Mỗ Lao. Người dùng xem vị trí thực tế, thông tin chi tiết, hình ảnh và đánh giá cộng đồng mà không cần đăng nhập, hoặc mô tả nhu cầu bằng ngôn ngữ tự nhiên để AI gợi ý và giải thích danh sách phòng phù hợp. Giá trị cốt lõi của sản phẩm là rút ngắn thời gian tìm phòng nhờ bản đồ tập trung, dữ liệu minh bạch và kết quả xếp hạng nhất quán, có thể kiểm chứng.

---

## **2. Vấn đề**

* **Thông tin phân tán và lỗi thời:** Tin đăng trọ rải rác trên nhiều hội nhóm mạng xã hội, thiếu cấu trúc thống nhất và thường xuyên còn bài đăng cũ dù phòng đã cho thuê.
* **Khó xác định vị trí thực tế:** Nhiều tin đăng ghi địa chỉ chung chung khiến người thuê khó ước lượng khoảng cách thực tế tới PTIT hoặc các trục đường Yên Xá, Mỗ Lao.
* **Thiếu đánh giá đáng tin cậy:** Người thuê mới không có nguồn tham khảo khách quan từ người từng ở về an ninh, điện nước, thái độ chủ trọ hay tiếng ồn.
* **Khó so sánh đa tiêu chí cùng lúc:** Người tìm trọ phải mở nhiều tab để tự đối chiếu giá thuê, diện tích, số phòng ngủ, tiện ích và khoảng cách giữa các lựa chọn.

---

## **3. Vì sao cần AI**

* **Hiểu truy vấn ngôn ngữ tự nhiên:** Cho phép người dùng nhập yêu cầu như đời thường (ví dụ: *"phòng dưới 3 triệu, gần PTIT, 2 phòng ngủ, có ban công"*) thay vì thao tác qua hàng loạt bộ lọc phức tạp.
* **Kết hợp nhiều tiêu chí đồng thời:** Tự động chuyển đổi câu mô tả thành tập tham số có cấu trúc (ngân sách, điểm mốc, diện tích, số phòng ngủ, tiện ích) để người dùng kiểm tra và chỉnh sửa ngay.
* **Giải thích lý do xếp hạng:** Sinh mô tả ngắn gọn chỉ ra điểm mạnh và điểm còn lệch so với nhu cầu của từng phòng trong danh sách kết quả.
* **Nguyên tắc tách biệt AI và tính toán:** AI chỉ đảm nhiệm xử lý ngôn ngữ tự nhiên (NLP) và sinh lời giải thích; toàn bộ điểm xếp hạng do **công thức xác định (deterministic)** tính từ dữ liệu chuẩn hóa để kết quả luôn minh bạch và lặp lại được.

---

## **4. Mục tiêu và Không thuộc phạm vi MVP**

| Mục tiêu (Goals) | Không thuộc phạm vi MVP (Non-goals) |
| :--- | :--- |
| Hiển thị trực quan các nhà trọ quanh PTIT (Yên Xá, Mỗ Lao) trên bản đồ Web PC | Phát triển ứng dụng di động native (iOS / Android) |
| Cho phép xem bản đồ, chi tiết phòng và ảnh mà không cần đăng nhập | Mở rộng dữ liệu ra toàn TP. Hà Nội ngay trong giai đoạn MVP |
| Yêu cầu đăng nhập khi gửi đánh giá sao và bình luận để hạn chế spam | Thanh toán tiền cọc, tiền thuê hoặc ký hợp đồng trực tuyến |
| Cho phép chủ trọ và bên thứ 3 tự đăng tin, ghim tọa độ và cập nhật trạng thái phòng | Xây dựng hệ thống chat thời gian thực phức tạp trong ứng dụng |
| Chuyển đổi câu tìm kiếm tự nhiên thành bộ lọc chỉnh sửa được và xếp hạng lặp lại | Để AI tự suy diễn, bịa thông số hoặc chấm điểm cảm tính không theo công thức |

---

## **5. Đối tượng người dùng và vai trò**

| Vai trò | Có thể làm gì |
| :--- | :--- |
| **Khách xem (Chưa đăng nhập)** | Xem bản đồ, pin nhà trọ, chi tiết phòng, ảnh, đánh giá/bình luận công khai; lọc thủ công và tìm kiếm bằng AI. |
| **Người thuê đã đăng nhập** | Thực hiện toàn bộ quyền của Khách xem; đánh giá số sao (1–5), viết/sửa bình luận của mình, báo cáo tin sai sự thật. |
| **Chủ trọ / Bên thứ 3** | Đăng nhập để tạo mới, chỉnh sửa thông tin trọ, tải ảnh, ghim tọa độ trên bản đồ và bật/tắt trạng thái còn/hết phòng. |
| **Quản trị viên (Admin)** | Xem toàn bộ danh sách tin đăng và bình luận bị báo cáo; ẩn, khóa hoặc xóa tin trọ và bình luận vi phạm. |

---

## **6. Dữ liệu đầu vào**

### **a. Thông tin nhà trọ**

| Trường | Ví dụ | Mục đích |
| :--- | :--- | :--- |
| Tên trọ / Tiêu đề | Trọ ngõ 68 Yên Xá | Nhận diện tin đăng trên bản đồ và danh sách |
| Địa chỉ & Tọa độ | 68 Yên Xá, Tân Triều (20.9785, 105.7921) | Ghim pin trên bản đồ và tính thời gian di chuyển |
| Giá thuê / tháng | 2.400.000 VNĐ | Hiển thị trên pin, chi tiết và tính tổng chi phí |
| Chi phí hàng tháng | Điện 3.500đ/kWh (ước tính), nước 100k, net 100k, gửi xe 100k, dịch vụ 50k | Tính tổng chi phí hàng tháng và giá/m² |
| Diện tích | 25 m² | Lọc, tính giá/m² và chấm điểm không gian |
| Số phòng ngủ | 1 phòng ngủ (hoặc khép kín / 2 PN) | Lọc cứng số phòng tối thiểu và chấm điểm khớp |
| An ninh | Camera, khóa vân tay, bảo vệ | Chấm điểm mức độ an toàn (nhóm C) |
| Chất lượng phòng | Cửa sổ/ban công sáng, gác lửng, vệ sinh riêng | Chấm điểm không gian sống (nhóm D) |
| Trang bị phòng | Điều hòa, nóng lạnh, bếp, nội thất có sẵn | Khớp nhu cầu trang bị (nhóm D) |
| Tiện ích chung | Chỗ để xe, thang máy, wifi, máy giặt/sân phơi | Chấm điểm tiện ích tòa nhà (nhóm E) |
| Điều khoản thuê | Tối thiểu 6 tháng, giờ tự do, cho nuôi mèo, cho nấu ăn, cho ở ghép | Bộ lọc cứng loại trừ phòng không phù hợp (nhóm F) |
| Hình ảnh | 3–8 ảnh phòng, vệ sinh, lối đi | Giúp người thuê kiểm chứng hiện trạng phòng |
| Liên hệ & Nguồn đăng | 09xx.xxx.xxx – Chủ trọ / Bên thứ 3 | Kết nối xem phòng và phân biệt người đăng |
| Trạng thái phòng | Còn phòng / Hết phòng | Ưu tiên hiển thị phòng đang trống, tránh tin ảo |

### **b. Đánh giá và bình luận**

| Trường | Ví dụ | Mục đích |
| :--- | :--- | :--- |
| Số sao | 4 / 5 sao | Hiển thị trên pin và trang chi tiết (chưa xếp hạng ở MVP) |
| Nội dung bình luận | Phòng thoáng, ngõ hơi sâu khi mưa | Cung cấp nhận xét thực tế từ người đã thuê |
| Thời gian tạo | 2026-12-10 14:30 | Sắp xếp bình luận mới nhất và kiểm tra độ mới |
| Người viết | user\_id (Nguyễn Văn A) | Định danh tài khoản đã đăng nhập, chống spam |

### **c. Yêu cầu tìm kiếm AI**

| Trường | Ví dụ | Mục đích |
| :--- | :--- | :--- |
| Câu mô tả tự nhiên | "Dưới 3 triệu cả điện nước, xe máy đến PTIT < 15 phút, có điều hòa, nuôi mèo" | Đầu vào cho AI bóc tách ngữ nghĩa tiếng Việt |
| Ngân sách tổng / tháng | 3.000.000 VNĐ | Bộ lọc cứng cho tổng chi phí hàng tháng |
| Điểm đến | PTIT hoặc địa chỉ nơi làm việc | Đích tính thời gian di chuyển thực tế và gần tiện ích |
| Phương tiện di chuyển | Xe máy / Xe buýt / Đi bộ | Tham số gọi dịch vụ định tuyến bản đồ |
| Thời gian di chuyển tối đa | 15 phút | Giới hạn chuẩn hóa điểm vị trí (nhóm B) |
| Diện tích tối thiểu | 22 m² | Tham số chấm điểm không gian phòng |
| Số phòng ngủ tối thiểu | 1 hoặc 2 | Bộ lọc cứng số phòng ngủ và chấm điểm khớp |
| Điều khoản & Tiêu chí mong muốn | Cho nuôi mèo (bắt buộc), có điều hòa, khóa vân tay | Phân tách vào bộ lọc cứng (nhóm F) và điểm mềm (C–E) |

---

## **7. Yêu cầu chức năng**

| ID | Mức ưu tiên | Yêu cầu | Tiêu chí nghiệm thu |
| :--- | :--- | :--- | :--- |
| FR 01 | P0 | Hiển thị bản đồ và pin nhà trọ | Bản đồ Web PC tải khu vực Yên Xá, Mỗ Lao (tâm PTIT) dưới 2 giây; 100% trọ hợp lệ hiển thị đúng pin kèm giá thuê và điểm sao. |
| FR 02 | P0 | Xem chi tiết trọ và bộ ảnh | Khách chưa đăng nhập nhấn pin mở chi tiết trong < 1 giây, hiển thị đủ chi phí chi tiết, nhóm A–F, tối đa 10 ảnh/trọ và điểm sao. |
| FR 03 | P0 | Lọc thủ công theo chi phí và điều khoản | Cho phép lọc theo tổng chi phí/tháng, khu vực, số phòng ngủ tối thiểu, điều khoản nhóm F và trạng thái còn phòng; khớp 100% trong < 1 giây. |
| FR 04 | P0 | Đăng ký và đăng nhập | Hỗ trợ đăng ký/đăng nhập bằng email hoặc SĐT; xác thực thành công cấp phiên làm việc đúng vai trò (người thuê, chủ trọ/bên thứ 3, admin). |
| FR 05 | P0 | Đánh giá số sao | Chỉ tài khoản đã đăng nhập mới gửi được mức 1–5 sao; mỗi tài khoản tối đa 1 đánh giá/trọ; điểm trung bình hiển thị trên pin/chi tiết cập nhật ngay. |
| FR 06 | P0 | Bình luận nhà trọ | Khách chưa đăng nhập nhấn gửi bình luận sẽ được yêu cầu đăng nhập; bình luận hợp lệ (5–500 ký tự) hiển thị ngay kèm tên người viết và thời gian. |
| FR 07 | P0 | Chủ trọ / Bên thứ 3 thêm và sửa trọ | Bắt buộc nhập tên, giá thuê, đủ 5 khoản chi phí hàng tháng (điện, nước, internet, gửi xe, dịch vụ), diện tích, phòng ngủ, pin, SĐT, ≥ 1 ảnh, trạng thái; thiếu sẽ báo lỗi. |
| FR 08 | P0 | Tính tổng chi phí và giá/m² tự động | Hệ thống tự động cộng `giá thuê + 5 khoản chi phí` để ra tổng chi phí/tháng và chia cho diện tích ra giá/m²; sai số tính toán bằng 0. |
| FR 09 | P0 | Tính thời gian di chuyển thực tế và gần tiện ích | Dịch vụ bản đồ tính thời gian từ trọ đến điểm đến theo phương tiện (xe máy, xe buýt, đi bộ) và đếm tiện ích xung quanh (buýt/metro, chợ, bệnh viện, quán ăn). |
| FR 10 | P0 | Tìm kiếm AI bằng ngôn ngữ tự nhiên | Ô tìm kiếm nhận câu tiếng Việt (≤ 300 ký tự), trả về JSON gồm bộ lọc cứng (ngân sách tổng, phòng ngủ, nhóm F) và tiêu chí mềm (A–E) trong < 4 giây. |
| FR 11 | P0 | Chỉnh sửa bộ lọc trích xuất từ AI | Toàn bộ bộ lọc cứng và trọng số/tiêu chí AI trích xuất hiển thị để chỉnh sửa; thay đổi bất kỳ điều kiện nào sẽ xếp hạng lại ngay không gọi lại AI. |
| FR 12 | P0 | Xếp hạng trọ theo bộ lọc cứng và điểm mềm | Loại trọ vi phạm bộ lọc cứng; tính điểm 0–100 cho nhóm A–E, diện tích, phòng ngủ. Tiêu chí chưa khai báo = 0 điểm; cùng đầu vào cho thứ tự giống nhau 100%. |
| FR 13 | P0 | Giải thích lý do xếp hạng | Mỗi kết quả hiển thị 1–2 câu giải thích bám sát số liệu thật; tiêu chí chưa khai báo ghi rõ *"chưa có thông tin"*, 0% thông số do AI tự đoán. |
| FR 14 | P0 | Quản trị viên kiểm duyệt nội dung | Admin ẩn hoặc xóa tin trọ/bình luận vi phạm trong 1 thao tác; mục bị ẩn biến mất khỏi bản đồ và tìm kiếm ngay sau khi tải lại. |
| FR 15 | P1 | Hiển thị nhãn phân biệt nguồn đăng | Mọi thẻ trọ và trang chi tiết hiển thị rõ nhãn "Chủ trọ" hoặc "Bên thứ 3" theo thông tin tài khoản đăng tin. |
| FR 16 | P1 | Gợi ý nới điều kiện khi ít kết quả | Khi có < 3 trọ đạt bộ lọc cứng, gợi ý trọ gần đạt (vượt ngân sách tổng ≤ 15% hoặc thời gian di chuyển ≤ 25 phút) kèm lý do chênh lệch. |
| FR 17 | P1 | Báo cáo tin sai hoặc thiếu chi phí | Người dùng đã đăng nhập gửi báo cáo 1 lần/trọ khi chi phí, trang bị hoặc trạng thái sai lệch; báo cáo vào hàng đợi Admin kèm thời gian. |
| FR 18 | P1 | Đưa điểm đánh giá sao vào xếp hạng | Cho phép bật tùy chọn bổ sung điểm đánh giá sao (1–5 sao) vào công thức xếp hạng tổng hợp ở giai đoạn sau MVP. |

---

## **8. Chức năng AI tìm kiếm và xếp hạng**

### **8.1. Phân vai AI và hệ thống tính toán**

| Thành phần | Trách nhiệm | Nguyên tắc kiểm soát |
| :--- | :--- | :--- |
| **AI (LLM)** | Bóc tách câu tìm kiếm thành JSON; viết giải thích ngắn gọn cho kết quả | Không tính điểm; chỉ trích dẫn số liệu có trong DB; ghi *"chưa có thông tin"* nếu thiếu dữ liệu |
| **Công thức xác định** | Áp dụng bộ lọc cứng, chuẩn hóa điểm 0–100 và tính tổng điểm xếp hạng | 100% lặp lại được; tiêu chí chưa khai báo nhận 0 điểm, không suy diễn |
| **Dịch vụ bản đồ (API)** | Tính thời gian di chuyển thực tế theo phương tiện và kiểm tra tiện ích lân cận | Sử dụng định tuyến đường đi thực tế (không dùng đường chim bay); có bộ nhớ đệm (cache) |

### **8.2. Phân loại Bộ lọc cứng và Điểm mềm**

| Loại xử lý | Tiêu chí áp dụng | Hành vi hệ thống |
| :--- | :--- | :--- |
| **Bộ lọc cứng** (Không tính điểm) | Ngân sách tổng/tháng tối đa, Số phòng ngủ tối thiểu, Trạng thái còn phòng, **Nhóm F** (thời hạn thuê tối thiểu, giờ giấc tự do, cho nuôi thú cưng, cho nấu ăn, cho ở ghép) | Loại trực tiếp các trọ không đáp ứng khỏi danh sách chính |
| **Điểm mềm** (Chấm điểm 0–100) | **Nhóm A** (tổng chi phí/tháng, giá/m²), **Nhóm B** (thời gian di chuyển thực tế, gần tiện ích), **Nhóm C** (an ninh), **Nhóm D** (chất lượng phòng, trang bị), **Nhóm E** (tiện ích chung), Diện tích, Số phòng ngủ | Tính điểm chuẩn hóa từng tiêu chí, nhân trọng số rồi cộng thành điểm tổng |

### **8.3. Bảng tiêu chí xếp hạng và trọng số mặc định (Tổng = 100%)**

| Tiêu chí | Cách tính điểm (chuẩn hóa 0–100) | Trọng số mặc định | Người dùng chỉnh được |
| :--- | :--- | :--- | :--- |
| Tổng chi phí hàng tháng (Nhóm A) | `100` nếu ≤ 70% ngân sách; giảm tuyến tính về `0` tại 100% ngân sách | **20%** | Có |
| Giá trên m² (Nhóm A) | `100` ở mức thấp nhất khu vực; giảm tuyến tính về `0` ở mức trần khu vực | **10%** | Có |
| Thời gian di chuyển thực tế (Nhóm B) | `100` nếu ≤ 5 phút theo phương tiện chọn; giảm tuyến tính về `0` tại thời gian tối đa | **22%** | Có |
| Gần tiện ích xung quanh (Nhóm B) | `(Số nhóm tiện ích trong bán kính 500 m / 4) × 100` (buýt/metro, chợ, bệnh viện, quán ăn) | **6%** | Có |
| An ninh (Nhóm C) | `(Số hạng mục có / 3) × 100` (camera, khóa cổng/vân tay, bảo vệ); chưa khai báo = `0` | **10%** | Có |
| Chất lượng phòng (Nhóm D) | `(Số đặc điểm có / 3) × 100` (cửa sổ/ban công sáng, gác lửng, WC riêng); chưa khai báo = `0` | **10%** | Có |
| Trang bị phòng (Nhóm D) | `(Số trang bị khớp / Tổng trang bị yêu cầu hoặc 4 món chuẩn) × 100`; chưa khai báo = `0` | **8%** | Có |
| Tiện ích chung (Nhóm E) | `(Số tiện ích có / 4) × 100` (để xe, thang máy, wifi, máy giặt/sân phơi); chưa khai báo = `0` | **6%** | Có |
| Diện tích | `100` nếu ≥ diện tích yêu cầu (hoặc ≥ 30 m²); giảm tỷ lệ thuận nếu nhỏ hơn | **5%** | Có |
| Số phòng ngủ | `100` nếu khớp đúng yêu cầu; `70` nếu nhiều hơn; đã lọc cứng nếu ít hơn | **3%** | Có |

> **Quy tắc dữ liệu thiếu:** Tiêu chí nào trọ chưa khai báo luôn nhận `0` điểm và hiển thị `"chưa có thông tin"`. AI không được tự đoán hay bổ sung giá trị mặc định có lợi cho trọ.

### **8.4. Hồ sơ trọng số có sẵn (Presets)**
> **Một vài mẫu có sẵn** : Giúp người dùng có tham khảo nhanh mà không cần tốn thờii gian tinh chỉnh trọng số  

| Hồ sơ | Trọng tâm phân bổ (Tổng = 100%) |
| :--- | :--- |
| **Sinh viên PTIT (Mặc định)** | Tổng chi phí 20%, Thời gian di chuyển 22%, Giá/m² 10%, An ninh 10%, Chất lượng phòng 10%, Trang bị 8%, Gần tiện ích 6%, Tiện ích chung 6%, Diện tích 5%, Phòng ngủ 3%. |
| **Người đi làm** | Thời gian di chuyển 20%, Chất lượng phòng 15%, An ninh 15%, Trang bị 13%, Tổng chi phí 15%, Giá/m² 7%, Tiện ích chung 6%, Diện tích 5%, Gần tiện ích 2%, Phòng ngủ 2%. |
| **Nhóm ở ghép (2+ người)** | Tổng chi phí 20%, Diện tích 15%, Thời gian di chuyển 15%, Phòng ngủ 10%, An ninh 10%, Chất lượng phòng 10%, Trang bị 7%, Giá/m² 5%, Tiện ích chung 5%, Gần tiện ích 3%. |

---

## **9. Chỉ số thành công (Metrics)**

| Chỉ số | Mục tiêu MVP |
| :--- | :--- |
| Tỷ lệ trọ khai báo đủ 5 khoản chi phí hàng tháng | 100% tin đăng mới |
| Thời gian phản hồi tìm kiếm AI (từ lúc gửi câu đến khi xếp hạng xong) | Dưới 5 giây |
| Tính lặp lại của thứ tự xếp hạng trên cùng bộ lọc và trọng số | 100% nhất quán |
| Tỷ lệ đánh giá/bình luận từ tài khoản chưa đăng nhập | 0% |
| Tỷ lệ tin trọ tại Yên Xá – Mỗ Lao có tọa độ pin hợp lệ | 100% |
| Tỷ lệ lời giải thích AI khớp đúng dữ liệu thật trong DB | 100% |

---

## **10. Kịch bản Demo**

| Kịch bản | Hành vi kỳ vọng |
| :--- | :--- |
| **Tìm trọ bằng AI (tiêu chí mới)** | Nhập *"dưới 3 triệu cả điện nước, đi xe máy đến PTIT dưới 15 phút, có điều hòa, cho nuôi mèo"*. Hệ thống lọc cứng theo ngân sách tổng ≤ 3 triệu và cho nuôi mèo; tính thời gian chạy xe máy thực tế; xếp hạng theo nhóm A–E và giải thích lý do từng phòng. |
| **Trọ khai thiếu thông tin** | Một trọ chưa khai báo máy giặt và bảo vệ vẫn hiển thị nếu đạt lọc cứng, nhưng bị tính `0` điểm ở các mục đó và hiển thị nhãn *"chưa có thông tin"* thay vì AI tự đoán. |
| **Chỉnh sửa bộ lọc & hồ sơ trọng số** | Người dùng đổi hồ sơ từ *Sinh viên* sang *Người đi làm* hoặc tắt bộ lọc nuôi mèo; danh sách xếp hạng lại ngay theo công thức xác định mà không cần gọi lại AI. |
| **Xem tự do vs đánh giá đăng nhập** | Khách chưa đăng nhập xem pin, giá thuê, điểm sao và bình luận bình thường; khi nhấn gửi đánh giá sao/bình luận thì hệ thống yêu cầu đăng nhập. |

---

## **11. Ghi chú triển khai và rủi ro**

| Rủi ro / Vấn đề kỹ thuật | Tác động | Cách giảm thiểu trong MVP |
| :--- | :--- | :--- |
| **Chủ trọ khai thiếu hoặc né khai chi phí/trang bị** | Sai tổng chi phí hoặc làm sai lệch thứ tự xếp hạng | Bắt buộc nhập đủ giá thuê + 5 khoản phí khi đăng tin; mục chưa khai báo bị tính `0` điểm và gắn nhãn *"chưa có thông tin"*; có nút báo cáo sai lệch. |
| **Chi phí và độ trễ gọi API bản đồ định tuyến** | Tăng chi phí vận hành và vượt ngưỡng phản hồi 5 giây | Chỉ gọi API tính thời gian di chuyển cho các trọ đã lọt qua bộ lọc cứng; lưu cache thời gian di chuyển từ các trọ đến điểm mốc phổ biến (PTIT) theo từng phương tiện. |
| **Đầu ra AI thiếu ổn định hoặc suy diễn** | Vỡ bộ lọc hoặc giải thích sai sự thật | Ép đầu ra LLM tuân thủ JSON Schema nghiêm ngặt; đưa thẳng dữ liệu thật từ DB vào prompt sinh giải thích và cấm AI tự nội suy số liệu thiếu. |

---

