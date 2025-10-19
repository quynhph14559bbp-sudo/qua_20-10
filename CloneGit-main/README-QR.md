# 🎁 Hướng dẫn sử dụng QR Code cho Quà 20/10

## 📱 Cách sử dụng QR Code

### 1. **Tạo QR Code**
- Mở file `qr-generator.html` trong trình duyệt
- URL sẽ được tự động điền sẵn
- Bấm "Tạo QR Code"
- Tải xuống hoặc chia sẻ QR code

### 2. **Test QR Code**
- Mở file `qr-test.html` để test QR code
- Quét mã QR bằng camera điện thoại
- Kiểm tra xem có chuyển đến trang quà tặng không

## 🔧 Giải quyết lỗi kết nối

### **Vấn đề:** "Không kết nối máy chủ"

**Nguyên nhân:** QR code chứa URL local (127.0.0.1) mà điện thoại không thể truy cập

### **Giải pháp:**

#### **Cách 1: Sử dụng ngrok (Khuyến nghị)**
```bash
# Cài đặt ngrok
npm install -g ngrok

# Chạy ngrok
ngrok http 5500
```
- Copy URL public từ ngrok (ví dụ: https://abc123.ngrok.io)
- Dán vào QR Generator
- Tạo QR code mới

#### **Cách 2: Upload lên GitHub Pages**
1. Tạo repository trên GitHub
2. Upload tất cả files
3. Bật GitHub Pages
4. Sử dụng URL GitHub Pages trong QR Generator

#### **Cách 3: Sử dụng Netlify/Vercel**
1. Kéo thả folder vào Netlify Drop
2. Lấy URL public
3. Sử dụng URL này trong QR Generator

#### **Cách 4: Test local với cùng mạng WiFi**
- Đảm bảo điện thoại và máy tính cùng mạng WiFi
- Sử dụng IP thực của máy tính thay vì 127.0.0.1
- Ví dụ: `http://192.168.1.100:5500/test.html`

## 📂 Cấu trúc files

```
CloneGit-main/
├── index.html          # Trang chính
├── test.html           # Trang quà tặng chính
├── qr-generator.html   # Tạo QR code
├── qr-test.html        # Test QR code
└── image/              # Thư mục hình ảnh
```

## 🚀 Cách deploy online

### **GitHub Pages:**
1. Tạo repository mới trên GitHub
2. Upload tất cả files
3. Vào Settings > Pages
4. Chọn source: Deploy from a branch
5. Chọn branch: main
6. Lấy URL: `https://username.github.io/repository-name`

### **Netlify:**
1. Truy cập netlify.com
2. Kéo thả folder vào Netlify Drop
3. Lấy URL: `https://random-name.netlify.app`

### **Vercel:**
1. Truy cập vercel.com
2. Import project
3. Upload files
4. Deploy và lấy URL

## 📱 Test trên điện thoại

1. **Mở camera điện thoại**
2. **Quét QR code**
3. **Kiểm tra:**
   - Có chuyển đến trang quà tặng không?
   - Có hiển thị hộp quà không?
   - Có thể click mở hộp quà không?

## 🔍 Troubleshooting

### **QR code không hoạt động:**
- Kiểm tra URL trong QR code
- Thử mở URL trực tiếp trên điện thoại
- Kiểm tra kết nối internet

### **Trang không load:**
- Kiểm tra URL có đúng không
- Thử refresh trang
- Kiểm tra console để xem lỗi

### **Hộp quà không mở:**
- Kiểm tra JavaScript có bị chặn không
- Thử trên trình duyệt khác
- Kiểm tra file test.html có đầy đủ không

## 💡 Tips

- **Luôn test QR code trước khi chia sẻ**
- **Sử dụng URL public thay vì local**
- **Kiểm tra responsive trên mobile**
- **Backup files trước khi deploy**
