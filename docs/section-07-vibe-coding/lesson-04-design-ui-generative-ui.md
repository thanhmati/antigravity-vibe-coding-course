# 🎬 Bài 7.6: Thiết Kế UI & `DESIGN.md` Cho VibeSpace Bằng `/generative_ui`

> **Section 7** · Vibe Coding Dự Án Thực Tế  
> **Thời lượng:** ~35 phút  
> **Loại:** 🎬 Thực hành / Demo  
> **Yêu cầu:** Đã hoàn thành Bài 7.4 – 7.5 (có PRD & `AGENTS.md`)

---

## 🎯 Mục tiêu bài học

Sau bài thực hành này, bạn sẽ:

- ✅ Tự tay dựng **Prototype giao diện VibeSpace bấm thử được** ngay trong Antigravity App bằng **`/generative_ui`** (không cần cài hay phụ thuộc công cụ thiết kế ngoài)
- ✅ Tinh chỉnh trực quan bảng màu, bố cục Zen Layout và hiệu ứng Glassmorphism chỉ trong vài câu chat
- ✅ Xuất bản file **`docs/DESIGN.md`** làm bản thiết kế chuẩn (Design System) cho bước chuyển đổi sang React + Vite ở Bài 7.7

---

## 1. Dựng Interactive UI Prototype với `/generative_ui`

Trước khi Agent tạo hàng chục file `.tsx` cho dự án React, hãy để nó vẽ một **Interactive UI Mockup** ngay trong Side Panel bằng **`/generative_ui`**.

### Bước 1: Chạy lệnh `/generative_ui` trong dự án `vibespace-studio`
Copy prompt sau gửi vào Antigravity App:
```text
/generative_ui Dựa trên @vibespace-prd.md, hãy tạo một bản prototype giao diện tương tác (standalone artifact) cho màn hình chính của VibeSpace Studio bằng Tiếng Việt:
- Nền toàn màn hình là ảnh phong cảnh rừng thông mờ dịu với lớp phủ tối nhẹ để chữ nổi bật.
- Phong cách: Glassmorphism tinh tế (nền bán trong suốt, viền sáng mảnh, bo góc lớn).
- Ở chính giữa là đồng hồ Pomodoro lớn (chuyển được 3 tab Tập trung / Nghỉ ngắn / Nghỉ dài) và 1 nút Start/Pause hoạt động thử được.
- Có thanh nút nổi tối giản (hoặc panel bên) để bấm mở thử: Bộ trộn âm thanh (Mưa, Lửa trại, Gió, Rừng), Todo hôm nay, Trình phát nhạc YouTube, và Bộ chọn cảnh nền (Rừng thông, Bãi biển, Quán cafe, Vũ trụ).
```

### Bước 2: Trải nghiệm & Tinh chỉnh trực tiếp trên Prototype
- Artifact mở ra ở Side Panel bên phải — **bạn có thể bấm chuyển chế độ Pomodoro, mở thử panel Todo, đổi thử cảnh nền** ngay lập tức!
- **Nếu chưa ưng ý chỗ nào**, bạn nhắn chỉnh ngay trên bản prototype này (ví dụ: *"Làm chữ đồng hồ Pomodoro to hơn 20%, giảm độ mờ của panel Todo để dễ đọc hơn, và đổi vị trí nút chọn cảnh nền sang góc dưới bên phải"*).
- Việc chỉnh trên 1 file prototype HTML chỉ mất **10–15 giây**, nhanh hơn gấp 10 lần so với việc sửa đi sửa lại nhiều component React!

*(Lưu ý cho team dùng Figma/Canva: nếu bạn đã có thiết kế sẵn trên Figma hoặc Canva, ở bước này bạn chỉ cần cài plugin **Figma** hoặc **Canva** từ Marketplace để Agent đọc thẳng thiết kế từ link Figma/Canva).*

---

## 2. Đóng băng thiết kế thành `docs/DESIGN.md`

Khi prototype đã đẹp đúng ý, hãy khoá toàn bộ thông số thiết kế vào file **`docs/DESIGN.md`** để bước code React ở bài sau **bám sát 100% thiết kế này**:

```text
Từ bản UI prototype vừa chốt trong artifact, hãy viết file docs/DESIGN.md thật chi tiết để làm Design System cho codebase React:
1. Color Palette & Glassmorphism Tokens (mã màu hex/rgba, backdrop-blur, border opacity).
2. Typography (Font Outfit/Inter, kích thước cho Timer display, headings, body).
3. Layout Architecture (Zen focus center, vị trí các widget / floating panels, z-index).
4. Component States & Micro-interactions (hover, active, focus-visible ring cho accessibility).
5. Responsive Breakpoints (Desktop >= 1024px vs Mobile 390px).
```

---

## 📝 Tóm tắt bài học

- **`/generative_ui`** giúp bạn nhìn thấy và bấm thử giao diện **VibeSpace Studio** trước khi viết một dòng code React nào.
- **`docs/DESIGN.md`** đóng vai trò "bản vẽ thiết kế" duy nhất để các AI Agent (hoặc `/swarm`) giữ giao diện đồng bộ trên mọi màn hình.

---

## ⏭️ Bài tiếp theo

**[Bài 7.7: Chuyển đổi `DESIGN.md` → React + Vite & 3 Lớp Kiểm Chứng](lesson-05-design-to-react-and-verification.md)** — Chuyển bản thiết kế thành ứng dụng React 19 + TypeScript chạy thật trên localhost và kiểm chứng bằng Built-in Browser!

---

*📚 Section 7 · Google Antigravity: Xây dựng AI Agent, AI App & Vibe Coding*
