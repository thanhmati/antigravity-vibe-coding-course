# 📘 Bài 2.4: Rules trong AI Agent (`AGENTS.md` & `.agents/rules/`)

> **Section:** Section 2 · Core Concepts  
> **Thời lượng:** ~25 phút  
> **Yêu cầu:** Đã hoàn thành Bài 2.3

---

## 🎯 Mục tiêu bài học

Sau bài này, bạn sẽ:

- ✅ Hiểu **Rules** là gì và khác gì so với **Skills** và **Turn Prompt**
- ✅ Phân biệt chính xác **`AGENTS.md` / `GEMINI.md`** (luôn bật, không dùng frontmatter) với **`.agents/rules/*.md`** (bắt buộc YAML frontmatter)
- ✅ Làm chủ **4 chế độ kích hoạt (Activation Modes)**: `always_on`, `model_decision`, `glob`, và `manual`
- ✅ Biết các quy tắc kỹ thuật quan trọng của Antigravity: **Flat directory scanning (1 cấp)**, **`.agents/rules.json`**, **`@[label](path)` vs `@filename`**, và **giới hạn 24 KB / 20,000 tokens**

---

## 1. Rules là gì? (Và khác gì Skills?)

- **Rule (Quy tắc):** Là các **ràng buộc, tiêu chuẩn, điều cấm kỵ** mang tính liên tục (ví dụ: *"Luôn trả lời bằng tiếng Việt"*, *"Không bao giờ dùng `any` trong TypeScript"*, *"Mọi thay đổi database phải có rollback"*).
- **Skill (Kỹ năng):** Là **quy trình từng bước** chỉ nạp khi cần thực hiện tác vụ cụ thể (ví dụ: *"Quy trình deploy lên Vercel"*, *"Cách viết báo cáo tuần theo mẫu công ty"*).

> 💡 **Cho Non-Developer:** Hãy coi `AGENTS.md` giống như **"Sổ tay nhân viên"** đặt trên bàn làm việc — nhân viên AI nào bước vào dự án cũng đọc ngay trang đầu tiên để biết gu trình bày, giọng văn, bảng màu và những điều tối kỵ của bạn.

---

## 2. Lưu Rules ở đâu? (Workspace vs Global)

Antigravity tự động tìm Rules ở 2 cấp và **cộng dồn (cumulative)** tất cả lại:

| Phạm vi | File luôn bật (Không frontmatter) | Modular Rules (Có YAML frontmatter) |
|---|---|---|
| **Workspace (Theo dự án)** | `<dir>/AGENTS.md`, `<dir>/GEMINI.md`, hoặc trong `.agents/` *(cả thư mục cha tới repo root)* | `<dir>/.agents/rules/*.md` *(cũng hỗ trợ bản cũ `.agent/rules/*.md`)* |
| **Global (Mọi dự án trên máy)** | `~/.gemini/AGENTS.md`, `~/.gemini/GEMINI.md`, `~/.gemini/config/AGENTS.md` | `~/.gemini/config/rules/*.md` |

> [!CAUTION]
> **Bẫy kỹ thuật rất hay gặp (Flat Directory Scanning):**  
> Antigravity chỉ tự quét **1 cấp thư mục con trực tiếp** bên trong `.agents/rules/` (ví dụ `.agents/rules/typescript.md`). Nếu bạn tạo thư mục lồng bên trong như `.agents/rules/frontend/react.md`, Antigravity sẽ **bỏ qua** trừ khi bạn khai báo thêm file `.agents/rules.json`!

---

## 3. Cấu trúc bắt buộc: `AGENTS.md` vs `.agents/rules/*.md`

1. **`AGENTS.md` và `GEMINI.md` KHÔNG dùng YAML frontmatter:** Toàn bộ nội dung Markdown luôn tự động bật (`always_on`).
2. **Mọi file `.md` trong `.agents/rules/` BẮT BUỘC phải có YAML frontmatter** khai báo `trigger` hợp lệ ở đầu file! Nếu thiếu `---` hoặc viết sai tên (ví dụ viết `alwaysOn` thay vì `always_on`), Antigravity sẽ **âm thầm bỏ qua file rule đó**.

### 4 Chế độ kích hoạt (`trigger`) trong `.agents/rules/*.md`:

| `trigger` | Cách hoạt động | Khi nào nên dùng? |
|---|---|---|
| **`always_on`** | Nạp toàn bộ nội dung vào System Prompt ở **mọi lượt chat** | Quy tắc cốt lõi không bao giờ đổi (ưu tiên đặt thẳng trong `AGENTS.md`) |
| **`model_decision`** | **Progressive Disclosure:** Chỉ nạp tên file + `description` trước; Agent tự đọc toàn bộ khi task khớp mô tả | Hướng dẫn chuyên sâu theo lĩnh vực (VD: quy tắc viết SQL migration, quy tắc viết email marketing) |
| **`glob`** | Tự kích hoạt khi Agent chạm vào file khớp mẫu `globs` | Quy tắc riêng theo loại file (VD: `"*.tsx, *.css"` hoặc `"docs/**/*.md"`) |
| **`manual`** | Chỉ nạp khi bạn chủ động `@`-mention tên rule trong chat *(App)* | Checklist kiểm tra trước khi phát hành / audit cuối tuần |

#### Ví dụ chuẩn của `.agents/rules/react-ui.md` (dùng `glob`):
```markdown
---
trigger: glob
globs: "*.tsx, *.css"
description: "Quy chuẩn viết component React và Tailwind CSS cho giao diện web."
---

# React & UI Conventions
- Chỉ dùng functional components và React Hooks.
- Dùng Tailwind CSS utility classes; không dùng inline style.
- Mọi nút bấm phải có `aria-label` hoặc text rõ ràng cho accessibility.
```

#### Ví dụ chuẩn cho Non-Dev: `.agents/rules/writing-tone.md` (dùng `model_decision`):
```markdown
---
trigger: model_decision
description: "Áp dụng khi soạn thảo bài viết blog, email khách hàng, hoặc tài liệu hướng dẫn sản phẩm."
---

# Quy chuẩn Giọng văn Thương hiệu
- Luôn xưng hô thân thiện ("bạn" / "chúng tôi"), tránh từ ngữ hàn lâm khó hiểu.
- Mỗi đoạn văn tối đa 3-4 câu, ưu tiên gạch đầu dòng và ví dụ cụ thể.
```

---

## 4. Tính năng nâng cao & Giới hạn Token của Rules

### 4.1 Nhúng file & Tham chiếu đường dẫn bên trong Rules
- **`@[Nhãn hiển thị](../docs/api-standards.md)`:** Tự động **dán trực tiếp nội dung** file đó vào rule (có tự bóc bỏ frontmatter nếu file đích có frontmatter).
- **`@src/db/schema.ts`:** **Không dán nội dung** (tránh tốn token), mà tự chuẩn hoá thành đường dẫn tuyệt đối để Agent biết chính xác file cần mở khi cần.

### 4.2 Chia sẻ Rules giữa nhiều dự án (`.agents/rules.json`)
Nếu công ty hoặc bạn có thư mục rules dùng chung, hoặc muốn load file nằm trong subfolder, tạo `.agents/rules.json`:
```json
{
  "inherits": [{ "path": "../shared-config/.agents/rules.json" }],
  "entries": [
    { "path": ".agents/rules", "include_only": ["frontend/react.md"] }
  ]
}
```

### 4.3 Giới hạn bảo vệ Context Window
1. **24 KB (24,000 bytes) / file:** Một file rule vượt quá 24 KB (sau khi gộp `@[label](path)`) sẽ bị cắt bớt.
2. **Ngân sách 20,000 tokens cho toàn bộ Rules:** Tất cả global rules và `always_on` rules dùng chung quỹ 20,000 tokens. Nếu vượt quá, Antigravity tự động **"giáng cấp"** các file rule nặng nhất thành dòng gợi ý nhẹ (`- <path>: <description>`) để Agent tự đọc khi cần.

---

## 📝 Tóm tắt bài học

- **`AGENTS.md` / `GEMINI.md`** = Luật chơi luôn bật, không cần frontmatter, giữ ngắn gọn.
- **`.agents/rules/*.md`** = Luật mô-đun theo ngữ cảnh, bắt buộc có YAML frontmatter (`always_on`, `model_decision`, `glob`, `manual`) và đặt phẳng 1 cấp (hoặc khai báo `.agents/rules.json`).
- Dùng `model_decision` và `glob` để giữ ngân sách Rules dưới **20,000 tokens** — vừa thông minh vừa tiết kiệm!

---

## ⏭️ Bài tiếp theo

**[Bài 2.5: Demo Rules: Trước vs Sau & Lệnh `/learn`](lesson-05-demo-rules-before-after.md)** — Thử nghiệm trực tiếp sự thay đổi 180 độ của Agent khi có Rules, và dùng `/learn` để Agent tự rút kinh nghiệm thành Rule vĩnh viễn.

---

*📚 Section 2 · Core Concepts · Google Antigravity: Xây dựng AI Agent, AI App & Vibe Coding*
