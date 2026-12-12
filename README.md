# Hệ Thống Quản Lý Siêu Thị Mini (MiniSupermarket) - Buổi 1

## Thông tin sinh viên
- **Họ và tên:** Trần Minh Chiến
- **MSSV:** 2124110159
- **Lớp:** CCQ2411E
- **Môn học:** Lập trình Ứng dụng .NET Core

## Nội dung đã hoàn thành
1. **MiniSupermarket.API:** Backend ASP.NET Core Web API cung cấp đầy đủ các API RESTful (GET, GET theo ID, Tìm kiếm, POST, PUT, DELETE) lưu trữ In-Memory cho 2 phân hệ:
   - Quản lý Danh mục nhóm hàng (`/api/categories`)
   - Quản lý Khách hàng thân thiết (`/api/customers` - có kiểm tra trùng số điện thoại)
2. **MiniSupermarket.WinForms:** Ứng dụng Desktop Windows Forms kết nối đồng bộ dữ liệu với Web API thông qua `HttpClient`.

## Hướng dẫn chạy chương trình
1. Mở file `Mini-SuperMarket-TranMinhChien.sln` bằng Visual Studio.
2. Cấu hình **Multiple startup projects** cho cả `MiniSupermarket.API` và `MiniSupermarket.WinForms` ở trạng thái **Start**.
3. Nhấn **F5** để khởi chạy đồng thời Swagger UI và 2 cửa sổ giao diện WinForms.
