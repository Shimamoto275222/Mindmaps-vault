# Day 2 — Interfaces & Cables

> Nối dây straight-through / crossover, Auto MDI-X, so sánh UTP vs Fiber: xem [[2-Interfaces-and-Cables.excalidraw|mindmap Day 2]]

## Đơn vị tốc độ: bps → Kbps → Mbps → Gbps

Tốc độ đường truyền đo bằng **bit mỗi giây** (bps = bits per second). Mỗi bậc gấp **1000** lần bậc trước:

| Đơn vị   | Đọc        | Bằng       | Số bit / giây             |
| -------- | ---------- | ---------- | ------------------------- |
| **bps**  | bit/s      | —          | 1                         |
| **Kbps** | kilobit/s  | 1000 bps   | 10³ = 1 000               |
| **Mbps** | megabit/s  | 1000 Kbps  | 10⁶ = 1 000 000           |
| **Gbps** | gigabit/s  | 1000 Mbps  | 10⁹ = 1 000 000 000       |
| **Tbps** | terabit/s  | 1000 Gbps  | 10¹² = 1 000 000 000 000  |

> ⭐ Tốc độ mạng dùng hệ **1000**, không phải 1024 như dung lượng RAM / ổ đĩa: 1 Gbps = 1000 Mbps, không phải 1024 Mbps.
> Đổi đơn vị: lên một bậc → **chia 1000** (10 000 Mbps = 10 Gbps); xuống một bậc → **nhân 1000** (1 Gbps = 1000 Mbps).
> Số ở đầu tên chuẩn tính bằng **Mbps**, có chữ **G** thì tính bằng **Gbps**: `100BASE-T` = 100 Mbps · `1000BASE-T` = 1000 Mbps = 1 Gbps · `10GBASE-T` = 10 Gbps.

### bit (b) vs Byte (B)

> ⭐ **b** thường = **bit**, **B** hoa = **Byte**; **1 Byte = 8 bit**.
> - Tốc độ đường truyền ghi bằng **bit** (Mbps); tốc độ tải trên trình duyệt / phần mềm thường ghi bằng **Byte** (MB/s).
> - Mbps → MB/s: **chia 8** — 100 Mbps = 12,5 MB/s · 1 Gbps = 1000 Mbps = 125 MB/s.
> - Thời gian truyền = dung lượng (bit) ÷ tốc độ (bps). Ví dụ tải tệp 1 GB qua đường 100 Mbps: 1 GB = 8 Gb = 8000 Mb → 8000 ÷ 100 = **80 giây** (lý thuyết; thực tế lâu hơn vì header, mất gói…).

## Chuẩn Ethernet trên cáp đồng UTP

| Chuẩn          | Tốc độ   | Tên gọi              | IEEE        | Dài tối đa | Cặp dây dùng                         |
| -------------- | -------- | -------------------- | ----------- | ---------- | ------------------------------------ |
| **10BASE-T**   | 10 Mbps  | Ethernet             | **802.3i**  | 100 m      | 2 cặp (pin 1, 2, 3, 6)               |
| **100BASE-T**  | 100 Mbps | Fast Ethernet        | **802.3u**  | 100 m      | 2 cặp (pin 1, 2, 3, 6)               |
| **1000BASE-T** | 1 Gbps   | Gigabit Ethernet     | **802.3ab** | 100 m      | 4 cặp (cả 8 pin, mỗi cặp gửi + nhận) |
| **10GBASE-T**  | 10 Gbps  | 10 Gigabit Ethernet  | **802.3an** | 100 m      | 4 cặp (cả 8 pin, mỗi cặp gửi + nhận) |

> ⭐ Mọi chuẩn UTP: cáp dài tối đa **100 m**.
> Đọc tên: `1000BASE-T` = **1000** Mbps · **BASE**band signaling · **T**wisted pair (cáp đồng xoắn đôi).

## Chuẩn Ethernet trên cáp quang (Fiber)

| Chuẩn           | Tốc độ  | IEEE        | Loại cáp     | Dài tối đa                     |
| --------------- | ------- | ----------- | ------------ | ------------------------------ |
| **1000BASE-LX** | 1 Gbps  | **802.3z**  | MMF hoặc SMF | **550 m** (MMF) / **5 km** (SMF) |
| **10GBASE-SR**  | 10 Gbps | **802.3ae** | MMF          | **400 m**                      |
| **10GBASE-LR**  | 10 Gbps | **802.3ae** | SMF          | **10 km**                      |
| **10GBASE-ER**  | 10 Gbps | **802.3ae** | SMF          | **30 km**                      |

> MMF = Multimode Fiber · SMF = Single-mode Fiber.
> Mẹo nhớ: **S**R = Short range · **L**R = Long range · **E**R = Extended range.
> ⭐ Ở 10G chỉ **SR** dùng MMF; **LR**, **ER** dùng SMF.

## Pin gửi (TX) / nhận (RX) của từng thiết bị

| Thiết bị     | Nhóm      | Transmit (TX) | Receive (RX) |
| ------------ | --------- | ------------- | ------------ |
| **Router**   | MDI       | 1, 2          | 3, 6         |
| **Firewall** | MDI       | 1, 2          | 3, 6         |
| **PC**       | MDI       | 1, 2          | 3, 6         |
| **Switch**   | **MDI-X** | **3, 6**      | **1, 2**     |

> Bảng này áp dụng cho **10BASE-T / 100BASE-T** (chỉ dùng pin 1, 2, 3, 6). Từ 1000BASE-T trở lên dùng cả 4 cặp, mỗi cặp vừa gửi vừa nhận.
> ⭐ Router, Firewall, PC cùng nhóm (gửi trên 1, 2); Switch nhóm còn lại (gửi trên 3, 6):
> - Nối **khác nhóm** (PC–Switch, Router–Switch, Firewall–Switch) → **straight-through**
> - Nối **cùng nhóm** (Switch–Switch, Router–Router, PC–PC, **Router–PC**) → **crossover**
