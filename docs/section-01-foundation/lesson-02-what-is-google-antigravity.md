# 📘 Bài 1.2: Google Antigravity là gì? Hệ sinh thái 4 Surfaces

> **Section:** Section 1 · Foundation: AI Agent & Antigravity Basics  
> **Thời lượng:** ~25 phút  
> **Yêu cầu:** Đã học Bài 1.1

---

## 🎯 Mục tiêu bài học

Sau bài này, bạn sẽ:

- ✅ Hiểu **Google Antigravity** không chỉ là một phần mềm viết code (IDE) mà là một **nền tảng AI Agent thống nhất**
- ✅ Nắm rõ **4 Bề mặt (Surfaces)** chính thức của Antigravity và biết bạn nên bắt đầu từ đâu
- ✅ Hiểu sự khác biệt giữa **Software Engineering Layout** và **Knowledge Work Layout** trong Antigravity App
- ✅ Biết cách **Remote Agents** và **Remote Control** giúp bạn giao việc từ xa ngay cả trên điện thoại

---

## 1. Google Antigravity là gì?

Trước đây, nhiều người nghĩ Antigravity chỉ là một trình soạn thảo code có gắn AI (như VS Code gắn thêm chat). Đến cuối năm 2026, Google Antigravity đã phát triển thành một **nền tảng điều phối AI Agent đa bề mặt (Multi-Surface Agentic Platform)**.

Tất cả các bề mặt của Antigravity đều dùng chung một **"bộ máy lõi" (Agent Harness)** được đồng huấn luyện (co-trained) cùng các mô hình **Gemini 4** và tích hợp các mô hình đối tác như **Claude 5.5**:
- Chung hệ thống **Rules & Skills** (`AGENTS.md`, `.agents/skills/`)
- Chung hệ thống **MCP & Plugins Marketplace**
- Chung cơ chế **Permissions & Terminal Sandbox** an toàn

---

## 2. Khám phá 4 Bề mặt (Surfaces) của Google Antigravity

```mermaid
graph TD
    CORE["⚡ Shared Antigravity Agent Harness\n(Gemini 4 / Claude 5.5 · Rules · Skills · MCP · Sandbox)"]

    CORE --> S1["🖥️ 1. Antigravity App\nDesktop Command Center\n(Dành cho cả Non-Dev & Dev)"]
    CORE --> S2["⌨️ 2. Antigravity CLI (agy)\nTerminal Client & CI/CD\n(Dành cho Dev / DevOps)"]
    CORE --> S3["🧩 3. IDE Extensions (6+ IDEs)\nVS Code, JetBrains, Xcode, Zed...\n(Làm việc trong editor quen thuộc)"]
    CORE --> S4["🐍 4. Antigravity Python SDK\n(google-antigravity)\n(Tự lập trình AI Agent riêng)"]

    style CORE fill:#4f46e5,stroke:#4338ca,color:#fff
    style S1 fill:#10b981,stroke:#059669,color:#fff
    style S2 fill:#3b82f6,stroke:#2563eb,color:#fff
    style S3 fill:#f59e0b,stroke:#d97706,color:#000
    style S4 fill:#ec4899,stroke:#db2777,color:#fff
```

### 2.1 Antigravity App (Ứng dụng Desktop trung tâm — Khuyên dùng cho 90% học viên)
Đây là nơi bạn sẽ dành phần lớn thời gian trong khoá học này. Antigravity App tích hợp sẵn:
- **Built-in Browser:** Trình duyệt chạy ngay bên cạnh khung chat, Agent tự mở trang web nó vừa tạo để kiểm thử mà không cần cài thêm tiện ích phức tạp.
- **Side Panel & Overview Panel:** Xem trực quan tài liệu PDF, Jupyter Notebook, bản đồ kiến trúc, file code và lịch sử thay đổi (Review Diff).
- **2 Chế độ giao diện (Interface Layouts)** cực kỳ thông minh:
  - **Knowledge Work Layout** *(dành cho Non-Developer, PM, Marketer, Researcher, Designer)*: Giao diện tối giản, tập trung vào hội thoại, tài liệu, Artifacts, xuất kết quả ra thư mục và chạy thẳng trong thư mục mà không hỏi thuật ngữ Git Worktree rắc rối.
  - **Software Engineering Layout** *(dành cho Developer & Vibe Coder xây app)*: Đầy đủ công cụ Git Worktrees, Review Diff từng dòng, Terminal tích hợp và thẻ quản lý Subagents.
- **Automations & Voice Mode:** Hẹn lịch tác vụ chạy ngầm định kỳ hoặc nói chuyện trực tiếp với Agent bằng giọng nói (*Gemini Live*).

### 2.2 Antigravity CLI (`agy`) — Dành cho người yêu Terminal & Tự động hoá
- Giao diện dòng lệnh siêu nhẹ, chạy mượt cả trên máy cá nhân, qua SSH hay trong pipeline CI/CD (`agy -p "..."` ở chế độ headless).
- Tích hợp sẵn lệnh kiểm tra token (`/context`), xem diff (`/diff`), và chạy làm **ACP server (`agy acp`)** để nhúng vào bất kỳ editor nào hỗ trợ Agent Client Protocol.

### 2.3 IDE Extensions (6+ Trình soạn thảo phổ biến)
Nếu bạn là lập trình viên đã quen với **VS Code, Visual Studio 2026, JetBrains (IntelliJ, PyCharm, WebStorm...), Android Studio, Zed, Xcode, hay Eclipse**, bạn chỉ cần cài extension chính thức của Google Antigravity. Toàn bộ Skills, Rules và MCP của bạn sẽ tự động đồng bộ.

### 2.4 Antigravity Python SDK (`pip install google-antigravity`)
Dành cho kỹ sư muốn nhúng thẳng Agent Harness vào phần mềm hoặc hệ thống backend của công ty, hỗ trợ custom Python tools, MCP, và policy hooks (`allow` / `deny`) bằng code Python.

---

## 3. Làm việc mọi nơi: Remote Agents, Remote Control & SSH

Ngoài 4 bề mặt trên máy cá nhân, Antigravity còn giúp bạn không bị "trói" vào bàn làm việc:

| Tính năng | Chạy ở đâu? | Khi nào nên dùng? |
|---|---|---|
| **Remote Agents** *(Pro / Ultra)* | Trên máy chủ đám mây an toàn của Google (`antigravity.google.com`) | Giao task gắn với GitHub hoặc Google Drive rồi gập laptop đi ngủ; mở điện thoại xem kết quả. |
| **Remote Control** | Chạy ngay trên máy tính ở nhà/công ty của bạn | Bạn đang chạy tác vụ nặng cần môi trường local, ra ngoài vẫn điều khiển và duyệt lệnh từ điện thoại/web. |
| **Connect over SSH** | Kết nối thẳng tới máy chủ Linux từ xa | Làm việc trực tiếp trên server GPU hoặc devbox công ty như đang ngồi tại máy. |

---

## 4. Bạn nên chọn bề mặt nào?

| Bạn là ai? | Lựa chọn tốt nhất để bắt đầu |
|---|---|
| **Non-Developer** (PM, Designer, Chủ shop, Sinh viên, Marketer) | **Antigravity App** (chọn layout *Knowledge Work* hoặc *Software Engineering* khi làm web). Không cần đụng CLI hay IDE phức tạp! |
| **Vibe Coder / Indie Hacker** | **Antigravity App** kết hợp **Built-in Browser** để thiết kế, sửa và nghiệm thu sản phẩm siêu nhanh. |
| **Developer chuyên nghiệp** | **Antigravity App** + **Antigravity CLI (`agy`)** + Extension trong **VS Code / JetBrains** quen thuộc. |

---

## 📝 Tóm tắt bài học

- **Google Antigravity** là một nền tảng AI Agent thống nhất gồm **4 Surfaces**: **App**, **CLI (`agy`)**, **IDE Extensions**, và **Python SDK**.
- **Antigravity App** phục vụ tốt cho cả **Non-Dev** (*Knowledge Work*) lẫn **Dev** (*Software Engineering*), có sẵn Built-in Browser, PDF Viewer, Artifacts, và Marketplace.
- Bạn có thể mở rộng khả năng làm việc từ xa bằng **Remote Agents** (chạy cloud) và **Remote Control** (điều khiển máy cá nhân từ xa).

---

## ⏭️ Bài tiếp theo

**[Bài 1.3: Pricing Antigravity & Quản lý AI Credits](lesson-03-pricing-and-plans.md)** — Hiểu rõ các gói Free, Plus, Pro, Ultra và Enterprise, cách tính hạn mức 5 giờ vs tuần, và mẹo không bao giờ bị "đứng máy" giữa chừng.

---

*📚 Section 1 · Google Antigravity: Xây dựng AI Agent, AI App & Vibe Coding*
