# 📘 Bài 3: Kỹ thuật Summarize Context – Giữ Agent "tỉnh táo" trong phiên dài

> **Section:** Context Engineering – Giúp AI Agent "Nhớ" & Tối Ưu Token  
> **Thời lượng:** 40-50 phút  
> **Yêu cầu:** Đã học Bài 2 – Project Context Documents

---

## 🎯 Mục tiêu bài học

Sau bài này, bạn sẽ:

- ✅ Biết **4 kỹ thuật** để giữ Agent hiệu quả trong phiên làm việc dài
- ✅ Tạo được **Handoff Document** để bàn giao context giữa các phiên
- ✅ Nhận biết dấu hiệu **Context Rot** và biết cách xử lý
- ✅ Có **prompt mẫu** copy-paste cho từng kỹ thuật

---

## 1. Vấn đề: Conversation dài → Agent "mệt mỏi"

### 1.1 Diễn biến một phiên Vibe Coding dài

```mermaid
graph TD
    subgraph "⏱️ 0-30 phút"
        A["🟢 Agent rất tốt<br/>Nhớ hết, code đúng<br/>Response nhanh"]
    end

    subgraph "⏱️ 30-60 phút"
        B["🟡 Agent bắt đầu chậm<br/>Đôi khi quên detail<br/>Cần nhắc lại"]
    end

    subgraph "⏱️ 60-120 phút"
        C["🔴 Agent suy giảm<br/>Quên decisions trước đó<br/>Code mâu thuẫn<br/>Bắt đầu hallucinate"]
    end

    A --> B --> C

    style A fill:#10b981,stroke:#059669,color:#fff
    style B fill:#f59e0b,stroke:#d97706,color:#000
    style C fill:#ef4444,stroke:#dc2626,color:#fff
```

### 1.2 Tại sao điều này xảy ra?

Khi conversation dài, **context window dần bị lấp đầy**:

```text
Bắt đầu phiên:
┌──────────────────────────────────────────┐
│ 📜 System (500 tk) │ 💬 Chat (200 tk)   │
│                                          │
│        🟢 CÒN RỘNG - Agent nhớ hết      │
│                                          │
└──────────────────────────────────────────┘

Sau 1 giờ:
┌──────────────────────────────────────────┐
│ 📜 System │ 💬 50 messages │ 📂 20 files │
│ 🔧 Tool outputs │ 📝 Responses          │
│                                          │
│    🔴 GẦN ĐẦY - Agent bắt đầu quên     │
│                                          │
└──────────────────────────────────────────┘
```

**3 hệ quả:**

1. **Quên decision cũ:** Lúc đầu quyết định dùng `useState`, sau lại tạo Redux store
2. **Lặp lại code:** Viết hàm `formatDate()` ở file mới dù đã có sẵn
3. **Hallucinate:** Tham chiếu đến file/function không tồn tại

> 💡 **Giải pháp:** Không phải "cố gắng hơn" — mà là **quản lý context thông minh hơn** bằng 4 kỹ thuật dưới đây.

---

## 2. Kỹ thuật 1: Context Compaction – "Nén" lại conversation

### 2.1 Ý tưởng

Giống như bạn **tóm tắt buổi họp** thành meeting notes, thay vì giữ nguyên bản ghi âm 2 tiếng.

```mermaid
flowchart LR
    A["💬 50 tin nhắn<br/>~25,000 tokens"] --> B["📝 Yêu cầu Agent<br/>tóm tắt"]
    B --> C["📋 Summary<br/>~1,000 tokens"]
    C --> D["🔄 Dùng summary<br/>cho phiên mới"]

    style A fill:#ef4444,stroke:#dc2626,color:#fff
    style C fill:#10b981,stroke:#059669,color:#fff
```

### 2.2 Khi nào cần Compact?

| Dấu hiệu                             | Hành động                            |
| ------------------------------------ | ------------------------------------ |
| Conversation đã dài hơn 30 phút      | Nên compact                          |
| Agent bắt đầu quên chi tiết trước đó | Compact ngay                         |
| Sắp chuyển sang feature khác         | Compact trước khi chuyển             |
| Agent respond chậm hơn bình thường   | Context window gần đầy, compact ngay |

### 2.3 Cách làm chuẩn 2026 trong Antigravity: Dùng lệnh `/compact` tích hợp sẵn!

Thay vì phải tự gõ prompt dài rồi copy-paste sang cuộc trò chuyện mới như trước đây, Google Antigravity (`App v2.21.0+` & `CLI v1.2.15+`) tích hợp sẵn lệnh **`/compact`** — tự động nén lịch sử thành **Checkpoint có cấu trúc** mà vẫn giữ nguyên:
- Quyết định kỹ thuật & file paths quan trọng
- Lỗi đã gặp & cách đã sửa (kể cả hướng thử nghiệm đã bỏ qua)
- File/ảnh/PDF đang đính kèm, Background tasks, Subagents đang chạy, và **Artifacts** (`implementation_plan.md`, `task.md`)!

> 💡 **Không đụng file trên ổ cứng:** `/compact` không gọi tool sửa file nào, và mọi tin nhắn cũ vẫn hiển thị nguyên trên màn hình để bạn cuộn lại đọc — nó chỉ thu gọn dữ liệu gửi cho AI ở các lượt tiếp theo.

**2 chế độ sử dụng cực tiện:**

1. **Compact and Stop (Nén xong tạm dừng):** Gõ đúng `/compact` ở đầu dòng để nén ngay sau khi vừa xong một cột mốc.
   ```text
   /compact
   ```
2. **Compact and Continue (Nén xong làm tiếp luôn trong 1 lượt):** Truyền thêm trọng tâm cần giữ lại và việc cần làm tiếp:
   ```text
   /compact Giữ nguyên các quyết định về OAuth token refresh và đường dẫn file đã sửa, bây giờ viết unit tests cho middleware mới.
   ```

**Kết quả thực tế khi chạy trên Antigravity CLI:**
```text
─────────────────────────── Conversation compacted ────────────────────────────
   142 steps summarized · context 182.4k → ~31.2k (5.1k summary) · took 48s
```
*(Con số `~31.2k` bao gồm phần tóm tắt mới cộng với phần cố định của hệ thống như rules, định nghĩa công cụ và MCP).*

> 💡 **Mẹo:** Bạn cũng có thể gõ **`/context`** trên Antigravity CLI bất kỳ lúc nào để mở bảng trực quan xem bao nhiêu % Context Window đang bị chiếm bởi Messages, Rules, Skills, MCP tools hay Checkpoints!

---

## 3. Kỹ thuật 2: Handoff Document – Bàn giao giữa các phiên

### 3.1 Ý tưởng

**Handoff Document** giống như **biên bản bàn giao ca trực** ở bệnh viện: bác sĩ ca trước ghi lại tình trạng bệnh nhân để bác sĩ ca sau tiếp tục chăm sóc mà không bỏ sót.

```mermaid
flowchart LR
    subgraph "Phiên 1"
        A["🔨 Làm việc"] --> B["📝 Viết handoff.md<br/>trước khi kết thúc"]
    end

    subgraph "Phiên 2"
        C["📖 Đọc handoff.md"] --> D["🔨 Tiếp tục<br/>không mất context"]
    end

    B --> C

    style B fill:#f59e0b,stroke:#d97706,color:#000
    style C fill:#10b981,stroke:#059669,color:#fff
```

### 3.2 Khác gì Context Compaction?

|                  | Context Compaction               | Handoff Document                 |
| ---------------- | -------------------------------- | -------------------------------- |
| **Khi nào dùng** | Giữa phiên, khi cần "nén" lại    | Cuối phiên, trước khi đóng       |
| **Mục đích**     | Giảm tokens trong phiên hiện tại | Bàn giao context cho phiên sau   |
| **Lưu ở đâu**    | Paste trong conversation         | Lưu thành file `.md` trong dự án |
| **Ai đọc**       | Agent trong phiên hiện tại       | Agent trong phiên mới            |

### 3.3 Prompt mẫu: Tạo Handoff Document

**Cuối mỗi phiên, chạy prompt này:**

```text
Trước khi kết thúc, hãy tạo file handoff.md với nội dung sau:

# Handoff – [Ngày hôm nay]

## Session Summary
(Tóm tắt 2-3 câu về phiên làm việc)

## Completed Tasks
- (Liệt kê tasks đã hoàn thành)

## Work in Progress
- (Task đang dở + trạng thái cụ thể)
- (File nào đã sửa, đang sửa)

## Key Decisions
- (Các quyết định architecture/tech quan trọng + lý do)

## Blockers & Issues
- (Bugs phát hiện, vấn đề chưa giải quyết)

## Next Steps (Prioritized)
1. (Việc cần làm tiếp theo - quan trọng nhất)
2. (Việc tiếp theo)
3. (Việc tiếp theo)

## Files Changed
- (Danh sách file đã thay đổi trong phiên này)
```

### 3.4 Prompt mẫu: Đọc Handoff để tiếp tục

**Đầu phiên mới:**

```text
Đọc file AGENTS.md và handoff.md.
Tiếp tục phát triển dự án từ nơi phiên trước dừng lại.
Bắt đầu với task ưu tiên cao nhất trong "Next Steps".
```

### 3.5 Workflow hoàn chỉnh với Handoff

```mermaid
flowchart TD
    A["🌅 Bắt đầu phiên mới"] --> B{"Có handoff.md<br/>từ phiên trước?"}

    B -->|"Có"| C["📖 Đọc AGENTS.md<br/>+ handoff.md"]
    B -->|"Không"| D["📖 Đọc AGENTS.md<br/>+ PLAN.md"]

    C --> E["🔨 Tiếp tục task<br/>từ Next Steps"]
    D --> E

    E --> F["Làm việc bình thường..."]
    F --> G{"Kết thúc phiên?"}

    G -->|"Chưa"| H{"Context dài?<br/>>30 phút?"}
    H -->|"Có"| I["📝 Compact context<br/>(Kỹ thuật 1)"]
    I --> F
    H -->|"Chưa"| F

    G -->|"Rồi"| J["📝 Tạo handoff.md mới"]
    J --> K["🌙 Đóng phiên"]

    style A fill:#4f46e5,stroke:#4338ca,color:#fff
    style C fill:#10b981,stroke:#059669,color:#fff
    style J fill:#f59e0b,stroke:#d97706,color:#000
    style K fill:#6b7280,stroke:#4b5563,color:#fff
```

> 💡 **Mẹo:** Lưu handoff files theo ngày trong thư mục `.handoff/` để có lịch sử:
>
> ```text
> .handoff/
> ├── 2026-04-25.md
> ├── 2026-04-26.md
> └── 2026-04-27.md   ← Mới nhất
> ```

---

## 4. Kỹ thuật 3: Sliding Window – Cửa sổ trượt

### 4.1 Ý tưởng

Thay vì giữ **toàn bộ** lịch sử conversation (rất tốn token), chỉ giữ:

- **N tin nhắn gần nhất** (chi tiết đầy đủ)
- **Summary** của các tin nhắn cũ hơn

```mermaid
graph TD
    subgraph "Không có Sliding Window"
        A1["Msg 1: 200 tk"]
        A2["Msg 2: 300 tk"]
        A3["Msg 3: 500 tk"]
        A4["...50 messages..."]
        A5["Msg 50: 400 tk"]
        A6["Tổng: ~25,000 tk 💸"]
    end

    subgraph "Có Sliding Window"
        B1["📋 Summary msg 1-40<br/>~800 tk"]
        B2["Msg 41: 300 tk"]
        B3["Msg 42: 200 tk"]
        B4["..."]
        B5["Msg 50: 400 tk"]
        B6["Tổng: ~5,000 tk ✅"]
    end

    style A6 fill:#ef4444,stroke:#dc2626,color:#fff
    style B6 fill:#10b981,stroke:#059669,color:#fff
```

### 4.2 Giữ mạch chính sạch bằng `/btw` (Side Question)

Rất nhiều lần đang làm dở một tính năng lớn, bạn bỗng nảy ra một câu hỏi phụ kiểu: *"À, hàm retry API nằm ở file nào nhỉ?"* hoặc *"File config kia đang đặt port mấy?"*. Nếu hỏi thẳng vào cuộc trò chuyện chính, toàn bộ bước tìm kiếm và câu trả lời phụ đó sẽ **nằm vĩnh viễn trong Context Window** và làm nặng mọi lượt chat sau!

Antigravity có lệnh **`/btw <câu hỏi>`** (rẽ nhánh chỉ-đọc):
```text
/btw Logic retry cho API calls nằm ở đâu và tối đa mấy lần?
```
- **Cách hoạt động:** Antigravity rẽ nhánh tạm thời từ trạng thái hiện tại, tự đọc code/search để trả lời chính xác cho bạn **trong một tab Side Question riêng (App)** hoặc **thẻ nổi phía trên ô nhập (CLI)**.
- **Kết quả:** Mạch làm việc chính vẫn chạy bình thường, **0 dòng rác** lọt vào lịch sử chính! *(Khi conversation thật sự quá dài >20–30 bước thăm dò, chỉ cần chạy `/compact <focus>` để giữ tin nhắn mới và nén phần cũ).*

### 4.3 Nguyên tắc: Giữ gì, bỏ gì?

| ✅ Giữ lại                          | ❌ Bỏ đi                                    |
| ----------------------------------- | ------------------------------------------- |
| Decisions quan trọng (tech choices) | Các bước debug trung gian                   |
| Trạng thái hiện tại                 | Code cũ đã bị thay thế                      |
| Files đã thay đổi                   | Tool outputs dài (scan results)             |
| Bugs/issues chưa fix                | Conversations thăm dò không dẫn đến kết quả |
| Convention đã thống nhất            | Giải thích lý thuyết đã hiểu                |

---

## 5. Kỹ thuật 4: Context Quarantine – "Cách ly" context bị nhiễm

### 5.1 Context Poisoning là gì?

**Context Poisoning** xảy ra khi thông tin **sai hoặc lỗi thời** trong conversation khiến Agent bị "nhiễm" — liên tục sinh code sai theo thông tin sai đó.

```mermaid
flowchart TD
    A["💬 Tin nhắn sai/cũ<br/>lẫn trong conversation"] --> B["🤖 Agent đọc<br/>thông tin sai"]
    B --> C["❌ Agent sinh code<br/>dựa trên info sai"]
    C --> D["🗣️ Bạn sửa lại"]
    D --> E["🤖 Agent sửa nhưng<br/>vẫn bị ảnh hưởng<br/>bởi info sai cũ"]
    E --> C

    style A fill:#ef4444,stroke:#dc2626,color:#fff
    style C fill:#ef4444,stroke:#dc2626,color:#fff
    style E fill:#ef4444,stroke:#dc2626,color:#fff
```

### 5.2 Dấu hiệu nhận biết Context Poisoning

| 🚩 Dấu hiệu                                  | Ví dụ                                                        |
| -------------------------------------------- | ------------------------------------------------------------ |
| Agent lặp lại cùng một lỗi dù đã sửa         | Fix xong bug A, làm feature mới lại mắc bug A                |
| Agent tham chiếu file/function không tồn tại | "Tôi sẽ import từ `utils/helpers.ts`" (file này không có)    |
| Agent trộn lẫn 2 approaches                  | Lúc dùng Tailwind, lúc dùng CSS Modules trong cùng component |
| Agent "quên" quyết định gần đây              | Bạn vừa nói "dùng useState", Agent tạo Redux store           |
| Agent sinh code ngày càng kém                | Quality giảm dần theo thời gian conversation                 |

### 5.3 Cách xử lý: Context Quarantine (Dùng Revert / Fork / New Conversation)

**Bước 1: Dừng lại ngay** — Bấm **Stop** (`Esc`/`Ctrl+C`). Đừng cố cãi nhau sửa lỗi trong mạch chat đã bị nhiễm.

**Bước 2: Chọn 1 trong 2 lối thoát sạch:**
- **Nếu lỗi mới xảy ra 1–2 lượt gần đây:** Dùng nút **Revert** trên tin nhắn trước đó (trong App) hoặc gõ **`/rewind`** (trên CLI) để **xoá sạch nhánh thử nghiệm sai** khỏi lịch sử và sửa lại prompt gốc! *(Bạn cũng có thể dùng **Fork** / `/fork` để thử hướng khác song song).*
- **Nếu cả phiên dài đã bị rối:** Tạo một bản tổng kết sạch (hoặc lưu `handoff.md`), rồi bấm **New Conversation (`Cmd/Ctrl + N` / `/clear`)**:

```text
Tóm tắt lại trạng thái THỰC TẾ trên ổ cứng lúc này (chỉ giữ quyết định cuối cùng và những phần đã chạy đúng, KHÔNG nhắc lại các hướng đã bỏ):
- Đã hoàn thành đúng: ...
- Quyết định cuối cùng: ...
- Việc tiếp theo cần làm: ...
```

**Bước 3: Mở conversation MỚI** (`AGENTS.md` tự nạp sẵn) và bắt đầu sạch sẽ:

```text
Đọc @handoff.md và tiếp tục với task: [task cụ thể]
```

### 5.4 Khi nào nên Quarantine vs Compact?

```mermaid
flowchart TD
    A["Agent cho kết quả<br/>không tốt"] --> B{"Agent sửa được<br/>khi bạn nhắc?"}

    B -->|"Có, sửa đúng"| C["✅ Chỉ cần nhắc lại<br/>Tiếp tục bình thường"]

    B -->|"Không, lặp lại lỗi"| D{"Lỗi cùng loại<br/>lặp lại >2 lần?"}

    D -->|"Không"| E["📝 Compact context<br/>(Kỹ thuật 1)"]

    D -->|"Có, >2 lần"| F["🔴 Context bị poisoned!<br/>→ QUARANTINE"]

    F --> G["1. Tạo clean summary"]
    G --> H["2. Mở conversation MỚI"]
    H --> I["3. Inject clean context"]

    style C fill:#10b981,stroke:#059669,color:#fff
    style E fill:#f59e0b,stroke:#d97706,color:#000
    style F fill:#ef4444,stroke:#dc2626,color:#fff
```

---

## 6. Tổng hợp: Chọn kỹ thuật nào, khi nào?

### Decision Tree

```mermaid
flowchart TD
    START["🤔 Tình huống?"] --> Q1{"Bắt đầu<br/>phiên mới?"}

    Q1 -->|"Có"| A1["📖 Đọc handoff.md<br/>+ AGENTS.md"]

    Q1 -->|"Không"| Q2{"Conversation<br/>đã dài >30 phút?"}

    Q2 -->|"Chưa"| A2["✅ Tiếp tục<br/>bình thường"]

    Q2 -->|"Rồi"| Q3{"Agent còn<br/>chính xác?"}

    Q3 -->|"Có"| A3["📝 Compact context<br/>Tiếp tục phiên"]

    Q3 -->|"Không"| Q4{"Lỗi lặp lại<br/>>2 lần?"}

    Q4 -->|"Không"| A3

    Q4 -->|"Có"| A4["🔴 Quarantine!<br/>Mở phiên mới"]

    Q1 -.->|"Kết thúc phiên"| A5["📝 Tạo handoff.md"]

    style A1 fill:#10b981,stroke:#059669,color:#fff
    style A3 fill:#f59e0b,stroke:#d97706,color:#000
    style A4 fill:#ef4444,stroke:#dc2626,color:#fff
    style A5 fill:#3b82f6,stroke:#2563eb,color:#fff
```

### Bảng tóm tắt công cụ quản lý Context Antigravity 2026

| Kỹ thuật / Lệnh | Khi nào dùng | Cách thực hiện | Kết quả |
|---|---|---|---|
| **`/compact [focus]`** | Vừa xong khám phá / milestone | Gõ `/compact` hoặc `/compact <focus>` | Tự nén thành checkpoint ngay trong phiên |
| **`/btw <question>`** | Hỏi nhanh câu phụ | Gõ `/btw ...` | Trả lời ở tab phụ, 0 làm bẩn lịch sử chính |
| **`/context` (CLI)** | Kiểm tra % token đang dùng | Gõ `/context` | Xem phân bổ Messages, Rules, MCP, Skills |
| **`Revert` / `/rewind`** | Agent đi nhầm 1–2 lượt | Bấm **Revert** (App) / `/rewind` (CLI) | Cắt bỏ nhánh sai trước khi nó đầu độc context |
| **`handoff.md`** | Cuối ngày / đổi phiên / đổi máy | Yêu cầu Agent ghi `handoff.md` | Bàn giao sạch sẽ cho phiên mới |
| **Quarantine (`New`)** | Phiên dài bị nhiễm lặp lỗi | Mở phiên mới (`Cmd/Ctrl+N`) + `@handoff.md` | Reset hoàn toàn về RAM sạch |

---

## 7. Thực hành: Workflow phiên Vibe Coding tối ưu

### Checklist cho mỗi phiên

**🌅 Bắt đầu phiên:**

- [ ] Đọc `handoff.md` (nếu có) hoặc `PLAN.md`
- [ ] Prompt: "Đọc AGENTS.md và handoff.md, tiếp tục..."

**🔨 Trong phiên:**

- [ ] Hỏi chuyện bên lề → dùng **`/btw`**
- [ ] Vừa xong giai đoạn khám phá code/tài liệu → chạy **`/compact [focus]`**
- [ ] Agent vừa rẽ nhầm hướng → bấm **Revert** (`/rewind`) ngay lập tức
- [ ] Context dài có dấu hiệu lặp lỗi >2 lần → Quarantine (mở phiên mới)

**🌙 Kết thúc phiên:**

- [ ] Tạo `handoff.md` mới
- [ ] Cập nhật `PLAN.md` (đánh dấu tasks done)
- [ ] Cập nhật `AGENTS.md` nếu có convention mới

### Ví dụ 1 ngày Vibe Coding tối ưu

```text
09:00 - Bắt đầu
  └─ Đọc handoff.md + AGENTS.md
  └─ Tiếp tục Timer component (từ phiên trước)

09:30 - Xong Timer, bắt đầu ScoreBoard
  └─ Agent vẫn tốt, tiếp tục

10:00 - Context bắt đầu dài
  └─ Compact context (Kỹ thuật 1)
  └─ Tiếp tục trong cùng phiên

10:30 - Xong ScoreBoard, chuyển sang ResultScreen
  └─ Agent vẫn ổn sau compact

11:00 - Agent bắt đầu quên convention
  └─ Compact lần 2

11:30 - Agent lặp lỗi (dùng inline style thay vì Tailwind)
  └─ 🔴 QUARANTINE! Mở conversation mới
  └─ Inject clean context + handoff

12:00 - Kết thúc buổi sáng
  └─ Tạo handoff.md
  └─ Cập nhật PLAN.md
```

---

## 📝 Tóm tắt bài học

| Kỹ thuật | Ý tưởng cốt lõi | Công cụ trong Antigravity |
|---|---|---|
| **Compaction** | "Nén" lịch sử thành checkpoint giữ quyết định & file paths | **`/compact [focus]`** |
| **Side Question** | Hỏi phụ chỉ-đọc không làm bẩn mạch chính | **`/btw <question>`** |
| **Handoff** | Bàn giao context xuyên phiên / xuyên ngày | **`handoff.md`** + **`@handoff.md`** |
| **Quarantine** | Cắt nhánh sai hoặc reset RAM khi context bị "nhiễm" | **Revert (`/rewind`)** hoặc **New Conversation** |

**Nguyên tắc chung:** Đừng đợi Agent "quên" rồi mới xử lý. **Chủ động** compact và handoff **trước** khi vấn đề xảy ra.

---

## ⏭️ Bài tiếp theo

[**Bài 4: Just-in-Time Context – Chỉ cho Agent biết điều cần biết**](lesson-04-just-in-time-context.md) — Bạn sẽ học cách cắt giảm mạnh lượng token đọc thừa bằng Targeted File References (`@`, Quote), Layered Context, và Smart Prompting.

---

_📚 Context Engineering · Google Antigravity: Xây dựng AI Agent, AI App & Vibe Coding_
