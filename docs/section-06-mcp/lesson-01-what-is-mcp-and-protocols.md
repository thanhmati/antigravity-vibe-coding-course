# 📘 Bài 6.1: MCP là gì? Kiến trúc, Giao thức AI 2026 & Lazy Loading

> **Section:** Section 6 · Model Context Protocol (MCP), Hooks, Plugins & Security  
> **Thời lượng:** ~30 phút  
> **Yêu cầu:** Đã hoàn thành Section 1–5

---

## 🎯 Mục tiêu bài học

Sau bài này, bạn sẽ:

- ✅ Hiểu **MCP (Model Context Protocol)** là gì bằng ẩn dụ "Cổng USB-C cho AI"
- ✅ Phân biệt rõ **Bản đồ 5 chuẩn mở AI Agent 2026**: **MCP**, **ACP**, **A2A**, **Agent Skills**, và **`AGENTS.md`**
- ✅ Nắm vững **2 cơ chế kết nối MCP hiện hành** trong Antigravity: **`stdio`** (local) và **Streamable HTTP (`serverUrl`)** (remote — thay thế HTTP+SSE cũ), cùng **OAuth 2.0 CIMD / DCR**
- ✅ Hiểu cơ chế **Lazy vs Eager MCP Loading** giúp kết nối hàng chục tools mà không làm tràn Context Window

---

## 1. MCP là gì? (Và tại sao thế giới cần nó?)

Trước khi có MCP, muốn AI đọc được bảng dữ liệu trong Supabase, quản lý kho code trên GitHub, hay đọc ghi Google Sheets, mỗi công cụ AI phải tự viết một đoạn mã nối riêng (M × N tổ hợp hỗn loạn).

> 💡 **Model Context Protocol (MCP)** là một **giao thức mở chuẩn hoá** (nay thuộc Agentic AI Foundation / Linux Foundation) đóng vai trò như **"cổng USB-C" của thế giới AI**:
> - **Mỗi dịch vụ ngoài** (GitHub, Supabase, Google Drive, Figma, Notion, Sentry...) chỉ cần làm **1 MCP Server**.
> - **Mọi AI Client** (Antigravity App, CLI, IDE Extensions, SDK...) dùng chung cổng kết nối đó để **đọc dữ liệu thật (Context)** và **thực thi hành động an toàn (Tools)**.

---

## 2. Bản đồ Giao thức Agentic 2026 (Tránh nhầm lẫn!)

Nhiều người mới hay gộp chung mọi thứ thành "MCP". Thực tế kiến trúc tiêu chuẩn năm 2026 phân tách rất rõ **5 mảnh ghép**:

```mermaid
graph LR
    ED["💻 Editor / IDE\n(VS Code, Zed, JetBrains, Xcode)"] <-->|"ACP\n(Agent Client Protocol)"| AG["🤖 Coding Agent\n(Google Antigravity / agy acp)"]
    AG <-->|"MCP\n(Model Context Protocol)"| TOOLS["🔌 External Tools & Data\n(GitHub, DB, Docs, API)"]
    AG <-->|"A2A\n(Agent2Agent Protocol)"| EXT["🤖 Agent Độc Lập Khác\n(Agent doanh nghiệp / dịch vụ ngoài)"]
    AG --- SK["🧩 Agent Skills (SKILL.md)\nQuy trình từng bước"]
    AG --- MD["📜 AGENTS.md\nLuật chơi dự án"]

    style AG fill:#4f46e5,stroke:#4338ca,color:#fff
    style MCP fill:#ef4444,stroke:#dc2626,color:#fff
    style ACP fill:#3b82f6,stroke:#2563eb,color:#fff
    style A2A fill:#8b5cf6,stroke:#7c3aed,color:#fff
```

| Chuẩn mở | Vai trò kết nối | Ví dụ trong Antigravity |
|---|---|---|
| **MCP** | **Agent ↔ Tool / Data** | Kết nối tới GitHub, Supabase, Google Docs, Google Developer Knowledge |
| **ACP** | **Editor ↔ Agent** (như LSP cho AI) | Lệnh `agy acp` giúp Zed, JetBrains, Android Studio, Xcode chạy Antigravity ngay trong editor |
| **A2A** | **Agent ↔ Agent** độc lập | Hai hệ thống agent khác hãng/dịch vụ giao tiếp, uỷ quyền tác vụ xuyên mạng |
| **Agent Skills** | **Quy trình tái sử dụng** | Thư mục `<skill>/SKILL.md` chuẩn `agentskills.io` |
| **`AGENTS.md`** | **Quy ước dự án** | File hướng dẫn & constraints chung ở thư mục gốc |

---

## 3. Hai kiểu kết nối MCP & Xác thực hiện đại trong Antigravity

Trong file cấu hình `mcp_config.json` (tại `~/.gemini/config/mcp_config.json` cho toàn máy hoặc `<workspace>/.agents/mcp_config.json` cho từng dự án), mỗi server dùng **1 trong 2 transport**:

1. **Local `stdio` (`command` + `args`):** Chạy một tiến trình cục bộ trên máy bạn (VD: truy vấn SQLite, đọc thiết kế file local).
2. **Remote Streamable HTTP (`serverUrl`):** Kết nối tới MCP server trên mây qua HTTPS.
   > ⚠️ **Lưu ý quan trọng:** Antigravity hiện yêu cầu remote MCP servers dùng **Streamable HTTP** (`serverUrl` hoặc `url`). Giao thức HTTP+SSE cũ và trường `httpUrl` không còn được hỗ trợ!

### 3 cách xác thực (Authentication) an toàn:
- **OAuth 2.0 tự động (PKCE + CIMD / DCR):** Bạn chỉ cần bấm **Authenticate** trong *Customizations > Installed* và đăng nhập trên trình duyệt; Antigravity tự lưu và làm mới token tại `~/.gemini/antigravity/mcp_oauth_tokens.json` (không cần copy-paste API key!).
- **Google Credentials (`"authProviderType": "google_credentials"`):** Dùng trực tiếp `gcloud auth application-default login` cho các dịch vụ Google Cloud.
- **Custom Headers (`headers`):** Truyền `Authorization: Bearer ...` cho server yêu cầu token (nhớ không bao giờ commit token thật lên Git!).

---

## 4. Tối ưu Token: Lazy Loading vs Eager Loading

Nếu nối 5 MCP servers, tổng cộng có thể có hơn 100 tools với hàng chục nghìn tokens mô tả JSON schema. Antigravity xử lý vấn đề này rất thông minh:

- **Lazy Loading (Mặc định):** Khi kết nối, Antigravity lưu schema từng tool ra đĩa (`~/.gemini/antigravity/mcp/<server>/<tool>.json`). System prompt chỉ giữ danh sách **tên tool cực ngắn**. Khi cần dùng tool nào, Agent mới mở file JSON đó lên và gọi qua `call_mcp_tool`.
- **Eager Loading (`"eager": true`):** Dùng cho 1–2 tool cốt lõi bạn gọi ở hầu hết mọi lượt chat để Agent gọi thẳng không cần bước đọc schema từ đĩa.

```json
{
  "mcpServers": {
    "sqlite-explorer": {
      "command": "node",
      "args": ["/usr/local/bin/sqlite-mcp-server.js"],
      "tools": {
        "read_query": { "eager": true }
      }
    }
  }
}
```

---

## 📝 Tóm tắt bài học

- **MCP** kết nối Agent với dữ liệu/công cụ ngoài; **ACP (`agy acp`)** kết nối Editor với Agent; **A2A** kết nối giữa các Agent độc lập.
- Remote MCP trong Antigravity dùng **Streamable HTTP (`serverUrl`)** và hỗ trợ **OAuth CIMD/DCR** tự động.
- Cơ chế **Lazy Loading** mặc định giúp bạn cài nhiều MCP server mà vẫn giữ Context Window nhẹ nhàng.

---

## ⏭️ Bài tiếp theo

**[Bài 6.2: Workflow Thiết Kế UI & App: `/generative_ui` + `DESIGN.md` + Built-in Browser](lesson-02-ui-design-workflow.md)** — Quy trình thiết kế giao diện cực nhanh và đẹp chuẩn sản xuất ngay bên trong Antigravity App!

---

*📚 Section 6 · Model Context Protocol (MCP) · Google Antigravity: Xây dựng AI Agent, AI App & Vibe Coding*
