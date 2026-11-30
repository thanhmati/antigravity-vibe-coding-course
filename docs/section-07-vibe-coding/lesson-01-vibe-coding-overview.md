# 📘 Bài 7.1 & 7.2: Tổng quan Vibe Coding 2026 & Quy trình 4 Bước Chuẩn Sản Xuất

> **Section 7** · Vibe Coding Dự Án Thực Tế  
> **Thời lượng:** 30-40 phút  
> **Yêu cầu:** Đã hoàn thành Section 1–6

---

## 🎯 Mục tiêu bài học

Sau bài này, bạn sẽ:

- ✅ Hiểu sự tiến hoá từ **Vibe Coding thuần tuý (2025)** sang **Spec-Driven Agentic Engineering (2026)** để tạo ra sản phẩm sạch, bảo mật và bảo trì được
- ✅ Nắm vững **Quy trình 4 bước chuẩn 2026** từ ý tưởng → sản phẩm chạy thật trên Internet
- ✅ Hiểu rõ lộ trình xây dựng **Dự án 1: VibeSpace Studio** cho cả **Non-Developer** (trải nghiệm nhanh) và **Developer** (kiến trúc full-stack production)

---

## 1. Vibe Coding 2026: Từ "Quên code đi" → "Spec-Driven & Harness Engineering"

Đầu năm 2025, Andrej Karpathy đặt tên **Vibe Coding** với câu nói nổi tiếng: *"fully give in to the vibes... forget that the code even exists"*.

Cách làm đó cực kỳ thú vị cho các bản **demo 1 buổi tối**, nhưng khi áp dụng vào sản phẩm thật phục vụ người dùng, cộng đồng phát triển phần mềm đã đúc kết một bài học đắt giá: nếu chỉ "chat theo cảm hứng" mà không có Spec, không có Design System và không có kiểm chứng, dự án rất nhanh rơi vào trạng thái **"vibe slop"** (giao diện chắp vá, sửa chỗ này hỏng chỗ kia, lộ API key).

Năm 2026, **Vibe Coding chuyên nghiệp** đứng trên **3 trụ cột**:

| Trụ cột | Ý nghĩa thực tế cho Non-Dev & Dev | Công cụ trong Antigravity |
|---|---|---|
| **1. Spec-Driven Development (SDD)** | Chốt yêu cầu rõ ràng, không mơ hồ + tiêu chí nghiệm thu kiểm tra được **trước khi code** | `/plan /grill-me`, `PRD.md`, `AGENTS.md`, `PLAN.md` |
| **2. Design-First trong App** | Dựng prototype bấm thử & khoá bảng màu/bố cục **trước khi nhân bản nhiều màn hình** | `/generative_ui`, `DESIGN.md`, Figma/Canva MCP |
| **3. Harness & Eval-Driven Verification** | Mọi tính năng mới đều phải tự vượt qua **3 lớp kiểm chứng** (Static + Test + Live Browser) | `tsc`, Vitest, **Built-in Browser (`/browser`)**, Hooks, `@verifier` |

```mermaid
graph LR
    subgraph "🔴 Vibe Coding Cảm Tính (Dễ gãy)"
        A1["Chat ngẫu hứng"] --> A2["AI đoán & đẻ code"] --> A3["Sửa lỗi vòng lặp vô tận"]
    end

    subgraph "🟢 Spec-Driven Vibe Coding (2026)"
        B1["Bạn (PM / Kiến trúc sư)\nSpec + DESIGN.md + Tiêu chuẩn"] --> B2["Antigravity Agent Team\nCode + Hooks + Sandbox"] --> B3["3-Layer Verification\nTests + Built-in Browser"] --> B4["🚀 Production App"]
    end

    style A3 fill:#fee2e2,stroke:#ef4444,color:#000
    style B1 fill:#fef3c7,stroke:#d97706,color:#000
    style B3 fill:#dcfce7,stroke:#16a34a,color:#000
    style B4 fill:#dbeafe,stroke:#2563eb,color:#000
```

---

## 2. Quy trình 4 bước Vibe Coding chuẩn 2026

Xuyên suốt Section 7, mọi dự án chúng ta làm đều đi đúng theo **4 bước chuẩn hoá** này:

```mermaid
flowchart TD
    B1["1️⃣ Bước 1: Spec & Plan\n/plan /grill-me → PRD + AGENTS.md + ARCHITECTURE.md + PLAN.md"]
    B1 --> B2["2️⃣ Bước 2: Prototype & Design System\n/generative_ui (thử trực tiếp) → Chốt DESIGN.md"]
    B2 --> B3["3️⃣ Bước 3: Build & 3-Layer Verification\nSkills + Subagents / /swarm → tsc + Tests + Built-in Browser"]
    B3 --> B4["4️⃣ Bước 4: Ship, Backend & Remote Ops\nVercel + Node.js/Supabase + MCP + Remote Control"]

    style B1 fill:#fbbf24,stroke:#f59e0b,color:#000
    style B2 fill:#8b5cf6,stroke:#7c3aed,color:#fff
    style B3 fill:#10b981,stroke:#059669,color:#fff
    style B4 fill:#06b6d4,stroke:#0891b2,color:#fff
```

### Bản đồ công cụ cho từng bài học:

| Bước | Nội dung & Công cụ chính | Bài học |
|---|---|---|
| Cài đồ nghề | Marketplace Plugins & Agent Skills (`modern-web-guidance`, `vercel`, `supabase`, `chrome-devtools`) | [Bài 7.3](lesson-03-plugins-and-agent-skills-setup.md) |
| **Bước 1: Spec & Plan** | PRD với EARS + Acceptance Criteria, `AGENTS.md`, `ARCHITECTURE.md`, `PLAN.md` | [Bài 7.4 – 7.5](lesson-02-prd-and-project-planning.md) |
| **Bước 2: Prototype & Design** | `/generative_ui` tạo mockup tương tác + xuất `DESIGN.md` | [Bài 7.6](lesson-04-design-ui-generative-ui.md) |
| **Bước 3: Build & Verify** | React + Vite + TypeScript & 3-Layer Verification + Built-in Browser (`/browser`) | [Bài 7.7](lesson-05-design-to-react-and-verification.md) |
| **Bước 4a: Ship Frontend** | Triển khai lên Production với Vercel Plugin & Live Check | [Bài 7.8](lesson-06-deploy-vercel-production.md) |
| **Bước 4b: Full-Stack & MCP** | Node.js + Supabase Postgres + RLS + Supabase/Hosting MCP + Remote Agents/Control | [Bài 7.9](lesson-07-backend-and-supabase-database.md) · [Bài 7.10](lesson-08-mcp-supabase-hosting-and-remote.md) |
| **Dự án 2 (Thực chiến tổng hợp)** | Game 3D Endless Runner dùng `/swarm` + `@verifier` + `/browser` | [Bài 7.11](lesson-09-game-3d-endless-runner.md) |

---

## 3. Giới thiệu Dự án 1: VibeSpace Studio

**VibeSpace Studio** là một ứng dụng **Ambient Space & Productivity Dashboard** (Trạm tập trung & Âm thanh chữa lành) gồm 5 tính năng cốt lõi:
1. **⏱️ Pomodoro Focus Timer:** Đồng hồ đếm ngược 3 chế độ (Focus 25p, Short Break 5p, Long Break 15p), vòng tiến trình SVG động, âm thanh chime & nhấp nháy tiêu đề tab.
2. **🎵 Ambient Sound Mixer:** Bộ trộn nhiều kênh âm thanh thiên nhiên (Mưa, Lửa trại, Gió, Rừng thông) với thanh âm lượng riêng và Master Mute.
3. **📺 YouTube Music Player Widget:** Phát nhạc Lofi qua YouTube IFrame API từ link YouTube bất kỳ.
4. **📋 Daily Todo List:** Danh sách công việc trong ngày kèm thanh tiến trình %, lưu `localStorage` (và sau này đồng bộ lên Supabase!).
5. **🌅 Scene & Theme Selector:** Chuyển đổi cảnh nền thiên nhiên/quán cà phê/vũ trụ kèm lớp phủ Glassmorphism dịu mắt.

> 💡 **Cho Non-Developer:** Nếu bạn muốn xem ngay thành phẩm chạy thử trước khi bắt tay vào dựng từ đầu, bạn có thể mở thử bản **Instant Preview** trong thư mục [`demo/`](demo/README.md)!

---

## 📝 Tóm tắt bài học

- Vibe Coding hiệu quả năm 2026 kết hợp **Spec-Driven Development** + **Design-First (`/generative_ui` & `DESIGN.md`)** + **3-Layer Verification**.
- Chúng ta sẽ đi từ bản Spec chuẩn cho **VibeSpace Studio** đến sản phẩm chạy thật trên Vercel & Supabase.

---

## ⏭️ Bài tiếp theo

**[Bài 7.3: Cài đặt Plugins & Agent Skills cho dự án](lesson-03-plugins-and-agent-skills-setup.md)** — Chuẩn bị bộ plugin chính hãng từ Antigravity Marketplace trước khi khởi tạo VibeSpace!

---

*📚 Section 7 · Google Antigravity: Xây dựng AI Agent, AI App & Vibe Coding*
