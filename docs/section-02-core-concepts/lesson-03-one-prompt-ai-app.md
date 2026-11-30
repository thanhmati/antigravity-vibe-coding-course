# 🎬 Bài 2.3: Build AI App & Widget với 1 câu lệnh

> **Section:** Section 2 · Core Concepts  
> **Thời lượng:** ~25 phút  
> **Loại:** 🎬 Thực hành / Demo  
> **Yêu cầu:** Đã hoàn thành Bài 2.1 – 2.2

---

## 🎯 Mục tiêu bài học

Sau bài thực hành này, bạn sẽ:

- ✅ Tự tay build được một **Interactive App / Widget** ngay trong Antigravity App chỉ với **1 câu lệnh**
- ✅ Biết cách dùng **`/generative_ui`** (cực kỳ tuyệt vời cho Non-Developer muốn tạo công cụ trực quan không cần cài đặt gì)
- ✅ Biết cách tạo một **Mini Web App hoàn chỉnh bằng file HTML/React** và để Agent tự kiểm tra bằng **Built-in Browser**
- ✅ Thấy rõ sự khác biệt giữa *1 câu lệnh tạo nhanh (Prototype)* và *dự án Production*

---

## 1. Hai cách tạo App với 1 câu lệnh trong Antigravity

Tuỳ mục tiêu của bạn là **tạo nhanh công cụ tương tác/biểu đồ để dùng & chia sẻ ngay** hay **xây một thư mục web app có thể deploy lên mạng**, Antigravity cho bạn 2 con đường siêu tốc:

```mermaid
flowchart TD
    Q["💡 Bạn muốn làm gì chỉ với 1 câu lệnh?"]
    Q -->|Non-Dev / Prototype nhanh / Biểu đồ / Calculator| A["✨ Cách 1: /generative_ui\nTạo HTML widget tương tác ngay trong App\n(Không cần terminal, không cần server)"]
    Q -->|Build Web App lưu thành project thật| B["🌐 Cách 2: One-Prompt Web App\nAgent tạo files + mở Built-in Browser tự test"]

    style A fill:#8b5cf6,stroke:#7c3aed,color:#fff
    style B fill:#10b981,stroke:#059669,color:#fff
```

---

## 2. Cách 1 (Dành cho Non-Dev & Prototyping): `/generative_ui`

Lệnh **`/generative_ui`** *(có sẵn trên Antigravity App)* biến Agent thành nhà thiết kế UI tương tác tức thì: nó viết một widget HTML độc lập, chạy trong khung an toàn ngay trong cửa sổ chat hoặc Side Panel và tự động khớp màu sáng/tối của App.

### 🧪 Thực hành ngay (Copy & dán vào Antigravity App):
```text
/generative_ui Tạo cho tôi một công cụ tính lãi kép và kế hoạch tự do tài chính cá nhân dạng standalone artifact: có thanh trượt nhập số tiền tiết kiệm mỗi tháng, lãi suất năm (%), số năm đầu tư, biểu đồ cột tăng trưởng từng năm và bảng tổng kết vốn gốc vs tiền lãi. Giao diện tiếng Việt, hiện đại, dễ nhìn.
```

### Quan sát điều kỳ diệu:
1. Agent tạo ra một **Artifact HTML** xuất hiện ở Side Panel bên phải (bạn có thể kéo thanh trượt, bấm nút tương tác ngay lập tức — việc bấm nút trên widget **không tốn thêm quota AI**!).
2. Nếu muốn mang công cụ này gửi cho bạn bè hoặc mở bằng Chrome bất kỳ, bấm nút **⋮ (More actions)** ở góc trên Artifact → chọn **Export Artifact** để lưu thành file `.html`.

---

## 3. Cách 2 (Dành cho Vibe Coder & Dev): Build Mini Web App + Auto Browser Check

Bây giờ hãy tạo một ứng dụng **Flashcard Học Từ Vựng Tiếng Anh** chạy trực tiếp trong dự án của bạn và để Agent tự kiểm chứng nó bằng **Built-in Browser**.

### 🧪 Thực hành ngay trong thư mục `antigravity-playground`:
```text
Hãy tạo một ứng dụng web "Smart Flashcard Học Tiếng Anh" gồm 1 file index.html hoàn chỉnh (dùng Tailwind CSS CDN và JavaScript thuần để mở được ngay không cần build).
Yêu cầu:
- Giao diện tối giản, sáng sủa, hỗ trợ Dark/Light mode.
- Có sẵn 10 từ vựng chủ đề Công nghệ & AI (từ vựng, phiên âm, nghĩa tiếng Việt, câu ví dụ).
- Click vào thẻ để lật 3D xem nghĩa, có nút "Đã thuộc" / "Ôn lại" và thanh tiến trình % hoàn thành.
- Lưu tiến độ vào localStorage.
Sau khi tạo xong, hãy khởi chạy local server tạm thời và dùng Built-in Browser mở lên kiểm tra toàn bộ luồng: lật thẻ, bấm "Đã thuộc", kiểm tra không có lỗi console nào rồi chụp ảnh báo cáo cho tôi.
```

### Điều gì xảy ra đằng sau?
1. Agent tự viết `index.html` sạch đẹp.
2. Agent tự chạy một static server cục bộ (trong Sandbox hoặc hỏi mở port localhost).
3. **Built-in Browser** ở Side Panel tự mở ra với con trỏ chuột động của Agent: nó tự click lật thẻ, click nút "Đã thuộc", kiểm tra Console log xem có lỗi đỏ không! *(Bạn hoàn toàn có thể nhìn thấy mọi thao tác trực tiếp ngay cạnh ô chat, hoặc bấm nút đỏ **Stop** để tự tay bấm thử).*

---

## 4. Giới hạn của "1 câu lệnh" (Và tại sao chúng ta cần các bài sau)

Tạo app bằng 1 câu lệnh rất ấn tượng cho **demo, công cụ cá nhân, hoặc prototype**. Nhưng khi dự án lớn dần lên (10+ màn hình, nhiều file, cần lưu database):
- Nếu **không có Rules**, mỗi lần bạn nhờ sửa 1 nút, AI lại tự ý đổi font chữ hoặc phá vỡ phong cách cũ.
- Nếu **không có Context Engineering**, AI sẽ quên mất cấu trúc code ở phiên trước.
- Nếu **không có Verification**, AI có thể sửa tính năng A nhưng làm gãy tính năng B.

Đó là lý do ngay ở bài tiếp theo, bạn sẽ học về **Rules**!

---

## 📝 Tóm tắt bài học

- **`/generative_ui`** là vũ khí siêu tốc cho cả Non-Dev và Dev để dựng nhanh dashboard, calculator, sơ đồ tương tác, hoặc mockup UI ngay trong Antigravity App.
- Kết hợp câu lệnh yêu cầu **khởi chạy + kiểm tra qua Built-in Browser** giúp Agent tự kiểm lỗi giao diện trước khi giao cho bạn.

---

## ⏭️ Bài tiếp theo

**[Bài 2.4: Rules trong AI Agent (`AGENTS.md` & `.agents/rules/`)](lesson-04-rules-in-antigravity.md)** — Cách đặt "luật chơi cố định" để AI Agent luôn làm đúng chuẩn, đúng gu của bạn mà không cần nhắc lại mỗi lần chat.

---

*📚 Section 2 · Core Concepts · Google Antigravity: Xây dựng AI Agent, AI App & Vibe Coding*
