---

excalidraw-plugin: parsed
tags: [excalidraw]

---
==⚠  Switch to EXCALIDRAW VIEW in the MORE OPTIONS menu of this document. ⚠== You can decompress Drawing data with the command palette: 'Decompress current Excalidraw file'. For more info check in plugin settings under 'Saving'


# Excalidraw Data

## Text Elements
Day 5 — Ethernet LAN Switching ^pI95fjko

① Ethernet Frame ^uGKhPsvf

Cấu trúc Ethernet frame (L2 PDU) ^W54AFQeG

Preamble ^mzNLvWC4

7 byte ^L9e62nbk

SFD ^qebRy3qw

1 byte ^kNC0Sr4r

Destination ^5lPsLOJq

6 byte ^SgZ6I9BG

Source ^xZHlLghp

6 byte ^EfOkkz8N

Type /
Length ^rWhFBvdg

2 byte ^Qg2a6fux

Packet
(payload) ^jCfA9ulG

FCS ^EnYyeW1f

4 byte ^WocoLoVJ

Header ^pXSXXKxn

Trailer ^O8BBs9xa

Header + Trailer = 7 + 1 + 6 + 6 + 2 + 4 = 26 byte ^kaaK8xLu

Trường ^p1Q9KFDC

Kích thước ^Sc4tvVPc

Chức năng ^q6IDjQz2

Preamble ^Fvx8o0Bj

7 byte (56 bit) ^UwzybR9v

10101010 × 7 → đồng bộ clock bên nhận ^8QrTwgXK

SFD
(Start Frame Delimiter) ^LsNfMQeX

1 byte (8 bit) ^H3YnJ4er

10101011 → báo hết preamble,
bắt đầu phần còn lại của frame ^trpTFhzN

Destination ^4f2vOAKd

6 byte (48 bit) ^zF91CKSr

MAC address máy nhận ^sKlLXSfz

Source ^hSBrm3ol

6 byte (48 bit) ^LlAHsvsQ

MAC address máy gửi ^3DoboEki

Type / Length ^kPLxjTib

2 byte (16 bit) ^89pXdOf6

≤ 1500 → Length: độ dài packet bên trong (byte)
≥ 1536 → Type: loại packet bên trong
      IPv4 = 0x0800 · IPv6 = 0x86DD ^G6WCdTvX

FCS
(Frame Check Sequence) ^cDEtxhUP

4 byte (32 bit) ^rE8HYC2L

Phát hiện data bị lỗi bằng thuật toán CRC
(Cyclic Redundancy Check) ^YROMNQ6s

⭐ Thứ tự: Destination đứng TRƯỚC Source
⭐ MAC address = 6 byte (viết bằng 12 ký tự hex)
    3 byte đầu = OUI: mã của hãng sản xuất · 3 byte sau: riêng của từng thiết bị ^jNbGIWsc

💡 Preamble + SFD do phần cứng xử lý (chip PHY trên card mạng)
  → card mạng bóc Preamble + SFD (thường cả FCS) rồi mới đưa frame lên OS
  → Wireshark / tcpdump không thấy Preamble + SFD,
      frame luôn bắt đầu từ Destination MAC ^yWSystNz

⭐ Kích thước tối thiểu của frame ^1E4MxXK9

Destination ^91wKgtv7

6 byte ^TAJYBKY8

Source ^3ftK82Bv

6 byte ^npWQznlf

Type /
Length ^8fvD64GA

2 byte ^Elwek0S3

Packet
(payload) ^8xt1B9zH

≥ 46 byte ^b8PYL7aY

FCS ^2MEksEiu

4 byte ^x6CaSYQk

Frame tối thiểu = 64 byte ^QyfbuR2E

Thường KHÔNG tính Preamble + SFD vào header
  → Header + Trailer = 6 + 6 + 2 + 4 = 18 byte
Payload tối thiểu = 64 − 18 = 46 byte
Payload < 46 byte → thêm padding (các byte 0) cho đủ 46 ^bdkH3G6y

Bảng của SWITCH: MAC → port
Học: đọc SOURCE MAC của MỌI frame đi vào port
   → ghi "MAC này nằm sau port này" (dynamic MAC)
   → MAC đã có thì làm mới bộ đếm
⭐ Aging: 5 phút không thấy frame từ MAC đó → xoá
1 port có thể có nhiều MAC (port nối sang switch khác) ^HfE5I95Z

Destination MAC ^kA6BhMng

Switch làm gì ^gqySdtHr

Known unicast
(có trong bảng) ^8uX8iDUm

Forward: chỉ gửi ra đúng port đó ^I1zKB1vZ

⭐ Unknown unicast
(chưa có trong bảng) ^1EiWms3l

Flood: gửi ra mọi port
trừ port nhận vào ^0qoCMEqh

Broadcast
FFFF.FFFF.FFFF ^H5RF0cc1

Flood ^LE8wTEKi

show mac address-table
   → các cột: Vlan · Mac Address · Type (DYNAMIC) · Ports
clear mac address-table dynamic   → xoá hết MAC tự học
   ... address <MAC>  → xoá 1 MAC  ·  ... interface <port>  → xoá MAC của 1 port
Cisco ghi MAC dạng 0c2f.b011.9d00 (3 nhóm × 4 hex) ^03UkiVBP

② MAC address table ^wN5wiSCh

Biết IP đích nhưng chưa biết MAC đích → hỏi bằng ARP
ARP Request: broadcast · ARP Reply: unicast
IP đích khác mạng → ARP tìm MAC của default gateway
EtherType của ARP = 0x0806
↗ Quy trình chi tiết: sơ đồ ARP trong Layer-1-2-Physical-DataLink ^z5GZQmPw

ARP table ^g0I11zkq

MAC address table ^lfa343Gw

Nằm ở ^dHZIQzvP

Thiết bị có IP: PC, server, router ^zwDeNiaO

Switch ^M8eADiQY

Map ^wgTHMkb0

IP → MAC ^x1NC0QGP

MAC → port ^m2gHEK7E

Học từ ^4ZkE9r01

ARP Request / Reply ^JeIZZnN1

Source MAC của mọi frame ^QStpBPTD

Hết hạn ^IxGTKkQx

Tùy OS (router Cisco: 4 giờ) ^sIxJFqer

⭐ 5 phút (Cisco) ^MeaJvYpm

Lệnh xem ^SR13jfdG

arp -a (PC) · show arp (Cisco) ^3bFlzjjE

show mac address-table ^7vvoDWqa

③ ARP — tìm MAC từ IP ^IKhGSdlm

Ping: kiểm tra 2 host có thông nhau không + đo RTT (round-trip time)
Gửi ICMP Echo Request → nhận ICMP Echo Reply (đều là unicast)
Cisco IOS gửi 5 gói (Windows: 4) ·  ! = có reply  ·  . = timeout
⭐ Ping lần đầu hay ra .!!!! (80%): gói đầu bị bỏ
   vì máy gửi còn đang chờ ARP tìm MAC ^0faGXL3z

R1# ping 192.168.1.2
Sending 5, 100-byte ICMP Echos to 192.168.1.2, timeout is 2 seconds:
.!!!!
Success rate is 80 percent (4/5), round-trip min/avg/max = 1/1/2 ms ^T2RvtTAg

PC1 · Gi0/1
192.168.1.1
MAC aaaa ^oldvOKkM

SW1
(switch) ^yZyClqcF

PC2 · Gi0/2
192.168.1.2
MAC bbbb ^U2It9USj

PC3 · Gi0/3
máy khác
trong LAN ^MzCCPrbA

1. ARP Request (broadcast) ^W35sHI0W

PC1 chưa có MAC của 192.168.1.2 trong ARP table
→ hỏi: "Ai có IP 192.168.1.2? Trả MAC về aaaa"
Dst MAC = FFFF.FFFF.FFFF ^7qXILioL

học aaaa → Gi0/1
Dst broadcast → flood ^HywLg6ty

Switch đọc SOURCE MAC → ghi vào MAC table.
Broadcast → gửi ra mọi port trừ port nhận vào (Gi0/1) ^7QgycbcM

flood ^oepdXg7D

đúng IP của mình
→ trả lời ^Z9AQQIsl

không phải IP
của mình → bỏ qua ^v0c0vdOJ

2. ARP Reply (unicast) ^vRAccsKa

PC2: "192.168.1.2 có MAC bbbb"
Gửi thẳng về aaaa (Dst MAC = aaaa) ^5d4bQ4xJ

học bbbb → Gi0/2
aaaa đã có → forward ^QvnFYO41

Dst MAC aaaa đã có trong MAC table
→ chỉ gửi ra Gi0/1, KHÔNG flood ^V49juuW7

forward ^kPwpQpW5

lưu ARP table
192.168.1.2 → bbbb ^gfmidfwO

MAC table SW1
aaaa → Gi0/1
bbbb → Gi0/2 ^pTbFr9Mg

Giờ cả ARP table (PC1) và MAC table (SW1)
đều đủ → không cần ARP, không flood nữa.
PC3 không gửi gì nên SW1 chưa biết MAC của PC3 ^zhJ7hdYL

3. ICMP Echo Request ^rOd4B7vT

Unicast, Dst MAC = bbbb
→ SW1 tra MAC table, forward ra Gi0/2 ^3UBGFxDJ

4. ICMP Echo Reply ^IW714w4v

Unicast, Dst MAC = aaaa → forward ra Gi0/1.
PC1 nhận reply → ping thành công (Cisco in "!") ^5vKQDVBK

* Gi0/1, Gi0/2, Gi0/3 = port của SW1 mà PC cắm vào · MAC viết tắt cho gọn (MAC thật 6 byte, vd 0c2f.b011.9d00) ^DaGiIJMF

Ping lần đầu PC1 → PC2 qua switch (ARP table + MAC table đang trống) ^552bHjgR

Chú thích: ^afOCYyno

Hành động ^X3uzoWWs

Trạng thái ^k4TJdQm4

Giải thích ^6E1SFG5h

Nét liền = gửi đi, nét đứt = trả lời ^5RC4UiMs

④ Ping — ICMP Echo ^M9hNGWts

Unicast frame: Dst MAC = MAC của 1 máy
Broadcast frame: Dst MAC = FFFF.FFFF.FFFF → mọi máy trong LAN nhận
⭐ Broadcast = LOẠI frame · Flood = VIỆC switch làm
   broadcast luôn bị flood, nhưng bị flood chưa chắc là broadcast
   (unknown unicast cũng bị flood)
↗ Broadcast domain: xem Collision-domain-broadcast-domain ^YFYnd43W

## Element Links
Ao9ZjFvw: [[MAC-ARP-Ping]]

aRHdjKnq: [[MAC-ARP-Ping]]

LUOoPxBo: [[Collision-domain-broadcast-domain]]

4mfAaVmI: [[Layer-1-2-Physical-DataLink]]

%%
## Drawing
```json
{
	"type": "excalidraw",
	"version": 2,
	"source": "https://github.com/zsviczian/obsidian-excalidraw-plugin/releases/tag/2.28.1",
	"elements": [
		{
			"id": "gisB595b",
			"type": "rectangle",
			"x": 0,
			"y": -46.0,
			"width": 576.0,
			"height": 92.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#a5d8ff",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b00",
			"roundness": {
				"type": 3
			},
			"seed": 975685092,
			"version": 3,
			"versionNonce": 1232051090,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "pI95fjko"
				},
				{
					"id": "1drEsEBp",
					"type": "arrow"
				},
				{
					"type": "arrow",
					"id": "PtmN0uFw"
				},
				{
					"type": "arrow",
					"id": "s0ORx9D3"
				},
				{
					"type": "arrow",
					"id": "v3DDaTWr"
				}
			],
			"updated": 1796600000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "pI95fjko",
			"type": "text",
			"x": 36.0,
			"y": -20.0,
			"width": 504.0,
			"height": 40.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b01",
			"roundness": null,
			"seed": 1807967036,
			"version": 2,
			"versionNonce": 490163070,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796300000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Day 5 — Ethernet LAN Switching",
			"rawText": "Day 5 — Ethernet LAN Switching",
			"originalText": "Day 5 — Ethernet LAN Switching",
			"fontSize": 32,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "gisB595b",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "4mJLeUEE",
			"type": "rectangle",
			"x": 726.0,
			"y": -33.5,
			"width": 310.36,
			"height": 67.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffec99",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b02",
			"roundness": {
				"type": 3
			},
			"seed": 743641358,
			"version": 1,
			"versionNonce": 347531674,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "uGKhPsvf"
				},
				{
					"id": "1drEsEBp",
					"type": "arrow"
				},
				{
					"id": "5ysxRI6f",
					"type": "arrow"
				},
				{
					"id": "yqL650oE",
					"type": "arrow"
				},
				{
					"id": "VFYN04KK",
					"type": "arrow"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "uGKhPsvf",
			"type": "text",
			"x": 750.0,
			"y": -17.5,
			"width": 262.36,
			"height": 35.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b03",
			"roundness": null,
			"seed": 768931061,
			"version": 1,
			"versionNonce": 1251459551,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "① Ethernet Frame",
			"rawText": "① Ethernet Frame",
			"originalText": "① Ethernet Frame",
			"fontSize": 28,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "4mJLeUEE",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "xblXRvSv",
			"type": "rectangle",
			"x": 1136.3600000000001,
			"y": -456.75,
			"width": 872,
			"height": 303.5,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"JMiX7Xq1"
			],
			"frameId": null,
			"index": "b04",
			"roundness": {
				"type": 3
			},
			"seed": 1041686514,
			"version": 3,
			"versionNonce": 1915655802,
			"isDeleted": false,
			"boundElements": [
				{
					"id": "5ysxRI6f",
					"type": "arrow"
				},
				{
					"id": "47DWzKfA",
					"type": "arrow"
				},
				{
					"id": "WLTqQJIg",
					"type": "arrow"
				}
			],
			"updated": 1796300000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "W54AFQeG",
			"type": "text",
			"x": 1162.3600000000001,
			"y": -430.75,
			"width": 369.6,
			"height": 27.5,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"JMiX7Xq1"
			],
			"frameId": null,
			"index": "b05",
			"roundness": null,
			"seed": 1534877994,
			"version": 1,
			"versionNonce": 181513452,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Cấu trúc Ethernet frame (L2 PDU)",
			"rawText": "Cấu trúc Ethernet frame (L2 PDU)",
			"originalText": "Cấu trúc Ethernet frame (L2 PDU)",
			"fontSize": 22,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "ayziD7tW",
			"type": "rectangle",
			"x": 1162.3600000000001,
			"y": -332.75,
			"width": 115,
			"height": 70,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "#e9ecef",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"JMiX7Xq1"
			],
			"frameId": null,
			"index": "b06",
			"roundness": {
				"type": 3
			},
			"seed": 879732931,
			"version": 1,
			"versionNonce": 721660072,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "mzNLvWC4"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "mzNLvWC4",
			"type": "text",
			"x": 1179.2700000000002,
			"y": -309.0,
			"width": 81.18,
			"height": 22.5,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"JMiX7Xq1"
			],
			"frameId": null,
			"index": "b07",
			"roundness": null,
			"seed": 1753191373,
			"version": 1,
			"versionNonce": 334122643,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Preamble",
			"rawText": "Preamble",
			"originalText": "Preamble",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "ayziD7tW",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "L9e62nbk",
			"type": "text",
			"x": 1191.5100000000002,
			"y": -252.75,
			"width": 56.7,
			"height": 22.5,
			"angle": 0,
			"strokeColor": "#1971c2",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"JMiX7Xq1"
			],
			"frameId": null,
			"index": "b08",
			"roundness": null,
			"seed": 457393021,
			"version": 1,
			"versionNonce": 1264236511,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "7 byte",
			"rawText": "7 byte",
			"originalText": "7 byte",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "NYD6ljBv",
			"type": "rectangle",
			"x": 1277.3600000000001,
			"y": -332.75,
			"width": 80,
			"height": 70,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "#e9ecef",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"JMiX7Xq1"
			],
			"frameId": null,
			"index": "b09",
			"roundness": {
				"type": 3
			},
			"seed": 165092794,
			"version": 1,
			"versionNonce": 150538920,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "qebRy3qw"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "qebRy3qw",
			"type": "text",
			"x": 1300.6200000000001,
			"y": -309.0,
			"width": 33.480000000000004,
			"height": 22.5,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"JMiX7Xq1"
			],
			"frameId": null,
			"index": "b0A",
			"roundness": null,
			"seed": 1101039452,
			"version": 1,
			"versionNonce": 143298983,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "SFD",
			"rawText": "SFD",
			"originalText": "SFD",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "NYD6ljBv",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "kNC0Sr4r",
			"type": "text",
			"x": 1289.0100000000002,
			"y": -252.75,
			"width": 56.7,
			"height": 22.5,
			"angle": 0,
			"strokeColor": "#1971c2",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"JMiX7Xq1"
			],
			"frameId": null,
			"index": "b0B",
			"roundness": null,
			"seed": 2114550040,
			"version": 1,
			"versionNonce": 1195082794,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "1 byte",
			"rawText": "1 byte",
			"originalText": "1 byte",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "l5MU6ujo",
			"type": "rectangle",
			"x": 1357.3600000000001,
			"y": -332.75,
			"width": 140,
			"height": 70,
			"angle": 0,
			"strokeColor": "#e03131",
			"backgroundColor": "#ffc9c9",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"JMiX7Xq1"
			],
			"frameId": null,
			"index": "b0C",
			"roundness": {
				"type": 3
			},
			"seed": 739680783,
			"version": 1,
			"versionNonce": 945935537,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "5lPsLOJq"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "5lPsLOJq",
			"type": "text",
			"x": 1376.42,
			"y": -309.0,
			"width": 101.88,
			"height": 22.5,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"JMiX7Xq1"
			],
			"frameId": null,
			"index": "b0D",
			"roundness": null,
			"seed": 1757053850,
			"version": 1,
			"versionNonce": 385563869,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Destination",
			"rawText": "Destination",
			"originalText": "Destination",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "l5MU6ujo",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "SgZ6I9BG",
			"type": "text",
			"x": 1399.0100000000002,
			"y": -252.75,
			"width": 56.7,
			"height": 22.5,
			"angle": 0,
			"strokeColor": "#1971c2",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"JMiX7Xq1"
			],
			"frameId": null,
			"index": "b0E",
			"roundness": null,
			"seed": 1213518822,
			"version": 1,
			"versionNonce": 929875473,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "6 byte",
			"rawText": "6 byte",
			"originalText": "6 byte",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "7RnsSy0w",
			"type": "rectangle",
			"x": 1497.3600000000001,
			"y": -332.75,
			"width": 120,
			"height": 70,
			"angle": 0,
			"strokeColor": "#e03131",
			"backgroundColor": "#ffc9c9",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"JMiX7Xq1"
			],
			"frameId": null,
			"index": "b0F",
			"roundness": {
				"type": 3
			},
			"seed": 61110241,
			"version": 1,
			"versionNonce": 1028199887,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "xZHlLghp"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "xZHlLghp",
			"type": "text",
			"x": 1527.0300000000002,
			"y": -309.0,
			"width": 60.660000000000004,
			"height": 22.5,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"JMiX7Xq1"
			],
			"frameId": null,
			"index": "b0G",
			"roundness": null,
			"seed": 1322208902,
			"version": 1,
			"versionNonce": 511685853,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Source",
			"rawText": "Source",
			"originalText": "Source",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "7RnsSy0w",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "EfOkkz8N",
			"type": "text",
			"x": 1529.0100000000002,
			"y": -252.75,
			"width": 56.7,
			"height": 22.5,
			"angle": 0,
			"strokeColor": "#1971c2",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"JMiX7Xq1"
			],
			"frameId": null,
			"index": "b0H",
			"roundness": null,
			"seed": 1177513733,
			"version": 1,
			"versionNonce": 53531126,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "6 byte",
			"rawText": "6 byte",
			"originalText": "6 byte",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "HoXdffNA",
			"type": "rectangle",
			"x": 1617.3600000000001,
			"y": -332.75,
			"width": 105,
			"height": 70,
			"angle": 0,
			"strokeColor": "#e8590c",
			"backgroundColor": "#ffd8a8",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"JMiX7Xq1"
			],
			"frameId": null,
			"index": "b0I",
			"roundness": {
				"type": 3
			},
			"seed": 283369114,
			"version": 1,
			"versionNonce": 1795738661,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "rWhFBvdg"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "rWhFBvdg",
			"type": "text",
			"x": 1639.5300000000002,
			"y": -320.25,
			"width": 60.660000000000004,
			"height": 45.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"JMiX7Xq1"
			],
			"frameId": null,
			"index": "b0J",
			"roundness": null,
			"seed": 514190819,
			"version": 1,
			"versionNonce": 913399721,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Type /\nLength",
			"rawText": "Type /\nLength",
			"originalText": "Type /\nLength",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "HoXdffNA",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "Qg2a6fux",
			"type": "text",
			"x": 1641.5100000000002,
			"y": -252.75,
			"width": 56.7,
			"height": 22.5,
			"angle": 0,
			"strokeColor": "#1971c2",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"JMiX7Xq1"
			],
			"frameId": null,
			"index": "b0K",
			"roundness": null,
			"seed": 1064773364,
			"version": 1,
			"versionNonce": 2043574349,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "2 byte",
			"rawText": "2 byte",
			"originalText": "2 byte",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "0rfnCMNi",
			"type": "rectangle",
			"x": 1722.3600000000001,
			"y": -332.75,
			"width": 180,
			"height": 70,
			"angle": 0,
			"strokeColor": "#2f9e44",
			"backgroundColor": "#d3f9d8",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"JMiX7Xq1"
			],
			"frameId": null,
			"index": "b0L",
			"roundness": {
				"type": 3
			},
			"seed": 1954798341,
			"version": 1,
			"versionNonce": 1160679863,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "jCfA9ulG"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "jCfA9ulG",
			"type": "text",
			"x": 1774.02,
			"y": -320.25,
			"width": 76.68,
			"height": 45.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"JMiX7Xq1"
			],
			"frameId": null,
			"index": "b0M",
			"roundness": null,
			"seed": 1129931122,
			"version": 1,
			"versionNonce": 851775110,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Packet\n(payload)",
			"rawText": "Packet\n(payload)",
			"originalText": "Packet\n(payload)",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "0rfnCMNi",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "MOoAlThL",
			"type": "rectangle",
			"x": 1902.3600000000001,
			"y": -332.75,
			"width": 80,
			"height": 70,
			"angle": 0,
			"strokeColor": "#e03131",
			"backgroundColor": "#ffc9c9",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"JMiX7Xq1"
			],
			"frameId": null,
			"index": "b0N",
			"roundness": {
				"type": 3
			},
			"seed": 333958990,
			"version": 1,
			"versionNonce": 849119027,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "EnYyeW1f"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "EnYyeW1f",
			"type": "text",
			"x": 1925.6200000000001,
			"y": -309.0,
			"width": 33.480000000000004,
			"height": 22.5,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"JMiX7Xq1"
			],
			"frameId": null,
			"index": "b0O",
			"roundness": null,
			"seed": 711694898,
			"version": 1,
			"versionNonce": 1491611279,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "FCS",
			"rawText": "FCS",
			"originalText": "FCS",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "MOoAlThL",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "WocoLoVJ",
			"type": "text",
			"x": 1914.0100000000002,
			"y": -252.75,
			"width": 56.7,
			"height": 22.5,
			"angle": 0,
			"strokeColor": "#1971c2",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"JMiX7Xq1"
			],
			"frameId": null,
			"index": "b0P",
			"roundness": null,
			"seed": 1207550883,
			"version": 1,
			"versionNonce": 839319467,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "4 byte",
			"rawText": "4 byte",
			"originalText": "4 byte",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "DHeBsfKW",
			"type": "line",
			"x": 1166.3600000000001,
			"y": -336.75,
			"width": 552.0,
			"height": 10.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"JMiX7Xq1"
			],
			"frameId": null,
			"index": "b0Q",
			"roundness": {
				"type": 2
			},
			"seed": 83944787,
			"version": 1,
			"versionNonce": 169796882,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0.0,
					0.0
				],
				[
					0.0,
					-10.0
				],
				[
					552.0,
					-10.0
				],
				[
					552.0,
					0.0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"polygon": false
		},
		{
			"id": "SF0aNNLv",
			"type": "line",
			"x": 1442.3600000000001,
			"y": -346.75,
			"width": 0.0,
			"height": 8.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"JMiX7Xq1"
			],
			"frameId": null,
			"index": "b0R",
			"roundness": {
				"type": 2
			},
			"seed": 1534096570,
			"version": 1,
			"versionNonce": 2033421988,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0.0,
					0.0
				],
				[
					0.0,
					-8.0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"polygon": false
		},
		{
			"id": "pXSXXKxn",
			"type": "text",
			"x": 1412.0300000000002,
			"y": -379.25,
			"width": 60.660000000000004,
			"height": 22.5,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"JMiX7Xq1"
			],
			"frameId": null,
			"index": "b0S",
			"roundness": null,
			"seed": 1292680767,
			"version": 1,
			"versionNonce": 1630797491,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Header",
			"rawText": "Header",
			"originalText": "Header",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "XKXkI2ws",
			"type": "line",
			"x": 1906.3600000000001,
			"y": -336.75,
			"width": 72.0,
			"height": 10.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"JMiX7Xq1"
			],
			"frameId": null,
			"index": "b0T",
			"roundness": {
				"type": 2
			},
			"seed": 2038674473,
			"version": 1,
			"versionNonce": 1706424060,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0.0,
					0.0
				],
				[
					0.0,
					-10.0
				],
				[
					72.0,
					-10.0
				],
				[
					72.0,
					0.0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"polygon": false
		},
		{
			"id": "PX8WIUuC",
			"type": "line",
			"x": 1942.3600000000001,
			"y": -346.75,
			"width": 0.0,
			"height": 8.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"JMiX7Xq1"
			],
			"frameId": null,
			"index": "b0U",
			"roundness": {
				"type": 2
			},
			"seed": 1577859171,
			"version": 1,
			"versionNonce": 443971106,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0.0,
					0.0
				],
				[
					0.0,
					-8.0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"polygon": false
		},
		{
			"id": "O8BBs9xa",
			"type": "text",
			"x": 1911.2200000000003,
			"y": -379.25,
			"width": 62.28,
			"height": 22.5,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"JMiX7Xq1"
			],
			"frameId": null,
			"index": "b0V",
			"roundness": null,
			"seed": 1552231134,
			"version": 1,
			"versionNonce": 645266047,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Trailer",
			"rawText": "Trailer",
			"originalText": "Trailer",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "kaaK8xLu",
			"type": "text",
			"x": 1332.3600000000001,
			"y": -204.25,
			"width": 480.0,
			"height": 25.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"JMiX7Xq1"
			],
			"frameId": null,
			"index": "b0W",
			"roundness": null,
			"seed": 380515781,
			"version": 1,
			"versionNonce": 1874369751,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Header + Trailer = 7 + 1 + 6 + 6 + 2 + 4 = 26 byte",
			"rawText": "Header + Trailer = 7 + 1 + 6 + 6 + 2 + 4 = 26 byte",
			"originalText": "Header + Trailer = 7 + 1 + 6 + 6 + 2 + 4 = 26 byte",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "DXlmoGUJ",
			"type": "rectangle",
			"x": 1136.3600000000001,
			"y": -123.25,
			"width": 976.4,
			"height": 447.0,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"hdqje1xH"
			],
			"frameId": null,
			"index": "b0X",
			"roundness": {
				"type": 3
			},
			"seed": 1155716255,
			"version": 1,
			"versionNonce": 67248633,
			"isDeleted": false,
			"boundElements": [
				{
					"id": "yqL650oE",
					"type": "arrow"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "jKXX1DOE",
			"type": "rectangle",
			"x": 1152.3600000000001,
			"y": -107.25,
			"width": 266.2,
			"height": 45.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ced4da",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"hdqje1xH"
			],
			"frameId": null,
			"index": "b0Y",
			"roundness": {
				"type": 3
			},
			"seed": 1581629353,
			"version": 1,
			"versionNonce": 657915252,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "p1Q9KFDC"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "p1Q9KFDC",
			"type": "text",
			"x": 1251.7600000000002,
			"y": -97.25,
			"width": 67.4,
			"height": 25.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"hdqje1xH"
			],
			"frameId": null,
			"index": "b0Z",
			"roundness": null,
			"seed": 416020066,
			"version": 1,
			"versionNonce": 333376763,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Trường",
			"rawText": "Trường",
			"originalText": "Trường",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "jKXX1DOE",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "K5eRumg1",
			"type": "rectangle",
			"x": 1418.5600000000002,
			"y": -107.25,
			"width": 172.20000000000002,
			"height": 45.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ced4da",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"hdqje1xH"
			],
			"frameId": null,
			"index": "b0a",
			"roundness": {
				"type": 3
			},
			"seed": 1143096266,
			"version": 1,
			"versionNonce": 526428772,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "Sc4tvVPc"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "Sc4tvVPc",
			"type": "text",
			"x": 1451.16,
			"y": -97.25,
			"width": 107.0,
			"height": 25.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"hdqje1xH"
			],
			"frameId": null,
			"index": "b0b",
			"roundness": null,
			"seed": 1887932842,
			"version": 1,
			"versionNonce": 509759434,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Kích thước",
			"rawText": "Kích thước",
			"originalText": "Kích thước",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "K5eRumg1",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "6mQbx9g0",
			"type": "rectangle",
			"x": 1590.7600000000002,
			"y": -107.25,
			"width": 506.0,
			"height": 45.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ced4da",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"hdqje1xH"
			],
			"frameId": null,
			"index": "b0c",
			"roundness": {
				"type": 3
			},
			"seed": 1926753156,
			"version": 1,
			"versionNonce": 254320572,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "q6IDjQz2"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "q6IDjQz2",
			"type": "text",
			"x": 1795.7600000000002,
			"y": -97.25,
			"width": 96.0,
			"height": 25.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"hdqje1xH"
			],
			"frameId": null,
			"index": "b0d",
			"roundness": null,
			"seed": 2131664763,
			"version": 1,
			"versionNonce": 443157247,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Chức năng",
			"rawText": "Chức năng",
			"originalText": "Chức năng",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "6mQbx9g0",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "yHfBT8VM",
			"type": "rectangle",
			"x": 1152.3600000000001,
			"y": -62.25,
			"width": 266.2,
			"height": 45.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#e7f5ff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"hdqje1xH"
			],
			"frameId": null,
			"index": "b0e",
			"roundness": {
				"type": 3
			},
			"seed": 1747522165,
			"version": 1,
			"versionNonce": 1013511462,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "Fvx8o0Bj"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "Fvx8o0Bj",
			"type": "text",
			"x": 1240.3600000000001,
			"y": -52.25,
			"width": 90.2,
			"height": 25.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"hdqje1xH"
			],
			"frameId": null,
			"index": "b0f",
			"roundness": null,
			"seed": 256348185,
			"version": 1,
			"versionNonce": 227428677,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Preamble",
			"rawText": "Preamble",
			"originalText": "Preamble",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "yHfBT8VM",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "mZ2cGM29",
			"type": "rectangle",
			"x": 1418.5600000000002,
			"y": -62.25,
			"width": 172.20000000000002,
			"height": 45.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffffff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"hdqje1xH"
			],
			"frameId": null,
			"index": "b0g",
			"roundness": {
				"type": 3
			},
			"seed": 963601888,
			"version": 1,
			"versionNonce": 1650069266,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "UwzybR9v"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "UwzybR9v",
			"type": "text",
			"x": 1433.5600000000002,
			"y": -52.25,
			"width": 142.20000000000002,
			"height": 25.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"hdqje1xH"
			],
			"frameId": null,
			"index": "b0h",
			"roundness": null,
			"seed": 1797675715,
			"version": 1,
			"versionNonce": 233832387,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "7 byte (56 bit)",
			"rawText": "7 byte (56 bit)",
			"originalText": "7 byte (56 bit)",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "mZ2cGM29",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "6BZ22lLD",
			"type": "rectangle",
			"x": 1590.7600000000002,
			"y": -62.25,
			"width": 506.0,
			"height": 45.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffffff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"hdqje1xH"
			],
			"frameId": null,
			"index": "b0i",
			"roundness": {
				"type": 3
			},
			"seed": 1908940817,
			"version": 1,
			"versionNonce": 1848257832,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "8QrTwgXK"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "8QrTwgXK",
			"type": "text",
			"x": 1604.7600000000002,
			"y": -52.25,
			"width": 389.8,
			"height": 25.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"hdqje1xH"
			],
			"frameId": null,
			"index": "b0j",
			"roundness": null,
			"seed": 1840809738,
			"version": 1,
			"versionNonce": 1235581383,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "10101010 × 7 → đồng bộ clock bên nhận",
			"rawText": "10101010 × 7 → đồng bộ clock bên nhận",
			"originalText": "10101010 × 7 → đồng bộ clock bên nhận",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "6BZ22lLD",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "QSYnYfG2",
			"type": "rectangle",
			"x": 1152.3600000000001,
			"y": -17.25,
			"width": 266.2,
			"height": 70.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#e7f5ff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"hdqje1xH"
			],
			"frameId": null,
			"index": "b0k",
			"roundness": {
				"type": 3
			},
			"seed": 1880578560,
			"version": 1,
			"versionNonce": 1832255913,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "LsNfMQeX"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "LsNfMQeX",
			"type": "text",
			"x": 1167.3600000000001,
			"y": -7.25,
			"width": 236.2,
			"height": 50.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"hdqje1xH"
			],
			"frameId": null,
			"index": "b0l",
			"roundness": null,
			"seed": 2116916424,
			"version": 1,
			"versionNonce": 1134875589,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "SFD\n(Start Frame Delimiter)",
			"rawText": "SFD\n(Start Frame Delimiter)",
			"originalText": "SFD\n(Start Frame Delimiter)",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "QSYnYfG2",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "lTBm6Aih",
			"type": "rectangle",
			"x": 1418.5600000000002,
			"y": -17.25,
			"width": 172.20000000000002,
			"height": 70.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffffff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"hdqje1xH"
			],
			"frameId": null,
			"index": "b0m",
			"roundness": {
				"type": 3
			},
			"seed": 1826324944,
			"version": 1,
			"versionNonce": 485978246,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "H3YnJ4er"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "H3YnJ4er",
			"type": "text",
			"x": 1439.7600000000002,
			"y": 5.25,
			"width": 129.8,
			"height": 25.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"hdqje1xH"
			],
			"frameId": null,
			"index": "b0n",
			"roundness": null,
			"seed": 475756237,
			"version": 1,
			"versionNonce": 726082138,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "1 byte (8 bit)",
			"rawText": "1 byte (8 bit)",
			"originalText": "1 byte (8 bit)",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "lTBm6Aih",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "ITIiZvyb",
			"type": "rectangle",
			"x": 1590.7600000000002,
			"y": -17.25,
			"width": 506.0,
			"height": 70.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffffff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"hdqje1xH"
			],
			"frameId": null,
			"index": "b0o",
			"roundness": {
				"type": 3
			},
			"seed": 1157091411,
			"version": 1,
			"versionNonce": 1841726518,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "trpTFhzN"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "trpTFhzN",
			"type": "text",
			"x": 1604.7600000000002,
			"y": -7.25,
			"width": 306.8,
			"height": 50.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"hdqje1xH"
			],
			"frameId": null,
			"index": "b0p",
			"roundness": null,
			"seed": 198667747,
			"version": 1,
			"versionNonce": 444541332,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "10101011 → báo hết preamble,\nbắt đầu phần còn lại của frame",
			"rawText": "10101011 → báo hết preamble,\nbắt đầu phần còn lại của frame",
			"originalText": "10101011 → báo hết preamble,\nbắt đầu phần còn lại của frame",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "ITIiZvyb",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "xx1R3jQq",
			"type": "rectangle",
			"x": 1152.3600000000001,
			"y": 52.75,
			"width": 266.2,
			"height": 45.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#e7f5ff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"hdqje1xH"
			],
			"frameId": null,
			"index": "b0q",
			"roundness": {
				"type": 3
			},
			"seed": 1367704815,
			"version": 1,
			"versionNonce": 964707318,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "4f2vOAKd"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "4f2vOAKd",
			"type": "text",
			"x": 1228.8600000000001,
			"y": 62.75,
			"width": 113.2,
			"height": 25.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"hdqje1xH"
			],
			"frameId": null,
			"index": "b0r",
			"roundness": null,
			"seed": 1320365566,
			"version": 1,
			"versionNonce": 1551672511,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Destination",
			"rawText": "Destination",
			"originalText": "Destination",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "xx1R3jQq",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "8IuAVIld",
			"type": "rectangle",
			"x": 1418.5600000000002,
			"y": 52.75,
			"width": 172.20000000000002,
			"height": 45.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffffff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"hdqje1xH"
			],
			"frameId": null,
			"index": "b0s",
			"roundness": {
				"type": 3
			},
			"seed": 1391387558,
			"version": 1,
			"versionNonce": 232290522,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "zF91CKSr"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "zF91CKSr",
			"type": "text",
			"x": 1433.5600000000002,
			"y": 62.75,
			"width": 142.20000000000002,
			"height": 25.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"hdqje1xH"
			],
			"frameId": null,
			"index": "b0t",
			"roundness": null,
			"seed": 841681140,
			"version": 1,
			"versionNonce": 893016028,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "6 byte (48 bit)",
			"rawText": "6 byte (48 bit)",
			"originalText": "6 byte (48 bit)",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "8IuAVIld",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "ymLBGhGl",
			"type": "rectangle",
			"x": 1590.7600000000002,
			"y": 52.75,
			"width": 506.0,
			"height": 45.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffffff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"hdqje1xH"
			],
			"frameId": null,
			"index": "b0u",
			"roundness": {
				"type": 3
			},
			"seed": 451262244,
			"version": 1,
			"versionNonce": 1246023951,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "sKlLXSfz"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "sKlLXSfz",
			"type": "text",
			"x": 1604.7600000000002,
			"y": 62.75,
			"width": 220.4,
			"height": 25.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"hdqje1xH"
			],
			"frameId": null,
			"index": "b0v",
			"roundness": null,
			"seed": 2142468428,
			"version": 1,
			"versionNonce": 1195419489,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "MAC address máy nhận",
			"rawText": "MAC address máy nhận",
			"originalText": "MAC address máy nhận",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "ymLBGhGl",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "tkOSNCUm",
			"type": "rectangle",
			"x": 1152.3600000000001,
			"y": 97.75,
			"width": 266.2,
			"height": 45.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#e7f5ff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"hdqje1xH"
			],
			"frameId": null,
			"index": "b0w",
			"roundness": {
				"type": 3
			},
			"seed": 1753641125,
			"version": 1,
			"versionNonce": 1716931560,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "hSBrm3ol"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "hSBrm3ol",
			"type": "text",
			"x": 1251.7600000000002,
			"y": 107.75,
			"width": 67.4,
			"height": 25.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"hdqje1xH"
			],
			"frameId": null,
			"index": "b0x",
			"roundness": null,
			"seed": 508790593,
			"version": 1,
			"versionNonce": 1714433206,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Source",
			"rawText": "Source",
			"originalText": "Source",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "tkOSNCUm",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "WmrH0tAp",
			"type": "rectangle",
			"x": 1418.5600000000002,
			"y": 97.75,
			"width": 172.20000000000002,
			"height": 45.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffffff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"hdqje1xH"
			],
			"frameId": null,
			"index": "b0y",
			"roundness": {
				"type": 3
			},
			"seed": 230816177,
			"version": 1,
			"versionNonce": 2108623005,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "LlAHsvsQ"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "LlAHsvsQ",
			"type": "text",
			"x": 1433.5600000000002,
			"y": 107.75,
			"width": 142.20000000000002,
			"height": 25.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"hdqje1xH"
			],
			"frameId": null,
			"index": "b0z",
			"roundness": null,
			"seed": 306064370,
			"version": 1,
			"versionNonce": 308800403,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "6 byte (48 bit)",
			"rawText": "6 byte (48 bit)",
			"originalText": "6 byte (48 bit)",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "WmrH0tAp",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "OylTZR62",
			"type": "rectangle",
			"x": 1590.7600000000002,
			"y": 97.75,
			"width": 506.0,
			"height": 45.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffffff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"hdqje1xH"
			],
			"frameId": null,
			"index": "b10",
			"roundness": {
				"type": 3
			},
			"seed": 188686922,
			"version": 1,
			"versionNonce": 631253515,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "3DoboEki"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "3DoboEki",
			"type": "text",
			"x": 1604.7600000000002,
			"y": 107.75,
			"width": 204.8,
			"height": 25.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"hdqje1xH"
			],
			"frameId": null,
			"index": "b11",
			"roundness": null,
			"seed": 780764699,
			"version": 1,
			"versionNonce": 590863754,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "MAC address máy gửi",
			"rawText": "MAC address máy gửi",
			"originalText": "MAC address máy gửi",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "OylTZR62",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "JIvIlz0q",
			"type": "rectangle",
			"x": 1152.3600000000001,
			"y": 142.75,
			"width": 266.2,
			"height": 95.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#e7f5ff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"hdqje1xH"
			],
			"frameId": null,
			"index": "b12",
			"roundness": {
				"type": 3
			},
			"seed": 262989256,
			"version": 1,
			"versionNonce": 1867685778,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "kPLxjTib"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "kPLxjTib",
			"type": "text",
			"x": 1216.96,
			"y": 177.75,
			"width": 137.0,
			"height": 25.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"hdqje1xH"
			],
			"frameId": null,
			"index": "b13",
			"roundness": null,
			"seed": 506217914,
			"version": 1,
			"versionNonce": 1717745494,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Type / Length",
			"rawText": "Type / Length",
			"originalText": "Type / Length",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "JIvIlz0q",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "moB3bjkO",
			"type": "rectangle",
			"x": 1418.5600000000002,
			"y": 142.75,
			"width": 172.20000000000002,
			"height": 95.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffffff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"hdqje1xH"
			],
			"frameId": null,
			"index": "b14",
			"roundness": {
				"type": 3
			},
			"seed": 612284472,
			"version": 1,
			"versionNonce": 1361913937,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "89pXdOf6"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "89pXdOf6",
			"type": "text",
			"x": 1433.5600000000002,
			"y": 177.75,
			"width": 142.20000000000002,
			"height": 25.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"hdqje1xH"
			],
			"frameId": null,
			"index": "b15",
			"roundness": null,
			"seed": 851905302,
			"version": 1,
			"versionNonce": 491621292,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "2 byte (16 bit)",
			"rawText": "2 byte (16 bit)",
			"originalText": "2 byte (16 bit)",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "moB3bjkO",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "3jG38mQn",
			"type": "rectangle",
			"x": 1590.7600000000002,
			"y": 142.75,
			"width": 506.0,
			"height": 95.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffffff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"hdqje1xH"
			],
			"frameId": null,
			"index": "b16",
			"roundness": {
				"type": 3
			},
			"seed": 927742585,
			"version": 1,
			"versionNonce": 1005487415,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "G6WCdTvX"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "G6WCdTvX",
			"type": "text",
			"x": 1604.7600000000002,
			"y": 152.75,
			"width": 476.0,
			"height": 75.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"hdqje1xH"
			],
			"frameId": null,
			"index": "b17",
			"roundness": null,
			"seed": 1469112854,
			"version": 1,
			"versionNonce": 1977861085,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "≤ 1500 → Length: độ dài packet bên trong (byte)\n≥ 1536 → Type: loại packet bên trong\n      IPv4 = 0x0800 · IPv6 = 0x86DD",
			"rawText": "≤ 1500 → Length: độ dài packet bên trong (byte)\n≥ 1536 → Type: loại packet bên trong\n      IPv4 = 0x0800 · IPv6 = 0x86DD",
			"originalText": "≤ 1500 → Length: độ dài packet bên trong (byte)\n≥ 1536 → Type: loại packet bên trong\n      IPv4 = 0x0800 · IPv6 = 0x86DD",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "3jG38mQn",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "yJbQVXS7",
			"type": "rectangle",
			"x": 1152.3600000000001,
			"y": 237.75,
			"width": 266.2,
			"height": 70.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#e7f5ff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"hdqje1xH"
			],
			"frameId": null,
			"index": "b18",
			"roundness": {
				"type": 3
			},
			"seed": 2112145513,
			"version": 1,
			"versionNonce": 1911688958,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "cDEtxhUP"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "cDEtxhUP",
			"type": "text",
			"x": 1168.66,
			"y": 247.75,
			"width": 233.6,
			"height": 50.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"hdqje1xH"
			],
			"frameId": null,
			"index": "b19",
			"roundness": null,
			"seed": 1359299017,
			"version": 1,
			"versionNonce": 160005527,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "FCS\n(Frame Check Sequence)",
			"rawText": "FCS\n(Frame Check Sequence)",
			"originalText": "FCS\n(Frame Check Sequence)",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "yJbQVXS7",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "SjU1015B",
			"type": "rectangle",
			"x": 1418.5600000000002,
			"y": 237.75,
			"width": 172.20000000000002,
			"height": 70.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffffff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"hdqje1xH"
			],
			"frameId": null,
			"index": "b1A",
			"roundness": {
				"type": 3
			},
			"seed": 1109350122,
			"version": 1,
			"versionNonce": 1257963934,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "rE8HYC2L"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "rE8HYC2L",
			"type": "text",
			"x": 1433.5600000000002,
			"y": 260.25,
			"width": 142.20000000000002,
			"height": 25.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"hdqje1xH"
			],
			"frameId": null,
			"index": "b1B",
			"roundness": null,
			"seed": 341632009,
			"version": 1,
			"versionNonce": 13816031,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "4 byte (32 bit)",
			"rawText": "4 byte (32 bit)",
			"originalText": "4 byte (32 bit)",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "SjU1015B",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "vAmgNeUJ",
			"type": "rectangle",
			"x": 1590.7600000000002,
			"y": 237.75,
			"width": 506.0,
			"height": 70.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffffff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"hdqje1xH"
			],
			"frameId": null,
			"index": "b1C",
			"roundness": {
				"type": 3
			},
			"seed": 256367590,
			"version": 1,
			"versionNonce": 1716414321,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "YROMNQ6s"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "YROMNQ6s",
			"type": "text",
			"x": 1604.7600000000002,
			"y": 247.75,
			"width": 407.6,
			"height": 50.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"hdqje1xH"
			],
			"frameId": null,
			"index": "b1D",
			"roundness": null,
			"seed": 2124714096,
			"version": 1,
			"versionNonce": 1609326633,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Phát hiện data bị lỗi bằng thuật toán CRC\n(Cyclic Redundancy Check)",
			"rawText": "Phát hiện data bị lỗi bằng thuật toán CRC\n(Cyclic Redundancy Check)",
			"originalText": "Phát hiện data bị lỗi bằng thuật toán CRC\n(Cyclic Redundancy Check)",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "vAmgNeUJ",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "cixxtazW",
			"type": "rectangle",
			"x": 1136.3600000000001,
			"y": 353.75,
			"width": 818.2,
			"height": 103.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#fff3bf",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b1E",
			"roundness": {
				"type": 3
			},
			"seed": 846488325,
			"version": 1,
			"versionNonce": 584520996,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "jNbGIWsc"
				},
				{
					"id": "VFYN04KK",
					"type": "arrow"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "jNbGIWsc",
			"type": "text",
			"x": 1156.3600000000001,
			"y": 367.75,
			"width": 778.2,
			"height": 75.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b1F",
			"roundness": null,
			"seed": 430902061,
			"version": 1,
			"versionNonce": 782629931,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "⭐ Thứ tự: Destination đứng TRƯỚC Source\n⭐ MAC address = 6 byte (viết bằng 12 ký tự hex)\n    3 byte đầu = OUI: mã của hãng sản xuất · 3 byte sau: riêng của từng thiết bị",
			"rawText": "⭐ Thứ tự: Destination đứng TRƯỚC Source\n⭐ MAC address = 6 byte (viết bằng 12 ký tự hex)\n    3 byte đầu = OUI: mã của hãng sản xuất · 3 byte sau: riêng của từng thiết bị",
			"originalText": "⭐ Thứ tự: Destination đứng TRƯỚC Source\n⭐ MAC address = 6 byte (viết bằng 12 ký tự hex)\n    3 byte đầu = OUI: mã của hãng sản xuất · 3 byte sau: riêng của từng thiết bị",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "cixxtazW",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "1drEsEBp",
			"type": "arrow",
			"x": 576.0,
			"y": 0.0,
			"width": 150.0,
			"height": 0.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b1G",
			"roundness": {
				"type": 2
			},
			"seed": 327099932,
			"version": 1,
			"versionNonce": 1022559685,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					150.0,
					0.0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "gisB595b",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "4mJLeUEE",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "5ysxRI6f",
			"type": "arrow",
			"x": 1036.3600000000001,
			"y": 0.0,
			"width": 100.0,
			"height": 305.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b1H",
			"roundness": {
				"type": 2
			},
			"seed": 2041831691,
			"version": 1,
			"versionNonce": 2087703084,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					100.0,
					-305.0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "4mJLeUEE",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "xblXRvSv",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "yqL650oE",
			"type": "arrow",
			"x": 1036.3600000000001,
			"y": 0.0,
			"width": 100.0,
			"height": 100.25,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b1I",
			"roundness": {
				"type": 2
			},
			"seed": 2092116851,
			"version": 1,
			"versionNonce": 1033202866,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					100.0,
					100.25
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "4mJLeUEE",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "DXlmoGUJ",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "VFYN04KK",
			"type": "arrow",
			"x": 1036.3600000000001,
			"y": 0.0,
			"width": 100.0,
			"height": 405.25,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b1J",
			"roundness": {
				"type": 2
			},
			"seed": 826323861,
			"version": 1,
			"versionNonce": 1751225363,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					100.0,
					405.25
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "4mJLeUEE",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "cixxtazW",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "wVQlDb0L",
			"type": "rectangle",
			"x": 2108.36,
			"y": -369.0,
			"width": 783.8,
			"height": 128.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#f8f9fa",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b1K",
			"roundness": {
				"type": 3
			},
			"seed": 892604163,
			"version": 1,
			"versionNonce": 2143753802,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "yWSystNz"
				},
				{
					"id": "47DWzKfA",
					"type": "arrow"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "yWSystNz",
			"type": "text",
			"x": 2128.36,
			"y": -355.0,
			"width": 743.8,
			"height": 100.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b1L",
			"roundness": null,
			"seed": 263756927,
			"version": 1,
			"versionNonce": 3912655,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "💡 Preamble + SFD do phần cứng xử lý (chip PHY trên card mạng)\n  → card mạng bóc Preamble + SFD (thường cả FCS) rồi mới đưa frame lên OS\n  → Wireshark / tcpdump không thấy Preamble + SFD,\n      frame luôn bắt đầu từ Destination MAC",
			"rawText": "💡 Preamble + SFD do phần cứng xử lý (chip PHY trên card mạng)\n  → card mạng bóc Preamble + SFD (thường cả FCS) rồi mới đưa frame lên OS\n  → Wireshark / tcpdump không thấy Preamble + SFD,\n      frame luôn bắt đầu từ Destination MAC",
			"originalText": "💡 Preamble + SFD do phần cứng xử lý (chip PHY trên card mạng)\n  → card mạng bóc Preamble + SFD (thường cả FCS) rồi mới đưa frame lên OS\n  → Wireshark / tcpdump không thấy Preamble + SFD,\n      frame luôn bắt đầu từ Destination MAC",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "wVQlDb0L",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "47DWzKfA",
			"type": "arrow",
			"x": 2008.3600000000001,
			"y": -305.0,
			"width": 100.0,
			"height": 0.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b1M",
			"roundness": {
				"type": 2
			},
			"seed": 1847704917,
			"version": 1,
			"versionNonce": 1587779839,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					100.0,
					0.0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "xblXRvSv",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "wVQlDb0L",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "rAGQHS5Q",
			"type": "rectangle",
			"x": 2192.76,
			"y": -191.0,
			"width": 697,
			"height": 376.5,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"UTaOgOAN"
			],
			"frameId": null,
			"index": "b1N",
			"roundness": {
				"type": 3
			},
			"seed": 1160247021,
			"version": 1,
			"versionNonce": 1644014470,
			"isDeleted": false,
			"boundElements": [
				{
					"id": "WLTqQJIg",
					"type": "arrow"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "1E4MxXK9",
			"type": "text",
			"x": 2218.76,
			"y": -165.0,
			"width": 368.72,
			"height": 27.5,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"UTaOgOAN"
			],
			"frameId": null,
			"index": "b1O",
			"roundness": null,
			"seed": 375412948,
			"version": 1,
			"versionNonce": 2127304789,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "⭐ Kích thước tối thiểu của frame",
			"rawText": "⭐ Kích thước tối thiểu của frame",
			"originalText": "⭐ Kích thước tối thiểu của frame",
			"fontSize": 22,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "qrTyhDzE",
			"type": "rectangle",
			"x": 2218.76,
			"y": -67.0,
			"width": 140,
			"height": 70,
			"angle": 0,
			"strokeColor": "#e03131",
			"backgroundColor": "#ffc9c9",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"UTaOgOAN"
			],
			"frameId": null,
			"index": "b1P",
			"roundness": {
				"type": 3
			},
			"seed": 1217074233,
			"version": 1,
			"versionNonce": 1230623431,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "91wKgtv7"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "91wKgtv7",
			"type": "text",
			"x": 2237.82,
			"y": -43.25,
			"width": 101.88,
			"height": 22.5,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"UTaOgOAN"
			],
			"frameId": null,
			"index": "b1Q",
			"roundness": null,
			"seed": 38850759,
			"version": 1,
			"versionNonce": 986176202,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Destination",
			"rawText": "Destination",
			"originalText": "Destination",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "qrTyhDzE",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "TAJYBKY8",
			"type": "text",
			"x": 2260.4100000000003,
			"y": 13.0,
			"width": 56.7,
			"height": 22.5,
			"angle": 0,
			"strokeColor": "#1971c2",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"UTaOgOAN"
			],
			"frameId": null,
			"index": "b1R",
			"roundness": null,
			"seed": 1436790853,
			"version": 1,
			"versionNonce": 824686998,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "6 byte",
			"rawText": "6 byte",
			"originalText": "6 byte",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "nwDWDXW5",
			"type": "rectangle",
			"x": 2358.76,
			"y": -67.0,
			"width": 120,
			"height": 70,
			"angle": 0,
			"strokeColor": "#e03131",
			"backgroundColor": "#ffc9c9",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"UTaOgOAN"
			],
			"frameId": null,
			"index": "b1S",
			"roundness": {
				"type": 3
			},
			"seed": 1401367391,
			"version": 1,
			"versionNonce": 1189086127,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "3ftK82Bv"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "3ftK82Bv",
			"type": "text",
			"x": 2388.4300000000003,
			"y": -43.25,
			"width": 60.660000000000004,
			"height": 22.5,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"UTaOgOAN"
			],
			"frameId": null,
			"index": "b1T",
			"roundness": null,
			"seed": 860009668,
			"version": 1,
			"versionNonce": 915353500,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Source",
			"rawText": "Source",
			"originalText": "Source",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "nwDWDXW5",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "npWQznlf",
			"type": "text",
			"x": 2390.4100000000003,
			"y": 13.0,
			"width": 56.7,
			"height": 22.5,
			"angle": 0,
			"strokeColor": "#1971c2",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"UTaOgOAN"
			],
			"frameId": null,
			"index": "b1U",
			"roundness": null,
			"seed": 2108710491,
			"version": 1,
			"versionNonce": 924320639,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "6 byte",
			"rawText": "6 byte",
			"originalText": "6 byte",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "JSrMkALe",
			"type": "rectangle",
			"x": 2478.76,
			"y": -67.0,
			"width": 105,
			"height": 70,
			"angle": 0,
			"strokeColor": "#e8590c",
			"backgroundColor": "#ffd8a8",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"UTaOgOAN"
			],
			"frameId": null,
			"index": "b1V",
			"roundness": {
				"type": 3
			},
			"seed": 905161085,
			"version": 1,
			"versionNonce": 1934757977,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "8fvD64GA"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "8fvD64GA",
			"type": "text",
			"x": 2500.9300000000003,
			"y": -54.5,
			"width": 60.660000000000004,
			"height": 45.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"UTaOgOAN"
			],
			"frameId": null,
			"index": "b1W",
			"roundness": null,
			"seed": 553942143,
			"version": 1,
			"versionNonce": 482099966,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Type /\nLength",
			"rawText": "Type /\nLength",
			"originalText": "Type /\nLength",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "JSrMkALe",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "Elwek0S3",
			"type": "text",
			"x": 2502.9100000000003,
			"y": 13.0,
			"width": 56.7,
			"height": 22.5,
			"angle": 0,
			"strokeColor": "#1971c2",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"UTaOgOAN"
			],
			"frameId": null,
			"index": "b1X",
			"roundness": null,
			"seed": 250222944,
			"version": 1,
			"versionNonce": 102377427,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "2 byte",
			"rawText": "2 byte",
			"originalText": "2 byte",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "m3hWp4T4",
			"type": "rectangle",
			"x": 2583.76,
			"y": -67.0,
			"width": 200,
			"height": 70,
			"angle": 0,
			"strokeColor": "#2f9e44",
			"backgroundColor": "#d3f9d8",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"UTaOgOAN"
			],
			"frameId": null,
			"index": "b1Y",
			"roundness": {
				"type": 3
			},
			"seed": 405507996,
			"version": 1,
			"versionNonce": 1046069700,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "8xt1B9zH"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "8xt1B9zH",
			"type": "text",
			"x": 2645.42,
			"y": -54.5,
			"width": 76.68,
			"height": 45.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"UTaOgOAN"
			],
			"frameId": null,
			"index": "b1Z",
			"roundness": null,
			"seed": 1316105316,
			"version": 1,
			"versionNonce": 1286881099,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Packet\n(payload)",
			"rawText": "Packet\n(payload)",
			"originalText": "Packet\n(payload)",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "m3hWp4T4",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "b8PYL7aY",
			"type": "text",
			"x": 2641.46,
			"y": 13.0,
			"width": 84.6,
			"height": 22.5,
			"angle": 0,
			"strokeColor": "#1971c2",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"UTaOgOAN"
			],
			"frameId": null,
			"index": "b1a",
			"roundness": null,
			"seed": 1775034547,
			"version": 1,
			"versionNonce": 1313132354,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "≥ 46 byte",
			"rawText": "≥ 46 byte",
			"originalText": "≥ 46 byte",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "thFBBz3A",
			"type": "rectangle",
			"x": 2783.76,
			"y": -67.0,
			"width": 80,
			"height": 70,
			"angle": 0,
			"strokeColor": "#e03131",
			"backgroundColor": "#ffc9c9",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"UTaOgOAN"
			],
			"frameId": null,
			"index": "b1b",
			"roundness": {
				"type": 3
			},
			"seed": 164436670,
			"version": 1,
			"versionNonce": 1581939609,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "2MEksEiu"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "2MEksEiu",
			"type": "text",
			"x": 2807.0200000000004,
			"y": -43.25,
			"width": 33.480000000000004,
			"height": 22.5,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"UTaOgOAN"
			],
			"frameId": null,
			"index": "b1c",
			"roundness": null,
			"seed": 256710509,
			"version": 1,
			"versionNonce": 1506962063,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "FCS",
			"rawText": "FCS",
			"originalText": "FCS",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "thFBBz3A",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "x6CaSYQk",
			"type": "text",
			"x": 2795.4100000000003,
			"y": 13.0,
			"width": 56.7,
			"height": 22.5,
			"angle": 0,
			"strokeColor": "#1971c2",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"UTaOgOAN"
			],
			"frameId": null,
			"index": "b1d",
			"roundness": null,
			"seed": 741334472,
			"version": 1,
			"versionNonce": 1466886554,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "4 byte",
			"rawText": "4 byte",
			"originalText": "4 byte",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "KtaKNNVQ",
			"type": "line",
			"x": 2222.76,
			"y": -71.0,
			"width": 637,
			"height": 10.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"UTaOgOAN"
			],
			"frameId": null,
			"index": "b1e",
			"roundness": {
				"type": 2
			},
			"seed": 1704460910,
			"version": 1,
			"versionNonce": 977823640,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0.0
				],
				[
					0,
					-10.0
				],
				[
					637,
					-10.0
				],
				[
					637,
					0.0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"polygon": false
		},
		{
			"id": "AuKzOfYM",
			"type": "line",
			"x": 2541.26,
			"y": -81.0,
			"width": 0.0,
			"height": 8.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"UTaOgOAN"
			],
			"frameId": null,
			"index": "b1f",
			"roundness": {
				"type": 2
			},
			"seed": 2061428591,
			"version": 1,
			"versionNonce": 2054501367,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0.0,
					0.0
				],
				[
					0.0,
					-8.0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"polygon": false
		},
		{
			"id": "QyfbuR2E",
			"type": "text",
			"x": 2427.23,
			"y": -113.5,
			"width": 228.06,
			"height": 22.5,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"UTaOgOAN"
			],
			"frameId": null,
			"index": "b1g",
			"roundness": null,
			"seed": 374928682,
			"version": 1,
			"versionNonce": 222379053,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Frame tối thiểu = 64 byte",
			"rawText": "Frame tối thiểu = 64 byte",
			"originalText": "Frame tối thiểu = 64 byte",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "bdkH3G6y",
			"type": "text",
			"x": 2218.76,
			"y": 59.5,
			"width": 556.6,
			"height": 100.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"UTaOgOAN"
			],
			"frameId": null,
			"index": "b1h",
			"roundness": null,
			"seed": 1138875229,
			"version": 1,
			"versionNonce": 1646691819,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Thường KHÔNG tính Preamble + SFD vào header\n  → Header + Trailer = 6 + 6 + 2 + 4 = 18 byte\nPayload tối thiểu = 64 − 18 = 46 byte\nPayload < 46 byte → thêm padding (các byte 0) cho đủ 46",
			"rawText": "Thường KHÔNG tính Preamble + SFD vào header\n  → Header + Trailer = 6 + 6 + 2 + 4 = 18 byte\nPayload tối thiểu = 64 − 18 = 46 byte\nPayload < 46 byte → thêm padding (các byte 0) cho đủ 46",
			"originalText": "Thường KHÔNG tính Preamble + SFD vào header\n  → Header + Trailer = 6 + 6 + 2 + 4 = 18 byte\nPayload tối thiểu = 64 − 18 = 46 byte\nPayload < 46 byte → thêm padding (các byte 0) cho đủ 46",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "WLTqQJIg",
			"type": "arrow",
			"x": 2008.3600000000001,
			"y": -305.0,
			"width": 184.4000000000001,
			"height": 302.25,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b1i",
			"roundness": {
				"type": 2
			},
			"seed": 911873956,
			"version": 1,
			"versionNonce": 738453325,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					184.4000000000001,
					302.25
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "xblXRvSv",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "rAGQHS5Q",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "Lh8PWv0g",
			"type": "rectangle",
			"x": 1136.3600000000001,
			"y": 616.75,
			"width": 788.6400000000001,
			"height": 238.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b1j",
			"roundness": {
				"type": 3
			},
			"seed": 749645909,
			"version": 1,
			"versionNonce": 1172445610,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "HfE5I95Z"
				},
				{
					"type": "arrow",
					"id": "V5oZuydw"
				}
			],
			"updated": 1796600000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "HfE5I95Z",
			"type": "text",
			"x": 1154.3600000000001,
			"y": 630.75,
			"width": 752.6400000000001,
			"height": 210.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b1k",
			"roundness": null,
			"seed": 2116173599,
			"version": 1,
			"versionNonce": 73370108,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796600000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Bảng của SWITCH: MAC → port\nHọc: đọc SOURCE MAC của MỌI frame đi vào port\n   → ghi \"MAC này nằm sau port này\" (dynamic MAC)\n   → MAC đã có thì làm mới bộ đếm\n⭐ Aging: 5 phút không thấy frame từ MAC đó → xoá\n1 port có thể có nhiều MAC (port nối sang switch khác)",
			"rawText": "Bảng của SWITCH: MAC → port\nHọc: đọc SOURCE MAC của MỌI frame đi vào port\n   → ghi \"MAC này nằm sau port này\" (dynamic MAC)\n   → MAC đã có thì làm mới bộ đếm\n⭐ Aging: 5 phút không thấy frame từ MAC đó → xoá\n1 port có thể có nhiều MAC (port nối sang switch khác)",
			"originalText": "Bảng của SWITCH: MAC → port\nHọc: đọc SOURCE MAC của MỌI frame đi vào port\n   → ghi \"MAC này nằm sau port này\" (dynamic MAC)\n   → MAC đã có thì làm mới bộ đếm\n⭐ Aging: 5 phút không thấy frame từ MAC đó → xoá\n1 port có thể có nhiều MAC (port nối sang switch khác)",
			"fontSize": 28,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "Lh8PWv0g",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "OOdrgQhU",
			"type": "rectangle",
			"x": 1136.3600000000001,
			"y": 1182.75,
			"width": 312.64000000000004,
			"height": 59.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#a5d8ff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"eO9Y6KDN"
			],
			"frameId": null,
			"index": "b1l",
			"roundness": null,
			"seed": 245410006,
			"version": 2,
			"versionNonce": 600492410,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "kA6BhMng"
				},
				{
					"type": "arrow",
					"id": "3fCPQ3j6"
				}
			],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "kA6BhMng",
			"type": "text",
			"x": 1179.9800000000002,
			"y": 1194.75,
			"width": 225.4,
			"height": 35.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"eO9Y6KDN"
			],
			"frameId": null,
			"index": "b1m",
			"roundness": null,
			"seed": 1337696641,
			"version": 2,
			"versionNonce": 845656990,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Destination MAC",
			"rawText": "Destination MAC",
			"originalText": "Destination MAC",
			"fontSize": 28,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "OOdrgQhU",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "mt7mv6DE",
			"type": "rectangle",
			"x": 1449.0000000000002,
			"y": 1182.75,
			"width": 359.2,
			"height": 59.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#a5d8ff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"eO9Y6KDN"
			],
			"frameId": null,
			"index": "b1n",
			"roundness": null,
			"seed": 1017102194,
			"version": 2,
			"versionNonce": 760604514,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "gqySdtHr"
				}
			],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "gqySdtHr",
			"type": "text",
			"x": 1532.5600000000002,
			"y": 1194.75,
			"width": 192.08,
			"height": 35.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"eO9Y6KDN"
			],
			"frameId": null,
			"index": "b1o",
			"roundness": null,
			"seed": 1920315050,
			"version": 2,
			"versionNonce": 1001790746,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Switch làm gì",
			"rawText": "Switch làm gì",
			"originalText": "Switch làm gì",
			"fontSize": 28,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "mt7mv6DE",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "3YgrmrAY",
			"type": "rectangle",
			"x": 1136.3600000000001,
			"y": 1241.75,
			"width": 312.64000000000004,
			"height": 94.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffec99",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"eO9Y6KDN"
			],
			"frameId": null,
			"index": "b1p",
			"roundness": null,
			"seed": 1223763761,
			"version": 2,
			"versionNonce": 1100259753,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "8uX8iDUm"
				}
			],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "8uX8iDUm",
			"type": "text",
			"x": 1150.3600000000001,
			"y": 1253.75,
			"width": 205.8,
			"height": 70.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"eO9Y6KDN"
			],
			"frameId": null,
			"index": "b1q",
			"roundness": null,
			"seed": 1237995399,
			"version": 2,
			"versionNonce": 587448033,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Known unicast\n(có trong bảng)",
			"rawText": "Known unicast\n(có trong bảng)",
			"originalText": "Known unicast\n(có trong bảng)",
			"fontSize": 28,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "3YgrmrAY",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "6OybRBvL",
			"type": "rectangle",
			"x": 1449.0000000000002,
			"y": 1241.75,
			"width": 359.2,
			"height": 94.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffffff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"eO9Y6KDN"
			],
			"frameId": null,
			"index": "b1r",
			"roundness": null,
			"seed": 626469432,
			"version": 2,
			"versionNonce": 1383611504,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "I1zKB1vZ"
				}
			],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "I1zKB1vZ",
			"type": "text",
			"x": 1463.0000000000002,
			"y": 1276.25,
			"width": 323.2,
			"height": 25.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"eO9Y6KDN"
			],
			"frameId": null,
			"index": "b1s",
			"roundness": null,
			"seed": 33130866,
			"version": 2,
			"versionNonce": 530836981,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Forward: chỉ gửi ra đúng port đó",
			"rawText": "Forward: chỉ gửi ra đúng port đó",
			"originalText": "Forward: chỉ gửi ra đúng port đó",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "6OybRBvL",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "ZnfKVA5a",
			"type": "rectangle",
			"x": 1136.3600000000001,
			"y": 1335.75,
			"width": 312.64000000000004,
			"height": 94.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffec99",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"eO9Y6KDN"
			],
			"frameId": null,
			"index": "b1t",
			"roundness": null,
			"seed": 1002275212,
			"version": 2,
			"versionNonce": 1184171577,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "1EiWms3l"
				}
			],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "1EiWms3l",
			"type": "text",
			"x": 1150.3600000000001,
			"y": 1347.75,
			"width": 276.64000000000004,
			"height": 70.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"eO9Y6KDN"
			],
			"frameId": null,
			"index": "b1u",
			"roundness": null,
			"seed": 93281892,
			"version": 2,
			"versionNonce": 1160682243,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "⭐ Unknown unicast\n(chưa có trong bảng)",
			"rawText": "⭐ Unknown unicast\n(chưa có trong bảng)",
			"originalText": "⭐ Unknown unicast\n(chưa có trong bảng)",
			"fontSize": 28,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "ZnfKVA5a",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "F3VAJ68F",
			"type": "rectangle",
			"x": 1449.0000000000002,
			"y": 1335.75,
			"width": 359.2,
			"height": 94.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffffff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"eO9Y6KDN"
			],
			"frameId": null,
			"index": "b1v",
			"roundness": null,
			"seed": 137458834,
			"version": 2,
			"versionNonce": 898898974,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "0qoCMEqh"
				}
			],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "0qoCMEqh",
			"type": "text",
			"x": 1463.0000000000002,
			"y": 1357.75,
			"width": 212.8,
			"height": 50.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"eO9Y6KDN"
			],
			"frameId": null,
			"index": "b1w",
			"roundness": null,
			"seed": 2126147354,
			"version": 2,
			"versionNonce": 1601384897,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Flood: gửi ra mọi port\ntrừ port nhận vào",
			"rawText": "Flood: gửi ra mọi port\ntrừ port nhận vào",
			"originalText": "Flood: gửi ra mọi port\ntrừ port nhận vào",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "F3VAJ68F",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "EdvbQlS1",
			"type": "rectangle",
			"x": 1136.3600000000001,
			"y": 1429.75,
			"width": 312.64000000000004,
			"height": 94.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffec99",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"eO9Y6KDN"
			],
			"frameId": null,
			"index": "b1x",
			"roundness": null,
			"seed": 162394828,
			"version": 2,
			"versionNonce": 887880395,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "H5RF0cc1"
				}
			],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "H5RF0cc1",
			"type": "text",
			"x": 1150.3600000000001,
			"y": 1441.75,
			"width": 226.24,
			"height": 70.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"eO9Y6KDN"
			],
			"frameId": null,
			"index": "b1y",
			"roundness": null,
			"seed": 987158944,
			"version": 2,
			"versionNonce": 748360264,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Broadcast\nFFFF.FFFF.FFFF",
			"rawText": "Broadcast\nFFFF.FFFF.FFFF",
			"originalText": "Broadcast\nFFFF.FFFF.FFFF",
			"fontSize": 28,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "EdvbQlS1",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "q5SxF5ws",
			"type": "rectangle",
			"x": 1449.0000000000002,
			"y": 1429.75,
			"width": 359.2,
			"height": 94.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffffff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"eO9Y6KDN"
			],
			"frameId": null,
			"index": "b1z",
			"roundness": null,
			"seed": 433605117,
			"version": 2,
			"versionNonce": 1801185699,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "LE8wTEKi"
				}
			],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "LE8wTEKi",
			"type": "text",
			"x": 1463.0000000000002,
			"y": 1464.25,
			"width": 51.8,
			"height": 25.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"eO9Y6KDN"
			],
			"frameId": null,
			"index": "b20",
			"roundness": null,
			"seed": 2069236264,
			"version": 2,
			"versionNonce": 1888236777,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Flood",
			"rawText": "Flood",
			"originalText": "Flood",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "q5SxF5ws",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "Ao9ZjFvw",
			"type": "rectangle",
			"x": 1136.3600000000001,
			"y": 1568.75,
			"width": 825.0,
			"height": 149.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#e9ecef",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b21",
			"roundness": {
				"type": 3
			},
			"seed": 2129391861,
			"version": 3,
			"versionNonce": 1167822763,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "03UkiVBP"
				},
				{
					"type": "arrow",
					"id": "IGVflvjP"
				}
			],
			"updated": 1796800000000,
			"created": 1796600000000,
			"link": "[[MAC-ARP-Ping]]",
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "03UkiVBP",
			"type": "text",
			"x": 1152.3600000000001,
			"y": 1580.75,
			"width": 793.0,
			"height": 125.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b22",
			"roundness": null,
			"seed": 1688174325,
			"version": 2,
			"versionNonce": 2083103233,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "show mac address-table\n   → các cột: Vlan · Mac Address · Type (DYNAMIC) · Ports\nclear mac address-table dynamic   → xoá hết MAC tự học\n   ... address <MAC>  → xoá 1 MAC  ·  ... interface <port>  → xoá MAC của 1 port\nCisco ghi MAC dạng 0c2f.b011.9d00 (3 nhóm × 4 hex)",
			"rawText": "show mac address-table\n   → các cột: Vlan · Mac Address · Type (DYNAMIC) · Ports\nclear mac address-table dynamic   → xoá hết MAC tự học\n   ... address <MAC>  → xoá 1 MAC  ·  ... interface <port>  → xoá MAC của 1 port\nCisco ghi MAC dạng 0c2f.b011.9d00 (3 nhóm × 4 hex)",
			"originalText": "show mac address-table\n   → các cột: Vlan · Mac Address · Type (DYNAMIC) · Ports\nclear mac address-table dynamic   → xoá hết MAC tự học\n   ... address <MAC>  → xoá 1 MAC  ·  ... interface <port>  → xoá MAC của 1 port\nCisco ghi MAC dạng 0c2f.b011.9d00 (3 nhóm × 4 hex)",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "Ao9ZjFvw",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "mPSYq7q7",
			"type": "rectangle",
			"x": 726.0,
			"y": 1135.75,
			"width": 339.96000000000004,
			"height": 63.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffec99",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b23",
			"roundness": {
				"type": 3
			},
			"seed": 133479654,
			"version": 2,
			"versionNonce": 124039708,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "wN5wiSCh"
				},
				{
					"type": "arrow",
					"id": "PtmN0uFw"
				},
				{
					"type": "arrow",
					"id": "V5oZuydw"
				},
				{
					"type": "arrow",
					"id": "3fCPQ3j6"
				},
				{
					"type": "arrow",
					"id": "IGVflvjP"
				},
				{
					"type": "arrow",
					"id": "4LyF9PbA"
				}
			],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "wN5wiSCh",
			"type": "text",
			"x": 748.0,
			"y": 1149.75,
			"width": 295.96000000000004,
			"height": 35.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b24",
			"roundness": null,
			"seed": 1849938102,
			"version": 2,
			"versionNonce": 2139838052,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "② MAC address table",
			"rawText": "② MAC address table",
			"originalText": "② MAC address table",
			"fontSize": 28,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "mPSYq7q7",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "PtmN0uFw",
			"type": "arrow",
			"x": 288.0576,
			"y": 46.0,
			"width": 437.9424,
			"height": 1121.2563,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b25",
			"roundness": null,
			"seed": 2124398265,
			"version": 2,
			"versionNonce": 331812725,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					1121.2563
				],
				[
					437.9424,
					1121.2563
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "gisB595b",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					1
				]
			},
			"endBinding": {
				"elementId": "mPSYq7q7",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false
		},
		{
			"id": "V5oZuydw",
			"type": "arrow",
			"x": 1065.96,
			"y": 1167.2563,
			"width": 70.40000000000009,
			"height": 431.4825000000001,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b26",
			"roundness": {
				"type": 2
			},
			"seed": 1143263688,
			"version": 2,
			"versionNonce": 43970375,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					70.40000000000009,
					-431.4825000000001
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "mPSYq7q7",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "Lh8PWv0g",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false
		},
		{
			"id": "3fCPQ3j6",
			"type": "arrow",
			"x": 1065.96,
			"y": 1167.2563,
			"width": 70.40000000000009,
			"height": 44.9996000000001,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b27",
			"roundness": {
				"type": 2
			},
			"seed": 67148420,
			"version": 2,
			"versionNonce": 1584784099,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					70.40000000000009,
					44.9996000000001
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "mPSYq7q7",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "OOdrgQhU",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false
		},
		{
			"id": "IGVflvjP",
			"type": "arrow",
			"x": 1065.96,
			"y": 1167.2563,
			"width": 70.40000000000009,
			"height": 476.0085999999999,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b28",
			"roundness": {
				"type": 2
			},
			"seed": 1572682381,
			"version": 2,
			"versionNonce": 1991342393,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					70.40000000000009,
					476.0085999999999
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "mPSYq7q7",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "Ao9ZjFvw",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false
		},
		{
			"id": "4mfAaVmI",
			"type": "rectangle",
			"x": 1136.3600000000001,
			"y": 1877.75,
			"width": 979.32,
			"height": 203.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b29",
			"roundness": {
				"type": 3
			},
			"seed": 1483758411,
			"version": 2,
			"versionNonce": 221592339,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "z5GZQmPw"
				},
				{
					"type": "arrow",
					"id": "qfjBk2bL"
				}
			],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": "[[Layer-1-2-Physical-DataLink]]",
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "z5GZQmPw",
			"type": "text",
			"x": 1154.3600000000001,
			"y": 1891.75,
			"width": 943.32,
			"height": 175.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b2A",
			"roundness": null,
			"seed": 1411773501,
			"version": 2,
			"versionNonce": 1489414646,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Biết IP đích nhưng chưa biết MAC đích → hỏi bằng ARP\nARP Request: broadcast · ARP Reply: unicast\nIP đích khác mạng → ARP tìm MAC của default gateway\nEtherType của ARP = 0x0806\n↗ Quy trình chi tiết: sơ đồ ARP trong Layer-1-2-Physical-DataLink",
			"rawText": "Biết IP đích nhưng chưa biết MAC đích → hỏi bằng ARP\nARP Request: broadcast · ARP Reply: unicast\nIP đích khác mạng → ARP tìm MAC của default gateway\nEtherType của ARP = 0x0806\n↗ Quy trình chi tiết: sơ đồ ARP trong Layer-1-2-Physical-DataLink",
			"originalText": "Biết IP đích nhưng chưa biết MAC đích → hỏi bằng ARP\nARP Request: broadcast · ARP Reply: unicast\nIP đích khác mạng → ARP tìm MAC của default gateway\nEtherType của ARP = 0x0806\n↗ Quy trình chi tiết: sơ đồ ARP trong Layer-1-2-Physical-DataLink",
			"fontSize": 28,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "4mfAaVmI",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "4RpblBpU",
			"type": "rectangle",
			"x": 1136.3600000000001,
			"y": 2125.75,
			"width": 162.56,
			"height": 59.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffec99",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"zqpSjHIE"
			],
			"frameId": null,
			"index": "b2B",
			"roundness": null,
			"seed": 1581636838,
			"version": 2,
			"versionNonce": 347837842,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "arrow",
					"id": "6CIHvRCP"
				}
			],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "JiYlFdmC",
			"type": "rectangle",
			"x": 1298.92,
			"y": 2125.75,
			"width": 372.2,
			"height": 59.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#a5d8ff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"zqpSjHIE"
			],
			"frameId": null,
			"index": "b2C",
			"roundness": null,
			"seed": 765803625,
			"version": 2,
			"versionNonce": 324867902,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "g0I11zkq"
				}
			],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "g0I11zkq",
			"type": "text",
			"x": 1419.0800000000002,
			"y": 2137.75,
			"width": 131.88,
			"height": 35.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"zqpSjHIE"
			],
			"frameId": null,
			"index": "b2D",
			"roundness": null,
			"seed": 508140810,
			"version": 2,
			"versionNonce": 780929034,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "ARP table",
			"rawText": "ARP table",
			"originalText": "ARP table",
			"fontSize": 28,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "JiYlFdmC",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "OjDXegSC",
			"type": "rectangle",
			"x": 1671.1200000000001,
			"y": 2125.75,
			"width": 298.2,
			"height": 59.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#a5d8ff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"zqpSjHIE"
			],
			"frameId": null,
			"index": "b2E",
			"roundness": null,
			"seed": 556130862,
			"version": 2,
			"versionNonce": 850023480,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "lfa343Gw"
				}
			],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "lfa343Gw",
			"type": "text",
			"x": 1692.96,
			"y": 2137.75,
			"width": 254.52,
			"height": 35.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"zqpSjHIE"
			],
			"frameId": null,
			"index": "b2F",
			"roundness": null,
			"seed": 309014978,
			"version": 2,
			"versionNonce": 242023394,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "MAC address table",
			"rawText": "MAC address table",
			"originalText": "MAC address table",
			"fontSize": 28,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "OjDXegSC",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "6qMkWI9p",
			"type": "rectangle",
			"x": 1136.3600000000001,
			"y": 2184.75,
			"width": 162.56,
			"height": 59.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffec99",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"zqpSjHIE"
			],
			"frameId": null,
			"index": "b2G",
			"roundness": null,
			"seed": 971971,
			"version": 2,
			"versionNonce": 1432129144,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "dHZIQzvP"
				}
			],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "dHZIQzvP",
			"type": "text",
			"x": 1150.3600000000001,
			"y": 2196.75,
			"width": 80.36,
			"height": 35.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"zqpSjHIE"
			],
			"frameId": null,
			"index": "b2H",
			"roundness": null,
			"seed": 1366876002,
			"version": 2,
			"versionNonce": 542833000,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Nằm ở",
			"rawText": "Nằm ở",
			"originalText": "Nằm ở",
			"fontSize": 28,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "6qMkWI9p",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "4yK0YrIG",
			"type": "rectangle",
			"x": 1298.92,
			"y": 2184.75,
			"width": 372.2,
			"height": 59.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffffff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"zqpSjHIE"
			],
			"frameId": null,
			"index": "b2I",
			"roundness": null,
			"seed": 523397403,
			"version": 2,
			"versionNonce": 1670854795,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "zwDeNiaO"
				}
			],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "zwDeNiaO",
			"type": "text",
			"x": 1312.92,
			"y": 2201.75,
			"width": 336.2,
			"height": 25.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"zqpSjHIE"
			],
			"frameId": null,
			"index": "b2J",
			"roundness": null,
			"seed": 98663818,
			"version": 2,
			"versionNonce": 1652175350,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Thiết bị có IP: PC, server, router",
			"rawText": "Thiết bị có IP: PC, server, router",
			"originalText": "Thiết bị có IP: PC, server, router",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "4yK0YrIG",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "VYACQgKB",
			"type": "rectangle",
			"x": 1671.1200000000001,
			"y": 2184.75,
			"width": 298.2,
			"height": 59.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffffff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"zqpSjHIE"
			],
			"frameId": null,
			"index": "b2K",
			"roundness": null,
			"seed": 204903742,
			"version": 2,
			"versionNonce": 1901493970,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "M8eADiQY"
				}
			],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "M8eADiQY",
			"type": "text",
			"x": 1685.1200000000001,
			"y": 2201.75,
			"width": 68.2,
			"height": 25.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"zqpSjHIE"
			],
			"frameId": null,
			"index": "b2L",
			"roundness": null,
			"seed": 705387110,
			"version": 2,
			"versionNonce": 514794942,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Switch",
			"rawText": "Switch",
			"originalText": "Switch",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "VYACQgKB",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "dX3DQD7a",
			"type": "rectangle",
			"x": 1136.3600000000001,
			"y": 2243.75,
			"width": 162.56,
			"height": 59.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffec99",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"zqpSjHIE"
			],
			"frameId": null,
			"index": "b2M",
			"roundness": null,
			"seed": 1762481935,
			"version": 2,
			"versionNonce": 1254987275,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "wgTHMkb0"
				}
			],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "wgTHMkb0",
			"type": "text",
			"x": 1150.3600000000001,
			"y": 2255.75,
			"width": 53.760000000000005,
			"height": 35.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"zqpSjHIE"
			],
			"frameId": null,
			"index": "b2N",
			"roundness": null,
			"seed": 361519536,
			"version": 2,
			"versionNonce": 363667266,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Map",
			"rawText": "Map",
			"originalText": "Map",
			"fontSize": 28,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "dX3DQD7a",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "IOFdIBMW",
			"type": "rectangle",
			"x": 1298.92,
			"y": 2243.75,
			"width": 372.2,
			"height": 59.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffffff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"zqpSjHIE"
			],
			"frameId": null,
			"index": "b2O",
			"roundness": null,
			"seed": 508311347,
			"version": 2,
			"versionNonce": 325299374,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "x1NC0QGP"
				}
			],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "x1NC0QGP",
			"type": "text",
			"x": 1312.92,
			"y": 2260.75,
			"width": 99.2,
			"height": 25.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"zqpSjHIE"
			],
			"frameId": null,
			"index": "b2P",
			"roundness": null,
			"seed": 754958006,
			"version": 2,
			"versionNonce": 1921880114,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "IP → MAC",
			"rawText": "IP → MAC",
			"originalText": "IP → MAC",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "IOFdIBMW",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "IB5rpWHb",
			"type": "rectangle",
			"x": 1671.1200000000001,
			"y": 2243.75,
			"width": 298.2,
			"height": 59.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffffff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"zqpSjHIE"
			],
			"frameId": null,
			"index": "b2Q",
			"roundness": null,
			"seed": 1355079041,
			"version": 2,
			"versionNonce": 1164136313,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "m2gHEK7E"
				}
			],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "m2gHEK7E",
			"type": "text",
			"x": 1685.1200000000001,
			"y": 2260.75,
			"width": 118.4,
			"height": 25.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"zqpSjHIE"
			],
			"frameId": null,
			"index": "b2R",
			"roundness": null,
			"seed": 1025462388,
			"version": 2,
			"versionNonce": 364806,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "MAC → port",
			"rawText": "MAC → port",
			"originalText": "MAC → port",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "IB5rpWHb",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "qyVmrhQf",
			"type": "rectangle",
			"x": 1136.3600000000001,
			"y": 2302.75,
			"width": 162.56,
			"height": 59.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffec99",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"zqpSjHIE"
			],
			"frameId": null,
			"index": "b2S",
			"roundness": null,
			"seed": 284777208,
			"version": 2,
			"versionNonce": 230626513,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "4ZkE9r01"
				}
			],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "4ZkE9r01",
			"type": "text",
			"x": 1150.3600000000001,
			"y": 2314.75,
			"width": 88.2,
			"height": 35.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"zqpSjHIE"
			],
			"frameId": null,
			"index": "b2T",
			"roundness": null,
			"seed": 567572507,
			"version": 2,
			"versionNonce": 1715308952,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Học từ",
			"rawText": "Học từ",
			"originalText": "Học từ",
			"fontSize": 28,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "qyVmrhQf",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "ZWuTQkVV",
			"type": "rectangle",
			"x": 1298.92,
			"y": 2302.75,
			"width": 372.2,
			"height": 59.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffffff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"zqpSjHIE"
			],
			"frameId": null,
			"index": "b2U",
			"roundness": null,
			"seed": 627125972,
			"version": 2,
			"versionNonce": 1098808918,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "JeIZZnN1"
				}
			],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "JeIZZnN1",
			"type": "text",
			"x": 1312.92,
			"y": 2319.75,
			"width": 198.20000000000002,
			"height": 25.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"zqpSjHIE"
			],
			"frameId": null,
			"index": "b2V",
			"roundness": null,
			"seed": 1436646614,
			"version": 2,
			"versionNonce": 106588793,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "ARP Request / Reply",
			"rawText": "ARP Request / Reply",
			"originalText": "ARP Request / Reply",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "ZWuTQkVV",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "kvRUjYjD",
			"type": "rectangle",
			"x": 1671.1200000000001,
			"y": 2302.75,
			"width": 298.2,
			"height": 59.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffffff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"zqpSjHIE"
			],
			"frameId": null,
			"index": "b2W",
			"roundness": null,
			"seed": 1441072655,
			"version": 2,
			"versionNonce": 1149337428,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "QStpBPTD"
				}
			],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "QStpBPTD",
			"type": "text",
			"x": 1685.1200000000001,
			"y": 2319.75,
			"width": 262.2,
			"height": 25.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"zqpSjHIE"
			],
			"frameId": null,
			"index": "b2X",
			"roundness": null,
			"seed": 44927545,
			"version": 2,
			"versionNonce": 1455328547,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Source MAC của mọi frame",
			"rawText": "Source MAC của mọi frame",
			"originalText": "Source MAC của mọi frame",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "kvRUjYjD",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "xqcoC8c0",
			"type": "rectangle",
			"x": 1136.3600000000001,
			"y": 2361.75,
			"width": 162.56,
			"height": 59.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffec99",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"zqpSjHIE"
			],
			"frameId": null,
			"index": "b2Y",
			"roundness": null,
			"seed": 2069229966,
			"version": 2,
			"versionNonce": 1594136603,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "IxGTKkQx"
				}
			],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "IxGTKkQx",
			"type": "text",
			"x": 1150.3600000000001,
			"y": 2373.75,
			"width": 103.60000000000001,
			"height": 35.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"zqpSjHIE"
			],
			"frameId": null,
			"index": "b2Z",
			"roundness": null,
			"seed": 1199670703,
			"version": 2,
			"versionNonce": 1175433482,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Hết hạn",
			"rawText": "Hết hạn",
			"originalText": "Hết hạn",
			"fontSize": 28,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "xqcoC8c0",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "9q9JwhuP",
			"type": "rectangle",
			"x": 1298.92,
			"y": 2361.75,
			"width": 372.2,
			"height": 59.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffffff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"zqpSjHIE"
			],
			"frameId": null,
			"index": "b2a",
			"roundness": null,
			"seed": 749792949,
			"version": 2,
			"versionNonce": 559384763,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "sIxJFqer"
				}
			],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "sIxJFqer",
			"type": "text",
			"x": 1312.92,
			"y": 2378.75,
			"width": 270.0,
			"height": 25.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"zqpSjHIE"
			],
			"frameId": null,
			"index": "b2b",
			"roundness": null,
			"seed": 402526314,
			"version": 2,
			"versionNonce": 1980708021,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Tùy OS (router Cisco: 4 giờ)",
			"rawText": "Tùy OS (router Cisco: 4 giờ)",
			"originalText": "Tùy OS (router Cisco: 4 giờ)",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "9q9JwhuP",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "fXE3JgXZ",
			"type": "rectangle",
			"x": 1671.1200000000001,
			"y": 2361.75,
			"width": 298.2,
			"height": 59.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffffff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"zqpSjHIE"
			],
			"frameId": null,
			"index": "b2c",
			"roundness": null,
			"seed": 1281277628,
			"version": 2,
			"versionNonce": 1108625833,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "MeaJvYpm"
				}
			],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "MeaJvYpm",
			"type": "text",
			"x": 1685.1200000000001,
			"y": 2378.75,
			"width": 163.8,
			"height": 25.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"zqpSjHIE"
			],
			"frameId": null,
			"index": "b2d",
			"roundness": null,
			"seed": 1770421445,
			"version": 2,
			"versionNonce": 1969039796,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "⭐ 5 phút (Cisco)",
			"rawText": "⭐ 5 phút (Cisco)",
			"originalText": "⭐ 5 phút (Cisco)",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "fXE3JgXZ",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "3dyEr5rD",
			"type": "rectangle",
			"x": 1136.3600000000001,
			"y": 2420.75,
			"width": 162.56,
			"height": 59.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffec99",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"zqpSjHIE"
			],
			"frameId": null,
			"index": "b2e",
			"roundness": null,
			"seed": 196523287,
			"version": 2,
			"versionNonce": 1273168958,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "SR13jfdG"
				}
			],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "SR13jfdG",
			"type": "text",
			"x": 1150.3600000000001,
			"y": 2432.75,
			"width": 126.56,
			"height": 35.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"zqpSjHIE"
			],
			"frameId": null,
			"index": "b2f",
			"roundness": null,
			"seed": 119061470,
			"version": 2,
			"versionNonce": 995971989,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Lệnh xem",
			"rawText": "Lệnh xem",
			"originalText": "Lệnh xem",
			"fontSize": 28,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "3dyEr5rD",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "z8dqz4Mo",
			"type": "rectangle",
			"x": 1298.92,
			"y": 2420.75,
			"width": 372.2,
			"height": 59.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffffff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"zqpSjHIE"
			],
			"frameId": null,
			"index": "b2g",
			"roundness": null,
			"seed": 688009808,
			"version": 2,
			"versionNonce": 739237042,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "3bFlzjjE"
				}
			],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "3bFlzjjE",
			"type": "text",
			"x": 1312.92,
			"y": 2437.75,
			"width": 291.2,
			"height": 25.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"zqpSjHIE"
			],
			"frameId": null,
			"index": "b2h",
			"roundness": null,
			"seed": 1713040779,
			"version": 2,
			"versionNonce": 203235421,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "arp -a (PC) · show arp (Cisco)",
			"rawText": "arp -a (PC) · show arp (Cisco)",
			"originalText": "arp -a (PC) · show arp (Cisco)",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "z8dqz4Mo",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "DbbdOPfw",
			"type": "rectangle",
			"x": 1671.1200000000001,
			"y": 2420.75,
			"width": 298.2,
			"height": 59.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffffff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"zqpSjHIE"
			],
			"frameId": null,
			"index": "b2i",
			"roundness": null,
			"seed": 285115928,
			"version": 2,
			"versionNonce": 1784742615,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "7vvoDWqa"
				}
			],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "7vvoDWqa",
			"type": "text",
			"x": 1685.1200000000001,
			"y": 2437.75,
			"width": 239.4,
			"height": 25.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"zqpSjHIE"
			],
			"frameId": null,
			"index": "b2j",
			"roundness": null,
			"seed": 456579500,
			"version": 2,
			"versionNonce": 130553575,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "show mac address-table",
			"rawText": "show mac address-table",
			"originalText": "show mac address-table",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "DbbdOPfw",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "byl5BWUK",
			"type": "rectangle",
			"x": 726.0,
			"y": 2147.25,
			"width": 377.48,
			"height": 63.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffec99",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b2k",
			"roundness": {
				"type": 3
			},
			"seed": 600370528,
			"version": 2,
			"versionNonce": 610517588,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "IKhGSdlm"
				},
				{
					"type": "arrow",
					"id": "s0ORx9D3"
				},
				{
					"type": "arrow",
					"id": "qfjBk2bL"
				},
				{
					"type": "arrow",
					"id": "6CIHvRCP"
				}
			],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "IKhGSdlm",
			"type": "text",
			"x": 748.0,
			"y": 2161.25,
			"width": 333.48,
			"height": 35.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b2l",
			"roundness": null,
			"seed": 147528684,
			"version": 2,
			"versionNonce": 1591860065,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "③ ARP — tìm MAC từ IP",
			"rawText": "③ ARP — tìm MAC từ IP",
			"originalText": "③ ARP — tìm MAC từ IP",
			"fontSize": 28,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "byl5BWUK",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "s0ORx9D3",
			"type": "arrow",
			"x": 288.0576,
			"y": 46.0,
			"width": 437.9424,
			"height": 2132.7563,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b2m",
			"roundness": null,
			"seed": 1354812405,
			"version": 2,
			"versionNonce": 631261763,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					2132.7563
				],
				[
					437.9424,
					2132.7563
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "gisB595b",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					1
				]
			},
			"endBinding": {
				"elementId": "byl5BWUK",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false
		},
		{
			"id": "qfjBk2bL",
			"type": "arrow",
			"x": 1103.48,
			"y": 2178.7563,
			"width": 32.88000000000011,
			"height": 199.4860000000001,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b2n",
			"roundness": {
				"type": 2
			},
			"seed": 1346671806,
			"version": 2,
			"versionNonce": 1532641338,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					32.88000000000011,
					-199.4860000000001
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "byl5BWUK",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "4mfAaVmI",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false
		},
		{
			"id": "6CIHvRCP",
			"type": "arrow",
			"x": 1103.48,
			"y": 2178.7563,
			"width": 32.88000000000011,
			"height": 23.5003999999999,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b2o",
			"roundness": {
				"type": 2
			},
			"seed": 570077276,
			"version": 2,
			"versionNonce": 1963633638,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					32.88000000000011,
					-23.5003999999999
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "byl5BWUK",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "4RpblBpU",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false
		},
		{
			"id": "Y3FRK8Qj",
			"type": "rectangle",
			"x": 1136.3600000000001,
			"y": 2639.75,
			"width": 982.96,
			"height": 203.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b2p",
			"roundness": {
				"type": 3
			},
			"seed": 334767692,
			"version": 2,
			"versionNonce": 1997415843,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "0faGXL3z"
				},
				{
					"type": "arrow",
					"id": "uC0UHm0j"
				}
			],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "0faGXL3z",
			"type": "text",
			"x": 1154.3600000000001,
			"y": 2653.75,
			"width": 946.96,
			"height": 175.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b2q",
			"roundness": null,
			"seed": 1120770447,
			"version": 2,
			"versionNonce": 746722670,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Ping: kiểm tra 2 host có thông nhau không + đo RTT (round-trip time)\nGửi ICMP Echo Request → nhận ICMP Echo Reply (đều là unicast)\nCisco IOS gửi 5 gói (Windows: 4) ·  ! = có reply  ·  . = timeout\n⭐ Ping lần đầu hay ra .!!!! (80%): gói đầu bị bỏ\n   vì máy gửi còn đang chờ ARP tìm MAC",
			"rawText": "Ping: kiểm tra 2 host có thông nhau không + đo RTT (round-trip time)\nGửi ICMP Echo Request → nhận ICMP Echo Reply (đều là unicast)\nCisco IOS gửi 5 gói (Windows: 4) ·  ! = có reply  ·  . = timeout\n⭐ Ping lần đầu hay ra .!!!! (80%): gói đầu bị bỏ\n   vì máy gửi còn đang chờ ARP tìm MAC",
			"originalText": "Ping: kiểm tra 2 host có thông nhau không + đo RTT (round-trip time)\nGửi ICMP Echo Request → nhận ICMP Echo Reply (đều là unicast)\nCisco IOS gửi 5 gói (Windows: 4) ·  ! = có reply  ·  . = timeout\n⭐ Ping lần đầu hay ra .!!!! (80%): gói đầu bị bỏ\n   vì máy gửi còn đang chờ ARP tìm MAC",
			"fontSize": 28,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "Y3FRK8Qj",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "aRHdjKnq",
			"type": "rectangle",
			"x": 1136.3600000000001,
			"y": 2887.75,
			"width": 730.6,
			"height": 124.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#e9ecef",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b2r",
			"roundness": {
				"type": 3
			},
			"seed": 1951352891,
			"version": 3,
			"versionNonce": 1841114373,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "T2RvtTAg"
				},
				{
					"type": "arrow",
					"id": "htjBTzL6"
				}
			],
			"updated": 1796800000000,
			"created": 1796600000000,
			"link": "[[MAC-ARP-Ping]]",
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "T2RvtTAg",
			"type": "text",
			"x": 1152.3600000000001,
			"y": 2899.75,
			"width": 698.6,
			"height": 100.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b2s",
			"roundness": null,
			"seed": 1259693644,
			"version": 2,
			"versionNonce": 1899894048,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "R1# ping 192.168.1.2\nSending 5, 100-byte ICMP Echos to 192.168.1.2, timeout is 2 seconds:\n.!!!!\nSuccess rate is 80 percent (4/5), round-trip min/avg/max = 1/1/2 ms",
			"rawText": "R1# ping 192.168.1.2\nSending 5, 100-byte ICMP Echos to 192.168.1.2, timeout is 2 seconds:\n.!!!!\nSuccess rate is 80 percent (4/5), round-trip min/avg/max = 1/1/2 ms",
			"originalText": "R1# ping 192.168.1.2\nSending 5, 100-byte ICMP Echos to 192.168.1.2, timeout is 2 seconds:\n.!!!!\nSuccess rate is 80 percent (4/5), round-trip min/avg/max = 1/1/2 ms",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "aRHdjKnq",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "1r5Zne4q",
			"type": "rectangle",
			"x": 1136.3600000000001,
			"y": 3197.75,
			"width": 2704.0,
			"height": 1450.0,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"h92naAWA"
			],
			"frameId": null,
			"index": "b2t",
			"roundness": {
				"type": 3
			},
			"seed": 1979329877,
			"version": 2,
			"versionNonce": 2063694252,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "arrow",
					"id": "EASl4FSC"
				},
				{
					"type": "arrow",
					"id": "0JyvK1jA"
				}
			],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "GL9CvvTS",
			"type": "line",
			"x": 1326.3600000000001,
			"y": 3360.75,
			"width": 0,
			"height": 825.0,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"h92naAWA"
			],
			"frameId": null,
			"index": "b2u",
			"roundness": {
				"type": 2
			},
			"seed": 2049230126,
			"version": 2,
			"versionNonce": 1787369987,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					825.0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"polygon": false
		},
		{
			"id": "TC7QXeui",
			"type": "line",
			"x": 1326.3600000000001,
			"y": 4279.75,
			"width": 0,
			"height": 293.0,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"h92naAWA"
			],
			"frameId": null,
			"index": "b2v",
			"roundness": {
				"type": 2
			},
			"seed": 431240510,
			"version": 2,
			"versionNonce": 2058502089,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					293.0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"polygon": false
		},
		{
			"id": "pvETh5Rg",
			"type": "line",
			"x": 1886.3600000000001,
			"y": 3360.75,
			"width": 0,
			"height": 174.0,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"h92naAWA"
			],
			"frameId": null,
			"index": "b2w",
			"roundness": {
				"type": 2
			},
			"seed": 1456880140,
			"version": 2,
			"versionNonce": 833542124,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					174.0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"polygon": false
		},
		{
			"id": "YOT5LQsi",
			"type": "line",
			"x": 1886.3600000000001,
			"y": 3628.75,
			"width": 0,
			"height": 353.0,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"h92naAWA"
			],
			"frameId": null,
			"index": "b2x",
			"roundness": {
				"type": 2
			},
			"seed": 361077478,
			"version": 2,
			"versionNonce": 916320579,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					353.0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"polygon": false
		},
		{
			"id": "Yxq4H35N",
			"type": "line",
			"x": 1886.3600000000001,
			"y": 4075.75,
			"width": 0,
			"height": 110.0,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"h92naAWA"
			],
			"frameId": null,
			"index": "b2y",
			"roundness": {
				"type": 2
			},
			"seed": 570705213,
			"version": 2,
			"versionNonce": 176894134,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					110.0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"polygon": false
		},
		{
			"id": "0nW7a2yC",
			"type": "line",
			"x": 1886.3600000000001,
			"y": 4314.75,
			"width": 0,
			"height": 258.0,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"h92naAWA"
			],
			"frameId": null,
			"index": "b2z",
			"roundness": {
				"type": 2
			},
			"seed": 210617890,
			"version": 2,
			"versionNonce": 363460506,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					258.0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"polygon": false
		},
		{
			"id": "EUcJuorw",
			"type": "line",
			"x": 2446.36,
			"y": 3360.75,
			"width": 0,
			"height": 378.0,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"h92naAWA"
			],
			"frameId": null,
			"index": "b30",
			"roundness": {
				"type": 2
			},
			"seed": 1293781685,
			"version": 2,
			"versionNonce": 318356228,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					378.0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"polygon": false
		},
		{
			"id": "1ozG2igg",
			"type": "line",
			"x": 2446.36,
			"y": 3832.75,
			"width": 0,
			"height": 740.0,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"h92naAWA"
			],
			"frameId": null,
			"index": "b31",
			"roundness": {
				"type": 2
			},
			"seed": 2093790620,
			"version": 2,
			"versionNonce": 1440432917,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					740.0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"polygon": false
		},
		{
			"id": "Ez9cMmvF",
			"type": "line",
			"x": 3006.36,
			"y": 3360.75,
			"width": 0,
			"height": 378.0,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"h92naAWA"
			],
			"frameId": null,
			"index": "b32",
			"roundness": {
				"type": 2
			},
			"seed": 880577788,
			"version": 2,
			"versionNonce": 1875846531,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					378.0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"polygon": false
		},
		{
			"id": "J6PrIoUX",
			"type": "line",
			"x": 3006.36,
			"y": 3832.75,
			"width": 0,
			"height": 740.0,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"h92naAWA"
			],
			"frameId": null,
			"index": "b33",
			"roundness": {
				"type": 2
			},
			"seed": 678240086,
			"version": 2,
			"versionNonce": 533206918,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					740.0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"polygon": false
		},
		{
			"id": "GQ4dr17J",
			"type": "rectangle",
			"x": 1176.3600000000001,
			"y": 3227.75,
			"width": 300,
			"height": 133,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffc9c9",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"h92naAWA"
			],
			"frameId": null,
			"index": "b34",
			"roundness": {
				"type": 3
			},
			"seed": 1361114398,
			"version": 2,
			"versionNonce": 1744264911,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "oldvOKkM"
				}
			],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "oldvOKkM",
			"type": "text",
			"x": 1243.48,
			"y": 3241.75,
			"width": 165.76,
			"height": 105.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"h92naAWA"
			],
			"frameId": null,
			"index": "b35",
			"roundness": null,
			"seed": 1772877847,
			"version": 2,
			"versionNonce": 561826210,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "PC1 · Gi0/1\n192.168.1.1\nMAC aaaa",
			"rawText": "PC1 · Gi0/1\n192.168.1.1\nMAC aaaa",
			"originalText": "PC1 · Gi0/1\n192.168.1.1\nMAC aaaa",
			"fontSize": 28,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "GQ4dr17J",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "MKfKM4sc",
			"type": "rectangle",
			"x": 1736.3600000000001,
			"y": 3227.75,
			"width": 300,
			"height": 133,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#a5d8ff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"h92naAWA"
			],
			"frameId": null,
			"index": "b36",
			"roundness": {
				"type": 3
			},
			"seed": 1926626495,
			"version": 2,
			"versionNonce": 1430129528,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "yZyClqcF"
				}
			],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "yZyClqcF",
			"type": "text",
			"x": 1830.64,
			"y": 3259.25,
			"width": 111.44000000000001,
			"height": 70.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"h92naAWA"
			],
			"frameId": null,
			"index": "b37",
			"roundness": null,
			"seed": 1435505810,
			"version": 2,
			"versionNonce": 1134576775,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "SW1\n(switch)",
			"rawText": "SW1\n(switch)",
			"originalText": "SW1\n(switch)",
			"fontSize": 28,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "MKfKM4sc",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "ZgfiRlhh",
			"type": "rectangle",
			"x": 2296.36,
			"y": 3227.75,
			"width": 300,
			"height": 133,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#d0bfff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"h92naAWA"
			],
			"frameId": null,
			"index": "b38",
			"roundness": {
				"type": 3
			},
			"seed": 122970218,
			"version": 2,
			"versionNonce": 817514959,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "U2It9USj"
				}
			],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "U2It9USj",
			"type": "text",
			"x": 2363.48,
			"y": 3241.75,
			"width": 165.76,
			"height": 105.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"h92naAWA"
			],
			"frameId": null,
			"index": "b39",
			"roundness": null,
			"seed": 262639687,
			"version": 2,
			"versionNonce": 1251211731,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "PC2 · Gi0/2\n192.168.1.2\nMAC bbbb",
			"rawText": "PC2 · Gi0/2\n192.168.1.2\nMAC bbbb",
			"originalText": "PC2 · Gi0/2\n192.168.1.2\nMAC bbbb",
			"fontSize": 28,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "ZgfiRlhh",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "3U20aMPa",
			"type": "rectangle",
			"x": 2856.36,
			"y": 3227.75,
			"width": 300,
			"height": 133,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#a5d8ff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"h92naAWA"
			],
			"frameId": null,
			"index": "b3A",
			"roundness": {
				"type": 3
			},
			"seed": 840182612,
			"version": 2,
			"versionNonce": 1016627130,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "MzCCPrbA"
				}
			],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "MzCCPrbA",
			"type": "text",
			"x": 2924.46,
			"y": 3241.75,
			"width": 163.8,
			"height": 105.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"h92naAWA"
			],
			"frameId": null,
			"index": "b3B",
			"roundness": null,
			"seed": 1237786459,
			"version": 2,
			"versionNonce": 331663418,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "PC3 · Gi0/3\nmáy khác\ntrong LAN",
			"rawText": "PC3 · Gi0/3\nmáy khác\ntrong LAN",
			"originalText": "PC3 · Gi0/3\nmáy khác\ntrong LAN",
			"fontSize": 28,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "3U20aMPa",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "W35sHI0W",
			"type": "text",
			"x": 1420.16,
			"y": 3400.75,
			"width": 372.40000000000003,
			"height": 35.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"h92naAWA"
			],
			"frameId": null,
			"index": "b3C",
			"roundness": null,
			"seed": 47936523,
			"version": 2,
			"versionNonce": 2066247878,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "1. ARP Request (broadcast)",
			"rawText": "1. ARP Request (broadcast)",
			"originalText": "1. ARP Request (broadcast)",
			"fontSize": 28,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "4NlBA1uF",
			"type": "arrow",
			"x": 1326.3600000000001,
			"y": 3445.75,
			"width": 560.0,
			"height": 0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"h92naAWA"
			],
			"frameId": null,
			"index": "b3D",
			"roundness": null,
			"seed": 140939624,
			"version": 2,
			"versionNonce": 405984010,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					560.0,
					0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false
		},
		{
			"id": "uBQ4Hw7b",
			"type": "rectangle",
			"x": 3236.36,
			"y": 3400.75,
			"width": 519.2,
			"height": 99.0,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "#f1f3f5",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"h92naAWA"
			],
			"frameId": null,
			"index": "b3E",
			"roundness": {
				"type": 3
			},
			"seed": 1331086742,
			"version": 2,
			"versionNonce": 1366779213,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "7qXILioL"
				}
			],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "7qXILioL",
			"type": "text",
			"x": 3250.36,
			"y": 3412.75,
			"width": 491.2,
			"height": 75.0,
			"angle": 0,
			"strokeColor": "#495057",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"h92naAWA"
			],
			"frameId": null,
			"index": "b3F",
			"roundness": null,
			"seed": 1982166069,
			"version": 2,
			"versionNonce": 84845453,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "PC1 chưa có MAC của 192.168.1.2 trong ARP table\n→ hỏi: \"Ai có IP 192.168.1.2? Trả MAC về aaaa\"\nDst MAC = FFFF.FFFF.FFFF",
			"rawText": "PC1 chưa có MAC của 192.168.1.2 trong ARP table\n→ hỏi: \"Ai có IP 192.168.1.2? Trả MAC về aaaa\"\nDst MAC = FFFF.FFFF.FFFF",
			"originalText": "PC1 chưa có MAC của 192.168.1.2 trong ARP table\n→ hỏi: \"Ai có IP 192.168.1.2? Trả MAC về aaaa\"\nDst MAC = FFFF.FFFF.FFFF",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "uBQ4Hw7b",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "mxL4ds2C",
			"type": "rectangle",
			"x": 1713.8400000000001,
			"y": 3534.75,
			"width": 345.04,
			"height": 94.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"h92naAWA"
			],
			"frameId": null,
			"index": "b3G",
			"roundness": {
				"type": 3
			},
			"seed": 176680164,
			"version": 2,
			"versionNonce": 1504298167,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "HywLg6ty"
				}
			],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "HywLg6ty",
			"type": "text",
			"x": 1729.8400000000001,
			"y": 3546.75,
			"width": 313.04,
			"height": 70.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"h92naAWA"
			],
			"frameId": null,
			"index": "b3H",
			"roundness": null,
			"seed": 680918158,
			"version": 2,
			"versionNonce": 1773493991,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "học aaaa → Gi0/1\nDst broadcast → flood",
			"rawText": "học aaaa → Gi0/1\nDst broadcast → flood",
			"originalText": "học aaaa → Gi0/1\nDst broadcast → flood",
			"fontSize": 28,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "mxL4ds2C",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "WJVVPWyG",
			"type": "rectangle",
			"x": 3236.36,
			"y": 3534.75,
			"width": 564.0,
			"height": 74.0,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "#f1f3f5",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"h92naAWA"
			],
			"frameId": null,
			"index": "b3I",
			"roundness": {
				"type": 3
			},
			"seed": 624208183,
			"version": 2,
			"versionNonce": 370650262,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "7QgycbcM"
				}
			],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "7QgycbcM",
			"type": "text",
			"x": 3250.36,
			"y": 3546.75,
			"width": 536.0,
			"height": 50.0,
			"angle": 0,
			"strokeColor": "#495057",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"h92naAWA"
			],
			"frameId": null,
			"index": "b3J",
			"roundness": null,
			"seed": 1521568659,
			"version": 2,
			"versionNonce": 1577256624,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Switch đọc SOURCE MAC → ghi vào MAC table.\nBroadcast → gửi ra mọi port trừ port nhận vào (Gi0/1)",
			"rawText": "Switch đọc SOURCE MAC → ghi vào MAC table.\nBroadcast → gửi ra mọi port trừ port nhận vào (Gi0/1)",
			"originalText": "Switch đọc SOURCE MAC → ghi vào MAC table.\nBroadcast → gửi ra mọi port trừ port nhận vào (Gi0/1)",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "WJVVPWyG",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "oepdXg7D",
			"type": "text",
			"x": 2131.08,
			"y": 3658.75,
			"width": 70.56,
			"height": 35.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"h92naAWA"
			],
			"frameId": null,
			"index": "b3K",
			"roundness": null,
			"seed": 1985349809,
			"version": 2,
			"versionNonce": 2014887638,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "flood",
			"rawText": "flood",
			"originalText": "flood",
			"fontSize": 28,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "Ew9GTxiz",
			"type": "arrow",
			"x": 1886.3600000000001,
			"y": 3703.75,
			"width": 560.0,
			"height": 0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"h92naAWA"
			],
			"frameId": null,
			"index": "b3L",
			"roundness": null,
			"seed": 893411941,
			"version": 2,
			"versionNonce": 958129250,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					560.0,
					0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false
		},
		{
			"id": "KpAFrrd6",
			"type": "arrow",
			"x": 2446.36,
			"y": 3703.75,
			"width": 560.0,
			"height": 0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"h92naAWA"
			],
			"frameId": null,
			"index": "b3M",
			"roundness": null,
			"seed": 1645053702,
			"version": 2,
			"versionNonce": 203295534,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					560.0,
					0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false
		},
		{
			"id": "8EcIIHGV",
			"type": "rectangle",
			"x": 2310.6600000000003,
			"y": 3738.75,
			"width": 271.4,
			"height": 94.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"h92naAWA"
			],
			"frameId": null,
			"index": "b3N",
			"roundness": {
				"type": 3
			},
			"seed": 76993390,
			"version": 2,
			"versionNonce": 1594051189,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "Z9AQQIsl"
				}
			],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "Z9AQQIsl",
			"type": "text",
			"x": 2326.6600000000003,
			"y": 3750.75,
			"width": 239.4,
			"height": 70.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"h92naAWA"
			],
			"frameId": null,
			"index": "b3O",
			"roundness": null,
			"seed": 1053110984,
			"version": 2,
			"versionNonce": 2037320681,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "đúng IP của mình\n→ trả lời",
			"rawText": "đúng IP của mình\n→ trả lời",
			"originalText": "đúng IP của mình\n→ trả lời",
			"fontSize": 28,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "8EcIIHGV",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "k1Jcv0j4",
			"type": "rectangle",
			"x": 2861.7000000000003,
			"y": 3738.75,
			"width": 289.32000000000005,
			"height": 94.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"h92naAWA"
			],
			"frameId": null,
			"index": "b3P",
			"roundness": {
				"type": 3
			},
			"seed": 1593169525,
			"version": 2,
			"versionNonce": 1625128392,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "v0c0vdOJ"
				}
			],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "v0c0vdOJ",
			"type": "text",
			"x": 2877.7000000000003,
			"y": 3750.75,
			"width": 257.32000000000005,
			"height": 70.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"h92naAWA"
			],
			"frameId": null,
			"index": "b3Q",
			"roundness": null,
			"seed": 286292899,
			"version": 2,
			"versionNonce": 34254638,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "không phải IP\ncủa mình → bỏ qua",
			"rawText": "không phải IP\ncủa mình → bỏ qua",
			"originalText": "không phải IP\ncủa mình → bỏ qua",
			"fontSize": 28,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "k1Jcv0j4",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "vRAccsKa",
			"type": "text",
			"x": 2017.4,
			"y": 3872.75,
			"width": 297.92,
			"height": 35.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"h92naAWA"
			],
			"frameId": null,
			"index": "b3R",
			"roundness": null,
			"seed": 919681005,
			"version": 2,
			"versionNonce": 1600627442,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "2. ARP Reply (unicast)",
			"rawText": "2. ARP Reply (unicast)",
			"originalText": "2. ARP Reply (unicast)",
			"fontSize": 28,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "CtW1m9BM",
			"type": "arrow",
			"x": 2446.36,
			"y": 3917.75,
			"width": 560.0,
			"height": 0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"h92naAWA"
			],
			"frameId": null,
			"index": "b3S",
			"roundness": null,
			"seed": 132906772,
			"version": 2,
			"versionNonce": 1703684305,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					-560.0,
					0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false
		},
		{
			"id": "iBFQzGTm",
			"type": "rectangle",
			"x": 3236.36,
			"y": 3872.75,
			"width": 368.4,
			"height": 74.0,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "#f1f3f5",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"h92naAWA"
			],
			"frameId": null,
			"index": "b3T",
			"roundness": {
				"type": 3
			},
			"seed": 1058777290,
			"version": 2,
			"versionNonce": 363948881,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "5d4bQ4xJ"
				}
			],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "5d4bQ4xJ",
			"type": "text",
			"x": 3250.36,
			"y": 3884.75,
			"width": 340.4,
			"height": 50.0,
			"angle": 0,
			"strokeColor": "#495057",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"h92naAWA"
			],
			"frameId": null,
			"index": "b3U",
			"roundness": null,
			"seed": 1581895555,
			"version": 2,
			"versionNonce": 153969717,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "PC2: \"192.168.1.2 có MAC bbbb\"\nGửi thẳng về aaaa (Dst MAC = aaaa)",
			"rawText": "PC2: \"192.168.1.2 có MAC bbbb\"\nGửi thẳng về aaaa (Dst MAC = aaaa)",
			"originalText": "PC2: \"192.168.1.2 có MAC bbbb\"\nGửi thẳng về aaaa (Dst MAC = aaaa)",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "iBFQzGTm",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "ZR3ZlUvY",
			"type": "rectangle",
			"x": 1718.6000000000001,
			"y": 3981.75,
			"width": 335.52000000000004,
			"height": 94.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"h92naAWA"
			],
			"frameId": null,
			"index": "b3V",
			"roundness": {
				"type": 3
			},
			"seed": 78354872,
			"version": 2,
			"versionNonce": 348208964,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "QvnFYO41"
				}
			],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "QvnFYO41",
			"type": "text",
			"x": 1734.6000000000001,
			"y": 3993.75,
			"width": 303.52000000000004,
			"height": 70.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"h92naAWA"
			],
			"frameId": null,
			"index": "b3W",
			"roundness": null,
			"seed": 296284082,
			"version": 2,
			"versionNonce": 1433296513,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "học bbbb → Gi0/2\naaaa đã có → forward",
			"rawText": "học bbbb → Gi0/2\naaaa đã có → forward",
			"originalText": "học bbbb → Gi0/2\naaaa đã có → forward",
			"fontSize": 28,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "ZR3ZlUvY",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "QgHLDw4q",
			"type": "rectangle",
			"x": 3236.36,
			"y": 3981.75,
			"width": 384.4,
			"height": 74.0,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "#f1f3f5",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"h92naAWA"
			],
			"frameId": null,
			"index": "b3X",
			"roundness": {
				"type": 3
			},
			"seed": 1369458446,
			"version": 2,
			"versionNonce": 1603477605,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "V49juuW7"
				}
			],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "V49juuW7",
			"type": "text",
			"x": 3250.36,
			"y": 3993.75,
			"width": 356.4,
			"height": 50.0,
			"angle": 0,
			"strokeColor": "#495057",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"h92naAWA"
			],
			"frameId": null,
			"index": "b3Y",
			"roundness": null,
			"seed": 468408143,
			"version": 2,
			"versionNonce": 1762175360,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Dst MAC aaaa đã có trong MAC table\n→ chỉ gửi ra Gi0/1, KHÔNG flood",
			"rawText": "Dst MAC aaaa đã có trong MAC table\n→ chỉ gửi ra Gi0/1, KHÔNG flood",
			"originalText": "Dst MAC aaaa đã có trong MAC table\n→ chỉ gửi ra Gi0/1, KHÔNG flood",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "QgHLDw4q",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "kPwpQpW5",
			"type": "text",
			"x": 1548.68,
			"y": 4105.75,
			"width": 115.36000000000001,
			"height": 35.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"h92naAWA"
			],
			"frameId": null,
			"index": "b3Z",
			"roundness": null,
			"seed": 602027852,
			"version": 2,
			"versionNonce": 1198439279,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "forward",
			"rawText": "forward",
			"originalText": "forward",
			"fontSize": 28,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "MR5KTSeY",
			"type": "arrow",
			"x": 1886.3600000000001,
			"y": 4150.75,
			"width": 560.0,
			"height": 0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"h92naAWA"
			],
			"frameId": null,
			"index": "b3a",
			"roundness": null,
			"seed": 1249442222,
			"version": 2,
			"versionNonce": 1600716647,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					-560.0,
					0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false
		},
		{
			"id": "WlkWbh1R",
			"type": "rectangle",
			"x": 1173.44,
			"y": 4185.75,
			"width": 305.84000000000003,
			"height": 94.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"h92naAWA"
			],
			"frameId": null,
			"index": "b3b",
			"roundness": {
				"type": 3
			},
			"seed": 133761730,
			"version": 2,
			"versionNonce": 1505439013,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "gfmidfwO"
				}
			],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "gfmidfwO",
			"type": "text",
			"x": 1189.44,
			"y": 4197.75,
			"width": 273.84000000000003,
			"height": 70.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"h92naAWA"
			],
			"frameId": null,
			"index": "b3c",
			"roundness": null,
			"seed": 284282450,
			"version": 2,
			"versionNonce": 656387820,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "lưu ARP table\n192.168.1.2 → bbbb",
			"rawText": "lưu ARP table\n192.168.1.2 → bbbb",
			"originalText": "lưu ARP table\n192.168.1.2 → bbbb",
			"fontSize": 28,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "WlkWbh1R",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "cupkV2Ft",
			"type": "rectangle",
			"x": 1768.16,
			"y": 4185.75,
			"width": 236.4,
			"height": 129.0,
			"angle": 0,
			"strokeColor": "#2f9e44",
			"backgroundColor": "#b2f2bb",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"h92naAWA"
			],
			"frameId": null,
			"index": "b3d",
			"roundness": {
				"type": 3
			},
			"seed": 1899874529,
			"version": 2,
			"versionNonce": 1054945053,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "pTbFr9Mg"
				}
			],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "pTbFr9Mg",
			"type": "text",
			"x": 1784.16,
			"y": 4197.75,
			"width": 204.4,
			"height": 105.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"h92naAWA"
			],
			"frameId": null,
			"index": "b3e",
			"roundness": null,
			"seed": 240683324,
			"version": 2,
			"versionNonce": 1256716126,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "MAC table SW1\naaaa → Gi0/1\nbbbb → Gi0/2",
			"rawText": "MAC table SW1\naaaa → Gi0/1\nbbbb → Gi0/2",
			"originalText": "MAC table SW1\naaaa → Gi0/1\nbbbb → Gi0/2",
			"fontSize": 28,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "cupkV2Ft",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "nnZ3nIv2",
			"type": "rectangle",
			"x": 3236.36,
			"y": 4185.75,
			"width": 505.6,
			"height": 99.0,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "#f1f3f5",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"h92naAWA"
			],
			"frameId": null,
			"index": "b3f",
			"roundness": {
				"type": 3
			},
			"seed": 635791565,
			"version": 2,
			"versionNonce": 1324847387,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "zhJ7hdYL"
				}
			],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "zhJ7hdYL",
			"type": "text",
			"x": 3250.36,
			"y": 4197.75,
			"width": 477.6,
			"height": 75.0,
			"angle": 0,
			"strokeColor": "#495057",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"h92naAWA"
			],
			"frameId": null,
			"index": "b3g",
			"roundness": null,
			"seed": 2147256405,
			"version": 2,
			"versionNonce": 685774775,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Giờ cả ARP table (PC1) và MAC table (SW1)\nđều đủ → không cần ARP, không flood nữa.\nPC3 không gửi gì nên SW1 chưa biết MAC của PC3",
			"rawText": "Giờ cả ARP table (PC1) và MAC table (SW1)\nđều đủ → không cần ARP, không flood nữa.\nPC3 không gửi gì nên SW1 chưa biết MAC của PC3",
			"originalText": "Giờ cả ARP table (PC1) và MAC table (SW1)\nđều đủ → không cần ARP, không flood nữa.\nPC3 không gửi gì nên SW1 chưa biết MAC của PC3",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "nnZ3nIv2",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "rOd4B7vT",
			"type": "text",
			"x": 1455.16,
			"y": 4354.75,
			"width": 302.40000000000003,
			"height": 35.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"h92naAWA"
			],
			"frameId": null,
			"index": "b3h",
			"roundness": null,
			"seed": 417265990,
			"version": 2,
			"versionNonce": 1744566172,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "3. ICMP Echo Request",
			"rawText": "3. ICMP Echo Request",
			"originalText": "3. ICMP Echo Request",
			"fontSize": 28,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "K8JbxBnc",
			"type": "arrow",
			"x": 1326.3600000000001,
			"y": 4399.75,
			"width": 560.0,
			"height": 0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"h92naAWA"
			],
			"frameId": null,
			"index": "b3i",
			"roundness": null,
			"seed": 1821775411,
			"version": 2,
			"versionNonce": 566664306,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					560.0,
					0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false
		},
		{
			"id": "uEMcpeiS",
			"type": "arrow",
			"x": 1886.3600000000001,
			"y": 4399.75,
			"width": 560.0,
			"height": 0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"h92naAWA"
			],
			"frameId": null,
			"index": "b3j",
			"roundness": null,
			"seed": 1402376057,
			"version": 2,
			"versionNonce": 114323785,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					560.0,
					0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false
		},
		{
			"id": "KVb8HXNB",
			"type": "rectangle",
			"x": 3236.36,
			"y": 4354.75,
			"width": 425.4,
			"height": 74.0,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "#f1f3f5",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"h92naAWA"
			],
			"frameId": null,
			"index": "b3k",
			"roundness": {
				"type": 3
			},
			"seed": 771296712,
			"version": 2,
			"versionNonce": 380008368,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "3UBGFxDJ"
				}
			],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "3UBGFxDJ",
			"type": "text",
			"x": 3250.36,
			"y": 4366.75,
			"width": 397.4,
			"height": 50.0,
			"angle": 0,
			"strokeColor": "#495057",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"h92naAWA"
			],
			"frameId": null,
			"index": "b3l",
			"roundness": null,
			"seed": 544020745,
			"version": 2,
			"versionNonce": 1885960357,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Unicast, Dst MAC = bbbb\n→ SW1 tra MAC table, forward ra Gi0/2",
			"rawText": "Unicast, Dst MAC = bbbb\n→ SW1 tra MAC table, forward ra Gi0/2",
			"originalText": "Unicast, Dst MAC = bbbb\n→ SW1 tra MAC table, forward ra Gi0/2",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "KVb8HXNB",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "IW714w4v",
			"type": "text",
			"x": 2033.7800000000002,
			"y": 4468.75,
			"width": 265.16,
			"height": 35.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"h92naAWA"
			],
			"frameId": null,
			"index": "b3m",
			"roundness": null,
			"seed": 2121674035,
			"version": 2,
			"versionNonce": 394664885,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "4. ICMP Echo Reply",
			"rawText": "4. ICMP Echo Reply",
			"originalText": "4. ICMP Echo Reply",
			"fontSize": 28,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "NqWTnOFE",
			"type": "arrow",
			"x": 2446.36,
			"y": 4513.75,
			"width": 560.0,
			"height": 0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"h92naAWA"
			],
			"frameId": null,
			"index": "b3n",
			"roundness": null,
			"seed": 494130962,
			"version": 2,
			"versionNonce": 1720861412,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					-560.0,
					0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false
		},
		{
			"id": "UMdDZJu1",
			"type": "arrow",
			"x": 1886.3600000000001,
			"y": 4513.75,
			"width": 560.0,
			"height": 0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"h92naAWA"
			],
			"frameId": null,
			"index": "b3o",
			"roundness": null,
			"seed": 2038659691,
			"version": 2,
			"versionNonce": 547113243,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					-560.0,
					0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false
		},
		{
			"id": "yxUzSGj5",
			"type": "rectangle",
			"x": 3236.36,
			"y": 4468.75,
			"width": 487.8,
			"height": 74.0,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "#f1f3f5",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"h92naAWA"
			],
			"frameId": null,
			"index": "b3p",
			"roundness": {
				"type": 3
			},
			"seed": 325275833,
			"version": 2,
			"versionNonce": 656720595,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "5vKQDVBK"
				}
			],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "5vKQDVBK",
			"type": "text",
			"x": 3250.36,
			"y": 4480.75,
			"width": 459.8,
			"height": 50.0,
			"angle": 0,
			"strokeColor": "#495057",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"h92naAWA"
			],
			"frameId": null,
			"index": "b3q",
			"roundness": null,
			"seed": 239029630,
			"version": 2,
			"versionNonce": 497051053,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Unicast, Dst MAC = aaaa → forward ra Gi0/1.\nPC1 nhận reply → ping thành công (Cisco in \"!\")",
			"rawText": "Unicast, Dst MAC = aaaa → forward ra Gi0/1.\nPC1 nhận reply → ping thành công (Cisco in \"!\")",
			"originalText": "Unicast, Dst MAC = aaaa → forward ra Gi0/1.\nPC1 nhận reply → ping thành công (Cisco in \"!\")",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "yxUzSGj5",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "DaGiIJMF",
			"type": "text",
			"x": 1176.3600000000001,
			"y": 4592.75,
			"width": 1122.6,
			"height": 25.0,
			"angle": 0,
			"strokeColor": "#495057",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"h92naAWA"
			],
			"frameId": null,
			"index": "b3r",
			"roundness": null,
			"seed": 1125044274,
			"version": 2,
			"versionNonce": 1742186385,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "* Gi0/1, Gi0/2, Gi0/3 = port của SW1 mà PC cắm vào · MAC viết tắt cho gọn (MAC thật 6 byte, vd 0c2f.b011.9d00)",
			"rawText": "* Gi0/1, Gi0/2, Gi0/3 = port của SW1 mà PC cắm vào · MAC viết tắt cho gọn (MAC thật 6 byte, vd 0c2f.b011.9d00)",
			"originalText": "* Gi0/1, Gi0/2, Gi0/3 = port của SW1 mà PC cắm vào · MAC viết tắt cho gọn (MAC thật 6 byte, vd 0c2f.b011.9d00)",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "u0nwiodo",
			"type": "rectangle",
			"x": 1136.3600000000001,
			"y": 3091.75,
			"width": 1007.1200000000001,
			"height": 61.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffec99",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b3s",
			"roundness": {
				"type": 3
			},
			"seed": 1871872168,
			"version": 2,
			"versionNonce": 1002996923,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "552bHjgR"
				},
				{
					"type": "arrow",
					"id": "EASl4FSC"
				}
			],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "552bHjgR",
			"type": "text",
			"x": 1156.3600000000001,
			"y": 3104.75,
			"width": 967.1200000000001,
			"height": 35.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b3t",
			"roundness": null,
			"seed": 1587248915,
			"version": 2,
			"versionNonce": 152128595,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Ping lần đầu PC1 → PC2 qua switch (ARP table + MAC table đang trống)",
			"rawText": "Ping lần đầu PC1 → PC2 qua switch (ARP table + MAC table đang trống)",
			"originalText": "Ping lần đầu PC1 → PC2 qua switch (ARP table + MAC table đang trống)",
			"fontSize": 28,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "u0nwiodo",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "EASl4FSC",
			"type": "arrow",
			"x": 1640.0207120000002,
			"y": 3152.75,
			"width": 0.10071200000015779,
			"height": 45.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b3u",
			"roundness": {
				"type": 2
			},
			"seed": 1687421790,
			"version": 2,
			"versionNonce": 713641700,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					-0.10071200000015779,
					45.0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "u0nwiodo",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					1
				]
			},
			"endBinding": {
				"elementId": "1r5Zne4q",
				"mode": "orbit",
				"fixedPoint": [
					0.18622781065088756,
					0
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false
		},
		{
			"id": "afOCYyno",
			"type": "text",
			"x": 2203.4800000000005,
			"y": 3109.75,
			"width": 102.4,
			"height": 25.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b3v",
			"roundness": null,
			"seed": 1817984591,
			"version": 2,
			"versionNonce": 589535208,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Chú thích:",
			"rawText": "Chú thích:",
			"originalText": "Chú thích:",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "zBpYQtXq",
			"type": "rectangle",
			"x": 2321.8800000000006,
			"y": 3103.75,
			"width": 120.0,
			"height": 37.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b3w",
			"roundness": {
				"type": 3
			},
			"seed": 1915243083,
			"version": 2,
			"versionNonce": 272394978,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "X3uzoWWs"
				}
			],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "X3uzoWWs",
			"type": "text",
			"x": 2333.8800000000006,
			"y": 3109.75,
			"width": 96.0,
			"height": 25.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b3x",
			"roundness": null,
			"seed": 340435251,
			"version": 2,
			"versionNonce": 1350486633,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Hành động",
			"rawText": "Hành động",
			"originalText": "Hành động",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "zBpYQtXq",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "CGLvdv2c",
			"type": "rectangle",
			"x": 2455.8800000000006,
			"y": 3103.75,
			"width": 126.4,
			"height": 37.0,
			"angle": 0,
			"strokeColor": "#2f9e44",
			"backgroundColor": "#b2f2bb",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b3y",
			"roundness": {
				"type": 3
			},
			"seed": 477867485,
			"version": 2,
			"versionNonce": 805153085,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "k4TJdQm4"
				}
			],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "k4TJdQm4",
			"type": "text",
			"x": 2467.8800000000006,
			"y": 3109.75,
			"width": 102.4,
			"height": 25.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b3z",
			"roundness": null,
			"seed": 1195299747,
			"version": 2,
			"versionNonce": 242207536,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Trạng thái",
			"rawText": "Trạng thái",
			"originalText": "Trạng thái",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "CGLvdv2c",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "7Lf6nnS6",
			"type": "rectangle",
			"x": 2596.2800000000007,
			"y": 3103.75,
			"width": 121.8,
			"height": 37.0,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "#f1f3f5",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b40",
			"roundness": {
				"type": 3
			},
			"seed": 1983239642,
			"version": 2,
			"versionNonce": 14902871,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "6E1SFG5h"
				}
			],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "6E1SFG5h",
			"type": "text",
			"x": 2608.2800000000007,
			"y": 3109.75,
			"width": 97.8,
			"height": 25.0,
			"angle": 0,
			"strokeColor": "#495057",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b41",
			"roundness": null,
			"seed": 1356749540,
			"version": 2,
			"versionNonce": 1455647054,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Giải thích",
			"rawText": "Giải thích",
			"originalText": "Giải thích",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "7Lf6nnS6",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "5RC4UiMs",
			"type": "text",
			"x": 2742.080000000001,
			"y": 3109.75,
			"width": 325.6,
			"height": 25.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b42",
			"roundness": null,
			"seed": 207744975,
			"version": 2,
			"versionNonce": 205684472,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Nét liền = gửi đi, nét đứt = trả lời",
			"rawText": "Nét liền = gửi đi, nét đứt = trả lời",
			"originalText": "Nét liền = gửi đi, nét đứt = trả lời",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "wN7dhdh5",
			"type": "rectangle",
			"x": 726.0,
			"y": 3612.25,
			"width": 325.68,
			"height": 63.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffec99",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b43",
			"roundness": {
				"type": 3
			},
			"seed": 476146687,
			"version": 2,
			"versionNonce": 1604404812,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "M9hNGWts"
				},
				{
					"type": "arrow",
					"id": "v3DDaTWr"
				},
				{
					"type": "arrow",
					"id": "uC0UHm0j"
				},
				{
					"type": "arrow",
					"id": "htjBTzL6"
				},
				{
					"type": "arrow",
					"id": "0JyvK1jA"
				}
			],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "M9hNGWts",
			"type": "text",
			"x": 748.0,
			"y": 3626.25,
			"width": 281.68,
			"height": 35.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b44",
			"roundness": null,
			"seed": 902998147,
			"version": 2,
			"versionNonce": 901752452,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "④ Ping — ICMP Echo",
			"rawText": "④ Ping — ICMP Echo",
			"originalText": "④ Ping — ICMP Echo",
			"fontSize": 28,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "wN7dhdh5",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "v3DDaTWr",
			"type": "arrow",
			"x": 288.0576,
			"y": 46.0,
			"width": 437.9424,
			"height": 3597.7563,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b45",
			"roundness": null,
			"seed": 348750974,
			"version": 2,
			"versionNonce": 1839250409,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					3597.7563
				],
				[
					437.9424,
					3597.7563
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "gisB595b",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					1
				]
			},
			"endBinding": {
				"elementId": "wN7dhdh5",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false
		},
		{
			"id": "uC0UHm0j",
			"type": "arrow",
			"x": 1051.68,
			"y": 3643.7563,
			"width": 84.68000000000006,
			"height": 902.4859999999999,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b46",
			"roundness": {
				"type": 2
			},
			"seed": 1797765733,
			"version": 2,
			"versionNonce": 671389952,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					84.68000000000006,
					-902.4859999999999
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "wN7dhdh5",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "Y3FRK8Qj",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false
		},
		{
			"id": "htjBTzL6",
			"type": "arrow",
			"x": 1051.68,
			"y": 3643.7563,
			"width": 84.68000000000006,
			"height": 693.9938999999999,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b47",
			"roundness": {
				"type": 2
			},
			"seed": 1174605465,
			"version": 2,
			"versionNonce": 685423617,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					84.68000000000006,
					-693.9938999999999
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "wN7dhdh5",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "aRHdjKnq",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false
		},
		{
			"id": "0JyvK1jA",
			"type": "arrow",
			"x": 1051.68,
			"y": 3643.7563,
			"width": 84.68000000000006,
			"height": 279.1387,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b48",
			"roundness": {
				"type": 2
			},
			"seed": 1643278196,
			"version": 2,
			"versionNonce": 2124156704,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796600000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					84.68000000000006,
					279.1387
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "wN7dhdh5",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "1r5Zne4q",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false
		},
		{
			"id": "LUOoPxBo",
			"type": "rectangle",
			"x": 1136.3600000000001,
			"y": 899.75,
			"width": 1038.96,
			"height": 238.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b49",
			"roundness": {
				"type": 3
			},
			"seed": 1459023055,
			"version": 1,
			"versionNonce": 1519600462,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "YFYnd43W"
				},
				{
					"type": "arrow",
					"id": "4LyF9PbA"
				}
			],
			"updated": 1796700000000,
			"created": 1796700000000,
			"link": "[[Collision-domain-broadcast-domain]]",
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "YFYnd43W",
			"type": "text",
			"x": 1154.3600000000001,
			"y": 913.75,
			"width": 1002.96,
			"height": 210.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b4A",
			"roundness": null,
			"seed": 366489208,
			"version": 1,
			"versionNonce": 837814597,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796700000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Unicast frame: Dst MAC = MAC của 1 máy\nBroadcast frame: Dst MAC = FFFF.FFFF.FFFF → mọi máy trong LAN nhận\n⭐ Broadcast = LOẠI frame · Flood = VIỆC switch làm\n   broadcast luôn bị flood, nhưng bị flood chưa chắc là broadcast\n   (unknown unicast cũng bị flood)\n↗ Broadcast domain: xem Collision-domain-broadcast-domain",
			"rawText": "Unicast frame: Dst MAC = MAC của 1 máy\nBroadcast frame: Dst MAC = FFFF.FFFF.FFFF → mọi máy trong LAN nhận\n⭐ Broadcast = LOẠI frame · Flood = VIỆC switch làm\n   broadcast luôn bị flood, nhưng bị flood chưa chắc là broadcast\n   (unknown unicast cũng bị flood)\n↗ Broadcast domain: xem Collision-domain-broadcast-domain",
			"originalText": "Unicast frame: Dst MAC = MAC của 1 máy\nBroadcast frame: Dst MAC = FFFF.FFFF.FFFF → mọi máy trong LAN nhận\n⭐ Broadcast = LOẠI frame · Flood = VIỆC switch làm\n   broadcast luôn bị flood, nhưng bị flood chưa chắc là broadcast\n   (unknown unicast cũng bị flood)\n↗ Broadcast domain: xem Collision-domain-broadcast-domain",
			"fontSize": 28,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "LUOoPxBo",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "4LyF9PbA",
			"type": "arrow",
			"x": 1065.96,
			"y": 1167.25,
			"width": 70.40000000000009,
			"height": 148.5,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b4B",
			"roundness": {
				"type": 2
			},
			"seed": 1692527782,
			"version": 1,
			"versionNonce": 227850472,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796700000000,
			"created": 1796700000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					70.40000000000009,
					-148.5
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "mPSYq7q7",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "LUOoPxBo",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false
		}
	],
	"appState": {
		"theme": "light",
		"viewBackgroundColor": "#ffffff",
		"gridSize": 20,
		"currentItemFontFamily": 5,
		"currentItemFontSize": 20,
		"currentItemStrokeColor": "#1e1e1e",
		"currentItemRoughness": 0,
		"zoom": {
			"value": 0.35
		},
		"scrollX": 1515.0485714285714,
		"scrollY": 1285.7142857142858
	},
	"files": {}
}
```
%%