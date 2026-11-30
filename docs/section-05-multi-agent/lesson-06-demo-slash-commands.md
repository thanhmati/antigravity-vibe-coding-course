# 🎬 Bài 5.6: Demo Slash Commands: `/plan /grill-me`, `/goal`, `/browser`, `/schedule` & `/automation`

> **Section:** Multi-Agent Systems & Orchestration — Hệ thống nhiều Agent phối hợp  
> **Thời lượng:** 45 phút  
> **Loại:** 🎬 Thực hành / Demo  
> **Yêu cầu:** Đã hoàn thành Bài 5.5

---

## 🎯 Mục tiêu bài học

Sau bài thực hành này, bạn sẽ:

- ✅ Sử dụng nhuần nhuyễn combo **`/plan /grill-me`** để phỏng vấn làm rõ yêu cầu trước khi làm
- ✅ Chạy tác vụ dài hoàn toàn tự động bằng **`/goal`** (Autonomous Loop)
- ✅ Thành thạo **`/browser`** với **Built-in Browser (`v2.30.0+`)** (zero setup cho tài khoản cá nhân) và biết khi nào dùng **Chrome DevTools MCP** (CLI & Enterprise)
- ✅ Phân biệt chính xác cú pháp và phạm vi của **`/schedule`** (trong cuộc trò chuyện hiện tại) với **`/automation` + Sidecars (`sidecar.json`)** (chạy nền vĩnh viễn ngay cả khi đóng app/conversation)

---

## 1. `/plan /grill-me` — Phỏng vấn & Lên Kế Hoạch trước khi làm

Nếu bạn giao một đề bài còn mơ hồ, Agent sẽ tự đoán phần còn thiếu — rất dễ lệch ý. Combo **`/plan /grill-me`** bắt Agent làm 2 việc liên tiếp:
1. **`/grill-me`:** Khoan đụng vào file, đặt các câu hỏi sắc bén làm rõ từng ngóc ngách yêu cầu.
2. **`/plan`:** Gom toàn bộ câu trả lời của bạn thành **Implementation Plan Artifact** để bạn duyệt trước khi chạy.

### Ví dụ thực hành (dùng được cho cả Non-Dev & Dev):
```text
/plan /grill-me Thêm tính năng Reset Password (hoặc Form Đăng Ký Tư Vấn có gửi tài liệu tự động) cho hệ thống hiện tại.
```
Bạn trả lời ngắn gọn từng ý (1, 2, 3...) → Agent xuất bản kế hoạch rõ từng file sẽ tạo/sửa và cách kiểm thử → Bạn bấm **Proceed** là xong!

---

## 2. `/goal` — Chế độ Tự trị Hoàn toàn (Autonomous Loop)

Khi bạn đã có specs rõ ràng và muốn giao một mục tiêu lớn để Agent tự **Lập kế hoạch → Thực thi → Chạy kiểm thử → Tự debug** cho tới khi đạt chuẩn mà không dừng lại hỏi lặt vặt:

```mermaid
graph TD
    User["🗣️ /goal [Mục tiêu rõ ràng + Tiêu chí pass]"] --> Plan["📝 Tự lập kế hoạch"]
    Plan --> Exec["💻 Sửa code / tài liệu"]
    Exec --> Test["🧪 Tự chạy kiểm thử & /browser"]
    Test --> Check{"Đạt mục tiêu?"}
    Check -- "❌ Chưa" --> Debug["🔧 Tự đọc lỗi & sửa"]
    Debug --> Test
    Check -- "✅ Đạt" --> Done["🏆 Tạo Verification Report"]

    style User fill:#dbeafe,stroke:#2563eb,color:#000
    style Check fill:#fef3c7,stroke:#d97706,color:#000
    style Done fill:#dcfce7,stroke:#16a34a,color:#000
```

```text
/goal Refactor toàn bộ API layer — thêm validation bằng Zod cho mọi endpoints, viết unit tests, chạy npm test và npm run typecheck xác nhận pass 100%.
```

---

## 3. `/browser` & Built-in Browser — Kiểm thử Giao diện Trực quan

### Cập nhật lớn từ Antigravity App `v2.30.0+`:
Trước đây, `/browser` luôn bắt bạn phải cài Chrome và bật Remote Debugging phức tạp. Giờ đây:
- **Trên Antigravity App (Tài khoản Google cá nhân `v2.30.0+`):** Có sẵn **Built-in Browser** ngay trong Side Panel — **0 cần cài Chrome, 0 cần cấu hình**!
  - Chỉ cần nói tự nhiên (VD: *"Mở http://localhost:3000 kiểm tra nút đăng nhập và màn hình 390px"*) hoặc gõ `/browser ...`, Agent tự mở tab trong Built-in Browser.
  - Hỗ trợ **nhiều browser subagents chạy song song** ở các tab độc lập (con trỏ động hiển thị thao tác live, không cướp chuột/bàn phím của bạn!).
  - Có nút đỏ **Stop** để bạn **giành quyền điều khiển (takeover)** bất kỳ lúc nào (VD: tự nhập mật khẩu đăng nhập 2FA rồi nhắn *"Signed in, continue"*).
  - **Bảo vệ an toàn tích hợp sẵn:** Cách ly `localhost` theo từng port (`localhost:3000` ≠ `localhost:8080`), tự che (mask) trang đăng nhập/thanh toán khỏi model, chặn tải file thực thi `.exe`/`.dmg`/`.sh`!
- **Trên Antigravity CLI (`agy`) & Tài khoản Doanh nghiệp (Enterprise):** `/browser` kết nối với **Google Chrome (`v144+`)** qua **Chrome DevTools MCP** (bật ở `chrome://inspect/#remote-debugging`), hỗ trợ thêm **Lighthouse audit**, **Performance trace**, và quay video **MP4**.

### Câu lệnh mẫu thực hành:
```text
/browser Mở http://localhost:5173, thử chuyển sang màn hình mobile 390px, bấm mở menu điều hướng và tạo 1 công việc mới, kiểm tra có lỗi console hoặc tràn màn hình ngang không và chụp ảnh báo cáo.
```

---

## 4. `/schedule` vs `/automation` (+ Sidecars) — Đừng nhầm lẫn!

Đây là 2 lệnh hẹn lịch rất mạnh nhưng phục vụ 2 mục đích hoàn toàn khác nhau:

| Tiêu chí | **`/schedule`** | **`/automation`** *(+ Sidecars)* |
|---|---|---|
| **Phạm vi sống** | Chỉ sống **trong cuộc trò chuyện hiện tại** | **Bền vững vĩnh viễn** ngay cả khi đóng cuộc trò chuyện! |
| **Ngữ cảnh (Context)** | Đánh thức lại Agent đang làm dở với đầy đủ trí nhớ phiên này | Mỗi lần chạy mở một **phiên mới hoàn toàn** |
| **Cách tạo** | Gõ `/schedule <thời gian tự nhiên hoặc cron> <việc cần làm>` | Gõ `/automation <lịch & việc>` (hoặc tab **Automations > Create with Prompt**) |
| **Nơi lưu trữ** | Tool call `schedule` trong phiên | `~/.gemini/config/sidecars/<id>/sidecar.json` (dùng `agentapi`) |
| **Phù hợp nhất cho** | Đợi CI/deploy 10 phút nữa kiểm tra lại; kiểm tra mỗi 5 phút trong lúc đang code | Báo cáo sáng thứ 2 hàng tuần; quét PR/Issue lỗi mỗi tối |

### 4.1 Cú pháp thực tế của `/schedule` (Viết tự nhiên, KHÔNG gõ tên biến code!)
*(Lưu ý: `DurationSeconds` hay `CronExpression` là tên tham số nội bộ của tool `schedule`; khi gõ lệnh `/schedule` trong ô chat, bạn chỉ cần viết bằng ngôn ngữ tự nhiên hoặc cron 5 trường bình thường!)*

**One-shot timer (Hẹn giờ 1 lần):**
```text
/schedule in 10 minutes, check whether the staging deploy finished and summarize any errors
```
*(Mẹo: Bạn còn có thể nói *"wait up to 5 minutes for the test subagent to report back, then check results"* — Agent sẽ tự cài `TimerCondition` để huỷ timer sớm ngay khi subagent xong!)*

**Recurring cron (Lặp lại trong phiên):**
```text
/schedule every 5 minutes for the next 30 minutes, check CI status for PR #42 and tell me when it turns green
```
*(Quản lý/huỷ schedule: hỏi thẳng Agent *"list or cancel active schedules"*, hoặc bấm `/tasks` trên CLI rồi nhấn `k`).*

### 4.2 Tạo tác vụ chạy nền vĩnh viễn với `/automation`
```text
/automation every Monday at 9am Asia/Ho_Chi_Minh, check open GitHub pull requests and summarize any failing checks
```
Agent sẽ hỏi bạn xác nhận múi giờ (`CRON_TZ=Asia/Ho_Chi_Minh`), chạy thử 1 lần để ghi nhận đúng quyền tối thiểu vào `agent_permissions` trong `sidecar.json`, rồi lưu ở trạng thái **Paused** trong tab **Automations** để bạn xem lại và bật lên!

---

## 📊 Bảng tổng hợp: Chọn lệnh nào cho tình huống nào?

| Tình huống | Lệnh chuẩn |
|---|---|
| Yêu cầu còn mơ hồ, sợ hiểu nhầm | **`/plan /grill-me <task>`** |
| Giao việc lớn chạy tự động từ đầu đến cuối | **`/goal <task>`** |
| Kiểm thử giao diện web, responsive, console errors | **`/browser <task>`** (hoặc nói tự nhiên trên App) |
| Dựng nhanh sơ đồ, dashboard, prototype tương tác | **`/generative_ui <mô tả>`** |
| Chia việc rộng cho nhiều worker + `@verifier` trên bảng tin | **`/swarm <task>`** |
| Chờ 5–10 phút kiểm tra lại trong phiên đang mở | **`/schedule in 5 minutes, ...`** |
| Tự động hoá báo cáo/kiểm tra định kỳ hàng ngày/tuần | **`/automation <lịch & việc>`** |

---

## 📝 Tóm tắt bài học

- **`/plan /grill-me`** giúp xoá bỏ 90% lỗi hiểu nhầm trước khi bắt tay vào làm.
- **Built-in Browser (`v2.30.0+`)** giúp tài khoản cá nhân kiểm thử trực quan ngay trong Side Panel không cần cài đặt gì thêm.
- Nhớ phân biệt **`/schedule`** (tạm thời trong 1 conversation, gõ bằng ngôn ngữ tự nhiên) với **`/automation`** (chạy nền độc lập qua `sidecar.json`).

---

## ⏭️ Section tiếp theo

**[Section 6 · Model Context Protocol (MCP), Hooks, Plugins & AI Agent Security →](../section-06-mcp/README.md)** — Kết nối AI Agent với thế giới bên ngoài (GitHub, Supabase, Google Docs, Developer Knowledge), cài Plugins, viết Lifecycle Hooks và làm chủ bảo mật AI Agent!

---

*📚 Multi-Agent Systems & Orchestration · Google Antigravity: Xây dựng AI Agent, AI App & Vibe Coding*
