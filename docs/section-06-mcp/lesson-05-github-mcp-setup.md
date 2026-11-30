# 📘 Bài 6.5: GitHub MCP & Workspace Config trong Antigravity

> **Section:** Section 6 · Model Context Protocol (MCP), Hooks, Plugins & Security  
> **Thời lượng:** ~25 phút  
> **Yêu cầu:** Đã có tài khoản GitHub (Section 0) & hoàn thành Bài 6.4

---

## 🎯 Mục tiêu bài học

Sau bài này, bạn sẽ:

- ✅ Phân biệt nơi lưu cấu hình MCP **Global** (`~/.gemini/config/mcp_config.json`) và **Workspace** (`.agents/mcp_config.json`)
- ✅ Kết nối thành công **GitHub MCP Server** vào Antigravity App / CLI (hỗ trợ cả Remote Streamable HTTP và `stdio`)
- ✅ Cấu hình quyền hợp lý (`Ask` cho thao tác tạo PR/Merge nhạy cảm, `Allow` cho thao tác đọc) để dùng an toàn trên dự án thật

---

## 1. Tại sao cần GitHub MCP khi đã có Git trên máy?

Lệnh `git` trên máy chỉ làm việc với lịch sử code cục bộ (commit, branch). Còn **GitHub MCP** cho phép AI Agent tương tác trực tiếp với **nền tảng GitHub trên mây**:
- Tạo repository mới từ con số 0.
- Đọc danh sách **Issues** đang mở, tự động gán nhãn hoặc viết báo cáo phân loại.
- Tạo **Pull Request (PR)** kèm mô tả chi tiết, đọc nhận xét code review từ đồng đội và sửa ngay tại chỗ.
- Kiểm tra trạng thái chạy **GitHub Actions (CI/CD)** xem vì sao bị lỗi build.

*(Lưu ý: Nếu bạn dùng **Remote Agents** trên `antigravity.google.com`, Antigravity hỗ trợ kết nối GitHub OAuth trực tiếp trong mục **Customizations > Marketplace** hoặc **Project Settings > Resources**).*

---

## 2. Cấu hình GitHub MCP trong Antigravity (App, CLI & IDE)

### Bước 1: Tạo GitHub Personal Access Token (Fine-grained — An toàn nhất!)
Thay vì tạo token có toàn quyền lên tất cả repo mãi mãi (rất rủi ro!), hãy dùng **Fine-grained Token**:
1. Đăng nhập GitHub → bấm Avatar góc trên phải → **Settings** → **Developer settings** (cuối trang bên trái) → **Personal access tokens** → **Fine-grained tokens** → **Generate new token**.
2. Đặt tên: `antigravity-mcp-token`, chọn thời hạn (VD: 30 hoặc 90 ngày).
3. Ở **Repository access**, chọn **Only select repositories** (chọn đúng 1–2 repo bạn đang học/làm thử) → cực kỳ an toàn theo nguyên tắc *Least Privilege*!
4. Ở **Permissions > Repository permissions**, cấp quyền **Read and write** cho: `Contents`, `Issues`, `Pull requests` (và `Metadata: Read-only`).
5. Bấm **Generate token** và copy chuỗi `github_pat_...` ngay lúc đó.

### Bước 2: Thêm vào Antigravity (`mcp_config.json`)

> ⚠️ **Quy tắc vàng bảo mật:** Đặt token cá nhân vào **Global config (`~/.gemini/config/mcp_config.json`)** trên máy bạn — **KHÔNG đặt token vào `.agents/mcp_config.json`** trong thư mục dự án để tránh lỡ tay `git push` mật khẩu lên mạng!

Bạn có 2 cách mở file cấu hình:
- **Trong Antigravity App:** Bấm **Customizations** (thanh bên trái) → **Installed** → mục **MCP Servers** → bấm **Copy Config File Path** (hoặc nút **+** để thêm từ danh sách có sẵn).
- **Trong Antigravity CLI (`agy`):** Gõ `/mcp` để mở **MCP Manager Overlay**, hoặc mở thẳng `~/.gemini/config/mcp_config.json`.

Dán cấu hình **Streamable HTTP** chuẩn cho GitHub Hosted MCP (hoặc dùng Docker/npx nếu chạy local `stdio`):

```json
{
  "mcpServers": {
    "github": {
      "serverUrl": "https://api.githubcopilot.com/mcp/",
      "headers": {
        "Authorization": "Bearer YOUR_GITHUB_FINE_GRAINED_PAT"
      },
      "disabledTools": [
        "delete_file"
      ]
    }
  }
}
```
*(Nếu GitHub Copilot MCP endpoint yêu cầu gói/quyền riêng hoặc bạn muốn chạy local qua Node/Docker chính thức của `@modelcontextprotocol/server-github`, bạn có thể dùng `stdio` transport:*
```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "YOUR_GITHUB_FINE_GRAINED_PAT"
      }
    }
  }
}
```
*).*

### Bước 3: Kiểm tra kết nối
- Trong **Antigravity App**: Xem chấm trạng thái màu xanh lá bên cạnh `github` ở mục **MCP Servers** (nếu cần nhấn `⋮ > Restart`).
- Trong **Antigravity CLI**: Gõ `/mcp` kiểm tra vòng tròn trạng thái xanh (Active) và danh sách tools đang ở chế độ **Lazy-loaded**.

---

## 3. Cấu hình Phân quyền An toàn cho GitHub MCP

Theo mặc định, mọi tool MCP mới đều chạy ở chế độ **`Ask`** (hỏi bạn xác nhận trước khi gọi). Bạn có thể tinh chỉnh trong Permissions:
- Cho phép **đọc** tự động để mượt hơn: `mcp(github/get_issue)`, `mcp(github/list_issues)`, `mcp(github/get_pull_request)`.
- Luôn giữ ở chế độ **Ask** (hoặc chỉ duyệt tay) cho các hành động ghi ra ngoài: `create_pull_request`, `merge_pull_request`, `push_files` — **nhất là khi đọc issue từ người lạ trên repo public** để phòng chống Indirect Prompt Injection!

---

## 📝 Tóm tắt bài học

- Luôn dùng **Fine-grained Personal Access Token** giới hạn đúng repo cần thiết, và lưu ở Global config `~/.gemini/config/mcp_config.json` (không commit token vào repo).
- Tận dụng `disabledTools` và Permission Rules (`Ask` cho hành động ghi/merge) để kiểm soát 100% thao tác của Agent trên GitHub.

---

## ⏭️ Bài tiếp theo

**[Bài 6.6: MCP Demo: 4 Use Cases Thực Tế (Dev & Non-Dev)](lesson-06-mcp-real-world-demos.md)** — Thực hành 4 kịch bản thực tế với GitHub MCP, Google Developer Knowledge MCP, và Google Workspace Plugin!

---

*📚 Section 6 · Model Context Protocol (MCP) · Google Antigravity: Xây dựng AI Agent, AI App & Vibe Coding*
