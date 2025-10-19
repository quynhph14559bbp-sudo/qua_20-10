# 🚀 Hướng dẫn Deploy lên GitHub Pages

## 📋 Bước 1: Tạo Repository trên GitHub

### 1.1. Truy cập GitHub
- Vào [github.com](https://github.com)
- Đăng nhập hoặc tạo tài khoản mới

### 1.2. Tạo Repository mới
- Bấm nút **"New"** hoặc **"+"** → **"New repository"**
- Tên repository: `qua-20-10` (hoặc tên bạn muốn)
- Chọn **"Public"** (để miễn phí GitHub Pages)
- Bấm **"Create repository"**

## 📤 Bước 2: Upload Code lên GitHub

### 2.1. Cách 1: Upload trực tiếp (Dễ nhất)
1. Vào repository vừa tạo
2. Bấm **"uploading an existing file"**
3. Kéo thả toàn bộ folder `CloneGit-main` vào
4. Viết commit message: "Upload qua 20/10"
5. Bấm **"Commit changes"**

### 2.2. Cách 2: Sử dụng Git (Nâng cao)
```bash
# Mở Command Prompt/Terminal trong folder CloneGit-main
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/username/qua-20-10.git
git push -u origin main
```

## 🌐 Bước 3: Bật GitHub Pages

### 3.1. Vào Settings
- Trong repository, bấm tab **"Settings"**
- Cuộn xuống phần **"Pages"** (bên trái)

### 3.2. Cấu hình Pages
- **Source**: Chọn **"Deploy from a branch"**
- **Branch**: Chọn **"main"**
- **Folder**: Chọn **"/ (root)"**
- Bấm **"Save"**

### 3.3. Chờ deploy
- GitHub sẽ tự động build và deploy
- Thời gian: 2-5 phút
- URL sẽ là: `https://username.github.io/qua-20/10`

## 🔗 Bước 4: Sử dụng URL mới

### 4.1. Lấy URL GitHub Pages
- Vào Settings → Pages
- Copy URL hiển thị (ví dụ: `https://username.github.io/qua-20-10`)

### 4.2. Cập nhật QR Code
1. Mở `qr-generator.html` trên máy tính
2. Thay URL thành URL GitHub Pages
3. Tạo QR code mới
4. Test trên điện thoại

## ✅ Bước 5: Test hoàn chỉnh

### 5.1. Test trên máy tính
- Mở URL GitHub Pages trên trình duyệt
- Kiểm tra trang quà tặng hoạt động

### 5.2. Test trên điện thoại
- Quét QR code mới
- Kiểm tra chuyển đến trang quà tặng
- Test mở hộp quà

## 🎯 Kết quả cuối cùng

- ✅ Code được lưu trữ an toàn trên GitHub
- ✅ Có URL công khai để chia sẻ
- ✅ QR code hoạt động trên mọi thiết bị
- ✅ Có thể chia sẻ với người thân
- ✅ Miễn phí và ổn định

## 🔧 Troubleshooting

### Lỗi thường gặp:

**1. GitHub Pages không hiển thị:**
- Kiểm tra repository có public không
- Chờ 5-10 phút để GitHub build
- Kiểm tra Settings → Pages có đúng cấu hình

**2. Trang hiển thị lỗi 404:**
- Đảm bảo file `index.html` ở root folder
- Kiểm tra tên file có đúng không
- Refresh trang sau vài phút

**3. QR code vẫn không hoạt động:**
- Kiểm tra URL GitHub Pages có đúng không
- Test mở URL trực tiếp trên điện thoại
- Đảm bảo internet hoạt động

## 💡 Tips

- **Tên repository:** Nên đặt tên ngắn gọn, không có dấu cách
- **Commit message:** Viết mô tả rõ ràng cho mỗi lần update
- **Backup:** GitHub tự động backup code của bạn
- **Miễn phí:** GitHub Pages hoàn toàn miễn phí cho public repository

## 🎉 Sau khi hoàn thành

Bạn sẽ có:
- URL công khai: `https://username.github.io/qua-20-10`
- QR code hoạt động trên mọi thiết bị
- Có thể chia sẻ với người thân
- Code được lưu trữ an toàn
