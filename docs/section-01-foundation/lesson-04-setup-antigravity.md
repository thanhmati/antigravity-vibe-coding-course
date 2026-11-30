# 📘 Bài 1.4: Setup Antigravity từ A-Z (App, CLI & IDE)

> **Section:** Section 1 · Foundation: AI Agent & Antigravity Basics  
> **Thời lượng:** ~25 phút  
> **Yêu cầu:** Đã xem qua Section 0 (Node.js LTS v24/v26 & Git)

---

## 🎯 Mục tiêu bài học

Sau bài này, bạn sẽ:

- ✅ Cài đặt và kích hoạt **Google Antigravity App** chuẩn chỉnh cho máy macOS, Windows, Linux hoặc Googlebook
- ✅ Biết cách chọn **Role & Interface Layout** phù hợp (*Knowledge Work* cho Non-Dev vs *Software Engineering* cho Dev)
- ✅ Biết cách **import toàn bộ cấu hình cũ** từ Cursor, Claude Code, Codex hoặc Gemini CLI trong 1 click
- ✅ Cài đặt thêm **Antigravity CLI (`agy`)** và kiểm tra toàn bộ hệ thống sẵn sàng chạy

---

## 1. Cài đặt Antigravity App (Bắt buộc)

### Bước 1: Tải bộ cài chính thức
Truy cập **[https://antigravity.google/download](https://antigravity.google/download)** và chọn đúng hệ điều hành:
- **macOS (13 Ventura trở lên):** Chọn *Apple Silicon* (chip M1/M2/M3/M4...) hoặc *Intel* → Mở `.dmg` → Kéo **Antigravity** vào **Applications**. *(Nếu đang cập nhật bản cũ, chọn **Replace** thay vì Keep Both).*
- **Windows (10 64-bit / 11):** Tải file `.exe` (x64 hoặc ARM64) → Chạy trình cài đặt theo hướng dẫn.
- **Linux:** Tải `.tar.gz`, giải nén bằng `tar -xzf Antigravity.tar.gz` và chạy `./Antigravity`.

### Bước 2: Đăng nhập & Chọn Vai trò (Onboarding)
Khi mở App lần đầu với tài khoản Google cá nhân:
1. Bấm **Sign in with Google** và hoàn tất đăng nhập trên trình duyệt. *(Nếu dùng tài khoản doanh nghiệp Gemini Enterprise, chọn **Use Business Account**).*
2. Màn hình **"What best describes your work?"** hiện ra — đây là bước rất quan trọng giúp giao diện thân thiện với bạn:

| Lựa chọn của bạn | Layout mặc định được bật | Phù hợp với ai? |
|---|---|---|
| **Software Engineering** / **Data & Analytics** | **Software Engineering Layout** | Lập trình viên, Vibe Coder xây dựng web/app, có Git worktrees, Review diff, Terminal. |
| **Knowledge Work** / **Design** / **Science** / **Other** | **Knowledge Work Layout** | Non-Developer (PM, BA, Marketer, Researcher, Designer) tập trung vào tài liệu, phân tích, slide, prototype. |

> 💡 **Đừng lo chọn nhầm:** Bạn có thể đổi qua lại giữa 2 layout bất cứ lúc nào tại **Settings > General > Interface Layout**! Toàn bộ AI model, Skills, MCP và Plugins đều giống hệt nhau.

3. *(Tùy chọn cho người chuyển từ công cụ khác)*: Nếu chọn **Software Engineering**, bạn sẽ thấy nút **"Bring over my setup from other Agentic Developer Tools"** để tự động nhập MCP servers, skills và rules từ **Cursor, Claude Code, Codex, hoặc Gemini CLI**.
4. Trên màn hình Home, bạn sẽ thấy các **Starter Prompts** gợi ý (như kết nối Google Calendar, Google Drive, Google Slides) — chỉ cần bấm vào nếu muốn thử ngay!

---

## 2. Cài đặt Antigravity CLI (`agy`) — Khuyên dùng

Dù bạn là Non-Developer hay Developer, cài thêm `agy` chỉ mất **30 giây** và cực kỳ hữu ích khi làm theo các bài học nâng cao (như `/context` xem % token hoặc `agy plugin install`).

### Trên macOS / Linux / Googlebook:
Mở Terminal và chạy:
```bash
curl -fsSL https://antigravity.google/cli/install.sh | bash
```

### Trên Windows (PowerShell):
Mở PowerShell và chạy:
```powershell
irm https://antigravity.google/cli/install.ps1 | iex
```

### Kiểm tra cài đặt thành công:
Mở cửa sổ Terminal mới và gõ:
```bash
agy --version
```
Nếu hiện số phiên bản (ví dụ `1.5.x`), gõ tiếp `agy` để đăng nhập lần đầu, chọn giao diện màu (Dark/Light) và **Workspace Trust**.

---

## 3. (Tuỳ chọn) Cài đặt trên IDE quen thuộc của Developer

Nếu bạn không muốn bỏ trình soạn thảo quen thuộc, Antigravity hỗ trợ chính thức **6+ IDE** (dùng chung cấu hình `.agents/` và `~/.gemini/`):
- **VS Code (v1.90+):** Nhấn `Cmd/Ctrl + Shift + X` → Tìm **Google Antigravity** → Install.
- **JetBrains (IntelliJ, PyCharm, WebStorm, GoLand, Rider 2026.2.1+):** Mở **JetBrains AI > Settings > Agents** → Tìm **Antigravity**.
- **Android Studio:** Vào **Agent** tool window → Chọn **Google Antigravity** (ACP).
- **Visual Studio 2026 (v17.8+), Zed (v0.140+), Xcode (v27 beta 6+), Eclipse (2026-06+):** Tìm và cài **Google Antigravity** trong phần Extensions/Marketplace tương ứng.

---

## 4. Tạo Project đầu tiên & Kiểm tra hệ thống

```mermaid
flowchart LR
    A["1. Tạo thư mục\nmy-first-agent-project"] --> B["2. Mở trong Antigravity App\n(New Project → Add Folder)"]
    B --> C["3. Chọn Mode\n(Local Mode cho task đầu)"]
    C --> D["4. Gõ câu lệnh test:\n'Kiểm tra Node & Git giúp tôi'"]

    style A fill:#dbeafe,stroke:#2563eb,color:#000
    style D fill:#dcfce7,stroke:#16a34a,color:#000
```

1. Trong **Antigravity App**, nhìn sang thanh bên trái (Sidebar), bấm biểu tượng **New Project (+)** cạnh mục **Projects** → Chọn **Add Folder** → Tạo/chọn một thư mục mới tên `antigravity-playground` → Bấm **Create**.
2. Gõ câu lệnh đầu tiên vào ô chat:
   ```text
   Hãy chạy lệnh kiểm tra phiên bản node, npm và git trên máy tôi và tóm tắt kết quả ngắn gọn.
   ```
3. Khi hộp thoại chọn **Mode** hiện ra *(ở Software Engineering layout)*, chọn **Local mode** để Agent làm việc trực tiếp trong thư mục này.
4. Nếu Agent xin phép chạy lệnh trong Terminal, quan sát cách nó hiển thị yêu cầu và bấm **Allow**.

> [!TIP]
> **Dành cho Non-Developer:** Nếu bạn muốn thử nhanh mà không tạo thư mục dự án, có thể chat thẳng từ mục **Home** (Conversations outside of projects) — Antigravity sẽ tự tạo một thư mục nháp an toàn cho bạn!

---

## 📝 Tóm tắt bài học

- Đã cài đặt xong **Antigravity App** và chọn đúng **Interface Layout** (*Knowledge Work* hoặc *Software Engineering*).
- Đã cài đặt **Antigravity CLI (`agy`)** để kiểm tra token, cài plugin nhanh và mở rộng năng lực sau này.
- Đã tạo Project đầu tiên và chạy thành công tương tác đầu tiên với Agent.

---

## ⏭️ Bài tiếp theo

**[Bài 1.5: Làm quen Giao diện Antigravity App & CLI](lesson-05-antigravity-workspace-tour.md)** — Đi một vòng tham quan tất cả các khu vực quyền lực nhất của Antigravity: Built-in Browser, Side Panel, Artifacts, VCS Review, Automations và Customizations.

---

*📚 Section 1 · Google Antigravity: Xây dựng AI Agent, AI App & Vibe Coding*
