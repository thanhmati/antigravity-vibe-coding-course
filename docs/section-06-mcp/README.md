# 🔌 Section 6 · Model Context Protocol (MCP), Hooks, Plugins & Security

<p align="center">
  <img src="https://img.shields.io/badge/Section-6_of_7-ef4444?style=for-the-badge" alt="Section 6" />
  <img src="https://img.shields.io/badge/Lectures-6-blue?style=for-the-badge" alt="6 Lectures" />
  <img src="https://img.shields.io/badge/Duration-~3--3.5_hours-green?style=for-the-badge" alt="~3-3.5 hours" />
  <img src="https://img.shields.io/badge/Level-Intermediate→Advanced-red?style=for-the-badge" alt="Level" />
</p>

> **Kết nối AI Agents với thế giới bên ngoài — Giao thức MCP/ACP/A2A, Plugins Marketplace, MCP Apps (`ui://`), Lifecycle Hooks & Bảo mật AI Agent**

---

## 🎯 Mục tiêu Section

Sau section này, bạn sẽ:

- ✅ Hiểu **MCP (Model Context Protocol)** cùng bức tranh giao thức AI 2026 (**MCP · ACP · A2A · Agent Skills · `AGENTS.md`**)
- ✅ Nắm vững **Streamable HTTP (`serverUrl`)**, **OAuth 2.0 CIMD/DCR**, và tối ưu token với **Lazy vs Eager MCP Loading**
- ✅ Làm chủ **Workflow Thiết Kế UI & App chuẩn mới** thay thế công cụ cũ: **`/generative_ui` + `DESIGN.md` + Built-in Browser** (và tích hợp **Figma / Canva MCP** nếu cần)
- ✅ Khám phá **Marketplace Plugins**, **MCP Apps (`ui://`)** và **Google Developer Knowledge MCP** (chống model bịa API cũ)
- ✅ Biết viết **Lifecycle Hooks (`hooks.json`)** và phòng thủ **AI Agent Security** (Least Privilege `enabledTools`/`disabledTools`, Sandbox, chống Prompt Injection)
- ✅ Cài đặt và thực hành **GitHub MCP + Google Workspace / Developer Knowledge MCP** qua **4 use cases thực chiến** cho cả Dev & Non-Dev

---

## 📚 Lectures

| # | Lecture | Mô tả | Thời lượng |
|---|---|---|---|
| 6.1 | **[MCP là gì? Kiến trúc, Giao thức AI 2026 & Lazy Loading](lesson-01-what-is-mcp-and-protocols.md)** | Kiến trúc MCP (`stdio` & Streamable HTTP `serverUrl`), OAuth CIMD/DCR, Lazy vs Eager loading, và bản đồ `MCP – ACP – A2A`. | ~30 phút |
| 6.2 | **[Workflow Thiết Kế UI & App: `/generative_ui` + `DESIGN.md` + Built-in Browser](lesson-02-ui-design-workflow.md)** | Quy trình thiết kế giao diện thực chiến ngay trong Antigravity App (hoặc kết hợp Figma/Canva MCP) mà không phụ thuộc tool ngoài. | ~30 phút |
| 6.3 | **[Marketplace Plugins, MCP Apps (`ui://`) & Google Developer Knowledge MCP](lesson-03-marketplace-plugins-and-mcp-apps.md)** | Cài plugin 5 lớp từ Marketplace, dựng UI tương tác trong chat với MCP Apps (SEP-1865), và tra cứu docs chuẩn hãng qua MCP. | ~30 phút |
| 6.4 | **[Lifecycle Hooks (`hooks.json`) & Bảo mật AI Agent](lesson-04-hooks-and-agent-security.md)** | Tự động hoá linter/cổng chặn với `PreToolUse`, `PostToolUse`, `Stop`; Least Privilege (`enabledTools`), bảo vệ secrets & chống Prompt Injection. | ~35 phút |
| 6.5 | **[GitHub MCP & Workspace Config trong Antigravity](lesson-05-github-mcp-setup.md)** | Setup GitHub MCP / Plugin an toàn (OAuth & env secrets), phân biệt global `~/.gemini/config/mcp_config.json` vs `.agents/mcp_config.json`. | ~25 phút |
| 6.6 | **[MCP Demo: 4 Use Cases Thực Tế (Dev & Non-Dev)](lesson-06-mcp-real-world-demos.md)** | 4 kịch bản thực chiến: Quản lý Branch/PR, Triage Issue, Tra cứu Docs thật với Google Developer Knowledge MCP, và Google Workspace cho Non-Dev. | ~35 phút |

---

## 🔑 Key Concepts

```mermaid
graph TD
    PROTO["🌐 Hệ sinh thái Mở 2026 (AAIF)"]
    PROTO --> MCP["🔌 MCP (Agent ↔ Tools/Data)\nstdio · Streamable HTTP · OAuth CIMD"]
    PROTO --> ACP["🖥️ ACP (Editor ↔ Agent)\nagy acp (Zed, JetBrains, Xcode...)"]
    PROTO --> A2A["🤝 A2A (Agent ↔ Agent)\nGiao tiếp liên hệ thống"]

    MCP --> MKT["🛍️ Marketplace Plugins\nGitHub · Supabase · Vercel · Figma · Google Docs"]
    MCP --> GDK["📚 Google Developer Knowledge MCP\nChống hallucinate API cũ"]
    MCP --> APP["🖼️ MCP Apps (ui://)\nUI tương tác ngay trong App"]
    MCP --> SEC["🛡️ Hooks & Least Privilege\nhooks.json · enabledTools · Sandbox"]

    style PROTO fill:#4f46e5,stroke:#4338ca,color:#fff
    style MCP fill:#ef4444,stroke:#dc2626,color:#fff
    style ACP fill:#3b82f6,stroke:#2563eb,color:#fff
    style A2A fill:#8b5cf6,stroke:#7c3aed,color:#fff
    style SEC fill:#10b981,stroke:#059669,color:#fff
```

---

## 📋 Prerequisites

- ✅ Hoàn thành **[Section 1–5](../section-05-multi-agent/README.md)**
- ✅ Tài khoản GitHub (cho Bài 6.5 – 6.6) & Google Antigravity App / CLI

---

<div align="center">

[← Section 5](../section-05-multi-agent/README.md) · [🏠 Home](../../README.md) · [📑 Mục lục](../SUMMARY.md) · [Bắt đầu Bài 6.1 →](lesson-01-what-is-mcp-and-protocols.md)

</div>
