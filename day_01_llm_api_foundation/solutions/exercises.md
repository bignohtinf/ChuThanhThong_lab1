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
> *Câu trả lời của bạn*
- Khi chỉ số temperature tăng dần từ 0.0 đến 1.5 thì câu trả lời chuyển từ trạng thái rập khuôn, đưa ra sự thật phổ biến sang mức độ sáng tạo và ngôn ngữ đa dạng hơn, tuy nhiên thì càng cao phản hồi càng có xu hướng mất đi tính logic, cấu trúc lủng củng, có nguy cơ sai lệnh, có thể gọi là halluciation 

**Bạn sẽ đặt temperature bao nhiêu cho chatbot hỗ trợ khách hàng, và tại sao?**
> *Câu trả lời của bạn*
- Tôi sẽ đặt ở temperature ở mức thấp, sẽ đặt khoảng 0.0 -> 0.2, bởi trong dịch vụ hỗ trợ khách hàng, tính nhất quán, chính xác và rõ ràng là ưu tiên hàng đầu, cần đảm bảo chatbot luôn bám sát tài liệu, chính sách của công ty và không gây ra ảnh hưởng tới khách hàng
---

### Bài tập 2.2 — Đánh Đổi Chi Phí
Xem xét kịch bản: 10.000 người dùng hoạt động mỗi ngày, mỗi người thực hiện 3 lần gọi API, mỗi lần trung bình ~350 token.

**Ước tính xem GPT-4o đắt hơn GPT-4o-mini bao nhiêu lần cho workload này:**
> *Câu trả lời của bạn*
Chi phí cho GPT-4o: In $5, Out $20
            GPT-4o-mini: In $0.15, Out $0.6
cho 1M token
vậy, GPT-4o sẽ tốn ngân sách gấp 33.33 lần
**Mô tả một trường hợp mà chi phí cao hơn của GPT-4o là xứng đáng, và một trường hợp GPT-4o-mini là lựa chọn tốt hơn:**
> *Câu trả lời của bạn*
- GPT 4o sẽ là xứng đáng khi phải xử lý các tác vụ đòi hỏi khả năng suy luận logic sâu, phân tích đa phương tiện, phức tạp
- GPT 4o-mini sẽ tốt hơn khi làm các tác vụ khối lượng lớn, có tính chất lặp đi lặp lại và yêu cầu tốc độ phản hồi nhanh
---

### Bài tập 2.3 — Trải Nghiệm Người Dùng với Streaming
**Streaming quan trọng nhất trong trường hợp nào, và khi nào thì non-streaming lại phù hợp hơn?** (1 đoạn văn)
> *Câu trả lời của bạn*
- Streaming đóng vai trò quan trọng nhất trong các ứng dụng giao tiếp trực tiếp với người, vì nó giảm thiểu tối đa độ trễ cảm nhận bằng cách hiển thị từng từ một khi vừa tạo ra bởi mô hình, giữ cho người dùng không bị mất kiên nhẫn khi phải chờ đợi một câu trả lời dài. Ngược lại non-streaming lại là lựa chọn phù hợp và an toàn hơn cho các tác vụ chạy ngầm hoặc giao tiếp giữa các hệ thống máy chủ với nhau, nơi ứng dụng cần nhận được trọn vẹn toàn bộ kết quả đầu ra, nhất là định dạng Json để phân tích, xác thực, hoặc lưu trữ trước khi tiến hành các bước xử lý logic tiếp theo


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
