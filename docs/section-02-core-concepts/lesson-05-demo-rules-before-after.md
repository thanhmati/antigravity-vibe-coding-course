# 🎬 Bài 2.5: Demo Rules: Trước vs Sau & Lệnh `/learn`

> **Section:** Section 2 · Core Concepts  
> **Thời lượng:** ~20 phút  
> **Loại:** 🎬 Thực hành / Demo  
> **Yêu cầu:** Đã hoàn thành Bài 2.4

---

## 🎯 Mục tiêu bài học

Sau bài thực hành này, bạn sẽ:

- ✅ Thấy tận mắt **sự khác biệt Trước vs Sau** khi áp dụng `AGENTS.md` và `.agents/rules/*.md`
- ✅ Biết cách kiểm tra xem **Rules nào đang được Antigravity nạp** trong App và IDE
- ✅ Thành thạo lệnh **`/learn`** — biến mọi lần bạn phải nhắc nhở/sửa lỗi Agent thành Rule hoặc Skill bền vững chỉ với 1 lệnh

---

## 1. Demo Trước vs Sau khi áp dụng Rules

Hãy thử trên một tình huống thực tế mà cả **Non-Dev** lẫn **Dev** đều gặp: **Tạo báo giá / Trang sản phẩm theo chuẩn riêng**.

### ❌ TRƯỚC KHI CÓ RULES (Prompt tay mỗi lần)
Bạn mở cuộc trò chuyện mới và gõ:
```text
Tạo giúp tôi trang giới thiệu gói dịch vụ SaaS có 3 mức giá (Basic, Pro, Enterprise).
```
**Kết quả thường gặp:**
- Lúc Agent viết tiếng Anh, lúc viết tiếng Việt pha tiếng Anh.
- Dùng đơn vị tiền tệ `$` thay vì `VNĐ` (hoặc không kèm VAT).
- Code dùng CSS lộn xộn hoặc thư viện icon bạn không thích.
- Lần sau mở phiên mới tạo trang khác → **lại ra phong cách hoàn toàn khác!**

### ✅ SAU KHI CÓ `AGENTS.md` + `.agents/rules/`
Tạo file `AGENTS.md` ở thư mục gốc dự án (chỉ 12 dòng!):
```markdown
# AGENTS.md

## Ngôn ngữ & Định dạng
- Toàn bộ nội dung hiển thị cho người dùng cuối phải viết bằng Tiếng Việt tự nhiên.
- Giá tiền luôn hiển thị theo VNĐ (ví dụ: `499.000đ / tháng`), ghi rõ đã bao gồm VAT.

## Tech Stack & UI
- HTML5 + Tailwind CSS (hoặc React + TypeScript nếu là dự án React).
- Phong cách tối giản (Minimalist), bo góc `rounded-xl`, bảng màu chính `#2563EB` (Xanh dương) và nền sáng `#F8FAFC`.
- Không tạo file CSS rời nếu dùng được Tailwind utility classes.
```

Bây giờ bạn chỉ cần gõ đúng câu ngắn cũn:
```text
Tạo giúp tôi trang giới thiệu gói dịch vụ SaaS có 3 mức giá (Basic, Pro, Enterprise).
```
**Kết quả ngay lập tức:**
- 100% tiếng Việt tự nhiên, giá `VNĐ` kèm VAT, đúng màu `#2563EB`, đúng chuẩn Tailwind không CSS rời — **ở mọi phiên làm việc về sau mà bạn không cần nhắc lại nửa lời!**

### Cách kiểm tra Rules đang chạy trong Antigravity App:
Vào **Customizations** (thanh bên trái) → tab **Installed** → mở rộng mục **Skills & Rules** → lọc theo **Rules**. Nếu rule của bạn không hiện ra ở đây, hãy kiểm tra xem file có bị đặt lồng sâu quá 1 cấp thư mục hay thiếu YAML frontmatter không!

---

## 2. Lệnh `/learn` — Đừng tự gõ lại quy tắc bằng tay!

Ngày trước, mỗi khi Agent làm sai ý (ví dụ chạy lệnh test thiếu flag, hoặc dùng sai font chữ), bạn phải tự nhớ để mở `AGENTS.md` ra viết thêm luật. Giờ đây Antigravity có lệnh **`/learn`**.

```mermaid
flowchart LR
    A["1. Bạn sửa sai cho Agent\ntrong phiên chat"] --> B["2. Gõ lệnh /learn\n(hoặc /learn <ý cần nhớ>)"]
    B --> C["3. Agent phân tích\nRule hay Skill? Workspace hay Global?"]
    C --> D["4. Tạo artifact\nlearning_proposal.md"]
    D --> E{"5. Bạn duyệt\n(Approve)?"}
    E -->|Có| F["✅ Tự động cập nhật\nAGENTS.md / .agents/rules/ / skills"]

    style B fill:#8b5cf6,stroke:#7c3aed,color:#fff
    style D fill:#fef3c7,stroke:#d97706,color:#000
    style F fill:#dcfce7,stroke:#16a34a,color:#000
```

### Thực hành ngay 2 cách dùng `/learn`:

1. **Tự động rút kinh nghiệm từ cuộc trò chuyện vừa rồi:**
   Sau khi bạn vừa chỉnh cho Agent (ví dụ: *"Khoan, lần sau đừng tự cài thêm thư viện ngoài khi chưa hỏi tôi, và luôn chạy `npm run typecheck` sau khi sửa"*), bạn chỉ cần gõ:
   ```text
   /learn
   ```
   Agent sẽ tự rà soát các chỗ bạn đã sửa ("không", "đừng", "hãy dùng..."), phân loại xem đó là **Rule** (quy tắc ngắn) hay **Skill** (quy trình nhiều bước), kiểm tra xem đã có file rule nào cũ cần cập nhật không, rồi sinh ra **`learning_proposal.md`** cho bạn duyệt trước khi ghi vào ổ cứng!

2. **Chỉ định chính xác bài học muốn lưu:**
   ```text
   /learn Luôn chạy vitest với tham số --pool=forks trong repo này để tránh treo tiến trình
   ```
   hoặc cho Non-Dev:
   ```text
   /learn Lưu lại quy tắc viết email báo cáo tuần gồm 3 phần: Thành tựu, Rủi ro, Kế hoạch tuần tới vào rule của workspace này
   ```

---

## 📝 Tóm tắt bài học

- **Rules** giúp đầu ra của Agent **nhất quán 100%** giữa các phiên làm việc và giảm độ dài prompt đi rất nhiều.
- Dùng **Customizations > Installed > Rules** để xác nhận rule đã được nạp.
- Hãy tập thói quen gõ **`/learn`** mỗi khi bạn vừa tốn công chỉ lại cho Agent một điều gì đó — để lần sau bạn **không bao giờ phải nói lại lần thứ hai**.

---

## ⏭️ Bài tiếp theo

**[Bài 2.6: Từ Legacy Workflows sang Dynamic Workflows (`/run-workflow`)](lesson-06-workflows-migration-and-dynamic.md)** — Cập nhật thay đổi kiến trúc cực lớn của Antigravity: Legacy Markdown Workflows đã bị deprecate và nhường chỗ cho Agent Skills + Dynamic Workflows.

---

*📚 Section 2 · Core Concepts · Google Antigravity: Xây dựng AI Agent, AI App & Vibe Coding*
