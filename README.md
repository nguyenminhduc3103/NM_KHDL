# 🌊 Hệ Sinh Thái Ven Biển Việt Nam — Chatbot

Giao diện chatbot hiện đại, chuyên nghiệp về **hệ sinh thái ven biển Việt Nam** — chuyên cung cấp thông tin về:

- 🐟 **Cá giò** (Rachycentron canadum) — phân bố, đặc điểm, mùa vụ
- 🦪 **Hàu cây bần chua** — đặc sản miền Tây, môi trường sống
- 🌿 **Cây bần chua** (Sonneratia caseolaris) — loài chỉ thị rừng ngập mặn
- 🌳 **Rừng ngập mặn** — phân bố, khu bảo tồn, vai trò sinh thái
- 🗺️ **Vùng ven biển 3 miền** Bắc - Trung - Nam

---

## 📂 Cấu trúc dự án

```
Demo_FE/
├── index.html                       # File HTML chính
├── README.md                        # File hướng dẫn
└── assets/
    ├── css/
    │   ├── reset.css                # Reset CSS
    │   ├── variables.css            # Design tokens (Ocean theme)
    │   ├── main.css                 # Layout sidebar + header
    │   ├── chat.css                 # Giao diện chat
    │   ├── map.css                  # Bản đồ Việt Nam SVG
    │   ├── animations.css           # Animations đại dương
    │   └── responsive.css           # Mobile + Tablet
    └── js/
        ├── config.js                # ⚙️ CẤU HÌNH
        ├── mock-data-1.js           # 🎭 Mock data - Cá giò, Hàu bần
        ├── mock-data-2.js           # 🎭 Mock data - Cây bần, Rừng ngập mặn
        ├── mock-data-3.js           # 🎭 Mock data - Phân bố, Bảo tồn
        ├── mock-data-4.js           # 🎭 Mock data - Khí hậu, Mùa vụ
        ├── api.service.js           # 🔌 Gọi API backend
        ├── chat.service.js          # 💬 Quản lý state chat
        ├── map.controller.js        # 🗺️ Tương tác bản đồ
        ├── ui.controller.js         # 🎨 Điều khiển giao diện
        └── main.js                  # 🚀 Khởi tạo ứng dụng
```

---

## 🚀 Cách chạy

### Cách 1: Mở trực tiếp
Double-click file [index.html](index.html) để mở trong trình duyệt.

### Cách 2: Live Server (khuyến nghị)
1. Cài extension **Live Server** trong VSCode
2. Click chuột phải vào `index.html` → **Open with Live Server**

### Cách 3: Python
```bash
cd đường-dẫn-đến-Demo_FE
python -m http.server 8000
# Mở: http://localhost:8000
```

---

## 🔌 Kết nối API Chatbot thật

Hiện tại ứng dụng đang chạy **chế độ MOCK** với 18+ câu trả lời chi tiết về hệ sinh thái ven biển.

### Bước 1: Mở [assets/js/config.js](assets/js/config.js)

```javascript
USE_MOCK: false,                                          // Tắt chế độ demo
API_ENDPOINT: 'https://your-backend.com/api/chat',       // URL API
API_HEADERS: {
    'Content-Type': 'application/json',
    'Authorization': 'Bearer YOUR_API_KEY',               // Thêm key nếu cần
},
```

### Bước 2: Đảm bảo backend trả response đúng format

Backend nhận:
```json
POST /api/chat
{
    "message": "Cá giò sống ở đâu?",
    "history": [...],
    "region": "all",
    "topic": "ecosystem-coastal",
    "context": {}
}
```

Trả về:
```json
{
    "success": true,
    "message": "🐟 Cá giò phân bố chủ yếu ở...",
    "suggestions": ["Câu hỏi gợi ý 1", "Câu hỏi 2"]
}
```

### Bước 3: Reload trình duyệt

Mở DevTools (F12) → Console để xem log debug.

---

## 🎨 Tính năng nổi bật

### 🗺️ Bản đồ tương tác
- Bản đồ SVG Việt Nam với 3 vùng Bắc - Trung - Nam
- Click vào vùng → lọc nội dung theo vùng
- Click vào điểm phân bố → hỏi về sinh vật tại đó
- Hover xem tooltip
- Legend với 3 loài: Cá giò, Hàu bần, Rừng ngập mặn

### 🌊 Background animation
- Sóng biển chuyển động phía dưới
- Bong bóng nổi lên liên tục
- Cá, vỏ sò, lá bần trôi nổi nhẹ nhàng

### 💬 Chat thông minh
- 18+ mock responses với HTML format đẹp
- Bảng phân bố theo tỉnh
- Info cards với thông tin sinh học
- Region tags màu theo vùng
- Auto-scroll, auto-resize textarea

### 🎨 Theme đại dương chuyên nghiệp
- Màu xanh biển (#0077b6), xanh nước nông (#00b4d8), xanh lá ngập mặn (#06d6a0)
- Gradient backgrounds, glass morphism header
- Ripple effects, smooth transitions

### 📱 Responsive đầy đủ
- Desktop, Tablet, Mobile
- Sidebar slide-in trên mobile
- Touch-friendly buttons

---

## 📚 Dữ liệu có sẵn (mock)

Mock data bao gồm thông tin chi tiết về:

| Chủ đề | Nội dung |
|--------|----------|
| 🐟 **Cá giò** | Đặc điểm sinh học, phân bố 4 vùng, mùa sinh sản, giá trị kinh tế |
| 🦪 **Hàu cây bần chua** | Phân bố 6 tỉnh, mùa vụ, vai trò sinh thái |
| 🌿 **Cây bần chua** | Đặc điểm thực vật, 7 vùng phân bố, chức năng |
| 🌳 **Rừng ngập mặn** | 8 khu lớn nhất VN, 6 loài cây chính |
| 🗺️ **Phân bố theo vùng** | 4 vùng sinh thái biển |
| 🌊 **Hệ sinh thái** | 6 kiểu hệ sinh thái ven biển |
| 🛡️ **Bảo tồn** | 10 KBT quan trọng nhất |
| 🌡️ **Khí hậu** | Tác động BĐKH và giải pháp |
| 📅 **Mùa vụ** | Lịch khai thác cá giò, hàu theo tháng |

---

## 🛠️ Tùy chỉnh

### Đổi màu theme
Mở [assets/css/variables.css](assets/css/variables.css), sửa các biến `--color-primary`, `--color-secondary`...

### Thêm câu hỏi/đáp
Mở các file [mock-data-X.js](assets/js/mock-data-1.js), thêm vào mảng theo format:
```javascript
{
    keywords: ['từ khóa 1', 'từ khóa 2'],
    response: `<p>Nội dung HTML</p>`,
}
```

### Tùy chỉnh bản đồ
SVG bản đồ nằm trong [index.html](index.html) tại `<svg id="vnMap">`. Các điểm phân bố là `<circle class="species-point">`.

---

## 🐛 Troubleshooting

### Lỗi CORS
Backend cần bật CORS cho frontend domain.

### Không gửi được tin nhắn
- Mở DevTools (F12) → Console
- Kiểm tra log lỗi
- Đảm bảo đã load đủ các file mock-data

### Map không hiển thị
Kiểm tra SVG trong `index.html` có đầy đủ các path.

---

## 📝 License

MIT - Free to use for personal & commercial projects.

---

## 👨‍🔬 Tác giả

Được tạo với ❤️ cho việc nghiên cứu và bảo tồn hệ sinh thái ven biển Việt Nam.
