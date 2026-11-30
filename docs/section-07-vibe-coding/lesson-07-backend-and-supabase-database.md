# 📘 Bài 7.9: Mở Rộng Dự Án VibeSpace Gồm Backend & Database (Node.js + Supabase)

> **Section 7** · Vibe Coding Dự Án Thực Tế  
> **Thời lượng:** ~40 phút  
> **Yêu cầu:** Đã hoàn thành Bài 7.8

---

## 🎯 Mục tiêu bài học

Sau bài này, bạn sẽ:

- ✅ Thiết kế được kiến trúc **VibeSpace V2 (Full-Stack)** nâng cấp từ `localStorage` lên lưu trữ đám mây
- ✅ Hiểu và áp dụng chuẩn **Supabase PostgreSQL + Row Level Security (RLS)** để mỗi người dùng chỉ xem/sửa được dữ liệu của chính mình
- ✅ Xây dựng **Backend API (Node.js / Express + TypeScript + Zod validation)** an toàn và kiểm soát chặt **biến môi trường `.env`** với Terminal Sandbox

---

## 1. Từ V1 (Local-First) lên V2 (Full-Stack Cloud Sync)

Ở V1, mọi công việc Todo và cài đặt cảnh nền chỉ nằm trên `localStorage` của trình duyệt — đổi sang điện thoại hay máy khác là mất. Ở **VibeSpace V2**, chúng ta giữ nguyên trải nghiệm mở lên dùng ngay (Guest mode) và thêm tuỳ chọn **Đăng nhập để đồng bộ Todo, Lịch sử phiên Pomodoro & Thống kê tập trung theo ngày**!

```mermaid
graph LR
    FE["⚛️ Frontend (Vercel)\nReact + Vite + Supabase Auth"] -->|"HTTPS + JWT Token"| BE["⚙️ Backend API (Render / Railway)\nNode.js + Express + Zod"]
    FE -->|"Direct Auth / Realtime"| SB[("🗄️ Supabase PostgreSQL\n+ Row Level Security (RLS)")]
    BE -->|"Service Role (Server-only)"| SB

    style FE fill:#06b6d4,stroke:#0891b2,color:#fff
    style BE fill:#10b981,stroke:#059669,color:#fff
    style SB fill:#3b82f6,stroke:#2563eb,color:#fff
```

---

## 2. Thiết kế Database Schema & Row Level Security (RLS) trên Supabase

Khi làm việc với Supabase, **lỗi bảo mật phổ biến nhất của Vibe Coder là quên bật RLS (Row Level Security)** — khiến bất kỳ ai có Public `anon` key đều đọc sạch bảng dữ liệu của người khác!

Hãy bật plugin **`supabase`** (đã cài ở Bài 7.3) để Agent tự động áp dụng các **Postgres Best Practices**:

### Prompt mẫu thiết kế Schema + RLS an toàn:
```text
/plan Hãy mở rộng @ARCHITECTURE.md cho VibeSpace V2 dùng Supabase PostgreSQL và Node.js Express Backend:
1. Tạo SQL migration trong `supabase/migrations/001_vibespace_v2.sql` gồm 2 bảng:
   - `todos` (`id uuid`, `user_id uuid references auth.users`, `title text`, `completed boolean`, `target_date date`, `created_at timestamptz`)
   - `focus_sessions` (`id uuid`, `user_id uuid references auth.users`, `duration_minutes int`, `mode text`, `completed_at timestamptz`)
2. BẮT BUỘC `ALTER TABLE ... ENABLE ROW LEVEL SECURITY` trên cả 2 bảng và viết RLS policies chặt chẽ (`auth.uid() = user_id` cho SELECT/INSERT/UPDATE/DELETE, đánh index cho `user_id`).
3. Thêm thư mục `backend/` (Node.js + Express + TypeScript + Zod) cung cấp endpoint `GET /api/stats/summary` (xác thực JWT từ Supabase) và `GET /api/health`.
```

---

## 3. Bảo mật `.env` & Secrets khi xây dựng Full-Stack

Khi bắt đầu có **Database URL** và **Supabase Keys**, hãy ghi nhớ **3 quy tắc sống còn**:
1. **Phân biệt `VITE_SUPABASE_ANON_KEY` vs `SUPABASE_SERVICE_ROLE_KEY`:**
   - `ANON_KEY` là key công khai dùng ở Frontend (an toàn *khi và chỉ khi* đã bật **RLS**!).
   - `SERVICE_ROLE_KEY` có quyền vượt qua mọi RLS — **TUYỆT ĐỐI chỉ đặt ở Backend `.env`**, không bao giờ để trong code Frontend `src/` hay file `.env` có tiền tố `VITE_`.
2. **Kiểm tra `.gitignore`:** Đảm bảo `.env`, `.env.local`, `.env.production` đều nằm trong `.gitignore`; chỉ commit file `.env.example` (chứa tên biến rỗng).
3. **Cách Antigravity Sandbox bảo vệ bạn:** Với chế độ **Default** hoặc **Auto**, lệnh chạy trong Terminal Sandbox mặc định bị chặn đọc `.env` — nếu Agent cần kiểm tra kết nối thật ở backend, hãy tạo test với database test/mock hoặc chỉ cấp phép rõ ràng khi bạn chủ động kiểm soát.

---

## 4. Kiểm thử Backend API trước khi nối MCP & Deploy

Yêu cầu Agent viết Unit + Integration Tests cho Backend bằng **Vitest + Supertest**:
- Kiểm tra trường hợp **không gửi JWT token** → trả về `401 Unauthorized` (không được trả `200`).
- Kiểm tra input sai định dạng (ví dụ `duration_minutes: -5`) → Zod chặn và trả `400 Bad Request`.
- Chạy `npm test` ở cả `backend/` và `frontend/`.

---

## 📝 Tóm tắt bài học

- Đã thiết kế kiến trúc **VibeSpace V2** với **Supabase PostgreSQL + RLS** và **Node.js + Express + Zod** backend.
- Nắm vững nguyên tắc tách `ANON_KEY` (Frontend + RLS) và `SERVICE_ROLE_KEY` (Backend-only) để không bao giờ lộ dữ liệu người dùng.

---

## ⏭️ Bài tiếp theo

**[Bài 7.10: Kết nối Supabase MCP, Hosting MCP & Remote Agents / Remote Control](lesson-08-mcp-supabase-hosting-and-remote.md)** — Thao tác trực tiếp với Database & Hosting qua MCP an toàn, và điều khiển dự án từ xa bằng Remote Agents & Remote Control!

---

*📚 Section 7 · Google Antigravity: Xây dựng AI Agent, AI App & Vibe Coding*
