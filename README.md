# Dự án Quản lý thuê phòng trọ

### 1. Thông tin chung
- **Công nghệ**: Java Servlet, JSP, JDBC, MySQL.
- **Thư viện**: Jakarta Servlet (Tomcat 10), JSTL 3.0, Bootstrap 4.

### 2. Hướng dẫn cài đặt CSDL
- Sử dụng MySQL Server (phiên bản 8.0 trở lên).
- Mở MySQL Workbench, copy và chạy toàn bộ nội dung file trong thư mục: `/database/quan_ly_phong_tro.sql`.

### 3. Hướng dẫn chạy Project
- Mở project bằng IntelliJ IDEA.
- Kiểm tra cấu hình kết nối CSDL tại file: `src/main/java/org/example/roomrentalmanager/dao/DBContext.java`.
    - Thay đổi `user` và `password` phù hợp với máy của thầy/cô.
- Cấu hình **Tomcat 10.1.x** trong IntelliJ.
- Đặt **Application Context** là `/`.
- Chạy Server, hệ thống sẽ tự động mở trang danh sách tại: `http://localhost:8080/`.