# 📘 Bài 6.4: Lifecycle Hooks (`hooks.json`) & Bảo mật AI Agent

> **Section:** Section 6 · Model Context Protocol (MCP), Hooks, Plugins & Security  
> **Thời lượng:** ~35 phút  
> **Yêu cầu:** Đã hoàn thành Bài 6.3

---

## 🎯 Mục tiêu bài học

Sau bài này, bạn sẽ:

- ✅ Hiểu sự khác biệt giữa **Rules** (AI "cố nhớ") và **Lifecycle Hooks (`hooks.json`)** (hệ thống **bắt buộc chạy 100%**)
- ✅ Nắm **6 sự kiện vòng đời (Hook Events)**: `SessionStart`, `PreToolUse`, `PostToolUse`, `PreInvocation`, `PostInvocation`, `Stop`
- ✅ Tự viết được Hook thực tế (chặn lệnh nguy hiểm ở `PreToolUse`, tự chạy linter/formatter ở `PostToolUse`, giữ vòng kiểm tra ở `Stop`)
- ✅ Áp dụng trọn bộ **Bảo mật AI Agent (Least Privilege MCP, Bảo vệ Secrets, & Chống Indirect Prompt Injection)**

---

## 1. Lifecycle Hooks (`hooks.json`): Tại sao Rules thôi chưa đủ?

Rules trong `AGENTS.md` là lời nhắc cho LLM — 95% thời gian Agent sẽ nghe theo, nhưng đôi khi trong phiên dài nó vẫn có thể quên chạy `eslint` hoặc suýt gõ nhầm lệnh nguy hiểm.

**Hooks (`hooks.json`)** là các script **tất định (deterministic)** do Antigravity tự kích hoạt ở các thời điểm then chốt trong vòng lặp Agent — **luôn luôn chạy 100% bất kể model nghĩ gì!**

- **Vị trí Workspace:** `.agents/hooks.json`
- **Vị trí Global:** `~/.gemini/config/hooks.json` *(hoặc đóng gói trong Plugin; xem hooks đang chạy trên CLI bằng `/hooks`)*.

### 6 Sự kiện vòng đời (Hook Events) của Antigravity:

```mermaid
flowchart LR
    SS["1️⃣ SessionStart\nKhởi tạo phiên"] --> PI["2️⃣ PreInvocation\nTrước khi gọi Model\n(Có thể inject/chặn)"]
    PI --> PT["3️⃣ PreToolUse\nTrước khi chạy Tool\n(allow / deny / ask / overwrite)"]
    PT --> TOOL["⚙️ Tool Thực thi\n(run_command, write_to_file...)"]
    TOOL --> POST["4️⃣ PostToolUse\nSau khi Tool xong\n(Chạy linter / log)"]
    POST --> POI["5️⃣ PostInvocation\nSau khi Model trả lời"]
    POI --> STOP["6️⃣ Stop\nKhi Agent định dừng\n(continue nếu chưa pass test)"]

    style PT fill:#ef4444,stroke:#dc2626,color:#fff
    style POST fill:#10b981,stroke:#059669,color:#fff
    style STOP fill:#f59e0b,stroke:#d97706,color:#000
```

### Ví dụ thực tế `.agents/hooks.json`:
```json
{
  "auto-lint-after-edit": {
    "PostToolUse": [
      {
        "matcher": "write_to_file|replace_file_content|multi_replace_file_content",
        "hooks": [
          {
            "type": "command",
            "command": "./scripts/lint-check.sh",
            "timeout": 15
          }
        ]
      }
    ]
  },
  "block-dangerous-push": {
    "PreToolUse": [
      {
        "matcher": "run_command",
        "hooks": [
          {
            "type": "command",
            "command": "./scripts/safety-gate.sh"
          }
        ]
      }
    ]
  }
}
```
Hook nhận dữ liệu JSON qua `stdin` (`toolCall.name`, `toolCall.args`, `workspacePaths`, `transcriptPath`) và trả JSON qua `stdout`. Với `PreToolUse`, trường `"decision"` có thể nhận `"deny"` (chặn ngay lập tức!), `"allow"`, `"auto_approve"`, `"ask"`, `"force_ask"`, hoặc `"deny_unless_prior_grant"`; ngoài ra có thể kèm trường `"overwrite": { ... }` để sửa tham số đầu vào trước khi chạy tool. Với `Stop`, trả về `"decision": "continue"` để ép Agent kiểm tra lại trước khi dừng!

---

## 2. Bảo mật AI Agent & MCP (Cho cả Non-Dev & Dev)

Khi nối Agent với **GitHub, Database (Supabase), Email/Drive hoặc Cloud Hosting**, một sơ suất nhỏ có thể làm lộ dữ liệu hoặc xoá nhầm dữ liệu thật. Hãy áp dụng **4 nguyên tắc vàng**:

### Nguyên tắc 1: Least Privilege cho MCP (`enabledTools` & `disabledTools`)
Khi dùng MCP thao tác với hệ thống quan trọng (ví dụ Database hoặc GitHub công ty), nếu bạn chỉ cần Agent **đọc dữ liệu và tạo nhánh mới**, hãy khoá bớt các tool xoá dữ liệu bằng `disabledTools` hoặc chỉ mở danh sách an toàn bằng `enabledTools` trong `mcp_config.json`:
```json
{
  "mcpServers": {
    "supabase-prod": {
      "serverUrl": "https://mcp.supabase.com/mcp?read_only=true",
      "disabledTools": ["delete_project", "drop_table"]
    }
  }
}
```
*(Kết hợp thêm quy tắc Permissions như `mcp(supabase-prod/execute_sql)` vào danh sách **Ask** để luôn hỏi xác nhận trước khi sửa dữ liệu thật).*

### Nguyên tắc 2: Tuyệt đối KHÔNG dán Secret / API Key vào file commit lên Git
- Không bao giờ lưu token thật vào `.agents/mcp_config.json` nếu file đó được đẩy lên GitHub công khai!
- Ưu tiên **OAuth 2.0** (CIMD/DCR) hoặc lưu token trong file global `~/.gemini/config/mcp_config.json` / biến môi trường hệ thống; kiểm tra `.gitignore` luôn có `.env`.

### Nguyên tắc 3: Giữ Terminal Sandbox bật (`Default` / `Auto`)
- Sandbox tự chặn Agent đọc `~/.ssh` hay `.env`, đồng thời chặn kết nối mạng ra ngoài trừ các domain bạn cấp phép `read_url(...)`.
- Nhớ quy tắc ưu tiên: **`Deny > Ask > Allow`**.

### Nguyên tắc 4: Kiểm tra nguồn gốc Skills & MCP bên thứ ba
- Ưu tiên cài từ **Antigravity Marketplace** chính thức.
- Nếu tải Skill hoặc MCP từ GitHub cá nhân bên ngoài, hãy **nhờ Agent đọc kiểm tra mã nguồn `SKILL.md` & `scripts/` trước** để chắc chắn không có câu lệnh ẩn gửi dữ liệu ra ngoài hoặc Indirect Prompt Injection!

---

## 📝 Tóm tắt bài học

- **Hooks (`.agents/hooks.json`)** là lớp bảo vệ và tự động hoá tất định (chặn lệnh cấm ở `PreToolUse`, tự lint ở `PostToolUse`, kiểm tra điều kiện ở `Stop`).
- Áp dụng **Least Privilege (`enabledTools` / `disabledTools`)**, OAuth/env secrets (không commit token lên Git), và giữ **Terminal Sandbox** khi kết nối MCP với thế giới thật.

---

## ⏭️ Bài tiếp theo

**[Bài 6.5: GitHub MCP & Workspace Config trong Antigravity](lesson-05-github-mcp-setup.md)** — Hướng dẫn cài đặt và kết nối GitHub MCP / Plugin an toàn vào Antigravity App & CLI.

---

*📚 Section 6 · Model Context Protocol (MCP) · Google Antigravity: Xây dựng AI Agent, AI App & Vibe Coding*
