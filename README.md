# 🍰 PHCake - Website bán bánh

## 📌 Giới thiệu
PHCake là website bán bánh được xây dựng bằng **Laravel 10 (PHP 8.1)** theo mô hình **MVC**.  
Hệ thống gồm 2 phần: **Khách hàng** và **Quản trị (Admin)**.

---

## 🚀 Chức năng chính

### 👤 Khách hàng
- Xem danh mục và sản phẩm  
- Tìm kiếm sản phẩm  
- Thêm vào giỏ hàng (lưu bằng session)  
- Đặt hàng  
- Theo dõi đơn hàng bằng mã đơn  

### 💳 Thanh toán
- Thanh toán khi nhận hàng (COD)  
- Thanh toán qua **MoMo**  
- Thanh toán qua **VNPay**  

👉 Sau khi thanh toán thành công, hệ thống sẽ lưu:
- Đơn hàng  
- Chi tiết đơn hàng  

---

### 🛠️ Quản trị (Admin)
- Quản lý sản phẩm  
- Quản lý danh mục  
- Quản lý đơn hàng  
- Quản lý người dùng  
- Quản lý đánh giá  
- Phân quyền theo role  

---

## 🧰 Công nghệ sử dụng
- Laravel 10  
- PHP 8.1  
- MySQL  
- Bootstrap  
- MVC Architecture  

---

## ⚙️ Cài đặt & chạy project

### 1. Clone project
```bash
git clone https://github.com/QuyHoang-16/cake.git