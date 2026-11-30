# ⚙️ Section 2 · Core Concepts: Models, Permissions, Rules, Skills & Dynamic Workflows

<p align="center">
  <img src="https://img.shields.io/badge/Section-2_of_7-8b5cf6?style=for-the-badge" alt="Section 2" />
  <img src="https://img.shields.io/badge/Lectures-9-blue?style=for-the-badge" alt="9 Lectures" />
  <img src="https://img.shields.io/badge/Duration-~4_hours-green?style=for-the-badge" alt="~4 hours" />
  <img src="https://img.shields.io/badge/Level-Beginner→Intermediate-yellow?style=for-the-badge" alt="Level" />
</p>

> **Từ hiểu bộ não AI → thiết lập rào chắn an toàn → kiểm soát bằng Rules & `/learn` → nâng cấp lên Dynamic Workflows (`/run-workflow`) & chuẩn mở Agent Skills (`agentskills.io`)**

---

## 🎯 Mục tiêu Section

Sau section này, bạn sẽ:

- ✅ Biết cách chọn đúng **Reasoning Model** (**Gemini 4 Neon / Carbon / Hydrogen**, **Claude Sonnet/Opus 5.5**), **Thinking Level** (`Low`–`Extra`), và chế độ **Orchestrator**
- ✅ Làm chủ **Permission Presets** (`Request Review / Default / Auto / Turbo`), quy tắc **`Deny > Ask > Allow`**, và **Terminal Sandbox** để bảo vệ máy an toàn
- ✅ Tạo được ứng dụng & widget tương tác ngay chỉ với **1 câu lệnh** (`/generative_ui` & Built-in Browser)
- ✅ Cấu hình đúng **Rules** (`AGENTS.md`/`GEMINI.md` và `.agents/rules/*.md` với 4 trigger modes) + dùng **`/learn`** biến kinh nghiệm sửa lỗi thành Rule tự động
- ✅ Hiểu sự thay thế của **Legacy Workflows (đã deprecate)** → chuyển sang **Agent Skills (`SKILL.md`)** bằng `/migrate-workflows` và điều phối đa agent bằng **Dynamic Workflows (`/run-workflow`)**
- ✅ Biết cài đặt & dùng **Plugins / Skills từ Marketplace** (`modern-web-guidance-plugin`, `chrome-devtools-plugin`, Google Workspace...)

---

## 📚 Lectures

| # | Lecture | Mô tả | Thời lượng |
|---|---|---|---|
| 2.1 | **[Model trong AI Agent & Orchestrator](lesson-01-models-and-orchestrator.md)** | Deep dive Gemini 4 Neon/Carbon/Hydrogen, Claude 5.5, Thinking Effort (`Low`–`Extra`), các model ngừng 30/11/2026 & cơ chế Orchestrator. | ~25 phút |
| 2.2 | **[Agent Modes, Permissions & Terminal Sandbox](lesson-02-agent-modes-and-permissions.md)** | Permission Presets, quy tắc `Deny > Ask > Allow`, Terminal Sandbox bảo vệ `.env`/`~/.ssh`, và CLI execution modes. | ~25 phút |
| 2.3 | **[Build AI App & Widget với 1 câu lệnh](lesson-03-one-prompt-ai-app.md)** | Thực hành cho cả Non-Dev (`/generative_ui` + Built-in Browser) và Dev (dựng web app chạy thật trong vài phút). | ~25 phút |
| 2.4 | **[Rules trong AI Agent (`AGENTS.md` & `.agents/rules/`)](lesson-04-rules-in-antigravity.md)** | Phân biệt `AGENTS.md` (no frontmatter) và `.agents/rules/*.md` (4 triggers: `always_on`, `model_decision`, `glob`, `manual`), `@[label](path)` & budget 20K tokens. | ~25 phút |
| 2.5 | **[Demo Rules: Trước vs Sau & Lệnh `/learn`](lesson-05-demo-rules-before-after.md)** | So sánh kết quả Trước vs Sau khi có Rules, và dùng `/learn` tạo `learning_proposal.md` tự động. | ~20 phút |
| 2.6 | **[Từ Legacy Workflows sang Dynamic Workflows (`/run-workflow`)](lesson-06-workflows-migration-and-dynamic.md)** | Vì sao Legacy `.agents/workflows/*.md` đã deprecate, lệnh `/migrate-workflows`, và kiến trúc Dynamic Workflows Python. | ~25 phút |
| 2.7 | **[Demo Dynamic Workflows (`/run-workflow`)](lesson-07-dynamic-workflows-demo.md)** | Thực hành `parallel()` và `pipeline()` điều phối nhiều agent kiểm tra code/tài liệu và tổng hợp kết quả theo JSON Schema. | ~25 phút |
| 2.8 | **[Agent Skills là gì? Chuẩn mở `agentskills.io`](lesson-08-agent-skills-standard.md)** | Cấu trúc `<skill>/SKILL.md` + `scripts/`, `examples/`, `resources/`, Progressive Disclosure và cách gọi `/<skill-name>`. | ~25 phút |
| 2.9 | **[Demo Agent Skills & Marketplace Plugins](lesson-09-demo-marketplace-and-skills.md)** | Cài plugin từ Marketplace (`modern-web-guidance-plugin`, Google Workspace, `agy plugin install`) và tự tạo 1 Skill thực tế. | ~25 phút |

---

## 🔑 Key Concepts

```mermaid
graph TD
    CORE["⚙️ Core Concepts 2026"]
    CORE --> M["🧠 Models & Orchestrator\nGemini 4 · Claude 5.5 · Thinking Effort"]
    CORE --> P["🛡️ Permissions & Sandbox\nDeny > Ask > Allow · OS Isolation"]
    CORE --> R["📜 Rules & /learn\nAGENTS.md · 4 Trigger Modes"]
    CORE --> W["🔄 Dynamic Workflows\n/run-workflow (Python parallel/pipeline)"]
    CORE --> S["🧩 Agent Skills (agentskills.io)\nSKILL.md · Marketplace Plugins"]

    style CORE fill:#8b5cf6,stroke:#7c3aed,color:#fff
    style M fill:#3b82f6,stroke:#2563eb,color:#fff
    style P fill:#ef4444,stroke:#dc2626,color:#fff
    style R fill:#f59e0b,stroke:#d97706,color:#000
    style W fill:#10b981,stroke:#059669,color:#fff
    style S fill:#ec4899,stroke:#db2777,color:#fff
```

---

## 📋 Prerequisites

- ✅ Hoàn thành **[Section 1 · Foundation](../section-01-foundation/README.md)**
- ✅ Đã cài đặt **Google Antigravity App** (và khuyến khích cài thêm **CLI `agy`**)

---

<div align="center">

[← Section 1](../section-01-foundation/README.md) · [🏠 Home](../../README.md) · [📑 Mục lục](../SUMMARY.md) · [Bắt đầu Bài 2.1 →](lesson-01-models-and-orchestrator.md)

</div>
