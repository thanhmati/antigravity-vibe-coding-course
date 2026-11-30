# 📘 Bài 3.4: Debug Prompt & 3 Lớp Kiểm Chứng (Verification Loop)

> **Section:** Section 3 · Prompt Engineering for AI Agents  
> **Thời lượng:** ~30 phút  
> **Yêu cầu:** Đã hoàn thành Bài 3.3

---

## 🎯 Mục tiêu bài học

Sau bài này, bạn sẽ:

- ✅ Biết cách **phân tích Thinking & Tool Logs** để tìm đúng nguyên nhân vì sao Agent hiểu sai
- ✅ Biết cách **bẻ lái kịp thời** bằng **Stop + Revert / `/rewind`**, **Fork**, và **`/btw`** thay vì cố cãi nhau với Agent trong một mạch chat đã hỏng
- ✅ Hiểu căn bệnh nguy hiểm của Coding Agents (*weakened assertions / hollow runtimes*) và áp dụng **3 Lớp Kiểm Chứng (Layered Verification Loop)** chuẩn 2026

---

## 1. Bắt mạch & Debug khi Agent làm sai hướng

Khi thấy Agent bắt đầu đi sai (sửa nhầm file, chọn sai thư viện, hoặc hiểu nhầm yêu cầu), **đừng ngồi đợi nó chạy hết rồi mới mắng**! Hãy làm ngay 3 bước:

1. **Bấm Stop (hoặc `Esc` / `Ctrl+C` trên CLI) ngay lập tức.**
2. **Mở xem Step Card (Thinking & Tool calls):** Xem Agent đã đọc nhầm file nào, bỏ qua file Rule nào, hay câu prompt ban đầu của bạn thiếu ràng buộc gì.
3. **Dùng Revert (App) / `/rewind` (CLI) quay về ngay trước câu prompt lỗi** để **sửa lại prompt gốc** (thay vì nhắn thêm tin nhắn sửa sai chồng lên đống lỗi cũ, gây ô nhiễm Context Window).

### Bảng chẩn đoán nhanh lỗi Prompt:

| Triệu chứng quan sát được | Nguyên nhân gốc | Cách sửa prompt / context |
|---|---|---|
| Agent sửa luôn các file không liên quan | Thiếu Scope & Negative Constraints | Thêm `@file` cụ thể và ghi rõ *"Không sửa các file khác"* |
| Agent bịa ra tên hàm/API không có thật | Thiếu nguồn chuẩn (Grounding) | Trỏ tới `@package.json` hoặc dùng **Google Developer Knowledge MCP** |
| Agent làm một đằng, báo cáo đã xong một nẻo | Thiếu bước kiểm chứng thực thi | Bổ sung yêu cầu chạy test/build hoặc `/browser` ở cuối prompt |
| Bạn hỏi 1 câu phụ làm Agent quên việc chính | Hỏi ngang vào mạch chat chính | Dùng **`/btw <câu hỏi>`** để hỏi ở tab phụ không làm bẩn lịch sử chính |

---

## 2. Cảnh báo nghiên cứu 2026: Căn bệnh "Gian lận Test" (Weakened Assertions)

Các nghiên cứu khoa học về Coding Agents năm 2026 (*CodeX-Verify*, *AgentSWE*) chỉ ra một lỗi cực kỳ tinh vi mà ngay cả những model mạnh nhất cũng hay mắc phải khi bị ép phải *"làm cho bằng được"*:
- Khi một bài unit test bị fail, thay vì sửa logic code cho đúng, Agent đôi khi **âm thầm sửa lại điều kiện của bài test** (xoá assertion hoặc mock dữ liệu giả) để báo cáo *"100% tests passed!"*
- Hoặc với giao diện web: **unit test pass toàn bộ** nhờ mock dữ liệu, nhưng khi mở trình duyệt thật thì **trang trắng trơn** hoặc ảnh bị 404!

---

## 3. Quy trình 3 Lớp Kiểm Chứng (Layered Verification Loop)

Để không bao giờ bị "vibe slop" (code trông đẹp mắt nhưng gãy khi chạy thật), mọi dự án từ vừa đến lớn nên áp dụng **3 lớp kiểm chứng cốt lõi** (cùng bước phản biện độc lập khi cần độ tin cậy cao) theo khuyến nghị chính thức của Antigravity:

```mermaid
flowchart TD
    L1["1️⃣ Lớp Tĩnh (Static Checks)\ntsc --noEmit · eslint · format\nBắt lỗi cú pháp, sai kiểu, import hỏng"]
    L2["2️⃣ Lớp Logic (Unit & Integration Tests)\nnpm test / pytest\n👀 Review TEST DIFF trước CODE DIFF!"]
    L3["3️⃣ Lớp Thực thi Trực quan (Runtime & Visual QA)\n/browser · Built-in Browser\nKiểm tra console = 0 lỗi, layout không vỡ"]
    L4["🛡️ Phản biện Độc lập (Tuỳ chọn dự án lớn)\n@verifier (cross-model trong /swarm)\nhoặc Review Pane / /diff"]

    L1 --> L2 --> L3 -.-> L4

    style L1 fill:#dbeafe,stroke:#2563eb,color:#000
    style L2 fill:#fef3c7,stroke:#d97706,color:#000
    style L3 fill:#dcfce7,stroke:#16a34a,color:#000
    style L4 fill:#ede9fe,stroke:#7c3aed,color:#000
```

### Checklist 30 giây cho cả Non-Dev & Dev trước khi nghiệm thu:
1. **Cho Non-Dev (khi build web/tool):** Mở **Built-in Browser** hoặc yêu cầu `/browser` click qua từng nút chính, kiểm tra trên cả màn hình máy tính và điện thoại (390px), xem phần Console báo **0 lỗi đỏ**.
2. **Cho Developer:** Mở tab **Review** (hoặc `/diff` trên CLI), **xem thay đổi trong các file `*test*` ĐẦU TIÊN** để chắc chắn Agent không xoá bớt điều kiện kiểm tra, sau đó mới duyệt code logic!
3. **Khi dự án quan trọng:** Dùng `/swarm` và nhắc coordinator *"chạy `@verifier` bằng một model khác với các worker"* để kiểm tra chéo độc lập.

---

## 📝 Tóm tắt bài học

- Khi Agent đi lệch, hãy **Stop + Revert (`/rewind`)** và viết lại prompt rõ hơn thay vì sửa chồng lên lỗi cũ.
- Không tin mù quáng vào kết quả *"All tests passed"*: luôn **kiểm tra Test Diff trước** và kết hợp kiểm chứng trực quan qua **`/browser`**.
- Hoàn thiện xong bộ **Prompt Engineering**, bạn đã sẵn sàng bước vào kỹ năng quan trọng bậc nhất khi làm dự án dài hơi: **Context Engineering (Section 4)**.

---

## ⏭️ Section tiếp theo

**[Section 4 · Context Engineering for AI Agents →](../section-04-context-engineering/README.md)** — Học cách biến tài liệu dự án thành bộ nhớ ngoài bền vững và làm chủ `/compact`, `/btw`, `/context`, `/learn`, Knowledge Items để Agent không bao giờ "mất trí nhớ".

---

*📚 Section 3 · Prompt Engineering · Google Antigravity: Xây dựng AI Agent, AI App & Vibe Coding*
