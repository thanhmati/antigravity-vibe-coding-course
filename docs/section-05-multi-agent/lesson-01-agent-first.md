# 📘 Bài 5.1: Triết Lý Agent-First trong Google Antigravity

> **Section:** Multi-Agent Systems & Orchestration — Hệ thống nhiều Agent phối hợp  
> **Thời lượng:** 15-20 phút  
> **Yêu cầu:** Đã hoàn thành Section 1-4

---

## 🎯 Mục tiêu bài học

Sau bài này, bạn sẽ:

- ✅ Hiểu rõ sự dịch chuyển từ tư duy **Chat-first** (Hỏi-Đáp) sang **Agent-first** (Tự trị & Điều phối)
- ✅ Nắm được **3 cột trụ** giúp hệ thống Agent-first chạy an toàn trên cả **Antigravity App**, **CLI (`agy`)**, **IDE Extensions**, và **Remote Agents**
- ✅ Chuẩn bị đúng tâm thế **Supervisor / Kiến trúc sư** cho cả Non-Developer và Developer

---

## 1. Sự dịch chuyển: Chat-First vs Agent-First

Trong giai đoạn đầu của AI hỗ trợ làm việc, hầu hết các công cụ hoạt động theo mô hình **Chat-first**:
- Bạn gửi một prompt, AI trả lời chữ/code, bạn tự copy-paste áp dụng vào file.
- Gặp lỗi, bạn tự copy log lỗi ném lại vào ô chat. Mọi thứ diễn ra **tuần tự (synchronous)** và bạn bị trói chặt trước màn hình.

**Google Antigravity** (App, CLI, IDE Extensions, SDK) được xây dựng quanh triết lý **Agent-first**:
- Bạn giao cho AI một **Mục tiêu hoàn chỉnh** (hoặc khởi động `/plan`, `/goal`, `/swarm`, `/teamwork`).
- Agent tự phân tích ngữ cảnh, lập kế hoạch (`Implementation Plan`), chia việc nếu cần, sửa file trực tiếp hoặc trong **Git Worktree cô lập**, tự kiểm chứng bằng **Terminal Sandbox / Unit Test / Built-in Browser** và tổng hợp báo cáo nghiệm thu.
- Bạn đóng vai **Người duyệt & Giám sát (Supervisor)**: duyệt kế hoạch ở đầu quy trình (hoặc cho chạy tự động), trả lời khi Agent hỏi ý kiến, và nghiệm thu diff/ảnh chụp ở cuối quy trình.

---

## 2. Ba cột trụ của Triết lý Agent-First

```mermaid
graph TD
    A["🚀 Agent-First Paradigm"] --> B["1. Tự trị & Minh bạch qua Artifacts\n(Implementation Plan · Task · Walkthrough)"]
    A --> C["2. Cô lập & Bảo vệ an toàn\n(Git Worktree · Context Isolation · Terminal Sandbox)"]
    A --> D["3. Thực thi nền & Đa thiết bị\n(Background Subagents · Automations · Remote Agents/Control)"]

    style A fill:#3b82f6,stroke:#2563eb,color:#fff
    style B fill:#10b981,stroke:#059669,color:#fff
    style C fill:#8b5cf6,stroke:#7c3aed,color:#fff
    style D fill:#ec4899,stroke:#db2777,color:#fff
```

### 2.1 Tự trị và Minh bạch qua Artifacts
Thay vì tiến độ bị trôi mất trong 100 dòng chat, Agent ghi lại trạng thái bằng **Artifacts** tương tác:
- **Implementation Plan:** Bản thiết kế & danh sách file dự kiến thay đổi, cho phép bạn bôi đen comment từng chỗ trước khi Agent bắt tay làm.
- **Task / Progress:** Danh sách tiến độ tự động cập nhật theo thời gian thực.
- **Walkthrough / Verification Report:** Báo cáo nghiệm thu kèm kết quả test, diff, và ảnh chụp Built-in Browser.

### 2.2 Cô lập hoàn toàn (Context & Workspace Isolation)
- **Context Isolation:** Mỗi Subagent / Worker được sinh ra với một **Context Window sạch riêng biệt** để không bị nhiễu bởi lịch sử chat dài của Agent chính.
- **Workspace Isolation:** Ở chế độ *Software Engineering*, Agent có thể chạy trong **Git Worktree (`New worktree mode`)** tách biệt hoàn toàn với thư mục bạn đang mở; còn mọi lệnh terminal đều được bọc bởi **Terminal Sandbox**.

### 2.3 Thực thi không đồng bộ (Asynchronous) mọi nơi
Bạn không phải ngồi nhìn màn hình chờ Agent chạy xong:
- Giao task cho Subagents hoặc `/swarm` chạy nền trong lúc bạn tiếp tục chat với Agent chính.
- Dùng **`/automation`** cho các tác vụ lặp lại định kỳ ngay cả khi bạn không mở cuộc trò chuyện.
- Dùng **Remote Agents** (trên cloud của Google) hoặc **Remote Control** (điều khiển máy ở nhà từ điện thoại qua `antigravity.google.com`).

---

## 📝 Tóm tắt bài học

| Khía cạnh | Chat-first | Agent-first (Google Antigravity) |
|---|---|---|
| **Vai trò của bạn** | Tự copy-paste & sửa từng dòng | Giám sát, đặt tiêu chuẩn kiểm chứng & duyệt kết quả |
| **Cách giao việc** | Hướng dẫn từng bước nhỏ | Giao Goal hoàn chỉnh / chạy `/plan` trước |
| **Tiến trình** | Tuần tự, chờ đợi | Song song, chạy nền, hỗ trợ Remote Agents / Control |
| **Kiểm soát rủi ro** | Tự mắt đọc hết | Artifacts + Review Diff + Terminal Sandbox + `/browser` |

---

## ⏭️ Bài tiếp theo

**[Bài 5.2: Giao diện Điều phối & Thành phần Multi-Agent](lesson-02-interface-and-components.md)** — Khám phá toàn bộ thành phần điều phối Agent trên **Antigravity App** & **CLI (`agy`)**, cấu hình **Orchestrator**, **Gemini 4** và **Claude 5.5**.

---

*📚 Multi-Agent Systems & Orchestration · Google Antigravity: Xây dựng AI Agent, AI App & Vibe Coding*
