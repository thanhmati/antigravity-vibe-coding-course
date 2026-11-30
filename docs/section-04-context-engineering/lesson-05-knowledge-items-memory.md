# 📘 Bài 5: Knowledge Items, `/learn` & Tối Ưu Bộ Nhớ Dài Hạn

> **Section:** Context Engineering – Giúp AI Agent "Nhớ" & Tối Ưu Token  
> **Thời lượng:** 30-35 phút  
> **Yêu cầu:** Đã học Bài 4 – Just-in-Time Context

---

## 🎯 Mục tiêu bài học

Sau bài này, bạn sẽ:

- ✅ Hiểu **Bộ nhớ dài hạn** trong Antigravity gồm những lớp nào (**Knowledge Items**, **`AGENTS.md` / `.agents/rules/`**, **Skills**, và **`/learn`**)
- ✅ Thành thạo quy trình biến mọi lỗi sửa trong phiên chat thành tri thức bền vững bằng **`/learn`** (`learning_proposal.md`)
- ✅ Hiểu cách Antigravity tự chống phình token từ công cụ ngoài bằng **Lazy vs Eager MCP Loading** và lệnh **`/context`** trên CLI
- ✅ Có **Context Hygiene Checklist** trọn bộ cho cả **Non-Developer** và **Developer**

---

## 1. Bản đồ Bộ nhớ Dài hạn của Antigravity

Từ Bài 1 đến Bài 4, bạn đã giải quyết xong **Bộ nhớ trong 1 phiên** (`/compact`, `/btw`, Revert) và **Bộ nhớ theo file dự án** (`AGENTS.md`, `ARCHITECTURE.md`, `PLAN.md`). Nhưng làm thế nào để Agent **ngày càng thông minh hơn** sau mỗi tuần bạn làm việc cùng nó?

```mermaid
graph TD
    MEM["🧠 Bộ nhớ Dài hạn Antigravity"]
    MEM --> KI["🗂️ Knowledge Items (KI)\n(~/.gemini/antigravity/)\nTự động chắt lọc tri thức xuyên phiên"]
    MEM --> RL["📜 AGENTS.md & .agents/rules/\nQuy tắc bền vững của dự án & toàn máy"]
    MEM --> SK["🧩 Agent Skills (SKILL.md)\nQuy trình từng bước nạp theo nhu cầu"]
    MEM --> LN["⚡ /learn Command\nCầu nối tự động chuyển sửa lỗi → Rule/Skill"]

    style MEM fill:#4f46e5,stroke:#4338ca,color:#fff
    style KI fill:#ec4899,stroke:#db2777,color:#fff
    style RL fill:#f59e0b,stroke:#d97706,color:#000
    style SK fill:#10b981,stroke:#059669,color:#fff
    style LN fill:#3b82f6,stroke:#2563eb,color:#fff
```

### 1.1 Knowledge Items (KI) — "Sổ tay kinh nghiệm cá nhân" của Antigravity
Trong quá trình bạn làm việc trên Antigravity App, hệ thống tự động duy trì dữ liệu cục bộ trong `~/.gemini/antigravity/` gồm **Artifacts**, lịch sử **transcript**, và **Knowledge Items (KI)** — nơi chắt lọc lại các mẫu kiến trúc, luồng triển khai, và thói quen dự án để Agent không phải khám phá lại từ con số 0 ở những phiên sau.

### 1.2 Global Rules & Workspace Rules (`~/.gemini/AGENTS.md` vs `<project>/AGENTS.md`)
- **Workspace (`<project>/AGENTS.md`):** Những gì chỉ đúng cho dự án này (tech stack, cấu trúc thư mục, giọng văn của sản phẩm).
- **Global (`~/.gemini/AGENTS.md` hoặc `~/.gemini/config/rules/*.md`):** Phong cách làm việc của **chính bạn** áp dụng cho mọi dự án (VD: *"Luôn trả lời bằng Tiếng Việt"*, *"Trước khi đề xuất lệnh shell phá huỷ dữ liệu phải giải thích rõ"*, *"Không tự động tạo commit khi chưa hỏi"*).

---

## 2. Tự động hoá Trí nhớ với `/learn`

Sai lầm lớn nhất của người dùng Vibe Coding là **sửa lỗi cho Agent bằng miệng rồi thôi** — ngày mai mở cuộc trò chuyện mới, Agent lại mắc đúng lỗi đó!

Lệnh **`/learn`** giải quyết triệt để vòng lặp khó chịu này:

1. **Khi nào bấm `/learn`?** Ngay sau khi bạn vừa chỉ cho Agent một quy tắc quan trọng, một lệnh test đặc biệt, hoặc vừa sửa một lỗi do nó hiểu sai thói quen của bạn.
2. **Cách dùng:**
   ```text
   /learn
   ```
   hoặc chỉ rõ bài học:
   ```text
   /learn Luôn xuất báo cáo phân tích dưới dạng file Markdown kèm bảng tóm tắt ở đầu file
   ```
3. **Cơ chế an toàn (Proposal-First):** Agent **không sửa bừa file cấu hình**. Nó phân tích xem đây là **Rule** hay **Skill**, chọn phạm vi **Workspace** hay **Global**, kiểm tra file cũ để cập nhật (tránh trùng lặp), rồi sinh ra **`learning_proposal.md`** để bạn duyệt (**Proceed**) trước khi lưu!

---

## 3. Bí mật ít người biết: Chống "MCP Tool Bloat" & Đo bằng `/context`

Một trong những nguyên nhân ngầm làm đầy Context Window nhanh nhất năm 2026 là **cắm quá nhiều MCP Servers** (ví dụ GitHub MCP + Supabase MCP + Notion MCP + Vercel MCP = hơn 60–100 tools với hàng chục nghìn tokens mô tả JSON schema!).

### Antigravity xử lý việc này thông minh ra sao?
- **Lazy Loading (Mặc định):** Thay vì nhồi toàn bộ schema của 80 MCP tools vào System Prompt mỗi lượt, Antigravity ghi schema ra ổ cứng (`~/.gemini/antigravity/mcp/<server>/<tool>.json`) và chỉ đưa tên tool ngắn gọn vào prompt. Khi cần dùng tool nào, Agent mới mở file JSON đó đọc và gọi qua `call_mcp_tool`.
- **Eager Loading (`"eager": true`):** Chỉ dùng cho 1–2 tool bạn gọi liên tục ở mọi lượt để tiết kiệm 1 bước đọc đĩa.
- **Mẹo vàng:** Vào **Customizations > Installed** (App) hoặc `/mcp` (CLI) **tắt (Disable)** các MCP server không dùng trong dự án hiện tại để giải phóng tối đa không gian!

### Kiểm tra sức khoẻ Context Window bằng `/context` (CLI)
Mở terminal gõ `agy` và chạy `/context` bất kỳ lúc nào để xem biểu đồ phân chia token theo từng hạng mục:
- System instructions & Built-in tools
- Rules (`always_on`) & Skills metadata
- MCP Tools (Eager vs Lazy)
- Messages & Checkpoints

---

## 4. Context Hygiene Checklist (Cho cả Non-Dev & Dev)

Hãy biến 6 thói quen này thành phản xạ tự nhiên mỗi ngày:

- [ ] **1. Có `AGENTS.md` gọn (<150 dòng):** Chứa quy ước cốt lõi; tách chi tiết sang `.agents/rules/*.md` (`glob` / `model_decision`).
- [ ] **2. Dùng `@` và Quote (`Cmd/Ctrl + L`):** Không copy-paste cả file dài vào khung chat.
- [ ] **3. Tách câu hỏi phụ bằng `/btw`:** Giữ mạch chính sạch 100%.
- [ ] **4. Chủ động `/compact <focus>`:** Nén ngay sau khi vừa đọc hiểu xong tài liệu/codebase hoặc xong 1 milestone.
- [ ] **5. Dừng & Revert (`/rewind`) ngay khi lạc hướng:** Không tranh cãi sửa chồng lên ngữ cảnh đã hỏng.
- [ ] **6. Chốt hạ bằng `/learn`:** Biến mỗi lần rút kinh nghiệm thành Rule hoặc Skill cho tương lai!

---

## 📝 Tóm tắt bài học

| Công cụ / Cơ chế | Vai trò trong Bộ nhớ & Tối ưu Context |
|---|---|
| **Knowledge Items & Global Rules** | Lưu giữ tri thức và thói quen cá nhân xuyên suốt mọi cuộc trò chuyện |
| **`/learn`** | Tự động phân loại và đề xuất lưu bài học thành Rule hoặc Skill (`learning_proposal.md`) |
| **Lazy MCP Loading** | Giữ schema MCP trên đĩa, chỉ nạp khi gọi để không làm tràn Context Window |
| **`/context` (CLI)** | Đo trực quan từng % bộ nhớ Context Window đang dùng vào việc gì |

---

## ⏭️ Section tiếp theo

**[Section 5 · Multi-Agent Systems & Orchestration →](../section-05-multi-agent/README.md)** — Khi 1 Agent không đủ sức gánh cả dự án lớn, đã đến lúc học cách điều phối cả một đội ngũ AI với **Orchestrator, Subagents, Dynamic Workflows, `/swarm`, `/boost`, và `/teamwork`**!

---

*📚 Context Engineering · Google Antigravity: Xây dựng AI Agent, AI App & Vibe Coding*
