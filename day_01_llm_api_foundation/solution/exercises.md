# Ngày 1 — Bài Tập & Phản Ánh
## Nền Tảng LLM API | Phiếu Thực Hành

**Thời lượng:** 1:30 giờ  
**Cấu trúc:** Lập trình cốt lõi (60 phút) → Bài tập mở rộng (30 phút)

---

## Phần 1 — Lập Trình Cốt Lõi (0:00–1:00)

Chạy các ví dụ trong Google Colab tại: https://colab.research.google.com/drive/172zCiXpLr1FEXMRCAbmZoqTrKiSkUERm?usp=sharing

Triển khai tất cả TODO trong `template.py`. Chạy `pytest tests/` để kiểm tra tiến độ.

**Điểm kiểm tra:** Sau khi hoàn thành 4 nhiệm vụ, chạy:
```bash
python template.py
```
Bạn sẽ thấy output so sánh phản hồi của GPT-4o và GPT-4o-mini.

---

## Phần 2 — Bài Tập Mở Rộng (1:00–1:30)

### Bài tập 2.1 — Độ Nhạy Của Temperature
Gọi `call_openai` với các giá trị temperature 0.0, 0.5, 1.0 và 1.5 sử dụng prompt **"Hãy kể cho tôi một sự thật thú vị về Việt Nam."**

**Bạn nhận thấy quy luật gì qua bốn phản hồi?** (2–3 câu)
> Khi temperature = 0.0, mô hình luôn cho ra phản hồi gần như giống hệt nhau, rất chính xác và súc tích. Khi temperature tăng lên 0.5 và 1.0, câu trả lời trở nên đa dạng hơn về từ ngữ và cấu trúc câu, đồng thời có thêm các chi tiết sáng tạo. Ở temperature = 1.5, phản hồi có thể bất thường hơn, đôi khi lặp từ hoặc dùng cách diễn đạt kém tự nhiên, phản ánh sự ngẫu nhiên cao hơn trong quá trình chọn token.

**Bạn sẽ đặt temperature bao nhiêu cho chatbot hỗ trợ khách hàng, và tại sao?**
> Tôi sẽ đặt temperature = 0.2. Chatbot hỗ trợ khách hàng cần trả lời nhất quán, chính xác và đáng tin cậy — sự ngẫu nhiên cao có thể dẫn đến thông tin sai hoặc câu trả lời không phù hợp. Giá trị thấp giúp mô hình bám sát thực tế và chính sách, trong khi vẫn giữ được sự tự nhiên nhất định (khác với 0.0 cứng nhắc).

---

### Bài tập 2.2 — Đánh Đổi Chi Phí
Xem xét kịch bản: 10.000 người dùng hoạt động mỗi ngày, mỗi người thực hiện 3 lần gọi API, mỗi lần trung bình ~350 token.

**Ước tính xem GPT-4o đắt hơn GPT-4o-mini bao nhiêu lần cho workload này:**
> Tổng token mỗi ngày: 10.000 × 3 × 350 = 10.500.000 token.
> - Chi phí GPT-4o: 10.500.000 / 1.000 × $0.010 = **$105/ngày**
> - Chi phí GPT-4o-mini: 10.500.000 / 1.000 × $0.0006 = **$6.30/ngày**
>
> GPT-4o đắt hơn GPT-4o-mini khoảng **16–17 lần** cho workload này (~$105 so với ~$6.30 mỗi ngày).

**Mô tả một trường hợp mà chi phí cao hơn của GPT-4o là xứng đáng, và một trường hợp GPT-4o-mini là lựa chọn tốt hơn:**
> GPT-4o xứng đáng với chi phí cao hơn trong các tác vụ đòi hỏi suy luận phức tạp như phân tích hợp đồng pháp lý, tư vấn y tế hoặc viết code từ đặc tả kỹ thuật nhiều bước — nơi chất lượng đầu ra ảnh hưởng trực tiếp đến kết quả quan trọng. Ngược lại, GPT-4o-mini là lựa chọn tốt hơn cho các tác vụ đơn giản, lặp đi lặp lại như phân loại cảm xúc đánh giá sản phẩm, tóm tắt ngắn, hoặc trả lời FAQ — nơi tốc độ và chi phí thấp quan trọng hơn độ tinh tế của mô hình.

---

### Bài tập 2.3 — Trải Nghiệm Người Dùng với Streaming
**Streaming quan trọng nhất trong trường hợp nào, và khi nào thì non-streaming lại phù hợp hơn?** (1 đoạn văn)
> Streaming quan trọng nhất khi người dùng phải chờ phản hồi dài — chẳng hạn chatbot hội thoại, trợ lý viết văn, hay giải thích code — vì hiển thị token ngay khi được sinh ra giúp người dùng bắt đầu đọc và xử lý thông tin ngay, giảm cảm giác chờ đợi và tăng trải nghiệm tương tác tự nhiên. Ngược lại, non-streaming phù hợp hơn khi ứng dụng cần toàn bộ phản hồi trước khi xử lý — ví dụ như phân tích cảm xúc để ghi vào database, sinh JSON có cấu trúc để parse, hoặc pipeline tự động không có giao diện người dùng thời gian thực — vì ở đây độ chính xác và tính hoàn chỉnh của đầu ra quan trọng hơn tốc độ hiển thị.


## Danh Sách Kiểm Tra Nộp Bài
- [ ] Tất cả tests pass: `pytest tests/ -v`
- [ ] `call_openai` đã triển khai và kiểm thử
- [ ] `call_openai_mini` đã triển khai và kiểm thử
- [ ] `compare_models` đã triển khai và kiểm thử
- [ ] `streaming_chatbot` đã triển khai và kiểm thử
- [ ] `retry_with_backoff` đã triển khai và kiểm thử
- [ ] `batch_compare` đã triển khai và kiểm thử
- [ ] `format_comparison_table` đã triển khai và kiểm thử
- [ ] `exercises.md` đã điền đầy đủ
- [ ] Sao chép bài làm vào folder `solution` và đặt tên theo quy định 
