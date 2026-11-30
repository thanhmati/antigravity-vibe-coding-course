# 🎬 Bài 2.9: Demo Agent Skills & Marketplace Plugins

> **Section:** Section 2 · Core Concepts  
> **Thời lượng:** ~25 phút  
> **Loại:** 🎬 Thực hành / Demo  
> **Yêu cầu:** Đã hoàn thành Bài 2.8

---

## 🎯 Mục tiêu bài học

Sau bài thực hành này, bạn sẽ:

- ✅ Biết cách tìm, kiểm tra và cài đặt **Plugins & Skills chính thức từ Antigravity Marketplace** (trên App và bằng CLI `agy plugin`)
- ✅ Biết các Plugin/Skills "phải có" cho **Non-Developer** (Google Docs/Sheets/Slides/Drive, Notion, Canva...) và **Developer** (Modern Web Guidance, Chrome DevTools, Vercel, Supabase...)
- ✅ Tự tay tạo và chạy thử một **Custom Agent Skill** ngay trong dự án của bạn

---

## 1. Antigravity Marketplace: Kho Skills & Plugins chính hãng

Thay vì phải lên mạng tìm từng lệnh cài thủ công thiếu kiểm chứng, Google Antigravity tích hợp sẵn **Marketplace** gồm 2 kênh:
- **Official Google Plugins (`antigravity-plugins-official`):** Chrome DevTools, Modern Web Guidance, Firebase, Dart & Flutter, Gemini API, Google Developer Knowledge, Google Docs/Sheets/Slides/Drive/Gmail/Calendar...
- **Partner Plugins (`antigravity-plugins-partners`):** Vercel, Supabase, Figma, Canva, Notion, Linear, Stripe, Context7, Cloudflare, Railway, Netlify, Sentry...

> 💡 **Lưu ý về Plugin vs Skill:** Một **Plugin** là một gói đóng gói đầy đủ tối đa 5 thành phần: **Skills + MCP Servers + Custom Agents + Rules + Lifecycle Hooks**. Khi cài 1 plugin từ Marketplace, bạn nhận được toàn bộ bộ kỹ năng chuẩn hãng và đồng bộ tự động giữa Antigravity App và CLI!

### Cách 1: Cài bằng 1 click trên Antigravity App
1. Ở thanh bên trái, chọn **Customizations** → tab **Marketplace**.
2. Tìm tên plugin bạn cần (ví dụ `Modern Web Guidance` hoặc `Google Docs`).
3. Bấm vào thẻ plugin để xem trước các **Starter Prompts**, **Skills**, **Rules** bên trong → bấm **Add** (nếu cần đăng nhập OAuth như Google Workspace hay Figma, App sẽ mở trình duyệt xác thực).

### Cách 2: Cài siêu tốc qua Antigravity CLI (`agy plugin`)
```bash
# Cài plugin chính thức của Google (mặc định @antigravity-plugins-official)
agy plugin install modern-web-guidance-plugin
agy plugin install chrome-devtools-plugin

# Cài plugin đối tác (@antigravity-plugins-partners)
agy plugin install vercel-plugin@antigravity-plugins-partners
agy plugin install supabase@antigravity-plugins-partners

# Xem các plugin & skill đã cài dưới dạng JSON
agy plugin list --json
```
*(Nếu bạn trước đây từng dùng Claude Code hoặc Gemini CLI, chỉ cần chạy `agy plugin import claude` hoặc `agy plugin import gemini` để mang toàn bộ sang Antigravity).*

---

## 2. Thực hành 1: Dùng Skill có sẵn từ Marketplace (`modern-web-guidance-plugin`)

Sau khi cài **`Modern Web Guidance`** từ Marketplace:
1. Mở lại thư mục `antigravity-playground` của bạn.
2. Gõ prompt:
   ```text
   Hãy kiểm tra file index.html hiện tại dựa trên kỹ năng Modern Web Guidance: đánh giá Accessibility (ARIA, focus, độ tương phản), hiệu năng tải trang, và đề xuất nâng cấp theo chuẩn HTML/CSS hiện đại (như dialog/popover API nếu phù hợp) rồi sửa lại cho chuẩn.
   ```
3. **Quan sát:** Agent tự nhận diện và đọc file `SKILL.md` của plugin `modern-web-guidance-plugin` (Progressive Disclosure), áp dụng đúng các best practice web mới nhất năm 2026 thay vì dùng code lỗi thời từ dữ liệu huấn luyện cũ!

---

## 3. Thực hành 2: Tự tạo Custom Skill đầu tiên của bạn

Hãy tạo một Skill thực chiến hữu ích cho cả Non-Dev và Dev: **`/project-audit`** (Kiểm tra nhanh chất lượng dự án / thư mục).

### Bước 1: Tạo thư mục & file `.agents/skills/project-audit/SKILL.md`
Bạn có thể tự tạo file hoặc nhờ chính Agent tạo giúp bằng prompt:
```text
Hãy tạo giúp tôi một custom Agent Skill đặt tại .agents/skills/project-audit/SKILL.md theo chuẩn agentskills.io.
Skill này hướng dẫn Agent khi được gọi bằng /project-audit phải:
1. Liệt kê cấu trúc thư mục hiện tại (bỏ qua node_modules và .git).
2. Kiểm tra xem đã có file AGENTS.md, README.md và .gitignore chưa.
3. Kiểm tra xem có file nào nghi chứa mật khẩu/API key bị lộ (như .env chưa được ignore) không.
4. Xuất báo cáo ngắn gọn gồm: Điểm mạnh, Cảnh báo rủi ro, và 3 việc nên làm tiếp theo bằng Tiếng Việt.
```

### Bước 2: Gọi Skill bằng Slash Command!
Mở một cuộc trò chuyện mới (để chắc chắn Agent không dựa vào trí nhớ chat cũ) và gõ đúng 1 lệnh:
```text
/project-audit
```
Agent lập tức nạp `.agents/skills/project-audit/SKILL.md` và thực hiện chuẩn xác từng bước từ 1 đến 4!

---

## 📝 Tóm tắt bài học

- **Antigravity Marketplace** cung cấp hàng loạt Plugin & Skill chính hãng từ Google và đối tác, cài bằng 1 click hoặc `agy plugin install`.
- Bạn có thể tự đóng gói quy trình lặp lại của cá nhân/doanh nghiệp vào `.agents/skills/<tên>/SKILL.md` và gọi bất cứ lúc nào bằng **`/<tên>`**.

---

## ⏭️ Section tiếp theo

**[Section 3 · Prompt Engineering for AI Agents →](../section-03-prompt-engineering/README.md)** — Học cách viết câu lệnh sắc bén cho AI Agent, tránh các lỗi sai kinh điển, nhận diện bẫy Prompt Injection và kiểm chứng 3 lớp.

---

*📚 Section 2 · Core Concepts · Google Antigravity: Xây dựng AI Agent, AI App & Vibe Coding*
