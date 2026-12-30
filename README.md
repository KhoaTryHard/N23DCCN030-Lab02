# Bài thực hành 02 – Communication & Naming

## 1. Thông tin sinh viên

- Trường: Học viện Công nghệ Bưu chính Viễn thông – Phân viện Thành phố Hồ Chí Minh
- Khoa: Công nghệ Thông tin 2
- Học phần: INT1405 – Hệ thống Phân tán
- Họ và tên: Nguyễn Đăng Khoa
- Mã sinh viên: N23DCCN030
- Lớp: D23CQCNPM01-N
- Email: n23dccn030@student.ptithcm.edu.vn

## 2. Nội dung bài tập

Đăng ký tên trong Mini-DHT và tra cứu địa chỉ TCP của một node qua node khác. Theo dõi một lời gọi RPC từ lúc gửi đến khi nhận phản hồi.

## 3. Cách thực hiện

Client stub mã hóa yêu cầu RESOLVE thành JSON UTF-8 và thêm tiền tố độ dài 4 byte big-endian. Node nhận đọc đủ khung rồi chuyển thao tác cho hàm xử lý. Chord xác định node phụ trách khóa. Registry tra cứu các bản sao và chọn bản ghi mới nhất.

[Giao thức và luồng phân giải tên](RPC.md)

## 4. Hướng dẫn cài đặt và chạy chương trình

Dùng Python 3.12 và thư viện chuẩn. Chạy trong PowerShell tại thư mục gốc của bài.

```powershell
py -3.12 run.py --rpc-demo
```

Để chạy thêm phần nhắn tin, đổi địa chỉ và xử lý sự cố, dùng `py -3.12 run.py`. Cần để trống các cổng TCP 7101–7105 cho demo mặc định.

## 5. Kết quả thực hiện

Trong vòng năm node, client hỏi node-a về node-c. Kết quả là 127.0.0.1:7103, revision 1, với node-e phụ trách khóa. Hai dòng SEND và RECV có cùng request_id. Chương trình dừng năm node khi hoàn tất.

![Vòng Chord, lời gọi RESOLVE và phản hồi](screenshots/rpc.png)

## 6. Kiểm thử

```powershell
$env:PYTHONPATH = "src"
py -3.12 -m unittest discover -s tests -v
```

33/33 kiểm thử đạt. Bộ kiểm thử chạy được trên cả Python 3.11 và 3.12.
