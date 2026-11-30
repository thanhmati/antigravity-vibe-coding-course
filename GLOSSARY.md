# 📖 Glossary — Thuật Ngữ Khóa Học

> Bảng thuật ngữ alphabetical cho tất cả khái niệm kỹ thuật & AI Agent (cập nhật chuẩn Google Antigravity 11/2026).

---

## A

### A2A (Agent2Agent Protocol)
Giao thức mở cho phép các **AI Agent độc lập** (khác hệ thống, khác nền tảng) giao tiếp và phối hợp công việc với nhau.

### ACP (Agent Client Protocol)
Giao thức chuẩn kết nối giữa **Editor / IDE** (Zed, JetBrains, Android Studio, Xcode...) với **Coding Agent** (tương tự vai trò của LSP cho ngôn ngữ lập trình). Chạy qua lệnh `agy acp`.

### Agent (AI Agent)
Hệ thống AI kết hợp **LLM (bộ não suy luận)** với **Tools (đọc/ghi file, terminal, browser, MCP)** để tự lập kế hoạch, hành động, quan sát kết quả và tự sửa sai cho đến khi đạt mục tiêu.

### Agent Skills (`agentskills.io`)
Chuẩn mở đóng gói quy trình & kỹ năng chuyên biệt thành thư mục (`<skill>/SKILL.md` + `scripts/`, `examples/`, `resources/`). Sử dụng cơ chế **Progressive Disclosure** (nạp tên + mô tả trước, đọc nội dung khi cần) và gọi trực tiếp bằng `/<skill-name>`. Thay thế cho Legacy Markdown Workflows.

### AGENTS.md
File quy chuẩn dự án (chuẩn mở AAIF) đặt ở root, **không dùng YAML frontmatter**, luôn bật (`always_on`). Chứa tech stack, cấu trúc thư mục, conventions và Do's/Don'ts. Nên giữ ngắn gọn (<150 dòng).

### Antigravity (Google Antigravity)
Nền tảng AI Agent đa bề mặt của Google gồm **4 Surfaces** dùng chung một Agent Harness: **Antigravity App** (*Software Engineering* & *Knowledge Work* layouts), **Antigravity CLI (`agy`)**, **IDE Extensions**, và **Antigravity Python SDK**.

### ARCHITECTURE.md
File mô tả bản đồ kiến trúc hệ thống, luồng dữ liệu và cấu trúc thư mục, giúp AI Agent nắm tổng quan dự án mà không cần scan toàn bộ source code.

### Automations (`/automation`)
Tác vụ nền định kỳ cấu hình qua `sidecar.json` + `agentapi`, chạy liên tục ngay cả khi bạn đã đóng cuộc trò chuyện (khác với `/schedule` chỉ sống trong phiên hiện tại).

---

## B

### Boost (`/boost`)
Lệnh (trên gói trả phí) kích hoạt pipeline suy luận sâu đa vòng (`DeepCoder` / `DeepInvestigator`) để xử lý bug khó, race condition hoặc tối ưu thuật toán bằng cách thử → phản biện/phá → sửa → kiểm chứng độc lập.

### Built-in Browser
Trình duyệt tích hợp ngay trong Side Panel của Antigravity App (`v2.30.0+` cho tài khoản cá nhân) — không cần cài Chrome rời, hỗ trợ chạy nhiều tab song song, cách ly `localhost` theo port, tự che trang đăng nhập/thanh toán và nút **Stop** để người dùng giành quyền điều khiển.

---

## C

### Context Compaction (`/compact`)
Kỹ thuật nén lịch sử hội thoại dài thành **Checkpoint có cấu trúc** (giữ quyết định, file paths, lỗi đã sửa, subagents & artifacts) ngay trong Antigravity bằng `/compact [focus]` (hỗ trợ cả *compact and stop* và *compact and continue*).

### Context Engineering
Kỹ thuật thiết kế, quản lý và tối ưu **toàn bộ môi trường thông tin** mà AI Agent nhận được (Instructions, Tools, Memory, Retrieval, State) để Agent làm việc chính xác, ổn định và tiết kiệm tài nguyên.

### Context Window
Giới hạn lượng thông tin (tokens) mà AI model có thể xử lý tại một thời điểm — giống như RAM của máy tính (VD: lên tới 512K tokens trên Gemini 4 Neon).

### Context Rot / Context Poisoning
Hiện tượng thông tin cũ, sai hoặc mâu thuẫn tích tụ trong hội thoại dài khiến Agent bị nhiễu, lặp lại lỗi cũ. Xử lý bằng **Revert (`/rewind`)**, **Fork**, hoặc **Context Quarantine** (mở phiên mới với bản tóm tắt sạch).

---

## D

### DESIGN.md
File mô tả **Design System** bằng ngôn ngữ tự nhiên (bảng màu, typography, glassmorphism tokens, spacing, responsive breakpoints), thường được trích xuất sau khi chốt prototype với `/generative_ui` (hoặc từ Figma/Canva).

### Dynamic Workflows (`/run-workflow`)
Hệ thống workflow thế hệ mới của Antigravity: Agent tự viết và chạy một kịch bản Python điều phối nhiều agent qua `phase()`, `agent()`, `parallel()`, `pipeline()`, `trajectory()` với đầu ra chuẩn **JSON Schema**.

---

## G

### Generative UI (`/generative_ui`)
Lệnh tích hợp trong Antigravity App cho phép Agent dựng ngay một widget/prototype HTML tương tác (biểu đồ, sơ đồ luồng, UI mockup bấm thử được) hiển thị inline trong chat hoặc standalone ở Side Panel.

### Google Developer Knowledge MCP
MCP Server chính thức của Google cho phép Agent tra cứu tài liệu mới nhất của Google Cloud, Gemini, Firebase, Android, Flutter, Web và Antigravity Docs để tránh bịa đặt API cũ.

---

## H

### Hallucination
Hiện tượng AI "bịa" tên file, hàm, thư viện hoặc API không tồn tại — thường do thiếu ngữ cảnh chuẩn (khắc phục bằng grounding vào file thật hoặc MCP tài liệu như Google Developer Knowledge / Context7).

### Handoff Document
File bàn giao (`handoff.md`) ghi lại trạng thái hoàn thành, việc đang dở, quyết định kỹ thuật và bước tiếp theo để Agent trong phiên mới tiếp tục liền mạch.

### Harness Engineering
Thực tiễn thiết kế "bộ khung kiểm chứng & an toàn" bao quanh LLM (linters, typecheck, unit tests, `/browser`, hooks, sandbox) vì chất lượng Agent phụ thuộc mạnh vào khung này hơn là câu chữ prompt đơn lẻ.

### Hooks (`hooks.json`)
Các script tất định chạy tại các điểm vòng đời của Agent (`SessionStart`, `PreToolUse`, `PostToolUse`, `PreInvocation`, `PostInvocation`, `Stop`) để tự động lint, kiểm tra bảo mật hoặc chặn lệnh nguy hiểm.

---

## I

### Indirect Prompt Injection
Kỹ thuật tấn công giấu câu lệnh độc hại bên trong dữ liệu bên ngoài (trang web, GitHub Issue, README, email) để đánh lừa AI Agent khi nó đọc vào.

---

## K

### Knowledge Items (KI)
Tri thức dài hạn được Antigravity chắt lọc và lưu trữ cục bộ (`~/.gemini/antigravity/`) xuyên suốt các cuộc trò chuyện.

### Knowledge Work Layout
Chế độ giao diện trong Antigravity App (`v2.30.0+`) tối ưu cho **Non-Developer** (PM, Researcher, Marketer, Designer) tập trung vào hội thoại, tài liệu, Artifacts và thư mục làm việc mà không cần thao tác Git worktree.

---

## L

### Lazy vs Eager MCP Loading
Cơ chế tối ưu token mặc định của Antigravity: schema của MCP tools được lưu ra đĩa và nạp **theo nhu cầu (Lazy)** qua `call_mcp_tool`, thay vì nhồi hết vào System Prompt trừ các tool đánh dấu `"eager": true`.

### `/learn`
Slash command giúp Agent phân tích các chỗ bạn vừa chỉnh sửa trong cuộc trò chuyện và tự động đề xuất lưu thành **Rule** hoặc **Skill** (`learning_proposal.md`) cho các phiên sau.

---

## M

### Marketplace & Plugins (`plugin.json`)
Kho cài đặt 1-click trên Antigravity App & CLI (`agy plugin install`) đóng gói 5 thành phần vào 1 đơn vị: **Skills + MCP Servers + Custom Agents + Rules + Lifecycle Hooks**.

### MCP (Model Context Protocol)
Giao thức chuẩn mở (AAIF) kết nối AI Agent với công cụ & dữ liệu bên ngoài (Database, GitHub, Google Workspace, Cloud) qua `stdio` hoặc **Streamable HTTP (`serverUrl`)**.

### MCP Apps (`ui://`, SEP-1865)
Mở rộng của MCP cho phép tool trả về giao diện HTML tương tác hiển thị trực tiếp inline trong chat, Side Panel (`aux_pane`), toàn màn hình (`global`), hoặc Custom File Viewer trong Antigravity App (`v2.34.0+`).

### Multi-Agent System
Hệ thống gồm nhiều AI Agent chuyên biệt phối hợp giải quyết bài toán lớn qua `Orchestrator`, `Subagents`, `/run-workflow`, `/swarm`, `/boost`, hoặc `/teamwork`.

---

## O

### Orchestrator
Chế độ model trong Antigravity tự động ghép cặp **Planner Model** (như `Gemini 4 Neon` / `Carbon` / `Claude Opus 5.5`) với **Executor Model** (như `Gemini 4 Hydrogen` / `Claude Sonnet 5.5`) chuyển quyền qua lại trong cùng 1 lượt chạy.

---

## P

### Permission Engine (`Deny > Ask > Allow`)
Hệ thống phân quyền chi tiết của Antigravity kiểm soát `read_file`, `write_file`, `command`, `read_url`, `execute_url`, `download_url`, `mcp` cùng 4 preset (**Request Review**, **Default**, **Auto**, **Turbo**).

### Prompt Engineering
Kỹ thuật viết chỉ thị rõ ràng cho AI Agent gồm **Goal, Scope & Inputs, Constraints, Verification**.

---

## R

### Remote Agents & Remote Control
- **Remote Agents:** Chạy Agent trên hạ tầng cloud của Google (`antigravity.google.com`) ngay cả khi tắt máy cá nhân.
- **Remote Control:** Điều khiển phiên Antigravity App / CLI đang chạy trên máy cá nhân từ điện thoại hoặc trình duyệt bất kỳ.

### Rules
Chỉ thị bền vững đặt trong `AGENTS.md` / `GEMINI.md` (không frontmatter, luôn bật) hoặc `.agents/rules/*.md` (YAML frontmatter với 4 trigger: `always_on`, `model_decision`, `glob`, `manual`; ngân sách tổng 20,000 tokens).

---

## S

### Side Question (`/btw`)
Lệnh rẽ nhánh hỏi nhanh câu hỏi phụ (chỉ-đọc) trong tab/thẻ riêng mà không làm bẩn lịch sử cuộc trò chuyện chính.

### Spec-Driven Development (SDD)
Phương pháp phát triển phần mềm bằng AI lấy **Executable Spec** (PRD + EARS + Acceptance Criteria kiểm thử được) làm hợp đồng gốc trước khi sinh code.

### Swarm (`/swarm`)
Chế độ điều phối nhiều worker đặt tên (kèm `@verifier` và `@monitor`) làm việc song song và giao tiếp công khai trên một **Shared Message Board**; worker rảnh tự ngủ không tốn token.

---

## T

### Teamwork (`/teamwork`)
Hệ thống đội ngũ Multi-Agent cho dự án nhiều ngày/nhiều milestone gồm Scoping Interview (chọn Integrity Mode `development`/`demo`/`benchmark`), `Sentinel`, `Project Orchestrator`, `Critic`, `Challenger`, `Auditor`, `Success Auditor`.

### Terminal Sandbox
Cơ chế cô lập lệnh shell ở cấp hệ điều hành (`sandbox-exec` trên macOS, Kernel Namespaces trên Linux, AppContainer trên Windows) giúp chặn đọc `.env`/`~/.ssh` và chặn kết nối mạng mặc định.

### Token
Đơn vị dữ liệu nhỏ nhất AI xử lý (~4 ký tự tiếng Anh, ~1–2 ký tự tiếng Việt), ảnh hưởng trực tiếp tới chi phí, tốc độ và Context Window.

---

## V

### Vibe Coding
Phương pháp xây dựng ứng dụng bằng mô tả ý tưởng và đặc tả tự nhiên để AI Agent thực thi — nay kết hợp chặt chẽ với **Spec-Driven Development**, **`DESIGN.md`**, và **3-Layer Verification** để đạt chuẩn Production.

---

<div align="center">

[← Quay về README](README.md) · [📑 Mục lục](docs/SUMMARY.md)

</div>
