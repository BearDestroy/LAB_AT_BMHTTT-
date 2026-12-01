# LAB 4 - Trao đổi khóa Diffie–Hellman và TCP Socket

## 1. Thông tin sinh viên

- **Họ và tên**: Ngô Quang Chương
- **Mã số SV**: 1150080087
- **Lớp**: 11_THMT
- **Ngày thực hành**: 01/12/2026

## 2. Các việc đã làm và kết quả

- **Chuẩn bị project & SQL Server:** Tạo project Maven `LAB4_DHSocket`, thiết lập CSDL `LAB4_DHSocket`, kết nối SQL Server (`frm_KetNoiSQL`) và xem lịch sử (`frm_LichSu`). → **PASS**
- **Bài 4.1 - Diffie–Hellman (Alice – Bob – DESCS):** Trao đổi khóa công khai `A.pub`/`B.pub`, tạo bí mật chung và khóa DES trùng khớp giữa `frm_Alice` và `frm_Bob`; mã hóa/giải mã thành công trên `frm_DESCS` và kiểm tra báo lỗi khi sai khóa. → **PASS**
- **Bài 4.2 - Diffie–Hellman với TCP Socket (CLI & Swing):** Kết nối `socket_Server`/`socket_Client` (CLI) và `frm_socket_Server`/`frm_socket_Client` (Swing), mã hóa và giải mã AES-GCM thành công; kiểm tra ngắt/kết nối lại tạo khóa mới và báo lỗi khi dừng Server. → **PASS**
- **Phần 3 - Menu chính & Lịch sử SQL Server:** Chạy `frm_Menu` mở các form chức năng và ghi/hiển thị lịch sử thao tác trên SQL Server. → **PASS**
