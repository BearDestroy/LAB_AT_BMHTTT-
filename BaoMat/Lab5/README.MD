# LAB 5 - Hàm băm, Chứng chỉ số và BCrypt

## 1. Thông tin sinh viên

- **Họ và tên**: Ngô Quang Chương
- **Mã số SV**: 1150080087
- **Lớp**: 11_THMT
- **Ngày thực hành**: 08/12/2026

## 2. Các việc đã làm và kết quả

- **Chuẩn bị project & SQL Server:** Tạo project Maven `LAB5_HamBam` cùng các lớp dùng chung (`HashUtil`, `FileTextIO`, `DbConfig`, `HistoryDao`), dựng CSDL `LAB5_HamBam`, kết nối SQL Server qua `frm_KetNoiSQL` và xem lịch sử trên `frm_LichSu`. → **PASS**
- **Bài 5.1 - Hàm băm MD5:** Viết `MD5Util` và form `frm_MD5`; thử băm chuỗi `"abc"` ra 32 ký tự hex `900150983cd24fb0d6963f7d28e17f72` và lưu lịch sử về SQL Server. → **PASS**
- **Bài 5.2 - Các hàm băm SHA:** Cài đặt `SHAUtil` với form `frm_SHA` để băm văn bản theo SHA-1, SHA-256, SHA-512 và ghi kết quả vào lịch sử. → **PASS**
- **Bài 5.3 - Kiểm tra tính toàn vẹn tệp tin:** Dùng `FileHashUtil` và `frm_FileHash` tính SHA-256 của tệp, xuất tệp `.sha256` đi kèm; kiểm tra tệp nguyên vẹn ra `MATCH`, sửa một ký tự trong tệp rồi kiểm tra lại ra `MISMATCH`. → **PASS**
- **Bài 5.4 - Tạo chứng chỉ X.509 (SHA-256 và RSA):** Sinh cặp khóa RSA 2048-bit và chứng chỉ tự ký `SHA256withRSA` qua `SSLUtil` (BouncyCastle `bcprov`, `bcpkix`) trên `frm_SSL`, xuất định dạng PEM kèm SHA-256 fingerprint và lưu thông tin chứng chỉ vào SQL Server. → **PASS**
- **Bài 5.5 - Băm mật khẩu bằng BCrypt:** Làm `BCryptUtil`, `UserDao` và `frm_BCrypt` dùng `jBCrypt` (cost 12); mỗi lần băm tạo salt ngẫu nhiên khác nhau, kiểm tra đúng/sai mật khẩu và đăng ký, đăng nhập vào bảng `dbo.PasswordUsers`. → **PASS**
- **Phần 3 - Menu chính & Lịch sử SQL Server:** Chạy `frm_Menu` mở các form bài tập, ghi và đọc lại lịch sử băm trên SQL Server. → **PASS**
