# 📘 Bài 6.3: Marketplace Plugins, MCP Apps (`ui://`) & Google Developer Knowledge MCP

> **Section:** Section 6 · Model Context Protocol (MCP), Hooks, Plugins & Security  
> **Thời lượng:** ~30 phút  
> **Yêu cầu:** Đã hoàn thành Bài 6.2

---

## 🎯 Mục tiêu bài học

Sau bài này, bạn sẽ:

- ✅ Hiểu kiến trúc **Plugin (`plugin.json`)** — đơn vị đóng gói 5 thành phần chuẩn của Antigravity Marketplace
- ✅ Nắm cách cài đặt, kiểm tra (`agy plugin validate`) và chia sẻ Plugin qua App & CLI
- ✅ Hiểu công nghệ mới **MCP Apps (`ui://`, chuẩn SEP-1865)** cho phép MCP server hiển thị giao diện tương tác ngay trong chat, side panel, hoặc custom file viewer
- ✅ Biết cách gắn **Google Developer Knowledge MCP** (và **Context7**) để chấm dứt tình trạng AI bịa đặt API cũ

---

## 1. Plugins Marketplace: Gói "All-in-One" mạnh hơn Skill rời

Trước đây, bạn phải cài riêng lẻ từng thứ: copy file rule vào chỗ này, cài skill vào chỗ kia, sửa tay `mcp_config.json` ở chỗ nọ. Hiện tại, **Antigravity Plugin** đóng gói tất cả thành **1 gói thống nhất** quản lý qua `plugin.json`:

| Thành phần trong 1 Plugin | Vai trò |
|---|---|
| **1. Skills (`skills/`)** | Quy trình chuyên môn gọi được qua `/<skill-name>` |
| **2. MCP Servers (`mcp_config.json`)** | Công cụ kết nối dữ liệu/API ngoài (OAuth hoặc API key) |
| **3. Custom Agents (`agents/`)** | Subagent chuyên trách (VD: security review, migration agent) |
| **4. Rules (`rules/`)** | Quy tắc chuẩn hãng tự áp dụng khi plugin đang bật |
| **5. Lifecycle Hooks (`hooks.json`)** | Tự động kiểm tra trước/sau khi Agent gọi tool |

### Lệnh quản lý Plugin trên CLI (`agy plugin`):
```bash
# Xem tất cả plugin đã cài (đồng bộ tự động với Antigravity App!)
agy plugin list

# Cài plugin chính thức của Google hoặc đối tác
agy plugin install google-developer-knowledge
agy plugin install supabase@antigravity-plugins-partners

# Cài từ GitHub hoặc thư mục nội bộ của team
agy plugin install https://github.com/<owner>/<repo>
agy plugin install ./my-team-plugin

# Kiểm tra cấu trúc hợp lệ trước khi phát hành cho team
agy plugin validate --strict ./my-team-plugin
```

---

## 2. Chống AI "Bịa API Cũ": Google Developer Knowledge MCP & Context7

Một trong những lỗi gây ức chế nhất khi code với AI là model sử dụng kiến thức cũ từ lúc huấn luyện (VD: dùng cú pháp React/Next.js/Firebase/Android đời cũ đã đổi).

### Giải pháp chuẩn 2026: Grounding qua MCP Tài Liệu Sống!
Trên Marketplace chính thức của Google có plugin **Google Developer Knowledge (`google-developer-knowledge`)**:
- Kết nối trực tiếp qua Google Credentials (không cần API key riêng cho tài khoản đã cấu hình ADC).
- Cung cấp 3 tool cho Agent: `search_documents`, `get_documents`, và `answer_query`.
- Agent tra cứu **tài liệu chính thức mới nhất của Google Cloud, Gemini API, Firebase, Android, Flutter, và chính Google Antigravity Docs** trước khi viết code!

*(Ngoài ra, với các thư viện mã nguồn mở khác như Tailwind v4, React 19, Vite, Supabase, bạn có thể cài thêm partner plugin **`Context7`** từ Marketplace để Agent tự kéo đúng tài liệu theo phiên bản package bạn đang dùng).*

### Câu lệnh mẫu kiểm chứng:
```text
Hãy tra cứu tài liệu Antigravity Hooks mới nhất qua Google Developer Knowledge MCP, sau đó viết giúp tôi một cấu hình PreToolUse hook trong .agents/hooks.json để chặn lệnh shell sửa file ngoài workspace.
```

---

## 3. MCP Apps (`ui://` — SEP-1865): Khi MCP có Giao diện Tương tác!

Từ **Antigravity App `v2.34.0+`**, MCP không còn chỉ trả về chữ khô khan! Công nghệ **MCP Apps** cho phép một tool MCP gắn kèm giao diện HTML tương tác (`ui://`) hiển thị tại **4 vị trí**:

| Vị trí hiển thị | Khai báo | Ứng dụng thực tế |
|---|---|---|
| **1. Inline trong Chat** | `_meta.ui.resourceUri` | Thẻ trạng thái deploy có nút bấm *Promote / Rollback* ngay trong luồng chat |
| **2. Side Panel (`aux_pane`)** | `com.google.antigravity/ui` | Bảng quản lý release, biểu đồ log mở song song bên cạnh hội thoại |
| **3. Toàn màn hình (`global`)** | `global` entrypoint | Dashboard quản trị mở trực tiếp từ mục Plugins ở Sidebar |
| **4. Custom File Viewer (`file`)** | `file` entrypoint + `extensions` | Trình xem/sửa file 3D `.stl`, sơ đồ kiến trúc `.acmetopo` ngay trong App |

*(Và điểm thông minh: trên giao diện terminal **Antigravity CLI**, cùng plugin đó tự động chạy ở chế độ văn bản thuần `content` mà không bị lỗi! Nếu muốn tự tạo 1 MCP App thử nghiệm, Antigravity App có sẵn lệnh `/mcp-app-development`).*

### Phân biệt `/generative_ui` vs MCP Apps:
- Dùng **`/generative_ui`** khi bạn muốn **tạo nhanh 1 biểu đồ/prototype dùng một lần** cho cuộc trò chuyện hiện tại (không cần viết MCP server).
- Dùng **MCP Apps** khi bạn muốn xây **giao diện tái sử dụng gắn với dữ liệu sống của MCP server** (cài qua Plugin cho cả team).

---

## 📝 Tóm tắt bài học

- **Plugin** đóng gói 5 lớp (`Skills + MCP + Agents + Rules + Hooks`) và đồng bộ liền mạch giữa **App** và **CLI (`agy plugin`)**.
- Gắn **Google Developer Knowledge MCP** và **Context7** giúp Agent đọc tài liệu sống thay vì đoán mò API cũ.
- **MCP Apps (`ui://`)** mở ra thế hệ công cụ AI có giao diện tương tác trực quan ngay trong Antigravity App (`v2.34.0+`).

---

## ⏭️ Bài tiếp theo

**[Bài 6.4: Lifecycle Hooks (`hooks.json`) & Bảo mật AI Agent](lesson-04-hooks-and-agent-security.md)** — Học cách gắn "cổng kiểm soát tất định" bằng Hooks và bảo vệ hệ thống trước rò rỉ dữ liệu & Prompt Injection.

---

*📚 Section 6 · Model Context Protocol (MCP) · Google Antigravity: Xây dựng AI Agent, AI App & Vibe Coding*
