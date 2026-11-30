# 🛠️ Bài Học 00: Hướng Dẫn Cài Đặt Bộ Công Cụ & Môi Trường Vibe Coding

<p align="center">
  <img src="https://img.shields.io/badge/Section-00-4285F4?style=for-the-badge" alt="Section 00" />
  <img src="https://img.shields.io/badge/Duration-~25_phút-green?style=for-the-badge" alt="Duration" />
  <img src="https://img.shields.io/badge/Target-Dành_cho_cả_Non--Developer-brightgreen?style=for-the-badge" alt="Target" />
</p>

> **Bài học duy nhất chuẩn bị toàn bộ "đồ nghề" để bạn tự tin bước vào hành trình Vibe Coding & Agentic Work mà không cần biết viết code trước đó.**

---

## 🧭 Bức Tranh Tổng Thể: Tại Sao Cần 4 Công Cụ Này?

Khi làm quen với **Vibe Coding** hay dùng **AI Agent cho công việc tri thức (Knowledge Work)**, bạn không cần tự tay viết từng dòng code. Bạn giữ vai trò **Kiến trúc sư trưởng / Giám đốc sản phẩm**: đưa ra ý tưởng và đánh giá kết quả, còn **AI Agent** sẽ là **đội ngũ kỹ sư thi công**.

Để đội ngũ kỹ sư AI có thể làm việc ngay trên máy tính của bạn, chúng ta cần một "nhà xưởng" gồm 4 công cụ thiết yếu:

```mermaid
graph LR
    A["🧠 Google Antigravity\n(App & CLI — Văn phòng AI Agent)"] -->|Tạo mã nguồn| B["⚡ Node.js & NPM\n(Động cơ chạy thử website)"]
    A -->|Lưu tiến độ| C["⏱️ Git\n(Nút Save Game trên máy)"]
    C -->|Đồng bộ lên mây| D["☁️ GitHub\n(Kho lưu trữ & đưa web lên mạng)"]

    style A fill:#4285F4,stroke:#1a73e8,color:#fff
    style B fill:#339933,stroke:#267326,color:#fff
    style C fill:#F05032,stroke:#c93a20,color:#fff
    style D fill:#24292e,stroke:#1b1f23,color:#fff
```

| #     | Công cụ                   | Vai trò thực tế                                              | Ẩn dụ dễ hiểu cho Non-Dev               |
| ----- | ------------------------- | ------------------------------------------------------------ | --------------------------------------- |
| **1** | **Google Antigravity App**| Ứng dụng trung tâm giao tiếp với AI, xem Built-in Browser, Artifacts & diff | **Văn phòng kiến trúc sư thông minh**   |
| **2** | **Node.js & NPM**         | Chạy thử nghiệm website ngay trên máy tính cá nhân           | **Động cơ nổ & Siêu thị phụ tùng Lego** |
| **3** | **Git**                   | Lưu lại từng mốc lịch sử, quay lui khi AI làm lỗi            | **Nút Save Game thần thánh**            |
| **4** | **GitHub**                | Lưu trữ trên đám mây, kết nối đưa web lên Internet           | **Google Drive & Showroom toàn cầu**    |

---

## 1. Google Antigravity App (và CLI / IDE Extension)

<div align="center">
  <img src="images/antigravity-ide.png" alt="Google Antigravity App & IDE" width="80%" style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);" />
</div>

### 🎯 Tại sao bạn cần công cụ này?

- **Khác biệt hoàn toàn với ChatGPT/Claude trên web:** Thay vì bạn phải copy-paste code hay văn bản qua lại hàng chục lần, Antigravity là nền tảng **Agent-First** hoàn chỉnh.
- AI Agent trong Antigravity có "tay, mắt và chân": tự tạo file, tự sửa code/tài liệu trực tiếp trên máy của bạn, có **Built-in Browser** để tự mở xem trang web nó vừa làm, và chạy lệnh kiểm tra lỗi trong **Terminal Sandbox** an toàn.
- **Thân thiện với cả Non-Developer:** Khi mở lần đầu, bạn có thể chọn **Knowledge Work** (nếu làm nội dung, nghiên cứu, quản lý dự án, sản phẩm) hoặc **Software Engineering** (nếu viết code/build app) — cả hai đều dùng chung sức mạnh AI Agent.

### 📥 Link tải chính thức

👉 **[https://antigravity.google/download](https://antigravity.google/download)**

### ⚡ Hướng dẫn cài đặt nhanh:

- **macOS (13 Ventura+):** Tải file `.dmg` (Apple Silicon hoặc Intel) → Kéo biểu tượng **Antigravity** vào thư mục **Applications** → Mở app (chọn _Replace_ nếu nâng cấp bản cũ).
- **Windows (10 64-bit / 11):** Tải file `.exe` → Nhấp đúp mở bộ cài → Làm theo hướng dẫn Setup Wizard.
- **Linux / Googlebook OS:** Có gói `.tar.gz` (Ubuntu 20+, Debian 10+, Fedora 36+) và bản trên Google Play cho Googlebook.
- **Kích hoạt tài khoản:** Bấm **Sign in with Google** → Chọn vai trò công việc (**Software Engineering**, **Knowledge Work**, **Design**, ...) → Xác nhận điều khoản để bắt đầu!
- *(Tùy chọn cho người thích dùng Terminal)*: Bạn có thể cài thêm **Antigravity CLI (`agy`)** bằng 1 dòng lệnh ở Section 1 (Bài 1.4).

---

## 2. Node.js & NPM

<div align="center">
  <img src="images/nodejs-logo.png" alt="Node.js Logo" width="140px" />
</div>

### 🎯 Tại sao bạn cần công cụ này?

- **Node.js (Động cơ nổ):** Mã JavaScript của trang web vốn chỉ chạy trên trình duyệt. Để chạy thử website ngay trong máy tính cá nhân của bạn (ở địa chỉ `http://localhost:3000`) trước khi công khai lên mạng, máy tính cần Node.js làm động cơ thực thi.
- **NPM (Siêu thị linh kiện Lego):** Đi kèm với Node.js là kho hàng triệu linh kiện đóng gói sẵn (hiệu ứng 3D, đồng hồ đếm giờ, nút thanh toán...). AI Agent chỉ cần gọi một lệnh ngắn là tải ngay linh kiện về lắp ráp trong 2 giây mà không cần tự viết từ đầu.

### 📥 Link tải chính thức

👉 **[https://nodejs.org/en](https://nodejs.org/en)**

> [!IMPORTANT]
> **Quy tắc vàng:** Luôn luôn chọn nút tải **LTS (Long-Term Support)**. Đây là phiên bản ổn định nhất, ít lỗi nhất, được khuyên dùng cho tất cả mọi người. Không nên chọn bản _Current_.

### ⚡ Hướng dẫn cài đặt nhanh:

- **Windows:** Mở file `.msi` vừa tải → Nhấn **Next** liên tục theo mặc định → Ở màn hình _"Tools for Native Modules"_, **không cần tích chọn** để tránh tải công cụ nặng thừa thãi → Nhấn **Install** → **Finish**.
- **macOS:** Mở file `.pkg` → Bấm **Continue** qua các bước → Quét Touch ID hoặc nhập mật khẩu máy để cài đặt.
- **Kiểm tra thành công:** Mở Terminal (Mac) hoặc PowerShell (Windows) và gõ:
  ```bash
  node -v
  npm -v
  ```
  _(Kết quả hiện ra số phiên bản dạng `v24.x.x` hoặc `v26.x.x` — bản LTS hiện hành — và `11.x.x` / `10.x.x` là thành công! Lưu ý: Node.js v20 đã hết hạn hỗ trợ EOL, nên hãy dùng v24 LTS hoặc v26 LTS trở lên.)_

---

## 3. Tạo Tài Khoản GitHub

<div align="center">
  <img src="images/github-logo.png" alt="GitHub Logo" width="120px" />
</div>

### 🎯 Tại sao bạn cần công cụ này?

- **Két sắt an toàn trên mây:** Giữ toàn bộ sản phẩm của bạn an toàn trên máy chủ của Microsoft. Dù máy tính của bạn bị hỏng hay đổi máy mới, dự án vẫn nguyên vẹn 100%.
- **Bàn đạp đưa website lên mạng:** Các nền tảng hosting miễn phí như Vercel (học ở Section 07) liên kết trực tiếp với GitHub: Mỗi lần bạn lưu mã nguồn lên GitHub, website trực tuyến của bạn sẽ tự động cập nhật trong 30 giây.
- **Tương tác với AI:** Phục vụ cho bài học **GitHub MCP** (Section 06), nơi AI Agent có thể tự động tạo kho lưu trữ và quản lý dự án giúp bạn.

### 🌐 Trang chủ đăng ký

👉 **[https://github.com/signup](https://github.com/signup)**

### ⚡ Các bước đăng ký nhanh:

1. Nhập **Email** chính của bạn và tạo **Mật khẩu** an toàn.
2. Chọn một **Username** ngắn gọn, chuyên nghiệp (ví dụ: `hoangnam-dev`, `linh-vibecoder`).
3. Giải câu đố chống bot (Puzzle) và nhập mã xác nhận 6 số gửi về email của bạn.
4. **Bật xác thực 2 lớp (2FA):** Vào _Settings_ → _Password and authentication_ → Bấm _Enable two-factor authentication_ → Dùng app Authenticator trên điện thoại quét mã QR và **lưu lại mã phục hồi (Recovery Codes)** vào ghi chú an toàn.

---

## 4. Git (Cỗ Máy Thời Gian & Quản Lý Phiên Bản)

<div align="center">
  <img src="images/git-logo.png" alt="Git Logo" width="160px" />
</div>

### 🎯 Tại sao bạn cần công cụ này?

- **Phân biệt rõ:** **Git** là phần mềm offline chạy trên máy bạn, còn **GitHub** là trang web lưu trữ trên mây.
- **Nút "Save Game" thần thánh:** Bình thường bạn hay lưu file dạng `du_an_final.doc`, `du_an_final_sua_lan_2.doc`... vô cùng lộn xộn. Với Git, bạn chỉ có 1 thư mục duy nhất nhưng có thể "quay ngược thời gian" về bất kỳ mốc nào trước đó trong 1 giây nếu AI lỡ làm sai.

### 📥 Link tải chính thức

👉 **[https://git-scm.com/](https://git-scm.com/)**

### ⚡ Hướng dẫn cài đặt & Cấu hình nhanh:

- **Windows:** Tải **64-bit Git for Windows** → Nhấp đúp file `.exe` → Bấm **Next** giữ nguyên toàn bộ các lựa chọn mặc định của nhà phát triển cho đến khi bấm **Install**.
- **macOS:** Mở Terminal gõ `git --version` → Nếu máy chưa có, macOS sẽ tự hiện popup _"Install command line developer tools"_ → Chỉ cần bấm nút **Install**.
- **CẤU HÌNH DANH TÍNH BẮT BUỘC (Chỉ làm 1 lần duy nhất):**  
  Mở Terminal (Mac) hoặc PowerShell/Git Bash (Windows), gõ lần lượt 2 lệnh sau (nhớ thay tên và email trùng với tài khoản GitHub):
  ```bash
  git config --global user.name "Họ và Tên Của Bạn"
  git config --global user.email "email_cua_ban@gmail.com"
  ```

---

## 5. Kiểm Tra Toàn Diện Trong 1 Dòng Lệnh

Mở Terminal tích hợp trong **Antigravity App** bằng phím tắt `Ctrl + J` (Windows/Linux) hoặc `Cmd + J` (macOS) — hoặc nhấn `+` ở Side Panel chọn **Terminal** (`Ctrl + ~` / `Cmd + ~` nếu dùng Antigravity IDE), sau đó dán dòng lệnh sau và nhấn **Enter**:

```bash
echo "1. Node: $(node -v)" && echo "2. NPM: $(npm -v)" && echo "3. Git: $(git --version)" && echo "4. User: $(git config user.name)"
```

**Kết quả hiển thị đạt chuẩn (minh hoạ với Node LTS hiện hành):**

```text
1. Node: v24.x.x (hoặc v26.x.x)
2. NPM: 11.x.x
3. Git: git version 2.47+
4. User: Họ và Tên Của Bạn
```

```mermaid
graph TD
    A["Gõ lệnh kiểm tra duy nhất"] --> B{"Tất cả thông số hiển thị?"}
    B -->|Có đầy đủ| C["🎉 HOÀN THÀNH 100%\nSẵn sàng bước vào Section 01!"]
    B -->|Báo command not found| D["💡 Tắt và mở lại Terminal để máy nhận diện công cụ mới"]

    style C fill:#dcfce7,stroke:#16a34a,color:#000
    style D fill:#fef9c3,stroke:#ca8a04,color:#000
```

---

## 💡 Cẩm Nang Xử Lý 2 Sự Cố Thường Gặp Của Người Mới

1. **Lỗi `command not found: node` hoặc `'node' is not recognized`:**  
   _Cách sửa:_ Đừng lo lắng! Hãy tắt hoàn toàn cửa sổ Terminal hoặc tắt Antigravity App/IDE đi rồi mở lại. Máy tính cần mở phiên làm việc mới để cập nhật danh sách phần mềm vừa cài.
2. **Lỗi chữ đỏ trên Windows PowerShell (`running scripts is disabled`):**  
   _Cách sửa:_ Bấm phím Windows, tìm `PowerShell` → Chuột phải chọn _Run as Administrator_ → Dán lệnh sau rồi gõ `Y`:
   ```powershell
   Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
   ```

---

<div align="center">

[🏠 Trang chủ](../../README.md) · [📑 Mục lục](../SUMMARY.md) · [Tiếp theo: Section 01 · Foundation Basics →](../section-01-foundation/README.md)

</div>
