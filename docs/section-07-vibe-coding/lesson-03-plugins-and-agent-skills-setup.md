# 📘 Bài 7.3: Cài Đặt Plugins & Agent Skills Cho Dự Án VibeSpace

> **Section 7** · Vibe Coding Dự Án Thực Tế  
> **Thời lượng:** ~25 phút  
> **Yêu cầu:** Đã hoàn thành Bài 7.1 – 7.2

---

## 🎯 Mục tiêu bài học

Sau bài này, bạn sẽ:

- ✅ Cài đặt đúng **4 Marketplace Plugins chính hãng** phục vụ trọn bộ vòng đời VibeSpace (Frontend, Browser QA, Deploy, Backend/DB)
- ✅ Đóng gói **Custom Project Skills (`.agents/skills/`)** theo chuẩn `agentskills.io` để tự động hoá quy trình kiểm chứng dự án
- ✅ Kiểm tra lại trạng thái toàn bộ Skills & Plugins đang kích hoạt trên App / CLI

---

## 1. Bộ 4 Marketplace Plugins cho VibeSpace Studio

Thay vì cài các gói skill cũ rời rạc từ GitHub bên ngoài, Antigravity **Marketplace** hiện đã cung cấp đầy đủ các plugin chính chủ từ Google & Đối tác — cài 1 lần dùng chung giữa **Antigravity App** và **CLI (`agy`)**:

| # | Plugin Marketplace | Nguồn | Vai trò trong dự án VibeSpace |
|---|---|---|---|
| **1** | **`modern-web-guidance-plugin`** | Official Google | Giữ code HTML/CSS/React đúng chuẩn web hiện đại, Accessibility, CWV |
| **2** | **`chrome-devtools-plugin`** | Official Google | Hỗ trợ kiểm tra hiệu năng, a11y, console/network qua `/browser` (nhất là trên CLI) |
| **3** | **`vercel-plugin`** | Partner (`antigravity-plugins-partners`) | Kỹ năng deploy React/Vite/Next.js & kiểm tra cấu hình Vercel Production (Bài 7.8) |
| **4** | **`supabase`** | Partner (`antigravity-plugins-partners`) | Kỹ năng Postgres Best Practices, Auth, RLS, Storage & Supabase MCP (Bài 7.9–7.10) |

### Cách cài nhanh (Chọn 1 trong 2 cách):
- **Cách 1 (Cho Non-Dev — Trực quan trên Antigravity App):** Vào **Customizations > Marketplace** → tìm lần lượt tên 4 plugin trên → bấm **Add**.
- **Cách 2 (Siêu tốc bằng CLI `agy`):**
```bash
agy plugin install modern-web-guidance-plugin
agy plugin install chrome-devtools-plugin
agy plugin install vercel-plugin@antigravity-plugins-partners
agy plugin install supabase@antigravity-plugins-partners

# Kiểm tra danh sách đã cài
agy plugin list
```
*(Mẹo: Khi chưa làm tới Bài 7.8–7.10, bạn có thể tạm tắt `vercel-plugin` và `supabase` trong **Customizations > Installed** để không hiện thông báo đăng nhập OAuth sớm).*

---

## 2. Đóng gói Custom Skill cho quy trình dự án (`.agents/skills/`)

Ngoài plugin từ Marketplace, mỗi dự án chuyên nghiệp nên có **1–2 Skill nội bộ** để đóng gói quy trình lặp lại (như kiểm tra chất lượng trước khi commit).

Hãy nhờ Agent tạo skill `.agents/skills/verify-vibespace/SKILL.md`:
```text
Hãy tạo custom Agent Skill tại .agents/skills/verify-vibespace/SKILL.md để kiểm chứng mọi thay đổi của VibeSpace:
1. Chạy `npm run typecheck` và `npm test`.
2. Đảm bảo không chỉnh sửa làm yếu các assertion trong test cũ.
3. Nếu có sửa UI, khởi chạy dev server và dùng Built-in Browser (/browser) kiểm tra trang chủ ở màn hình 1440px và 390px với 0 lỗi console.
```
Từ giờ, bất cứ lúc nào làm xong một tính năng, bạn chỉ cần gõ **`/verify-vibespace`**!

---

## 📝 Tóm tắt bài học

- Đã cài xong bộ Plugin chính hãng từ **Antigravity Marketplace** (`modern-web-guidance`, `chrome-devtools`, `vercel`, `supabase`).
- Đã đóng gói **Custom Skill `/verify-vibespace`** để đảm bảo chất lượng đồng bộ suốt quá trình Vibe Coding.

---

## ⏭️ Bài tiếp theo

**[Bài 7.4 & 7.5: Tìm hiểu PRD & Lập kế hoạch VibeSpace](lesson-02-prd-and-project-planning.md)** — Viết Executable Spec, chạy `/plan /grill-me` và khởi tạo bộ Context Documents (`AGENTS.md`, `ARCHITECTURE.md`, `PLAN.md`).

---

*📚 Section 7 · Google Antigravity: Xây dựng AI Agent, AI App & Vibe Coding*
