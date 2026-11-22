# Port

Liên quan: [[IP-address]] · [[OSI-layers]]

## 1. Port là gì
- **IP** tìm đúng **máy**, **port** tìm đúng **ứng dụng/process** trên máy đó.
  - Ví von: IP = địa chỉ toà nhà, port = số phòng.
- Port là số **16 bit** → từ **0 → 65535**. Nằm trong header TCP/UDP (Layer 4).
- **Socket** = `IP:port`, ví dụ `93.184.216.34:443`.
- 1 kết nối được xác định bằng **5-tuple**: `(giao thức, Src IP, Src port, Dst IP, Dst port)`.
  - Nhờ vậy 1 máy mở được nhiều tab tới cùng 1 server: mỗi tab có Src port khác nhau.
- ⭐ TCP và UDP có **2 bộ port riêng**: TCP 53 và UDP 53 là 2 port khác nhau.

```
Client                                    Server
192.168.1.10 : 52341   ───────────►   93.184.216.34 : 443
               └ Src port                             └ Dst port
                 (ephemeral, OS cấp tạm)                (well-known, HTTPS)

Server trả lời: Src port = 443, Dst port = 52341 (đảo ngược)
```

## 2. 3 dải port (IANA)

| Dải             | Tên                                   | Dùng cho                                                                  |
| --------------- | ------------------------------------- | ------------------------------------------------------------------------- |
| `0 – 1023`      | **Well-known** (system ports)         | Dịch vụ chuẩn: HTTP, SSH, DNS…                                            |
| `1024 – 49151`  | **Registered** (user ports)           | Ứng dụng đăng ký với IANA: MySQL 3306, RDP 3389…                          |
| `49152 – 65535` | **Dynamic / Private / Ephemeral**     | OS cấp **tạm** cho phía **client** làm Src port, dùng xong trả lại        |

- ⭐ Trên Linux, process muốn **bind port < 1024** phải có quyền **root**.
- Dải ephemeral thực tế tuỳ OS:
  - Windows: `49152–65535` (đúng chuẩn IANA).
  - Linux: `32768–60999`, xem bằng `cat /proc/sys/net/ipv4/ip_local_port_range`.

## 3. Port well-known hay gặp

| Port      | Giao thức         | TCP/UDP | Ghi chú                                              |
| --------- | ----------------- | ------- | ---------------------------------------------------- |
| 20, 21    | FTP               | TCP     | 21 = điều khiển (lệnh), 20 = truyền dữ liệu          |
| **22**    | **SSH**           | TCP     | Cả SFTP, SCP cũng đi qua 22                          |
| 23        | Telnet            | TCP     | Không mã hoá → đã bị SSH thay thế                    |
| 25        | SMTP              | TCP     | Gửi mail giữa các mail server                        |
| **53**    | **DNS**           | UDP/TCP | Truy vấn thường dùng UDP; TCP khi response lớn       |
| 67, 68    | DHCP              | UDP     | 67 = server, 68 = client                             |
| 69        | TFTP              | UDP     | FTP rút gọn, không xác thực                          |
| **80**    | **HTTP**          | TCP     |                                                      |
| 110       | POP3              | TCP     | Tải mail về máy                                      |
| 123       | NTP               | UDP     | Đồng bộ giờ                                          |
| 143       | IMAP              | TCP     | Đọc mail, đồng bộ trên server                        |
| 161, 162  | SNMP              | UDP     | 161 = query thiết bị, 162 = nhận trap (cảnh báo)     |
| 389       | LDAP              | TCP     | Thư mục người dùng (Active Directory)                |
| **443**   | **HTTPS**         | TCP     | HTTP/3 (QUIC) chạy trên **UDP** 443                  |
| 445       | SMB               | TCP     | Chia sẻ file Windows                                 |
| 587       | SMTP submission   | TCP     | Mail client gửi mail lên server                      |
| 993 / 995 | IMAPS / POP3S     | TCP     | IMAP / POP3 có mã hoá TLS                            |

### Registered port hay gặp (không phải well-known nhưng gặp rất nhiều)

| Port  | Dịch vụ                   |
| ----- | ------------------------- |
| 1433  | Microsoft SQL Server      |
| 3306  | MySQL / MariaDB           |
| 3389  | RDP (Remote Desktop)      |
| 5432  | PostgreSQL                |
| 6379  | Redis                     |
| 8080  | HTTP thay thế (dev/proxy) |
| 27017 | MongoDB                   |

## 4. Xem nhanh
- `ss -tuln`: các port **đang listen** trên máy Linux (`-p` để xem process nào, cần sudo).
- `cat /etc/services`: bảng tra port ↔ tên dịch vụ có sẵn trong Linux.
- Windows: `netstat -ano`.
