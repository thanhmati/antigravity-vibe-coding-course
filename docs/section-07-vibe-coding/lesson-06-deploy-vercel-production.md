# 🎬 Bài 7.8: Triển Khai Website Lên Production Với Vercel Plugin

> **Section 7** · Vibe Coding Dự Án Thực Tế  
> **Thời lượng:** ~25 phút  
> **Loại:** 🎬 Thực hành / Demo  
> **Yêu cầu:** Đã hoàn thành Bài 7.7 (`npm run build` chạy thành công)

---

## 🎯 Mục tiêu bài học

Sau bài thực hành này, bạn sẽ:

- ✅ Đưa mã nguồn **VibeSpace Studio** lên **GitHub** an toàn (kiểm tra `.gitignore` không lộ file nhạy cảm)
- ✅ Kết nối và deploy website lên **Vercel** sử dụng **`vercel-plugin`** từ Antigravity Marketplace
- ✅ Biết cách dùng **`/browser`** kiểm tra trực tiếp **URL Production thật** sau khi deploy

---

## 1. Bước 1: Đưa dự án lên GitHub (Kho lưu trữ & CI)

Trước khi deploy, hãy đảm bảo mã nguồn nằm gọn trên GitHub (nhớ lại Section 0: GitHub là "bàn đạp" giúp Vercel tự động cập nhật website mỗi khi bạn sửa code).

1. Kiểm tra file `.gitignore` đã có `node_modules/`, `dist/`, `.env*`.
2. Nhờ Agent (qua **GitHub MCP** hoặc Git cục bộ):
   ```text
   Hãy kiểm tra `git status`, đảm bảo không có file `.env` hay secret nào bị theo dõi. Tạo commit đầu tiên cho VibeSpace V1 (React + Vite) và đẩy lên repository GitHub mới tên `vibespace-studio` của tôi.
   ```

---

## 2. Bước 2: Deploy Production với Vercel Plugin

1. Mở **Customizations > Installed** (hoặc chạy `agy plugin enable vercel-plugin`) để bật **`vercel-plugin`**.
2. Đăng nhập tài khoản **Vercel** miễn phí bằng tài khoản **GitHub** của bạn tại [vercel.com](https://vercel.com) (nếu chưa có).
3. Bạn có thể chọn **1 trong 2 cách** cực nhanh:
   - **Cách A (Tự động qua Vercel Dashboard — Dễ nhất cho Non-Dev):** Vào [vercel.com/new](https://vercel.com/new) → chọn repo `vibespace-studio` → Vercel tự nhận diện framework **Vite** (`npm run build`, output `dist`) → bấm **Deploy**. Từ lần sau, mỗi lần bạn `git push`, web tự cập nhật sau 30 giây!
   - **Cách B (Dùng AI Agent + Vercel Plugin / CLI):** Nhắn trong Antigravity:
     ```text
     Dựa trên kỹ năng của Vercel plugin, hãy kiểm tra cấu hình build Vite của dự án (thêm vercel.json nếu cần xử lý SPA routing), chạy `npm run build` thử cục bộ rồi hướng dẫn/thực thi deploy lên Vercel Production cho tôi.
     ```

---

## 3. Bước 3: Kiểm chứng URL Production bằng `/browser`

Rất nhiều ứng dụng chạy ngon ở `localhost` nhưng khi lên Production (`https://vibespace-studio.vercel.app`) lại gặp lỗi: đường dẫn ảnh hỏng, mixed content HTTP/HTTPS, hoặc lỗi routing khi reload trang!

Hãy yêu cầu Agent kiểm chứng thẳng URL Production vừa nhận được:
```text
/browser Hãy truy cập đường dẫn Production vừa deploy (https://your-vibespace.vercel.app), kiểm tra trang tải hoàn chỉnh, thử đổi cảnh nền và bấm Pomodoro, xác nhận 0 lỗi Console và 0 request mạng bị 404/500.
```
*(Lưu ý: khi Built-in Browser mở một domain mới lần đầu, Antigravity sẽ hỏi quyền `execute_url` — kiểm tra đúng URL của bạn rồi bấm Allow).*

---

## 📝 Tóm tắt bài học

- Đã đưa **VibeSpace Studio V1** lên **GitHub** và **Vercel Production** với đường dẫn HTTPS công khai gửi cho bất kỳ ai dùng thử.
- Luôn giữ thói quen dùng **`/browser`** kiểm tra lại **live URL Production** ngay sau mỗi lần deploy!

---

## ⏭️ Bài tiếp theo

**[Bài 7.9: Mở rộng dự án VibeSpace gồm Backend & Database (Node.js + Supabase)](lesson-07-backend-and-supabase-database.md)** — Nâng cấp VibeSpace từ ứng dụng lưu trữ cục bộ (`localStorage`) lên hệ thống **Full-Stack có tài khoản, đồng bộ dữ liệu Todo & Thống kê tập trung lên đám mây**!

---

*📚 Section 7 · Google Antigravity: Xây dựng AI Agent, AI App & Vibe Coding*
