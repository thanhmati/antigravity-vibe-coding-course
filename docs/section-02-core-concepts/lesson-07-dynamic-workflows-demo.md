# 🎬 Bài 2.7: Demo Dynamic Workflows (`/run-workflow`)

> **Section:** Section 2 · Core Concepts  
> **Thời lượng:** ~25 phút  
> **Loại:** 🎬 Thực hành / Demo  
> **Yêu cầu:** Đã hoàn thành Bài 2.6

---

## 🎯 Mục tiêu bài học

Sau bài thực hành này, bạn sẽ:

- ✅ Tự tay kích hoạt và phê duyệt một **Dynamic Workflow (`/run-workflow`)**
- ✅ Biết cách theo dõi tiến độ qua **Phases**, **Logs** và click mở từng **Agent Card** trong Side Panel
- ✅ Thực hành được cả 2 kịch bản phổ biến nhất: **Fan-out Parallel Audit** (cho cả Non-Dev & Dev) và **Test-then-Fix Pipeline**
- ✅ Biết cách **lưu lại script `.py`** để tái sử dụng cho những lần sau

---

## 1. Demo 1: Kiểm tra song song nhiều file / tài liệu (`parallel()`)

### Tình huống cho Non-Developer (Kiểm tra bộ tài liệu / bài viết)
Giả sử bạn có một thư mục `docs/` (hoặc chính khoá học này!) gồm nhiều file Markdown và muốn kiểm tra xem có link hỏng hoặc lỗi chính tả không. Nếu nhờ 1 Agent đọc hết 20 file một lượt, context sẽ đầy và Agent dễ bỏ sót.

Hãy thử câu lệnh sau trong **Antigravity App**:
```text
/run-workflow Tìm toàn bộ các file .md trong thư mục docs/section-01-foundation, giao cho mỗi file 1 agent đọc song song bằng model flash để kiểm tra lỗi chính tả và xem cấu trúc bài có đủ Mục tiêu + Tóm tắt không, trả về kết luận đúng 1 dòng cho mỗi file.
```

### Tình huống cho Developer (Review code song song theo từng file)
```text
/run-workflow Liệt kê các file TypeScript đã thay đổi so với nhánh main, giao cho mỗi file 1 agent kiểm tra song song lỗi unhandled exceptions (chỉ đọc file, dùng model flash), và tổng hợp đánh giá 1 dòng cho mỗi file.
```

### Quy trình quan sát từng bước:
1. **Duyệt Script:** Antigravity hiện hộp thoại *"Allow running this workflow script?"* kèm đoạn mã Python có `phase("Discover")` và `phase("Review")` với `parallel(...)`. Bạn kiểm tra xem nó chỉ đọc file hay có sửa gì không → bấm **Yes, allow this time**.
2. **Theo dõi Live:** Trên luồng chat xuất hiện thẻ `workflow · Review · 3/5 agents`, chạy ngầm nên bạn vẫn có thể đọc hoặc làm việc khác. Mở **Overview > Background Tasks** để xem toàn cảnh.
3. **Click vào từng Agent Card:** Bấm vào bất kỳ thẻ agent nào để mở cuộc trò chuyện riêng của nó ở Side Panel (xem nó đọc file gì, hoặc phê duyệt quyền nếu nó hỏi).
4. **Kết quả sạch sẽ:** Khi hoàn tất, Agent chính chỉ nhận đúng danh sách kết luận 1 dòng gọn gàng mà **không hề bị rác bởi hàng nghìn dòng nội dung file trung gian**!

---

## 2. Demo 2: Quy trình 2 giai đoạn `Discover → Fix & Verify` (`pipeline()`)

Khi các agent cần **sửa code chạm vào cùng một bộ test**, chạy song song không cô lập sẽ đụng nhau. Lúc này Dynamic Workflow hỗ trợ 2 cách cực hay:
- Dùng `workspace="branch"` để cấp cho mỗi agent sửa code một **Git Worktree riêng**.
- Hoặc dùng `pipeline()` xử lý tuần tự từng lỗi một (viết test fail trước → sửa code → test xanh).

### Câu lệnh mẫu thực hành:
```text
/run-workflow Tạo 1 Reviewer agent kiểm tra các file trong src/billing để lập danh sách lỗi logic. Sau đó chạy song song mỗi lỗi 1 Fixer agent trong workspace cô lập (branch) để sửa và chạy unit test. Cuối cùng hỏi lại chính Reviewer agent ban đầu xác nhận mọi lỗi đã được xử lý triệt để.
```

Điểm tuyệt vời của Dynamic Workflows ở đây là biến `a = agent(...)` có thể giữ trạng thái **multi-turn**: chính Reviewer ban đầu nhớ rõ mình đã bắt lỗi gì để nghiệm thu lại ở bước cuối!

---

## 3. Mẹo tái sử dụng Workflow hay dùng hằng tuần

Nếu bạn có một workflow hay chạy định kỳ (ví dụ kiểm tra link trước khi publish, hoặc audit bảo mật trước khi release), bạn không cần bắt Agent viết lại script mỗi lần:
1. Sau khi chạy thành công, nhắn: *"Hãy lưu workflow script vừa rồi vào file `scripts/review-docs.py`."*
2. Lần sau chỉ cần gõ:
   ```text
   /run-workflow Run scripts/review-docs.py
   ```
   *(Antigravity vẫn hỏi bạn xác nhận chạy script trước khi thực thi để đảm bảo an toàn).*

---

## 📝 Tóm tắt bài học

- **`/run-workflow`** phù hợp nhất khi công việc chia thành **nhiều mục độc lập** (*1 agent/file*) hoặc **chuỗi bước có cấu trúc rõ ràng** (*Discover → Fix → Verify*).
- Luôn yêu cầu kết quả ngắn gọn (ví dụ *"1 dòng cho mỗi file"*), chọn `model="flash"` (nhẹ/nhanh) cho tác vụ kiểm tra số lượng lớn, và dùng `workspace="branch"` nếu nhiều agent cùng sửa file.

---

## ⏭️ Bài tiếp theo

**[Bài 2.8: Agent Skills là gì? Chuẩn mở `agentskills.io`](lesson-08-agent-skills-standard.md)** — Khám phá tiêu chuẩn đóng gói kỹ năng tái sử dụng giữa mọi bề mặt Antigravity và cộng đồng AI Agent quốc tế.

---

*📚 Section 2 · Core Concepts · Google Antigravity: Xây dựng AI Agent, AI App & Vibe Coding*
