# 📘 Bài 2.2: Agent Modes, Permissions & Terminal Sandbox

> **Section:** Section 2 · Core Concepts  
> **Thời lượng:** ~25 phút  
> **Yêu cầu:** Đã hoàn thành Bài 2.1

---

## 🎯 Mục tiêu bài học

Sau bài này, bạn sẽ:

- ✅ Hiểu rõ **4 Permission Presets** của Antigravity App (**Request Review**, **Default**, **Auto**, **Turbo**) và biết khi nào KHÔNG được bật Turbo
- ✅ Nắm nguyên tắc vàng **`Deny > Ask > Allow`** và cú pháp `action(target)` bảo vệ dữ liệu nhạy cảm
- ✅ Hiểu cơ chế **Terminal Sandbox** (bảo vệ `.env`, `~/.ssh` và chặn mạng mặc định ở tầng hệ điều hành)
- ✅ Nắm **4 Execution Modes** trên Antigravity CLI (`default`, `accept-edits`, `auto`, `plan`)

---

## 1. Tại sao AI Agent cần "Hàng rào an toàn"?

AI Agent có khả năng chạy lệnh Terminal, sửa file và truy cập mạng. Nếu bạn giao toàn quyền không kiểm soát cho Agent (ví dụ luôn bấm "Đồng ý tất cả" hoặc bật **Turbo** bừa bãi), chỉ cần một lệnh nhầm hoặc một trang web độc hại (Prompt Injection) có thể:
- Xoá nhầm thư mục quan trọng (`rm -rf`).
- Đọc trộm file chứa mật khẩu/API key (`.env`, `~/.ssh`) và gửi ra ngoài qua `curl`.

> 💡 **Tin vui:** Google Antigravity được thiết kế theo triết lý **Secure by Default (An toàn từ mặc định)** — bạn vẫn làm việc cực nhanh mà không đánh đổi sự an toàn của máy tính.

---

## 2. 4 Permission Presets trong Antigravity App

Bạn có thể chỉnh chế độ quyền cho **tất cả dự án** (*Settings > General > Global Permissions*), cho **từng dự án riêng** (*Settings > Projects*), hoặc đổi nhanh **ngay tại ô chat** (Permissions Picker).

| Preset | Terminal Sandbox | Lệnh Terminal | Truy cập File | MCP & Web | Khuyên dùng cho ai? |
|---|---|---|---|---|---|
| **Request Review** | Tắt | **Luôn hỏi** từng lệnh | Chỉ trong thư mục dự án | Hỏi | Dự án nhạy cảm, người mới muốn kiểm soát 100% |
| **Default** *(mặc định)* | **Bật** | Tự chạy trong Sandbox; **hỏi** khi ra ngoài Sandbox | Thư mục dự án + temp | Hỏi | **Khuyên dùng cho Non-Dev & đa số dự án** |
| **Auto** *(macOS/Linux/Win11)* | **Bật** | Tự chạy trong Sandbox; tự đánh giá lệnh an toàn/có thể hoàn tác bên ngoài, lệnh rủi ro vẫn hỏi | Thư mục dự án + temp | Hỏi | Developer / Vibe Coder muốn tốc độ cao mà vẫn an toàn |
| **Turbo** | **Tắt** | Chạy hết không hỏi | **Toàn bộ ổ cứng** | Tự động cho phép | ⚠️ **CHỈ dùng trong container/máy test cô lập!** |

> [!CAUTION]
> **Cảnh báo cho Non-Developer & Developer:** Đừng bật **Turbo** trên máy tính làm việc chính chứa tài khoản ngân hàng, email, `.env`, hay khoá SSH! Chế độ **Default** hoặc **Auto** đã rất nhanh nhờ Terminal Sandbox.

---

## 3. Terminal Sandbox: "Phòng thí nghiệm cách ly" tích hợp sẵn

Khi bật **Default** hoặc **Auto**, mọi lệnh Terminal do Agent chạy (như `npm test`, `python script.py`, `ls`) đều nằm bên trong **Terminal Sandbox** ở cấp hệ điều hành (không cần cài Docker hay máy ảo, khởi động tức thì 0 giây):
- **macOS:** Dùng `sandbox-exec` (Seatbelt profiles).
- **Linux:** Dùng Kernel Namespaces.
- **Windows:** Dùng AppContainer / Process Security Environments (Windows 11 24H2+).

### Sandbox chặn những gì?
1. **Chặn đọc file bí mật:** Các file như `.env`, thư mục `~/.ssh` và mọi thư mục bên ngoài dự án đều **vô hình hoặc bị chặn** bên trong Sandbox.
2. **Chặn kết nối Internet mặc định:** Lệnh chạy trong Sandbox không thể tự ý gửi dữ liệu ra mạng, trừ các domain bạn đã cấp phép rõ trong `read_url(...)`.
3. **Khi lệnh cần mạng** (ví dụ `npm install`, `git push`): Agent xin phép chạy ngoài Sandbox (ở *Default* sẽ hỏi bạn; ở *Auto* sẽ tự đánh giá an toàn).

---

## 4. Luật phân quyền chi tiết: `Deny > Ask > Allow`

Bên trên các Preset, bạn có thể cấu hình quy tắc chi tiết theo cú pháp `action(target)`. Nếu các luật đụng độ nhau, Antigravity luôn xét theo thứ tự ưu tiên tuyệt đối:

```text
🛑 DENY (Chặn tuyệt đối)  >  ❓ ASK (Hỏi lại bạn)  >  ✅ ALLOW (Cho chạy tự động)
```

### 7 loại Action được hỗ trợ:
- `read_file(...)` / `write_file(...)` — đọc/ghi file hoặc thư mục
- `command(...)` — lệnh Terminal (hỗ trợ tiền tố hoặc `regex:...`)
- `read_url(...)` — Agent đọc nội dung trang web
- `execute_url(...)` — Browser subagent điều khiển/click trên web (lưu ý: `localhost:3000` được tách riêng với `localhost:8080`)
- `download_url(...)` — Browser subagent tải file
- `mcp(...)` — gọi công cụ từ MCP server (ví dụ `mcp(github/get_issue)` hoặc `mcp(linter/*)`)

### Bộ luật `Deny` mẫu bạn nên thêm ngay vào máy:
```text
command(rm -rf)
command(sudo)
command(regex:curl .*)
write_file(.git/)
write_file(/home/user/.ssh)
```
*(Nếu dùng Windows, Antigravity tự chuẩn hoá dấu `\` sang `/` nên quy tắc hoạt động đồng nhất đa nền tảng).*

---

## 5. Execution Modes trên Antigravity CLI (`agy`)

Nếu dùng Terminal CLI `agy`, nhấn phím **`Shift + Tab`** để xoay vòng giữa 4 chế độ:

| Mode | Cách hoạt động |
|---|---|
| `auto` *(mặc định v1.5.7+)* | Tự duyệt sửa file trong workspace + chạy lệnh trong Sandbox; lệnh rủi ro ngoài Sandbox sẽ hỏi. |
| `accept-edits` | Tự duyệt sửa file trong workspace, nhưng lệnh Terminal vẫn hỏi theo `toolPermission`. |
| `default` | Hỏi xem Diff trước khi sửa file và hỏi trước khi chạy lệnh. |
| `plan` | Chỉ phân tích & viết kế hoạch (không sửa file) cho tới khi bạn duyệt. |

*(Lưu ý: Trên giao diện **Software Engineering** của Antigravity App khi mở phiên mới, bạn còn chọn được **Local mode** [làm trực tiếp trên thư mục hiện tại] hoặc **New worktree mode** [tạo nhánh Git riêng để chạy song song không đụng code đang làm dở]).*

---

## 📝 Tóm tắt bài học

- Chọn **Default** (an toàn nhất cho người mới) hoặc **Auto** (nhanh + có Sandbox) — tránh **Turbo** trên máy cá nhân.
- **Terminal Sandbox** tự động bảo vệ `.env`, `~/.ssh` và chặn kết nối mạng ngầm không cần cấu hình Docker.
- Quy tắc **`Deny > Ask > Allow`** là lớp khiên cuối cùng giúp bạn chặn vĩnh viễn các lệnh nguy hiểm như `rm -rf` hay `sudo`.

---

## ⏭️ Bài tiếp theo

**[Bài 2.3: Build AI App & Widget với 1 câu lệnh](lesson-03-one-prompt-ai-app.md)** — Bắt tay vào thực hành ngay: tạo một ứng dụng/widget tương tác đầu tiên chỉ với 1 câu lệnh và kiểm chứng trực tiếp trên Built-in Browser!

---

*📚 Section 2 · Core Concepts · Google Antigravity: Xây dựng AI Agent, AI App & Vibe Coding*
