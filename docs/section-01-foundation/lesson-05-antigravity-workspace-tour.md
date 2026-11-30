# 📘 Bài 1.5: Làm quen Giao diện Antigravity App & CLI

> **Section:** Section 1 · Foundation: AI Agent & Antigravity Basics  
> **Thời lượng:** ~25 phút  
> **Yêu cầu:** Đã cài đặt Antigravity App & CLI ở Bài 1.4

---

## 🎯 Mục tiêu bài học

Sau bài này, bạn sẽ:

- ✅ Nắm vững bản đồ giao diện của **Antigravity App** (Sidebar, Chat Stream, Side Panel, Overview Panel)
- ✅ Biết cách dùng **Built-in Browser**, **PDF Viewer**, **Artifacts** và **Review Pane**
- ✅ Biết 5 phím tắt quan trọng nhất giúp thao tác nhanh gấp 3 lần
- ✅ Làm quen giao diện **Antigravity CLI (`agy`)** và biết lệnh `/help`, `/usage`, `/diff`, `/context`

---

## 1. Bản đồ Giao diện Antigravity App

Khác với các IDE truyền thống chỉ toàn chữ và code, **Antigravity App** được thiết kế như một **"Trung tâm chỉ huy" (Command Center)** gồm 3 cột chính trực quan:

```text
┌──────────────────────┬──────────────────────────────────┬──────────────────────────────┐
│  📂 LEFT SIDEBAR     │  💬 CONVERSATION STREAM          │  🧩 SIDE PANEL (Tabs)        │
│                      │                                  │  • 🌐 Built-in Browser       │
│  + New Conversation  │  • Lịch sử trao đổi với Agent    │  • 📄 PDF / Jupyter Viewer   │
│  🔍 Search (Cmd+K)   │  • Step cards (đọc/sửa/lệnh)     │  • 📝 Files & Code Editor    │
│  ⏰ Automations      │  • Interactive Artifacts cards   │  • 🔀 VCS Review Diffs       │
│  🧩 Customizations   │  • Inline Generative UI widgets  │  • 🐝 Swarm Board / Subagent │
│    (Marketplace)     │                                  │  • 💻 Integrated Terminal    │
│                      │  ┌────────────────────────────┐  │                              │
│  📁 Projects         │  │ Hỏi gì đó, @ nhắc, / lệnh  │  │  ┌────────────────────────┐  │
│   ├─ vibespace       │  │ [Model ▾] [Preset ▾] [🎤]  │  │  │ 👁️ OVERVIEW PANEL      │  │
│   └─ my-research     │  └────────────────────────────┘  │  │ Changes · Artifacts    │  │
│  ⚙️ Settings         │                                  │  │ Subagents · Links      │  │
└──────────────────────┴──────────────────────────────────┴──────────────────────────────┘
```

### 1.1 Thanh bên trái (Left Sidebar)
- **New Conversation (`Cmd/Ctrl + N`):** Mở một phiên làm việc mới tinh (bộ nhớ sạch sẽ).
- **Automations:** Quản lý các tác vụ tự động chạy theo lịch (học kỹ ở Section 5).
- **Customizations:** Nơi mở **Marketplace** để cài đặt Plugins, xem Skills, Rules và MCP Servers đang bật.
- **Projects:** Danh sách các thư mục dự án trên máy (Local), dự án qua SSH, hoặc **Remote Projects** trên cloud.

### 1.2 Luồng hội thoại (Conversation Stream) & Thanh nhập liệu (Composer)
- **Ký tự `@` (Mentions):** Gõ `@` để chỉ đích danh file, thư mục, rule hoặc cuộc hội thoại cũ mà không cần copy-paste nội dung vào.
- **Ký tự `/` (Slash Commands):** Gõ `/` để gọi nhanh các lệnh mạnh như `/plan`, `/grill-me`, `/goal`, `/compact`, `/btw`, `/browser`, `/generative_ui`, `/swarm`...
- **Model Selector & Thinking Effort:** Chọn model (ví dụ `Gemini 4 Hydrogen`, `Gemini 4 Neon`, `Orchestrator`) và mức độ suy luận (`Low`, `Medium`, `High`, `Extra`).
- **Permissions Picker:** Chuyển nhanh giữa `Request Review`, `Default`, `Auto`, `Turbo`.
- **Microphone (`Ctrl + M`) / Voice Mode:** Đọc chính tả thành văn bản hoặc nói chuyện trực tiếp với Agent.

### 1.3 Side Panel & Overview Panel (Cột bên phải)
- **Overview Panel** (góc trên bên phải mỗi cuộc trò chuyện): Tóm tắt toàn bộ **Changes (file đã sửa)**, **Artifacts (kế hoạch, báo cáo)**, **Subagents**, và **Links** mà Agent đã tạo — bấm 1 click để mở sang Side Panel.
- **Built-in Browser (`Cmd/Ctrl + T` → Browser):** Trình duyệt tích hợp ngay trong App! Bạn có thể bôi đen chữ trên web, bấm **`C` (Comment)** hoặc **`Cmd/Ctrl + L` (Quote)** để gửi trực tiếp đoạn đó cho Agent.
- **PDF & Jupyter Viewer:** Mở file `.pdf` hoặc `.ipynb` ngay cạnh khung chat để bôi đen đoạn cần hỏi.
- **VCS Review Pane:** Xem từng dòng code thay đổi (*Uncommitted*, *Branch*, *Agent Edits*), nhận xét từng dòng hoặc bấm Commit/Push không cần nhớ lệnh Git.

---

## 2. 7 Phím tắt "vàng" trong Antigravity App

| Hành động | macOS | Windows / Linux | Khi nào dùng? |
|---|---|---|---|
| **Tìm kiếm mọi thứ** | `Cmd + K` | `Ctrl + K` | Tìm lại cuộc hội thoại cũ theo nội dung hoặc mở lệnh |
| **Tìm nhanh file** | `Cmd + P` | `Ctrl + P` | Mở nhanh 1 file bất kỳ trong dự án |
| **Nhảy vào ô chat / Quote** | `Cmd + L` | `Ctrl + L` | Đang đọc code/PDF/Web muốn trích dẫn gửi cho Agent |
| **Phiên mới** | `Cmd + N` | `Ctrl + N` | Chuyển sang task hoàn toàn khác cho sạch context |
| **Bật/tắt Terminal** | `Cmd + J` | `Ctrl + J` | Chạy lệnh kiểm tra hoặc xem log server |
| **Mở tab mới ở Side Panel** | `Cmd + T` | `Ctrl + T` | Mở tab Built-in Browser hoặc file mới |
| **Mở Settings** | `Cmd + ,` | `Ctrl + ,` | Chỉnh Layout, Permissions, Models, Browser |

---

## 3. Làm quen nhanh Antigravity CLI (`agy`)

Nếu bạn mở Terminal và gõ `agy`, bạn sẽ thấy giao diện TUI tối giản và siêu nhanh:
- Gõ `/help` để xem danh sách lệnh.
- Gõ `/usage` để kiểm tra % quota model còn lại.
- Gõ `/context` để xem biểu đồ phân bổ token (Rules, MCP, Skills, Messages).
- Gõ `/diff` để duyệt các thay đổi theo từng lượt trả lời của Agent.
- Nhấn `Shift + Tab` để chuyển đổi nhanh giữa các execution modes (`auto`, `plan`, `default`, `accept-edits`).
- Nhấn `Ctrl + R` để mở màn hình duyệt **Artifacts** (`implementation_plan.md`, v.v.).

---

## 📝 Tóm tắt bài học

- **Antigravity App** chia làm 3 vùng trực quan: **Sidebar** (Projects, Automations, Marketplace), **Conversation Stream** (`@`, `/`, Model, Permissions), và **Side Panel + Overview** (Built-in Browser, PDF, Diff Review, Terminals).
- Non-Developer có thể dùng **Built-in Browser**, **PDF Viewer**, **Quote (`Cmd/Ctrl + L`)** và **Voice (`Ctrl + M`)** để làm việc hoàn toàn tự nhiên không cần chạm vào code phức tạp.
- Developer có thêm **VCS Review**, **Terminal**, **Worktrees**, và **CLI `agy`** để kiểm soát sâu từng thay đổi.

---

## ⏭️ Section tiếp theo

**[Section 2 · Core Concepts: Models, Permissions, Rules, Skills & Dynamic Workflows →](../section-02-core-concepts/README.md)** — Làm chủ toàn bộ công cụ cốt lõi của Antigravity để điều khiển AI Agent chính xác như ý muốn.

---

*📚 Section 1 · Google Antigravity: Xây dựng AI Agent, AI App & Vibe Coding*
