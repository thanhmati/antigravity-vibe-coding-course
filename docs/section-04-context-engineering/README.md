# 🧠 Section 4 · Context Engineering for AI Agents

<p align="center">
  <img src="https://img.shields.io/badge/Section-4_of_7-f59e0b?style=for-the-badge" alt="Section 4" />
  <img src="https://img.shields.io/badge/Lectures-10-blue?style=for-the-badge" alt="10 Lectures" />
  <img src="https://img.shields.io/badge/Duration-~4--5_hours-green?style=for-the-badge" alt="~4-5 hours" />
  <img src="https://img.shields.io/badge/Level-Intermediate→Advanced-orange?style=for-the-badge" alt="Level" />
</p>

> **Giúp AI Agent "Nhớ" & Tối Ưu Token — Kỹ thuật quan trọng nhất khi Vibe Coding**

---

## 🎯 Mục tiêu Section

Sau section này, bạn sẽ:

- ✅ Hiểu **Context Engineering** là gì và tại sao nó quan trọng hơn Prompt Engineering
- ✅ Biết tại sao Agent hay **"quên"** và cách phòng tránh
- ✅ Tạo được **bộ context documents** hoàn chỉnh: AGENTS.md, ARCHITECTURE.md, PLAN.md
- ✅ Nắm kỹ thuật **Summarize Context**, **`/compact [focus]`**, **`/btw`**, **`/context`**, và **Context Quarantine**
- ✅ Làm chủ **Knowledge Items**, **`/learn`**, và **Lazy MCP Loading** để giảm tối đa lượng token đọc thừa và giữ Agent chính xác dài lâu

---

## 🧩 Vấn đề giải quyết

| Vấn đề | Biểu hiện | Giải pháp |
|--------|----------|-----------|
| Agent quên context | Code xung đột, không theo convention | AGENTS.md + ARCHITECTURE.md |
| Token bùng nổ | Agent analyze cả source mỗi lần | Layered Context + Targeted References |
| Mất liên tục giữa phiên | Conversation mới = Agent trống | Handoff Documents + Knowledge Items |
| Context rot | Thông tin cũ, lỗi thời | Context Compaction + Quarantine |

---

## 📚 Lectures

| # | Lecture | Mô tả | Thời lượng |
|---|---------|--------|------------|
| 4.1 | [**Context Engineering là gì?**](lesson-01-what-is-context-engineering.md) | Khác gì Prompt Engineering. 5 trụ cột. | ~35 phút |
| 4.2 | [**Context Window là gì?**](lesson-01-what-is-context-engineering.md#3-tại-sao-agent-hay-quên--hiểu-cơ-chế-context-window) | Giới hạn "RAM" của Agent (128K–1M tokens). | ~20 phút |
| 4.3 | [**5 trụ cột Context Engineering**](lesson-01-what-is-context-engineering.md#4-năm-trụ-cột-của-context-engineering) | Instructions, Tools, Memory, Retrieval, State | ~30 phút |
| 4.4 | [**Token là gì? Tại sao quan trọng?**](lesson-01-what-is-context-engineering.md#5-token-là-gì-tại-sao-quan-trọng) | Chi phí, tốc độ, fixed overhead & dynamic context. | ~20 phút |
| 4.5 | [**Context Documents — Bộ nhớ ngoài**](lesson-02-project-context-documents.md) | AGENTS.md, ARCHITECTURE.md, PLAN.md, DESIGN.md | ~45 phút |
| 4.6 | [**AGENTS.md – File quan trọng nhất**](lesson-02-project-context-documents.md#3-agentsmd--file-quan-trọng-nhất) | Convention (<150 dòng), budget 20K tokens | ~25 phút |
| 4.7 | [**ARCHITECTURE.md – Bản đồ dự án**](lesson-02-project-context-documents.md#4-architecturemd--bản-đồ-dự-án) | Kiến trúc hệ thống & data flow | ~20 phút |
| 4.8 | [**PLAN.md – Trạng thái dự án**](lesson-02-project-context-documents.md#5-planmd--trạng-thái-dự-án) | Task list & priorities | ~15 phút |
| 4.9 | [**Kỹ thuật Summarize Context & `/compact`, `/btw`**](lesson-03-summarize-context-techniques.md) | `/compact [focus]`, `/btw`, `/context`, Handoff, Revert | ~40 phút |
| 4.10 | [**Just-in-Time Context & Knowledge Items (`/learn`)**](lesson-04-just-in-time-context.md) | `@`-mentions, Quote (`Cmd/Ctrl+L`), [Knowledge Items & Lazy MCP](lesson-05-knowledge-items-memory.md) | ~35 phút |

---

## 🔑 Key Concepts

```mermaid
graph TD
    CE["🧠 Context Engineering"]
    CE --> P1["📜 Instructions\nRules, AGENTS.md"]
    CE --> P2["🔧 Tools\nSkills, MCP"]
    CE --> P3["🧠 Memory\nKnowledge Items"]
    CE --> P4["🔍 Retrieval\nJust-in-time loading"]
    CE --> P5["📊 State\nArtifacts, Task tracking"]

    style CE fill:#f59e0b,stroke:#d97706,color:#000
    style P1 fill:#3b82f6,stroke:#2563eb,color:#fff
    style P2 fill:#10b981,stroke:#059669,color:#fff
    style P3 fill:#ec4899,stroke:#db2777,color:#fff
    style P4 fill:#8b5cf6,stroke:#7c3aed,color:#fff
    style P5 fill:#06b6d4,stroke:#0891b2,color:#fff
```

---

## 💰 Hiệu quả Thực tế khi Tối ưu Context

| Kỹ thuật | Tác dụng chính | Tài liệu chi tiết |
|---|---|---|
| `AGENTS.md` (<150 dòng) + `.agents/rules/` | Tránh scan toàn bộ repo mỗi phiên | [Bài 4.2](lesson-02-project-context-documents.md) |
| `ARCHITECTURE.md` + `PLAN.md` | Nắm ngay bản đồ & tiến độ dự án | [Bài 4.2](lesson-02-project-context-documents.md) |
| `/compact [focus]` & `handoff.md` | Nén checkpoint giữ decisions & file paths | [Bài 4.3](lesson-03-summarize-context-techniques.md) |
| `/btw` & Revert (`/rewind`) | Hỏi phụ & sửa hướng không làm bẩn lịch sử chính | [Bài 4.3](lesson-03-summarize-context-techniques.md) |
| `@`-mentions & Quote (`Cmd/Ctrl + L`) | Nạp đúng phần cần sửa thay vì dump cả file | [Bài 4.4](lesson-04-just-in-time-context.md) |
| Knowledge Items, `/learn` & Lazy MCP | Ghi nhớ dài hạn & chống tràn tool schemas | [Bài 4.5](lesson-05-knowledge-items-memory.md) |

---

## 📋 Prerequisites

- ✅ Hoàn thành **Section 1-3** — Foundation, Core Concepts, Prompt Engineering

---

<div align="center">

[← Section 3](../section-03-prompt-engineering/README.md) · [🏠 Home](../../README.md) · [📑 Mục lục](../SUMMARY.md) · [Section 5 →](../section-05-multi-agent/README.md)

</div>
