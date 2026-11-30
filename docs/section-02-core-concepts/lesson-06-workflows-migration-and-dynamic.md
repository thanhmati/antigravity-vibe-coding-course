# 📘 Bài 2.6: Từ Legacy Workflows sang Dynamic Workflows (`/run-workflow`)

> **Section:** Section 2 · Core Concepts  
> **Thời lượng:** ~25 phút  
> **Yêu cầu:** Đã hoàn thành Bài 2.5

---

## 🎯 Mục tiêu bài học

Sau bài này, bạn sẽ:

- ✅ Biết rõ thay đổi quan trọng nhất trong Antigravity: **Legacy Markdown Workflows (`.agents/workflows/*.md`) đã bị Deprecate**
- ✅ Hiểu khi nào cần dùng **Agent Skills (`SKILL.md`)** (cho quy trình tuần tự quen thuộc) và cách chuyển đổi bằng `/migrate-workflows`
- ✅ Hiểu bản chất của hệ thống mới: **Dynamic Workflows (`/run-workflow`)** — Agent tự viết script Python điều phối nhiều agent chạy song song (`parallel`) hoặc nối tiếp (`pipeline`)
- ✅ Nắm các building blocks cốt lõi (`phase()`, `agent()`, `parallel()`, `pipeline()`, `trajectory()`, JSON Schema)

---

## 1. Tin quan trọng: Legacy Markdown Workflows đã bị Deprecate!

Trong các phiên bản Antigravity đời đầu (giữa 2026 trở về trước), người dùng tạo quy trình bằng cách viết một file Markdown đơn lẻ đặt trong `.agents/workflows/<tên>.md` (hoặc `~/.gemini/config/global_workflows/`) rồi gọi bằng `/<tên>`.

Tuy nhiên, tài liệu chính thức của Google Antigravity hiện khẳng định rõ:
> *"Workflows are deprecated... In May 2026, Antigravity adopted the open industry standard for Agent Skills (agentskills.io)."*

### Tại sao Legacy Workflows bị thay thế?
1. **Nhồi nhét vào 1 file:** Giới hạn 12,000 ký tự, không đóng gói kèm script hay tài liệu tham khảo được.
2. **Nạp toàn bộ gây tốn token:** Mỗi lần chạy là nhét cả file vào prompt.
3. **Độc quyền (Proprietary):** Chỉ chạy trong Antigravity IDE cũ, không dùng chung được với CLI hay công cụ Agent chuẩn mở khác.

### Hướng đi chuẩn 2026 gồm 2 nhánh rõ ràng:

```mermaid
flowchart TD
    OLD["⚠️ Legacy Workflows\n(.agents/workflows/*.md)\n[DEPRECATED]"]
    OLD -->|"Nếu là quy trình hướng dẫn lặp lại\n(Deploy, PR checklist, Review)"| SK["🧩 Agent Skills (SKILL.md)\nChuẩn mở agentskills.io\nGọi bằng /[skill-name]\nChuyển tự động: /migrate-workflows"]
    OLD -->|"Nếu cần điều phối NHIỀU agent\nsong song hoặc theo giai đoạn"| DW["⚡ Dynamic Workflows\n(/run-workflow)\nAgent tự viết script Python\nparallel() & pipeline()"]

    style OLD fill:#fee2e2,stroke:#ef4444,color:#000
    style SK fill:#dbeafe,stroke:#2563eb,color:#000
    style DW fill:#dcfce7,stroke:#16a34a,color:#000
```

### Chuyển đổi Legacy Workflows cũ chỉ trong 1 lệnh:
Nếu bạn đang có thư mục `.agents/workflows/` cũ trong dự án, mở **Antigravity App (v2.12.0+)** và gõ:
```text
/migrate-workflows
```
Agent sẽ tự quét toàn bộ workflow cũ (cả workspace & global), tạo thư mục `.agents/skills/<tên>/SKILL.md` chuẩn mới, lưu bản cũ thành `.bak` và kích hoạt ngay lệnh `/<tên>` y hệt như trước!

---

## 2. Dynamic Workflows (`/run-workflow`) là gì?

Khái niệm **"Workflows"** mới của Google Antigravity hiện tại là **Dynamic Workflows** — có mặt trên **tất cả các gói (kể cả Free)** ở cả **Antigravity App** và **Antigravity CLI**.

Thay vì một agent duy nhất đọc file hướng dẫn dài ngoằng rồi làm từng bước một trong cùng 1 context (dễ tràn bộ nhớ), khi bạn gõ `/run-workflow <nhiệm vụ>`:
1. Agent chính đọc skill `run-workflow` có sẵn và **tự viết một kịch bản Python ngắn** phù hợp đúng cho nhiệm vụ lúc đó.
2. Antigravity **hiển thị script Python đó cho bạn duyệt trước** *(trừ khi bạn đang bật Turbo)*.
3. Script chạy ngầm (bạn không cần cài Python — Antigravity đóng gói sẵn trình chạy Python riêng!), mở nhiều Agent con độc lập, thu kết quả có cấu trúc **JSON Schema** rồi tổng hợp lại cho bạn.

> 💡 **Cho Non-Developer:** Bạn **KHÔNG cần biết viết code Python**! Bạn chỉ cần mô tả yêu cầu bằng tiếng Việt/tiếng Anh bình thường, Agent tự viết kịch bản điều phối, hiện lên cho bạn đọc lướt qua kiểm tra rồi bấm **Yes, allow** để nó chạy.

---

## 3. Bên trong một Dynamic Workflow có gì?

Dù không cần tự viết, biết qua 6 khối lắp ghép (building blocks) giúp bạn dễ đọc và yêu cầu Agent tinh chỉnh chính xác hơn:

| Thành phần | Ý nghĩa |
|---|---|
| `phase(name)` | Chia quy trình thành từng giai đoạn có tên (VD: `"Discover"`, `"Review"`, `"Verify"`). |
| `parallel(items, fn)` | Chạy **đồng thời tất cả** các mục cùng lúc (1 agent / file, 1 agent / tài liệu). |
| `pipeline(items, fn)` | Chạy **tuần tự từng bước** (Agent A viết test thất bại → Agent B sửa code → chạy lại). |
| `agent(prompt, schema, role, workspace, model)` | Sinh ra một Agent con có bối cảnh sạch; có thể chọn `model="flash"` cho nhanh/rẻ hoặc `workspace="branch"` (tạo Git worktree riêng khi nhiều agent sửa code song song). |
| `schema` (JSON Schema) | Ép mỗi agent con trả về đúng định dạng dữ liệu (VD: chuỗi 1 dòng, hoặc mảng file) qua tool `finish`, **không làm bẩn cuộc trò chuyện chính**. |
| `trajectory(...)` | Cho phép đọc lại các bước trước đó trong cuộc trò chuyện hiện tại. |

---

## 📝 Tóm tắt bài học

- **Legacy Markdown Workflows (`.agents/workflows/*.md`) đã bị deprecate**: dùng `/migrate-workflows` để chuyển sang **Agent Skills (`SKILL.md`)**.
- **Dynamic Workflows (`/run-workflow`)** là hệ thống điều phối thế hệ mới: Agent tự viết script Python với `phase()`, `parallel()`, `pipeline()`, thu kết quả JSON Schema sạch sẽ và giữ cuộc trò chuyện chính luôn gọn nhẹ.

---

## ⏭️ Bài tiếp theo

**[Bài 2.7: Demo Dynamic Workflows (`/run-workflow`)](lesson-07-dynamic-workflows-demo.md)** — Chạy thử thực tế một quy trình `parallel()` và `pipeline()`, xem trực tiếp các thẻ Phase và Agent Cards hoạt động song song!

---

*📚 Section 2 · Core Concepts · Google Antigravity: Xây dựng AI Agent, AI App & Vibe Coding*
