# 📘 Bài 2.1: Model trong AI Agent & Orchestrator

> **Section:** Section 2 · Core Concepts  
> **Thời lượng:** ~25 phút  
> **Yêu cầu:** Đã hoàn thành Section 1

---

## 🎯 Mục tiêu bài học

Sau bài này, bạn sẽ:

- ✅ Phân biệt được các dòng model mới nhất trong Antigravity: **Gemini 4 Neon, Carbon, Hydrogen** và **Claude Sonnet 5.5 / Opus 5.5**
- ✅ Biết cách chỉnh **Thinking Level (Mức độ suy luận)** `Low` / `Medium` / `High` / `Extra` sao cho vừa nhanh vừa tiết kiệm quota
- ✅ Hiểu và biết bật chế độ **Orchestrator** — tự động ghép cặp *Planner Model* + *Executor Model* trong cùng 1 lượt chạy
- ✅ Nắm danh sách các model cũ sắp ngừng hỗ trợ (`30/11/2026`) để không xây quy trình phụ thuộc vào chúng

---

## 1. "Bộ não" của AI Agent: Bảng xếp hạng Models mới nhất

Trong Antigravity, bạn có thể đổi model ngay dưới ô chat bất kỳ lúc nào (lựa chọn được lưu cho cuộc trò chuyện đó). Thay vì dùng các model thế hệ cũ (như Gemini 1.5, Claude 3.5), Antigravity hiện cung cấp thế hệ model suy luận tiên tiến:

| Model | Context Window | Thinking Levels | Gói hỗ trợ | Khi nào nên chọn? |
|---|---|---|---|---|
| **Gemini 4 Neon** *(mặc định gói trả phí)* | Lên tới **512K** tokens | `Low`, `Medium` (mặc định), `High`, **`Extra`** (`xhigh`) | Paid Pro, Ultra, Enterprise | Thiết kế hệ thống phức tạp, bug hóc búa, refactor đa repo. |
| **Gemini 4 Carbon** | Lớn | `Low`, `Medium`, `High` | Paid Pro, Ultra, Enterprise | Tác vụ kỹ thuật cân bằng tốc độ & độ sâu suy luận. |
| **Gemini 4 Hydrogen** *(mặc định Free/Plus/Trial)* | Lớn | `Low`, `Medium`, `High`, **`Extra`** (`xhigh`) | **Tất cả các gói** (Free → Enterprise) | Code hàng ngày, viết tài liệu, tạo UI nhanh, viết unit test, làm executor siêu tốc. |
| **Claude Sonnet 5.5 (thinking)** | Lớn | Thinking | Paid Pro *(non-trial)*, Ultra, Enterprise | Viết code frontend/UI tinh tế, phân tích văn bản dài sắc sảo. |
| **Claude Opus 5.5 (thinking)** | Lớn | Thinking | Paid Pro *(non-trial)*, Ultra, Enterprise | Kiến trúc hệ thống, review bảo mật, lập kế hoạch khó. |
| **Orchestrator** | Tuỳ cặp | Cố định tối ưu | Paid Pro, Ultra, Enterprise | **Khuyên dùng mặc định** cho việc thực chiến hằng ngày! |

> [!WARNING]
> **Cập nhật vòng đời Model (Deprecation Notice):** Các model **Gemini 4 Argon**, **Gemini 3.8 Flash**, **Claude 4.6 (Sonnet/Opus)** và **GPT-OSS-120b** sẽ chính thức ngừng hoạt động vào ngày **30/11/2026**. Hãy chuyển toàn bộ workflow/project của bạn sang **Gemini 4 Neon / Carbon / Hydrogen** hoặc **Claude 5.5**!

*(Ngoài ra, Antigravity còn dùng ngầm model **Nano Banana 2** cho các tác vụ sinh ảnh minh hoạ / mockup / sơ đồ hệ thống).*

---

## 2. Thinking Level (Mức độ suy luận): Low · Medium · High · Extra

Hãy tưởng tượng **Thinking Level** giống như "thời gian bạn cho AI ngồi nháp trước khi trả lời":
- **`Low`:** Trả lời gần như tức thì — hợp với đổi tên biến, sửa chính tả, hỏi cú pháp đơn giản.
- **`Medium` *(Mặc định)*:** Cân bằng giữa tốc độ và chất lượng — dùng cho 80% công việc thường ngày.
- **`High`:** Suy nghĩ kỹ hơn nhiều bước, kiểm tra các trường hợp biên trước khi đụng vào file.
- **`Extra` (`xhigh` trong CLI):** Mức suy luận tối đa trên **Gemini 4 Neon** và **Gemini 4 Hydrogen** — chỉ bật khi gặp lỗi logic siêu khó, race condition, hoặc thiết kế kiến trúc quan trọng (vì tốn thời gian và quota hơn).

Trên Antigravity CLI, bạn có thể chỉ định trực tiếp:
```bash
agy --model gemini-4-neon-xhigh
```

---

## 3. Orchestrator: Bí quyết vừa Thông minh vừa Tiết kiệm

Trước đây, người dùng hay phải tự chọn tay: lúc lập kế hoạch thì đổi sang model xịn (nhưng chậm và đắt), lúc sửa 10 file thì đổi về model nhanh.

**Orchestrator** giải quyết tự động việc đó ngay trong **1 lượt trả lời duy nhất**:

```mermaid
flowchart LR
    U["👤 Prompt của bạn"] --> P["🧠 Orchestrator (Planner)\nGemini 4 Neon / Carbon / Claude Opus 5.5\n• Đọc codebase (read-only)\n• Chốt kế hoạch cụ thể"]
    P -->|Giao việc rõ ràng| E["⚡ Executor Model\nGemini 4 Hydrogen / Claude Sonnet 5.5\n• Tìm kiếm, sửa file, chạy build & test"]
    E -->|Gặp lỗi 2 lần hoặc lệch thiết kế| P
    E -->|Xong bước| P2["🔍 Planner nghiệm thu\nvà báo cáo cho bạn"]

    style P fill:#8b5cf6,stroke:#7c3aed,color:#fff
    style E fill:#10b981,stroke:#059669,color:#fff
    style P2 fill:#3b82f6,stroke:#2563eb,color:#fff
```

- **Khác biệt lớn:** Orchestrator **không phải** bộ định tuyến đoán mò một lần ở đầu. Hai model **chuyển quyền qua lại (hand-off)** liên tục trong cùng một lượt: nếu Executor chạy test thất bại 2 lần hoặc phát hiện kiến trúc cũ có vấn đề, nó tự trả quyền cho Planner sửa lại kế hoạch rồi mới làm tiếp!
- **Tuỳ chỉnh (Google AI Pro Paid & Ultra):** Vào **Settings > Models > Orchestrator Settings** (hoặc hover vào mục **Orchestrator** trong model selector) để chọn Planner (`Neon`, `Carbon`, `Claude Opus 5.5`) và Executor (`Hydrogen`, `Claude Sonnet 5.5`). *(Lưu ý: trên Gemini Enterprise, Orchestrator mặc định ghép cố định Carbon High + Hydrogen High).*

---

## 4. Ma trận chọn Model nhanh cho Non-Dev & Dev

| Nhu cầu của bạn | Chọn gì? |
|---|---|
| Đang dùng gói **Free** hoặc **Pro Trial**, hoặc làm việc nhanh gọn | **Gemini 4 Hydrogen** (`Medium` mặc định; bật `High`/`Extra` khi cần suy luận sâu) |
| Viết tài liệu chiến lược, thiết kế giao diện web đẹp, PRD phức tạp | **Claude Sonnet 5.5** hoặc **Gemini 4 Neon** (`High`) |
| Xây dựng tính năng nhiều file mỗi ngày (gói Pro Paid / Ultra) | **Orchestrator** (`Neon` + `Hydrogen`) |
| Sửa bug hóc búa liên quan concurrency / database / thuật toán | **Gemini 4 Neon (`Extra`)** hoặc lệnh **`/boost`** |

---

## 📝 Tóm tắt bài học

- Bộ ba chủ lực của Google DeepMind trên Antigravity là **Gemini 4 Neon** (512K context, mạnh nhất), **Gemini 4 Carbon**, và **Gemini 4 Hydrogen** (nhanh, dùng được trên mọi gói kể cả Free), cùng **Claude Sonnet/Opus 5.5**.
- Tránh sử dụng các model sắp bị gỡ bỏ ngày **30/11/2026** (`Gemini 4 Argon`, `Gemini 3.8 Flash`, `Claude 4.6`, `GPT-OSS-120b`).
- **Orchestrator** giúp bạn kết hợp chất lượng lập kế hoạch của model lớn với tốc độ và chi phí thấp của model thực thi mà không cần đổi tay.

---

## ⏭️ Bài tiếp theo

**[Bài 2.2: Agent Modes, Permissions & Terminal Sandbox](lesson-02-agent-modes-and-permissions.md)** — Học cách đặt "hàng rào an toàn" cho AI Agent để vừa chạy tự động nhanh, vừa tuyệt đối không làm hỏng máy hay lộ mật khẩu `.env`.

---

*📚 Section 2 · Core Concepts · Google Antigravity: Xây dựng AI Agent, AI App & Vibe Coding*
