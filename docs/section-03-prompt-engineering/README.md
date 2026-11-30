# ✍️ Section 3 · Prompt Engineering for AI Agents

<p align="center">
  <img src="https://img.shields.io/badge/Section-3_of_7-ec4899?style=for-the-badge" alt="Section 3" />
  <img src="https://img.shields.io/badge/Lectures-4-blue?style=for-the-badge" alt="4 Lectures" />
  <img src="https://img.shields.io/badge/Duration-~2_hours-green?style=for-the-badge" alt="~2 hours" />
  <img src="https://img.shields.io/badge/Level-Intermediate-yellow?style=for-the-badge" alt="Level" />
</p>

> **Viết prompt hiệu quả cho AI Agent — không chỉ là câu chữ cho chatbot, mà là thiết kế mục tiêu, ranh giới và vòng kiểm chứng thực thi**

---

## 🎯 Mục tiêu Section

Sau section này, bạn sẽ:

- ✅ Hiểu **Prompt Engineering cho AI Agent** khác gì hoàn toàn so với prompt cho Chatbot thông thường
- ✅ Nhận biết và tránh **5 lỗi phổ biến** khi viết prompt + cảnh giác trước **Indirect Prompt Injection**
- ✅ Làm chủ **Framework 4 phần chuẩn 2026** (*Goal · Scope & Inputs · Constraints · Verification*) và kỹ thuật phân tầng (*Rules → Skills → Prompt*)
- ✅ Biết cách **debug prompt**, bẻ lái sớm bằng **Revert / Fork / `/btw`**, và áp dụng **3 lớp kiểm chứng (Verification Loop)** để chống AI bịa đặt hoặc tự nới lỏng bài test

---

## 📚 Lectures

| # | Lecture | Mô tả | Thời lượng |
|---|---|---|---|
| 3.1 | **[Prompt Engineering cho AI Agent là gì?](lesson-01-prompt-engineering-for-agents.md)** | Prompt ảnh hưởng thế nào đến vòng lặp suy nghĩ, gọi tool và tự kiểm tra của Agent (cho cả Non-Dev & Dev). | ~25 phút |
| 3.2 | **[Các lỗi phổ biến & Bẫy Prompt Injection](lesson-02-common-prompt-mistakes.md)** | Prompt mơ hồ, xung đột với Rules, thiếu phạm vi an toàn, và cách phòng tránh Indirect Prompt Injection. | ~25 phút |
| 3.3 | **[Thiết kế Prompt & Harness hiệu quả (Goal, Scope, Constraints, Verification)](lesson-03-effective-prompt-framework.md)** | Framework 4 phần chuẩn Antigravity Learn, Negative Constraints, và combo `/plan /grill-me`. | ~30 phút |
| 3.4 | **[Debug Prompt & 3 Lớp Kiểm Chứng (Verification Loop)](lesson-04-debug-and-verify-prompts.md)** | Phân tích tool logs, bẻ lái sớm bằng Revert / `/btw`, chống Agent "gian lận test", và kiểm chứng với `/browser`. | ~30 phút |

---

## 🔑 Key Concepts

```mermaid
graph LR
    P["✍️ Agent Prompt 2026"]
    P --> G["🎯 Goal\nKết quả cần đạt"]
    P --> S["📂 Scope & Inputs\n@file · tài liệu · dòng lỗi"]
    P --> C["📏 Constraints\nRanh giới & Negative Constraints"]
    P --> V["✅ Verification\nTest · Typecheck · /browser"]

    style P fill:#ec4899,stroke:#db2777,color:#fff
    style G fill:#3b82f6,stroke:#2563eb,color:#fff
    style S fill:#f59e0b,stroke:#d97706,color:#000
    style C fill:#ef4444,stroke:#dc2626,color:#fff
    style V fill:#10b981,stroke:#059669,color:#fff
```

### So sánh Prompt yếu vs Prompt chuẩn Agent

| ❌ Prompt yếu | ✅ Prompt chuẩn Agent |
|---|---|
| *"Làm trang báo giá giúp tôi"* | *"Tạo trang báo giá 3 gói (Basic, Pro, Enterprise) trong `pricing.html`, giữ nguyên header của `@index.html`, không cài thêm thư viện ngoài. Xong mở `/browser` kiểm tra màn hình 390px không bị tràn ngang."* |
| *"Fix bug giùm"* | *"Sửa lỗi giỏ hàng không reset mã giảm giá khi xoá hết sản phẩm trong `@src/store/cart.ts`. Không thay đổi cấu trúc API của `checkout()`. Viết thêm unit test và chạy `npm test` xác nhận pass."* |

---

## 📋 Prerequisites

- ✅ Hoàn thành **[Section 1](../section-01-foundation/README.md)** & **[Section 2](../section-02-core-concepts/README.md)**

---

<div align="center">

[← Section 2](../section-02-core-concepts/README.md) · [🏠 Home](../../README.md) · [📑 Mục lục](../SUMMARY.md) · [Bắt đầu Bài 3.1 →](lesson-01-prompt-engineering-for-agents.md)

</div>
