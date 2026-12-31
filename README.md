# Bài thực hành 02 – Communication & Naming

## 1. Thông tin sinh viên

- Trường: Học viện Công nghệ Bưu chính Viễn thông – Phân viện Thành phố Hồ Chí Minh
- Khoa: Công nghệ Thông tin 2
- Học phần: INT1405 – Hệ thống Phân tán
- Họ và tên: Nguyễn Đăng Khoa
- Mã sinh viên: N23DCCN030
- Lớp: D23CQCNPM01-N
- Email: n23dccn030@student.ptithcm.edu.vn

## 2. Mô tả bài tập

### Bài tập thuộc chương

**Lecture 02 – Communication and Naming in Distributed Systems**

Nguồn đề: slide 38 của bài giảng và dòng Lecture 02 trong bảng Group 1 - Attendance Labs.

### Đề bài như đã giao

| Mục | Nội dung trong bảng bài tập |
|---|---|
| Lab Assignment Title | Communication & Naming Lab (RPC / DNS) |
| Language / Stack | Python / C / Linux CLI (dig, BIND) |
| Architecture & Core Technical Task | Configure a basic RPC client-server stub or test DNS hierarchical zone and record resolution. |
| Key Deliverables | RPC stub or DNS zone config, query trace output, short verification summary. |
| Grading Rubric | • RPC Stub / DNS Zone Configuration (40%): Correctly configured RPC marshaling stub or DNS resource records (A, NS, CNAME).<br>• Resolution & Query Trace Verification (40%): Demonstrated iterative/recursive resolution or end-to-end RPC call trace.<br>• Short Lab Summary (20%): Concise explanation of naming/communication behavior observed. |

Nội dung trên slide:

> **Synthesis & Practical Assignment – Lab Briefing**
>
> **Task:** Implement a mini-DHT registry and messaging client.
>
> **Step 1:** Use Sockets/MPI to establish node communication.
>
> **Step 2:** Build an O(log N) finger table for flat name resolution.
>
> **Deliverable:** A fault-tolerant system where a client can discover and message a node even if its IP address changes.

### Yêu cầu bằng tiếng Việt

Bảng bài tập yêu cầu cấu hình stub RPC client-server cơ bản hoặc thử phân giải tên DNS. Bài này chọn nhánh **RPC**. Slide yêu cầu cài đặt sổ đăng ký mini-DHT và client nhắn tin.

1. Dùng Sockets hoặc MPI để các node giao tiếp với nhau.
2. Xây dựng finger table có độ phức tạp O(log N) để phân giải tên phẳng.
3. Hệ thống chịu lỗi: client vẫn tìm được và gửi tin tới một node khi địa chỉ IP của node đó thay đổi.

Sản phẩm cần nộp gồm stub RPC, trace của lời gọi và phần tóm tắt kết quả kiểm chứng.

### Đối chiếu yêu cầu

| Yêu cầu | Vị trí trong repo |
|---|---|
| Stub RPC và marshaling | [client.py](src/dht_lab/client.py), [protocol.py](src/dht_lab/protocol.py), [RPC.md](RPC.md) |
| Trace RPC đầu cuối | [rpc-trace.txt](evidence/rpc-trace.txt), [ảnh](screenshots/rpc.png) |
| Step 1: giao tiếp bằng socket | [node.py](src/dht_lab/node.py), [transport.py](src/dht_lab/transport.py) |
| Step 2: finger table O(log N) | [chord.py](src/dht_lab/chord.py), [benchmark.json](evidence/benchmark.json), [ảnh](screenshots/scaling.png) |
| Nhắn tin, node lỗi, đổi IP | [full-demo.txt](evidence/full-demo.txt), [ảnh](screenshots/dht.png) |
| Tóm tắt kết quả | Mục 5 và [RPC.md](RPC.md) |

## 3. Cách thực hiện

- **RPC:** client stub mã hóa yêu cầu thành JSON UTF-8, thêm tiền tố độ dài 4 byte big-endian rồi gửi qua TCP. Node nhận đọc đủ khung, chuyển thao tác cho hàm xử lý và trả phản hồi mang cùng `request_id`.
- **Phân giải tên:** tên được băm SHA-256 thành khóa 32 bit trên vòng Chord. Mỗi node giữ 32 mục finger để nhảy gần tới node phụ trách khóa.
- **Chịu lỗi:** bản ghi tên được nhân bản trên tối đa ba node. Khi đổi IP, node giữ nguyên tên và ID, tăng `revision` rồi đăng ký lại.

```text
client ──RESOLVE node-c──► node-b ──chuyển tiếp──► node-a ──► owner node-e
       ◄──host, port, trace──────┘                 đọc bản sao: node-e, node-c, node-d
```

[Giao thức và luồng phân giải tên](RPC.md) · [Báo cáo PDF](report/BaoCao_Lab02_N23DCCN030.pdf)

## 4. Hướng dẫn cài đặt và chạy chương trình

Dùng Python 3.12, không cần cài thêm thư viện. Mở PowerShell tại thư mục gốc của bài.

Chạy riêng phần RPC:

```powershell
py -3.12 run.py --rpc-demo
```

Chạy toàn bộ, gồm nhắn tin, node lỗi, đổi IP và benchmark (khoảng một phút):

```powershell
py -3.12 run.py
```

Chương trình ưu tiên các cổng TCP 7101–7105 và tự chọn cổng khác nếu bị chiếm.

## 5. Kết quả thực hiện

**Trace RPC.** Client hỏi node-b về node-c. node-b chuyển tiếp sang node-a (1 hop) và trả về 127.0.0.1:7103, node phụ trách khóa là node-e. Hai dòng SEND và RECV có cùng `request_id`.

![Vòng Chord, lời gọi RESOLVE và phản hồi](screenshots/rpc.png)

**Nhắn tin, node lỗi và đổi IP.** Gửi lại cùng một tin không tạo bản trùng. Khi node-e dừng, client vẫn tra cứu và gửi tin được. Sau khi node-c đổi từ 127.0.0.1 sang 127.0.0.2, ID giữ nguyên, `revision` tăng lên 2 và hộp thư có đủ 3 tin.

![Nhắn tin, dừng node phụ trách và đổi IP](screenshots/dht.png)

**Finger table.** Số hop trung bình của 100 truy vấn ở mỗi cấu hình:

| Số node | Dùng finger table | Đi lần lượt qua successor |
|---:|---:|---:|
| 4 | 0,73 | 1,46 |
| 8 | 1,26 | 3,50 |
| 16 | 1,78 | 7,44 |

Mỗi lần số node gấp đôi, finger table chỉ tốn thêm khoảng 0,5 hop, còn cách đi lần lượt tăng hơn gấp đôi. Kết quả phù hợp với O(log N) so với O(N).

![Benchmark 4, 8 và 16 node](screenshots/scaling.png)

## 6. Kiểm thử

```powershell
$env:PYTHONPATH = "src"
py -3.12 -m unittest discover -s tests -v
```

33/33 kiểm thử đạt trên Python 3.12.
