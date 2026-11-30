# 📘 Bài 3.1: Prompt Engineering cho AI Agent là gì?

> **Section:** Section 3 · Prompt Engineering for AI Agents  
> **Thời lượng:** ~25 phút  
> **Yêu cầu:** Đã hoàn thành Section 1 – 2

---

## 🎯 Mục tiêu bài học

Sau bài này, bạn sẽ:

- ✅ Hiểu sự khác biệt cốt lõi giữa **Prompt cho Chatbot** (chỉ định văn bản trả lời) và **Prompt cho AI Agent** (điều khiển chuỗi hành động & công cụ)
- ✅ Nắm cách một câu prompt tác động lên từng giai đoạn của **Agent Loop**
- ✅ Hiểu nguyên tắc **"Prompt tốt là viết yêu cầu kỹ thuật/sản phẩm rõ ràng"**, không phải "thần chú ma thuật"

---

## 1. Prompt Chatbot vs Prompt AI Agent

Với Chatbot trên web ngày trước, người ta hay truyền nhau các "câu thần chú" dài dằng dặc kiểu *"Hãy đóng vai giáo sư Harvard có 20 năm kinh nghiệm..."*. Với **AI Agent** như Google Antigravity, cách viết đó không còn phù hợp vì:
- Agent không chỉ sinh ra 1 đoạn chữ — Agent **tự quyết định mở file nào, chạy lệnh gì, sửa chỗ nào và khi nào thì dừng**.
- Nếu bạn tốn 500 từ đóng vai mà quên nói **file nào cần giữ nguyên** hay **làm sao biết đã xong**, Agent vẫn đoán mò và phá hỏng chỗ khác!

| Khía cạnh | Prompt cho Chatbot | Prompt cho AI Agent |
|---|---|---|
| **Tập trung vào** | Giọng văn, định dạng câu trả lời | **Mục tiêu, phạm vi file/dữ liệu, ranh giới cấm đụng, cách kiểm chứng** |
| **Hệ quả nếu viết mơ hồ** | Trả lời chung chung, bạn đọc lại | Agent đi sửa nhầm 10 file hoặc xoá nhầm logic đang chạy đúng! |
| **Cách tận dụng sức mạnh** | Hỏi đáp qua lại nhiều lần | Đưa đủ đề bài + cách tự kiểm tra ngay từ lượt đầu |

---

## 2. Prompt của bạn điều khiển Agent Loop như thế nào?

Mỗi thành phần trong câu lệnh bạn gửi sẽ tác động thẳng vào một bước trong vòng lặp 5 bước của Agent:

```mermaid
flowchart LR
    P["✍️ Prompt của bạn"] --> B1["🎯 Mục tiêu\n→ Định hướng Plan"]
    P --> B2["📂 @File / Tài liệu\n→ Giảm thời gian mò mẫm (Inspect)"]
    P --> B3["🚫 Ràng buộc (Constraints)\n→ Ngăn Agent gọi nhầm tool / sửa nhầm chỗ"]
    P --> B4["✅ Tiêu chí kiểm chứng\n→ Ép Agent tự test (Observe) trước khi trả bài"]

    style P fill:#ec4899,stroke:#db2777,color:#fff
    style B1 fill:#3b82f6,stroke:#2563eb,color:#fff
    style B2 fill:#f59e0b,stroke:#d97706,color:#000
    style B3 fill:#ef4444,stroke:#dc2626,color:#fff
    style B4 fill:#10b981,stroke:#059669,color:#fff
```

### Ví dụ cho cả Non-Developer và Developer:
- **Non-Developer:** Thay vì gõ *"Phân tích file doanh thu giúp tôi"*, hãy gõ:
  > *"Đọc file `@sales_q3.csv`, tính tổng doanh thu và tỷ suất lợi nhuận theo từng khu vực. Xuất kết quả ra file `report_q3.md` dạng bảng kèm 3 nhận xét quan trọng nhất. Không chỉnh sửa file CSV gốc."*
- **Developer:** Thay vì gõ *"Thêm rate limit cho API"*, hãy gõ:
  > *"Thêm rate limiting cho endpoint `/api/export` trong `@src/routes/export.ts`, tái sử dụng helper ở `@src/lib/limiter.ts`. Không cài thêm thư viện npm mới. Viết unit test cho trường hợp vượt ngưỡng và reset cửa sổ thời gian, sau đó chạy `npm test` xác nhận pass."*

---

## 3. Sự thật 2026: "Clear Technical/Product Writing" thắng mọi Mẹo Vặt

Tài liệu chính thức của Google Antigravity Learn đúc kết chỉ một câu rất đắt giá:
> *"Good prompting is clear technical writing. State the goal, constraints, and definition of done up front. The model then spends its reasoning budget solving the real problem instead of guessing what you meant."*

Khi bạn viết đề bài rõ ràng ngay từ đầu, toàn bộ **ngân sách suy luận (Reasoning Budget / Thinking Level)** của Gemini 4 hay Claude 5.5 sẽ được dồn 100% để giải quyết vấn đề thật thay vì tốn tài nguyên để "đoán ý bạn".

---

## 📝 Tóm tắt bài học

- Prompt cho AI Agent là **bản giao việc kỹ thuật/sản phẩm** chứ không phải câu trò chuyện xã giao.
- Một prompt tốt giúp Agent đi thẳng tới đúng file, không phá vỡ phần đang chạy tốt, và biết tự kiểm tra trước khi báo cáo.

---

## ⏭️ Bài tiếp theo

**[Bài 3.2: Các lỗi phổ biến & Bẫy Prompt Injection](lesson-02-common-prompt-mistakes.md)** — Điểm mặt 5 lỗi khiến AI Agent "làm bừa", và cách tự bảo vệ trước các mã độc giấu trong tài liệu/web bên ngoài.

---

*📚 Section 3 · Prompt Engineering · Google Antigravity: Xây dựng AI Agent, AI App & Vibe Coding*
