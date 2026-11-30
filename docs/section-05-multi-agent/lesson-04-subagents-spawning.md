# 📘 Bài 5.4: Trái tim của hệ thống: Subagents Spawning & Custom Subagents

> **Section:** Multi-Agent Systems & Orchestration — Hệ thống nhiều Agent phối hợp  
> **Thời lượng:** 30-35 phút  
> **Yêu cầu:** Đã hoàn thành Bài 5.3

---

## 🎯 Mục tiêu bài học

Sau bài này, bạn sẽ:

- ✅ Hiểu cơ chế **`invoke_subagent`**, vòng đời **3 trạng thái** (`Running`, `Idle`, `Killed`) và giới hạn phân cấp **10 levels**
- ✅ Biết **3 Built-in Subagents** có sẵn (`research`, `browser`, `self`) và cách tạo **Custom Subagent** chuyên biệt bằng file `.agents/agents/<name>.md`
- ✅ Nắm vững **Context Isolation** và **3 tuỳ chọn Workspace** (`inherit`, `branch`, `share`)
- ✅ Biết cách giám sát, nhắn tin trực tiếp (`@subagent`) và xử lý quyền (**Permission Bubbling**, `Alt+J`, `Ctrl+K`)

---

## 1. Subagents Spawning (`invoke_subagent`) & Vòng đời 3 trạng thái

Khi gặp tác vụ phụ có thể tách độc lập (như đọc sâu codebase, test giao diện web, hoặc chạy build kiểm tra), Parent Agent gọi tool `invoke_subagent` để sinh ra một hoặc nhiều Subagent chạy nền song song.

- **Giới hạn độ sâu (Nesting limit):** Hỗ trợ lồng nhau tối đa **10 cấp độ** để tránh đệ quy vô hạn tốn tài nguyên.
- **3 trạng thái vòng đời:**
  1. **`Running`:** Đang suy nghĩ và gọi tools. Bạn có thể bấm **Stop Subagent** (App) hoặc `k` (CLI) bất kỳ lúc nào.
  2. **`Idle`:** Đã làm xong việc và báo cáo lại cho Parent. Điểm hay là khi nhận được tin nhắn mới qua `send_message`, nó **tự động thức dậy (`Running` lại)** với đầy đủ trí nhớ trước đó!
  3. **`Killed`:** Bị chấm dứt vĩnh viễn; mọi Git worktree tạm của nó được dọn sạch tự động, nhưng file log `transcript.jsonl` vẫn lưu lại để kiểm tra.

---

## 2. Built-in Subagents & Tự tạo Custom Subagents

### 2.1 Ba Subagent tích hợp sẵn
- **`research`:** Tối ưu chuyên để tìm kiếm, đọc hiểu cấu trúc codebase (chỉ đọc, không sửa code).
- **`browser`:** Mở trang web (Built-in Browser hoặc Chrome DevTools MCP), click thử luồng, kiểm tra lỗi console/network và chụp ảnh màn hình.
- **`self`:** Bản sao trực tiếp của Agent chính với đầy đủ chỉ thị và bộ tool giống hệt.

### 2.2 Tạo Custom Subagent bằng Markdown (`.agents/agents/*.md`)
Bạn có thể tự tạo "nhân viên chuyên trách" (VD: *Security Auditor*, *Content Editor*, *SQL Reviewer*) bằng cách đặt file `.md` có YAML frontmatter ở `.agents/agents/<name>.md` (theo dự án) hoặc `~/.gemini/config/agents/<name>.md` (toàn máy):

```markdown
---
name: security-auditor
description: Chuyên gia rà soát lỗ hổng bảo mật, secret bị lộ và input validation. Gọi khi cần audit code trước khi merge.
tools:
  - view_file
  - grep_search
  - run_command
subagent: true
mainAgent: false
model: pro
commandExecutionPolicy: sandbox
---

# System Prompt
Bạn là chuyên gia bảo mật phần mềm. Chỉ đọc và phân tích code, tuyệt đối không sửa file khi chưa được yêu cầu.
1. Kiểm tra hardcoded API keys, `.env` bị lộ, hoặc lỗi SQL/XSS/Prompt Injection.
2. Báo cáo ngắn gọn từng lỗi kèm vị trí file và cách khắc phục cụ thể.
```

> ⚠️ **Lưu ý kỹ thuật:** Khi khai báo danh sách `tools:` trong custom subagent, hãy kiểm tra đúng tên tool chuẩn (như `view_file`, `replace_file_content`, `grep_search`, `run_command`) vì viết sai tên tool có thể khiến subagent bị treo! (Hoặc có thể tạo subagent tạm thời ngay trong phiên bằng tool `define_subagent`).

---

## 3. Context Isolation & Workspace Options (`inherit` · `branch` · `share`)

```mermaid
graph TD
    P["🎯 Parent Agent\n(Lịch sử 80 tin nhắn)"] -->|"Chỉ gửi Briefing gọn\n+ Workspace mode"| SA["🤖 Subagent Con\n(Context Window MỚI & SẠCH)"]
    SA --> W1["inherit: Dùng chung workspace hiện tại\n(Hợp tác vụ chỉ đọc hoặc không đụng file)"]
    SA --> W2["branch: Tạo Git Worktree cô lập\n(An toàn tuyệt đối khi sửa code song song)"]
    SA --> W3["share: Bản sao thư mục dùng chung storage"]

    style P fill:#fef3c7,stroke:#d97706,color:#000
    style SA fill:#dcfce7,stroke:#16a34a,color:#000
```

- **Context Isolation:** Subagent **KHÔNG kế thừa** lịch sử chat dài dằng dặc của Parent Agent. Nó bắt đầu với tờ giấy trắng + bản tóm tắt nhiệm vụ gọn gàng → nhanh hơn, chính xác hơn và tránh Context Pollution.

---

## 4. Giám sát, Nhắn tin trực tiếp & Permission Bubbling

1. **Kế thừa an toàn:** Subagent tự động kế thừa các ranh giới `Deny > Ask > Allow` và cài đặt Sandbox từ Parent Agent — nó không thể "vượt rào" chạy lệnh bị Parent cấm!
2. **Permission Bubbling:** Nếu Subagent cần quyền đọc file ngoài workspace hoặc chạy lệnh ngoài Sandbox, yêu cầu sẽ tự động nổi lên để bạn duyệt:
   - **Trên App:** Mở subagent từ **Overview > Subagents** (hoặc thẻ Agent) và bấm Allow/Deny hoặc gõ nhắn chỉ thị trực tiếp cho riêng nó.
   - **Trên CLI:** Nhấn **`Alt + J`** để nhảy thẳng tới subagent đang chờ duyệt, hoặc **`Ctrl + K`** để duyệt nhanh ngay tại màn hình chính, hoặc nhắn thẳng bằng cú pháp `@<tên-subagent> <lệnh>`.

---

## 📝 Tóm tắt bài học

| Khái niệm | Ghi nhớ cốt lõi |
|---|---|
| **`invoke_subagent`** | Sinh subagent chạy nền (tối đa 10 cấp), trạng thái `Running` / `Idle` / `Killed`. |
| **Built-in & Custom** | Có sẵn `research`, `browser`, `self`; tự định nghĩa thêm trong `.agents/agents/*.md`. |
| **Workspace Isolation** | Chọn `inherit`, `branch` (Git worktree cô lập), hoặc `share`. |
| **Permission Bubbling** | Subagent kế thừa Sandbox/Permissions; duyệt nhanh qua Overview (App) hoặc `Alt+J`/`Ctrl+K` (CLI). |

---

## ⏭️ Bài tiếp theo

**[Bài 5.5: Demo Multi-Agent Team Thực Chiến với `/swarm` (và Giới thiệu `/boost`, `/teamwork`)](lesson-05-demo-subagents.md)** — Thực hành dựng dự án Kanban Board bằng **`/swarm`** với bảng tin công khai và `@verifier` phản biện chéo độc lập!

---

*📚 Multi-Agent Systems & Orchestration · Google Antigravity: Xây dựng AI Agent, AI App & Vibe Coding*
