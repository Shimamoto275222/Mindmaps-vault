# MAC table · ARP · Ping

> Lý thuyết (MAC learning, flood/forward, ARP, ICMP Echo): [[5-Ethernet-LAN-Switching.excalidraw]] (Day 5).
> Quy trình ARP chi tiết: [[Layer-1-2-Physical-DataLink]] · Ping trên Linux: [[ping]]

## MAC address table (switch)

```text
SW1# show mac address-table                                    ! xem bảng MAC → port
SW1# clear mac address-table dynamic                           ! xoá hết MAC tự học
SW1# clear mac address-table dynamic address 0c2f.b011.9d00    ! xoá 1 MAC
SW1# clear mac address-table dynamic interface Gi0/1           ! xoá các MAC học ở 1 port
```

```text
          Mac Address Table
-------------------------------------------
Vlan    Mac Address       Type        Ports
----    -----------       --------    -----
   1    0c2f.b011.9d00    DYNAMIC     Gi0/1
   1    0c2f.b06e.4a00    DYNAMIC     Gi0/2
```

- `DYNAMIC` = switch tự học từ Source MAC của frame đi vào port. ⭐ Aging 5 phút.
- Cisco ghi MAC dạng `0c2f.b011.9d00` (3 nhóm × 4 hex).

## ARP table

```text
C:\> arp -a              ! PC Windows: xem ARP table
R1# show arp             ! Cisco: xem ARP table
```

- Cột Type: `dynamic` = học qua ARP · `static` = có sẵn / cấu hình tay.
- `No ARP Entries Found` = ARP table trống, chưa biết MAC của IP nào (Packet Tracer). Windows thật luôn có vài dòng `static` (broadcast, multicast).

## Ping (ICMP Echo Request / Reply)

```text
R1# ping 192.168.1.2     ! Cisco: gửi 5 gói (100 byte)
C:\> ping 192.168.1.2    ! Windows: gửi 4 gói
```

```text
R1# ping 192.168.1.2
Sending 5, 100-byte ICMP Echos to 192.168.1.2, timeout is 2 seconds:
.!!!!
Success rate is 80 percent (4/5), round-trip min/avg/max = 1/1/2 ms
```

- `!` = nhận được Echo Reply · `.` = timeout
- ⭐ Ping lần đầu hay ra `.!!!!`: gói đầu bị bỏ vì máy gửi còn đang chờ ARP tìm MAC. Trên PC Packet Tracer gói đầu có thể `Request timed out` vì cùng lý do.
