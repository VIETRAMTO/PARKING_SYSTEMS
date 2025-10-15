@"
# Hệ Thống Quản Lý Bãi Xe Thông Minh

Hệ thống quản lý bãi xe với nhận diện biển số tự động (ANPR) và tích hợp thanh toán VNPAY.

## Tính năng chính

- 🚗 **Quản lý xe vào/ra** với nhận diện biển số tự động
- 📱 **Webcam tích hợp** chụp ảnh biển số trực tiếp
- 💳 **Hệ thống thanh toán** (VNPAY + số dư tài khoản)
- 👥 **Đa vai trò người dùng** (Admin, Operator, Customer)
- 📊 **Dashboard thống kê** real-time
- 🎯 **Quản lý sự cố** và báo cáo
- ⚙️ **Cấu hình linh hoạt** giá và số chỗ đỗ

## Công nghệ sử dụng

- **Backend**: Flask (Python)
- **Frontend**: HTML, CSS, JavaScript, Bootstrap 5
- **Database**: SQLite
- **ANPR**: EasyOCR + OpenCV
- **Payment**: VNPAY Sandbox

## Cài đặt

1. **Clone repository**:
\`\`\`bash
git clone https://github.com/yourusername/parking-management-system.git
cd parking-management-system
\`\`\`

2. **Tạo môi trường ảo**:
\`\`\`bash
python -m venv venv
venv\Scripts\activate
\`\`\`

3. **Cài đặt dependencies**:
\`\`\`bash
pip install -r requirements.txt
\`\`\`

4. **Khởi tạo database**:
\`\`\`bash
python init_db.py
\`\`\`

5. **Chạy ứng dụng**:
\`\`\`bash
python app.py
\`\`\`

Truy cập: http://localhost:5000

## Tài khoản mặc định

- **Admin**: username: \`admin\`, password: \`admin123\`
- **Operator**: username: \`operator\`, password: \`operator123\`
- **Customer**: Đăng ký tài khoản mới

## License

MIT License
"@ | Out-File -FilePath README.md -Encoding UTF8
