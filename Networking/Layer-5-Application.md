---

excalidraw-plugin: parsed
tags: [excalidraw]

---
==⚠  Switch to EXCALIDRAW VIEW in the MORE OPTIONS menu of this document. ⚠== You can decompress Drawing data with the command palette: 'Decompress current Excalidraw file'. For more info check in plugin settings under 'Saving'


# Excalidraw Data

## Text Elements
1. DNS là gì? — danh bạ của Internet ^wOhRdEwW

Đổi tên miền → IP: google.com → 142.250.4.100
Người nhớ tên, máy cần IP để gửi packet ^CSP5H1EP

Port 53: truy vấn thường đi UDP,
zone transfer / phản hồi lớn đi TCP ^sogXRMdv

2. Tên miền — cây phân cấp ^i1Ealh2b

Đọc từ phải sang trái: www.google.com.
root (.) → TLD (com) → second-level (google)
→ sub domain (www) ^tuG2fonV

Mỗi cấp chỉ biết cấp ngay dưới nó:
root biết .com, .com biết google.com
→ không server nào phải giữ hết mọi tên ^0YyHxIGb

Chỉ thuê second-level + TLD (google.com),
sub domain bên dưới tự tạo tuỳ ý ^np2IuQ8u

3. Các loại DNS server ^dvkuy1C5

Recursive resolver: hỏi hộ client tới khi có đáp án
VD: DNS của ISP (FPT, Viettel), 8.8.8.8, 1.1.1.1 ^LQp1cwMJ

Root server: 13 cụm (a → m.root-servers.net)
chỉ trả lời: "hỏi server TLD này" ^fDkdmk1B

TLD server: quản lý .com, .vn, .org...
chỉ trả lời: "hỏi authoritative này" ^ewSfhIhi

Authoritative server: giữ bản ghi thật của domain
VD: ns1.google.com — nguồn sự thật cuối cùng ^llBOs2m1

4. Bản ghi DNS (Record) quan trọng ^mEEWtl02

Mỗi bản ghi = tên + TTL + loại + giá trị
VD (dig): google.com.  300  IN  A  142.250.4.100
(IN = Internet, gần như luôn là IN) ^cjmCNSXz

Loại ^JoYeJGdh

Ý nghĩa ^abqA5ZJ8

Ví dụ ^ARpjWjWZ

A ^YziRRHRJ

Tên → IPv4 ^mDfgXJtc

example.com → 203.0.113.10 ^MdjYzjT8

AAAA ^bO3s3e6O

Tên → IPv6 ^fuYRV4iR

example.com → 2001:db8::10 ^VQflQmuE

CNAME ^YZ3H0MRf

Bí danh: tên → tên khác
(không đặt được ở example.com,
chỉ ở sub domain như www) ^fziRSL4M

www.example.com → example.com ^8Cxghjzc

MX ^JaYn6IGU

Mail server nhận mail của domain
(priority: số nhỏ được ưu tiên) ^jGpC35yv

example.com → 10 mail.example.com ^XJH0ZasF

NS ^YGq1pKfJ

Authoritative server của domain
(hoặc giao sub domain cho server khác) ^dGlkfB1h

example.com → ns1.example.com ^T6lWDZ7m

TXT ^ioRHEYUJ

Text tự do: xác minh domain,
SPF/DKIM chống giả mạo email ^gkwHkpRN

example.com → "v=spf1 ..." ^dBPowA6g

PTR ^s7ivULUV

Ngược với A: IP → tên
(reverse DNS) ^71mmX4iy

10.113.0.203.in-addr.arpa
→ example.com ^CjOQiBfN

SOA ^Xzt6sTog

Thông tin của zone: primary NS,
email admin, serial, các timer ^yLvxBp62

Mỗi zone có đúng 1 SOA ^uU34Flxl

5. Cache & TTL ^Hkr4CGQg

Các tầng cache

1. Browser cache — Chrome cache vài phút
2. OS cache — nslookup, hosts file (/etc/hosts, C:\Windows\System32\drivers\etc\hosts)
3. Router cache — modem nhà cache cho cả LAN
4. ISP DNS resolver cache — FPT, Viettel có server caching
5. Authoritative server — nguồn sự thật cuối cùng ^ciEkjjXb

TTL (Time To Live): mỗi bản ghi kèm TTL (giây)
→ được cache bao lâu rồi mới phải hỏi lại
TTL ngắn: đổi IP nhanh — TTL dài: ít truy vấn ^PQFntXXQ

Đổi IP mà nơi khác vẫn thấy IP cũ
→ cache chưa hết TTL (gọi là DNS propagation) ^Ykzdcb4l

Windows: ipconfig /displaydns → xem cache OS
ipconfig /flushdns → xoá cache OS ^QvRJTQdm

6. Quy trình lookup (gõ google.com) ^l1BaLLdQ

DNS ^GnTOG15C

Quy trình DNS lookup — gõ google.com vào trình duyệt ^UVLgaH8d

Chú thích: ^gEKmNtjA

Hành động ^bngvh9qw

Cache ^gvCgB6Qr

Giải thích ^OlsQvRW5

Nét liền = hỏi, nét đứt = trả lời ^UaL0BF1X

Máy của bạn ^T5u2ICHG

Mạng LAN nhà bạn ^xsIOVaVv

ISP / DNS công cộng ^rEPUua0V

Hệ thống DNS phân cấp trên Internet ^3Aqp7ZHF

Browser ^ofClRklI

OS (cache / hosts) ^U59ASlxX

Router nhà ^1cWRI3uo

DNS Resolver (ISP) ^NcjVFnW1

Root server ^WZPPdlas

TLD server .com ^mVpZv7mq

Authoritative (Google) ^YcDZtk7h

tra cache trình duyệt
→ không có ^Dgp2qqjS

1. google.com là IP nào? ^uD9ouYHb

tra cache OS + file hosts
→ không có ^Wj4r9NIl

2. hỏi router ^R0rbMpyK

tra cache router
→ không có ^i2pc9WQR

3. hỏi resolver (8.8.8.8 / DNS ISP) ^4ZeWkYrY

tra cache resolver
→ không có ^ofNjPIzT

4. google.com là IP nào? ^pnZ6Dk8K

5. không biết, hỏi server .com ^ZEpuk4k8

6. google.com là IP nào? ^YM5jXAfO

7. hỏi ns1.google.com ^hOq3yOSi

8. google.com là IP nào? ^vOFAgIae

tra zone google.com
→ thấy bản ghi A ^4qcpIErx

9. A 142.250.4.100, TTL 300 ^RTNkGxeY

lưu cache (300s) ^uoQO3Q3J

10. 142.250.4.100 ^kXZkqk6F

lưu cache ^OPyUvI0U

11. 142.250.4.100 ^jUHKB0BB

lưu cache ^vaSZGiF8

12. 142.250.4.100 ^I9SQqbsd

lưu cache ^N1Zf2nvW

có IP → mở kết nối TCP
tới 142.250.4.100:443 ^4Ss7DNpM

Mỗi tầng tra cache của mình trước:
có → trả luôn, khỏi hỏi tiếp;
không có (cache miss) mới hỏi
tầng kế tiếp. ^7dBxgFsE

Router nhà thường làm
DNS forwarder: DHCP cấp
DNS server = IP router,
router chuyển câu hỏi lên
resolver của ISP. ^g6MuVuJK

Recursive query (bước 3):
máy bạn giao hết việc cho resolver,
hỏi 1 câu, chờ đáp án cuối cùng. ^xCUQDyBj

Iterative query (bước 4 → 9):
resolver tự đi hỏi từng cấp.
Root và TLD không biết IP, chỉ trả
referral: "hỏi tiếp server này". ^9clkUlZR

8.8.8.8 (Google), 1.1.1.1 (Cloudflare)
là resolver công cộng — vai trò y hệt
resolver của ISP. ^ms27p8fU

Root server: 13 cụm
(a → m.root-servers.net), IP cài sẵn
trong resolver (root hints).
Không biết google.com,
chỉ biết ai quản lý .com ^dsxVpOJj

TLD .com (do Verisign vận hành)
giữ bản ghi NS của mọi domain .com
→ biết google.com do
ns1.google.com quản lý ^ZTsncNkD

Authoritative giữ bản ghi thật
(A, AAAA, MX...) = nguồn sự thật
cuối cùng. Trả lời kèm TTL:
được cache bao lâu. ^bUi5HsyG

Đường về: mỗi tầng lưu cache theo TTL.
Lần sau hỏi google.com → tầng gần nhất
trả ngay, không phải hỏi lại root/TLD. ^LJ5PXhDJ

%%
## Drawing
```json
{
	"type": "excalidraw",
	"version": 2,
	"source": "https://github.com/zsviczian/obsidian-excalidraw-plugin/releases/tag/2.28.1",
	"elements": [
		{
			"id": "TYx5RR3L",
			"type": "rectangle",
			"x": -1250,
			"y": 2533,
			"width": 4060,
			"height": 2360,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b01",
			"roundness": {
				"type": 3
			},
			"seed": 362328806,
			"version": 1,
			"versionNonce": 1778252344,
			"isDeleted": false,
			"boundElements": [
				{
					"id": "IHPBfJfq",
					"type": "arrow"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "K1EN7fuf",
			"type": "line",
			"x": -1000,
			"y": 2702,
			"width": 0,
			"height": 13,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b02",
			"roundness": null,
			"seed": 1870202014,
			"version": 1,
			"versionNonce": 385463154,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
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
					13
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "v2H4f1rz",
			"type": "line",
			"x": -1000,
			"y": 2827,
			"width": 0,
			"height": 1791,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b03",
			"roundness": null,
			"seed": 2100223390,
			"version": 1,
			"versionNonce": 834768719,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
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
					1791
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "9lFup7BN",
			"type": "line",
			"x": -1000,
			"y": 4695,
			"width": 0,
			"height": 14,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b04",
			"roundness": null,
			"seed": 797376876,
			"version": 1,
			"versionNonce": 801262391,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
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
					14
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "BFMkOHCd",
			"type": "line",
			"x": -1000,
			"y": 4821,
			"width": 0,
			"height": 32,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b05",
			"roundness": null,
			"seed": 664897085,
			"version": 1,
			"versionNonce": 1592914313,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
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
					32
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "GUExoizX",
			"type": "line",
			"x": -530,
			"y": 2702,
			"width": 0,
			"height": 209,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b06",
			"roundness": null,
			"seed": 888790495,
			"version": 1,
			"versionNonce": 678742875,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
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
					209
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "UFHhempJ",
			"type": "line",
			"x": -530,
			"y": 3023,
			"width": 0,
			"height": 1434,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b07",
			"roundness": null,
			"seed": 1273089563,
			"version": 1,
			"versionNonce": 493338762,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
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
					1434
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "ziZjEszy",
			"type": "line",
			"x": -530,
			"y": 4534,
			"width": 0,
			"height": 319,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b08",
			"roundness": null,
			"seed": 961402729,
			"version": 1,
			"versionNonce": 1746135149,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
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
					319
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "8tCsLVPf",
			"type": "line",
			"x": -60,
			"y": 2702,
			"width": 0,
			"height": 405,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b09",
			"roundness": null,
			"seed": 1929384998,
			"version": 1,
			"versionNonce": 67975534,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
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
					405
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "O1jU8RG6",
			"type": "line",
			"x": -60,
			"y": 3219,
			"width": 0,
			"height": 1077,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b0A",
			"roundness": null,
			"seed": 549873066,
			"version": 1,
			"versionNonce": 1770887776,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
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
					1077
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "J2nRNsX8",
			"type": "line",
			"x": -60,
			"y": 4373,
			"width": 0,
			"height": 480,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b0B",
			"roundness": null,
			"seed": 933478346,
			"version": 1,
			"versionNonce": 1935957619,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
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
					480
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "mgR9DuAo",
			"type": "line",
			"x": 710,
			"y": 2702,
			"width": 0,
			"height": 601,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b0C",
			"roundness": null,
			"seed": 955975893,
			"version": 1,
			"versionNonce": 714856834,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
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
					601
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "zmtUAaly",
			"type": "line",
			"x": 710,
			"y": 3415,
			"width": 0,
			"height": 720,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b0D",
			"roundness": null,
			"seed": 82044482,
			"version": 1,
			"versionNonce": 403654889,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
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
					720
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "lcOJofKJ",
			"type": "line",
			"x": 710,
			"y": 4212,
			"width": 0,
			"height": 641,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b0E",
			"roundness": null,
			"seed": 1628522944,
			"version": 1,
			"versionNonce": 1105375849,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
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
					641
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "pFPUka52",
			"type": "line",
			"x": 1310,
			"y": 2702,
			"width": 0,
			"height": 2151,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b0F",
			"roundness": null,
			"seed": 2023967998,
			"version": 1,
			"versionNonce": 1480079776,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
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
					2151
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "YdH0qQkw",
			"type": "line",
			"x": 1910,
			"y": 2702,
			"width": 0,
			"height": 2151,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b0G",
			"roundness": null,
			"seed": 1136470233,
			"version": 1,
			"versionNonce": 1605505449,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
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
					2151
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "SG5fW7nQ",
			"type": "line",
			"x": 2510,
			"y": 2702,
			"width": 0,
			"height": 1237,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b0H",
			"roundness": null,
			"seed": 1783855414,
			"version": 1,
			"versionNonce": 671884999,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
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
					1237
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "Ed0Ivqc3",
			"type": "line",
			"x": 2510,
			"y": 4051,
			"width": 0,
			"height": 802,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b0I",
			"roundness": null,
			"seed": 2065190246,
			"version": 1,
			"versionNonce": 1273526917,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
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
					802
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "nHMSjtrh",
			"type": "rectangle",
			"x": -965,
			"y": -119.5,
			"width": 657,
			"height": 61,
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
			"index": "b0J",
			"roundness": {
				"type": 3
			},
			"seed": 175259692,
			"version": 1,
			"versionNonce": 934387953,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "wOhRdEwW"
				},
				{
					"id": "qACacB4B",
					"type": "arrow"
				},
				{
					"id": "6HPwrsrf",
					"type": "arrow"
				},
				{
					"id": "xfqlwewM",
					"type": "arrow"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "wOhRdEwW",
			"type": "text",
			"x": -890.0721893310547,
			"y": -106.5,
			"width": 507.1443786621094,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0K",
			"roundness": null,
			"seed": 1008232162,
			"version": 1,
			"versionNonce": 926041930,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "1. DNS là gì? — danh bạ của Internet",
			"rawText": "1. DNS là gì? — danh bạ của Internet",
			"originalText": "1. DNS là gì? — danh bạ của Internet",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "nHMSjtrh",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "h0OFifre",
			"type": "rectangle",
			"x": -228,
			"y": -180,
			"width": 558,
			"height": 76,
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
			"index": "b0L",
			"roundness": {
				"type": 3
			},
			"seed": 1166118464,
			"version": 1,
			"versionNonce": 998313347,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "CSP5H1EP"
				},
				{
					"id": "qACacB4B",
					"type": "arrow"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "CSP5H1EP",
			"type": "text",
			"x": -223,
			"y": -167,
			"width": 469.4058837890625,
			"height": 50,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0M",
			"roundness": null,
			"seed": 1885664717,
			"version": 2,
			"versionNonce": 1588555019,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724337352,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Đổi tên miền → IP: google.com → 142.250.4.100\nNgười nhớ tên, máy cần IP để gửi packet",
			"rawText": "Đổi tên miền → IP: google.com → 142.250.4.100\nNgười nhớ tên, máy cần IP để gửi packet",
			"originalText": "Đổi tên miền → IP: google.com → 142.250.4.100\nNgười nhớ tên, máy cần IP để gửi packet",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "h0OFifre",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "JdLGgoUp",
			"type": "rectangle",
			"x": -228,
			"y": -74,
			"width": 429,
			"height": 76,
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
			"index": "b0N",
			"roundness": {
				"type": 3
			},
			"seed": 1907102748,
			"version": 1,
			"versionNonce": 1671198350,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "sogXRMdv"
				},
				{
					"id": "6HPwrsrf",
					"type": "arrow"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "sogXRMdv",
			"type": "text",
			"x": -223,
			"y": -61,
			"width": 352.3011474609375,
			"height": 50,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0O",
			"roundness": null,
			"seed": 1411130388,
			"version": 2,
			"versionNonce": 133403563,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724337352,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Port 53: truy vấn thường đi UDP,\nzone transfer / phản hồi lớn đi TCP",
			"rawText": "Port 53: truy vấn thường đi UDP,\nzone transfer / phản hồi lớn đi TCP",
			"originalText": "Port 53: truy vấn thường đi UDP,\nzone transfer / phản hồi lớn đi TCP",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "JdLGgoUp",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "qACacB4B",
			"type": "arrow",
			"x": -302,
			"y": -92.96878750000003,
			"width": 68.5,
			"height": 45.379965625,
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
			"index": "b0P",
			"roundness": {
				"type": 2
			},
			"seed": 132772323,
			"version": 2,
			"versionNonce": 1253507371,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724337338,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					68.5,
					-45.379965625
				]
			],
			"startBinding": {
				"elementId": "nHMSjtrh",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "h0OFifre",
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
			"id": "6HPwrsrf",
			"type": "arrow",
			"x": -302,
			"y": -85.01878750000002,
			"width": 68.5,
			"height": 45.382534375000034,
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
			"index": "b0Q",
			"roundness": {
				"type": 2
			},
			"seed": 268262446,
			"version": 2,
			"versionNonce": 305374155,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724337351,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					68.5,
					45.382534375000034
				]
			],
			"startBinding": {
				"elementId": "nHMSjtrh",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "JdLGgoUp",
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
			"id": "YbVpkMJr",
			"type": "rectangle",
			"x": -965,
			"y": 200.5,
			"width": 485,
			"height": 61,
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
			"index": "b0R",
			"roundness": {
				"type": 3
			},
			"seed": 2049684577,
			"version": 1,
			"versionNonce": 785245979,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "i1Ealh2b"
				},
				{
					"id": "NUR6Lwgv",
					"type": "arrow"
				},
				{
					"id": "lKaIxcXm",
					"type": "arrow"
				},
				{
					"id": "hIYVIWT6",
					"type": "arrow"
				},
				{
					"id": "5s0BKg6C",
					"type": "arrow"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "i1Ealh2b",
			"type": "text",
			"x": -911.7422180175781,
			"y": 213.5,
			"width": 378.48443603515625,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0S",
			"roundness": null,
			"seed": 187776134,
			"version": 1,
			"versionNonce": 1576655837,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "2. Tên miền — cây phân cấp",
			"rawText": "2. Tên miền — cây phân cấp",
			"originalText": "2. Tên miền — cây phân cấp",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "YbVpkMJr",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "dAzPkqGr",
			"type": "rectangle",
			"x": -228,
			"y": 62,
			"width": 540,
			"height": 101,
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
			"index": "b0T",
			"roundness": {
				"type": 3
			},
			"seed": 1168634404,
			"version": 1,
			"versionNonce": 1223847081,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "tuG2fonV"
				},
				{
					"id": "NUR6Lwgv",
					"type": "arrow"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "tuG2fonV",
			"type": "text",
			"x": -223,
			"y": 75,
			"width": 451.2397766113281,
			"height": 75,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0U",
			"roundness": null,
			"seed": 1636112183,
			"version": 2,
			"versionNonce": 1741351115,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724337355,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Đọc từ phải sang trái: www.google.com.\nroot (.) → TLD (com) → second-level (google)\n→ sub domain (www)",
			"rawText": "Đọc từ phải sang trái: www.google.com.\nroot (.) → TLD (com) → second-level (google)\n→ sub domain (www)",
			"originalText": "Đọc từ phải sang trái: www.google.com.\nroot (.) → TLD (com) → second-level (google)\n→ sub domain (www)",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "dAzPkqGr",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "vry7a1pI",
			"type": "rectangle",
			"x": -228,
			"y": 193,
			"width": 474,
			"height": 101,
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
			"index": "b0V",
			"roundness": {
				"type": 3
			},
			"seed": 1223213061,
			"version": 1,
			"versionNonce": 1002477384,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "0YyHxIGb"
				},
				{
					"id": "lKaIxcXm",
					"type": "arrow"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "0YyHxIGb",
			"type": "text",
			"x": -223,
			"y": 206,
			"width": 394.35760498046875,
			"height": 75,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0W",
			"roundness": null,
			"seed": 1453986499,
			"version": 2,
			"versionNonce": 531208043,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724337356,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Mỗi cấp chỉ biết cấp ngay dưới nó:\nroot biết .com, .com biết google.com\n→ không server nào phải giữ hết mọi tên",
			"rawText": "Mỗi cấp chỉ biết cấp ngay dưới nó:\nroot biết .com, .com biết google.com\n→ không server nào phải giữ hết mọi tên",
			"originalText": "Mỗi cấp chỉ biết cấp ngay dưới nó:\nroot biết .com, .com biết google.com\n→ không server nào phải giữ hết mọi tên",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "vry7a1pI",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "Oi7PZJSy",
			"type": "rectangle",
			"x": -228,
			"y": 324,
			"width": 487,
			"height": 76,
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
			"index": "b0X",
			"roundness": {
				"type": 3
			},
			"seed": 468722345,
			"version": 1,
			"versionNonce": 958633367,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "np2IuQ8u"
				},
				{
					"id": "hIYVIWT6",
					"type": "arrow"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "np2IuQ8u",
			"type": "text",
			"x": -223,
			"y": 337,
			"width": 407.1031494140625,
			"height": 50,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0Y",
			"roundness": null,
			"seed": 976381774,
			"version": 2,
			"versionNonce": 1358524939,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724337356,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Chỉ thuê second-level + TLD (google.com),\nsub domain bên dưới tự tạo tuỳ ý",
			"rawText": "Chỉ thuê second-level + TLD (google.com),\nsub domain bên dưới tự tạo tuỳ ý",
			"originalText": "Chỉ thuê second-level + TLD (google.com),\nsub domain bên dưới tự tạo tuỳ ý",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "Oi7PZJSy",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "NUR6Lwgv",
			"type": "arrow",
			"x": -474,
			"y": 228.18476666666663,
			"width": 240.5,
			"height": 113.08844444444443,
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
			"index": "b0Z",
			"roundness": {
				"type": 2
			},
			"seed": 104715342,
			"version": 2,
			"versionNonce": 1329194571,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724337353,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					240.5,
					-113.08844444444443
				]
			],
			"startBinding": {
				"elementId": "YbVpkMJr",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "dAzPkqGr",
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
			"id": "lKaIxcXm",
			"type": "arrow",
			"x": -474,
			"y": 231.30381428571425,
			"width": 240.5,
			"height": 11.933380952380986,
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
			"index": "b0a",
			"roundness": {
				"type": 2
			},
			"seed": 1751405613,
			"version": 2,
			"versionNonce": 190637291,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724337354,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					240.5,
					11.933380952380986
				]
			],
			"startBinding": {
				"elementId": "YbVpkMJr",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "vry7a1pI",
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
			"id": "hIYVIWT6",
			"type": "arrow",
			"x": -474,
			"y": 234.12518333333335,
			"width": 240.5,
			"height": 125.0232569444444,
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
			"index": "b0b",
			"roundness": {
				"type": 2
			},
			"seed": 401044623,
			"version": 2,
			"versionNonce": 1407651723,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724337354,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					240.5,
					125.0232569444444
				]
			],
			"startBinding": {
				"elementId": "YbVpkMJr",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "Oi7PZJSy",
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
			"id": "xMdWCDgS",
			"type": "rectangle",
			"x": -965,
			"y": 626.5,
			"width": 427,
			"height": 61,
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
			"index": "b0c",
			"roundness": {
				"type": 3
			},
			"seed": 151008478,
			"version": 1,
			"versionNonce": 1754764424,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "dvkuy1C5"
				},
				{
					"id": "VerPUSd4",
					"type": "arrow"
				},
				{
					"id": "RjbqKyoo",
					"type": "arrow"
				},
				{
					"id": "0mdZlBrl",
					"type": "arrow"
				},
				{
					"id": "RfzHK5Cj",
					"type": "arrow"
				},
				{
					"id": "e56yzdFB",
					"type": "arrow"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "dvkuy1C5",
			"type": "text",
			"x": -902.4500732421875,
			"y": 639.5,
			"width": 301.900146484375,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0d",
			"roundness": null,
			"seed": 1653786400,
			"version": 1,
			"versionNonce": 506794006,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "3. Các loại DNS server",
			"rawText": "3. Các loại DNS server",
			"originalText": "3. Các loại DNS server",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "xMdWCDgS",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "wYznXB2s",
			"type": "rectangle",
			"x": -228,
			"y": 460,
			"width": 599,
			"height": 76,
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
			"index": "b0e",
			"roundness": {
				"type": 3
			},
			"seed": 1949447088,
			"version": 1,
			"versionNonce": 935186494,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "LQp1cwMJ"
				},
				{
					"id": "VerPUSd4",
					"type": "arrow"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "LQp1cwMJ",
			"type": "text",
			"x": -223,
			"y": 473,
			"width": 478.4809875488281,
			"height": 50,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0f",
			"roundness": null,
			"seed": 1767496395,
			"version": 2,
			"versionNonce": 1846357451,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724337363,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Recursive resolver: hỏi hộ client tới khi có đáp án\nVD: DNS của ISP (FPT, Viettel), 8.8.8.8, 1.1.1.1",
			"rawText": "Recursive resolver: hỏi hộ client tới khi có đáp án\nVD: DNS của ISP (FPT, Viettel), 8.8.8.8, 1.1.1.1",
			"originalText": "Recursive resolver: hỏi hộ client tới khi có đáp án\nVD: DNS của ISP (FPT, Viettel), 8.8.8.8, 1.1.1.1",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "wYznXB2s",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "fy7pmxQr",
			"type": "rectangle",
			"x": -228,
			"y": 566,
			"width": 521,
			"height": 76,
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
			"index": "b0g",
			"roundness": {
				"type": 3
			},
			"seed": 76987129,
			"version": 1,
			"versionNonce": 443489935,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "fDkdmk1B"
				},
				{
					"id": "RjbqKyoo",
					"type": "arrow"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "fDkdmk1B",
			"type": "text",
			"x": -223,
			"y": 579,
			"width": 444.16278076171875,
			"height": 50,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0h",
			"roundness": null,
			"seed": 7877595,
			"version": 2,
			"versionNonce": 257637483,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724337364,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Root server: 13 cụm (a → m.root-servers.net)\nchỉ trả lời: \"hỏi server TLD này\"",
			"rawText": "Root server: 13 cụm (a → m.root-servers.net)\nchỉ trả lời: \"hỏi server TLD này\"",
			"originalText": "Root server: 13 cụm (a → m.root-servers.net)\nchỉ trả lời: \"hỏi server TLD này\"",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "fy7pmxQr",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "ksFQOq5H",
			"type": "rectangle",
			"x": -228,
			"y": 672,
			"width": 452,
			"height": 76,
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
			"index": "b0i",
			"roundness": {
				"type": 3
			},
			"seed": 1607461745,
			"version": 1,
			"versionNonce": 560619485,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "ewSfhIhi"
				},
				{
					"id": "0mdZlBrl",
					"type": "arrow"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "ewSfhIhi",
			"type": "text",
			"x": -223,
			"y": 685,
			"width": 344.5828552246094,
			"height": 50,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0j",
			"roundness": null,
			"seed": 384386344,
			"version": 2,
			"versionNonce": 86931211,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724337364,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "TLD server: quản lý .com, .vn, .org...\nchỉ trả lời: \"hỏi authoritative này\"",
			"rawText": "TLD server: quản lý .com, .vn, .org...\nchỉ trả lời: \"hỏi authoritative này\"",
			"originalText": "TLD server: quản lý .com, .vn, .org...\nchỉ trả lời: \"hỏi authoritative này\"",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "ksFQOq5H",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "B2C4AJ7i",
			"type": "rectangle",
			"x": -228,
			"y": 778,
			"width": 570,
			"height": 76,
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
			"index": "b0k",
			"roundness": {
				"type": 3
			},
			"seed": 2122486404,
			"version": 1,
			"versionNonce": 132299389,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "llBOs2m1"
				},
				{
					"id": "RfzHK5Cj",
					"type": "arrow"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "llBOs2m1",
			"type": "text",
			"x": -223,
			"y": 791,
			"width": 483.77752685546875,
			"height": 50,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0l",
			"roundness": null,
			"seed": 1964126122,
			"version": 2,
			"versionNonce": 1577147819,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724337365,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Authoritative server: giữ bản ghi thật của domain\nVD: ns1.google.com — nguồn sự thật cuối cùng",
			"rawText": "Authoritative server: giữ bản ghi thật của domain\nVD: ns1.google.com — nguồn sự thật cuối cùng",
			"originalText": "Authoritative server: giữ bản ghi thật của domain\nVD: ns1.google.com — nguồn sự thật cuối cùng",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "B2C4AJ7i",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "VerPUSd4",
			"type": "arrow",
			"x": -532,
			"y": 653.9287096774193,
			"width": 298.5,
			"height": 153.100168548387,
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
			"index": "b0m",
			"roundness": {
				"type": 2
			},
			"seed": 1241814020,
			"version": 2,
			"versionNonce": 213186731,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724337361,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					298.5,
					-153.100168548387
				]
			],
			"startBinding": {
				"elementId": "xMdWCDgS",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "wYznXB2s",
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
			"id": "RjbqKyoo",
			"type": "arrow",
			"x": -532,
			"y": 655.980322580645,
			"width": 298.5,
			"height": 51.03242661290301,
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
			"index": "b0n",
			"roundness": {
				"type": 2
			},
			"seed": 1940563942,
			"version": 2,
			"versionNonce": 1619438411,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724337362,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					298.5,
					-51.03242661290301
				]
			],
			"startBinding": {
				"elementId": "xMdWCDgS",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "fy7pmxQr",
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
			"id": "0mdZlBrl",
			"type": "arrow",
			"x": -532,
			"y": 658.0319354838708,
			"width": 298.5,
			"height": 51.035315322580914,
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
			"index": "b0o",
			"roundness": {
				"type": 2
			},
			"seed": 1094144429,
			"version": 2,
			"versionNonce": 1086917099,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724337362,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					298.5,
					51.035315322580914
				]
			],
			"startBinding": {
				"elementId": "xMdWCDgS",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "ksFQOq5H",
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
			"id": "RfzHK5Cj",
			"type": "arrow",
			"x": -532,
			"y": 660.0835483870967,
			"width": 298.5,
			"height": 153.1030572580646,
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
			"index": "b0p",
			"roundness": {
				"type": 2
			},
			"seed": 310705341,
			"version": 2,
			"versionNonce": 847680651,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724337363,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					298.5,
					153.1030572580646
				]
			],
			"startBinding": {
				"elementId": "xMdWCDgS",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "B2C4AJ7i",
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
			"id": "iV5o8unX",
			"type": "rectangle",
			"x": -965,
			"y": 1281,
			"width": 617,
			"height": 61,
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
			"index": "b0q",
			"roundness": {
				"type": 3
			},
			"seed": 1398917988,
			"version": 1,
			"versionNonce": 1399818080,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "mEEWtl02"
				},
				{
					"id": "3Vjf8o9R",
					"type": "arrow"
				},
				{
					"id": "iumGYXKn",
					"type": "arrow"
				},
				{
					"id": "NDUvOsfc",
					"type": "arrow"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "mEEWtl02",
			"type": "text",
			"x": -901.9241943359375,
			"y": 1294,
			"width": 490.848388671875,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0r",
			"roundness": null,
			"seed": 891856226,
			"version": 1,
			"versionNonce": 758448879,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "4. Bản ghi DNS (Record) quan trọng",
			"rawText": "4. Bản ghi DNS (Record) quan trọng",
			"originalText": "4. Bản ghi DNS (Record) quan trọng",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "iV5o8unX",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "gb0GBkzr",
			"type": "rectangle",
			"x": -228,
			"y": 914,
			"width": 587,
			"height": 101,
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
			"index": "b0s",
			"roundness": {
				"type": 3
			},
			"seed": 1917634180,
			"version": 1,
			"versionNonce": 1092782293,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "cjmCNSXz"
				},
				{
					"id": "3Vjf8o9R",
					"type": "arrow"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "cjmCNSXz",
			"type": "text",
			"x": -223,
			"y": 927,
			"width": 477.4997863769531,
			"height": 75,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0t",
			"roundness": null,
			"seed": 796488170,
			"version": 2,
			"versionNonce": 787197995,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724337379,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Mỗi bản ghi = tên + TTL + loại + giá trị\nVD (dig): google.com.  300  IN  A  142.250.4.100\n(IN = Internet, gần như luôn là IN)",
			"rawText": "Mỗi bản ghi = tên + TTL + loại + giá trị\nVD (dig): google.com.  300  IN  A  142.250.4.100\n(IN = Internet, gần như luôn là IN)",
			"originalText": "Mỗi bản ghi = tên + TTL + loại + giá trị\nVD (dig): google.com.  300  IN  A  142.250.4.100\n(IN = Internet, gần như luôn là IN)",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "gb0GBkzr",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "odmY2gWL",
			"type": "rectangle",
			"x": -228,
			"y": 1045,
			"width": 128,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#a5d8ff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"g68WKZQN"
			],
			"frameId": null,
			"index": "b0u",
			"roundness": null,
			"seed": 970292229,
			"version": 1,
			"versionNonce": 74902358,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "JoYeJGdh"
				},
				{
					"id": "iumGYXKn",
					"type": "arrow"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "JoYeJGdh",
			"type": "text",
			"x": -191.20411682128906,
			"y": 1058,
			"width": 54.408233642578125,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"g68WKZQN"
			],
			"frameId": null,
			"index": "b0v",
			"roundness": null,
			"seed": 1913398292,
			"version": 1,
			"versionNonce": 93228389,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Loại",
			"rawText": "Loại",
			"originalText": "Loại",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "odmY2gWL",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "FM7bZftw",
			"type": "rectangle",
			"x": -100,
			"y": 1045,
			"width": 446,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#a5d8ff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"g68WKZQN"
			],
			"frameId": null,
			"index": "b0w",
			"roundness": null,
			"seed": 910047760,
			"version": 1,
			"versionNonce": 1811184509,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "abqA5ZJ8"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "abqA5ZJ8",
			"type": "text",
			"x": 74.9520263671875,
			"y": 1058,
			"width": 96.095947265625,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"g68WKZQN"
			],
			"frameId": null,
			"index": "b0x",
			"roundness": null,
			"seed": 1753069326,
			"version": 1,
			"versionNonce": 1932402894,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Ý nghĩa",
			"rawText": "Ý nghĩa",
			"originalText": "Ý nghĩa",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "FM7bZftw",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "1OMVtrdA",
			"type": "rectangle",
			"x": 346,
			"y": 1045,
			"width": 393,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#a5d8ff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"g68WKZQN"
			],
			"frameId": null,
			"index": "b0y",
			"roundness": null,
			"seed": 1336122084,
			"version": 1,
			"versionNonce": 1260841994,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "ARpjWjWZ"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "ARpjWjWZ",
			"type": "text",
			"x": 508.9398880004883,
			"y": 1058,
			"width": 67.12022399902344,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"g68WKZQN"
			],
			"frameId": null,
			"index": "b0z",
			"roundness": null,
			"seed": 1034609473,
			"version": 1,
			"versionNonce": 329841211,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Ví dụ",
			"rawText": "Ví dụ",
			"originalText": "Ví dụ",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "1OMVtrdA",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "smCqBXQJ",
			"type": "rectangle",
			"x": -228,
			"y": 1106,
			"width": 128,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffec99",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"g68WKZQN"
			],
			"frameId": null,
			"index": "b10",
			"roundness": null,
			"seed": 746501172,
			"version": 1,
			"versionNonce": 708158756,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "YziRRHRJ"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "YziRRHRJ",
			"type": "text",
			"x": -173.46399688720703,
			"y": 1119,
			"width": 18.927993774414062,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"g68WKZQN"
			],
			"frameId": null,
			"index": "b11",
			"roundness": null,
			"seed": 1676538278,
			"version": 1,
			"versionNonce": 866826119,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "A",
			"rawText": "A",
			"originalText": "A",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "smCqBXQJ",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "I5VTA9Kq",
			"type": "rectangle",
			"x": -100,
			"y": 1106,
			"width": 446,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffffff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"g68WKZQN"
			],
			"frameId": null,
			"index": "b12",
			"roundness": null,
			"seed": 1031812601,
			"version": 1,
			"versionNonce": 1595146347,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "mDfgXJtc"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "mDfgXJtc",
			"type": "text",
			"x": -95,
			"y": 1124,
			"width": 120.53996276855469,
			"height": 25,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"g68WKZQN"
			],
			"frameId": null,
			"index": "b13",
			"roundness": null,
			"seed": 437155578,
			"version": 2,
			"versionNonce": 167408331,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724337386,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Tên → IPv4",
			"rawText": "Tên → IPv4",
			"originalText": "Tên → IPv4",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "I5VTA9Kq",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "HZ0P4Fkv",
			"type": "rectangle",
			"x": 346,
			"y": 1106,
			"width": 393,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffffff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"g68WKZQN"
			],
			"frameId": null,
			"index": "b14",
			"roundness": null,
			"seed": 1647570838,
			"version": 1,
			"versionNonce": 714938709,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "MdjYzjT8"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "MdjYzjT8",
			"type": "text",
			"x": 351,
			"y": 1124,
			"width": 269.15985107421875,
			"height": 25,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"g68WKZQN"
			],
			"frameId": null,
			"index": "b15",
			"roundness": null,
			"seed": 1382096142,
			"version": 2,
			"versionNonce": 660070763,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724337386,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "example.com → 203.0.113.10",
			"rawText": "example.com → 203.0.113.10",
			"originalText": "example.com → 203.0.113.10",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "HZ0P4Fkv",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "8Cr0UEFj",
			"type": "rectangle",
			"x": -228,
			"y": 1167,
			"width": 128,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffec99",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"g68WKZQN"
			],
			"frameId": null,
			"index": "b16",
			"roundness": null,
			"seed": 2125064569,
			"version": 1,
			"versionNonce": 321475915,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "bO3s3e6O"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "bO3s3e6O",
			"type": "text",
			"x": -201.85598754882812,
			"y": 1180,
			"width": 75.71197509765625,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"g68WKZQN"
			],
			"frameId": null,
			"index": "b17",
			"roundness": null,
			"seed": 1961534498,
			"version": 1,
			"versionNonce": 1115677783,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "AAAA",
			"rawText": "AAAA",
			"originalText": "AAAA",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "8Cr0UEFj",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "KJN5gYM6",
			"type": "rectangle",
			"x": -100,
			"y": 1167,
			"width": 446,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffffff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"g68WKZQN"
			],
			"frameId": null,
			"index": "b18",
			"roundness": null,
			"seed": 1826319109,
			"version": 1,
			"versionNonce": 591955056,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "fuYRV4iR"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "fuYRV4iR",
			"type": "text",
			"x": -95,
			"y": 1185,
			"width": 122.23995971679688,
			"height": 25,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"g68WKZQN"
			],
			"frameId": null,
			"index": "b19",
			"roundness": null,
			"seed": 403558138,
			"version": 2,
			"versionNonce": 542014475,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724337386,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Tên → IPv6",
			"rawText": "Tên → IPv6",
			"originalText": "Tên → IPv6",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "KJN5gYM6",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "6BfzmjvK",
			"type": "rectangle",
			"x": 346,
			"y": 1167,
			"width": 393,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffffff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"g68WKZQN"
			],
			"frameId": null,
			"index": "b1A",
			"roundness": null,
			"seed": 1178372196,
			"version": 1,
			"versionNonce": 1887924039,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "VQflQmuE"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "VQflQmuE",
			"type": "text",
			"x": 351,
			"y": 1185,
			"width": 272.41986083984375,
			"height": 25,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"g68WKZQN"
			],
			"frameId": null,
			"index": "b1B",
			"roundness": null,
			"seed": 618537116,
			"version": 2,
			"versionNonce": 14205611,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724337386,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "example.com → 2001:db8::10",
			"rawText": "example.com → 2001:db8::10",
			"originalText": "example.com → 2001:db8::10",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "6BfzmjvK",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "hk2kamyO",
			"type": "rectangle",
			"x": -228,
			"y": 1228,
			"width": 128,
			"height": 101,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffec99",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"g68WKZQN"
			],
			"frameId": null,
			"index": "b1C",
			"roundness": null,
			"seed": 1201202535,
			"version": 1,
			"versionNonce": 273002901,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "YZ3H0MRf"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "YZ3H0MRf",
			"type": "text",
			"x": -210.61998748779297,
			"y": 1261,
			"width": 93.23997497558594,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"g68WKZQN"
			],
			"frameId": null,
			"index": "b1D",
			"roundness": null,
			"seed": 1669604573,
			"version": 1,
			"versionNonce": 484388087,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "CNAME",
			"rawText": "CNAME",
			"originalText": "CNAME",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "hk2kamyO",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "nOvqJfET",
			"type": "rectangle",
			"x": -100,
			"y": 1228,
			"width": 446,
			"height": 101,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffffff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"g68WKZQN"
			],
			"frameId": null,
			"index": "b1E",
			"roundness": null,
			"seed": 498359162,
			"version": 1,
			"versionNonce": 1875101108,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "fziRSL4M"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "fziRSL4M",
			"type": "text",
			"x": -95,
			"y": 1241,
			"width": 311.02203369140625,
			"height": 75,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"g68WKZQN"
			],
			"frameId": null,
			"index": "b1F",
			"roundness": null,
			"seed": 1839182863,
			"version": 2,
			"versionNonce": 1906390347,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724337386,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Bí danh: tên → tên khác\n(không đặt được ở example.com,\nchỉ ở sub domain như www)",
			"rawText": "Bí danh: tên → tên khác\n(không đặt được ở example.com,\nchỉ ở sub domain như www)",
			"originalText": "Bí danh: tên → tên khác\n(không đặt được ở example.com,\nchỉ ở sub domain như www)",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "nOvqJfET",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "ygQwR8fb",
			"type": "rectangle",
			"x": 346,
			"y": 1228,
			"width": 393,
			"height": 101,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffffff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"g68WKZQN"
			],
			"frameId": null,
			"index": "b1G",
			"roundness": null,
			"seed": 1318774125,
			"version": 1,
			"versionNonce": 1678578212,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "8Cxghjzc"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "8Cxghjzc",
			"type": "text",
			"x": 351,
			"y": 1266,
			"width": 311.73980712890625,
			"height": 25,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"g68WKZQN"
			],
			"frameId": null,
			"index": "b1H",
			"roundness": null,
			"seed": 1466658058,
			"version": 2,
			"versionNonce": 570577899,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724337386,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "www.example.com → example.com",
			"rawText": "www.example.com → example.com",
			"originalText": "www.example.com → example.com",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "ygQwR8fb",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "vVvkoGhd",
			"type": "rectangle",
			"x": -228,
			"y": 1329,
			"width": 128,
			"height": 76,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffec99",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"g68WKZQN"
			],
			"frameId": null,
			"index": "b1I",
			"roundness": null,
			"seed": 1218055008,
			"version": 1,
			"versionNonce": 1208609913,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "JaYn6IGU"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "JaYn6IGU",
			"type": "text",
			"x": -183.51599884033203,
			"y": 1349.5,
			"width": 39.03199768066406,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"g68WKZQN"
			],
			"frameId": null,
			"index": "b1J",
			"roundness": null,
			"seed": 1058931250,
			"version": 1,
			"versionNonce": 1381725070,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "MX",
			"rawText": "MX",
			"originalText": "MX",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "vVvkoGhd",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "xzvmBXkO",
			"type": "rectangle",
			"x": -100,
			"y": 1329,
			"width": 446,
			"height": 76,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffffff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"g68WKZQN"
			],
			"frameId": null,
			"index": "b1K",
			"roundness": null,
			"seed": 518827671,
			"version": 1,
			"versionNonce": 1002335095,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "jGpC35yv"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "jGpC35yv",
			"type": "text",
			"x": -95,
			"y": 1342,
			"width": 310.20587158203125,
			"height": 50,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"g68WKZQN"
			],
			"frameId": null,
			"index": "b1L",
			"roundness": null,
			"seed": 2140229618,
			"version": 2,
			"versionNonce": 1913036427,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724337387,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Mail server nhận mail của domain\n(priority: số nhỏ được ưu tiên)",
			"rawText": "Mail server nhận mail của domain\n(priority: số nhỏ được ưu tiên)",
			"originalText": "Mail server nhận mail của domain\n(priority: số nhỏ được ưu tiên)",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "xzvmBXkO",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "W9bEZ3QD",
			"type": "rectangle",
			"x": 346,
			"y": 1329,
			"width": 393,
			"height": 76,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffffff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"g68WKZQN"
			],
			"frameId": null,
			"index": "b1M",
			"roundness": null,
			"seed": 1302995414,
			"version": 1,
			"versionNonce": 998708451,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "XJH0ZasF"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "XJH0ZasF",
			"type": "text",
			"x": 351,
			"y": 1354.5,
			"width": 332.9398193359375,
			"height": 25,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"g68WKZQN"
			],
			"frameId": null,
			"index": "b1N",
			"roundness": null,
			"seed": 1268743223,
			"version": 2,
			"versionNonce": 1550357803,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724337387,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "example.com → 10 mail.example.com",
			"rawText": "example.com → 10 mail.example.com",
			"originalText": "example.com → 10 mail.example.com",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "W9bEZ3QD",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "VZYeaYeZ",
			"type": "rectangle",
			"x": -228,
			"y": 1405,
			"width": 128,
			"height": 76,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffec99",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"g68WKZQN"
			],
			"frameId": null,
			"index": "b1O",
			"roundness": null,
			"seed": 929701499,
			"version": 1,
			"versionNonce": 287027238,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "YGq1pKfJ"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "YGq1pKfJ",
			"type": "text",
			"x": -181.55599975585938,
			"y": 1425.5,
			"width": 35.11199951171875,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"g68WKZQN"
			],
			"frameId": null,
			"index": "b1P",
			"roundness": null,
			"seed": 355178625,
			"version": 1,
			"versionNonce": 1523475895,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "NS",
			"rawText": "NS",
			"originalText": "NS",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "VZYeaYeZ",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "pe4WECqA",
			"type": "rectangle",
			"x": -100,
			"y": 1405,
			"width": 446,
			"height": 76,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffffff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"g68WKZQN"
			],
			"frameId": null,
			"index": "b1Q",
			"roundness": null,
			"seed": 867422664,
			"version": 1,
			"versionNonce": 450964560,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "dGlkfB1h"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "dGlkfB1h",
			"type": "text",
			"x": -95,
			"y": 1418,
			"width": 381.7628173828125,
			"height": 50,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"g68WKZQN"
			],
			"frameId": null,
			"index": "b1R",
			"roundness": null,
			"seed": 940818211,
			"version": 2,
			"versionNonce": 546486219,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724337387,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Authoritative server của domain\n(hoặc giao sub domain cho server khác)",
			"rawText": "Authoritative server của domain\n(hoặc giao sub domain cho server khác)",
			"originalText": "Authoritative server của domain\n(hoặc giao sub domain cho server khác)",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "pe4WECqA",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "64dQSOGd",
			"type": "rectangle",
			"x": 346,
			"y": 1405,
			"width": 393,
			"height": 76,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffffff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"g68WKZQN"
			],
			"frameId": null,
			"index": "b1S",
			"roundness": null,
			"seed": 1570114776,
			"version": 1,
			"versionNonce": 846914727,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "T6lWDZ7m"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "T6lWDZ7m",
			"type": "text",
			"x": 351,
			"y": 1430.5,
			"width": 298.87982177734375,
			"height": 25,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"g68WKZQN"
			],
			"frameId": null,
			"index": "b1T",
			"roundness": null,
			"seed": 54632303,
			"version": 2,
			"versionNonce": 748652139,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724337387,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "example.com → ns1.example.com",
			"rawText": "example.com → ns1.example.com",
			"originalText": "example.com → ns1.example.com",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "64dQSOGd",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "JGkShJcB",
			"type": "rectangle",
			"x": -228,
			"y": 1481,
			"width": 128,
			"height": 76,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffec99",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"g68WKZQN"
			],
			"frameId": null,
			"index": "b1U",
			"roundness": null,
			"seed": 1305457638,
			"version": 1,
			"versionNonce": 2067079525,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "ioRHEYUJ"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "ioRHEYUJ",
			"type": "text",
			"x": -196.7879867553711,
			"y": 1501.5,
			"width": 65.57597351074219,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"g68WKZQN"
			],
			"frameId": null,
			"index": "b1V",
			"roundness": null,
			"seed": 612886837,
			"version": 1,
			"versionNonce": 443773781,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "TXT",
			"rawText": "TXT",
			"originalText": "TXT",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "JGkShJcB",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "PeEk9bgg",
			"type": "rectangle",
			"x": -100,
			"y": 1481,
			"width": 446,
			"height": 76,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffffff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"g68WKZQN"
			],
			"frameId": null,
			"index": "b1W",
			"roundness": null,
			"seed": 552813378,
			"version": 1,
			"versionNonce": 1774353684,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "gkwHkpRN"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "gkwHkpRN",
			"type": "text",
			"x": -95,
			"y": 1494,
			"width": 299.4689636230469,
			"height": 50,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"g68WKZQN"
			],
			"frameId": null,
			"index": "b1X",
			"roundness": null,
			"seed": 869328921,
			"version": 2,
			"versionNonce": 1197048075,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724337387,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Text tự do: xác minh domain,\nSPF/DKIM chống giả mạo email",
			"rawText": "Text tự do: xác minh domain,\nSPF/DKIM chống giả mạo email",
			"originalText": "Text tự do: xác minh domain,\nSPF/DKIM chống giả mạo email",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "PeEk9bgg",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "gYM4Crgl",
			"type": "rectangle",
			"x": 346,
			"y": 1481,
			"width": 393,
			"height": 76,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffffff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"g68WKZQN"
			],
			"frameId": null,
			"index": "b1Y",
			"roundness": null,
			"seed": 968754280,
			"version": 1,
			"versionNonce": 2082805783,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "dBPowA6g"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "dBPowA6g",
			"type": "text",
			"x": 351,
			"y": 1506.5,
			"width": 249.39987182617188,
			"height": 25,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"g68WKZQN"
			],
			"frameId": null,
			"index": "b1Z",
			"roundness": null,
			"seed": 498454096,
			"version": 2,
			"versionNonce": 2050697131,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724337387,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "example.com → \"v=spf1 ...\"",
			"rawText": "example.com → \"v=spf1 ...\"",
			"originalText": "example.com → \"v=spf1 ...\"",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "gYM4Crgl",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "JZbtTIOe",
			"type": "rectangle",
			"x": -228,
			"y": 1557,
			"width": 128,
			"height": 76,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffec99",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"g68WKZQN"
			],
			"frameId": null,
			"index": "b1a",
			"roundness": null,
			"seed": 504461694,
			"version": 1,
			"versionNonce": 1625679746,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "s7ivULUV"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "s7ivULUV",
			"type": "text",
			"x": -196.07398223876953,
			"y": 1577.5,
			"width": 64.14796447753906,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"g68WKZQN"
			],
			"frameId": null,
			"index": "b1b",
			"roundness": null,
			"seed": 556665161,
			"version": 1,
			"versionNonce": 270549307,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "PTR",
			"rawText": "PTR",
			"originalText": "PTR",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "JZbtTIOe",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "7Z2KNdAS",
			"type": "rectangle",
			"x": -100,
			"y": 1557,
			"width": 446,
			"height": 76,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffffff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"g68WKZQN"
			],
			"frameId": null,
			"index": "b1c",
			"roundness": null,
			"seed": 746577173,
			"version": 1,
			"versionNonce": 1246025088,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "71mmX4iy"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "71mmX4iy",
			"type": "text",
			"x": -95,
			"y": 1570,
			"width": 224.67906188964844,
			"height": 50,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"g68WKZQN"
			],
			"frameId": null,
			"index": "b1d",
			"roundness": null,
			"seed": 1180239311,
			"version": 2,
			"versionNonce": 997128779,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724337387,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Ngược với A: IP → tên\n(reverse DNS)",
			"rawText": "Ngược với A: IP → tên\n(reverse DNS)",
			"originalText": "Ngược với A: IP → tên\n(reverse DNS)",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "7Z2KNdAS",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "ImKWZoar",
			"type": "rectangle",
			"x": 346,
			"y": 1557,
			"width": 393,
			"height": 76,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffffff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"g68WKZQN"
			],
			"frameId": null,
			"index": "b1e",
			"roundness": null,
			"seed": 971257773,
			"version": 1,
			"versionNonce": 398205423,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "CjOQiBfN"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "CjOQiBfN",
			"type": "text",
			"x": 351,
			"y": 1570,
			"width": 237.9798126220703,
			"height": 50,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"g68WKZQN"
			],
			"frameId": null,
			"index": "b1f",
			"roundness": null,
			"seed": 1904889431,
			"version": 2,
			"versionNonce": 1473214699,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724337387,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "10.113.0.203.in-addr.arpa\n→ example.com",
			"rawText": "10.113.0.203.in-addr.arpa\n→ example.com",
			"originalText": "10.113.0.203.in-addr.arpa\n→ example.com",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "ImKWZoar",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "zL7oz85A",
			"type": "rectangle",
			"x": -228,
			"y": 1633,
			"width": 128,
			"height": 76,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffec99",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"g68WKZQN"
			],
			"frameId": null,
			"index": "b1g",
			"roundness": null,
			"seed": 421654493,
			"version": 1,
			"versionNonce": 1388233109,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "Xzt6sTog"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "Xzt6sTog",
			"type": "text",
			"x": -192.90999603271484,
			"y": 1653.5,
			"width": 57.81999206542969,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"g68WKZQN"
			],
			"frameId": null,
			"index": "b1h",
			"roundness": null,
			"seed": 1789769718,
			"version": 1,
			"versionNonce": 1944180660,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "SOA",
			"rawText": "SOA",
			"originalText": "SOA",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "zL7oz85A",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "0ItLEqYY",
			"type": "rectangle",
			"x": -100,
			"y": 1633,
			"width": 446,
			"height": 76,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffffff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"g68WKZQN"
			],
			"frameId": null,
			"index": "b1i",
			"roundness": null,
			"seed": 109778696,
			"version": 1,
			"versionNonce": 88300129,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "yLvxBp62"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "yLvxBp62",
			"type": "text",
			"x": -95,
			"y": 1646,
			"width": 308.58282470703125,
			"height": 50,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"g68WKZQN"
			],
			"frameId": null,
			"index": "b1j",
			"roundness": null,
			"seed": 1724981940,
			"version": 2,
			"versionNonce": 484909963,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724337387,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Thông tin của zone: primary NS,\nemail admin, serial, các timer",
			"rawText": "Thông tin của zone: primary NS,\nemail admin, serial, các timer",
			"originalText": "Thông tin của zone: primary NS,\nemail admin, serial, các timer",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "0ItLEqYY",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "Ib8GON94",
			"type": "rectangle",
			"x": 346,
			"y": 1633,
			"width": 393,
			"height": 76,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffffff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"g68WKZQN"
			],
			"frameId": null,
			"index": "b1k",
			"roundness": null,
			"seed": 527203881,
			"version": 1,
			"versionNonce": 1350370679,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "uU34Flxl"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "uU34Flxl",
			"type": "text",
			"x": 351,
			"y": 1658.5,
			"width": 231.24288940429688,
			"height": 25,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"g68WKZQN"
			],
			"frameId": null,
			"index": "b1l",
			"roundness": null,
			"seed": 1035813162,
			"version": 2,
			"versionNonce": 1123056171,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724337387,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Mỗi zone có đúng 1 SOA",
			"rawText": "Mỗi zone có đúng 1 SOA",
			"originalText": "Mỗi zone có đúng 1 SOA",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "Ib8GON94",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "3Vjf8o9R",
			"type": "arrow",
			"x": -342.0538800770403,
			"y": 1294.311408816454,
			"width": 108.55388007704028,
			"height": 313.89732548312065,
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
			"index": "b1m",
			"roundness": {
				"type": 2
			},
			"seed": 442432908,
			"version": 2,
			"versionNonce": 1962831947,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724337366,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					108.55388007704028,
					-313.89732548312065
				]
			],
			"startBinding": {
				"elementId": "iV5o8unX",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "gb0GBkzr",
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
			"id": "iumGYXKn",
			"type": "arrow",
			"x": -342,
			"y": 1299.7061,
			"width": 108.50000000000003,
			"height": 213.38333333333344,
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
			"index": "b1n",
			"roundness": {
				"type": 2
			},
			"seed": 438563260,
			"version": 2,
			"versionNonce": 1543515883,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724337366,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					108.50000000000003,
					-213.38333333333344
				]
			],
			"startBinding": {
				"elementId": "iV5o8unX",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "odmY2gWL",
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
			"id": "GAkfMXSA",
			"type": "rectangle",
			"x": -965,
			"y": 2010.5,
			"width": 302,
			"height": 61,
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
			"index": "b1o",
			"roundness": {
				"type": 3
			},
			"seed": 1247934429,
			"version": 1,
			"versionNonce": 920999930,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "Hkr4CGQg"
				},
				{
					"id": "GyNWi8f9",
					"type": "arrow"
				},
				{
					"id": "zmRsIJsR",
					"type": "arrow"
				},
				{
					"id": "elDDDxIa",
					"type": "arrow"
				},
				{
					"id": "G05nQFwF",
					"type": "arrow"
				},
				{
					"id": "gaCpvPSd",
					"type": "arrow"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "Hkr4CGQg",
			"type": "text",
			"x": -924.3199615478516,
			"y": 2023.5,
			"width": 220.63992309570312,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b1p",
			"roundness": null,
			"seed": 1738638857,
			"version": 1,
			"versionNonce": 886206243,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "5. Cache & TTL",
			"rawText": "5. Cache & TTL",
			"originalText": "5. Cache & TTL",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "GAkfMXSA",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "KVGqkGgl",
			"type": "rectangle",
			"x": -228,
			"y": 1769,
			"width": 979,
			"height": 201,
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
			"index": "b1q",
			"roundness": {
				"type": 3
			},
			"seed": 1939717372,
			"version": 1,
			"versionNonce": 335807315,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "ciEkjjXb"
				},
				{
					"id": "GyNWi8f9",
					"type": "arrow"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "ciEkjjXb",
			"type": "text",
			"x": -223,
			"y": 1782,
			"width": 894.4993896484375,
			"height": 175,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 0.5,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b1r",
			"roundness": null,
			"seed": 150817253,
			"version": 70,
			"versionNonce": 1114086891,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724337401,
			"created": 1795723613055,
			"locked": false,
			"text": "Các tầng cache\n\n1. Browser cache — Chrome cache vài phút\n2. OS cache — nslookup, hosts file (/etc/hosts, C:\\Windows\\System32\\drivers\\etc\\hosts)\n3. Router cache — modem nhà cache cho cả LAN\n4. ISP DNS resolver cache — FPT, Viettel có server caching\n5. Authoritative server — nguồn sự thật cuối cùng",
			"rawText": "Các tầng cache\n\n1. Browser cache — Chrome cache vài phút\n2. OS cache — nslookup, hosts file (/etc/hosts, C:\\Windows\\System32\\drivers\\etc\\hosts)\n3. Router cache — modem nhà cache cho cả LAN\n4. ISP DNS resolver cache — FPT, Viettel có server caching\n5. Authoritative server — nguồn sự thật cuối cùng",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "KVGqkGgl",
			"originalText": "Các tầng cache\n\n1. Browser cache — Chrome cache vài phút\n2. OS cache — nslookup, hosts file (/etc/hosts, C:\\Windows\\System32\\drivers\\etc\\hosts)\n3. Router cache — modem nhà cache cho cả LAN\n4. ISP DNS resolver cache — FPT, Viettel có server caching\n5. Authoritative server — nguồn sự thật cuối cùng",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "FhRl3uoN",
			"type": "rectangle",
			"x": -228,
			"y": 2000,
			"width": 573,
			"height": 101,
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
			"index": "b1s",
			"roundness": {
				"type": 3
			},
			"seed": 1283810315,
			"version": 1,
			"versionNonce": 1685289828,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "PQFntXXQ"
				},
				{
					"id": "zmRsIJsR",
					"type": "arrow"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "PQFntXXQ",
			"type": "text",
			"x": -223,
			"y": 2013,
			"width": 473.90582275390625,
			"height": 75,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b1t",
			"roundness": null,
			"seed": 1462897333,
			"version": 2,
			"versionNonce": 724740235,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724337414,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "TTL (Time To Live): mỗi bản ghi kèm TTL (giây)\n→ được cache bao lâu rồi mới phải hỏi lại\nTTL ngắn: đổi IP nhanh — TTL dài: ít truy vấn",
			"rawText": "TTL (Time To Live): mỗi bản ghi kèm TTL (giây)\n→ được cache bao lâu rồi mới phải hỏi lại\nTTL ngắn: đổi IP nhanh — TTL dài: ít truy vấn",
			"originalText": "TTL (Time To Live): mỗi bản ghi kèm TTL (giây)\n→ được cache bao lâu rồi mới phải hỏi lại\nTTL ngắn: đổi IP nhanh — TTL dài: ít truy vấn",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "FhRl3uoN",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "boUrCNsm",
			"type": "rectangle",
			"x": -228,
			"y": 2131,
			"width": 560,
			"height": 76,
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
			"index": "b1u",
			"roundness": {
				"type": 3
			},
			"seed": 1878019320,
			"version": 1,
			"versionNonce": 2032605874,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "Ykzdcb4l"
				},
				{
					"id": "elDDDxIa",
					"type": "arrow"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "Ykzdcb4l",
			"type": "text",
			"x": -223,
			"y": 2144,
			"width": 477.05450439453125,
			"height": 50,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b1v",
			"roundness": null,
			"seed": 863536405,
			"version": 2,
			"versionNonce": 1736662827,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724337414,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Đổi IP mà nơi khác vẫn thấy IP cũ\n→ cache chưa hết TTL (gọi là DNS propagation)",
			"rawText": "Đổi IP mà nơi khác vẫn thấy IP cũ\n→ cache chưa hết TTL (gọi là DNS propagation)",
			"originalText": "Đổi IP mà nơi khác vẫn thấy IP cũ\n→ cache chưa hết TTL (gọi là DNS propagation)",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "boUrCNsm",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "35rcm5y4",
			"type": "rectangle",
			"x": -228,
			"y": 2237,
			"width": 531,
			"height": 76,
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
			"index": "b1w",
			"roundness": {
				"type": 3
			},
			"seed": 2039195077,
			"version": 1,
			"versionNonce": 368815423,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "QvRJTQdm"
				},
				{
					"id": "G05nQFwF",
					"type": "arrow"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "QvRJTQdm",
			"type": "text",
			"x": -223,
			"y": 2250,
			"width": 453.61962890625,
			"height": 50,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b1x",
			"roundness": null,
			"seed": 1652288801,
			"version": 2,
			"versionNonce": 1371816395,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724337417,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Windows: ipconfig /displaydns → xem cache OS\nipconfig /flushdns → xoá cache OS",
			"rawText": "Windows: ipconfig /displaydns → xem cache OS\nipconfig /flushdns → xoá cache OS",
			"originalText": "Windows: ipconfig /displaydns → xem cache OS\nipconfig /flushdns → xoá cache OS",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "35rcm5y4",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "GyNWi8f9",
			"type": "arrow",
			"x": -657,
			"y": 2038.640775862069,
			"width": 423.5,
			"height": 166.95246206896581,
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
			"index": "b1y",
			"roundness": {
				"type": 2
			},
			"seed": 465482569,
			"version": 2,
			"versionNonce": 383122635,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724337388,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					423.5,
					-166.95246206896581
				]
			],
			"startBinding": {
				"elementId": "GAkfMXSA",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "KVGqkGgl",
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
			"id": "zmRsIJsR",
			"type": "arrow",
			"x": -657,
			"y": 2041.137189655172,
			"width": 423.5,
			"height": 9.252744827586639,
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
			"index": "b1z",
			"roundness": {
				"type": 2
			},
			"seed": 1744118065,
			"version": 2,
			"versionNonce": 1681009515,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724337388,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					423.5,
					9.252744827586639
				]
			],
			"startBinding": {
				"elementId": "GAkfMXSA",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "FhRl3uoN",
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
			"id": "elDDDxIa",
			"type": "arrow",
			"x": -657,
			"y": 2042.7716379310345,
			"width": 423.5,
			"height": 124.61755229885011,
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
			"index": "b20",
			"roundness": {
				"type": 2
			},
			"seed": 13902155,
			"version": 2,
			"versionNonce": 525305355,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724337399,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					423.5,
					124.61755229885011
				]
			],
			"startBinding": {
				"elementId": "GAkfMXSA",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "boUrCNsm",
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
			"id": "G05nQFwF",
			"type": "arrow",
			"x": -657,
			"y": 2044.233706896552,
			"width": 423.5,
			"height": 227.81525344827537,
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
			"index": "b21",
			"roundness": {
				"type": 2
			},
			"seed": 2130249760,
			"version": 2,
			"versionNonce": 1328057515,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724337400,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					423.5,
					227.81525344827537
				]
			],
			"startBinding": {
				"elementId": "GAkfMXSA",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "35rcm5y4",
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
			"id": "4PCQ9QKq",
			"type": "rectangle",
			"x": -965,
			"y": 2373,
			"width": 605,
			"height": 61,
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
			"index": "b22",
			"roundness": {
				"type": 3
			},
			"seed": 382429358,
			"version": 1,
			"versionNonce": 1440527401,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "l1BaLLdQ"
				},
				{
					"id": "3XLMLswU",
					"type": "arrow"
				},
				{
					"id": "AXaMPXIL",
					"type": "arrow"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "l1BaLLdQ",
			"type": "text",
			"x": -903.2578735351562,
			"y": 2386,
			"width": 481.5157470703125,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b23",
			"roundness": null,
			"seed": 1905667807,
			"version": 1,
			"versionNonce": 2136419835,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "6. Quy trình lookup (gõ google.com)",
			"rawText": "6. Quy trình lookup (gõ google.com)",
			"originalText": "6. Quy trình lookup (gõ google.com)",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "4PCQ9QKq",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "bBjW5Lih",
			"type": "rectangle",
			"x": -1250,
			"y": 1121.75,
			"width": 170,
			"height": 71,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#a5d8ff",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b24",
			"roundness": {
				"type": 3
			},
			"seed": 2057291504,
			"version": 1,
			"versionNonce": 1334921186,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "GnTOG15C"
				},
				{
					"id": "xfqlwewM",
					"type": "arrow"
				},
				{
					"id": "5s0BKg6C",
					"type": "arrow"
				},
				{
					"id": "e56yzdFB",
					"type": "arrow"
				},
				{
					"id": "NDUvOsfc",
					"type": "arrow"
				},
				{
					"id": "gaCpvPSd",
					"type": "arrow"
				},
				{
					"id": "3XLMLswU",
					"type": "arrow"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "GnTOG15C",
			"type": "text",
			"x": -1201.6119918823242,
			"y": 1134.75,
			"width": 73.22398376464844,
			"height": 45,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b25",
			"roundness": null,
			"seed": 1445669195,
			"version": 1,
			"versionNonce": 615058159,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "DNS",
			"rawText": "DNS",
			"originalText": "DNS",
			"fontSize": 36,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "bBjW5Lih",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "xfqlwewM",
			"type": "arrow",
			"x": -1077.1170184293728,
			"y": 1125.9973879753545,
			"width": 109.51133934320217,
			"height": 1186.7397249662965,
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
			"seed": 1214317164,
			"version": 2,
			"versionNonce": 323154539,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724337352,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					109.51133934320217,
					-1186.7397249662965
				]
			],
			"startBinding": {
				"elementId": "bBjW5Lih",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "nHMSjtrh",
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
			"id": "5s0BKg6C",
			"type": "arrow",
			"x": -1076.31405422069,
			"y": 1127.5631327003086,
			"width": 107.9610810879874,
			"height": 869.5479745780247,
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
			"seed": 239335143,
			"version": 2,
			"versionNonce": 1796400683,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724337355,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					107.9610810879874,
					-869.5479745780247
				]
			],
			"startBinding": {
				"elementId": "bBjW5Lih",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "YbVpkMJr",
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
			"id": "e56yzdFB",
			"type": "arrow",
			"x": -1074.5149587669341,
			"y": 1133.3959109805628,
			"width": 104.36206684019317,
			"height": 453.97378691241465,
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
			"seed": 1303968648,
			"version": 2,
			"versionNonce": 897174315,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724337363,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					104.36206684019317,
					-453.97378691241465
				]
			],
			"startBinding": {
				"elementId": "bBjW5Lih",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "xMdWCDgS",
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
			"id": "NDUvOsfc",
			"type": "arrow",
			"x": -1074,
			"y": 1165.3048739130431,
			"width": 103,
			"height": 138.15345217391314,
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
			"index": "b29",
			"roundness": {
				"type": 2
			},
			"seed": 284296404,
			"version": 2,
			"versionNonce": 93395339,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724337379,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					103,
					138.15345217391314
				]
			],
			"startBinding": {
				"elementId": "bBjW5Lih",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "iV5o8unX",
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
			"id": "gaCpvPSd",
			"type": "arrow",
			"x": -1076.1775842006298,
			"y": 1186.634228928061,
			"width": 107.69356998860508,
			"height": 827.5942900009318,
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
			"index": "b2A",
			"roundness": {
				"type": 2
			},
			"seed": 1857523946,
			"version": 2,
			"versionNonce": 929546059,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724337401,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					107.69356998860508,
					827.5942900009318
				]
			],
			"startBinding": {
				"elementId": "bBjW5Lih",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "GAkfMXSA",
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
			"id": "3XLMLswU",
			"type": "arrow",
			"x": -1077.1181204026836,
			"y": 1188.5045493971224,
			"width": 109.51143301226227,
			"height": 1186.73931845368,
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
			"index": "b2B",
			"roundness": {
				"type": 2
			},
			"seed": 110881694,
			"version": 2,
			"versionNonce": 319803499,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724337419,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					109.51143301226227,
					1186.73931845368
				]
			],
			"startBinding": {
				"elementId": "bBjW5Lih",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "4PCQ9QKq",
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
			"id": "OoGvE3c1",
			"type": "rectangle",
			"x": 329.5,
			"y": 2373,
			"width": 901,
			"height": 61,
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
			"index": "b2C",
			"roundness": {
				"type": 3
			},
			"seed": 293783180,
			"version": 1,
			"versionNonce": 991169417,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "UVLgaH8d"
				},
				{
					"id": "AXaMPXIL",
					"type": "arrow"
				},
				{
					"id": "IHPBfJfq",
					"type": "arrow"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "UVLgaH8d",
			"type": "text",
			"x": 405.35797119140625,
			"y": 2386,
			"width": 749.2840576171875,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b2D",
			"roundness": null,
			"seed": 670590412,
			"version": 1,
			"versionNonce": 1341658027,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Quy trình DNS lookup — gõ google.com vào trình duyệt",
			"rawText": "Quy trình DNS lookup — gõ google.com vào trình duyệt",
			"originalText": "Quy trình DNS lookup — gõ google.com vào trình duyệt",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "OoGvE3c1",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "AXaMPXIL",
			"type": "arrow",
			"x": -354,
			"y": 2403.5061,
			"width": 677.5,
			"height": 0,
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
			"index": "b2E",
			"roundness": {
				"type": 2
			},
			"seed": 1496335295,
			"version": 2,
			"versionNonce": 1295026955,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724337419,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					677.5,
					0
				]
			],
			"startBinding": {
				"elementId": "4PCQ9QKq",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "OoGvE3c1",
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
			"id": "IHPBfJfq",
			"type": "arrow",
			"x": 780.1092454545453,
			"y": 2440,
			"width": 0.27920454545449047,
			"height": 87.5,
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
			"index": "b2F",
			"roundness": {
				"type": 2
			},
			"seed": 206869045,
			"version": 2,
			"versionNonce": 77656491,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724337774,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0.27920454545449047,
					87.5
				]
			],
			"startBinding": {
				"elementId": "OoGvE3c1",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					1
				]
			},
			"endBinding": {
				"elementId": "TYx5RR3L",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					0
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "gEKmNtjA",
			"type": "text",
			"x": 1290.5,
			"y": 2391,
			"width": 96.0599365234375,
			"height": 25,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"YXO3CnyK"
			],
			"frameId": null,
			"index": "b2G",
			"roundness": null,
			"seed": 1995841661,
			"version": 1,
			"versionNonce": 982655643,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Chú thích:",
			"rawText": "Chú thích:",
			"originalText": "Chú thích:",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "kG9w78gd",
			"type": "rectangle",
			"x": 1415.5,
			"y": 2381,
			"width": 136,
			"height": 45,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"YXO3CnyK"
			],
			"frameId": null,
			"index": "b2H",
			"roundness": {
				"type": 3
			},
			"seed": 750300327,
			"version": 1,
			"versionNonce": 296533248,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "bngvh9qw"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "bngvh9qw",
			"type": "text",
			"x": 1434.8985061645508,
			"y": 2391,
			"width": 97.20298767089844,
			"height": 25,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"YXO3CnyK"
			],
			"frameId": null,
			"index": "b2I",
			"roundness": null,
			"seed": 395496007,
			"version": 1,
			"versionNonce": 1493316443,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Hành động",
			"rawText": "Hành động",
			"originalText": "Hành động",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "kG9w78gd",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "4GQGs8Vl",
			"type": "rectangle",
			"x": 1567.5,
			"y": 2381,
			"width": 90,
			"height": 45,
			"angle": 0,
			"strokeColor": "#2f9e44",
			"backgroundColor": "#b2f2bb",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"YXO3CnyK"
			],
			"frameId": null,
			"index": "b2J",
			"roundness": {
				"type": 3
			},
			"seed": 41800905,
			"version": 1,
			"versionNonce": 1209393679,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "gvCgB6Qr"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "gvCgB6Qr",
			"type": "text",
			"x": 1584.3700256347656,
			"y": 2391,
			"width": 56.25994873046875,
			"height": 25,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"YXO3CnyK"
			],
			"frameId": null,
			"index": "b2K",
			"roundness": null,
			"seed": 1288947055,
			"version": 1,
			"versionNonce": 1793290750,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Cache",
			"rawText": "Cache",
			"originalText": "Cache",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "4GQGs8Vl",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "BxaTtWrh",
			"type": "rectangle",
			"x": 1673.5,
			"y": 2381,
			"width": 147,
			"height": 45,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "#f1f3f5",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"YXO3CnyK"
			],
			"frameId": null,
			"index": "b2L",
			"roundness": {
				"type": 3
			},
			"seed": 183985708,
			"version": 1,
			"versionNonce": 823807229,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "OlsQvRW5"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "OlsQvRW5",
			"type": "text",
			"x": 1678.5,
			"y": 2391,
			"width": 93.1829833984375,
			"height": 25,
			"angle": 0,
			"strokeColor": "#495057",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"YXO3CnyK"
			],
			"frameId": null,
			"index": "b2M",
			"roundness": null,
			"seed": 187715239,
			"version": 2,
			"versionNonce": 1250657355,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724337775,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Giải thích",
			"rawText": "Giải thích",
			"originalText": "Giải thích",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "BxaTtWrh",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "UaL0BF1X",
			"type": "text",
			"x": 1844.5,
			"y": 2391,
			"width": 306.29296875,
			"height": 25,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"YXO3CnyK"
			],
			"frameId": null,
			"index": "b2N",
			"roundness": null,
			"seed": 929394927,
			"version": 1,
			"versionNonce": 1869178351,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Nét liền = hỏi, nét đứt = trả lời",
			"rawText": "Nét liền = hỏi, nét đứt = trả lời",
			"originalText": "Nét liền = hỏi, nét đứt = trả lời",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "QOOcIroI",
			"type": "rectangle",
			"x": -1170,
			"y": 2563,
			"width": 810,
			"height": 45,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "#f8f9fa",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b2O",
			"roundness": {
				"type": 3
			},
			"seed": 677031125,
			"version": 1,
			"versionNonce": 2019956867,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "T5u2ICHG"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "T5u2ICHG",
			"type": "text",
			"x": -824.1130142211914,
			"y": 2573,
			"width": 118.22602844238281,
			"height": 25,
			"angle": 0,
			"strokeColor": "#495057",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b2P",
			"roundness": null,
			"seed": 815095654,
			"version": 1,
			"versionNonce": 55579262,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Máy của bạn",
			"rawText": "Máy của bạn",
			"originalText": "Máy của bạn",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "QOOcIroI",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "4Mvd0EtH",
			"type": "rectangle",
			"x": -230,
			"y": 2563,
			"width": 340,
			"height": 45,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "#f8f9fa",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b2Q",
			"roundness": {
				"type": 3
			},
			"seed": 2047489361,
			"version": 1,
			"versionNonce": 365835476,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "xsIOVaVv"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "xsIOVaVv",
			"type": "text",
			"x": -147.26300048828125,
			"y": 2573,
			"width": 174.5260009765625,
			"height": 25,
			"angle": 0,
			"strokeColor": "#495057",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b2R",
			"roundness": null,
			"seed": 1490473252,
			"version": 1,
			"versionNonce": 394037853,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Mạng LAN nhà bạn",
			"rawText": "Mạng LAN nhà bạn",
			"originalText": "Mạng LAN nhà bạn",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "4Mvd0EtH",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "oaiYNIVq",
			"type": "rectangle",
			"x": 510,
			"y": 2563,
			"width": 400,
			"height": 45,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "#f8f9fa",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b2S",
			"roundness": {
				"type": 3
			},
			"seed": 121468134,
			"version": 1,
			"versionNonce": 724283881,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "rEPUua0V"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "rEPUua0V",
			"type": "text",
			"x": 606.5285491943359,
			"y": 2573,
			"width": 206.94290161132812,
			"height": 25,
			"angle": 0,
			"strokeColor": "#495057",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b2T",
			"roundness": null,
			"seed": 1208118813,
			"version": 1,
			"versionNonce": 2097083955,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "ISP / DNS công cộng",
			"rawText": "ISP / DNS công cộng",
			"originalText": "ISP / DNS công cộng",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "oaiYNIVq",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "4l8TmkFH",
			"type": "rectangle",
			"x": 1110,
			"y": 2563,
			"width": 1600,
			"height": 45,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "#f8f9fa",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b2U",
			"roundness": {
				"type": 3
			},
			"seed": 719148141,
			"version": 1,
			"versionNonce": 1112149233,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "3Aqp7ZHF"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "3Aqp7ZHF",
			"type": "text",
			"x": 1726.7955322265625,
			"y": 2573,
			"width": 366.408935546875,
			"height": 25,
			"angle": 0,
			"strokeColor": "#495057",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b2V",
			"roundness": null,
			"seed": 582570867,
			"version": 1,
			"versionNonce": 1467078397,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Hệ thống DNS phân cấp trên Internet",
			"rawText": "Hệ thống DNS phân cấp trên Internet",
			"originalText": "Hệ thống DNS phân cấp trên Internet",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "4l8TmkFH",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "ggwVsnUj",
			"type": "rectangle",
			"x": -1150,
			"y": 2633,
			"width": 300,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffc9c9",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b2W",
			"roundness": {
				"type": 3
			},
			"seed": 1517145458,
			"version": 1,
			"versionNonce": 591096928,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "ofClRklI"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "ofClRklI",
			"type": "text",
			"x": -1055.411979675293,
			"y": 2646,
			"width": 110.82395935058594,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b2X",
			"roundness": null,
			"seed": 1018350276,
			"version": 1,
			"versionNonce": 1792266120,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Browser",
			"rawText": "Browser",
			"originalText": "Browser",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "ggwVsnUj",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "RQ31ZjkG",
			"type": "rectangle",
			"x": -686.5,
			"y": 2633,
			"width": 313,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffc9c9",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b2Y",
			"roundness": {
				"type": 3
			},
			"seed": 924912096,
			"version": 1,
			"versionNonce": 656810809,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "U59ASlxX"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "U59ASlxX",
			"type": "text",
			"x": -662.8179626464844,
			"y": 2646,
			"width": 265.63592529296875,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b2Z",
			"roundness": null,
			"seed": 1379414327,
			"version": 1,
			"versionNonce": 212082914,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "OS (cache / hosts)",
			"rawText": "OS (cache / hosts)",
			"originalText": "OS (cache / hosts)",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "RQ31ZjkG",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "1DxzeDpX",
			"type": "rectangle",
			"x": -210,
			"y": 2633,
			"width": 300,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffd8a8",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b2a",
			"roundness": {
				"type": 3
			},
			"seed": 229934289,
			"version": 1,
			"versionNonce": 420215881,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "1cWRI3uo"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "1cWRI3uo",
			"type": "text",
			"x": -135.8939666748047,
			"y": 2646,
			"width": 151.78793334960938,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b2b",
			"roundness": null,
			"seed": 1462273481,
			"version": 1,
			"versionNonce": 1648224716,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Router nhà",
			"rawText": "Router nhà",
			"originalText": "Router nhà",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "1DxzeDpX",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "CfIuNAdJ",
			"type": "rectangle",
			"x": 541,
			"y": 2633,
			"width": 338,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#a5d8ff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b2c",
			"roundness": {
				"type": 3
			},
			"seed": 740373765,
			"version": 1,
			"versionNonce": 364158805,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "NcjVFnW1"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "NcjVFnW1",
			"type": "text",
			"x": 574.8020477294922,
			"y": 2646,
			"width": 270.3959045410156,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b2d",
			"roundness": null,
			"seed": 375623346,
			"version": 1,
			"versionNonce": 1319842155,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "DNS Resolver (ISP)",
			"rawText": "DNS Resolver (ISP)",
			"originalText": "DNS Resolver (ISP)",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "CfIuNAdJ",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "4m8dZB3d",
			"type": "rectangle",
			"x": 1160,
			"y": 2633,
			"width": 300,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#d0bfff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b2e",
			"roundness": {
				"type": 3
			},
			"seed": 755522756,
			"version": 1,
			"versionNonce": 740021624,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "WZPPdlas"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "WZPPdlas",
			"type": "text",
			"x": 1228.0300369262695,
			"y": 2646,
			"width": 163.93992614746094,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b2f",
			"roundness": null,
			"seed": 1311150926,
			"version": 1,
			"versionNonce": 600773986,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Root server",
			"rawText": "Root server",
			"originalText": "Root server",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "4m8dZB3d",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "snvRaPSi",
			"type": "rectangle",
			"x": 1760,
			"y": 2633,
			"width": 300,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#d0bfff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b2g",
			"roundness": {
				"type": 3
			},
			"seed": 1935071525,
			"version": 1,
			"versionNonce": 842651407,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "mVpZv7mq"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "mVpZv7mq",
			"type": "text",
			"x": 1798.1820373535156,
			"y": 2646,
			"width": 223.63592529296875,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b2h",
			"roundness": null,
			"seed": 69833478,
			"version": 1,
			"versionNonce": 581576675,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "TLD server .com",
			"rawText": "TLD server .com",
			"originalText": "TLD server .com",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "snvRaPSi",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "YNjyi89x",
			"type": "rectangle",
			"x": 2327.5,
			"y": 2633,
			"width": 365,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#d0bfff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b2i",
			"roundness": {
				"type": 3
			},
			"seed": 781942120,
			"version": 1,
			"versionNonce": 922398714,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "YcDZtk7h"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "YcDZtk7h",
			"type": "text",
			"x": 2353.9280853271484,
			"y": 2646,
			"width": 312.1438293457031,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b2j",
			"roundness": null,
			"seed": 1649068987,
			"version": 1,
			"versionNonce": 929602594,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Authoritative (Google)",
			"rawText": "Authoritative (Google)",
			"originalText": "Authoritative (Google)",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "YNjyi89x",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "bnIeUV1S",
			"type": "rectangle",
			"x": -1175,
			"y": 2723,
			"width": 350,
			"height": 96,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b2k",
			"roundness": {
				"type": 3
			},
			"seed": 739241167,
			"version": 1,
			"versionNonce": 119741722,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "Dgp2qqjS"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "Dgp2qqjS",
			"type": "text",
			"x": -1147.0440673828125,
			"y": 2736,
			"width": 294.088134765625,
			"height": 70,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b2l",
			"roundness": null,
			"seed": 1464261235,
			"version": 1,
			"versionNonce": 898885771,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "tra cache trình duyệt\n→ không có",
			"rawText": "tra cache trình duyệt\n→ không có",
			"originalText": "tra cache trình duyệt\n→ không có",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "bnIeUV1S",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "15MzXN0d",
			"type": "arrow",
			"x": -1000,
			"y": 2889,
			"width": 470,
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
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b2m",
			"roundness": null,
			"seed": 918288320,
			"version": 1,
			"versionNonce": 2010627321,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					470,
					0
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "uD9ouYHb",
			"type": "text",
			"x": -926.8119201660156,
			"y": 2844,
			"width": 323.62384033203125,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b2n",
			"roundness": null,
			"seed": 1441524420,
			"version": 1,
			"versionNonce": 2069069357,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "1. google.com là IP nào?",
			"rawText": "1. google.com là IP nào?",
			"originalText": "1. google.com là IP nào?",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "PAWxMhph",
			"type": "rectangle",
			"x": -744,
			"y": 2919,
			"width": 428,
			"height": 96,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b2o",
			"roundness": {
				"type": 3
			},
			"seed": 954751827,
			"version": 1,
			"versionNonce": 962865290,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "Wj4r9NIl"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "Wj4r9NIl",
			"type": "text",
			"x": -704.1179351806641,
			"y": 2932,
			"width": 348.2358703613281,
			"height": 70,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b2p",
			"roundness": null,
			"seed": 1463702545,
			"version": 1,
			"versionNonce": 1298479016,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "tra cache OS + file hosts\n→ không có",
			"rawText": "tra cache OS + file hosts\n→ không có",
			"originalText": "tra cache OS + file hosts\n→ không có",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "PAWxMhph",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "koSOQULC",
			"type": "arrow",
			"x": -530,
			"y": 3085,
			"width": 470,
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
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b2q",
			"roundness": null,
			"seed": 140428072,
			"version": 1,
			"versionNonce": 643262293,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					470,
					0
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "R0rbMpyK",
			"type": "text",
			"x": -381.8440933227539,
			"y": 3040,
			"width": 173.6881866455078,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b2r",
			"roundness": null,
			"seed": 356661201,
			"version": 1,
			"versionNonce": 1067310207,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "2. hỏi router",
			"rawText": "2. hỏi router",
			"originalText": "2. hỏi router",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "RTrQyk3C",
			"type": "rectangle",
			"x": -195.5,
			"y": 3115,
			"width": 271,
			"height": 96,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b2s",
			"roundness": {
				"type": 3
			},
			"seed": 1766769212,
			"version": 1,
			"versionNonce": 1295155267,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "i2pc9WQR"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "i2pc9WQR",
			"type": "text",
			"x": -172.71395874023438,
			"y": 3128,
			"width": 225.42791748046875,
			"height": 70,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b2t",
			"roundness": null,
			"seed": 1572856752,
			"version": 1,
			"versionNonce": 1669498164,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "tra cache router\n→ không có",
			"rawText": "tra cache router\n→ không có",
			"originalText": "tra cache router\n→ không có",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "RTrQyk3C",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "GWeyBlJV",
			"type": "arrow",
			"x": -60,
			"y": 3281,
			"width": 770,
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
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b2u",
			"roundness": null,
			"seed": 1526215621,
			"version": 1,
			"versionNonce": 1429058375,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					770,
					0
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "4ZeWkYrY",
			"type": "text",
			"x": 85.75193786621094,
			"y": 3236,
			"width": 478.4961242675781,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b2v",
			"roundness": null,
			"seed": 88302046,
			"version": 1,
			"versionNonce": 1714329760,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "3. hỏi resolver (8.8.8.8 / DNS ISP)",
			"rawText": "3. hỏi resolver (8.8.8.8 / DNS ISP)",
			"originalText": "3. hỏi resolver (8.8.8.8 / DNS ISP)",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "iBK4TaTD",
			"type": "rectangle",
			"x": 559.5,
			"y": 3311,
			"width": 301,
			"height": 96,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b2w",
			"roundness": {
				"type": 3
			},
			"seed": 1677296517,
			"version": 1,
			"versionNonce": 1133768484,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "ofNjPIzT"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "ofNjPIzT",
			"type": "text",
			"x": 587.3600463867188,
			"y": 3324,
			"width": 245.2799072265625,
			"height": 70,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b2x",
			"roundness": null,
			"seed": 1879628644,
			"version": 1,
			"versionNonce": 1497276928,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "tra cache resolver\n→ không có",
			"rawText": "tra cache resolver\n→ không có",
			"originalText": "tra cache resolver\n→ không có",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "iBK4TaTD",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "moraCJsw",
			"type": "arrow",
			"x": 710,
			"y": 3477,
			"width": 600,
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
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b2y",
			"roundness": null,
			"seed": 929571856,
			"version": 1,
			"versionNonce": 1487975190,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					600,
					0
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "pnZ6Dk8K",
			"type": "text",
			"x": 845.97607421875,
			"y": 3432,
			"width": 328.0478515625,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b2z",
			"roundness": null,
			"seed": 601325463,
			"version": 1,
			"versionNonce": 614621733,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "4. google.com là IP nào?",
			"rawText": "4. google.com là IP nào?",
			"originalText": "4. google.com là IP nào?",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "UaOjvNjr",
			"type": "arrow",
			"x": 1310,
			"y": 3587,
			"width": 600,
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
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b30",
			"roundness": null,
			"seed": 781683582,
			"version": 1,
			"versionNonce": 1042164883,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					-600,
					0
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "ZEpuk4k8",
			"type": "text",
			"x": 811.5738067626953,
			"y": 3542,
			"width": 396.8523864746094,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b31",
			"roundness": null,
			"seed": 1707291817,
			"version": 1,
			"versionNonce": 961132622,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "5. không biết, hỏi server .com",
			"rawText": "5. không biết, hỏi server .com",
			"originalText": "5. không biết, hỏi server .com",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "OvYR5z3m",
			"type": "arrow",
			"x": 710,
			"y": 3697,
			"width": 1200,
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
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b32",
			"roundness": null,
			"seed": 673930538,
			"version": 1,
			"versionNonce": 50850760,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					1200,
					0
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "YM5jXAfO",
			"type": "text",
			"x": 1445.2060852050781,
			"y": 3652,
			"width": 329.58782958984375,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b33",
			"roundness": null,
			"seed": 286599067,
			"version": 1,
			"versionNonce": 1308337027,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "6. google.com là IP nào?",
			"rawText": "6. google.com là IP nào?",
			"originalText": "6. google.com là IP nào?",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "qY8c5Op5",
			"type": "arrow",
			"x": 1910,
			"y": 3807,
			"width": 1200,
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
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b34",
			"roundness": null,
			"seed": 469407861,
			"version": 1,
			"versionNonce": 1418532208,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					-1200,
					0
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "hOq3yOSi",
			"type": "text",
			"x": 1471.6499328613281,
			"y": 3762,
			"width": 276.70013427734375,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b35",
			"roundness": null,
			"seed": 1080143937,
			"version": 1,
			"versionNonce": 1345165231,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "7. hỏi ns1.google.com",
			"rawText": "7. hỏi ns1.google.com",
			"originalText": "7. hỏi ns1.google.com",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "tQOzzWsM",
			"type": "arrow",
			"x": 710,
			"y": 3917,
			"width": 1800,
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
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b36",
			"roundness": null,
			"seed": 2025648754,
			"version": 1,
			"versionNonce": 505594872,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					1800,
					0
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "vOFAgIae",
			"type": "text",
			"x": 2045.2620849609375,
			"y": 3872,
			"width": 329.475830078125,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b37",
			"roundness": null,
			"seed": 393071165,
			"version": 1,
			"versionNonce": 1557161451,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "8. google.com là IP nào?",
			"rawText": "8. google.com là IP nào?",
			"originalText": "8. google.com là IP nào?",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "tPegYKVX",
			"type": "rectangle",
			"x": 2352.5,
			"y": 3947,
			"width": 315,
			"height": 96,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b38",
			"roundness": {
				"type": 3
			},
			"seed": 1746764773,
			"version": 1,
			"versionNonce": 2046149953,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "4qcpIErx"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "4qcpIErx",
			"type": "text",
			"x": 2374.9140625,
			"y": 3960,
			"width": 270.171875,
			"height": 70,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b39",
			"roundness": null,
			"seed": 150763505,
			"version": 1,
			"versionNonce": 574456222,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "tra zone google.com\n→ thấy bản ghi A",
			"rawText": "tra zone google.com\n→ thấy bản ghi A",
			"originalText": "tra zone google.com\n→ thấy bản ghi A",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "tPegYKVX",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "F51Ys7kT",
			"type": "arrow",
			"x": 2510,
			"y": 4113,
			"width": 1800,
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
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b3A",
			"roundness": null,
			"seed": 1759359767,
			"version": 1,
			"versionNonce": 957428211,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					-1800,
					0
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "RTNkGxeY",
			"type": "text",
			"x": 2008.330062866211,
			"y": 4068,
			"width": 403.3398742675781,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b3B",
			"roundness": null,
			"seed": 413669673,
			"version": 1,
			"versionNonce": 1002042658,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "9. A 142.250.4.100, TTL 300",
			"rawText": "9. A 142.250.4.100, TTL 300",
			"originalText": "9. A 142.250.4.100, TTL 300",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "34qisRsq",
			"type": "rectangle",
			"x": 570,
			"y": 4143,
			"width": 280,
			"height": 61,
			"angle": 0,
			"strokeColor": "#2f9e44",
			"backgroundColor": "#b2f2bb",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b3C",
			"roundness": {
				"type": 3
			},
			"seed": 906494327,
			"version": 1,
			"versionNonce": 1751908881,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "uoQO3Q3J"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "uoQO3Q3J",
			"type": "text",
			"x": 594.4659729003906,
			"y": 4156,
			"width": 231.06805419921875,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b3D",
			"roundness": null,
			"seed": 1662814215,
			"version": 1,
			"versionNonce": 629331370,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "lưu cache (300s)",
			"rawText": "lưu cache (300s)",
			"originalText": "lưu cache (300s)",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "34qisRsq",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "99Jaax3E",
			"type": "arrow",
			"x": 710,
			"y": 4274,
			"width": 770,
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
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b3E",
			"roundness": null,
			"seed": 1127141233,
			"version": 1,
			"versionNonce": 1055358184,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					-770,
					0
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "kXZkqk6F",
			"type": "text",
			"x": 205.42604064941406,
			"y": 4229,
			"width": 239.14791870117188,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b3F",
			"roundness": null,
			"seed": 835348358,
			"version": 1,
			"versionNonce": 1324654568,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "10. 142.250.4.100",
			"rawText": "10. 142.250.4.100",
			"originalText": "10. 142.250.4.100",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "Y7GDNN8S",
			"type": "rectangle",
			"x": -170,
			"y": 4304,
			"width": 220,
			"height": 61,
			"angle": 0,
			"strokeColor": "#2f9e44",
			"backgroundColor": "#b2f2bb",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b3G",
			"roundness": {
				"type": 3
			},
			"seed": 572661746,
			"version": 1,
			"versionNonce": 153456666,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "OPyUvI0U"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "OPyUvI0U",
			"type": "text",
			"x": -123.4260482788086,
			"y": 4317,
			"width": 126.85209655761719,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b3H",
			"roundness": null,
			"seed": 946787583,
			"version": 1,
			"versionNonce": 793983611,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "lưu cache",
			"rawText": "lưu cache",
			"originalText": "lưu cache",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "Y7GDNN8S",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "39if9vSB",
			"type": "arrow",
			"x": -60,
			"y": 4435,
			"width": 470,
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
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b3I",
			"roundness": null,
			"seed": 637468675,
			"version": 1,
			"versionNonce": 1711932802,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					-470,
					0
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "jUHKB0BB",
			"type": "text",
			"x": -411.81595611572266,
			"y": 4390,
			"width": 233.6319122314453,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b3J",
			"roundness": null,
			"seed": 707120212,
			"version": 1,
			"versionNonce": 429706338,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "11. 142.250.4.100",
			"rawText": "11. 142.250.4.100",
			"originalText": "11. 142.250.4.100",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "yyJp9x9u",
			"type": "rectangle",
			"x": -640,
			"y": 4465,
			"width": 220,
			"height": 61,
			"angle": 0,
			"strokeColor": "#2f9e44",
			"backgroundColor": "#b2f2bb",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b3K",
			"roundness": {
				"type": 3
			},
			"seed": 996599862,
			"version": 1,
			"versionNonce": 55189454,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "vaSZGiF8"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "vaSZGiF8",
			"type": "text",
			"x": -593.4260482788086,
			"y": 4478,
			"width": 126.85209655761719,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b3L",
			"roundness": null,
			"seed": 1428050763,
			"version": 1,
			"versionNonce": 678797571,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "lưu cache",
			"rawText": "lưu cache",
			"originalText": "lưu cache",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "yyJp9x9u",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "25tHKxef",
			"type": "arrow",
			"x": -530,
			"y": 4596,
			"width": 470,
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
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b3M",
			"roundness": null,
			"seed": 902831511,
			"version": 1,
			"versionNonce": 990820252,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					-470,
					0
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "I9SQqbsd",
			"type": "text",
			"x": -885.6379547119141,
			"y": 4551,
			"width": 241.27590942382812,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b3N",
			"roundness": null,
			"seed": 1190512707,
			"version": 1,
			"versionNonce": 994924162,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "12. 142.250.4.100",
			"rawText": "12. 142.250.4.100",
			"originalText": "12. 142.250.4.100",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "rsfqm3tK",
			"type": "rectangle",
			"x": -1110,
			"y": 4626,
			"width": 220,
			"height": 61,
			"angle": 0,
			"strokeColor": "#2f9e44",
			"backgroundColor": "#b2f2bb",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b3O",
			"roundness": {
				"type": 3
			},
			"seed": 1303703,
			"version": 1,
			"versionNonce": 284988683,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "N1Zf2nvW"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "N1Zf2nvW",
			"type": "text",
			"x": -1063.4260482788086,
			"y": 4639,
			"width": 126.85209655761719,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b3P",
			"roundness": null,
			"seed": 132217489,
			"version": 1,
			"versionNonce": 1062872618,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "lưu cache",
			"rawText": "lưu cache",
			"originalText": "lưu cache",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "rsfqm3tK",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "OgcyvOGn",
			"type": "rectangle",
			"x": -1210,
			"y": 4717,
			"width": 420,
			"height": 96,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b3Q",
			"roundness": {
				"type": 3
			},
			"seed": 1503854857,
			"version": 1,
			"versionNonce": 967245665,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "4Ss7DNpM"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "4Ss7DNpM",
			"type": "text",
			"x": -1170.5068969726562,
			"y": 4730,
			"width": 341.0137939453125,
			"height": 70,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b3R",
			"roundness": null,
			"seed": 460989356,
			"version": 1,
			"versionNonce": 838411364,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "có IP → mở kết nối TCP\ntới 142.250.4.100:443",
			"rawText": "có IP → mở kết nối TCP\ntới 142.250.4.100:443",
			"originalText": "có IP → mở kết nối TCP\ntới 142.250.4.100:443",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "OgcyvOGn",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "l1ptvrKs",
			"type": "rectangle",
			"x": -970,
			"y": 3093,
			"width": 408,
			"height": 126,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "#f1f3f5",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b3S",
			"roundness": {
				"type": 3
			},
			"seed": 1781107790,
			"version": 1,
			"versionNonce": 1141515303,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "7dBxgFsE"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "7dBxgFsE",
			"type": "text",
			"x": -965,
			"y": 3106,
			"width": 340.7928466796875,
			"height": 100,
			"angle": 0,
			"strokeColor": "#495057",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b3T",
			"roundness": null,
			"seed": 632301548,
			"version": 2,
			"versionNonce": 650822379,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724337775,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Mỗi tầng tra cache của mình trước:\ncó → trả luôn, khỏi hỏi tiếp;\nkhông có (cache miss) mới hỏi\ntầng kế tiếp.",
			"rawText": "Mỗi tầng tra cache của mình trước:\ncó → trả luôn, khỏi hỏi tiếp;\nkhông có (cache miss) mới hỏi\ntầng kế tiếp.",
			"originalText": "Mỗi tầng tra cache của mình trước:\ncó → trả luôn, khỏi hỏi tiếp;\nkhông có (cache miss) mới hỏi\ntầng kế tiếp.",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "l1ptvrKs",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "LMzrfPi0",
			"type": "rectangle",
			"x": -500,
			"y": 3293,
			"width": 306,
			"height": 151,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "#f1f3f5",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b3U",
			"roundness": {
				"type": 3
			},
			"seed": 1007308076,
			"version": 1,
			"versionNonce": 1238168113,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "g6MuVuJK"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "g6MuVuJK",
			"type": "text",
			"x": -495,
			"y": 3306,
			"width": 249.78286743164062,
			"height": 125,
			"angle": 0,
			"strokeColor": "#495057",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b3V",
			"roundness": null,
			"seed": 1754325725,
			"version": 2,
			"versionNonce": 1105800587,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724337775,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Router nhà thường làm\nDNS forwarder: DHCP cấp\nDNS server = IP router,\nrouter chuyển câu hỏi lên\nresolver của ISP.",
			"rawText": "Router nhà thường làm\nDNS forwarder: DHCP cấp\nDNS server = IP router,\nrouter chuyển câu hỏi lên\nresolver của ISP.",
			"originalText": "Router nhà thường làm\nDNS forwarder: DHCP cấp\nDNS server = IP router,\nrouter chuyển câu hỏi lên\nresolver của ISP.",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "LMzrfPi0",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "8ONTL6Po",
			"type": "rectangle",
			"x": -20,
			"y": 3353,
			"width": 414,
			"height": 101,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "#f1f3f5",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b3W",
			"roundness": {
				"type": 3
			},
			"seed": 1781475918,
			"version": 1,
			"versionNonce": 805481233,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "xCUQDyBj"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "xCUQDyBj",
			"type": "text",
			"x": -15,
			"y": 3366,
			"width": 337.8289794921875,
			"height": 75,
			"angle": 0,
			"strokeColor": "#495057",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b3X",
			"roundness": null,
			"seed": 1079365909,
			"version": 2,
			"versionNonce": 1327580203,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724337775,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Recursive query (bước 3):\nmáy bạn giao hết việc cho resolver,\nhỏi 1 câu, chờ đáp án cuối cùng.",
			"rawText": "Recursive query (bước 3):\nmáy bạn giao hết việc cho resolver,\nhỏi 1 câu, chờ đáp án cuối cùng.",
			"originalText": "Recursive query (bước 3):\nmáy bạn giao hết việc cho resolver,\nhỏi 1 câu, chờ đáp án cuối cùng.",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "8ONTL6Po",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "B6I6LW4M",
			"type": "rectangle",
			"x": -20,
			"y": 3484,
			"width": 430,
			"height": 126,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "#f1f3f5",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b3Y",
			"roundness": {
				"type": 3
			},
			"seed": 471126245,
			"version": 1,
			"versionNonce": 313818409,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "9clkUlZR"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "9clkUlZR",
			"type": "text",
			"x": -15,
			"y": 3497,
			"width": 347.4093017578125,
			"height": 100,
			"angle": 0,
			"strokeColor": "#495057",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b3Z",
			"roundness": null,
			"seed": 795470192,
			"version": 2,
			"versionNonce": 912099019,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724337776,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Iterative query (bước 4 → 9):\nresolver tự đi hỏi từng cấp.\nRoot và TLD không biết IP, chỉ trả\nreferral: \"hỏi tiếp server này\".",
			"rawText": "Iterative query (bước 4 → 9):\nresolver tự đi hỏi từng cấp.\nRoot và TLD không biết IP, chỉ trả\nreferral: \"hỏi tiếp server này\".",
			"originalText": "Iterative query (bước 4 → 9):\nresolver tự đi hỏi từng cấp.\nRoot và TLD không biết IP, chỉ trả\nreferral: \"hỏi tiếp server này\".",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "B6I6LW4M",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "ZG7vtXKX",
			"type": "rectangle",
			"x": -20,
			"y": 3640,
			"width": 447,
			"height": 101,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "#f1f3f5",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b3a",
			"roundness": {
				"type": 3
			},
			"seed": 2066449851,
			"version": 1,
			"versionNonce": 44175507,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "ms27p8fU"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "ms27p8fU",
			"type": "text",
			"x": -15,
			"y": 3653,
			"width": 360.1458435058594,
			"height": 75,
			"angle": 0,
			"strokeColor": "#495057",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b3b",
			"roundness": null,
			"seed": 589270929,
			"version": 2,
			"versionNonce": 2117629291,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724337776,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "8.8.8.8 (Google), 1.1.1.1 (Cloudflare)\nlà resolver công cộng — vai trò y hệt\nresolver của ISP.",
			"rawText": "8.8.8.8 (Google), 1.1.1.1 (Cloudflare)\nlà resolver công cộng — vai trò y hệt\nresolver của ISP.",
			"originalText": "8.8.8.8 (Google), 1.1.1.1 (Cloudflare)\nlà resolver công cộng — vai trò y hệt\nresolver của ISP.",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "ZG7vtXKX",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "Q26t9Vcs",
			"type": "rectangle",
			"x": 1340,
			"y": 3403,
			"width": 436,
			"height": 151,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "#f1f3f5",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b3c",
			"roundness": {
				"type": 3
			},
			"seed": 325313767,
			"version": 1,
			"versionNonce": 724865991,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "dsxVpOJj"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "dsxVpOJj",
			"type": "text",
			"x": 1345,
			"y": 3416,
			"width": 354.9228210449219,
			"height": 125,
			"angle": 0,
			"strokeColor": "#495057",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b3d",
			"roundness": null,
			"seed": 1164197695,
			"version": 2,
			"versionNonce": 1979486219,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724337776,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Root server: 13 cụm\n(a → m.root-servers.net), IP cài sẵn\ntrong resolver (root hints).\nKhông biết google.com,\nchỉ biết ai quản lý .com",
			"rawText": "Root server: 13 cụm\n(a → m.root-servers.net), IP cài sẵn\ntrong resolver (root hints).\nKhông biết google.com,\nchỉ biết ai quản lý .com",
			"originalText": "Root server: 13 cụm\n(a → m.root-servers.net), IP cài sẵn\ntrong resolver (root hints).\nKhông biết google.com,\nchỉ biết ai quản lý .com",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "Q26t9Vcs",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "hutSp3sf",
			"type": "rectangle",
			"x": 1940,
			"y": 3683,
			"width": 414,
			"height": 126,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "#f1f3f5",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b3e",
			"roundness": {
				"type": 3
			},
			"seed": 987841601,
			"version": 1,
			"versionNonce": 876413086,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "ZTsncNkD"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "ZTsncNkD",
			"type": "text",
			"x": 1945,
			"y": 3696,
			"width": 337.5976257324219,
			"height": 100,
			"angle": 0,
			"strokeColor": "#495057",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b3f",
			"roundness": null,
			"seed": 590465970,
			"version": 2,
			"versionNonce": 530863787,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724337776,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "TLD .com (do Verisign vận hành)\ngiữ bản ghi NS của mọi domain .com\n→ biết google.com do\nns1.google.com quản lý",
			"rawText": "TLD .com (do Verisign vận hành)\ngiữ bản ghi NS của mọi domain .com\n→ biết google.com do\nns1.google.com quản lý",
			"originalText": "TLD .com (do Verisign vận hành)\ngiữ bản ghi NS của mọi domain .com\n→ biết google.com do\nns1.google.com quản lý",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "hutSp3sf",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "s0JhLgL3",
			"type": "rectangle",
			"x": 1940,
			"y": 4173,
			"width": 405,
			"height": 126,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "#f1f3f5",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b3g",
			"roundness": {
				"type": 3
			},
			"seed": 887348642,
			"version": 1,
			"versionNonce": 688337886,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "bUi5HsyG"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "bUi5HsyG",
			"type": "text",
			"x": 1945,
			"y": 4186,
			"width": 321.1145935058594,
			"height": 100,
			"angle": 0,
			"strokeColor": "#495057",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b3h",
			"roundness": null,
			"seed": 2018410296,
			"version": 2,
			"versionNonce": 1507477835,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724337776,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Authoritative giữ bản ghi thật\n(A, AAAA, MX...) = nguồn sự thật\ncuối cùng. Trả lời kèm TTL:\nđược cache bao lâu.",
			"rawText": "Authoritative giữ bản ghi thật\n(A, AAAA, MX...) = nguồn sự thật\ncuối cùng. Trả lời kèm TTL:\nđược cache bao lâu.",
			"originalText": "Authoritative giữ bản ghi thật\n(A, AAAA, MX...) = nguồn sự thật\ncuối cùng. Trả lời kèm TTL:\nđược cache bao lâu.",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "s0JhLgL3",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "ZtTYaQlq",
			"type": "rectangle",
			"x": 90,
			"y": 4323,
			"width": 465,
			"height": 101,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "#f1f3f5",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b3i",
			"roundness": {
				"type": 3
			},
			"seed": 1937227470,
			"version": 1,
			"versionNonce": 940074278,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "LJ5PXhDJ"
				}
			],
			"updated": 1795724313020,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "LJ5PXhDJ",
			"type": "text",
			"x": 95,
			"y": 4336,
			"width": 399.361572265625,
			"height": 75,
			"angle": 0,
			"strokeColor": "#495057",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"Mdsa8LgU"
			],
			"frameId": null,
			"index": "b3j",
			"roundness": null,
			"seed": 1997213894,
			"version": 2,
			"versionNonce": 1241049067,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795724337776,
			"created": 1795724313020,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Đường về: mỗi tầng lưu cache theo TTL.\nLần sau hỏi google.com → tầng gần nhất\ntrả ngay, không phải hỏi lại root/TLD.",
			"rawText": "Đường về: mỗi tầng lưu cache theo TTL.\nLần sau hỏi google.com → tầng gần nhất\ntrả ngay, không phải hỏi lại root/TLD.",
			"originalText": "Đường về: mỗi tầng lưu cache theo TTL.\nLần sau hỏi google.com → tầng gần nhất\ntrả ngay, không phải hỏi lại root/TLD.",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "ZtTYaQlq",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		}
	],
	"appState": {
		"theme": "light",
		"viewBackgroundColor": "#ffffff",
		"currentItemStrokeColor": "#1e1e1e",
		"currentItemBackgroundColor": "transparent",
		"currentItemFillStyle": "solid",
		"currentItemStickynoteStrokeColor": "#1e1e1e",
		"currentItemStrokeWidthKey": "medium",
		"currentItemStrokeVariability": "constant",
		"currentItemStrokeStyle": "solid",
		"currentItemRoughness": 1,
		"currentItemOpacity": 100,
		"currentItemFontFamily": 5,
		"currentItemFontSize": 20,
		"currentItemTextAlign": "left",
		"currentItemStartArrowhead": null,
		"currentItemEndArrowhead": "arrow",
		"currentItemArrowType": "round",
		"currentItemFrameRole": null,
		"scrollX": 1175.1456223752693,
		"scrollY": 67.73829633669737,
		"zoom": {
			"value": 0.7
		},
		"currentItemRoundness": "round",
		"gridSize": null,
		"gridStep": 5,
		"gridModeEnabled": false,
		"gridColor": {
			"Bold": "rgba(179, 179, 179, 0.5)",
			"Regular": "rgba(204, 204, 204, 0.5)"
		},
		"colorTopPicks": {
			"elementStroke": null,
			"elementBackground": null,
			"bucketFill": null,
			"stickyNoteStroke": null,
			"stickyNoteBackground": null
		},
		"fontTopPicks": null,
		"currentStrokeOptions": null,
		"frameRendering": {
			"enabled": true,
			"clip": true,
			"name": true,
			"outline": true,
			"markerName": true,
			"markerEnabled": true
		},
		"objectsSnapModeEnabled": false,
		"activeTool": {
			"type": "selection",
			"customType": null,
			"locked": false,
			"fromSelection": false,
			"lastActiveTool": null
		},
		"disableContextMenu": false,
		"bindingPreference": "enabled",
		"isMidpointSnappingEnabled": true,
		"boxSelectionMode": "contain",
		"inputDevice": "auto"
	},
	"files": {}
}
```
%%