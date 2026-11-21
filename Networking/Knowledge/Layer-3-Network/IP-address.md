# IP address (IPv4)

## 1. IPv4 là gì
- Địa chỉ **logic** ở Layer 3 (khác MAC là địa chỉ vật lý ở Layer 2) → router dựa vào IP để **định tuyến** gói tin.
- Dài **32 bit**, chia 4 **octet** (8 bit), viết dạng thập phân: `192.168.1.3` → mỗi octet từ `0` – `255`.
- Tổng cộng 2³² ≈ **4.3 tỷ** địa chỉ → không đủ cho mọi thiết bị → sinh ra **private IP + NAT** (và IPv6).
- Mỗi IP gồm 2 phần:
  - **Network**: máy nằm ở mạng nào (giống tên đường).
  - **Host**: máy nào trong mạng đó (giống số nhà).

## 2. Subnet mask & CIDR
- **Subnet mask** chỉ ra bao nhiêu bit đầu là phần network: bit `1` = network, bit `0` = host.
- **CIDR** (Classless Inter-Domain Routing) viết gọn mask bằng `/n` = số bit `1`.

```
IP      192.168.1.3   = 11000000.10101000.00000001.00000011
Mask    255.255.255.0 = 11111111.11111111.11111111.00000000
                        |<------- network 24 bit ------>|<host 8>|
→ CIDR: 192.168.1.3/24
```

- Công thức với `/n`:
  - Tổng số IP = **2^(32 − n)**
  - Host dùng được = **2^(32 − n) − 2** (trừ network address và broadcast address)

| CIDR    | Subnet mask       | Tổng IP    | Host dùng được | Hay gặp ở                       |
| ------- | ----------------- | ---------- | -------------- | ------------------------------- |
| **/8**  | 255.0.0.0         | 16,777,216 | 16,777,214     | Dải private 10.x                |
| **/16** | 255.255.0.0       | 65,536     | 65,534         | Dải private 192.168.x           |
| **/24** | 255.255.255.0     | 256        | 254            | ⭐ LAN nhà / văn phòng           |
| /25     | 255.255.255.128   | 128        | 126            |                                 |
| /26     | 255.255.255.192   | 64         | 62             |                                 |
| /27     | 255.255.255.224   | 32         | 30             |                                 |
| /28     | 255.255.255.240   | 16         | 14             |                                 |
| **/30** | 255.255.255.252   | 4          | 2              | Link nối 2 router               |
| **/32** | 255.255.255.255   | 1          | —              | Đúng 1 host (route, firewall)   |

## 3. Network address & Broadcast address
Trong mỗi subnet, **IP đầu** và **IP cuối** không gán được cho máy:
- **Network address**: phần host toàn bit `0` → tên của cả mạng (dùng trong bảng định tuyến).
- **Broadcast address**: phần host toàn bit `1` → gửi tới mọi máy trong subnet.

Ví dụ `192.168.1.3/24`:

| Thành phần        | Giá trị                       |
| ----------------- | ----------------------------- |
| Network address   | `192.168.1.0`                 |
| Host dùng được    | `192.168.1.1` – `192.168.1.254` (254 máy) |
| Broadcast address | `192.168.1.255`               |
| Default gateway   | Thường là `192.168.1.1` (IP LAN của router) |

Ví dụ mask không tròn octet `192.168.1.70/26`:
- Octet thứ 4 của mask = `192` → **block size** = `256 − 192 = 64` → các subnet bắt đầu tại `.0`, `.64`, `.128`, `.192`.
- `.70` nằm trong block `.64` – `.127`:
  - Network `192.168.1.64` · Host `.65` – `.126` (62 máy) · Broadcast `192.168.1.127`

> Mẹo: **block size = 256 − octet mask** → tìm bội số của block size ≤ IP là ra network address.

## 4. Public IP vs Private IP

|                    | Public IP                         | Private IP                              |
| ------------------ | --------------------------------- | --------------------------------------- |
| Route trên Internet | ✅ Có, duy nhất toàn cầu          | ❌ Không — router ISP drop ngay           |
| Cấp bởi            | ISP / IANA (phải đăng ký, trả tiền) | Tự cấu hình trong LAN (thường qua DHCP) |
| Trùng lặp          | Không được trùng                  | Mạng khác nhau dùng trùng thoải mái     |
| Ra Internet        | Trực tiếp                         | Phải qua **NAT** trên router            |
| Xem bằng           | `curl ifconfig.me`                | `ipconfig` (Windows) / `ip a` (Linux)   |

**RFC 1918** (1996) định nghĩa **3 dải private** dành riêng cho mạng nội bộ:

| Dải                             | CIDR               | Số IP      | Hay gặp ở         |
| ------------------------------- | ------------------ | ---------- | ----------------- |
| `10.0.0.0` – `10.255.255.255`   | **10.0.0.0/8**     | 16,777,216 | Doanh nghiệp lớn  |
| `172.16.0.0` – `172.31.255.255` | **172.16.0.0/12**  | 1,048,576  | Doanh nghiệp vừa  |
| `192.168.0.0` – `192.168.255.255` | **192.168.0.0/16** | 65,536     | Nhà / SME         |

> ⭐ Bẫy hay gặp: `172.16.0.0/12` chỉ chạy tới `172.31.x.x` → `172.32.0.1` là **public**.
> Mẹo nhớ: **10 — 172.16→31 — 192.168**.

- Ngoài ra `100.64.0.0/10` (RFC 6598) là dải **CGNAT** — nhà mạng dùng khi NAT thêm 1 lớp; nếu IP WAN của router nằm trong dải này thì router không có public IP thật.

## 5. Các IP đặc biệt

| IP / Dải                                | Tên                   | Khi nào gặp                                                       |
| --------------------------------------- | --------------------- | ----------------------------------------------------------------- |
| `0.0.0.0`                               | "Any" / Unspecified   | Server bind tất cả interface; default route `0.0.0.0/0`          |
| `127.0.0.0/8` (thường `127.0.0.1`)      | Loopback              | Nói chuyện với chính máy mình. Hay dùng khi dev local (`localhost`) |
| `169.254.0.0/16`                        | APIPA / Link-local    | Khi DHCP fail — máy tự gán IP để ít ra LAN còn dùng được          |
| `224.0.0.0/4`                           | Multicast             | Gửi 1 gói tới nhiều máy đăng ký nhận (vd: mDNS, video stream)     |
| `255.255.255.255`                       | Limited broadcast     | Gửi mọi máy cùng LAN (DHCP request lúc khởi động)                 |

Ghi chú thêm:
- `0.0.0.0` vs `127.0.0.1` khi chạy server:
  - Bind `127.0.0.1` → **chỉ máy mình** truy cập được.
  - Bind `0.0.0.0` → máy khác trong LAN cũng truy cập được qua IP của máy.
- Thấy máy nhận IP `169.254.x.x` → dấu hiệu **không liên lạc được DHCP server** (kiểm tra cáp / Wi-Fi / router).
- `224.0.0.0/4` = `224.0.0.0` – `239.255.255.255` (mDNS dùng `224.0.0.251`).
- `255.255.255.255` (limited broadcast) **không bao giờ** đi qua router; khác với broadcast của subnet như `192.168.1.255`.
