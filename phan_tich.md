# Phân tích cấu hình Logback đa môi trường

- Môi trường Dev:
  Dùng để lập trình và debug nên cần in log trực tiếp ra Console để lập trình viên dễ theo dõi.
  Log level nên để DEBUG để xem được nhiều thông tin chi tiết trong quá trình chạy.

- Môi trường Prod:
  Dùng khi triển khai thật nên cần lưu log ra file để truy vết lỗi sau này, kể cả khi server restart.
  Log level nên để INFO để tránh sinh quá nhiều log rác gây giảm hiệu năng.

- Log Rotation:
  Production cần cắt file log khi vượt quá dung lượng cho phép để tránh đầy ổ cứng server.
  Các file log cũ được lưu theo ngày và giữ tối đa 30 ngày để phục vụ kiểm tra, giám sát.