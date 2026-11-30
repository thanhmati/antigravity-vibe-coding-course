# 🎬 Bài 7.10: Kết Nối Supabase MCP, Hosting MCP & Remote Agents / Remote Control

> **Section 7** · Vibe Coding Dự Án Thực Tế  
> **Thời lượng:** ~35 phút  
> **Loại:** 🎬 Thực hành / Demo  
> **Yêu cầu:** Đã hoàn thành Bài 7.9

---

## 🎯 Mục tiêu bài học

Sau bài thực hành này, bạn sẽ:

- ✅ Kết nối và sử dụng thành thạo **Supabase MCP** (từ Marketplace plugin `supabase`) theo nguyên tắc **Least Privilege**
- ✅ Kết nối **Hosting MCP** (**Render**, **Railway**, **Netlify**, hoặc **Vercel**) để Agent tự kiểm tra log deploy và biến môi trường
- ✅ Biết cách dùng **Remote Agents** (`antigravity.google.com`) và **Remote Control** để giao việc, duyệt kế hoạch hoặc theo dõi tiến độ dự án ngay trên điện thoại khi đi ra ngoài

---

## 1. Kết nối & Sử dụng Supabase MCP an toàn

Thay vì copy SQL từ Antigravity rồi mở trình duyệt vào Supabase SQL Editor dán chạy đi chạy lại, bạn dùng thẳng **Supabase Plugin / MCP**!

### Bước 1: Kích hoạt & Đăng nhập OAuth
1. Vào **Customizations > Installed** → bật plugin **`supabase`** (hoặc chạy `agy plugin enable supabase`).
2. Bấm **Authenticate** → đăng nhập tài khoản Supabase trên trình duyệt (OAuth tự động).

### Bước 2: Nguyên tắc an toàn khi dùng Supabase MCP
- Với dự án học tập/staging, bạn có thể cho Agent tạo bảng và chạy migration (`apply_migration`, `execute_sql`).
- Với dự án đã có **dữ liệu người dùng thật**, hãy cấu hình trong `mcp_config.json` dùng chế độ **read-only** (`?read_only=true` hoặc `disabledTools: ["execute_sql", "delete_project"]`), hoặc giữ tất cả lệnh thay đổi DB ở mức **`Ask`** để bạn kiểm tra kỹ câu SQL trước khi bấm Allow!

### Thực hành kiểm tra Database sống với VibeSpace V2:
```text
Hãy dùng Supabase MCP:
1. Liệt kê các dự án Supabase của tôi và chọn project `vibespace-v2`.
2. Áp dụng file migration @supabase/migrations/001_vibespace_v2.sql (dừng hỏi tôi duyệt trước khi chạy).
3. Kiểm tra lại danh sách bảng và xác nhận `rowsecurity = true` đã được bật đầy đủ cho `todos` và `focus_sessions`.
```

---

## 2. Kết nối Hosting MCP cho Backend (Render / Railway / Vercel)

Khi triển khai `backend/` Node.js lên **Render** (hoặc **Railway** / **Vercel**):
- **Nếu dùng Railway hoặc Vercel / Netlify:** Cài sẵn plugin chính hãng ngay trên **Marketplace** (`railway`, `vercel-plugin`, `netlify`).
- **Nếu dùng Render:** Bạn có thể cấu hình **Render Hosted MCP** (Streamable HTTP `serverUrl`) trong `~/.gemini/config/mcp_config.json` với `Authorization: Bearer YOUR_RENDER_API_KEY`:
  ```json
  {
    "mcpServers": {
      "render": {
        "serverUrl": "https://mcp.render.com/mcp",
        "headers": {
          "Authorization": "Bearer YOUR_RENDER_API_KEY"
        }
      }
    }
  }
  ```
- **Ứng dụng thực tế cực sướng:** Khi backend vừa deploy bị crash (lỗi `502`), thay vì mở dashboard web mò từng dòng log, bạn chỉ cần nhắn:
  > *"Dùng Render (hoặc Railway) MCP đọc log build và log runtime 50 dòng gần nhất của service `vibespace-api`, tìm nguyên nhân lỗi và đề xuất cách sửa!"*

---

## 3. Làm việc từ xa: Remote Agents & Remote Control

Một tính năng cực kỳ thực tế của Google Antigravity cuối năm 2026 là bạn **không cần ngồi dán mắt vào màn hình máy tính** chờ Agent chạy xong các tác vụ lớn!

| Tính năng | Cách dùng | Khi nào chọn? |
|---|---|---|
| **Remote Agents** *(Pro / Ultra)* | Vào **Projects > + > New Remote Project**, gắn repo GitHub `vibespace-studio` (hoặc mở `antigravity.google.com` trên điện thoại / dùng `agy --remote-agent`) | Bạn đang đi cafe, máy laptop gập lại — Agent vẫn chạy trên cloud của Google, viết code và mở PR lên GitHub cho bạn! |
| **Remote Control** *(App & CLI)* | Bật **Settings > Application > Enable Remote Control** (hoặc `agy remote-control start`) rồi mở `antigravity.google.com` trên điện thoại | Bạn muốn Agent chạy trên **máy tính ở nhà** (vì có sẵn `.env`, database local, Docker) nhưng vẫn xem diff & bấm duyệt lệnh từ điện thoại! |

---

## 📝 Tóm tắt bài học

- **Supabase MCP** + **Hosting MCP (Vercel / Railway / Render)** biến Antigravity thành buồng lái DevOps thống nhất — nhớ luôn bảo vệ DB thật bằng `read_only` / `Ask` / `disabledTools`.
- **Remote Agents** và **Remote Control** giúp bạn quản lý và nghiệm thu dự án từ bất kỳ thiết bị nào qua `antigravity.google.com`.

---

## ⏭️ Bài tiếp theo

**[Bài 7.11: Dự án 2 — Vibe Coding Làm Game 3D Endless Runner (`/swarm` + `/browser`)](lesson-09-game-3d-endless-runner.md)** — Dự án tổng kết cực kỳ thú vị: huy động cả đội ngũ `/swarm` và `@verifier` xây dựng một tựa Game 3D WebGL chạy mượt trong Built-in Browser!

---

*📚 Section 7 · Google Antigravity: Xây dựng AI Agent, AI App & Vibe Coding*
