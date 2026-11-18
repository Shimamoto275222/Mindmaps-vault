# Collision domain & Broadcast domain

## Collision domain
- Vùng mạng mà nếu 2 thiết bị **gửi cùng lúc** thì frame bị **va chạm (collision)** → phải gửi lại.
- Xảy ra ở môi trường **half-duplex**, dùng chung đường truyền (CSMA/CD).
- **Ranh giới** (thiết bị chặn collision) là thiết bị Layer 2 trở lên: switch, bridge, router.
- Ví dụ 4 PC, A và B gửi cùng lúc:
  - **Hub**: phát tín hiệu ra mọi port → va chạm, cả 4 PC bị ảnh hưởng → **1** collision domain.
  - **Switch**: mỗi port 1 đường riêng (full-duplex) + buffer frame → không va chạm → **4** collision domain.

## Broadcast domain
- Vùng mạng mà **1 gói broadcast** (vd: ARP request, DHCP Discover, dst MAC `FF:FF:FF:FF:FF:FF`) **đến được tất cả** thiết bị.
- **Ranh giới** (thiết bị chặn broadcast) chỉ có **router** (Layer 3) hoặc **VLAN**.
- Ví dụ PC A gửi ARP request:
  - **Switch**: flood frame ra mọi port → tất cả máy đều nhận → vẫn **1** broadcast domain.
  - **Router**: không forward broadcast sang interface khác → broadcast dừng tại router → mỗi interface **1** broadcast domain.

## So sánh (thiết bị có N port)

| Thiết bị   | Layer | Collision domain     | Broadcast domain                   |
| ---------- | ----- | -------------------- | ---------------------------------- |
| **Hub**    | 1     | **1** (cả N port chung) | **1**                              |
| **Switch** | 2     | **N** (mỗi port 1)   | **1** (mặc định) — mỗi VLAN là 1 |
| **Router** | 3     | **N** (mỗi port 1)   | **N** (mỗi port 1)                 |

> Mẹo nhớ: thiết bị **chặn** được loại nào thì là **ranh giới** của domain đó.
> **Hub chặn không gì, Switch chặn collision, Router chặn cả hai.**
