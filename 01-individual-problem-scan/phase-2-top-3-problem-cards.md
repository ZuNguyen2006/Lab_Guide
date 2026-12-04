# Phase 2 — Top 3 Problem Cards và Workflow

## Bảng chọn top 3

| Rank | Problem | Vì sao chọn | Điều còn chưa chắc |
|---|---|---|---|
| 1 | Tìm kiếm đề thi, câu hỏi và tài liệu ôn tập trên nhiều nguồn (Facebook, Studocu, GitHub...) | Ảnh hưởng trực tiếp tới lớp ~40 sinh viên, lặp lại gần như mỗi ngày quanh mùa thi giữa kỳ và cuối kỳ, workflow hiện tại và tương lai đã rõ để đánh giá No AI / Rule / Workflow. | Thời gian đo riêng cho bước tìm kiếm, số tài liệu trung bình phải mở trước khi chọn được, tiêu chí cụ thể xác nhận tài liệu không phù hợp, số lượng cụ thể bạn bè phàn nàn (`[CẦN XÁC MINH]`). |
| 2 | Tìm câu trả lời chính xác trong giáo trình/slide hoặc trên mạng | Bottleneck cụ thể (tìm chỗ trong slide mất 5–10 phút nhưng hiểu đúng tốn nhiều thời gian hơn), có hậu quả thật rõ ràng (từng đạt 1,5 điểm cuối kỳ khi ôn lệch cách giảng), dễ đặt human boundary khi dùng AI. | Thời gian đo trực tiếp từng bước trong 30–60 phút ước lượng, tỷ lệ chính xác các bạn trong lớp ~40 sinh viên gặp tương tự (`[CẦN XÁC MINH]`). |
| 3 | Quên hoặc không theo dõi deadline, lịch thực hành và phần việc bài tập lớn dẫn đến chạy vội | Có số liệu tần suất rõ ràng (3/10 bài tập trong một kỳ), giúp đối chiếu rõ giá trị của No AI / process fix so với việc lạm dụng AI/Agent. | Thời gian chạy vội ước lượng, số lần nhóm 4–6 người phải nhắc, tỷ lệ phân bổ giữa bài cá nhân và bài nhóm trong 3/10 bài (`[CẦN XÁC MINH]`). |

## Problem 1

Problem 1 câu: Sinh viên mất nhiều thời gian tìm kiếm và lọc đề thi các năm, câu hỏi và tài liệu ôn tập đúng môn, đúng chương từ nhiều nguồn rời rạc như Facebook, Studocu và GitHub.

Actor: Bản thân sinh viên và lớp học (~40 sinh viên; số lượng cụ thể nhóm bạn phàn nàn).

Thời điểm / bối cảnh: Quanh các dịp ôn thi giữa kỳ và cuối kỳ, lặp lại gần như mỗi ngày trong tuần ôn thi.

Current workflow 3-7 bước:

1. Nhận nhu cầu tìm đề thi, câu hỏi hoặc tài liệu ôn tập cho môn học.
2. Mở Facebook, Studocu, GitHub hoặc công cụ tìm kiếm và gõ từ khóa liên quan.
3. Mở nhiều bài viết, tài liệu hoặc repository khác nhau.
4. Kiểm tra thủ công môn học, năm học, chương và độ phù hợp của từng tài liệu. **[Bottleneck]**
5. So sánh các nguồn để xác nhận nội dung và độ chính xác.
6. Tải hoặc lưu lại và chọn tài liệu sử dụng.

Bottleneck: Bước 4 — tìm kiếm trên nhiều nguồn phân tán và kiểm tra thủ công từng tài liệu có tên file không nhất quán để xác nhận đúng môn, năm, chương và đáp án phù hợp 

Impact: Ước lượng tốn khoảng 30 phút – 1 giờ mỗi lần tìm kiếm , xảy ra gần như mỗi ngày trong tuần ôn thi; phần lớn bạn bè trong lớp (~40 sinh viên) phàn nàn thiếu tài liệu và câu hỏi tham khảo, làm giảm thời gian ôn tập thực chất.

Success metric: Giảm thời gian tìm được tài liệu đúng môn/chương xuống dưới 5 phút/lần và tăng tỷ lệ tìm thấy tài liệu phù hợp ngay trong kho lưu trữ chung lên 100% .

Non-AI alternative: Lớp (~40 sinh viên) xây dựng kho lưu trữ chung (Google Drive hoặc Notion) theo quy ước đặt tên chuẩn `[Môn]_[Năm]_[Chương]_[Loại tài liệu]` và tìm kiếm bằng từ khóa/bộ lọc thư mục mà không dùng AI.

AI hypothesis: Nếu kết hợp kho tài liệu đã lưu với bước AI hỗ trợ phân loại/gắn nhãn (môn, năm, chương, dạng tài liệu) cho các file đặt tên lộn xộn và tạo danh sách nguồn phù hợp theo truy vấn, thời gian lọc tài liệu sẽ giảm trong khi sinh viên vẫn kiểm tra nội dung trước khi dùng.

Quick gut:

[ ] No AI / process fix  
[ ] Rule  
[x] Workflow  
[ ] Agent  
[ ] Chưa biết  

### Draft current workflow

```mermaid
flowchart LR
    A["Nhận nhu cầu tài liệu, đề thi"] --> B["Mở Facebook, Studocu, GitHub và gõ từ khóa"]
    B --> C["Mở nhiều bài viết, tài liệu, repo"]
    C --> D["Kiểm tra môn, năm, chương và độ phù hợp - BOTTLENECK"]
    D --> E["So sánh các nguồn để xác nhận nội dung"]
    E --> F["Tải hoặc lưu và chọn tài liệu sử dụng"]
```

### Draft future workflow

```mermaid
flowchart LR
    A["Input: Môn, năm, dạng tài liệu, chủ đề"] --> B["Tìm từ khóa và lọc trong kho tài liệu đã lưu"]
    B --> C["AI/Rule tạo danh sách nguồn phù hợp"]
    C --> D["Human boundary: Sinh viên kiểm tra đúng môn, chương, nội dung"]
    D -->|Phù hợp| E["Tải hoặc lưu tài liệu để ôn"]
    D -->|Không thấy hoặc AI gợi ý sai| F["Fallback: Tự tìm trên Facebook, Studocu, GitHub hoặc hỏi giảng viên/nhóm"]
```

Fallback: Nếu không tìm thấy tài liệu phù hợp trong kho hoặc AI phân loại/lọc sai (Input: môn, năm, dạng tài liệu, chủ đề + kho tài liệu; Output: danh sách nguồn gợi ý) → sinh viên tự tìm trực tiếp trên Facebook, Studocu, GitHub hoặc hỏi giảng viên/nhóm lớp.

## Problem 2

Problem 1 câu: Khi gặp thắc mắc trong lúc ôn tập, sinh viên tốn nhiều thời gian đọc hiểu slide/giáo trình và có nguy cơ hiểu lệch cách thầy cô giảng nếu tra câu trả lời trên mạng hoặc hỏi AI bên ngoài.

Actor: Bản thân sinh viên và lớp học (~40 sinh viên)
Thời điểm / bối cảnh: Quanh các dịp ôn thi giữa kỳ và cuối kỳ, lặp lại gần như mỗi ngày trong tuần ôn thi (hiện không có nguồn tài liệu nào khác của giảng viên ngoài slide và giáo trình).

Current workflow 3-7 bước:

1. Gặp thắc mắc về một khái niệm hoặc câu hỏi trong lúc ôn bài.
2. Tìm nội dung liên quan trong slide hoặc giáo trình môn học (mất khoảng 5–10 phút).
3. Đọc đoạn slide/giáo trình để tự hiểu. **[Bottleneck]**
4. Nếu chưa hiểu, tìm câu trả lời trên mạng hoặc hỏi AI bên ngoài.
5. Tự đối chiếu câu trả lời với slide/giáo trình để ghi chú ôn tập (tổng thời gian ước lượng 30 phút – 1 giờ).

Bottleneck: Bước 3 & 4 — tìm vị trí trong slide chỉ mất 5–10 phút, nhưng việc đọc hiểu đúng nội dung và kiểm chứng câu trả lời từ mạng/AI có khớp cách thầy cô giảng hay không mất phần lớn thời gian và dễ sai lệch.

Impact: Ước lượng tốn khoảng 30 phút – 1 giờ mỗi lần thắc mắc , xảy ra gần như mỗi ngày trong tuần ôn thi; hiểu lệch nội dung giảng dạy có thể dẫn đến điểm thi rất thấp (từng đạt 1,5 điểm cuối kỳ dù tự tin hoàn thành sớm toàn bộ bài thi).

Success metric: Giảm thời gian từ lúc có thắc mắc đến khi hiểu đúng theo slide/giáo trình từ ước lượng 30–60 phút xuống dưới 10 phút/lần; số nội dung ôn nhầm ngoài cách giảng của thầy cô giảm về `0` .

Non-AI alternative: Đánh dấu số trang slide chưa hiểu rồi đọc kỹ phần tương ứng trong giáo trình gốc, sau đó hỏi trực tiếp bạn cùng lớp (~40 sinh viên) hoặc giảng viên để xác nhận cách hiểu.

AI hypothesis: Nếu giới hạn AI chỉ giải thích thắc mắc dựa trực tiếp trên đoạn slide/giáo trình của môn học kèm trích dẫn trang cụ thể thay vì trả lời tự do theo kiến thức mạng, sinh viên sẽ hiểu nhanh hơn mà giảm rủi ro lệch bài giảng, với điều kiện sinh viên đối chiếu lại tài liệu gốc.

Quick gut:

[ ] No AI / process fix  
[ ] Rule  
[x] Workflow  
[ ] Agent  
[ ] Chưa biết  

### Draft current workflow

```mermaid
flowchart LR
    A["Gặp thắc mắc khi ôn bài"] --> B["Tìm nội dung trong slide/giáo trình: 5-10 phút"]
    B --> C["Đọc hiểu nội dung - BOTTLENECK"]
    C -->|Chưa hiểu| D["Hỏi AI bên ngoài hoặc tìm trên mạng"]
    D --> E["Tự đối chiếu và ghi chú: tổng ước lượng 30-60 phút"]
```

### Draft future workflow

```mermaid
flowchart LR
    A["Input: Câu hỏi và đoạn slide/giáo trình đúng môn"] --> B["AI giải thích bám tài liệu và trích dẫn số trang"]
    B --> C["Human boundary: Sinh viên đối chiếu lại slide và giáo trình gốc"]
    C -->|Khớp và hiểu rõ| D["Ghi chú ôn tập"]
    C -->|Không khớp hoặc tài liệu thiếu ý| E["Fallback: Tự đọc giáo trình, hỏi bạn cùng lớp hoặc giảng viên"]
```

Fallback: Nếu AI giải thích sai, suy đoán ngoài tài liệu hoặc không khả dụng (Input: câu hỏi + đoạn slide/giáo trình; Output: giải thích bám nguồn kèm số trang) → sinh viên bỏ qua câu trả lời AI, quay lại đọc trực tiếp giáo trình gốc và hỏi bạn học hoặc giảng viên để xác nhận.

## Problem 3

Problem 1 câu: Sinh viên thường quên hoặc không để ý deadline, lịch thực hành và phần việc bài tập lớn nhận qua Zalo, Facebook, Google Classroom dẫn đến phải chạy vội khi phát hiện muộn.

Actor: Bản thân sinh viên (và chịu ảnh hưởng gián tiếp tới thành viên nhóm bài tập 4–6 người khi phải nhắc phần việc).

Thời điểm / bối cảnh: Trong suốt học kỳ, khi nhận thông báo deadline cá nhân, lịch thực hành và bài tập lớn qua Zalo, Facebook và Google Classroom (~10 bài tập mỗi kỳ).

Current workflow 3-7 bước:

1. Nhận thông báo deadline, lịch thực hành hoặc phần việc bài tập lớn trên Zalo, Facebook hoặc Google Classroom.
2. Xem qua thông báo nhưng không gom và đặt lịch nhắc tập trung. **[Bottleneck]**
3. Quên hoặc không để ý hạn nộp khi bận học các môn khác.
4. Tự phát hiện sát hạn hoặc được bạn trong nhóm 4–6 người nhắc khi đến phần việc của mình.
5. Chạy vội để hoàn thành và nộp bài trước hạn.

Bottleneck: Bước 2 — thiếu thói quen gom thông báo từ 3 kênh (Zalo, Facebook, Google Classroom) vào một nơi theo dõi và đặt nhắc lịch cố định ngay khi nhận thông tin.

Impact: Xảy ra khoảng 3/10 bài tập trong một kỳ; chưa từng bị nộp trễ nhưng khiến bản thân phải chạy vội khi phát hiện muộn và phụ thuộc vào bạn trong nhóm 4–6 người nhắc việc .

Success metric: Giảm số bài tập bị phát hiện muộn phải chạy vội từ `3/10` bài/kỳ xuống `0/10` bài/kỳ; số lần cần bạn trong nhóm 4–6 người nhắc đến phần việc của mình giảm về `0`.

Non-AI alternative: Áp dụng quy trình cố định không dùng AI: ngay khi thấy thông báo trên Zalo, Facebook hoặc Google Classroom, ghi ngay hạn nộp và phần việc vào một lịch duy nhất (như Google Calendar hoặc To-do list) kèm nhắc lịch trước hạn cố định .

AI hypothesis: Có thể dùng AI đọc tin nhắn dài trên Zalo/Facebook để tách ngày giờ hạn nộp, nhưng với tần suất khoảng 10 bài/kỳ thì quy trình ghi lịch tập trung kết hợp nhắc hẹn cố định (No AI / process fix) đã đủ đơn giản, ổn định và không phát sinh rủi ro đọc sai ngày giờ.

Quick gut:

[x] No AI / process fix  
[ ] Rule  
[ ] Workflow  
[ ] Agent  
[ ] Chưa biết  

### Draft current workflow

```mermaid
flowchart LR
    A["Nhận thông báo từ Zalo, Facebook, Google Classroom"] --> B["Không gom và đặt lịch nhắc tập trung - BOTTLENECK"]
    B --> C["Quên khi học môn khác"]
    C --> D["Phát hiện sát hạn hoặc được nhóm 4-6 người nhắc"]
    D --> E["Chạy vội hoàn thành bài trước hạn"]
```

### Draft future workflow

```mermaid
flowchart LR
    A["Nhận thông báo trên Zalo, Facebook, Google Classroom"] --> B["Ghi ngay hạn nộp và đầu việc vào một lịch chung"]
    B --> C["Human boundary: Sinh viên tự xác nhận đúng ngày giờ hạn và phần việc"]
    C --> D["Lịch tự động nhắc trước hạn theo mốc cố định"]
    D -->|Chủ động theo dõi| E["Hoàn thành đúng hạn, không chạy vội"]
    D -->|Bỏ sót nhập lịch hoặc lỗi nhắc| F["Fallback: Rà soát thủ công Zalo, Facebook, Google Classroom định kỳ hằng tuần"]
```

Fallback: Nếu quên nhập thông báo mới hoặc hệ thống nhắc lịch gặp sự cố → sinh viên quay lại rà soát thủ công tin nhắn ghim trên Zalo, Facebook và mục bài tập trên Google Classroom vào một buổi cố định hằng tuần kèm đặt báo thức thủ công trên điện thoại.
