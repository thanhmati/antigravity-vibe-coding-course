# 🎬 Bài 7.7: Chuyển Đổi `DESIGN.md` → React + Vite & 3 Lớp Kiểm Chứng

> **Section 7** · Vibe Coding Dự Án Thực Tế  
> **Thời lượng:** ~45 phút  
> **Loại:** 🎬 Thực hành / Demo  
> **Yêu cầu:** Đã hoàn thành Bài 7.6 (có `AGENTS.md`, `ARCHITECTURE.md`, `docs/DESIGN.md`)

---

## 🎯 Mục tiêu bài học

Sau bài thực hành này, bạn sẽ:

- ✅ Khởi tạo và xây dựng hoàn chỉnh mã nguồn **VibeSpace Studio** bằng **React 19 + Vite + TypeScript + Tailwind CSS v4** từ bản thiết kế `docs/DESIGN.md`
- ✅ Phân biệt rõ bản **Instant Preview (`demo/`)** dành cho Non-Dev mở xem nhanh với bản **React + Vite Production**
- ✅ Chạy trọn vẹn **3 Lớp Kiểm Chứng** (`tsc` + Vitest unit tests + **Built-in Browser `/browser`**) để đảm bảo app chạy mượt không lỗi

---

## 1. Khởi tạo dự án React + Vite & Build từng cột mốc

Để tránh lỗi "Mega-Prompt" (nhồi nhét tất cả trong 1 lần), chúng ta chia việc dựng codebase làm **2 nhịp gọn gàng** (hoặc dùng `/swarm` chia từng widget cho các worker không đụng file nhau!).

### Nhịp 1: Khởi tạo khung dự án + Layout + Pomodoro Timer + Scene Switcher
```text
Đọc @AGENTS.md, @ARCHITECTURE.md, @vibespace-prd.md và @docs/DESIGN.md.
Hãy khởi tạo dự án React + TypeScript + Vite + Tailwind CSS v4 (kèm Vitest + React Testing Library) trong thư mục hiện tại:
1. Xây dựng Zen Layout với Scene & Theme Switcher (4 cảnh nền + URL tuỳ chỉnh).
2. Xây dựng Pomodoro Timer (25/5/15 phút, vòng tiến trình SVG, âm thanh chime + fallback Web Audio API, nhấp nháy tiêu đề tab).
3. Tách pure logic đếm giờ vào `src/hooks/usePomodoro.ts` hoặc `src/utils/timer.ts` và viết unit test Vitest.
4. Chạy `npm run typecheck` và `npm test` đảm bảo pass 100%.
```

### Nhịp 2: Thêm Sound Mixer, Daily Todo List & YouTube Player
```text
Tiếp tục đọc @PLAN.md và @docs/DESIGN.md để hoàn thiện 3 widget còn lại:
1. Ambient Sound Mixer (4-5 kênh âm thanh loop + Master Mute + volume từng kênh, xử lý lỗi graceful nếu audio CDN chậm).
2. Daily Todo List (thêm/tick/xoá, thanh tiến trình %, lưu localStorage và tự động reset khi sang ngày mới theo local timezone).
3. YouTube Lofi Music Player (nhúng YouTube IFrame API, nhận URL video/playlist bất kỳ, thông báo tiếng Việt rõ ràng nếu URL sai).
Viết unit test cho logic parse YouTube ID và logic Daily Todo Reset. Cập nhật trạng thái vào @PLAN.md.
```

> 💡 **Góc cho Non-Developer:** Nếu bạn chỉ muốn xem sản phẩm chạy ngay mà chưa muốn dựng project React, hãy mở thư mục [`demo/`](demo/README.md) của khoá học — đó là bản **HTML/CSS/JS thuần** chạy thẳng chỉ với 1 lệnh `npx serve .`!

---

## 2. Chạy 3 Lớp Kiểm Chứng (Verification Loop) trước khi Deploy

Sau khi Agent báo đã code xong, **đừng tin ngay**! Hãy kích hoạt skill `/verify-vibespace` (hoặc chạy lệnh sau):

```text
Hãy thực hiện kiểm chứng 3 lớp cho VibeSpace Studio:
1. Chạy `npm run typecheck` và `npm run build` để chắc chắn không lỗi biên dịch.
2. Chạy `npm test` và cho tôi xem diff của các file test (xác nhận test kiểm tra logic thật, không mock rỗng).
3. Khởi chạy `npm run dev` và dùng Built-in Browser (/browser) truy cập localhost:
   - Thử bấm Start/Pause Pomodoro, thêm & đánh dấu hoàn thành 1 Todo, đổi cảnh nền.
   - Kiểm tra cả màn hình Desktop (1440px) và Mobile (390px) không bị tràn ngang.
   - Xác nhận Console có 0 lỗi đỏ và đính kèm ảnh chụp màn hình vào báo cáo.
```

### Quan sát trong Built-in Browser:
- Nếu thấy chữ bị đè ở màn hình điện thoại `390px`, bạn chỉ cần bấm **Stop** (hoặc chỉ thẳng vào ảnh chụp) và nhắn: *"Trên màn hình 390px, panel Sound Mixer hơi che mất nút Start. Hãy thu gọn padding trên mobile rồi kiểm tra lại bằng `/browser`."*

---

## 📝 Tóm tắt bài học

- Đã chuyển đổi thành công Spec (`vibespace-prd.md`) + Design (`docs/DESIGN.md`) thành ứng dụng **React 19 + Vite + TypeScript** hoàn chỉnh.
- Áp dụng **3 Lớp Kiểm Chứng** (`typecheck`/`build` → `vitest` → `/browser`) giúp bắt mọi lỗi giao diện và logic trước khi đưa lên mạng.

---

## ⏭️ Bài tiếp theo

**[Bài 7.8: Triển khai Website lên Production với Vercel Plugin](lesson-06-deploy-vercel-production.md)** — Đưa VibeSpace Studio từ `localhost` lên tên miền công khai toàn cầu trong 2 phút!

---

*📚 Section 7 · Google Antigravity: Xây dựng AI Agent, AI App & Vibe Coding*
