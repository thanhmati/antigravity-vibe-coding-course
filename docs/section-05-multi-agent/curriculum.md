# Section 5: Multi-Agent Systems & Orchestration — Curriculum Chi Tiết

> **Chủ đề trọng tâm:** Thiết kế và điều phối hệ thống nhiều AI Agent phối hợp trong Google Antigravity (App, CLI, Remote Agents) với Orchestrator, Subagents, Dynamic Workflows, `/swarm`, `/boost`, `/teamwork`, Built-in Browser và `/automation`.

---

## 📋 Tổng quan Section

| Thông tin | Chi tiết |
|---|---|
| **Số bài học** | 6 bài (4 Theory + 2 Demo) |
| **Thời lượng ước tính** | 3–3.5 giờ |
| **Trọng tâm** | Agent-first mindset, Multi-Agent Decision Matrix, `/swarm`, Built-in Browser, `/automation` |
| **Kết quả cuối** | Thành thạo điều phối Multi-Agent & kiểm chứng chéo trong Antigravity |
| **Yêu cầu trước** | Section 1–4 (Models, Rules, Skills, Prompt & Context Engineering) |

---

## 🎯 Curriculum Chi Tiết

### Bài 5.1: Triết lý Agent-First trong Google Antigravity (~15–20 phút · 📖 Theory)
- Dịch chuyển từ Chat-first (copy-paste đồng bộ) sang Agent-first đa bề mặt (App, CLI, IDE Extensions, Remote Agents/Control).
- 3 cột trụ: Artifacts minh bạch, Context & Workspace Isolation (Worktree + Terminal Sandbox), và Thực thi nền không đồng bộ.

### Bài 5.2: Giao diện Điều phối & Thành phần Multi-Agent (~20–25 phút · 📖 Theory)
- Bản đồ Antigravity App (Sidebar, Conversation Stream, Overview Panel, Side Panel, Swarm Pane, Review Pane) & CLI (`/agents`, `/tasks`, `Alt+J`, `Ctrl+K`, `Alt+S`).
- Local Mode vs New Worktree Mode; cấu hình Model thế hệ mới (**Gemini 4 Neon / Carbon / Hydrogen**, **Claude Sonnet/Opus 5.5**, **Orchestrator**).

### Bài 5.3: Multi-Agent System & Ma trận Chọn Công cụ (~25–30 phút · 📖 Theory)
- 4 patterns: Orchestrator-Worker, Pipeline, Peer-to-Peer, Hierarchical (10 levels).
- Ma trận chọn công cụ chuẩn Antigravity: Single Agent vs Orchestrator vs Subagents vs `/run-workflow` vs `/swarm` vs `/boost` vs `/teamwork`.

### Bài 5.4: Subagents Spawning & Custom Subagents (~30–35 phút · 📖 Theory)
- `invoke_subagent`, vòng đời `Running` / `Idle` / `Killed`, giới hạn 10 cấp.
- Built-in subagents (`research`, `browser`, `self`) và định nghĩa Custom Subagents bằng `.agents/agents/*.md`.
- Context Isolation, Workspace (`inherit`, `branch`, `share`), và Permission Bubbling.

### Bài 5.5: Demo Multi-Agent Team với `/swarm` (và `/boost`, `/teamwork`) (~40–45 phút · 🎬 Demo)
- Thực hành xây Kanban Board monorepo bằng `/swarm`: `@ux-ui`, `@backend`, `@frontend`, `@verifier` (cross-model), `@monitor` trên Shared Message Board.
- Theo dõi qua Swarm Pane (*Board · Members · Graph*).
- Tổng quan `/boost` (`DeepCoder`/`DeepInvestigator`) và `/teamwork` (Scoping Interview, Integrity Modes, `Critic`/`Challenger`/`Auditor`/`Success Auditor`).

### Bài 5.6: Demo Slash Commands: `/plan /grill-me`, `/goal`, `/browser`, `/schedule` & `/automation` (~45 phút · 🎬 Demo)
- Combo `/plan /grill-me`, `/goal` autonomous loop, `/generative_ui`.
- `/browser` với Built-in Browser (`v2.30.0+` zero setup, parallel tabs, Stop takeover, localhost isolation) vs Chrome DevTools MCP (CLI/Enterprise).
- Cú pháp tự nhiên của `/schedule` vs `/automation` + Sidecars (`sidecar.json` & `agentapi`).
