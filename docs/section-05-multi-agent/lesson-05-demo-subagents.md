# 🎬 Bài 5.5: Demo Multi-Agent Team Thực Chiến với `/swarm` (và `/boost`, `/teamwork`)

> **Section:** Multi-Agent Systems & Orchestration — Hệ thống nhiều Agent phối hợp  
> **Thời lượng:** 40-45 phút  
> **Loại:** 🎬 Thực hành / Demo  
> **Yêu cầu:** Đã hoàn thành Bài 5.4

---

## 🎯 Mục tiêu bài học

Sau bài thực hành này, bạn sẽ:

- ✅ Hiểu vì sao **`/swarm`** là cơ chế chuẩn mực nhất của Antigravity để một đội ngũ AI (Design, Backend, Frontend, **`@verifier`**) **trao đổi công khai trên Shared Message Board** và **phản biện chéo**
- ✅ Tự tay chạy được demo xây dựng **Kanban Board** bằng `/swarm` (trên **mọi gói** kể cả Free!) và theo dõi qua **Swarm Pane** (*Board · Members · Graph*)
- ✅ Biết cách dùng **Cross-model `@verifier`** để tránh tình trạng Agent "tự làm tự chấm" (CodeX-Verify pattern)
- ✅ Nắm cách hoạt động của **`/boost`** (chuyên trị bug khó) và **`/teamwork`** (dự án dài ngày nhiều milestone với Integrity Modes)

---

## 1. Tại sao chọn `/swarm` cho kịch bản "AI Software Team"?

Trong cơ chế `invoke_subagent` thuần tuý, các subagent chỉ báo cáo riêng lẻ về cho Parent Agent — chúng **không tự nói chuyện trực tiếp với nhau**. Nếu bạn muốn Frontend, Backend và Tester tự trao đổi thiết kế API, báo lỗi qua lại và kiểm chứng chéo trước khi trình bạn xem, **`/swarm`** sinh ra cho đúng bài toán đó!

### 4 điểm độc đáo của `/swarm` (có mặt trên tất cả các gói):
1. **Shared Message Board (Bảng tin chung):** Mọi bản giao việc (brief), câu hỏi, tóm tắt diff và kết quả test đều đăng công khai bằng `@tên`, `@nhóm`, hoặc `@all`.
2. **Worker rảnh tự ngủ (0 tốn token):** Khi `@verifier` đang chờ `@backend` và `@frontend` code xong, nó tự chuyển trạng thái `Waiting` (không tiêu tốn token) và tự thức dậy ngay khi được `@mention`.
3. **Có sẵn `@monitor`:** Tự động giám sát — nếu cả team bỗng dưng im lặng trước khi xong việc, `@monitor` tự đánh thức đúng thành viên bị tắc.
4. **Cross-model Verification:** Bạn có thể yêu cầu chạy `@verifier` bằng một model khác với model code (ví dụ worker dùng `Gemini 4 Hydrogen`, còn `@verifier` dùng `Gemini 4 Neon` hoặc `Claude Sonnet 5.5`) để tránh "vừa đá bóng vừa thổi còi".

---

## 2. Thực hành từng bước: Xây dựng Kanban Board với `/swarm`

### Bước 1: Kích hoạt `/swarm`
Tạo thư mục mới `kanban-swarm-demo`, mở trong Antigravity App và gõ lệnh sau *(lưu ý: chọn đúng tệp riêng cho từng worker để không sửa đè lên nhau)*:

```text
/swarm Xây dựng ứng dụng Kanban Board mini trong thư mục hiện tại theo cấu trúc sau:
1. @ux-ui: Tạo file docs/DESIGN.md mô tả Design System tối giản (bảng màu HSL, hỗ trợ Dark/Light, layout 3 cột Todo / In Progress / Done).
2. @backend: Tạo thư mục backend/ (Node.js + Express + TypeScript, lưu in-memory) cung cấp REST API GET/POST/PUT/DELETE cho /api/tasks và viết unit test API.
3. @frontend: Tạo thư mục frontend/ (React + Vite + TypeScript) đọc chuẩn từ docs/DESIGN.md và kết nối với API ở backend/ (hỗ trợ tạo thẻ, chuyển cột).
4. @verifier: Chạy bằng một model khác với các worker nếu có thể; kiểm tra diff không có assert giả, chạy toàn bộ unit test của backend/frontend và mở /browser xác nhận giao diện chạy mượt không lỗi console.
```

> 💡 **Gợi ý cho Non-Developer:** Nếu bạn chỉ muốn làm trang web tĩnh không cần tách backend/frontend, bạn vẫn có thể dùng `/swarm` cho nội dung! Ví dụ: `/swarm Tạo bộ tài liệu ra mắt sản phẩm gồm @copywriter viết landing page landing.html, @faq-writer viết hỏi đáp faq.md, và @verifier kiểm tra chính tả, link và giao diện bằng /browser.`

### Bước 2: Mở Swarm Pane theo dõi trực tiếp
Ngay sau khi gửi lệnh, Coordinator sẽ chia việc cho từng thành viên và kết thúc câu trả lời bằng liên kết **"Open the Swarm UI"** (trên CLI: gõ `/swarm board` hoặc nhấn `Alt + S`).

```mermaid
graph TD
    C["🎯 Coordinator\n(Chia việc & giữ quyền sở hữu file)"]
    C -->|Brief công khai| UI["🎨 @ux-ui\n(docs/DESIGN.md)"]
    C -->|Brief công khai| BE["⚙️ @backend\n(backend/)"]
    C -->|Brief công khai| FE["💻 @frontend\n(frontend/)"]
    C -->|Chờ nghiệm thu| V["🛡️ @verifier\n(Review diff + Test + /browser)"]
    C -.->|Đánh thức nếu kẹt| MON["👀 @monitor"]

    UI -->|"@frontend, @all: Xong DESIGN.md"| Board[("📋 Shared Message Board")]
    BE -->|"@frontend, @verifier: Xong API spec"| Board
    FE -->|"@verifier: Xong UI, mời kiểm tra"| Board
    V -->|"@backend: Lỗi 500 thiếu trường assignee khi POST"| Board
    BE -->|"@verifier: Đã fix + pass test"| Board
    V -->|"@coordinator: Tất cả pass thật ✅"| Board

    style C fill:#10b981,stroke:#059669,color:#fff
    style V fill:#ef4444,stroke:#dc2626,color:#fff
    style Board fill:#fef3c7,stroke:#d97706,color:#000
```

Ở Side Panel, bạn sẽ thấy **3 tab cực trực quan**:
- **Board:** Dòng tin nhắn thời gian thực giữa `@ux-ui`, `@backend`, `@frontend` và `@verifier` (có thể lọc theo từng thành viên).
- **Members:** Ai đang `Active`, ai đang `Waiting` (ngủ 0 tốn token), và model từng người đang chạy. Bấm vào bất kỳ thành viên nào để xem riêng hội thoại của nó hoặc nhắn chỉ thị riêng.
- **Graph:** Sơ đồ mạng lưới ai `@mention` ai kèm nút tua lại (**Replay**) từ tin nhắn đầu tiên!

### Bước 3: Quan sát chu trình Phản biện & Tự sửa lỗi trên Board
1. `@ux-ui` hoàn tất `docs/DESIGN.md` và nhắn `@frontend`.
2. `@backend` hoàn tất API và nhắn `@frontend` + `@verifier`.
3. Khi `@frontend` xong, `@verifier` tỉnh dậy: nó **đọc diff** (đảm bảo không có test bị xoá bớt điều kiện), **chạy test thật**, và chạy **`/browser`**!
4. Nếu phát hiện lỗi (ví dụ API trả về `500` khi thiếu trường `assignee`), `@verifier` đăng lỗi thẳng lên Board gắn thẻ `@backend` → `@backend` tự tỉnh dậy sửa, chạy lại test → `@verifier` kiểm tra lại lần cuối rồi mới báo `@coordinator` hoàn thành!

---

## 3. Giới thiệu `/boost` và `/teamwork` (Gói trả phí)

Ngoài `/swarm`, khi nâng cấp lên gói trả phí (Google AI Pro / Ultra), bạn có thêm 2 "vũ khí hạng nặng":

### 3.1 `/boost` — Chuyên trị Bug khó, Race Condition & Thuật toán
- **Khác gì `/swarm`?** `/swarm` dùng cho việc **rộng** (nhiều file song song). `/boost` dùng cho việc **sâu & khó** (1 lỗi đồng bộ phức tạp, tối ưu thuật toán).
- **Cơ chế 3 pha:** `Orchestrator` giao cho `DeepCoder` / `DeepInvestigator` → Worker 1 viết giải pháp đầu tiên + test → **Improvement Workers** chủ động tìm cách **bẻ gãy (challenge)** lời giải đó, sửa và test lại nhiều vòng → Orchestrator kiểm tra độc lập trước khi trả lời bạn.

### 3.2 `/teamwork` — Dự án nhiều ngày, nhiều Milestone
Dành cho dự án lớn (như migrate cả hệ thống, xây simulator, nghiên cứu chuyên sâu):
- **Phase 1 (Scoping Interview):** Phỏng vấn làm rõ mục tiêu, tiêu chí nghiệm thu, và chọn **Integrity Mode** (`development` / `demo` / `benchmark` — mức `benchmark` cấm hoàn toàn việc copy logic hay gian lận đọc test).
- **Phase 2 (Autonomous Milestones):** `Sentinel` và `Project Orchestrator` điều phối `Explorers` & `Workers` trong thư mục riêng `~/teamwork_projects/{PROJECT_NAME}` với quyền sở hữu file độc quyền và **4 cổng kiểm duyệt độc lập**:
  - **`Critic`** (review logic & code style)
  - **`Challenger`** (viết test cực đoan phá vỡ hệ thống)
  - **`Auditor`** (đối chiếu bằng chứng chạy lệnh thật, chống test giả)
  - **`Success Auditor`** (nghiệm thu cuối cùng toàn hệ thống).

---

## 📝 Tóm tắt bài học

- **`/swarm`** là công cụ chuẩn mực nhất để điều phối một nhóm AI Agents giao tiếp công khai trên **Shared Message Board** kèm **`@verifier`** phản biện chéo (có trên cả gói Free).
- **`/boost`** dùng vòng lặp *thử → phá → sửa → kiểm* cho bài toán siêu khó.
- **`/teamwork`** quản trị dự án dài ngày qua các cổng kiểm duyệt nghiêm ngặt (`Critic`, `Challenger`, `Auditor`, `Success Auditor`).

---

## ⏭️ Bài tiếp theo

**[Bài 5.6: Demo Slash Commands Thực Chiến: `/plan /grill-me`, `/goal`, `/browser`, `/schedule` & `/automation`](lesson-06-demo-slash-commands.md)** — Làm chủ toàn bộ các lệnh `/` quyền lực nhất trong Antigravity App & CLI.

---

*📚 Multi-Agent Systems & Orchestration · Google Antigravity: Xây dựng AI Agent, AI App & Vibe Coding*
