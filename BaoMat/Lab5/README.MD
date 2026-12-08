# LAB 5 - Hàm băm, Chứng chỉ số và BCrypt

## 1. Thông tin sinh viên

- **Họ và tên**: Ngô Quang Chương
- **Mã số SV**: 1150080087
- **Lớp**: 11_THMT
- **Ngày thực hành**: 08/12/2026

## 2. Các việc đã làm và kết quả

- **Chuẩn bị project và SQL Server:** Tạo project Maven LAB5_HamBam, viết các lớp dùng chung và dựng CSDL LAB5_HamBam. Kết nối SQL Server trên frm_KetNoiSQL và xem lịch sử trên frm_LichSu thành công. → **PASS**
- **Bài 5.1 - MD5:** Tạo lớp MD5Util và form frm_MD5. Băm thử chuỗi "abc" ra 900150983cd24fb0d6963f7d28e17f72 và lưu vào lịch sử SQL Server thành công. → **PASS**
- **Bài 5.2 - SHA:** Làm lớp SHAUtil và form frm_SHA. Băm văn bản với SHA-1, SHA-256, SHA-512 và ghi lịch sử bình thường. → **PASS**
- **Bài 5.3 - Kiểm tra toàn vẹn tệp:** Viết FileHashUtil và form frm_FileHash. Tính SHA-256 của tệp rồi lưu tệp .sha256, kiểm tra tệp gốc ra MATCH, sửa 1 ký tự trong tệp kiểm tra lại ra MISMATCH. → **PASS**
- **Bài 5.4 - Chứng chỉ X.509:** Viết SSLUtil và form frm_SSL dùng thư viện BouncyCastle. Tạo cặp khóa RSA 2048 bit và chứng chỉ tự ký SHA256withRSA, xuất PEM, hiện SHA-256 fingerprint và lưu thông tin chứng chỉ vào SQL Server. → **PASS**
- **Bài 5.5 - BCrypt:** Tạo BCryptUtil, UserDao và form frm_BCrypt. Băm cùng một mật khẩu cho ra các chuỗi khác nhau do có salt ngẫu nhiên, kiểm tra đúng sai mật khẩu và đăng ký, đăng nhập vào bảng PasswordUsers thành công. → **PASS**
- **Menu chính và lịch sử SQL Server:** Chạy frm_Menu mở được các form bài tập và xem lại lịch sử băm trên SQL Server. → **PASS**
