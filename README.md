# 🚀 AI System Instruction Generator

> **Biến ý tưởng của bạn thành System Instruction chuyên nghiệp cho Google AI Studio**

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/your-username/ai-app-instruction)

---

## ✨ Tính năng

| Tính năng | Mô tả |
|-----------|-------|
| 📝 **Nhập ý tưởng văn bản** | Gõ ý tưởng app, AI tự bổ sung và tạo System Instruction hoàn chỉnh |
| 🖼️ **Phân tích từ ảnh** | Upload ảnh/sơ đồ ý tưởng, AI đọc và tạo System Instruction |
| ⚡ **Multi-model fallback** | Tự động chuyển sang model dự phòng khi gặp rate limit |
| 📋 **Copy 1 click** | Copy toàn bộ output vào clipboard |
| 🕐 **Lịch sử tạo** | Lưu và phục hồi các lần tạo trước |
| 🔒 **Bảo mật** | API Key chỉ lưu cục bộ trên trình duyệt |
| 📱 **Responsive** | Hoạt động tốt trên mọi thiết bị |

---

## 🛠️ Cách sử dụng

### 1. Lấy API Key miễn phí
1. Truy cập [Google AI Studio](https://aistudio.google.com/app/apikey)
2. Đăng nhập tài khoản Google
3. Click **"Get API Key"** → **"Create API key"**
4. Copy key

### 2. Nhập API Key vào app
1. Click nút **Settings** ở góc phải header
2. Dán API Key vào ô **"Google Gemini API Key"**
3. Click **"Lưu cài đặt"**

### 3. Tạo System Instruction
- **Tab "Nhập ý tưởng"**: Viết mô tả ý tưởng app → Click **"Tạo lệnh lên ai.studio"**
- **Tab "Phân tích từ ảnh"**: Upload ảnh sơ đồ → Click **"Phân tích ảnh & Tạo lệnh"**

### 4. Sử dụng kết quả
1. Click **"Copy"** để copy toàn bộ System Instruction
2. Click **"AI Studio"** để mở Google AI Studio
3. Paste vào ô **"System instructions"** trong AI Studio
4. Thêm prompt mô tả chi tiết và click **Generate**!

---

## 🚀 Deploy lên Vercel

### Cách 1: Vercel CLI
```bash
npm i -g vercel
vercel --prod
```

### Cách 2: Kết nối GitHub
1. Push code lên GitHub
2. Vào [vercel.com](https://vercel.com) → Import repository
3. Click **Deploy** → Xong!

### Cách 3: Drag & Drop
1. Vào [vercel.com/new](https://vercel.com/new)
2. Kéo thả thư mục dự án vào
3. Deploy!

---

## 🗂️ Cấu trúc dự án

```
ai-app-instruction/
├── index.html      # App hoàn chỉnh (HTML + CSS + JS)
├── vercel.json     # Cấu hình Vercel deployment
└── README.md       # Tài liệu này
```

---

## ⚙️ Models hỗ trợ

| Model | Ưu điểm | Dùng khi nào |
|-------|---------|--------------|
| `gemini-2.0-flash-latest` | Nhanh, miễn phí | Mặc định, hàng ngày |
| `gemini-2.0-pro-exp` | Chất lượng cao | Output phức tạp |
| `gemini-2.0-flash-lite` | Nhẹ, tiết kiệm quota | Khi bị rate limit |

> App tự động fallback sang model tiếp theo khi gặp lỗi 429 (Rate limit).

---

## 🔒 Bảo mật

- ✅ API Key **chỉ lưu trong LocalStorage** của trình duyệt
- ✅ **Không có backend** – gọi API trực tiếp từ browser
- ✅ **Không thu thập** bất kỳ dữ liệu người dùng nào
- ✅ **Open source** – kiểm tra code bất cứ lúc nào

---

## 📋 Output Format

System Instruction được tạo theo chuẩn format:

```markdown
# 🚀 YÊU CẦU TẠO ỨNG DỤNG WEB

## 📝 MÔ TẢ Ý TƯỞNG
## ⚡ CHỨC NĂNG YÊU CẦU
## 👥 ĐỐI TƯỢNG SỬ DỤNG
## 🏆 KẾT QUẢ MONG MUỐN
## 🛠️ YÊU CẦU KỸ THUẬT
## 🎨 YÊU CẦU GIAO DIỆN CHI TIẾT
## 🔄 USER FLOW
## 📋 OUTPUT BẮT BUỘC
## 🚀 BẮT ĐẦU TẠO APP!
```

---

Made with ❤️ using Gemini AI
