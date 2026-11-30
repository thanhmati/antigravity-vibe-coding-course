# 📘 Bài 7.4 & 7.5: Spec-Driven Development — PRD, Executable Specs & Context Documents cho VibeSpace

> **Section 7** · Vibe Coding Dự Án Thực Tế  
> **Thời lượng:** 40-50 phút  
> **Yêu cầu:** Đã hoàn thành Bài 7.3

---

## 🎯 Mục tiêu bài học

Sau bài này, bạn sẽ:

- ✅ Biết cách viết **PRD chuẩn 2026 (Executable Spec)** kết hợp mẫu câu **EARS** và **Acceptance Criteria** kiểm thử tự động được
- ✅ Biết kết hợp **`/plan /grill-me`** để Agent giúp bạn phát hiện lỗ hổng yêu cầu trước khi code
- ✅ Khởi tạo xong trọn bộ Context Documents cho **VibeSpace**: [`vibespace-prd.md`](vibespace-prd.md), **`AGENTS.md`**, **`ARCHITECTURE.md`**, và **`PLAN.md`**

---

## 1. Từ PRD mô tả chung chung → Executable Spec (Chuẩn SDD 2026)

Trong Vibe Coding truyền thống, PRD thường viết kiểu: *"Cần có bộ đếm Pomodoro và danh sách công việc"*. Khi đưa câu này cho AI, AI sẽ tự suy diễn 10 thứ khác nhau!

Theo chuẩn **Spec-Driven Development (SDD)**, một Spec tốt cần thêm **2 yếu tố biến nó thành "hợp đồng thực thi"**:
1. **Yêu cầu không mơ hồ (EARS Pattern):** *Khi [sự kiện / điều kiện], hệ thống PHẢI [hành vi cụ thể].*  
   *Ví dụ:* *"KHI hết thời gian Focus 25:00, hệ thống PHẢI phát âm thanh chime, đổi tiêu đề tab trình duyệt nhấp nháy và tự động chuyển sang chế độ Short Break (không tự đếm ngược nếu user chưa bấm Start)."*
2. **Acceptance Criteria (Tiêu chí chấp nhận dạng `[ ]`):** Để Agent biết viết Unit Test hoặc mở `/browser` kiểm tra đúng điểm đó!

---

## 2. Bản PRD hoàn chỉnh cho VibeSpace Studio

Khoá học đã chuẩn bị sẵn file PRD đầy đủ tại **[`vibespace-prd.md`](vibespace-prd.md)** gồm 6 phần:
1. **Project Overview:** Không gian tập trung tối giản, tải là dùng ngay (zero-setup ở V1).
2. **Target Audience:** Sinh viên, remote worker, developer, người cần không gian làm việc thư giãn.
3. **Product Principles:** Instant Gratification, Aesthetic Excellence (Glassmorphism), Local-First (V1) → Cloud Sync (V2), Simplicity.
4. **Feature Requirements + Acceptance Criteria:** YouTube Lofi Player, Ambient Sound Mixer (Web Audio / CDN loops), Background Switcher, Pomodoro Timer, Daily Todo List (tự reset theo ngày ở múi giờ local), Zen Layout.
5. **Non-Functional Requirements:** LCP < 1.5s, Responsive (Desktop 1440px & Mobile 390px), 0 memory leak ở Audio loops.
6. **Out of Scope (V1):** Để giữ MVP gọn nhẹ, chưa làm đăng nhập/cloud sync ở V1 (sẽ mở rộng ở Bài 7.9–7.10).

---

## 3. Lập kế hoạch & Bộ Context Documents cho VibeSpace

Trước khi bảo Agent sinh bất kỳ dòng code React nào, hãy tạo một thư mục mới `vibespace-studio/`, mở trong **Antigravity App**, và tạo **bộ 3 file Context Documents**:

### Bước 1: Dùng `/plan /grill-me` kiểm tra lại PRD
Mở chat trong `vibespace-studio/` và chạy:
```text
/plan /grill-me Tôi muốn xây dựng dự án VibeSpace Studio (React 19 + Vite + TypeScript + Tailwind CSS v4) theo đặc tả trong PRD đính kèm. Hãy hỏi tôi tối đa 5 câu để chốt các quyết định kỹ thuật còn mở (ví dụ: thư viện icon, cách xử lý fallback khi YouTube iframe bị chặn hoặc file âm thanh bị lỗi mạng), rồi lập kế hoạch khởi tạo AGENTS.md, ARCHITECTURE.md và PLAN.md.
```

### Bước 2: Khởi tạo `AGENTS.md`, `ARCHITECTURE.md`, `PLAN.md`
Dưới đây là cấu trúc chuẩn để bạn yêu cầu Agent tạo (giữ `AGENTS.md` dưới 150 dòng):

```markdown
# AGENTS.md — VibeSpace Studio

## Overview
- **Project:** VibeSpace Studio (Ambient Space & Productivity Dashboard)
- **Language:** Giao diện người dùng 100% Tiếng Việt; code & comments bằng Tiếng Anh.

## Tech Stack (V1)
- React 19 + TypeScript (strict) + Vite + Tailwind CSS v4 + Lucide Icons
- Testing: Vitest + React Testing Library + Built-in Browser (`/browser`)

## Structure
src/
├── components/   # UI widgets (PomodoroTimer, SoundMixer, TodoWidget, YouTubePlayer, SceneSelector)
├── hooks/        # Custom hooks (usePomodoro, useAudioMixer, useDailyTodos)
├── data/         # Default scenes, sound channels, playlists
└── types/        # TypeScript interfaces

## Rules & Constraints
- Tuân thủ nghiêm ngặt @docs/DESIGN.md về màu sắc, Glassmorphism và spacing.
- Không dùng `any` type; tách pure logic (tính giờ, reset ngày) vào utils/hooks để unit test được.
- Sau khi sửa code PHẢI chạy `npm run typecheck` và `npm test` (không được xoá hoặc nới lỏng assertion của test cũ).
```

> 💡 **Lưu ý cho Non-Developer:** Bạn hoàn toàn không cần tự viết tay mấy file này! Hãy copy `vibespace-prd.md` vào thư mục dự án rồi nhắn: *"Hãy đọc `@vibespace-prd.md` và tự tạo giúp tôi 3 file `AGENTS.md`, `ARCHITECTURE.md`, và `PLAN.md` gọn gàng theo chuẩn khoá học."*

---

## 4. Template Prompt sinh PRD chuẩn SDD cho dự án riêng của bạn

Khi bạn muốn làm sản phẩm riêng (app đặt lịch tiệm nail, CRM mini, app ôn thi...), dùng ngay mẫu này cùng `/plan /grill-me`:

```markdown
/plan /grill-me
Bạn là Product Manager & Systems Architect. Hãy giúp tôi viết bản PRD theo chuẩn Spec-Driven Development cho ứng dụng sau (viết bằng Tiếng Việt, dễ hiểu, có Acceptance Criteria kiểm thử được):

1. Tên ứng dụng: [VD: SmartClinic]
2. Vấn đề cần giải quyết & Người dùng chính: [Mô tả ngắn]
3. Phong cách UI & Bố cục chính: [VD: Sáng sủa, tối giản, Sidebar + Main Dashboard]
4. Các tính năng cốt lõi (kèm hành vi theo mẫu "KHI ... THÌ hệ thống PHẢI ..."):
   - Tính năng 1: ...
   - Tính năng 2: ...
5. Tiêu chí không làm ở V1 (Out of Scope): [VD: Chưa cần thanh toán online ở V1]
```

---

## 📝 Tóm tắt bài học

- Nâng cấp PRD thành **Executable Spec** (có EARS & Acceptance Criteria kiểm thử được) giúp AI Agent không suy diễn sai.
- Dùng **`/plan /grill-me`** để chốt các tình huống biên (ví dụ mất mạng khi tải audio) trước khi viết code.
- Tạo bộ ba **`AGENTS.md` + `ARCHITECTURE.md` + `PLAN.md`** giúp toàn bộ quá trình build ở các bài sau cực kỳ ổn định và tiết kiệm token.

---

## ⏭️ Bài tiếp theo

**[Bài 7.6: Thiết kế UI & `DESIGN.md` cho VibeSpace bằng `/generative_ui`](lesson-04-design-ui-generative-ui.md)** — Dựng prototype giao diện VibeSpace bấm thử trực tiếp trong Antigravity App và chốt `docs/DESIGN.md`!

---

*📚 Section 7 · Google Antigravity: Xây dựng AI Agent, AI App & Vibe Coding*
