# 📘 Bài 3.3: Thiết kế Prompt & Harness hiệu quả

> **Section:** Section 3 · Prompt Engineering for AI Agents  
> **Thời lượng:** ~30 phút  
> **Yêu cầu:** Đã hoàn thành Bài 3.2

---

## 🎯 Mục tiêu bài học

Sau bài này, bạn sẽ:

- ✅ Nắm vững **Framework 4 phần** chuẩn Google Antigravity: **Goal · Scope & Inputs · Constraints · Verification**
- ✅ Biết cách **phân tầng chỉ thị (Layering Instructions)**: cái nào đưa vào `AGENTS.md`, cái nào vào Skills, cái nào viết trong Prompt
- ✅ Hiểu khái niệm **Harness Engineering** (tại sao "khung kiểm chứng" quanh LLM quan trọng hơn câu chữ màu mè)
- ✅ Thành thạo combo **`/plan /grill-me`** để phỏng vấn làm rõ yêu cầu trước khi Agent viết bất kỳ dòng code nào

---

## 1. Framework 4 phần cho mọi Agent Prompt

Bạn không cần một mẫu cứng nhắc cho mọi tin nhắn ngắn, nhưng với bất kỳ tác vụ thực tế nào, hãy đảm bảo prompt trả lời đủ **4 câu hỏi**:

| Thành phần | Trả lời câu hỏi gì? | Ví dụ cho Non-Dev | Ví dụ cho Developer |
|---|---|---|---|
| **1. Goal** | Kết quả cuối cùng muốn đạt được là gì? | Tạo trang web giới thiệu sự kiện Workshop AI | Thêm bộ lọc ngày và trạng thái vào bảng đơn hàng |
| **2. Scope & Inputs** | Đọc file/dữ liệu nào? Sửa ở đâu? | Lấy thông tin từ `@brief-workshop.md`, lưu vào `landing.html` | Sửa trong `@src/pages/Orders.tsx` và `@src/hooks/useOrders.ts` |
| **3. Constraints** | Giới hạn, điều **KHÔNG** được làm? | Không tự bịa số liệu diễn giả; chỉ dùng 2 màu chủ đạo xanh & trắng | Không thêm thư viện ngoài; giữ nguyên API response hiện tại |
| **4. Verification** | Làm sao chứng minh đã xong và chạy đúng? | Mở `/browser` kiểm tra cả màn hình máy tính và điện thoại 390px | Viết test với Vitest cho case rỗng & chạy `npm run typecheck && npm test` |

### 3 thói quen giúp prompt sắc nét gấp đôi:
1. **Dùng Negative Constraints rõ ràng:** Nói thẳng thứ không được sửa (VD: *"Không sửa file database migration cũ"*).
2. **Đưa 1 ví dụ cụ thể thay vì tả bằng lời:** Nếu muốn bảng CSV/JSON hoặc mẫu email theo một bố cục riêng, dán **1 mẫu ngắn** ngay trong prompt.
3. **Kết thúc bằng một bài kiểm tra chạy được (Runnable Check):** Đây chính là cầu nối sang **Harness Engineering**.

---

## 2. Tư duy "Harness Engineering" — Bí mật của các đội ngũ AI hàng đầu 2026

Các nghiên cứu mới nhất (từ Anthropic, OpenAI và arXiv 2026 *Code as Agent Harness*) đều đi đến cùng một kết luận:
> **Chất lượng của AI Agent phụ thuộc vào "Bộ khung" (Harness) bao quanh mô hình hơn là việc nắn nót từng từ trong câu prompt.**

**Harness của một dự án gồm:**
1. **Bối cảnh bền vững (`AGENTS.md` / Rules):** Agent tự biết quy tắc mà bạn không phải nhắc lại.
2. **Công cụ kiểm tra tự động:** Trình kiểm tra kiểu (`tsc`), linter (`eslint`), test runner (`vitest`/`pytest`), và trình duyệt (`/browser`).
3. **Cổng chặn an toàn (Hooks & Permissions):** `PreToolUse` / `PostToolUse` tự chạy linter hoặc chặn lệnh nguy hiểm (học ở Section 6).

```mermaid
flowchart TD
    L1["1️⃣ Global & Workspace Rules\n(AGENTS.md · .agents/rules/*.md)\nQuy ước bền vững của dự án"] --> L2["2️⃣ Reusable Skills\n(.agents/skills/*/SKILL.md)\nQuy trình chuyên môn nạp khi cần"]
    L2 --> L3["3️⃣ Turn Prompt (4 phần)\nGoal · Scope · Constraints · Verification"]
    L3 --> L4["4️⃣ Verification Harness\nTypecheck · Unit Tests · /browser · Hooks"]

    style L1 fill:#f59e0b,stroke:#d97706,color:#000
    style L2 fill:#8b5cf6,stroke:#7c3aed,color:#fff
    style L3 fill:#ec4899,stroke:#db2777,color:#fff
    style L4 fill:#10b981,stroke:#059669,color:#fff
```

---

## 3. Combo quyền lực: `/plan /grill-me` cho bài toán mơ hồ

Khi bạn mới có ý tưởng sơ khai trong đầu (chưa rõ hết chi tiết kỹ thuật hoặc trường hợp biên), đừng vội bảo Agent làm ngay. Hãy ghép 2 lệnh chính thức của Antigravity trong cùng 1 câu lệnh:

```text
/plan /grill-me Tôi muốn làm một form đăng ký nhận tài liệu có xác thực email và tự động gửi file PDF cho người dùng.
```

**Điều gì sẽ xảy ra?**
1. **`/grill-me`** kích hoạt trước: Agent tạm dừng không viết code, lần lượt hỏi bạn các câu hỏi sắc bén (VD: *"Gửi PDF qua link tải trực tiếp hay gửi qua email? Dùng dịch vụ email nào? Nếu người dùng nhập email ảo thì xử lý ra sao?"*).
2. **`/plan`** tổng hợp toàn bộ câu trả lời của bạn thành một bản **Implementation Plan Artifact** rõ ràng.
3. Bạn đọc bản kế hoạch, ghi chú (inline comments) sửa lại chi tiết nếu muốn, rồi bấm **Proceed** để Agent thi công chuẩn xác!

---

## 📝 Tóm tắt bài học

- Áp dụng **4 phần (Goal · Scope · Constraints · Verification)** để viết mọi prompt rõ ràng, không phải sửa đi sửa lại.
- Đưa quy ước lặp lại xuống **Rules & Skills**; giữ Turn Prompt tập trung 100% vào bài toán hiện tại.
- Luôn dùng **`/plan /grill-me`** cho các tính năng mới hoặc yêu cầu còn nhiều điểm mở.

---

## ⏭️ Bài tiếp theo

**[Bài 3.4: Debug Prompt & 3 Lớp Kiểm Chứng (Verification Loop)](lesson-04-debug-and-verify-prompts.md)** — Cách xử lý ngay khi Agent đi chệch hướng, và bộ 3 lớp kiểm chứng chống lỗi "Agent làm giả test pass".

---

*📚 Section 3 · Prompt Engineering · Google Antigravity: Xây dựng AI Agent, AI App & Vibe Coding*
