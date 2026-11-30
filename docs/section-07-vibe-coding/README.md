# 🎨 Section 7 · Vibe Coding Dự Án Thực Tế — Từ Ý Tưởng Đến Sản Phẩm

<p align="center">
  <img src="https://img.shields.io/badge/Section-7_of_7-06b6d4?style=for-the-badge" alt="Section 7" />
  <img src="https://img.shields.io/badge/Lectures-11-blue?style=for-the-badge" alt="11 Lectures" />
  <img src="https://img.shields.io/badge/Duration-~6--8_hours-green?style=for-the-badge" alt="~6-8 hours" />
  <img src="https://img.shields.io/badge/Level-Intermediate→Advanced-red?style=for-the-badge" alt="Level" />
</p>

> **Áp dụng toàn bộ kiến thức (Spec-Driven Development, Harness Engineering, `/generative_ui`, Built-in Browser, `/swarm`, Marketplace Plugins & MCP) để build hoàn chỉnh VibeSpace Studio và Game 3D Endless Runner**

---

## 🎯 Mục tiêu Section

Sau section này, bạn sẽ:

- ✅ Hiểu bước tiến **Vibe Coding 2026 → Spec-Driven Agentic Engineering** để tránh "vibe slop" (code rối, lỗi ngầm)
- ✅ Thành thạo **Quy trình 4 bước chuẩn 2026**: *Executable Spec (`/plan /grill-me`) → `/generative_ui` & `DESIGN.md` → Build & 3-Layer Verification → Ship & Remote Operations*
- ✅ Biết cài đặt **Marketplace Plugins & Agent Skills** (`modern-web-guidance-plugin`, `vercel-plugin`, `supabase`, `chrome-devtools-plugin`)
- ✅ Build và Deploy hoàn chỉnh dự án **VibeSpace Studio** (Frontend React + Vite → Vercel Production → Backend Node.js + Supabase Postgres & RLS)
- ✅ Kết nối **Supabase MCP & Hosting MCP** và vận hành dự án từ xa qua **Remote Agents / Remote Control**
- ✅ Tự tay xây dựng **Dự án 2: Game 3D Endless Runner** bằng **`/swarm`** + **`@verifier`** + **`/browser`**

---

## 📚 Lectures

| # | Lecture | Mô tả |
|---|---|---|
| 7.1 | [**Tổng quan Vibe Coding 2026 & Giới thiệu dự án VibeSpace**](lesson-01-vibe-coding-overview.md) | Từ Vibe Coding thuần tuý → Spec-Driven Development & Harness Engineering; giới thiệu VibeSpace Studio. |
| 7.2 | [**Quy trình 4 bước Vibe Coding chuẩn 2026**](lesson-01-vibe-coding-overview.md#2-quy-trình-4-bước-vibe-coding-chuẩn-2026) | Spec & Plan → `/generative_ui` & `DESIGN.md` → Build & 3-Layer Verification → Ship & Automate. |
| 7.3 | [**Cài đặt Plugins & Agent Skills cho dự án**](lesson-03-plugins-and-agent-skills-setup.md) | Dùng Antigravity Marketplace & `agy plugin install` cài bộ kỹ năng chuẩn hãng và custom skill cho dự án. |
| 7.4 | [**Tìm hiểu về PRD & Executable Specs (EARS + Acceptance Criteria)**](lesson-02-prd-and-project-planning.md) | Nâng cấp PRD thành hợp đồng kiểm thử được kết hợp `/plan /grill-me`. |
| 7.5 | [**Lập kế hoạch dự án VibeSpace (PRD, `AGENTS.md`, `ARCHITECTURE.md`, `PLAN.md`)**](lesson-02-prd-and-project-planning.md#3-lập-kế-hoạch--bộ-context-documents-cho-vibespace) | Khởi tạo trọn bộ Context Documents & rào chắn an toàn trước khi code. |
| 7.6 | [**Thiết kế UI & `DESIGN.md` cho VibeSpace bằng `/generative_ui`**](lesson-04-design-ui-generative-ui.md) | Dựng prototype bấm thử ngay trong Side Panel và xuất `DESIGN.md` làm Design System chuẩn. |
| 7.7 | [**Chuyển đổi `DESIGN.md` → React + Vite & 3 Lớp Kiểm Chứng**](lesson-05-design-to-react-and-verification.md) | Build app React + TypeScript chạy localhost (kèm bản mở nhanh `demo/` cho Non-Dev) và kiểm chứng với Built-in Browser. |
| 7.8 | [**Triển khai website lên Production với Vercel Plugin**](lesson-06-deploy-vercel-production.md) | Deploy ứng dụng lên Vercel và kiểm thử URL Production bằng `/browser`. |
| 7.9 | [**Mở rộng dự án VibeSpace gồm Backend & Database (Node.js + Supabase)**](lesson-07-backend-and-supabase-database.md) | Thiết kế API, PostgreSQL schema, Row Level Security (RLS) và bảo vệ biến môi trường `.env`. |
| 7.10 | [**Kết nối Supabase MCP, Hosting MCP & Remote Agents / Remote Control**](lesson-08-mcp-supabase-hosting-and-remote.md) | Thao tác DB/Deploy an toàn qua MCP (Least Privilege) và điều khiển tác vụ từ xa qua điện thoại/cloud. |
| 7.11 | [**Vibe Coding Làm Game 3D Endless Runner — Dự án 2 (`/swarm` + `/browser`)**](lesson-09-game-3d-endless-runner.md) | Dùng `/swarm` điều phối `@world-gen`, `@player-physics`, `@audio-ui`, `@verifier` và kiểm thử WebGL bằng `/browser`. |

---

## 📂 Lưu ý về thư mục `demo/`

Trong thư mục [`demo/`](demo/README.md) có sẵn **bản Mini Instant Preview (HTML/CSS/JS thuần)** của VibeSpace để học viên (đặc biệt là **Non-Developer**) có thể mở xem chạy ngay trên trình duyệt mà không cần cài Node/build. Bản **React + Vite + Node.js + Supabase** đầy đủ được hướng dẫn dựng từng bước từ Bài 7.5 đến Bài 7.10.

---

## 🔑 Key Concepts

```mermaid
graph TD
    PRD["📋 Executable Spec & PRD\n(/plan /grill-me + AGENTS.md)"] --> UI["✨ /generative_ui & DESIGN.md\nPrototype + Design System"]
    UI --> CODE["⚛️ React + Vite + TS\n(3-Layer Verification + /browser)"]
    CODE --> DEPLOY["🚀 Deploy Production\n(Vercel Plugin)"]
    DEPLOY --> FULL["🗄️ Full-stack & MCP\n(Node.js + Supabase + Remote Control)"]
    FULL --> GAME["🎮 Dự án 2: Game 3D\n(/swarm + @verifier + /browser)"]

    style PRD fill:#fbbf24,stroke:#f59e0b,color:#000
    style UI fill:#8b5cf6,stroke:#7c3aed,color:#fff
    style CODE fill:#10b981,stroke:#059669,color:#fff
    style DEPLOY fill:#06b6d4,stroke:#0891b2,color:#fff
    style FULL fill:#ef4444,stroke:#dc2626,color:#fff
    style GAME fill:#22c55e,stroke:#16a34a,color:#fff
```

---

## 📋 Prerequisites

- ✅ Hoàn thành **[Section 1–6](../section-06-mcp/README.md)**
- ✅ Đã cài đặt **Antigravity App** (khuyến khích kèm **CLI `agy`**) và có tài khoản **GitHub**

---

<div align="center">

[← Section 6](../section-06-mcp/README.md) · [🏠 Home](../../README.md) · [📑 Mục lục](../SUMMARY.md) · [Bắt đầu Bài 7.1 →](lesson-01-vibe-coding-overview.md)

</div>
