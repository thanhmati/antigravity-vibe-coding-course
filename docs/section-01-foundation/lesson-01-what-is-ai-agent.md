# 📘 Bài 1.1: AI Agent là gì? Tư duy Agentic AI cho Non-Dev & Dev

> **Section:** Section 1 · Foundation: AI Agent & Antigravity Basics  
> **Thời lượng:** ~20 phút  
> **Yêu cầu:** Không yêu cầu kiến thức AI hay lập trình trước đó

---

## 🎯 Mục tiêu bài học

Sau bài này, bạn sẽ:

- ✅ Phân biệt rõ ràng giữa **Chatbot AI truyền thống** (ChatGPT/Gemini web) và **AI Agent**
- ✅ Hiểu cơ chế **Vòng lặp Agent (Agent Loop 5 bước)** giúp AI biết "tự kiểm tra và sửa sai"
- ✅ Hình thành **tư duy Agentic AI**: chuyển từ "tự làm từng bước + copy/paste" sang "giao mục tiêu + đặt tiêu chuẩn kiểm chứng"
- ✅ Thấy cách ứng dụng AI Agent cho cả **Non-Developer** (báo cáo, tài liệu, web cá nhân) lẫn **Developer** (code, test, deploy)

---

## 1. Tại sao Chatbot truyền thống vẫn khiến bạn mệt?

Hãy hình dung bạn nhờ một trợ lý trên web (Chatbot truyền thống) làm giúp bạn một công việc:

1. Bạn gõ yêu cầu: *"Viết cho tôi một trang web giới thiệu quán cà phê"* hoặc *"Phân tích 5 file báo cáo bán hàng và tổng hợp vào bảng"*.
2. Chatbot trả về một đoạn chữ (hoặc một đoạn code) nằm chết trên màn hình chat.
3. **Chính bạn** phải copy đoạn đó dán ra file, tự lưu, tự chạy thử.
4. Khi bị lỗi, **chính bạn** phải chụp màn hình hoặc copy dòng lỗi dán ngược lại vào ô chat.

```mermaid
flowchart LR
    subgraph "🔴 Chatbot truyền thống (Copy-Paste Loop)"
        U1["👤 Bạn"] -->|Hỏi| C1["💬 Chatbot"]
        C1 -->|Trả text/code| U1
        U1 -->|Tự copy, tự chạy, tự phát hiện lỗi| U1
    end

    style U1 fill:#fee2e2,stroke:#ef4444,color:#000
    style C1 fill:#fef3c7,stroke:#f59e0b,color:#000
```

> **Vấn đề cốt lõi:** Chatbot chỉ có **"miệng để nói"**, không có **"tay để thao tác file"** và không có **"mắt để nhìn kết quả thật"**.

---

## 2. AI Agent là gì? (Và vì sao nó thay đổi cuộc chơi)

> 💡 **Định nghĩa đơn giản:**  
> **AI Agent** là một hệ thống kết hợp **Mô hình suy luận (LLM — bộ não)** với **Công cụ thực thi (Tools — tay, chân, mắt)** để có thể **tự lập kế hoạch, hành động trực tiếp trên dữ liệu/mã nguồn thật, quan sát kết quả và tự sửa sai** cho đến khi đạt mục tiêu.

Hãy so sánh nhanh để thấy sự khác biệt:

| Tiêu chí | 💬 Chatbot truyền thống | 🤖 AI Agent (như Google Antigravity) |
|---|---|---|
| **Cách tương tác** | Hỏi → Đáp 1 lượt | Giao mục tiêu → Agent tự làm nhiều bước |
| **Truy cập dữ liệu** | Chỉ thấy những gì bạn copy-paste vào | Tự đọc/tìm kiếm file trong thư mục dự án |
| **Khả năng hành động** | Chỉ sinh văn bản | Tạo/sửa file, chạy lệnh kiểm tra, mở trình duyệt test giao diện, gọi API qua MCP |
| **Xử lý lỗi** | Bạn tự phát hiện rồi báo lại | Tự đọc log lỗi hoặc nhìn ảnh màn hình để tự sửa |
| **Vai trò của bạn** | Người trực tiếp gõ & sửa từng chút | **Quản lý / Kiến trúc sư**: duyệt kế hoạch, đặt tiêu chuẩn, nghiệm thu kết quả |

---

## 3. Bên dưới nắp máy: Vòng lặp Agent (Agent Loop 5 bước)

Một AI Agent chuyên nghiệp không "đoán mò một phát ăn ngay". Khi nhận nhiệm vụ từ bạn, nó chạy qua một **vòng lặp 5 bước** liên tục cho tới khi kết quả đạt chuẩn:

```mermaid
flowchart TD
    S1["1️⃣ Inspect Context\nĐọc file, tìm kiếm, xem quy tắc (Rules)"] --> S2["2️⃣ Plan Next Step\nLập kế hoạch bước tiếp theo"]
    S2 --> S3["3️⃣ Call Tool\nSửa file, chạy lệnh Terminal, mở Browser, gọi MCP"]
    S3 --> S4["4️⃣ Observe Result\nĐọc kết quả test, lỗi console, ảnh chụp màn hình"]
    S4 --> Check{"Đạt mục tiêu &\nkiểm chứng xong?"}
    Check -- "Chưa (còn lỗi/thiếu)" --> S2
    Check -- "Đã xong & Verified" --> Done["5️⃣ Deliver & Summarize\nTrình bày diff/báo cáo cho bạn nghiệm thu"]

    style S1 fill:#dbeafe,stroke:#2563eb,color:#000
    style S3 fill:#ede9fe,stroke:#7c3aed,color:#000
    style Check fill:#fef3c7,stroke:#d97706,color:#000
    style Done fill:#dcfce7,stroke:#16a34a,color:#000
```

### Ví dụ thực tế cho cả 2 nhóm học viên

#### 🌿 Góc nhìn Non-Developer (Làm báo cáo / Quản lý sản phẩm)
Bạn thả 5 file CSV doanh thu vào một thư mục và nhắn: *"Tổng hợp doanh thu theo tháng, phát hiện tháng nào sụt giảm bất thường và tạo cho tôi một dashboard HTML tương tác để xem biểu đồ."*
1. **Inspect:** Agent tự quét thư mục và đọc cấu trúc cột của 5 file CSV.
2. **Plan:** Xác định cần viết script gom dữ liệu rồi dựng giao diện biểu đồ.
3. **Call Tool:** Chạy script phân tích số liệu và tạo file dashboard tương tác (hoặc dùng `/generative_ui`).
4. **Observe:** Tự mở dashboard trong **Built-in Browser**, kiểm tra xem biểu đồ có bị trống hay báo lỗi không.
5. **Iterate & Deliver:** Sửa nốt lỗi hiển thị ngày tháng rồi mở sẵn dashboard đẹp mắt cho bạn xem.

#### 🛠️ Góc nhìn Developer (Sửa bug phần mềm)
Bạn giao: *"Khách hàng báo mã giảm giá hết hạn vẫn dùng được ở trang checkout. Hãy kiểm tra và viết test."*
1. **Inspect:** Agent tìm và đọc `checkout-controller` và `promo-validator`.
2. **Plan:** Thấy thiếu bước kiểm tra `expiresAt < now` trước khi tạo giao dịch.
3. **Call Tool:** Sửa logic kiểm tra và thêm unit test mới, rồi chạy `npm test`.
4. **Observe:** Thấy 1 test edge-case (múi giờ UTC vs local) vẫn fail.
5. **Iterate & Deliver:** Chuẩn hoá về UTC, chạy lại `npm test` xanh toàn bộ, trình bày diff cho bạn duyệt.

---

## 4. Tư duy "Agentic AI" — Điều gì quyết định 80% kết quả?

Người mới hay nghĩ: *"Cứ dùng AI xịn nhất là tự động ra sản phẩm hoàn hảo."* Thực tế kỹ thuật AI Agent năm 2026 chứng minh điều ngược lại: **chất lượng đầu ra phụ thuộc vào cách bạn thiết kế môi trường và tiêu chuẩn kiểm chứng (Harness) xung quanh AI.**

3 thói quen vàng bạn cần rèn ngay từ hôm nay:
1. **Giao mục tiêu rõ ràng + Tiêu chí "thế nào là xong":** Đừng chỉ nói *"Làm giúp tôi trang bán hàng"*. Hãy nói rõ trang cần gì và cách kiểm tra (ví dụ: *"hiển thị tốt trên màn hình điện thoại 390px và không có lỗi đỏ ở Console"*).
2. **Giữ an toàn bằng ranh giới rõ ràng:** Luôn để AI làm việc trong thư mục dự án riêng, có nút "Save Game" (Git) và Sandbox bảo vệ — bạn sẽ học chi tiết ở Section 2.
3. **Luôn yêu cầu bằng chứng (Verification):** Không tin lời AI nói *"Tôi đã làm xong"*; hãy yêu cầu Agent tự chạy kiểm tra hoặc mở trình duyệt cho bạn thấy tận mắt.

---

## 📝 Tóm tắt bài học

| Khái niệm | Ghi nhớ cốt lõi |
|---|---|
| **AI Agent** | LLM + Tools (file, terminal, browser, MCP) có khả năng tự hành động và tự sửa sai. |
| **Agent Loop 5 bước** | Inspect → Plan → Call Tool → Observe Result → Iterate until verified. |
| **Vai trò con người** | Chuyển từ người gõ/copy-paste sang **Supervisor / Product Owner** đặt mục tiêu và nghiệm thu. |

---

## ⏭️ Bài tiếp theo

**[Bài 1.2: Google Antigravity là gì? Hệ sinh thái 4 Surfaces](lesson-02-what-is-google-antigravity.md)** — Khám phá toàn cảnh Google Antigravity: từ Antigravity App (có cả chế độ cho Non-Dev lẫn Dev), CLI `agy`, IDE Extensions đến Python SDK.

---

*📚 Section 1 · Google Antigravity: Xây dựng AI Agent, AI App & Vibe Coding*
