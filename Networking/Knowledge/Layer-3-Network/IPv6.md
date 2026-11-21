# IPv6

Liên quan: [[IP-address]] · [[Routing-table]]

## 1. Tại sao có IPv6
- IPv4 chỉ có 32 bit ≈ 4.3 tỷ địa chỉ → **đã hết**. Hiện phải "chữa cháy" bằng private IP + NAT (thậm chí CGNAT).
- IPv6 dài **128 bit** → 2¹²⁸ ≈ 3.4 × 10³⁸ địa chỉ → mỗi thiết bị có **IP public riêng**, **không cần NAT**.

## 2. Cách viết & rút gọn
- 8 nhóm (hextet), mỗi nhóm **16 bit**, viết **hex**, phân cách bằng `:`.
- 2 quy tắc rút gọn:
  1. Bỏ **số 0 đứng đầu** mỗi nhóm: `0db8` → `db8`, `0000` → `0`.
  2. Thay **1 chuỗi** nhóm toàn 0 liên tiếp bằng `::`. ⭐ **Chỉ được dùng `::` 1 lần**.

```
Đầy đủ   2001:0db8:0000:0000:0000:ff00:0042:8329
Bước 1   2001:db8:0:0:0:ff00:42:8329
Bước 2   2001:db8::ff00:42:8329

❌ 2001:db8::1::1   → không biết mỗi "::" thay mấy nhóm 0
```

## 3. Cấu trúc địa chỉ
- Vẫn dùng **CIDR** như IPv4. Mạng LAN gần như **luôn là `/64`**: 64 bit network + 64 bit host (interface ID).

```
2001:db8:abcd : 0012   : 0000:0000:0000:0001 /64
|<-- /48 -->|  subnet  |<-- interface ID -->|
 (ISP cấp)    (16 bit)       (64 bit)
|<- network prefix /64 ->|
```

- ISP thường cấp cho nhà/doanh nghiệp 1 prefix `/48` hoặc `/56` → tự chia ra nhiều subnet `/64`.
- **Không có broadcast** → không phải trừ 2 địa chỉ như IPv4.

## 4. Các loại & dải đặc biệt

| Dải                    | Tên                         | Tương đương IPv4                  | Ghi chú                                                     |
| ---------------------- | --------------------------- | --------------------------------- | ----------------------------------------------------------- |
| `::/128`               | Unspecified                 | `0.0.0.0`                         | Server bind `[::]` = mọi interface                          |
| `::/0`                 | Default route               | `0.0.0.0/0`                       |                                                             |
| `::1/128`              | Loopback                    | `127.0.0.1`                       | Chỉ **1** địa chỉ (IPv4 có cả `/8`)                         |
| `2000::/3`             | **Global Unicast (GUA)**    | Public IP                         | Route được trên Internet, bắt đầu bằng `2` hoặc `3`         |
| `fc00::/7` (thực tế `fd00::/8`) | Unique Local (ULA) | Private (RFC 1918)                | Dùng nội bộ, không ra Internet                              |
| `fe80::/10`            | **Link-local**              | `169.254.0.0/16`                  | ⭐ **Mọi interface luôn tự có**, chỉ dùng trong cùng LAN     |
| `ff00::/8`             | Multicast                   | `224.0.0.0/4`                     | `ff02::1` = mọi máy trong LAN (**thay broadcast**), `ff02::2` = mọi router |
| `2001:db8::/32`        | Documentation               | `192.0.2.0/24`, `203.0.113.0/24`  | Chỉ dùng làm ví dụ trong tài liệu                           |

- 1 interface thường có **nhiều IPv6 cùng lúc**: link-local + GUA (+ địa chỉ tạm thời để bảo vệ privacy).

## 5. Khác biệt chính so với IPv4

|                  | IPv4                       | IPv6                                                    |
| ---------------- | -------------------------- | ------------------------------------------------------- |
| Độ dài           | 32 bit                     | 128 bit                                                 |
| Cách viết        | Thập phân, dấu `.`         | Hex, dấu `:`                                            |
| Broadcast        | Có                         | **Không**, dùng multicast                               |
| Tìm MAC          | ARP                        | **NDP** (Neighbor Discovery, chạy trên ICMPv6)          |
| Cấp IP tự động   | DHCP                       | **SLAAC**: lấy prefix `/64` từ router + tự sinh interface ID. Hoặc DHCPv6 |
| NAT              | Gần như bắt buộc           | Thường **không cần**                                    |
| Header           | 20–60 byte, có checksum    | **Cố định 40 byte**, bỏ checksum → router xử lý nhanh hơn |
| Phân mảnh        | Router và máy gửi đều được | **Chỉ máy gửi** được phân mảnh                          |

## 6. Lệnh hay dùng

```bash
ip -6 addr                     # xem địa chỉ IPv6 (Windows: ipconfig)
#   inet6 2001:db8:abcd:12:8c4f:3a1e:91b2:7d05/64 scope global   ← GUA
#   inet6 fe80::211:22ff:fe33:4455/64 scope link                 ← link-local
ip -6 route                    # routing table IPv6 (vẫn longest prefix match)
ping -6 ::1                    # ping loopback IPv6
curl -6 ifconfig.me            # xem public IPv6 (curl -4 để lấy IPv4)
ping fe80::1%eth0              # link-local phải kèm %interface (zone ID)
curl http://[::1]:8080         # ⭐ IPv6 trong URL phải để trong [ ] vì trùng dấu : với port
```
