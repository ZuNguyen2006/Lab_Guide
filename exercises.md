# K4 — Ngày 1: Bài Tập & Phản Ánh
## Khám Phá LLM API | Phiếu Thực Hành

**Thời lượng:** 14h00–18h00
**Cách làm:** Trả lời từng câu ngay sau khi hoàn thành block tương ứng —
đừng để dồn hết về cuối buổi. Thay dòng `*Câu trả lời của bạn*` bằng câu
trả lời thật (chấm tự động sẽ đếm số câu đã trả lời).

---

## Block 1 — API Cơ Bản (trả lời sau Checkpoint 1)

### Câu 1.1 — Độ nhạy của temperature
Gọi `call_openai` với temperature 0.0, 0.7, 1.2 và 1.8 dùng prompt
**"Hãy kể cho tôi một sự thật thú vị về Hà Nội."**

**Bạn nhận thấy quy luật gì qua bốn phản hồi? Ở mức nào phản hồi bắt đầu
kém mạch lạc?** (2–3 câu)
> Cả 4 câu trả lời đều cụt lủn , Càng tăng temperature thì câu trả lời càng lệch xa so với câu hỏi . Đặc biệt là ở mức 1.2 câu trả lời gần như đi lệch khỏi câu hỏi 

### Câu 1.2 — Chọn temperature cho sản phẩm
**Bạn sẽ đặt temperature bao nhiêu cho trợ lý soạn thảo hợp đồng pháp lý,
và bao nhiêu cho trợ lý viết slogan quảng cáo? Giải thích khác biệt.**
> Trợ lí soạn thảo sẽ nhận mức 0.0 để tránh việc quá sáng tạo trong câu trả lời chú trọng việc ổn định . 
> Trợ lí viết slogan thì sẽ nhận mức 0.7 cách diễn đạt được phong phú hơn đồng thời tránh việc lạc đề ở mức 1.2 

### Câu 1.3 — Đánh đổi chi phí
Kịch bản: 20.000 người dùng hoạt động mỗi ngày, mỗi người gọi API 2 lần,
mỗi lần trung bình ~500 token đầu ra.

**Ước tính chi phí mỗi ngày của model lớn so với model nhỏ cho workload này
(dựa trên bảng giá trong template). Nêu một trường hợp model lớn xứng đáng
với chi phí và một trường hợp model nhỏ là lựa chọn đúng:**
> Mỗi ngày có khoảng 40.000 lượt gọi/ngày và 20 triệu token đầu ra / ngày vì vậy với gemini-2.5-flash thì sẽ tốn khoảng 50 đô mỗi ngày  còn với gemini-2.5-flash-lite thì là 8 đô mỗi ngày 
> Trường hợp model lớn xứng đáng là khi cần xử lí các nhiệm vụ phức tạp và cần lập luận kỹ càng . Trường hợp model nhỏ thì sẽ là khi khối lượng công việc lớn nhưng công việc lại đơn giản và phổ thông .

---

## Block 2 — System Prompt & Token (trả lời sau Checkpoint 2)

### Câu 2.1 — Sức mạnh của persona
Gọi `chat_with_system_prompt` hai lần với cùng câu hỏi
**"Giải thích máy học (machine learning) là gì?"** nhưng hai system prompt
khác nhau:
- "Bạn là một nhà thơ, trả lời mọi thứ bằng hình ảnh ví von, tránh thuật ngữ."
- "Bạn là kỹ sư phần mềm senior, trả lời chính xác, có ví dụ code khi phù hợp."

**Hai phản hồi khác nhau như thế nào (giọng văn, độ dài, mức kỹ thuật)?
Từ đó rút ra system prompt điều khiển được những khía cạnh nào của phản hồi?**
(3–4 câu)
> Nhà thơ không hổ là nhà thơ , văn xuôi chữ nghĩa mượt mà lơ mơ , câu trả lời khá là trừu trượng khó hiểu mức độ kỹ thuật không cao , câu trả lời dài 
> Kỹ sự lại là mặt khác khi mà câu trả lời cục kì ngắn gọn , tính kỹ thuật cao , có ví dụ dễ hiểu nhưng giọng văn lại khá máy móc cứng nhắc

### Câu 2.2 — tiktoken vs đếm từ
Chọn một đoạn văn tiếng Việt ~150 từ. So sánh số token theo `count_tokens`
(tiktoken) với ước lượng `số từ / 0.75` mà Part 1 đã dùng.

**Hai con số chênh nhau bao nhiêu phần trăm? Nếu dùng ước lượng thô để dự
toán ngân sách API cho ứng dụng tiếng Việt, bạn sẽ dự toán thiếu hay thừa —
và vì sao?**
> Ước lượng số từ / 0.75: 146 / 0.75 = 195 token
> count_tokens dùng tiktoken : 350 token => gần như gấp đôi => Thiếu vì tiếng việt được chia thành nhiều token hơn số đơn vị mà cách người đếm từ 
---

## Block 3 — Streaming & Độ Bền (trả lời sau Checkpoint 3)

### Câu 3.1 — Trải nghiệm người dùng với streaming
**Xét ba ứng dụng: (a) chatbot văn bản, (b) trợ lý giọng nói đọc to phản hồi,
(c) pipeline dịch tài liệu chạy ngầm ban đêm. Ứng dụng nào hưởng lợi nhiều
nhất từ streaming, ứng dụng nào không cần — và tại sao?** (1 đoạn văn)
> a và b là ứng dụng hưởng lợi nhiều nhất vì nó giúp giảm thời gian phải chờ của người dùng , còn c là ứng dụng không cần streaming vì nó chạy ngầm ko có người dùng túc trực nên ko cần phải streaming cho người dùng

### Câu 3.2 — Vì sao backoff theo cấp số nhân?
**Khi API quá tải và hàng nghìn client cùng retry, exponential backoff giúp
gì so với delay cố định? Tra cứu thêm: kỹ thuật "jitter" (thêm độ trễ ngẫu
nhiên) giải quyết vấn đề gì còn sót lại?**
> Giúp giảm tần suất gửi retry request khi api quá tải giúp api dễ thở hơn . 
> Nhưng nếu nhiều retry đồng loạt cùng một khoảng thời gian ( do dù backoff đã tăng dần các khoảng chờ nhưng các khoảng chờ đó vẫn là giá trị cố định)  thì vẫn có thể gây quá tải . Bằn cách sử dụng jitter để phân bổ thời gian retry một cách ngẫu nhiên nhằm phân tán và giảm áp lực choa api

---

## Block 4 — Mini-Project (trả lời sau Checkpoint 4)

### Câu 4.1 — Thiết kế persona
**Viết lại system prompt bạn dùng cho trợ lý của mình. Chỉ ra 2 chỗ trong
prompt mà nếu xóa đi, hành vi trợ lý sẽ thay đổi rõ rệt — và mô tả thay đổi
đó:**
> 'Bạn là kỹ sư trí tuệ nhân tạo , trả lời bằng tiếng Việt , ngắn gọn , đưa ra các dòng mã code nên sử dụng , đề xuất từ 1 đến 2 phương án hoặc mô hình tốt hơn nếu có .'
> trong system prompt này thì hai đoạn mà nếu xóa đi sẽ thay đổi rõ rệt đó là : 
> + Bạn là kỹ sư trí tuệ nhân tạo => Nếu mất đi có thể trợ lí sẽ không trả lời câu hỏi dưới góc độ của kĩ sư AI mà coi đó là một vấn đề khác rồi trả lời VD như nếu hỏi Cách nhanh nhất để dự đoán chính xác giá nhà hơn một bên sẽ đưa ra các mô hình AI và phương án training phù hợp , còn một bên sẽ khuyên bạn nên chú ý biến động thị trường 
> + Trả lời bằng tiếng việt => câu lệnh này đảm bảo dù có hỏi bằng ngôn ngữ nào thì câu trả lời cũng sẽ nhận được bằng tiếng việt 

### Câu 4.2 — Hạn chế & cải thiện
**Trợ lý của bạn giữ history 4 lượt cuối. Hãy mô tả một tình huống hội thoại
cụ thể mà giới hạn này khiến trợ lý trả lời sai/mất ngữ cảnh, và đề xuất một
cách khắc phục (ví dụ: tóm tắt các lượt cũ, tăng giới hạn có chọn lọc...):**
> Ví dụ như ban đầu tôi đã cho trợ lí biết rằng tôi đang sử dụng ngôn ngữ python để code nhưng sau vài lượt trao đổi ( > 4) khi tôi hỏi rằng lệnh nào giúp đọc file thì trợ lí có thể đưa ra một đoạn code C++ hoặc java để trả lời 
> Để khắc phục vấn đề này thì việc tóm tắt ngắn các thông tin quan trọng mỗi 4 lượt trao đổi rồi gửi kèm vào lượt trao đổi thứ 5 sẽ giúp trợ lí ko bị quên ngữ cảnh

---

## Danh Sách Kiểm Tra Nộp Bài

- [ ] `python grade.py` — xem điểm tự động, mục tiêu ≥ 75/100
- [ ] Cả 4 checkpoint pytest đều pass
- [ ] Tất cả 9 câu trong file này đã được trả lời
- [ ] Đã copy bài làm vào folder `solution/`, push lên GitHub cá nhân và nộp link repo vào vlearn (theo hướng dẫn README)
