# Individual reflection — Võ Thanh Chung (2A202600335)

## 1. Role
Data lead + schema owner. Phụ trách toàn bộ data layer: định nghĩa shared data schema, thiết kế mock patient data, viết reference ranges và severity classification rules — deliverable đầu tiên mà cả nhóm phụ thuộc vào.

## 2. Đóng góp cụ thể
- Định nghĩa shared schema (`src/models.py`): 5 Pydantic models (`LabResult`, `PatientProfile`, `SeverityLevel`, `ResultFlag`, `ExplanationResult`), làm contract chung cho tất cả nodes và UI dùng
- Thiết kế 3 bệnh nhân mẫu (`P001.json` – DM type 2 mức độ trung bình, `P002.json` – tăng huyết áp kết quả bình thường, `P003.json` – mang thai 28 tuần có critical values) để cover đủ 3 demo paths: normal, watch/see-doctor, và critical escalation
- Viết `reference_ranges.py`: critical thresholds cho 6 test codes, reference ranges phân theo giới tính (M/F) cho 14 xét nghiệm, hàm `classify_severity()` với logic deviation-percentage (> 50% lệch khỏi range → SEE_DOCTOR, còn lại → WATCH)
- Viết `mock_patients.py`: lazy-loaded JSON data loader với caching, expose `get_patient()` / `get_all_patients()` / `PATIENTS` dict — API đơn giản để node và UI không cần biết chi tiết lưu trữ

## 3. SPEC mạnh/yếu
- **Mạnh nhất:** Phần Feasibility trong AI Product Canvas — nhóm xác định rõ được data nào giả định có sẵn từ HIS/LIS (test_code, value, unit, ref range, flag), data nào phải tự tạo (knowledge base giải thích per-test). Nhờ đó scope data layer rõ ngay từ đầu, không bị phình ra khi implement.
- **Yếu nhất:** Eval metrics — threshold cho "low confidence" chưa được định nghĩa cụ thể (chỉ nói "AI hiển thị không chắc" nhưng không có criteria nào để trigger). Đến lúc implement thì `explain_node` dùng heuristic đơn giản (output < 50 words) thay vì một confidence score thực sự.

## 4. Đóng góp khác
- Commit schema `models.py` trước 8:30 sáng để các member khác (AI Logic, Guardrails, LangGraph) có thể bắt đầu parallel ngay — không bị block chờ data format
- Viết `classify_overall_severity()` dùng trong cả `severity_node` lẫn `app.py` để logic nhất quán, tránh duplicate code giữa hai người
- Hỗ trợ debug integration khi `severity_node` ban đầu trả về string thay vì `SeverityLevel` enum — fix bằng cách thêm `SeverityLevel(str, Enum)` để tương thích cả hai cách dùng

## 5. Điều học được
Trước hackathon nghĩ data layer là phần đơn giản nhất — chỉ cần tạo vài file JSON. Sau khi làm mới hiểu: schema là hợp đồng giữa các thành viên. Một field không nhất quán (ví dụ `flag` là string ở chỗ này, enum ở chỗ khác) gây bug ở node khác mà người viết data không thấy ngay. Pydantic validation giúp catch những lỗi này sớm hơn nhiều so với chỉ dùng plain dict. Đây là lần đầu tôi thực sự hiểu tại sao team lớn cần typed schema ngay từ đầu, không phải "add later".

## 6. Nếu làm lại
Sẽ tách `models.py` và `reference_ranges.py` ra commit riêng và share với cả nhóm qua Slack ngay khi xong — thực tế hôm đó push xong mới nhắn, mất thêm ~20 phút chờ người khác pull. Ngoài ra sẽ thêm patient thứ 4 có mixed results (vừa bình thường vừa high) để test UI rendering phức tạp hơn trước buổi demo.

## 7. AI giúp gì / AI sai gì
- **Giúp:** Dùng Claude để review `classify_severity()` — nó phát hiện edge case khi `ref_low` hoặc `ref_high` là `None` (trường hợp LDL chỉ có upper bound) mà logic deviation ban đầu của tôi bị ZeroDivisionError. Cũng dùng Claude để brainstorm danh sách critical thresholds vì không nhớ hết ngưỡng lâm sàng.
- **Sai/mislead:** Claude gợi ý dùng SQLite thay vì JSON files để "dễ query hơn" — nghe có lý nhưng sẽ tốn thêm 1-2 tiếng setup và migration cho prototype 1 ngày. Đúng quyết định là bỏ qua gợi ý đó và giữ JSON. Bài học: AI không biết time constraint của mình, luôn phải filter suggestion qua lens "có cần cho demo hôm nay không?"
