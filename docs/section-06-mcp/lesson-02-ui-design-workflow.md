# 📘 Bài 6.2: Workflow Thiết Kế UI & App: `/generative_ui` + `DESIGN.md` + Built-in Browser

> **Section:** Section 6 · Model Context Protocol (MCP), Hooks, Plugins & Security  
> **Thời lượng:** ~30 phút  
> **Yêu cầu:** Đã hoàn thành Bài 6.1

---

## 🎯 Mục tiêu bài học

Sau bài này, bạn sẽ:

- ✅ Làm chủ quy trình **Design-First ngay bên trong Antigravity App** mà không cần phụ thuộc công cụ thiết kế rời rạc
- ✅ Biết cách dùng **`/generative_ui`** tạo prototype UI tương tác (clickable) ngay trong Side Panel trước khi code hàng loạt
- ✅ Biết cách tạo file **`DESIGN.md`** (Design System bằng ngôn ngữ tự nhiên) + cài plugin **`Modern Web Guidance`** để code UI nhất quán 100%
- ✅ Biết cách kết nối **Figma MCP** hoặc **Canva MCP** từ Marketplace khi làm việc với đội ngũ Designer chuyên nghiệp

---

## 1. Tại sao cần "Design-First" trước khi để Agent code cả app?

Sai lầm hay gặp nhất khi Vibe Coding là bảo Agent: *"Tạo cho tôi app Dashboard quản lý chi tiêu gồm 5 trang."* Kết quả thường là:
- Mỗi trang một kiểu màu sắc, font chữ, kích thước nút khác nhau.
- Sửa đi sửa lại bố cục tốn hàng chục lượt chat và rất nhiều quota.

**Giải pháp chuẩn 2026 trong Antigravity:** Chốt **Bản phác thảo tương tác (`/generative_ui`) + Sổ tay Thiết kế (`DESIGN.md`)** trước, rồi mới sinh code React/HTML và nghiệm thu trên **Built-in Browser**!

```mermaid
flowchart LR
    A["1️⃣ Ý tưởng / PRD"] --> B["2️⃣ /generative_ui\nDựng Prototype tương tác\nngay trong Side Panel"]
    B --> C["3️⃣ Chốt DESIGN.md\n(Màu sắc · Typography · Glass/Layout)"]
    C --> D["4️⃣ Code với Skill\nModern Web Guidance"]
    D --> E["5️⃣ Kiểm tra trực quan\nBuilt-in Browser (/browser)"]

    style B fill:#8b5cf6,stroke:#7c3aed,color:#fff
    style C fill:#f59e0b,stroke:#d97706,color:#000
    style D fill:#10b981,stroke:#059669,color:#fff
    style E fill:#3b82f6,stroke:#2563eb,color:#fff
```

---

## 2. Bước 1: Dựng Prototype Bấm Thử được với `/generative_ui`

Lệnh **`/generative_ui`** (có sẵn trên Antigravity App) cho phép Agent tạo một file HTML tương tác chạy ngay trong Side Panel mà không đụng vào thư mục source code chính.

### Câu lệnh mẫu thực hành:
```text
/generative_ui Tạo một bản prototype có thể bấm chuyển tab được (clickable prototype) cho màn hình chính của ứng dụng quản lý tài chính cá nhân dạng standalone artifact:
- Bố cục: Sidebar bên trái, 3 thẻ KPI ở trên, biểu đồ thu chi ở giữa và bảng giao dịch gần đây.
- Phong cách: Sáng sủa tối giản, bo góc mềm, màu nhấn xanh ngọc #0D9488.
- Có nút chuyển đổi thử giữa Light Mode và Dark Mode.
```

**Lợi ích cho cả Non-Dev & Dev:**
- Bạn **bấm thử trực tiếp** trên màn hình ngay cạnh ô chat!
- Thấy nút nào chật, màu nào chói → nhắn chỉnh ngay trên bản prototype trong 15 giây trước khi tốn công xây cả codebase React/Next.js.
- Có thể bấm **Export Artifact** lưu ra file HTML gửi sếp hoặc khách hàng duyệt trước!

---

## 3. Bước 2: Đóng băng phong cách thành `DESIGN.md`

Khi đã ưng ý với Prototype từ `/generative_ui` (hoặc một giao diện mẫu bạn thích), hãy yêu cầu Agent chắt lọc nó thành file **`DESIGN.md`** đặt ở thư mục dự án:

```text
Từ prototype vừa thống nhất, hãy tạo file docs/DESIGN.md làm Design System chuẩn cho toàn dự án:
1. Bảng màu chính xác (Primary, Surface, Text, Border, Semantic cho cả Light/Dark mode).
2. Font chữ, thang kích thước (Typography scale), khoảng cách (Spacing) và bo góc.
3. Quy chuẩn trạng thái tương tác của Button, Card, Input, Modal (hover, focus ring, disabled).
4. Quy tắc Responsive (Desktop vs Mobile 390px).
```

Sau đó, tạo 1 dòng trong `AGENTS.md` (hoặc rule `glob: "*.tsx, *.css, *.html"`):
> *"Mọi giao diện UI phải tuân thủ nghiêm ngặt `@docs/DESIGN.md` và kiểm tra theo tiêu chuẩn Accessibility / Modern Web Guidance."*

---

## 4. Bước 3 (Tuỳ chọn nếu làm team Design): Kết nối Figma / Canva MCP từ Marketplace

Nếu bạn (hoặc Designer trong team) đã thiết kế sẵn file trên **Figma** hay **Canva**, không cần xuất ảnh rồi mô tả lại bằng lời! Antigravity Marketplace có sẵn **2 Partner Plugins chính thức**:
- **Figma (`figma@antigravity-plugins-partners`):** Kết nối thẳng Figma MCP Server + Code Connect để đọc đúng component, spacing, tokens từ file Figma sang code React/Tailwind.
- **Canva (`canva@antigravity-plugins-partners`):** Tạo, chỉnh sửa, kiểm tra brand kit và lấy thiết kế trực tiếp từ Canva.

Vào **Customizations > Marketplace**, gõ `Figma` hoặc `Canva` → bấm **Add** → đăng nhập OAuth là dùng được ngay!

---

## 5. Bước 4: Nghiệm thu Live bằng Built-in Browser

Sau khi Agent viết xong code thật, luôn kết thúc bằng kiểm tra trực quan qua **Built-in Browser** (`/browser`):
- Kiểm tra trên cả desktop (1440px) và mobile (390px).
- Dùng tính năng **Comment (`C`)** hoặc **Quote (`Cmd/Ctrl + L`)** ngay trên Built-in Browser để chỉ vào đúng phần chữ bị lệch và bảo Agent sửa.

---

## 📝 Tóm tắt bài học

- Quy trình Design-First mới và gọn nhẹ nhất trong Antigravity: **`/generative_ui`** (thử nghiệm bấm thật) → **`DESIGN.md`** (khoá chuẩn thiết kế) → **Code + `modern-web-guidance-plugin`** → **Built-in Browser QA**.
- Nếu có file thiết kế chuyên nghiệp từ Designer, cài thêm **Figma** hoặc **Canva** plugin ngay trong Marketplace.

---

## ⏭️ Bài tiếp theo

**[Bài 6.3: Marketplace Plugins, MCP Apps (`ui://`) & Google Developer Knowledge MCP](lesson-03-marketplace-plugins-and-mcp-apps.md)** — Khám phá kho Plugin 5 lớp, công nghệ MCP Apps nhúng giao diện vào tool, và bí quyết chống AI bịa API bằng Google Developer Knowledge MCP.

---

*📚 Section 6 · Model Context Protocol (MCP) · Google Antigravity: Xây dựng AI Agent, AI App & Vibe Coding*
