# 📘 Bài 4: Just-in-Time Context – Chỉ cho Agent biết điều cần biết

> **Section:** Context Engineering – Giúp AI Agent "Nhớ" & Tối Ưu Token  
> **Thời lượng:** 35-45 phút  
> **Yêu cầu:** Đã học Bài 3 – Kỹ thuật Summarize Context

---

## 🎯 Mục tiêu bài học

Sau bài này, bạn sẽ:

- ✅ Hiểu rõ tác hại của **Context Inflation** (Bùng nổ context) gây nhiễu Agent.
- ✅ Làm chủ nguyên tắc **"Minimal Viable Context" (MVC)** để tối ưu hóa token.
- ✅ Thành thạo kỹ thuật **`@-mentions`** và **Quote (`Cmd/Ctrl + L`)** trong Antigravity thay cho copy-paste hay đếm dòng thủ công.
- ✅ Thiết kế mô hình **Layered Context** (Context phân tầng) 3 lớp cho mọi task.
- ✅ Biết cách viết **Smart Prompts** và tận dụng **Rules/Instructions** để cắt giảm tối đa lượng token đọc thừa.
- ✅ Tự tin thực hành kiểm soát token cost mà không ảnh hưởng tới chất lượng code.

---

## 1. Vấn đề: "Context Inflation" – Khi cái gì cũng nhét vào context

### 1.1 Bạn đã từng gieo "nhiễu" cho Agent chưa?

Khi làm việc với các Agent AI tiên tiến như Antigravity, chúng ta thường có xu hướng cực đoan: **Sợ Agent thiếu hiểu biết nên nạp tất cả mọi thứ vào prompt**.

```text
🗣️ Ví dụ prompt tệ:
"Tôi đang phát triển dự án này. Hãy đọc toàn bộ code của dự án và tìm giúp tôi tại sao khi bấm vào nút 'Luyện tập' ở trang chủ nó không chuyển hướng sang trang Quiz. Tôi không nhớ file đó ở đâu, bạn tự tìm nhé."
```

Khi nhận yêu cầu này, Agent sẽ phải dùng công cụ scan toàn bộ thư mục, đọc hàng chục file code từ components, hooks cho đến configs.

```mermaid
graph TD
    A["🗣️ Prompt: 'Tìm lỗi giúp tôi, đọc hết dự án đi'"] --> B["🔍 Agent scan toàn bộ thư mục"]
    B --> C["📂 Đọc 30+ files code (nhét vào Context RAM)"]
    C --> D["⚠️ Context Window phình to (100K+ tokens)"]
    D --> E["🔴 Agent bị loãng thông tin, phản hồi chậm, sinh code sai convention"]

    style A fill:#fbbf24,stroke:#f59e0b,color:#000
    style D fill:#ef4444,stroke:#dc2626,color:#fff
    style E fill:#ef4444,stroke:#dc2626,color:#fff
```

### 1.2 Ba hậu quả nghiêm trọng của Context Inflation

1. **Token bùng nổ (Tốn chi phí):** Mỗi tin nhắn bạn gửi đi kèm theo toàn bộ lịch sử và các file đã đọc trước đó. Nếu context nặng 80,000 tokens, chỉ cần chat qua lại 5 lượt, bạn đã tiêu tốn **400,000 tokens**!
2. **Suy giảm chất lượng (Hallucination & Loãng):** LLM càng phải đọc nhiều thông tin không liên quan thì khả năng bỏ sót chi tiết quan trọng (Lost in the Middle) càng cao. Agent dễ sinh code sai logic, import nhầm file hoặc dùng nhầm biến.
3. **Phản hồi chậm chạp:** Thời gian xử lý (Reasoning & Generation) của model tỷ lệ thuận với lượng token đầu vào. Context quá lớn khiến bạn phải chờ đợi lâu cho mỗi response.

---

## 2. Nguyên tắc vàng: "Minimal Viable Context" (MVC)

### 2.1 Định nghĩa MVC

> **Minimal Viable Context (Context tối thiểu khả dụng)** là nguyên tắc: **Chỉ cung cấp đúng và đủ thông tin cần thiết nhất để Agent hoàn thành nhiệm vụ hiện tại.**

Thay vì mang cả thư viện tài liệu đi thi, bạn chỉ mang đúng trang giấy chứa công thức cần dùng.

```text
┌─────────────────────────────────────────────────────────┐
│                    CONTEXT WINDOW                       │
│                                                         │
│  ❌ Context Inflation:                                   │
│  [ AGENTS.md ] [ Code A ] [ Code B ] [ Code C ] [ Code D ] [ Code E ] [ Code F ] │
│  👉 Tốn 80,000 tokens - Agent bị rối thông tin.         │
│                                                         │
│  ✅ Minimal Viable Context (MVC):                       │
│  [ AGENTS.md ] [ File cần sửa: Code A ] [ File liên quan: Code B ]             │
│  👉 Chỉ 5,000 tokens - Agent tập trung, code cực chuẩn.  │
└─────────────────────────────────────────────────────────┘
```

### 2.2 So sánh hiệu quả tư duy

| Tiêu chí            | ❌ Context Inflation (Cũ)            | ✅ Minimal Viable Context (Mới)         |
| ------------------- | ------------------------------------ | --------------------------------------- |
| **Lượng thông tin** | Toàn bộ source code + toàn bộ assets | Chỉ những file trực tiếp chịu ảnh hưởng |
| **Cách chọn file**  | Để Agent tự quét hoặc dump bừa       | Chọn lọc thủ công qua relative path     |
| **Token tiêu thụ**  | Cực kỳ nhiều (~50K - 100K tokens)    | Rất ít (~3K - 8K tokens)                |
| **Độ chính xác**    | Trung bình (Dễ lẫn lộn files)        | Rất cao (Tập trung tối đa)              |
| **Tốc độ phản hồi** | Chậm (Chờ xử lý context lớn)         | Nhanh chóng (Gần như tức thì)           |

---

## 3. Kỹ thuật 1: Targeted File References – Tham chiếu đích danh

Đây là kỹ thuật cơ bản nhất nhưng lại đem lại hiệu quả tiết kiệm token lớn nhất.

### 3.1 Sử dụng `@`-mentions (Gửi đường dẫn, không dump cả file!)

Trong Antigravity App và CLI, gõ ký tự **`@`** sẽ gợi ý tên file, thư mục, rule hoặc cuộc hội thoại cũ. Điểm thông minh của `@` là **chỉ truyền đường dẫn file** vào prompt (không dán nguyên nội dung file), giúp Agent tự mở đọc đúng phần cần thiết mà không làm rác lịch sử chat.

- **Prompt kiểu cũ:** _"Sửa lỗi nút Timer không đếm ngược"_
- **Prompt kiểu JIT:** _"Sửa lỗi Timer không đếm ngược trong `@src/components/Timer.tsx`"_

### 3.2 Chọn chính xác đoạn cần sửa bằng Quote (`Cmd + L` / `Ctrl + L`)

Khi file code hoặc tài liệu PDF rất dài (ví dụ 1000 dòng), bạn **không cần tự ngồi đếm từng dòng** kiểu *"từ dòng 120 đến 150"* như trước!

Trong **Antigravity App**, bạn chỉ cần:
1. Mở file (hoặc trang web trong Built-in Browser, hoặc file PDF) ở Side Panel.
2. **Bôi đen đúng đoạn/hàm cần sửa** và bấm **`Quote`** (hoặc phím tắt **`Cmd + L`** trên macOS / **`Ctrl + L`** trên Windows/Linux).
3. Đoạn trích kèm tên file sẽ tự động chèn gọn gàng vào ô chat!

*(Mẹo: nếu dùng CLI hoặc viết script không chọn chuột được, bạn vẫn có thể nói tên hàm, ví dụ *"sửa hàm `calculateBonus` trong `@src/utils/scoreHelper.ts`"*).*

---

## 4. Kỹ thuật 2: Layered Context – Mô hình phân tầng thông tin

Để áp dụng MVC một cách hệ thống, chúng ta tổ chức context thành **3 tầng** rõ rệt:

```mermaid
graph TD
    subgraph "Mô hình Layered Context"
        L1["🔹 Layer 1: Core Context (AGENTS.md, ARCHITECTURE.md)<br/>Định hình quy tắc chung & Bản đồ dự án (~1K tokens)"]
        L2["🟢 Layer 2: Active Context (Working Files)<br/>Các file cụ thể đang được chỉnh sửa hoặc đọc (~3K-5K tokens)"]
        L3["🔸 Layer 3: Dynamic Context (Grep/Search output)<br/>Chỉ nạp thêm khi cần tra cứu thông tin liên quan (~1K tokens)"]
    end

    L1 --> L2
    L2 --> L3

    style L1 fill:#eff6ff,stroke:#3b82f6,stroke-width:2px,color:#1e3a8a
    style L2 fill:#f0fdf4,stroke:#10b981,stroke-width:2px,color:#064e3b
    style L3 fill:#fffbeb,stroke:#f59e0b,stroke-width:2px,color:#78350f
```

### 4.1 Chi tiết 3 tầng context:

- **Layer 1: Core Context (Luôn mang theo)**
  - _Nội dung:_ [AGENTS.md](lesson-02-project-context-documents.md#3-agentsmd--file-quan-trọng-nhất) và [ARCHITECTURE.md](lesson-02-project-context-documents.md#4-architecturemd--bản-đồ-dự-án).
  - _Mục đích:_ Giúp Agent hiểu quy tắc viết code (conventions) và kiến trúc tổng quan mà không cần scan code thực tế.
  - _Dung lượng:_ Cực kỳ nhẹ (~500 - 1000 tokens).

- **Layer 2: Active Context (Tải khi làm việc)**
  - _Nội dung:_ File bạn đang code chính + các file phụ thuộc trực tiếp (ví dụ: file Component và file CSS/Types liên quan).
  - _Mục đích:_ Cung cấp chi tiết triển khai cụ thể để Agent tiến hành sửa đổi.
  - _Dung lượng:_ Vừa phải (~2K - 5K tokens).

- **Layer 3: Dynamic Context (Tải khi cần tìm kiếm)**
  - _Nội dung:_ Kết quả từ lệnh `grep_search` hoặc danh sách file từ `list_dir`.
  - _Mục đích:_ Khi Agent cần tìm kiếm một hàm helper hoặc xem cấu trúc folder con để tạo file mới.
  - _Dung lượng:_ Tạm thời, biến mất khi hết task.

> [!IMPORTANT]
> **Quy tắc vàng:** Không bao giờ nạp Layer 3 trực tiếp dưới dạng file code đầy đủ vào context nếu chưa xác định chính xác file đó có cần sửa đổi hay không.

---

## 5. Kỹ thuật 3: Smart Prompting để tối ưu token

Cách bạn diễn đạt prompt ảnh hưởng rất lớn đến số lượng token mà Agent sinh ra ở phần phản hồi (Output tokens).

### 5.1 Chỉ định output ngắn gọn, có cấu trúc

Yêu cầu Agent tránh giải thích dông dài và chỉ trả về đoạn code thay đổi hoặc file diff.

```text
🗣️ Prompt mẫu:
"Hãy sửa hàm formatCurrency trong src/utils/format.ts để handle thêm tiền tệ VND:
- Yêu cầu: Trả về phần code thay đổi dưới dạng diff hoặc chỉ viết lại hàm formatCurrency. Không viết lại toàn bộ file."
```

- **Không tối ưu:** Agent viết lại cả file 300 dòng → Tốn 2,500 output tokens.
- **Có tối ưu:** Agent chỉ viết đúng hàm 10 dòng → Chỉ tốn 150 output tokens.

### 5.2 Sử dụng Path Reference thay vì Copy-Paste thủ công

Đừng bao giờ copy nội dung code từ file rồi dán thẳng vào ô chat. Hãy dùng tính năng `@`-mentions hoặc Quote (`Cmd/Ctrl + L`) của Antigravity. Khi bạn paste code thủ công, hệ thống khó tối ưu hóa và dễ tạo ra các bản sao context trùng lặp.

---

## 6. Kỹ thuật 4: Tận dụng Rules/Instructions thay vì nhắc lại

### 6.1 Sự lãng phí khi nhắc lại convention

Nhiều developer có thói quen viết các dòng này trong mọi prompt:

- _"Hãy viết code bằng TypeScript"_
- _"Nhớ dùng Tailwind CSS nhé"_
- _"Đặt tên component theo kiểu PascalCase"_

Mỗi lần nhắc lại như vậy tốn khoảng 50 - 100 tokens. Qua 100 lượt chat, bạn mất **5,000 - 10,000 tokens** chỉ để nói những điều hiển nhiên.

### 6.2 Giải pháp: Dùng Rules hệ thống của Antigravity

Trong Antigravity, bạn cấu hình Rules ở **`AGENTS.md` / `GEMINI.md`** (không frontmatter, luôn bật) hoặc **`.agents/rules/*.md`** (có YAML frontmatter với 4 chế độ `always_on`, `model_decision`, `glob`, `manual`). Nhờ vậy chỉ những rule liên quan đến file đang sửa mới tự kích hoạt (trong ngân sách tối đa 20,000 tokens).

```mermaid
flowchart LR
    A["⚙️ Thiết lập Rules một lần<br/>(React, TS, Tailwind)"] --> B["💬 Gõ prompt ngắn gọn:<br/>'Thêm nút Share component'"]
    B --> C["🤖 Agent tự động đọc Rules ngầm<br/>& viết code chuẩn TS/Tailwind"]

    style A fill:#10b981,stroke:#059669,color:#fff
    style B fill:#3b82f6,stroke:#2563eb,color:#fff
```

Nhờ có Rules, prompt của bạn cực kỳ sạch sẽ và chỉ tập trung vào nghiệp vụ (business logic) của task đó.

---

## 7. Demo thực tế: So sánh Token Cost và chất lượng code

Hãy cùng so sánh hai cách tiếp cận khi thực hiện cùng một task: **"Thêm hiệu ứng hover và âm thanh khi click cho nút chọn đáp án ở QuizCard.tsx"**.

### 7.1 Trường hợp A: Không áp dụng JIT Context (Để Agent tự quét)

- **Prompt:** _"Tôi muốn thêm hiệu ứng hover và âm thanh khi click cho QuizCard. Bạn làm giúp tôi nhé."_
- **Hành động của Agent:**
  1. Quét toàn bộ thư mục `src/` để tìm file `QuizCard.tsx`.
  2. Đọc toàn bộ file `QuizCard.tsx` (800 dòng).
  3. Đọc thêm `App.tsx`, `index.css`, `soundHelper.ts` để chắc chắn.
  4. Trả về toàn bộ file `QuizCard.tsx` đã sửa kèm giải thích chi tiết.
- **Token tiêu thụ:**
  - Input: **45,000 tokens** (do đọc nhiều file thừa và scan thư mục).
  - Output: **6,000 tokens** (viết lại cả file dài).
  - **Tổng chi phí:** ~51,000 tokens.

### 7.2 Trường hợp B: Áp dụng JIT Context (Just-in-Time)

- **Prompt (kết hợp `@` + Quote `Cmd/Ctrl + L`):**
  ```text
  Hãy thêm hiệu ứng hover (dùng Tailwind) và âm thanh click (dùng hàm playClickSound từ @src/utils/audio.ts) vào phần nút chọn đáp án đã Quote bên dưới trong @src/components/QuizCard.tsx.
  Chỉ sửa đúng phần này, không thay đổi các component khác.
  ```
- **Hành động của Agent:**
  1. `AGENTS.md` đã tự nạp sẵn ở Layer 1 (~400 tokens).
  2. Agent mở đúng phần Quote trong `QuizCard.tsx` và chữ ký hàm `playClickSound` (~300 tokens).
  3. Viết code thay đổi (~200 tokens).
- **Ước tính dynamic context:**
  - Input đọc file mới: **~1,000 tokens** (cộng thêm fixed overhead hệ thống như system prompt, lazy MCP list, rules).
  - Output: **~250 tokens**.

> [!TIP]
> **Kết quả:** Loại bỏ hoàn toàn ~40,000+ tokens quét thư mục và đọc thừa, giúp Agent phản hồi gần như tức thì và tránh nhiễu sửa nhầm các file khác! *(Lưu ý: tỷ lệ tiết kiệm thực tế trên tổng hoá đơn phụ thuộc cả vào fixed system overhead & prompt caching).*

---

## 8. Thực hành: Tối ưu hoá Workflow với JIT Context

### 8.1 Checklist 4 bước trước khi gõ prompt (Quy tắc JIT)

Trước khi gửi bất kỳ yêu cầu nào cho Agent, hãy nhẩm nhanh checklist sau:

- [ ] **1. Đích danh (`@`):** Mình đã dùng `@` trỏ đúng file/tài liệu cần xử lý chưa?
- [ ] **2. Khoanh vùng (`Quote`):** Nếu file dài, đã bôi đen + nhấn `Cmd/Ctrl + L` hoặc nêu tên hàm cụ thể chưa?
- [ ] **3. Tiết kiệm Output:** Đã yêu cầu ngắn gọn thay vì viết lại toàn bộ file chưa?
- [ ] **4. Tận dụng Rules:** Quy tắc chung đã nằm trong `AGENTS.md` / `.agents/rules/` chưa? (Nếu chưa, sửa xong nhớ gõ `/learn`!).

### 8.2 Bài tập thực hành

Hãy mở dự án English Practice Hub của bạn và thực hiện task sau theo chuẩn JIT Context:

1. **Yêu cầu:** Thêm một hàm helper `shuffleArray` vào file `src/utils/arrayUtils.ts` để trộn các câu hỏi trắc nghiệm.
2. **Nhiệm vụ của bạn:**
   - Hãy viết một câu prompt tối ưu nhất áp dụng các kỹ thuật JIT đã học.
   - Đo thử số lượng token tiêu tốn của session đó so với một session bình thường trước đây.

---

## 📝 Tóm tắt bài học

| Khái niệm                        | Ý nghĩa cốt lõi                               | Cách triển khai                                                    |
| -------------------------------- | --------------------------------------------- | ------------------------------------------------------------------ |
| **Minimal Viable Context (MVC)** | Chỉ cung cấp thông tin tối thiểu cần thiết.   | Loại bỏ file thừa, tập trung vào file chính.                       |
| **Targeted References**          | Chỉ định chính xác file và đoạn cần sửa.     | Dùng `@filename` và **Quote (`Cmd/Ctrl + L`)** hoặc nêu tên hàm.   |
| **Layered Context**              | Phân tầng thông tin thành 3 lớp.              | Layer 1 (Core Docs) -> Layer 2 (Active Files) -> Layer 3 (Search). |
| **Smart Prompting**              | Tối ưu hóa prompt đầu vào và cấu trúc đầu ra. | Yêu cầu trả về code diff/đoạn code ngắn gọn.                       |
| **System Rules**                 | Tránh lặp lại các convention chung.           | Đưa convention vào Rules hệ thống/AGENTS.md.                       |

**Chìa khóa thành công:** Hãy làm việc với Agent giống như cách bạn giao việc cho một lập trình viên chuyên nghiệp: **Rõ ràng, trực diện, không lan man.**

---

## ⏭️ Bài tiếp theo

[**Bài 5: Knowledge Items & Memory – Bộ nhớ dài hạn trong Antigravity**](lesson-05-knowledge-items-memory.md) — Bạn sẽ học cách sử dụng Knowledge Items (KI) để lưu trữ các kiến thức cốt lõi bền vững xuyên suốt các cuộc hội thoại, giúp Agent không bao giờ quên kiến trúc dự án của bạn.

---

_📚 Context Engineering · Google Antigravity: Xây dựng AI Agent, AI App & Vibe Coding_
