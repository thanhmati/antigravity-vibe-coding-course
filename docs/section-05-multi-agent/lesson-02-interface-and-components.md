# 📘 Bài 5.2: Giao diện Điều phối & Thành phần Multi-Agent

> **Section:** Multi-Agent Systems & Orchestration — Hệ thống nhiều Agent phối hợp  
> **Thời lượng:** 20-25 phút  
> **Yêu cầu:** Đã hoàn thành Bài 5.1

---

## 🎯 Mục tiêu bài học

Sau bài này, bạn sẽ:

- ✅ Nắm vững bố cục điều phối Multi-Agent trên **Antigravity App** (Overview Panel, Side Panel, Swarm Pane, Artifacts) và **Antigravity CLI (`/agents`, `/tasks`)**
- ✅ Phân biệt cách khởi chạy **Local Mode** vs **New Worktree Mode** *(và khi nào Knowledge Work không cần hỏi Worktree)*
- ✅ Biết cách cấu hình đúng thế hệ model hiện hành (**Gemini 4 Neon / Carbon / Hydrogen**, **Claude Sonnet/Opus 5.5**, và **Orchestrator**) cho hệ thống Multi-Agent

---

## 1. Bố cục điều phối Multi-Agent trong Antigravity App

Khi chạy các tác vụ phức tạp hoặc Multi-Agent trong **Antigravity App**, các khu vực điều phối được bố trí rất gọn gàng thay vì nhồi nhét vào 4 ô cứng:

```text
┌──────────────────┬──────────────────────────────────┬──────────────────────────────┐
│ 📂 SIDEBAR       │ 💬 CONVERSATION STREAM           │ 🧩 SIDE PANEL                │
│                  │                                  │                              │
│ • Projects       │ • Lịch sử & Step cards           │  ┌────────────────────────┐  │
│ • Automations    │ • Artifact cards (Plan/Report)   │  │ 👁️ OVERVIEW PANEL      │  │
│ • Customizations │ • Dynamic Workflow phases        │  │ • Changes (Files/Diff) │  │
│ • Search (Cmd+K) │ • Link "Open the Swarm UI"       │  │ • Artifacts            │  │
│                  │                                  │  │ • Subagents / Tasks    │  │
│                  │ ┌──────────────────────────────┐ │  │ • Links / Side Qs      │  │
│                  │ │ /, @, [Model/Orchestrator ▾] │ │  └────────────────────────┘  │
│                  │ │ [Permissions Preset ▾]       │ │  • Tabs: Subagent Chat /     │
│                  │ └──────────────────────────────┘ │    Swarm Board / Browser /   │
│                  │                                  │    Review Diff / Terminal    │
└──────────────────┴──────────────────────────────────┴──────────────────────────────┘
```

### 1.1 Khung Chat & Thanh Composer
- Gõ **`/`** để gọi lệnh điều phối: `/plan`, `/grill-me`, `/goal`, `/run-workflow`, `/swarm`, `/boost`, `/teamwork`, `/browser`, `/schedule`, `/automation`.
- Gõ **`@`** để nhắc tới file, thư mục, rule, hoặc cuộc hội thoại cũ.

### 1.2 Overview Panel & Side Panel (Bàn điều khiển trung tâm)
- **Overview Panel** *(góc trên bên phải mỗi cuộc trò chuyện)* liệt kê đầy đủ: **Changes**, **Artifacts**, **Subagents**, **Background Tasks**, **Side Questions**, và **Links** mà phiên đó sinh ra.
- Bấm vào bất kỳ **Subagent** nào trong Overview (hoặc thẻ Agent trong Dynamic Workflow / tab **Members** của **Swarm Pane**) để mở cuộc trò chuyện riêng của nó sang **Side Panel** theo dõi trực tiếp, duyệt quyền, hoặc nhắn chỉ thị riêng!
- **Review Pane:** Bấm **Review** ở Overview để duyệt Diff theo *Uncommitted*, *Branch*, hoặc *Agent Edits*, để lại comment từng dòng gửi lại cho Agent.

### 1.3 Trên Antigravity CLI (`agy`)
Nếu bạn điều phối Multi-Agent qua Terminal:
- **`/agents`:** Mở Agent Manager xem danh sách tất cả subagent (`Running`, `Idle`, `Killed`), nhấn `Enter` để xem suy nghĩ nội bộ (live thoughts & tool logs), hoặc bấm `k` để Kill.
- **`/tasks` (hoặc `Ctrl + T`):** Xem các tác vụ nền, Dynamic Workflows và timers.
- **`Alt + J`:** Nhảy tức thì tới subagent đang chờ bạn cấp quyền phê duyệt.
- **`Ctrl + K`:** Phê duyệt nhanh yêu cầu của subagent ngay từ khung chat chính.
- **`Alt + S` / `/swarm board`:** Mở bảng tin Swarm toàn màn hình trong terminal.

---

## 2. Cấu hình quan trọng trước khi chạy Agent

### 2.1 Mode Selector: Local Mode vs New Worktree Mode
*(Áp dụng ở Software Engineering layout trong Antigravity App; với Knowledge Work layout dành cho Non-Dev, hệ thống chạy thẳng trong thư mục dự án mà không hỏi bước này để tránh rườm rà).*

| Tiêu chí | 🏠 Local Mode | 🌲 New Worktree Mode |
|---|---|---|
| **Nơi chạy** | Trực tiếp trên thư mục dự án bạn đang mở | Tạo một nhánh Git Worktree cô lập ở nền |
| **Khi nhiều Agent chạy song song** | Dễ dẫm chân lên file của nhau | **An toàn tuyệt đối** — mỗi luồng sửa trên bản sao riêng |
| **Khi nào chọn?** | Task nhỏ, sửa nhanh 1–2 file, xem trực tiếp | Giao task lớn chạy nền, hoặc thử nghiệm tính năng mới |

### 2.2 Cấu hình Model cho Multi-Agent (Cập nhật 11/2026)
Quên các model cũ từ 2024 như Gemini 1.5 hay Claude 3.5 đi! Hiện nay bạn có 2 cách phối hợp model cực mạnh:
1. **Dùng chế độ `Orchestrator` (gói Paid Pro / Ultra / Enterprise):** Tự động ghép **Planner Model** (`Gemini 4 Neon`, `Gemini 4 Carbon`, hoặc `Claude Opus 5.5`) với **Executor Model** (`Gemini 4 Hydrogen` hoặc `Claude Sonnet 5.5`) ngay trong Settings > Models > Orchestrator Settings.
2. **Chỉ định Model theo vai trò trong Multi-Agent:**
   - **Worker / Browser / Audit hàng loạt:** Dùng **Gemini 4 Hydrogen** (`flash` tier) để chạy cực nhanh và tiết kiệm quota.
   - **Planner / Verifier độc lập (Cross-model verification):** Dùng **Gemini 4 Neon (`High`/`Extra`)** hoặc **Claude Sonnet/Opus 5.5** để rà soát chéo, phát hiện lỗi mà model viết code bỏ sót!

---

## 📝 Tóm tắt bài học

- **Overview Panel + Side Panel** (App) và **`/agents` + `/tasks` + `Alt+J` / `Ctrl+K`** (CLI) là trung tâm giám sát Multi-Agent theo thời gian thực.
- Dùng **New Worktree Mode** khi cần cô lập thay đổi code song song.
- Phối hợp **Gemini 4 Neon / Carbon / Claude 5.5** (lập kế hoạch & phản biện) với **Gemini 4 Hydrogen** (thực thi tốc độ cao) hoặc bật sẵn **Orchestrator**.

---

## ⏭️ Bài tiếp theo

**[Bài 5.3: Multi-Agent System là gì? Ma trận Chọn Công cụ Antigravity](lesson-03-what-is-multi-agent.md)** — Hiểu 4 mô hình phối hợp kinh điển và bảng quyết định chính xác khi nào dùng Single Agent, Subagents, `/run-workflow`, `/swarm`, `/boost`, hay `/teamwork`.

---

*📚 Multi-Agent Systems & Orchestration · Google Antigravity: Xây dựng AI Agent, AI App & Vibe Coding*
