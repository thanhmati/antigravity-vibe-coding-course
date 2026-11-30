# 📘 Bài 2.8: Agent Skills là gì? Chuẩn mở `agentskills.io`

> **Section:** Section 2 · Core Concepts  
> **Thời lượng:** ~25 phút  
> **Yêu cầu:** Đã hoàn thành Bài 2.7

---

## 🎯 Mục tiêu bài học

Sau bài này, bạn sẽ:

- ✅ Hiểu **Agent Skills** theo chuẩn mở quốc tế **`agentskills.io`** và lý do nó thay thế Legacy Workflows
- ✅ Nắm vững cấu trúc thư mục của một Skill (`SKILL.md` + `scripts/`, `examples/`, `resources/`)
- ✅ Hiểu cơ chế **Progressive Disclosure (Nạp thông tin lũy tiến 3 bước)** giúp Agent có hàng chục kỹ năng mà vẫn không tốn RAM (Context Window)
- ✅ Phân biệt rõ vị trí lưu Skill theo **Workspace** (`.agents/skills/`) và **Global** (`~/.gemini/config/skills/`)

---

## 1. Agent Skills là gì?

> 💡 **Định nghĩa:**  
> **Agent Skill** là một **"gói tri thức & quy trình đóng hộp"** theo chuẩn mở [agentskills.io](https://agentskills.io/home) giúp AI Agent biết cách xử lý một công việc chuyên biệt một cách nhất quán — kèm theo hướng dẫn, ví dụ mẫu, và script thực thi sẵn.

Nếu **Rules** là *"Luật lệ chung phải nhớ mọi lúc"* (ví dụ: không dùng biến `any`), thì **Skills** là *"Sách hướng dẫn nghề chuyên sâu chỉ mở ra khi gặp đúng việc"* (ví dụ: quy trình tối ưu ảnh web, quy trình kiểm thử accessibility, quy trình viết báo cáo tài chính quý).

---

## 2. Giải phẫu một Skill chuẩn

Khác với file text đơn lẻ ngày trước, một Skill là một **thư mục hoàn chỉnh**:

```text
my-skill/
├── SKILL.md       # 🔴 BẮT BUỘC: Metadata (YAML frontmatter) + Hướng dẫn từng bước
├── scripts/       # ⚪ Tùy chọn: Các script Python/Bash/Node chạy trực tiếp
├── examples/      # ⚪ Tùy chọn: Code mẫu hoặc tài liệu mẫu chuẩn
└── resources/     # ⚪ Tùy chọn: Template, JSON schema, bảng thuật ngữ...
```

### Định dạng chuẩn của `SKILL.md`:
```markdown
---
name: weekly-status-report
description: Tạo báo cáo tiến độ tuần từ git commits và danh sách task. Sử dụng khi người dùng yêu cầu tổng hợp báo cáo cuối tuần hoặc cập nhật cho sếp/khách hàng.
---

# Quy trình Tạo Báo cáo Tuần

1. Chạy script `scripts/collect_commits.sh --help` để xem cách lấy log 7 ngày gần nhất.
2. Phân loại kết quả thành 3 nhóm: Đã hoàn thành, Đang triển khai, Rủi ro/Cần hỗ trợ.
3. Trình bày theo đúng mẫu trong `examples/report-template.md` bằng tiếng Việt rõ ràng.
```

> [!TIP]
> **Mẹo viết `description` chuẩn:** Hãy viết ở ngôi thứ 3 và chứa đầy đủ từ khoá ngữ cảnh (**làm gì** + **khi nào nên dùng**). Chính trường `description` này là thứ duy nhất Agent nhìn thấy ban đầu để quyết định có mở Skill ra đọc hay không!

---

## 3. Cơ chế "Progressive Disclosure" — Tại sao Skills tiết kiệm Token cực tốt?

Bạn có thể cài **50 Skills** trong máy mà cuộc trò chuyện vẫn nhẹ tênh nhờ cơ chế 3 bước thông minh:

```mermaid
flowchart LR
    S1["1️⃣ Discovery (Mỗi lượt)\nAgent chỉ thấy danh sách:\nname + description (~vài chục tokens/skill)"] --> S2{"2️⃣ Activation\nPrompt của bạn khớp\n với description?"}
    S2 -->|Không| Skip["⏭️ Bỏ qua (0 tốn thêm token)"]
    S2 -->|Có| Read["📖 Agent tự đọc toàn bộ SKILL.md\nvà chạy scripts/ nếu cần"]
    Read --> Exec["3️⃣ Execution\nThực thi chính xác theo quy trình"]

    style S1 fill:#dbeafe,stroke:#2563eb,color:#000
    style Read fill:#fef3c7,stroke:#d97706,color:#000
    style Exec fill:#dcfce7,stroke:#16a34a,color:#000
```

Ngoài ra, theo hướng dẫn chính thức của Antigravity:
- **Dùng scripts như hộp đen (Black boxes):** Khuyến khích Agent chạy `scripts/my_script.py --help` thay vì đọc toàn bộ mã nguồn script vào context.
- **Mỗi Skill làm tốt 1 việc:** Đừng gộp tất cả thành một siêu-skill khổng lồ.

---

## 4. Vị trí lưu & 2 cách gọi Skill

| Phạm vi | Đường dẫn chuẩn trong Antigravity | Khi nào dùng? |
|---|---|---|
| **Workspace Skill** | `<project>/.agents/skills/<skill-name>/SKILL.md` | Quy trình riêng của dự án này; commit lên Git để cả team dùng chung. |
| **Global Skill** | `~/.gemini/config/skills/<skill-name>/SKILL.md` | Kỹ năng cá nhân bạn muốn dùng cho mọi dự án trên máy. |

*(Lưu ý: Antigravity cũng tự đồng bộ skill nằm trong Plugins Marketplace tại `~/.gemini/config/plugins/<plugin>/skills/` và vẫn tương thích ngược với thư mục cũ `.agent/skills/`).*

### 2 cách kích hoạt Skill:
1. **Tự động (Autonomous):** Bạn chỉ cần nói tự nhiên (ví dụ: *"Tổng hợp giúp tôi báo cáo tuần này"*), Agent tự thấy `weekly-status-report` khớp và kích hoạt.
2. **Gọi đích danh bằng Slash Command:** Gõ `/weekly-status-report` thẳng vào ô chat (cả App lẫn CLI đều tự biến mọi Skill thành lệnh `/` — trên CLI nếu mới tạo thêm skill trong lúc đang chạy, gõ `/skills reload`).

---

## 📝 Tóm tắt bài học

- **Agent Skills (`SKILL.md`)** tuân thủ chuẩn mở **`agentskills.io`**, đóng gói được cả hướng dẫn, mẫu ví dụ, và script chạy thật.
- Nhờ **Progressive Disclosure**, Agent chỉ đọc chi tiết Skill khi thật sự cần — không gây phình Context Window.
- Mọi Skill đều có thể gọi trực tiếp bằng **`/<skill-name>`** hoặc để Agent tự nhận diện theo ngữ cảnh.

---

## ⏭️ Bài tiếp theo

**[Bài 2.9: Demo Agent Skills & Marketplace Plugins](lesson-09-demo-marketplace-and-skills.md)** — Khám phá **Antigravity Marketplace**, cài các gói kỹ năng chính hãng (Modern Web Guidance, Chrome DevTools, Google Workspace...) và tự tay tạo 1 Skill đầu tiên!

---

*📚 Section 2 · Core Concepts · Google Antigravity: Xây dựng AI Agent, AI App & Vibe Coding*
