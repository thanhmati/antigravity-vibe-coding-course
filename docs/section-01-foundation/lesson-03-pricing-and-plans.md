# 📘 Bài 1.3: Pricing Antigravity & Quản lý AI Credits

> **Section:** Section 1 · Foundation: AI Agent & Antigravity Basics  
> **Thời lượng:** ~15 phút  
> **Yêu cầu:** Đã học Bài 1.2

---

## 🎯 Mục tiêu bài học

Sau bài này, bạn sẽ:

- ✅ Phân biệt chính xác 5 gói sử dụng của Google Antigravity: **Free**, **Google AI Plus**, **Google AI Pro**, **Google AI Ultra**, và **Gemini Enterprise**
- ✅ Hiểu sự khác biệt quan trọng giữa **Google AI Pro Trial** và **Paid Google AI Pro**
- ✅ Hiểu cơ chế làm mới hạn mức (**Weekly vs 5-hour refresh**) và **AI Credit Overages**
- ✅ Áp dụng **5 mẹo tiết kiệm quota** ngay từ ngày đầu tiên để không lãng phí tài nguyên

---

## 1. Bảng so sánh các gói Antigravity hiện hành

Google Antigravity không bán gói phần mềm tách rời cho cá nhân mà gắn liền quyền lợi với tài khoản **Google AI** (cá nhân) hoặc **Gemini Enterprise** (doanh nghiệp).

| Gói dịch vụ | Đối tượng | Chu kỳ làm mới Quota | Models được dùng | Tính năng nổi bật |
|---|---|---|---|---|
| **Free & Google AI Plus** | Người mới làm quen, học tập | Theo **tuần (Weekly)** | **Gemini 4 Hydrogen** *(đủ mạnh cho học & app nhỏ)* | Đầy đủ Tab completions, CLI, `/swarm`, `/run-workflow`, Built-in Browser. |
| **Google AI Pro (Trial / Khuyến mãi)** | Dùng thử hoặc gói KM thông thường | Theo **tuần / thấp hơn bản Paid** | **Gemini 4 Hydrogen** *(hạn chế model Pro/Claude)* | Thử nghiệm Antigravity; chưa có đầy đủ hạn mức như Pro trả phí. |
| **Google AI Pro (Paid)** *(hoặc Trial kèm thiết bị cao cấp)* | Vibe Coder, Developer, Knowledge Worker dùng hàng ngày | Làm mới mỗi **5 giờ** (tới ngưỡng tuần) | **Gemini 4 Neon, Carbon, Hydrogen**, **Orchestrator**, **Claude Sonnet/Opus 5.5** *(bản Paid)* | Dùng được **Remote Agents**, **`/boost`**, **`/teamwork`**, mua thêm **AI Credit Overages**. |
| **Google AI Ultra** | Power User, chạy Multi-Agent nặng | Hạn mức **5 giờ & tuần cao nhất** | Toàn bộ model frontier & đối tác | Hạn mức lớn nhất cho cá nhân khi chạy `/swarm`, `/teamwork`, `/boost`. |
| **Gemini Enterprise** | Công ty, tổ chức (Google Cloud) | Theo license hoặc Pay-as-you-go | Gemini 4 Neon/Carbon/Hydrogen, Claude 5.5 | SSO/BYOID, lưu trú dữ liệu US/EU, VPC-SC, cam kết **Zero Model Training**. |

> [!NOTE]
> **Lưu ý quan trọng về tài khoản Google Workspace:** Các gói Google Workspace thông thường (email công ty/trường học) **không tự động bao gồm** gói Google AI Pro/Ultra của Antigravity. Để học khoá này mượt nhất, bạn có thể dùng **tài khoản Google cá nhân (Free)** trước, rồi nâng cấp khi cần làm dự án lớn.

---

## 2. Hai điều rất nhiều người mới hiểu nhầm

### 2.1 "Tại sao tôi đăng ký Pro Trial mà không thấy Claude 5.5 hoặc Gemini 4 Neon?"
Đây là điểm nhiều học viên hay thắc mắc nhất! Theo chính sách chính thức của Google Antigravity:
- Tài khoản **Google AI Pro Trial** (dùng thử miễn phí thông thường) có hạn mức thấp hơn và **bị giới hạn danh sách model** (chủ yếu dùng `Gemini 4 Hydrogen`).
- Các model bên thứ ba như **Claude Sonnet 5.5 / Opus 5.5** và hạn mức làm mới mỗi 5 giờ đầy đủ chỉ mở cho gói **Paid Google AI Pro** hoặc **Google AI Ultra** (nếu đang dùng trial mà muốn lên trả phí ngay, bạn có thể huỷ trial để chuyển sang gói trả phí qua Google One Support).

### 2.2 "Có dùng được API Key cá nhân (BYOK) để né giới hạn không?"
**Không.** Hiện tại Antigravity App và CLI **không hỗ trợ Bring-Your-Own-Key (BYOK)** hay endpoint riêng để mở rộng rate limit cho người dùng cá nhân. Thay vào đó, gói Pro và Ultra hỗ trợ cơ chế **AI Credit Overages**.

---

## 3. Cơ chế "5-Hour Refresh" & AI Credit Overages

```mermaid
flowchart LR
    A["⚡ Dùng Quota cơ bản\n(Baseline Quota)"] --> B{"Hết quota\ntrong khung 5 giờ?"}
    B -- "Cài đặt: Never" --> C["⏳ Chờ chu kỳ 5 giờ\nhoặc chuyển sang Hydrogen"]
    B -- "Cài đặt: Always\n(Có AI Credits)" --> D["💳 Tự trừ AI Credits\ntheo mức dùng thực tế"]
    D -->|Khi Baseline hồi phục| A

    style A fill:#dcfce7,stroke:#16a34a,color:#000
    style C fill:#fef3c7,stroke:#d97706,color:#000
    style D fill:#dbeafe,stroke:#2563eb,color:#000
```

- **Hiểu đúng về cách trừ Quota:** Antigravity không đếm "số tin nhắn" cố định, mà tính theo **khối lượng công việc Agent thực hiện** (số bước suy luận, số file đọc, độ dài context). Một câu hỏi ngắn tốn rất ít quota; một lệnh `/swarm` hoặc `/teamwork` huy động 5 agent chạy song song sẽ tiêu thụ quota nhanh hơn nhiều lần.
- **AI Credit Overages (Pro & Ultra):** Trong **Settings**, bạn có thể chọn:
  - **Never (Khuyên dùng khi mới học):** Hết quota thì tạm dừng hoặc đổi model nhẹ hơn — không bao giờ phát sinh chi phí bất ngờ.
  - **Always:** Khi đang gấp deadline và hết baseline quota, hệ thống tự dùng AI Credits bạn đã mua thêm và tự quay lại baseline ngay khi đồng hồ 5 giờ reset.

---

## 4. 5 Mẹo tối ưu chi phí & Quota cho cả Non-Dev và Dev

1. **Dùng đúng model cho đúng việc:** Việc đơn giản (đổi màu chữ, tóm tắt file, tạo script nhỏ) hãy dùng **Gemini 4 Hydrogen**; chỉ dùng **Gemini 4 Neon / Carbon** hoặc **Orchestrator** khi lập kế hoạch kiến trúc hoặc sửa bug khó.
2. **Tận dụng Orchestrator (trên Pro/Ultra/Enterprise):** Model planner xịn chỉ lo lập kế hoạch & review, còn phần gõ code và chạy test giao cho model nhanh (`Gemini 4 Hydrogen`) — vừa nhanh vừa tiết kiệm đáng kể quota.
3. **Giữ Context gọn gàng (Học kỹ ở Section 4):** Dùng `@filename` trỏ đích danh file cần sửa thay vì bắt Agent đọc cả dự án; dùng `/compact` sau khi khám phá xong codebase.
4. **Dùng `/btw` cho câu hỏi phụ:** Hỏi nhanh 1 chi tiết bằng `/btw` không làm phình lịch sử cuộc trò chuyện chính — tránh việc mỗi lượt sau đều phải trả tiền đọc lại lịch sử thừa.
5. **Tắt bớt MCP Servers không dùng:** Càng nhiều tool/MCP bật sẵn không cần thiết, system prompt càng nặng.

---

## 📝 Tóm tắt bài học

- Bạn hoàn toàn có thể học trọn vẹn khoá học với gói **Free** (`Gemini 4 Hydrogen`), và nâng cấp **Paid Google AI Pro / Ultra** khi muốn dùng `Gemini 4 Neon`, `Claude 5.5`, `Orchestrator`, `/boost`, `/teamwork` và `Remote Agents`.
- Luôn kiểm tra mức sử dụng quota trong **Settings** (App) hoặc gõ `/usage` (CLI).
- Đặt **AI Credit Overages = Never** khi mới bắt đầu để kiểm soát chi phí 100%.

---

## ⏭️ Bài tiếp theo

**[Bài 1.4: Setup Antigravity từ A-Z (App, CLI & IDE)](lesson-04-setup-antigravity.md)** — Từng bước cài đặt Antigravity App, cấu hình lần đầu cho cả Non-Dev và Dev, và cài đặt Antigravity CLI (`agy`).

---

*📚 Section 1 · Google Antigravity: Xây dựng AI Agent, AI App & Vibe Coding*
