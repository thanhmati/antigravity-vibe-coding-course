# 🤖 Section 5 · Multi-Agent Systems & Orchestration

<p align="center">
  <img src="https://img.shields.io/badge/Section-5_of_7-10b981?style=for-the-badge" alt="Section 5" />
  <img src="https://img.shields.io/badge/Lectures-6-blue?style=for-the-badge" alt="6 Lectures" />
  <img src="https://img.shields.io/badge/Duration-~3--3.5_hours-green?style=for-the-badge" alt="~3-3.5 hours" />
  <img src="https://img.shields.io/badge/Level-Advanced-red?style=for-the-badge" alt="Advanced" />
</p>

> **Thiết kế hệ thống nhiều Agent phối hợp giải quyết bài toán phức tạp — Từ Orchestrator, Subagents đến `/swarm`, `/boost`, `/teamwork`, Built-in Browser & `/automation`**

---

## 🎯 Mục tiêu Section

Sau section này, bạn sẽ:

- ✅ Hiểu triết lý **Agent-First** trên toàn hệ sinh thái Google Antigravity (App, CLI, IDE Extensions, Remote Agents)
- ✅ Thành thạo **Ma trận chọn công cụ Multi-Agent**: **Orchestrator** vs **Subagents** vs **`/run-workflow`** vs **`/swarm`** vs **`/boost`** vs **`/teamwork`**
- ✅ Biết định nghĩa **Custom Subagents (`.agents/agents/*.md`)**, quản lý **Context Isolation**, Worktrees và **Permission Bubbling**
- ✅ Thực hành điều phối team bằng **`/swarm`** với **Shared Message Board** và **Cross-model `@verifier`**
- ✅ Sử dụng thành thạo **`/plan /grill-me`**, **`/goal`**, **`/browser`** (Built-in Browser `v2.30.0+`), **`/schedule`**, và **`/automation`**

---

## 🧩 Vấn đề thực tế mà Section này giải quyết

| Vấn đề | Biểu hiện | Giải pháp Antigravity 2026 |
|---|---|---|
| Task quá phức tạp cho 1 Agent | Context window đầy, Agent quên bước trước | Chia việc qua **`/swarm`** hoặc **Subagents** (Context Isolation) |
| Agent làm ẩu, sai thiết kế | Code lung tung, hiểu nhầm yêu cầu | **`/plan /grill-me`** → duyệt Artifact trước khi làm |
| Agent tự viết code rồi tự khen pass | Test giả / bug ẩn trên UI thật | **`@verifier` cross-model** + **`/browser`** Built-in Browser |
| Cần chạy tự động định kỳ kể cả khi tắt app | Phải tự ngồi chạy lại mỗi sáng | **`/automation`** + Sidecars (`sidecar.json`) |

---

## 📚 Lectures

| # | Lecture | Loại | Mô tả | Thời lượng |
|---|---|---|---|---|
| 5.1 | **[Triết lý Agent-First trong Google Antigravity](lesson-01-agent-first.md)** | 📖 Theory | Sự dịch chuyển Chat-first → Agent-first trên App, CLI & Remote Agents. | ~15 phút |
| 5.2 | **[Giao diện Điều phối & Thành phần Multi-Agent](lesson-02-interface-and-components.md)** | 📖 Theory | Overview Panel, Side Panel, Swarm Board, CLI `/agents`, Gemini 4 & Orchestrator. | ~20 phút |
| 5.3 | **[Multi-Agent System & Ma trận Chọn Công cụ](lesson-03-what-is-multi-agent.md)** | 📖 Theory | 4 patterns kinh điển & bảng chọn Orchestrator / Subagents / Workflow / Swarm / Boost / Teamwork. | ~30 phút |
| 5.4 | **[Subagents Spawning & Custom Subagents](lesson-04-subagents-spawning.md)** | 📖 Theory | `invoke_subagent`, `research`/`browser`/`self`, `.agents/agents/*.md`, Worktree, `Alt+J`/`Ctrl+K`. | ~35 phút |
| 5.5 | **[Demo: Multi-Agent Team với `/swarm` (và `/boost`, `/teamwork`)](lesson-05-demo-subagents.md)** | 🎬 Demo | Xây Kanban Board với Shared Message Board, `@verifier` cross-model, và tổng quan `/boost`/`/teamwork`. | ~40 phút |
| 5.6 | **[Demo Slash Commands: `/plan /grill-me`, `/goal`, `/browser`, `/schedule` & `/automation`](lesson-06-demo-slash-commands.md)** | 🎬 Demo | Thực hành các lệnh `/` mạnh nhất, Built-in Browser `v2.30+`, và phân biệt `/schedule` vs `/automation`. | ~45 phút |

---

## 🔑 Key Concepts

```mermaid
graph TD
    U["👤 User\n/plan /grill-me · /goal · /swarm"]
    U --> ORCH["🎯 Orchestrator / Coordinator"]

    ORCH -->|/swarm| SW["🐝 Swarm Shared Board\n@ux-ui · @backend · @frontend · @verifier"]
    ORCH -->|invoke_subagent| SA["🤖 Subagents\nresearch · browser · custom (.md)"]
    ORCH -->|/run-workflow| DW["⚡ Dynamic Workflow\nPython parallel() / pipeline()"]
    ORCH -->|/boost · /teamwork| ADV["🔥 Deep & Long-Horizon\nCritic · Challenger · Auditor"]

    SW --> BRO["🌐 Built-in Browser\n& /browser QA"]
    SA --> BRO

    style U fill:#fbbf24,stroke:#f59e0b,color:#000
    style ORCH fill:#10b981,stroke:#059669,color:#fff
    style SW fill:#3b82f6,stroke:#2563eb,color:#fff
    style SA fill:#8b5cf6,stroke:#7c3aed,color:#fff
    style DW fill:#ec4899,stroke:#db2777,color:#fff
    style ADV fill:#ef4444,stroke:#dc2626,color:#fff
    style BRO fill:#06b6d4,stroke:#0891b2,color:#fff
```

---

## 📋 Prerequisites

- ✅ Hoàn thành **[Section 1–4](../section-04-context-engineering/README.md)** — Đặc biệt Context Engineering
- ✅ Đã cài đặt **Google Antigravity App** (và khuyến khích cài thêm **CLI `agy`**)

---

## 📖 Tài liệu bổ sung

- [Curriculum chi tiết](curriculum.md)

---

<div align="center">

[← Section 4](../section-04-context-engineering/README.md) · [🏠 Home](../../README.md) · [📑 Mục lục](../SUMMARY.md) · [Section 6 →](../section-06-mcp/README.md)

</div>
