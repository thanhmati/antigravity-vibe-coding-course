# 🎮 Bài 7.11: Dự Án 2 — Vibe Coding Làm Game 3D Endless Runner (`/swarm` + `/browser`)

> **Section 7** · Vibe Coding Dự Án Thực Tế  
> **Thời lượng:** ~50 phút  
> **Loại:** 🎬 Thực hành Tổng hợp  
> **Yêu cầu:** Đã hoàn thành Bài 7.1 – 7.10 (dùng được trên **mọi gói** kể cả Free!)

---

## 🎯 Mục tiêu bài học

Trong bài tổng kết khoá học này, bạn sẽ áp dụng gần như **toàn bộ tinh hoa của Antigravity** (Spec → `/swarm` Shared Message Board → Cross-model `@verifier` → Unit Test → `/browser` kiểm thử 3D WebGL trực quan) để tự tay tạo ra một tựa **Game 3D Endless Runner ("Cyber Dash 3D")** chơi ngay trên trình duyệt:

- ✅ Thiết kế Spec & tách mô-đun sạch sẽ để nhiều worker làm song song không xung đột file
- ✅ Điều phối 4 AI workers trên **`/swarm`**: `@world-gen`, `@player-physics`, `@audio-ui`, và **`@verifier`**
- ✅ Hiểu lý do vì sao **Unit test không bắt được lỗi màn hình đen 3D** — và cách dùng **`/browser`** kiểm tra WebGL canvas, FPS, Console errors & va chạm thực tế!

---

## 1. Thiết kế kiến trúc trước khi thả `/swarm` (Bí quyết không đụng file)

Với các dự án game 3D dùng **Three.js + Vite + TypeScript**, nếu nhồi hết vào một file `main.ts` 1000 dòng, AI sẽ nhanh chóng làm rối code. Chúng ta chia sạch ngay từ đầu thành các module độc lập:

```text
cyber-dash-3d/
├── AGENTS.md                  # Quy tắc chung: Three.js + TS strict + Vite
├── src/
│   ├── engine/
│   │   ├── world.ts           # @world-gen: đường chạy vô tận, ánh sáng, chướng ngại vật, coin
│   │   └── physics.ts         # @player-physics: chuyển 3 làn, nhảy/trượt, AABB collision (pure logic test được!)
│   ├── ui/
│   │   └── hud.ts             # @audio-ui: màn hình Start/Game Over, điểm số, âm thanh Web Audio API
│   └── main.ts                # Coordinator ghép vòng lặp game 60fps
└── tests/
    └── physics.test.ts        # Unit tests cho va chạm & nhảy/chuyển làn
```

---

## 2. Bước 1: Tạo Spec & Khởi tạo khung dự án

Tạo thư mục `cyber-dash-3d`, mở trong **Antigravity App** và tạo khung dự án trước:
```text
/plan Hãy khởi tạo khung dự án Vite + TypeScript + Three.js + Vitest trong thư mục hiện tại kèm file `AGENTS.md` ngắn gọn mô tả cấu trúc 3 module `src/engine/world.ts`, `src/engine/physics.ts`, `src/ui/hud.ts` và hợp đồng giao tiếp (interfaces) trong `src/types/game.ts` để chuẩn bị cho team `/swarm` làm song song.
```
Duyệt kế hoạch xong, bấm **Proceed** để Agent tạo khung dự án sạch sẽ.

---

## 3. Bước 2: Kích hoạt `/swarm` xây dựng song song

Bây giờ, gõ lệnh **`/swarm`** sau đây *(hoạt động trên cả gói Free!)*:

```text
/swarm Hoàn thiện game 3D Endless Runner "Cyber Dash 3D" dựa trên @AGENTS.md và @src/types/game.ts:
1. @world-gen: Lập trình `src/engine/world.ts` dùng Three.js tạo đường chạy 3 làn phong cách Neon Cyber, hiệu ứng bầu trời/sương mù, tái sử dụng (object pooling) các khối chướng ngại vật và đồng xu xoay để đạt 60fps.
2. @player-physics: Lập trình `src/engine/physics.ts` xử lý nhân vật chạy, chuyển 3 làn mượt (phím mũi tên trái/phải hoặc vuốt chạm), nhảy, và kiểm tra va chạm (AABB). Viết unit test đầy đủ trong `tests/physics.test.ts` (không mock rỗng).
3. @audio-ui: Lập trình `src/ui/hud.ts` tạo HUD hiển thị Điểm số, Tốc độ, High Score (lưu localStorage), nút Chơi lại, nút Mute và hiệu ứng âm thanh tổng hợp bằng Web Audio API (không cần file mp3 ngoài!).
4. @verifier: Chạy bằng model khác nếu có; sau khi Coordinator ghép nối xong các module vào `src/main.ts`, hãy review diff chống test giả, chạy `npm run typecheck`, `npm test`, và mở Built-in Browser (`/browser`) chơi thử 10 giây, kiểm tra ảnh chụp màn hình thấy rõ đường chạy 3D + nhân vật + HUD và Console = 0 lỗi đỏ.
```

---

## 4. Bước 3: Kiểm chứng trực quan với `/browser` (Sức mạnh của Visual QA)

Trong lập trình Game / Canvas / 3D WebGL, **unit test pass 100% vẫn có thể ra... một màn hình đen thui** (do quên đèn `DirectionalLight`, camera đặt quay sai hướng, hoặc canvas `height: 0`).

Hãy mở tab **Swarm** (hoặc **Built-in Browser**) quan sát cách `@verifier` thực hiện bài kiểm tra sống:
1. Chạy `npm run typecheck` và `npm test` (đảm bảo toán học va chạm AABB & chuyển làn chính xác).
2. Mở `http://localhost:5173` bằng **`/browser`**.
3. Chụp ảnh màn hình **Start Screen** → bấm nút **Bắt đầu** → bấm thử phím mũi tên trái/phải/lên → chụp ảnh khi đang chạy trong game → kiểm tra xem HUD có che mất tầm nhìn không, ánh sáng 3D có hiển thị rõ ràng không, và **Console logs có 0 lỗi WebGL**!

> 💡 **Mẹo nâng cấp vui cho Non-Dev & Dev:** Sau khi game chạy mượt, bạn có thể thử nói thêm:
> - *"Thêm hiệu ứng tăng tốc dần theo điểm số và đổi màu đường đua mỗi 500 điểm."*
> - *"Thêm nút điều khiển cảm ứng trên màn hình điện thoại và kiểm tra lại ở viewport 390px bằng `/browser`."*

---

## 🎉 Tổng kết Khoá học — Bạn đã làm được gì?

Chúc mừng bạn đã đi trọn vẹn **7 Sections** từ con số 0 đến **Agentic Engineering thực chiến**:
1. **Nền tảng & Hệ sinh thái:** Làm chủ **Google Antigravity** (App, CLI, IDE, SDK, Remote Agents & Control).
2. **Core Concepts:** Chọn đúng Model (**Gemini 4 / Claude 5.5 / Orchestrator**), bảo vệ máy với **Permissions & Terminal Sandbox**, viết **Rules (`AGENTS.md`, `.agents/rules/`)**, dùng **`/learn`**, **Dynamic Workflows (`/run-workflow`)**, và **Agent Skills (`agentskills.io`)**.
3. **Prompt & Context Engineering:** Viết prompt 4 phần + Harness, dùng **`/compact`**, **`/btw`**, **`/context`**, **`@`-mentions**, **Quote (`Cmd/Ctrl+L`)**, và **Knowledge Items**.
4. **Multi-Agent & Extensibility:** Điều phối team qua **`/swarm`**, **`/boost`**, **`/teamwork`**, kết nối **MCP / Plugins Marketplace / MCP Apps / Hooks** và **Bảo mật AI Agent**.
5. **Sản phẩm thật:** Xây dựng và đưa lên Production **VibeSpace Studio** (Full-Stack React + Node.js + Supabase) và **Game 3D Endless Runner**!

---

<div align="center">

[← Bài 7.10](lesson-08-mcp-supabase-hosting-and-remote.md) · [🏠 Về Trang chủ Khoá học](../../README.md) · [📑 Mục lục](../SUMMARY.md)

</div>
