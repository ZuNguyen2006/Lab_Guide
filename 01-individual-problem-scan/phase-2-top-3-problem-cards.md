# Phase 2 — Top 3 Problem Cards và Workflow

## Bảng chọn top 3

| Rank | Problem | Vì sao chọn | Điều còn chưa chắc |
|---|---|---|---|
| 1 | **Problem 1:** Khó tìm kiếm đủ đề thi các năm, câu hỏi luyện tập và tài liệu ôn tập vì nguồn chia sẻ phân tán và lượng tài liệu tham khảo ít | Ảnh hưởng trực tiếp tới bản thân và lớp (~40 sinh viên PTIT), lặp lại gần như mỗi ngày trong tuần ôn thi, và đã ghi nhận bằng chứng công khai tại 2/3 trường khảo sát thêm (`HUST`, `UIT`). | Số lượng bạn cụ thể trong lớp phàn nàn; thời gian đo trực tiếp (hiện ước lượng 15–30 phút/lần); . |
| 2 | **Problem 2:** Mất nhiều công sàng lọc và xác minh tài liệu tìm được từ mạng có đúng môn, đúng năm, đúng chương và phù hợp để học hay không | Có bottleneck thao tác rõ (mở nhiều file tên không nhất quán để kiểm tra thủ công) và có bằng chứng ngoài trường tại 1/3 trường (`HUST` qua `HUSTDOCU` về nhầm đề khác năm/thiếu trang). | Mức độ gặp riêng bước xác minh này trong lớp ~40 sinh viên PTIT; đơn vị thời gian ước lượng ở Phase 1 đang ghi "15 phút – 30 giờ mỗi lần"; 
| 3 | **Problem 47 (Gộp Problem 4 & Problem 7):** Khó xác minh độ đúng của bài giải/câu trả lời khi thiếu nguồn đối chiếu đáng tin cậy | Gộp hai tình huống có chung nút thắt thiếu căn cứ đối chiếu chuẩn (hỏi mạng/AI không xác minh được độ khớp bài giảng và tự giải đề thiếu đáp án chuẩn); từng dẫn tới hậu quả thật 1,5 điểm cuối kỳ ở bản thân, ảnh hưởng lớp ~40 sinh viên PTIT và có bằng chứng ngoài trường tại `CTU`, `HUST`, `UIT`. | Thời gian đo trực tiếp (hiện dùng ước lượng chung 30–40 phút/lần); số bạn cụ thể trong lớp phàn nàn thiếu đáp án và mức độ cả lớp gặp tình trạng lệch bài giảng. |

## Problem 1

Problem 1 câu: Sinh viên khó tìm kiếm đủ đề thi các năm, câu hỏi luyện tập và tài liệu ôn tập vì nguồn chia sẻ phân tán (Facebook, Studocu, GitHub...) và lượng tài liệu tham khảo ít.

Actor: Bản thân sinh viên và lớp học của tôi (~40 sinh viên PTIT). Ngoài trường: đã có bằng chứng công khai tại `HUST` và `UIT`; `CTU` chưa tìm thấy bằng chứng công khai.

Thời điểm / bối cảnh: Quanh các dịp ôn thi giữa kỳ và cuối kỳ, xảy ra gần như mỗi ngày trong tuần ôn thi.

Current workflow 3-7 bước:

1. Nhận nhu cầu tìm đề thi các năm, câu hỏi luyện tập hoặc tài liệu ôn tập cho môn học.
2. Mở lần lượt các nguồn rời rạc như Facebook, Studocu, GitHub hoặc công cụ tìm kiếm.
3. Gõ từ khóa liên quan để tìm bài viết, file hoặc repository có tài liệu môn học. **[Bottleneck]**
4. Mở xem sơ bộ hoặc hỏi thêm từ bạn bè khi nguồn tìm được quá ít và gom các nguồn ứng viên lại.

Bottleneck: Bước 3 — tài liệu phân tán trên nhiều nền tảng khác nhau và số lượng tài liệu/câu hỏi tham khảo ít nên mỗi lần ôn thi phải tìm kiếm rải rác từ đầu.

Impact: Xảy ra gần như mỗi ngày trong tuần ôn thi giữa kỳ và cuối kỳ; ước lượng mất khoảng 15–30 phút mỗi lần; phần lớn bạn bè trong lớp (~40 sinh viên PTIT) phàn nàn lượng tài liệu và câu hỏi tham khảo quá ít. Ngoài trường ghi nhận tại 2/3 trường (`HUST`, `UIT`).

Success metric: Giảm thời gian tìm được tài liệu đúng môn/chương xuống dưới 5 phút/lần và tăng tỷ lệ tìm thấy tài liệu phù hợp ngay trong kho lưu trữ chung lên 100%.

Non-AI alternative: Lớp (~40 sinh viên PTIT) lập một kho lưu trữ chung (Google Drive hoặc Notion) phân thư mục theo từng môn để gom đề thi cũ và câu hỏi ôn tập từ đầu kỳ, tránh phải tìm rải rác trên Facebook, Studocu, GitHub.

AI hypothesis: Nếu kết hợp kho tài liệu chung của lớp với bước AI hỗ trợ tìm kiếm nhanh các nguồn công khai trên web khi kho lớp chưa có (trả về danh sách link kèm tên nguồn), thời gian tìm nguồn ứng viên có thể giảm. Tuy nhiên AI không truy cập được các group kín/tài liệu nội bộ và có nguy cơ trả về link hỏng hoặc tài liệu của trường khác, nên sinh viên bắt buộc phải tự kiểm tra link và giữ quy trình thủ công/hỏi người thật làm fallback cuối.

Quick gut:

[ ] No AI / process fix  
[ ] Rule  
[x] Workflow  
[ ] Agent  
[ ] Chưa biết  

### Draft current workflow

```mermaid
flowchart LR
    A["Nhận nhu cầu tìm đề thi, câu hỏi ôn tập"] --> B["Mở Facebook, Studocu, GitHub hoặc công cụ tìm kiếm"]
    B --> C["Gõ từ khóa tìm nguồn rải rác và ít tài liệu - BOTTLENECK"]
    C --> D["Gom nguồn ứng viên để chuyển sang kiểm tra"]
```

### Draft future workflow

```mermaid
flowchart LR
    A["Input: Môn học, năm, loại tài liệu cần ôn"] --> B["Tìm trước trong kho lưu trữ chung của lớp"]
    B -->|Đã có nguồn| D["Human boundary: Sinh viên kiểm tra nguồn thật và chuyển sang sàng lọc"]
    B -->|Kho chưa có| C["AI tìm kiếm nguồn công khai trên web và xuất danh sách link + tên nguồn"]
    C --> D
    D -->|Link hỏng, sai trường hoặc không thấy| E["Fallback: Tự tìm trong group kín lớp/khóa hoặc hỏi bạn bè, giảng viên"]
```

Fallback: Nếu kho lớp chưa có và AI không tìm thấy nguồn phù hợp, trả về link hỏng/sai trường hoặc không khả dụng (Input: môn học, năm, loại tài liệu; Output: danh sách link nguồn công khai kèm tên nguồn) → sinh viên tự tìm trong group Facebook kín của lớp/khóa hoặc hỏi trực tiếp bạn bè, khóa trên và giảng viên.

## Problem 2

Problem 1 câu: Khi đã thấy nhiều bài viết, file hoặc repository trên mạng, sinh viên mất nhiều công sàng lọc và xác minh tài liệu nào đúng môn, đúng năm, đúng chương và phù hợp để học.

Actor: Bản thân sinh viên (thuộc lớp ~40 sinh viên PTIT). Ngoài trường: đã có bằng chứng công khai tại `HUST` (`HUSTDOCU`); `UIT` và `CTU` chưa tìm thấy bằng chứng công khai.

Thời điểm / bối cảnh: Sau khi tìm thấy các bài viết, file hoặc repository từ mạng (Facebook, Studocu, GitHub...) trong mùa ôn thi giữa kỳ và cuối kỳ.

Current workflow 3-7 bước:

1. Nhận danh sách nhiều bài viết, file hoặc repository đã tìm được.
2. Mở lần lượt từng tài liệu có tên file không nhất quán.
3. Kiểm tra thủ công môn học, năm học, chương và độ phù hợp của từng nội dung. **[Bottleneck]**
4. So sánh nhiều nguồn với nhau để xác nhận độ tin cậy.
5. Tải hoặc lưu lại và chọn tài liệu để học.

Bottleneck: Bước 3 — tên file không nhất quán và thiếu thông tin chuẩn nên phải mở đọc nhiều tài liệu để tự đối chiếu đúng môn học, năm học, chương và mức độ phù hợp.

Impact: Tốn thời gian kiểm tra thủ công mỗi lần lọc tài liệu (Phase 1 ghi ước lượng "15 phút – 30 giờ mỗi lần"); nếu xác minh nhầm có thể học tài liệu lệch môn, năm hoặc chương. Ngoài trường có bằng chứng tại `HUST` về tình trạng thiếu trang, nhầm đề khác năm hoặc mã học phần tương tự trên kho cộng đồng.

Success metric: Giảm số tài liệu phải mở kiểm tra trước khi chọn được tài liệu phù hợp và rút ngắn thời gian sàng lọc mỗi lần tìm.

Non-AI alternative: Khi lưu tài liệu vào kho chung của lớp, bắt buộc đặt tên theo quy ước cố định `[Môn]_[Năm]_[Chương]_[Loại tài liệu]` để lọc nhanh bằng từ khóa/thư mục không cần AI.

AI hypothesis: Nếu kết hợp kho tài liệu đã lưu với bước AI đọc nhanh nội dung file đặt tên lộn xộn để trích nhãn (môn, năm, chương, loại tài liệu) và gợi ý danh sách phù hợp theo yêu cầu, thời gian sàng lọc có thể giảm trong khi sinh viên vẫn kiểm tra tài liệu gốc trước khi học.

Quick gut:

[ ] No AI / process fix  
[ ] Rule  
[x] Workflow  
[ ] Agent  
[ ] Chưa biết  

*(Ghi chú: Cần người học xác nhận lại lựa chọn `Workflow` cho riêng Problem 2 so với `Rule` đặt tên file chuẩn trong kho lớp.)*

### Draft current workflow

```mermaid
flowchart LR
    A["Nhận danh sách bài viết, file, repo từ mạng"] --> B["Mở nhiều tài liệu có tên file không nhất quán"]
    B --> C["Kiểm tra môn học, năm học, chương và độ phù hợp - BOTTLENECK"]
    C --> D["So sánh các nguồn để xác nhận"]
    D --> E["Tải hoặc lưu và chọn tài liệu dùng"]
```

### Draft future workflow

```mermaid
flowchart LR
    A["Input: Yêu cầu môn, năm, chương, loại tài liệu và kho tài liệu"] --> B["Lọc theo nhãn chuẩn hoặc AI đọc trích nhãn gợi ý"]
    B --> C["Xuất danh sách nguồn phù hợp kèm thông tin môn-năm-chương"]
    C --> D["Human boundary: Sinh viên mở kiểm tra đúng môn, chương và nội dung"]
    D -->|Đạt yêu cầu| E["Tải hoặc lưu tài liệu để ôn"]
    D -->|AI gắn nhãn sai hoặc thiếu file| F["Fallback: Tự mở kiểm tra thủ công từng file hoặc hỏi giảng viên/bạn lớp"]
```

Fallback: Nếu AI gắn nhãn/gợi ý sai hoặc không khả dụng (Input: yêu cầu môn, năm, chương, loại tài liệu + kho tài liệu; Output: danh sách file gợi ý kèm nhãn) → sinh viên bỏ qua gợi ý AI, tự mở kiểm tra thủ công từng file hoặc hỏi bạn học/giảng viên.

## Problem 47

Problem 1 câu: Khi ôn tập và tự giải đề nhưng thiếu nguồn đối chiếu đáng tin cậy, sinh viên không xác minh được câu trả lời từ mạng/AI hay bài tự giải của mình đúng sai ở đâu và có khớp với cách giảng dạy của thầy cô hay không.

Actor: Bản thân sinh viên và lớp học của tôi (~40 sinh viên PTIT). Ngoài trường: đã có bằng chứng công khai tại `CTU` (mẫu 121 sinh viên sư phạm về sai lệch thông tin AI nói chung), `HUST` và `UIT` (qua kho tài liệu/diễn đàn công khai về thiếu hoặc sai đáp án ôn thi).

Thời điểm / bối cảnh: Quanh các dịp ôn thi giữa kỳ và cuối kỳ, xảy ra gần như mỗi ngày trong tuần ôn thi. Hiện ngoài slide và giáo trình ra không có nguồn tài liệu bổ sung hay bộ đáp án mẫu chính thức nào của giảng viên để đối chiếu.

Current workflow 3-7 bước:

1. Sinh viên gặp thắc mắc cần hỏi AI/tìm mạng hoặc tự giải đề ôn tập không có đáp án chuẩn đi kèm.
2. Nhận câu trả lời từ mạng/AI hoặc tìm nguồn lời giải/đáp án cộng đồng để đối chiếu bài tự giải.
3. Tự đối chiếu kết quả tìm được với slide và giáo trình môn học (vì không có tài liệu khác hay đáp án mẫu của giảng viên). **[Bottleneck]**
4. Tự phán đoán chỗ sai trong bài làm và xem cách giải thích có khớp cách thầy cô giảng trên lớp hay không.
5. Ghi chú lại kiến thức hoặc bài giải để ôn thi dựa trên đánh giá cá nhân.

Bottleneck: Bước 3 & 4 — thiếu đáp án mẫu chuẩn đi kèm đề và thiếu nguồn đối chiếu nào khác ngoài slide/giáo trình của giảng viên, khiến sinh viên khó biết mình sai ở đâu và khó phát hiện nội dung bị lệch cách thầy cô giảng.

Impact: Xảy ra gần như mỗi ngày trong tuần ôn thi; ước lượng tốn khoảng 30–40 phút mỗi lần; phần lớn bạn bè trong lớp (~40 sinh viên PTIT) phàn nàn lượng đáp án mẫu tham khảo quá ít; đã có hậu quả thật ở bản thân là từng đạt 1,5 điểm thi cuối kỳ dù tự tin hoàn thành sớm toàn bộ bài thi theo kiến thức đã ôn (do không đúng cách thầy cô đã giảng).

Success metric: Giảm thời gian phát hiện lỗi sai và xác minh câu trả lời từ ước lượng 30–40 phút xuống dưới 10 phút/lần; tăng tỷ lệ đề ôn tập có nguồn đối chiếu đáng tin cậy và giảm số nội dung ôn lệch cách thầy cô giảng về `0`.

Non-AI alternative: Đối chiếu trực tiếp từng ý với slide/giáo trình gốc, trao đổi chéo bài tự giải với bạn cùng lớp (~40 sinh viên PTIT), tổng hợp các bài đã được giảng viên chữa trên lớp làm nguồn chuẩn, hoặc hỏi trực tiếp giảng viên.

AI hypothesis: AI không thể tự đảm bảo độ khớp với cách chấm và giảng dạy riêng của thầy cô nếu không có đáp án mẫu từ giảng viên. Nếu dùng AI trong workflow có kiểm soát — buộc AI chỉ phân tích câu hỏi hoặc kiểm tra bài làm dựa chặt trên slide/giáo trình môn học kèm trích dẫn số trang và đánh dấu phần thiếu căn cứ — sinh viên có thể khoanh vùng nhanh chỗ nghi ngờ sai để tự đối chiếu lại tài liệu gốc hoặc hỏi giảng viên.

Quick gut:

[ ] No AI / process fix  
[ ] Rule  
[x] Workflow  
[ ] Agent  
[ ] Chưa biết  

### Draft current workflow

```mermaid
flowchart LR
    A["Hỏi AI/mạng khi vướng slide hoặc tự giải đề thiếu đáp án"] --> B["Tìm lời giải hoặc câu trả lời ngoài để đối chiếu"]
    B --> C["Đối chiếu với slide và giáo trình duy nhất của môn - BOTTLENECK"]
    C --> D["Tự phán đoán lỗi sai và độ khớp cách thầy cô giảng"]
    D --> E["Ghi chú ôn thi - ước lượng 30-40 phút, rủi ro lệch cách giảng"]
```

### Draft future workflow

```mermaid
flowchart LR
    A["Input: Câu hỏi hoặc bài tự giải + slide/giáo trình môn học"] --> B["AI đối chiếu bám tài liệu, trích số trang và chỉ ra chỗ nghi ngờ"]
    B --> C["Human boundary: Sinh viên tự kiểm tra bài giải và xác nhận độ khớp bài giảng"]
    C -->|Có căn cứ rõ trong slide/giáo trình| D["Sửa lỗi và lưu vào ghi chú ôn tập"]
    C -->|Thiếu căn cứ hoặc nghi ngờ lệch cách giảng| E["Fallback: Bỏ qua kết quả ngoài, hỏi bạn cùng lớp hoặc giảng viên"]
```

Fallback: Nếu AI/nguồn ngoài không trích được căn cứ khớp trong slide/giáo trình, suy đoán ngoài tài liệu hoặc không khả dụng (Input: câu hỏi hoặc bài tự giải + slide/giáo trình; Output: phần đối chiếu trích số trang và điểm nghi vấn) → sinh viên loại bỏ câu trả lời ngoài, quay lại đọc trực tiếp slide/giáo trình gốc và trao đổi với bạn cùng lớp hoặc hỏi giảng viên để xác nhận.
