# Routing table

Liên quan: [[IP-address]]

## 1. Routing table là gì
- Bảng mà **router** (và cả **máy tính**) tra cứu để quyết định: gói tin có **dst IP** này thì gửi **ra interface nào**, tới **next hop** nào.
- Router **chỉ nhìn dst IP**, tra bảng và chuyển gói đi tiếp. Nó không biết toàn bộ đường đi, chỉ biết **bước kế tiếp** (hop-by-hop).
- Mỗi dòng (route) gồm:

| Cột                     | Ý nghĩa                                                                    |
| ----------------------- | -------------------------------------------------------------------------- |
| **Destination / Prefix** | Mạng đích, dạng CIDR (vd: `10.20.0.0/16`)                                  |
| **Next hop (Gateway)**   | IP router kế tiếp sẽ nhận gói. `directly connected` = mạng nằm ngay trên interface → gửi thẳng tới máy đích |
| **Interface**            | Cổng ra (eth0, wlan0, Gi0/1...)                                            |
| **Metric**               | "Chi phí" của route → nhỏ hơn = tốt hơn (dùng khi trùng prefix)            |
| **Nguồn (Source)**       | Route từ đâu ra (bảng dưới)                                                |

| Nguồn                  | Ký hiệu (Cisco) | Cách có                                                        |
| ---------------------- | --------------- | -------------------------------------------------------------- |
| **Connected**          | `C`             | Tự sinh khi gán IP cho interface                               |
| **Static**             | `S`             | Admin cấu hình tay                                             |
| **Dynamic**            | `O`, `R`, `B`   | Học từ routing protocol: OSPF, RIP, BGP...                     |
| **Default route**      | `S*`            | `0.0.0.0/0`: "không biết thì gửi đây" (gateway of last resort) |

## 2. Ví dụ routing table của router R1

### Sơ đồ mạng

```
                             Internet (8.8.8.8)
                                    │
                             ┌──────┴──────┐
                             │     ISP     │
                             └──────┬──────┘
                                    │ 203.0.113.1
                                    │
                                    │ [203.0.113.0/30]
                                    │
                                    │ eth0: 203.0.113.2
                             ┌──────┴──────┐
                             │     R1      │
                             └──────┬──────┘
        ┌───────────────────────────┼───────────────────────────┐
        │ eth2: 192.168.1.1         │ eth1: 172.16.0.1          │ eth3: 172.16.0.5
        │                           │                           │
        │ [192.168.1.0/24]          │ [172.16.0.0/30]           │ [172.16.0.4/30]
        │                           │                           │
        │                           │ 172.16.0.2                │ 172.16.0.6
 ┌──────┴──────┐             ┌──────┴──────┐             ┌──────┴──────┐
 │   Switch    │             │     R2      │             │     R3      │
 └──────┬──────┘             └──────┬──────┘             └──────┬──────┘
        │                           │                           │
 ┌──────┴──────┐         ┌──────────┴──────────┐      ┌─────────┴─────────┐
 │ PC, laptop  │         │ 10.0.0.0/8          │      │ 10.20.0.0/16      │
 │ 192.168.1.50│         │ 10.20.30.0/24       │      │                   │
 └─────────────┘         └─────────────────────┘      └───────────────────┘
```

Cách đọc:
- `[...]` = **mạng (subnet)** của đường dây đó.
- IP ghi ở **đầu dây** = IP của interface tại đầu đó. Ví dụ dây R1–R2: đầu R1 là `172.16.0.1` (eth1), đầu R2 là `172.16.0.2`.
- Hộp dưới cùng = các mạng nằm **phía sau** Switch / R2 / R3.

**4 interface của R1**: mỗi interface nằm trong 1 mạng → R1 nối **trực tiếp** với 4 mạng này:

| Interface | IP của R1     | Nối tới                 | Mạng của đường nối |
| --------- | ------------- | ----------------------- | ------------------ |
| eth0      | `203.0.113.2` | ISP (`203.0.113.1`)     | `203.0.113.0/30`   |
| eth1      | `172.16.0.1`  | R2 (`172.16.0.2`)       | `172.16.0.0/30`    |
| eth2      | `192.168.1.1` | Switch → PC trong LAN   | `192.168.1.0/24`   |
| eth3      | `172.16.0.5`  | R3 (`172.16.0.6`)       | `172.16.0.4/30`    |

> Dây nối 2 router chỉ cần 2 IP → dùng `/30` (4 IP: network, 2 host, broadcast).
> `172.16.0.0/30` = `.0` network · `.1` R1 · `.2` R2 · `.3` broadcast
> `172.16.0.4/30` = `.4` network · `.5` R1 · `.6` R3 · `.7` broadcast

**Các mạng phía sau R2 / R3**: R1 **không** nối trực tiếp tới các mạng này, phải nhờ R2 / R3 chuyển tiếp:

| Mạng            | Nằm sau | Mô tả                                                                 |
| --------------- | ------- | --------------------------------------------------------------------- |
| `10.0.0.0/8`    | R2      | Trụ sở công ty: mọi mạng `10.x`                                       |
| `10.20.0.0/16`  | R3      | Chi nhánh                                                             |
| `10.20.30.0/24` | R2      | Phòng server: thuộc dải `10.20.x` của chi nhánh nhưng **đặt ở trụ sở** |

**Từ sơ đồ ra routing table**:
- Mạng nối **trực tiếp** vào interface của R1 (4 mạng `[...]`) → route **Connected**, không cần next hop (#1–#4).
- Mạng nằm **phía sau** R2 / R3 → route có **next hop** là IP đầu dây của R2 / R3 (#5–#7).
- Còn lại (Internet) → **default route**, gửi cho ISP (#8).

### Routing table của R1

| #   | Destination        | Next hop            | Interface | Nguồn             |
| --- | ------------------ | ------------------- | --------- | ----------------- |
| 1   | `192.168.1.0/24`   | directly connected  | eth2      | Connected         |
| 2   | `172.16.0.0/30`    | directly connected  | eth1      | Connected         |
| 3   | `172.16.0.4/30`    | directly connected  | eth3      | Connected         |
| 4   | `203.0.113.0/30`   | directly connected  | eth0      | Connected         |
| 5   | `10.0.0.0/8`       | `172.16.0.2` (R2)   | eth1      | Static            |
| 6   | `10.20.0.0/16`     | `172.16.0.6` (R3)   | eth3      | OSPF              |
| 7   | `10.20.30.0/24`    | `172.16.0.2` (R2)   | eth1      | OSPF              |
| 8   | `0.0.0.0/0`        | `203.0.113.1` (ISP) | eth0      | Static (default)  |

> Route 5, 6, 7 **chồng lên nhau** (`/24` nằm trong `/16`, `/16` nằm trong `/8`). Một IP có thể khớp nhiều route cùng lúc → cần **longest prefix match** để chọn.

### Routing table trên máy tính (Linux)
Máy tính cũng có routing table, thường chỉ có 2 dòng:

```bash
$ ip route
default via 192.168.1.1 dev wlan0 proto dhcp metric 600              # default route → gửi cho router
192.168.1.0/24 dev wlan0 proto kernel scope link src 192.168.1.3     # cùng LAN → gửi thẳng (ARP lấy MAC)

$ ip route get 8.8.8.8          # ⭐ hỏi kernel: gói tới IP này sẽ đi route nào
8.8.8.8 via 192.168.1.1 dev wlan0 src 192.168.1.3

$ ip route get 192.168.1.20
192.168.1.20 dev wlan0 src 192.168.1.3     # không có "via" → gửi thẳng, không qua router
```

- Windows: `route print` hoặc `netstat -rn`.

## 3. Cơ chế Longest Prefix Match (LPM)

Khi gói tin tới, router làm như sau:
1. Lấy **dst IP** của gói.
2. Với **từng route**: so `n` bit đầu của dst IP với `n` bit đầu của destination (n = prefix length). Trùng hết thì route đó **match**.
   - Tương đương: `dst IP AND subnet mask == destination network`.
3. Trong các route match, chọn route có **prefix dài nhất** (`/n` lớn nhất), tức là **cụ thể nhất**.
4. Không route nào match (và không có default route) → **drop** gói + gửi **ICMP Destination Unreachable** về máy nguồn.

⭐ Ghi nhớ:
- **Thứ tự các dòng trong bảng không quan trọng**. Không phải "match dòng đầu tiên" như ACL/firewall.
- `0.0.0.0/0` có prefix = 0 → **match mọi IP** nhưng **luôn thua** mọi route khác → chỉ dùng khi không còn route nào khác match.
- `/32` (host route) là cụ thể nhất có thể → luôn thắng nếu match.

## 4. Ví dụ tra bảng của R1

### Ví dụ 1: dst `10.20.30.40`
So từng bit:

```
dst IP           10.20.30.40 = 00001010.00010100.00011110.00101000

#5  10.0.0.0/8      8 bit đầu = 00001010                              ✅ match
#6  10.20.0.0/16   16 bit đầu = 00001010.00010100                     ✅ match
#7  10.20.30.0/24  24 bit đầu = 00001010.00010100.00011110            ✅ match ← dài nhất
#8  0.0.0.0/0       0 bit                                             ✅ match (luôn match)
```
→ Chọn **#7 (/24)** → gửi tới **R2** (`172.16.0.2`) qua **eth1**.

### Ví dụ 2: dst `10.20.99.5`

```
dst IP           10.20.99.5  = 00001010.00010100.01100011.00000101
#7  10.20.30.0/24  24 bit đầu = 00001010.00010100.00011110
                                                  ^^^^^^^^ khác (99 ≠ 30) ❌
```
- Match: #5 (/8), #6 (/16), #8 (/0) → chọn **#6 (/16)** → gửi tới **R3** qua **eth3**.

### Tổng hợp

| dst IP           | Các route match      | Thắng                     | Gửi đi                                   |
| ---------------- | -------------------- | ------------------------- | ---------------------------------------- |
| `10.20.30.40`    | #5, #6, #7, #8       | **#7** `/24`              | R2 (`172.16.0.2`) qua eth1               |
| `10.20.99.5`     | #5, #6, #8           | **#6** `/16`              | R3 (`172.16.0.6`) qua eth3               |
| `10.5.6.7`       | #5, #8               | **#5** `/8`               | R2 (`172.16.0.2`) qua eth1               |
| `192.168.1.50`   | #1, #8               | **#1** `/24` (connected)  | Gửi thẳng tới máy `192.168.1.50` qua eth2 (ARP lấy MAC) |
| `172.16.0.6`     | #3, #8               | **#3** `/30` (connected)  | Gửi thẳng tới R3 qua eth3                |
| `8.8.8.8`        | chỉ #8               | **#8** `/0` (default)     | ISP (`203.0.113.1`) qua eth0             |

> Cùng là mạng `10.x` nhưng đi **3 đường khác nhau** tùy IP cụ thể. Đó là lý do cần LPM.

### Ví dụ 3: prefix không tròn octet (router khác)

| Route            | Dải IP bao phủ                      | Next hop |
| ---------------- | ----------------------------------- | -------- |
| `172.16.0.0/12`  | `172.16.0.0` – `172.31.255.255`     | A        |
| `172.16.0.0/20`  | `172.16.0.0` – `172.16.15.255`      | B        |
| `172.16.8.0/22`  | `172.16.8.0` – `172.16.11.255`      | C        |
| `0.0.0.0/0`      | tất cả                              | D        |

Tính dải bằng block size (xem [[IP-address]]): `/22` → octet 3 có block `4` → `8`–`11`; `/20` → block `16` → `0`–`15`; `/12` → octet 2 có block `16` → `16`–`31`.

| dst IP         | Match              | Thắng          |
| -------------- | ------------------ | -------------- |
| `172.16.9.10`  | /12, /20, /22, /0  | **C** (`/22`)  |
| `172.16.13.1`  | /12, /20, /0       | **B** (`/20`). 13 nằm ngoài `8`–`11` |
| `172.20.1.1`   | /12, /0            | **A** (`/12`)  |
| `172.32.1.1`   | chỉ /0             | **D**. `172.32` nằm ngoài `172.16`–`31` |

## 5. Khi trùng y hệt prefix: AD và Metric
LPM chỉ chọn giữa các prefix **khác độ dài**. Nếu có nhiều route tới **cùng một prefix**, router xét tiếp:

| Bước | Tiêu chí                         | Quy tắc                                       |
| ---- | -------------------------------- | --------------------------------------------- |
| 1    | **Longest prefix match**         | Prefix dài nhất thắng (**luôn xét đầu tiên**) |
| 2    | **Administrative Distance (AD)** | Cùng prefix, khác nguồn → AD **nhỏ** thắng    |
| 3    | **Metric**                       | Cùng nguồn → metric **nhỏ** thắng             |
| 4    | Bằng nhau hết                    | **ECMP**: chia tải trên nhiều đường           |

- AD mặc định (Cisco): Connected `0` · Static `1` · eBGP `20` · OSPF `110` · RIP `120`.
- Ví dụ metric trên Linux: laptop vừa cắm dây vừa bật Wi-Fi → có 2 `default` route. Ethernet `metric 100` thắng Wi-Fi `metric 600` → ưu tiên đi dây.

> ⭐ Bẫy hay gặp: AD/metric **không** thắng được prefix dài hơn.
> Route OSPF `10.20.30.0/24` (AD 110) vẫn thắng route static `10.20.0.0/16` (AD 1) với dst `10.20.30.40`, vì `/24` dài hơn.
> AD/metric quyết định route nào **được đưa vào bảng**. LPM quyết định route nào trong bảng **được dùng cho từng gói**.
