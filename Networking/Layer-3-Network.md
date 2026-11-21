---

excalidraw-plugin: parsed
tags: [excalidraw]

---
==⚠  Switch to EXCALIDRAW VIEW in the MORE OPTIONS menu of this document. ⚠== You can decompress Drawing data with the command palette: 'Decompress current Excalidraw file'. For more info check in plugin settings under 'Saving'


# Excalidraw Data

## Text Elements
Packet/Datagram ^LF338bDY

curl ifconfig.me ^ozaYZZRo

Router's public IP (WAN) ^qeRkimFi

ipconfig ^y75y5rNL

Computer's private IP ^1EoBiKTi

Router (NAT) ^nAtRtr01

Internet ^iNtrNet1

Default Gateway
(router's LAN IP) ^dfGwLan1

NAT (Network Address Translation) trên router ^nAtNote1

Khi curl ifconfig.me KHÔNG ra IP WAN của router: ^cAvtNote

IP: 192.168.1.3
Subnet mask : 255.255.255.0 ^es3XwQPB

CIDR: 192.168.1.3/24 ^imFUaokw

Network: 192.168.1.0 ^uAUz2QF6

Host: 0.0.0.3 ^BZyATIj9

Tại sao phải dùng private IP? ^3K0k0HNL

Tính chất Private IP ^Z0hAMihh

Dải Private IP (RFC 1918) ^wmrWpsog

Chia 1 mạng thành các mạng con  ^bKlS1CeI

Tại sao phải chia mạng con? ^SpwG1VQw

Subnet: Chia các mạng có kích thước bằng nhau ^5vLQons3

VD: Chia /24 thành 4 subnet bằng nhau
→ mỗi subnet /26 (64 IP) ^Kek3ItcG

VLSM: Chia thành các subnet kích thước khác nhau  ^1WREHOwc

VD: Dải mẹ 192.168.0.0/22
chia cho 3 phòng ban có 50, 20, 10 máy ^zVG4bp2N

Switch ^1HAklEWc

Router ^B5AxUY6O

Switch vs Router ^hrxocvSh

Layer 2 – dùng MAC address ^aiQylOD5

Layer 3 – dùng IP address ^7Cm4JDzN

How to forward Packet?  ^GVzN9Ice

Routing Table ^3wo9ZPdE

Default route: 0.0.0.0/0 match mọi IP
→ gửi tới default gateway (next hop mặc định) ^yWDOdoL0

Cấu hình Routing Table?  ^GQ4KOsbZ

Static Routing ^3HMB1RbZ

Dynamic Routing ^6ee1BBgm

OSPF: trong 1 AS (1 tổ chức: công ty, ISP...) ^tm3VGmuV

BGP: giữa các AS (vd: giữa các ISP) ^xZPUdtdj

Why NAT?  ^a937h9Wt

Mapping private IP <-> public IP  ^jRKWEPTh

Làm sao forward được 2 thiết bị private 
nếu cùng gọi 1 địa chỉ đích ^74e9yDtG

PAT
(private_IP, private_port)  ↔  (public_IP, public_port)
  ^RBv6MOrN

PAT cho outbound (LAN → Internet): tự động ^CdYNih8G

Debug mạng ^dyR8DQ4n

Test reachability ^CBeYxFH7

Ping ^zW8IV0Gr

Soi từng hop ^V7nmBg1V

Traceroute ^Wz7WSO0N

CGNAT: nhà mạng NAT thêm 1 lớp
(IP WAN của router = 100.64.x.x) ^C3J27XDC

Đang dùng VPN / proxy → ra IP của VPN server ^jfIZ4SOc

IPv6 (thường không NAT) → ra IPv6 của chính máy
→ dùng  curl -4 ifconfig.me  để lấy IPv4 ^cm4pMbXD

Forward dựa trên MAC table (map MAC – port) ^n76dEyTz

Chuyển gói tin trong 1 LAN (1 broadcast domain) ^a9AW7hip

Forward dựa trên Routing Table (map IP – next hop) ^jnCqaXNv

Cửa ngõ giữa các LAN (mỗi cổng là 1 broadcast domain) ^NDi9LE1K

Cửa ngõ giữa LAN và WAN ^VO8JmR8y

Hết IPv4 public (chỉ ~4.3 tỷ địa chỉ) ^pdclsxHK

Bảo mật: IP thật của máy trong LAN không lộ ra ngoài,
Internet chỉ thấy IP public của router.
Từ ngoài không tự kết nối vào máy được (trừ khi port forwarding) ^6wSt9cbM

Tự do cấu hình cấu trúc mạng:
chia mạng con (subnetting), tạo mạng ảo (VLAN) ^Vc57VVTi

KHÔNG routable trên Internet — router ISP drop ngay ^MfEbo9Sh

Tự cấu hình nội bộ, không phải đăng ký / mua từ ISP ^RNmHkW5v

Ra Internet phải qua NAT ^4nyoL6un

10.0.0.0/8 — Doanh nghiệp lớn ^PizDmbX1

172.16.0.0/12 — Doanh nghiệp vừa ^Rmm0EqlT

192.168.0.0/16 — SME / nhà ^2YS5ofA7

Giảm nghẽn mạng, thu hẹp broadcast domain:
trong 1 LAN, các máy thường xuyên gửi broadcast (vd: ARP)
tới tất cả máy khác → nhiều broadcast,
CPU phải xử lý nhiều gói tin không cần thiết ^JAXrF6bn

Bảo mật: cô lập các mạng con để thiết lập firewall ^H5UH1RSC

Tối ưu: chỉ cấp số IP vừa đủ cho số thiết bị
VD: 10 thiết bị → cấp 16 IP (/28) ^HG16JqtQ

P1 – 50 máy: /26 → .0 – .63 ^ivB50756

P2 – 20 máy: /27 → .64 – .95 ^mjoaRsuU

P3 – 10 máy: /28 → .96 – .111 ^byOA0HNk

Gói đi ra: src = private IP của máy
→ đổi thành public IP ^zORZbgmK

Gói đi vào: dst = public IP
→ đổi lại thành private IP của máy ^gbcWJNG5

Port forwarding cho inbound (Internet → LAN):
phải config tay từng port ^lADxVxz6

## Element Links
gfolE3az: [[IP-address]]

WfHphaPK: [[IP-address]]

W83q8VP9: [[Routing-table]]

o6jb69BE: [[ping]]

BWydjVgn: [[traceroute]]

uCL1mHoO: [[IPv6]]

## Embedded Files
e08385c7ad651f8e145128e0b58a9defd85272ce: [[Pasted Image 20261121062539_159.png]]

%%
## Drawing
```json
{
	"type": "excalidraw",
	"version": 2,
	"source": "https://github.com/zsviczian/obsidian-excalidraw-plugin/releases/tag/2.28.1",
	"elements": [
		{
			"type": "line",
			"version": 2803,
			"versionNonce": 414170990,
			"isDeleted": false,
			"id": "hklw1QKi0hx8DW5CFlvX3",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -551.7591946275509,
			"y": 1.5631367645175853,
			"strokeColor": "#495057",
			"backgroundColor": "#ced4da",
			"width": 67.51988661992566,
			"height": 42.52159828877349,
			"seed": 69409970,
			"groupIds": [
				"yBNiafwHM2MNXXi0YktTw"
			],
			"boundElements": [],
			"updated": 1795098846099,
			"startBinding": null,
			"endBinding": null,
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"points": [
				[
					0,
					0
				],
				[
					-3.492407928616922,
					3.186056355930977
				],
				[
					-3.7374891867654236,
					7.5668838453363545
				],
				[
					-3.2487919337338624,
					17.707120901232642
				],
				[
					-1.9606500651884953,
					23.03763826596361
				],
				[
					1.1958700809232037,
					27.142749339952157
				],
				[
					5.800575559070293,
					31.3549418655951
				],
				[
					11.452762075121491,
					34.05767874466663
				],
				[
					18.01347247391849,
					35.904404318762595
				],
				[
					28.061804058008835,
					37.12981060950537
				],
				[
					37.86505438395099,
					36.70091840774548
				],
				[
					48.83244068609838,
					33.88523242218446
				],
				[
					57.62582976962708,
					28.947659408082156
				],
				[
					62.98515071254394,
					22.51500901331588
				],
				[
					63.78239743316023,
					17.58458027215863
				],
				[
					63.75176227589162,
					3.1554211986624443
				],
				[
					61.39285516621165,
					0.06127031453706655
				],
				[
					53.305173647309594,
					-1.2254062907428291
				],
				[
					12.31533322196453,
					-5.391787679268121
				],
				[
					0,
					0
				]
			],
			"index": "a0",
			"frameId": null,
			"roundness": {
				"type": 2
			},
			"created": 1795098846099,
			"link": null,
			"hasTextLink": false,
			"locked": false,
			"polygon": false
		},
		{
			"type": "ellipse",
			"version": 974,
			"versionNonce": 623527269,
			"isDeleted": false,
			"id": "PopWxK7d_uw-eCvy3HDG0",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -555.7606919923749,
			"y": -16.084735053291077,
			"strokeColor": "#495057",
			"backgroundColor": "#ced4da",
			"width": 67.97662896465694,
			"height": 42.710979260978974,
			"seed": 1522579058,
			"groupIds": [
				"yBNiafwHM2MNXXi0YktTw"
			],
			"boundElements": [
				{
					"id": "WLiDseeO",
					"type": "arrow"
				},
				{
					"id": "yqCFbjK6",
					"type": "arrow"
				},
				{
					"id": "aInetRt1",
					"type": "arrow"
				},
				{
					"id": "aGwRtr01",
					"type": "arrow"
				}
			],
			"updated": 1795221076940,
			"index": "a1",
			"frameId": null,
			"roundness": null,
			"created": 1795098846099,
			"link": null,
			"hasTextLink": false,
			"locked": false
		},
		{
			"type": "line",
			"version": 2193,
			"versionNonce": 1520253934,
			"isDeleted": false,
			"id": "lFnyBdZq_GFvH0f9CZadI",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 3.141592653589793,
			"x": -530.8611199310333,
			"y": 2.321937965738462,
			"strokeColor": "#495057",
			"backgroundColor": "#495057",
			"width": 16.679910465140814,
			"height": 12.67339451086911,
			"seed": 1174738994,
			"groupIds": [
				"yBNiafwHM2MNXXi0YktTw"
			],
			"boundElements": [],
			"updated": 1795098846099,
			"startBinding": null,
			"endBinding": null,
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"points": [
				[
					0,
					0
				],
				[
					-7.746360818647345,
					-6.278424194165094
				],
				[
					-11.670181423616022,
					-4.003483654025771
				],
				[
					-11.756313474661507,
					-12.67339451086911
				],
				[
					-0.8348680936116399,
					-11.87656218528622
				],
				[
					-4.506171432839819,
					-9.045871827168456
				],
				[
					4.923596990479309,
					-2.355297308908259
				],
				[
					0,
					0
				]
			],
			"index": "a2",
			"frameId": null,
			"roundness": null,
			"created": 1795098846099,
			"link": null,
			"hasTextLink": false,
			"locked": false,
			"polygon": false
		},
		{
			"type": "line",
			"version": 2047,
			"versionNonce": 1202425390,
			"isDeleted": false,
			"id": "xqpSPZsZsm7NjViDFa7aP",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -507.19499758644787,
			"y": 20.427381067964795,
			"strokeColor": "#495057",
			"backgroundColor": "#495057",
			"width": 16.11559478975416,
			"height": 12.96922317330706,
			"seed": 366428658,
			"groupIds": [
				"yBNiafwHM2MNXXi0YktTw"
			],
			"boundElements": [],
			"updated": 1795098846099,
			"startBinding": null,
			"endBinding": null,
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"points": [
				[
					0,
					0
				],
				[
					-8.53284305418864,
					-6.693352352311601
				],
				[
					-12.383586688951164,
					-3.2431634395556355
				],
				[
					-12.468114622489345,
					-12.96922317330706
				],
				[
					-1.7500695033443732,
					-12.187230999193366
				],
				[
					-5.35299873688629,
					-9.409259227318111
				],
				[
					3.6474801672648143,
					-3.3506298140325192
				],
				[
					0,
					0
				]
			],
			"index": "a3",
			"frameId": null,
			"roundness": null,
			"created": 1795098846099,
			"link": null,
			"hasTextLink": false,
			"locked": false,
			"polygon": false
		},
		{
			"type": "line",
			"version": 2262,
			"versionNonce": 464885870,
			"isDeleted": false,
			"id": "eYHLHKNy27Bih-djZSnRu",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 3.141592653589793,
			"x": -538.0014747991293,
			"y": 19.771270623592834,
			"strokeColor": "#495057",
			"backgroundColor": "#495057",
			"width": 16.11559478975416,
			"height": 12.96922317330706,
			"seed": 87962546,
			"groupIds": [
				"yBNiafwHM2MNXXi0YktTw"
			],
			"boundElements": [],
			"updated": 1795098846099,
			"startBinding": null,
			"endBinding": null,
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"points": [
				[
					0,
					0
				],
				[
					8.53284305418862,
					-6.693352352311617
				],
				[
					12.38358668895114,
					-3.2431634395556337
				],
				[
					12.468114622489335,
					-12.96922317330706
				],
				[
					1.7500695033443556,
					-12.187230999193353
				],
				[
					5.352998736886278,
					-9.409259227318092
				],
				[
					-3.6474801672648236,
					-3.3506298140325406
				],
				[
					0,
					0
				]
			],
			"index": "a4",
			"frameId": null,
			"roundness": null,
			"created": 1795098846099,
			"link": null,
			"hasTextLink": false,
			"locked": false,
			"polygon": false
		},
		{
			"type": "line",
			"version": 2307,
			"versionNonce": 1854167726,
			"isDeleted": false,
			"id": "SRefwfe1WwGfpFcRPJx58",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -517.4716343062134,
			"y": 3.565928998650284,
			"strokeColor": "#495057",
			"backgroundColor": "#495057",
			"width": 16.11559478975416,
			"height": 12.96922317330706,
			"seed": 1449192818,
			"groupIds": [
				"yBNiafwHM2MNXXi0YktTw"
			],
			"boundElements": [],
			"updated": 1795098846099,
			"startBinding": null,
			"endBinding": null,
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"points": [
				[
					0,
					0
				],
				[
					8.53284305418862,
					-6.693352352311617
				],
				[
					12.38358668895114,
					-3.2431634395556337
				],
				[
					12.468114622489335,
					-12.96922317330706
				],
				[
					1.7500695033443556,
					-12.187230999193353
				],
				[
					5.352998736886278,
					-9.409259227318092
				],
				[
					-3.6474801672648236,
					-3.3506298140325406
				],
				[
					0,
					0
				]
			],
			"index": "a5",
			"frameId": null,
			"roundness": null,
			"created": 1795098846099,
			"link": null,
			"hasTextLink": false,
			"locked": false,
			"polygon": false
		},
		{
			"type": "rectangle",
			"version": 445,
			"versionNonce": 74261797,
			"isDeleted": false,
			"id": "L4l18UlhApDNk4pFZi35N",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": 491.3868839459432,
			"y": -12.213160592645028,
			"strokeColor": "#343a40",
			"backgroundColor": "#ced4da",
			"width": 58.14103866046347,
			"height": 38.76069244030904,
			"seed": 944542322,
			"groupIds": [
				"o18Vp9XqSOIaaQfM9ztDl"
			],
			"boundElements": [
				{
					"id": "acEdXMYU",
					"type": "arrow"
				},
				{
					"id": "8xn5XCVE",
					"type": "arrow"
				}
			],
			"updated": 1795221076940,
			"index": "a6",
			"frameId": null,
			"roundness": {
				"type": 1
			},
			"created": 1795098848543,
			"link": null,
			"hasTextLink": false,
			"locked": false
		},
		{
			"type": "rectangle",
			"version": 552,
			"versionNonce": 586787890,
			"isDeleted": false,
			"id": "OvCserpOFicp-eNSOsOOg",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": 485.84157509157507,
			"y": 30.861804724179066,
			"strokeColor": "#343a40",
			"backgroundColor": "#ced4da",
			"width": 68.31684981684984,
			"height": 9.351355868465966,
			"seed": 1035301938,
			"groupIds": [
				"o18Vp9XqSOIaaQfM9ztDl"
			],
			"boundElements": [],
			"updated": 1795098889723,
			"index": "a7",
			"frameId": null,
			"roundness": {
				"type": 1
			},
			"created": 1795098848543,
			"link": null,
			"hasTextLink": false,
			"locked": false
		},
		{
			"type": "rectangle",
			"version": 721,
			"versionNonce": 253318642,
			"isDeleted": false,
			"id": "h-0NwNDdcgxy-iU0CWNfi",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": 536.2093826976677,
			"y": 34.2862449013641,
			"strokeColor": "#343a40",
			"backgroundColor": "#343a40",
			"width": 12.241641915449078,
			"height": 2.3597905067140177,
			"seed": 1864113650,
			"groupIds": [
				"o18Vp9XqSOIaaQfM9ztDl"
			],
			"boundElements": [],
			"updated": 1795098889723,
			"index": "a8",
			"frameId": null,
			"roundness": {
				"type": 1
			},
			"created": 1795098848543,
			"link": null,
			"hasTextLink": false,
			"locked": false
		},
		{
			"type": "rectangle",
			"version": 823,
			"versionNonce": 891144114,
			"isDeleted": false,
			"id": "r8oMAuHMUspjL1SzK1d0R",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": 514.5212615754976,
			"y": 27.151994532228443,
			"strokeColor": "#343a40",
			"backgroundColor": "#343a40",
			"width": 12.241641915449078,
			"height": 2.3597905067140177,
			"seed": 428314546,
			"groupIds": [
				"o18Vp9XqSOIaaQfM9ztDl"
			],
			"boundElements": [],
			"updated": 1795098889723,
			"index": "a9",
			"frameId": null,
			"roundness": {
				"type": 1
			},
			"created": 1795098848543,
			"link": null,
			"hasTextLink": false,
			"locked": false
		},
		{
			"type": "rectangle",
			"version": 1149,
			"versionNonce": 221118834,
			"isDeleted": false,
			"id": "7l3WWzp_d6bwxCTsDmNCb",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": 496.38005159462836,
			"y": -7.728934522189394,
			"strokeColor": "#343a40",
			"backgroundColor": "#343a40",
			"width": 48.22892577732466,
			"height": 30.250725686721108,
			"seed": 1360972146,
			"groupIds": [
				"o18Vp9XqSOIaaQfM9ztDl"
			],
			"boundElements": [],
			"updated": 1795098889723,
			"index": "aA",
			"frameId": null,
			"roundness": {
				"type": 1
			},
			"created": 1795098848543,
			"link": null,
			"hasTextLink": false,
			"locked": false
		},
		{
			"id": "u8jzPde0IgxLd6GncfBA",
			"type": "rectangle",
			"x": -179.31393432617188,
			"y": -21.5,
			"width": 358.62786865234375,
			"height": 71,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"seed": 300026768,
			"version": 3,
			"versionNonce": 515605355,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "LF338bDY"
				},
				{
					"id": "WLiDseeO",
					"type": "arrow"
				},
				{
					"id": "acEdXMYU",
					"type": "arrow"
				},
				{
					"id": "INHxw8Ds",
					"type": "arrow"
				}
			],
			"updated": 1795221076940,
			"created": 1795300000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#a5d8ff",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"roughness": 1,
			"index": "aB",
			"hasTextLink": false
		},
		{
			"id": "LF338bDY",
			"type": "text",
			"x": -154.31393432617188,
			"y": -8.5,
			"width": 308.62786865234375,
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
			"index": "aC",
			"roundness": null,
			"seed": 1983166450,
			"version": 146,
			"versionNonce": 283027685,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795216208993,
			"created": 1795098870109,
			"locked": false,
			"text": "Packet/Datagram",
			"rawText": "Packet/Datagram",
			"fontSize": 36,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "u8jzPde0IgxLd6GncfBA",
			"originalText": "Packet/Datagram",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "WLiDseeO",
			"type": "arrow",
			"x": -481.78487284576534,
			"y": 5.444848843346276,
			"width": 296.47093851959346,
			"height": 8.392405064360155,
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
			"index": "aD",
			"roundness": {
				"type": 2
			},
			"seed": 192126510,
			"version": 73,
			"versionNonce": 771424843,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076939,
			"created": 1795098908560,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					296.47093851959346,
					8.392405064360155
				]
			],
			"startBinding": {
				"elementId": "PopWxK7d_uw-eCvy3HDG0",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "u8jzPde0IgxLd6GncfBA",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"startArrowhead": "arrow",
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false,
			"hasTextLink": false
		},
		{
			"id": "acEdXMYU",
			"type": "arrow",
			"x": 185.31393432617185,
			"y": 13.875668455326062,
			"width": 300.0729496197714,
			"height": 6.573175213898603,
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
			"index": "aE",
			"roundness": {
				"type": 2
			},
			"seed": 965475630,
			"version": 58,
			"versionNonce": 82140133,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076939,
			"created": 1795098912595,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					300.0729496197714,
					-6.573175213898603
				]
			],
			"startBinding": {
				"elementId": "u8jzPde0IgxLd6GncfBA",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "L4l18UlhApDNk4pFZi35N",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"startArrowhead": "arrow",
			"endArrowhead": "arrow",
			"elbowed": false,
			"hasTextLink": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "fJBd0Kh8oOOL8dKLzdoc",
			"type": "rectangle",
			"x": -668.1999240451389,
			"y": -470.5,
			"width": 296.39984809027777,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"seed": 571981486,
			"version": 3,
			"versionNonce": 1544007339,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "ozaYZZRo"
				},
				{
					"id": "yW7rw5e7",
					"type": "arrow"
				},
				{
					"id": "nNlzm1B6",
					"type": "arrow"
				}
			],
			"updated": 1795221076940,
			"created": 1795300000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#a5d8ff",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"index": "aF",
			"hasTextLink": false
		},
		{
			"id": "ozaYZZRo",
			"type": "text",
			"x": -643.199951171875,
			"y": -457.5,
			"width": 246.39990234375,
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
			"index": "aG",
			"roundness": null,
			"seed": 995298738,
			"version": 150,
			"versionNonce": 529102638,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795098985429,
			"created": 1795098924852,
			"locked": false,
			"text": "curl ifconfig.me",
			"rawText": "curl ifconfig.me",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 8,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "fJBd0Kh8oOOL8dKLzdoc",
			"originalText": "curl ifconfig.me",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "AjIhKtJ0RlgLKOmxgJTe",
			"type": "rectangle",
			"x": -729.7999267578125,
			"y": -270.5,
			"width": 419.599853515625,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"seed": 255985077,
			"version": 3,
			"versionNonce": 1500832395,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "qeRkimFi"
				},
				{
					"id": "yW7rw5e7",
					"type": "arrow"
				},
				{
					"id": "yqCFbjK6",
					"type": "arrow"
				}
			],
			"updated": 1795221076940,
			"created": 1795300000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffc9c9",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"index": "aH",
			"hasTextLink": false
		},
		{
			"id": "qeRkimFi",
			"type": "text",
			"x": -704.7999267578125,
			"y": -257.5,
			"width": 369.599853515625,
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
			"index": "aI",
			"roundness": null,
			"seed": 1311068398,
			"version": 77,
			"versionNonce": 1945119747,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795099314332,
			"created": 1795098968619,
			"locked": false,
			"text": "Router's public IP (WAN)",
			"rawText": "Router's public IP (WAN)",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 8,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "AjIhKtJ0RlgLKOmxgJTe",
			"originalText": "Router's public IP (WAN)",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "yW7rw5e7",
			"type": "arrow",
			"x": -519.9698725331551,
			"y": -404,
			"width": 0.01134503647085694,
			"height": 128,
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
			"index": "aJ",
			"roundness": {
				"type": 2
			},
			"seed": 1549076590,
			"version": 41,
			"versionNonce": 731545835,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076939,
			"created": 1795098985429,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					0.01134503647085694,
					128
				]
			],
			"startBinding": {
				"elementId": "fJBd0Kh8oOOL8dKLzdoc",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					1
				]
			},
			"endBinding": {
				"elementId": "AjIhKtJ0RlgLKOmxgJTe",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					0
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"hasTextLink": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "yqCFbjK6",
			"type": "arrow",
			"x": -520.0094396240925,
			"y": -204,
			"width": 1.7000682378026113,
			"height": 181.9152987555767,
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
			"index": "aK",
			"roundness": {
				"type": 2
			},
			"seed": 2129798002,
			"version": 35,
			"versionNonce": 1375377221,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076939,
			"created": 1795098987107,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					-1.7000682378026113,
					181.9152987555767
				]
			],
			"startBinding": {
				"elementId": "AjIhKtJ0RlgLKOmxgJTe",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					1
				]
			},
			"endBinding": {
				"elementId": "PopWxK7d_uw-eCvy3HDG0",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					0
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"hasTextLink": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "FRIBXuDL7DxtpYlSXpfK",
			"type": "rectangle",
			"x": 173.40003797743054,
			"y": -470.5,
			"width": 173.19992404513889,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"seed": 1289560150,
			"version": 3,
			"versionNonce": 1053910923,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "y75y5rNL"
				},
				{
					"id": "VJqNG_H4NRlHf8z0Md23W",
					"type": "arrow"
				},
				{
					"id": "aIpcGw01",
					"type": "arrow"
				}
			],
			"updated": 1795221076940,
			"created": 1795300000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#a5d8ff",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"index": "aL",
			"hasTextLink": false
		},
		{
			"id": "y75y5rNL",
			"type": "text",
			"x": 198.4000244140625,
			"y": -457.5,
			"width": 123.199951171875,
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
			"index": "aM",
			"roundness": null,
			"seed": 291502578,
			"version": 244,
			"versionNonce": 1763386667,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795216797308,
			"created": 1795098990628,
			"locked": false,
			"text": "ipconfig",
			"rawText": "ipconfig",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 8,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "FRIBXuDL7DxtpYlSXpfK",
			"originalText": "ipconfig",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "4vUCsMehGAkWvj7FAc9Q",
			"type": "rectangle",
			"x": 373.30006408691406,
			"y": -270.5,
			"width": 373.3998718261719,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"seed": 333377415,
			"version": 3,
			"versionNonce": 1362055755,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "1EoBiKTi"
				},
				{
					"id": "gj9y1edL",
					"type": "arrow"
				},
				{
					"id": "tHnto2WW",
					"type": "arrow"
				},
				{
					"id": "UprPXYqj",
					"type": "arrow"
				},
				{
					"id": "VJqNG_H4NRlHf8z0Md23W",
					"type": "arrow"
				},
				{
					"id": "8xn5XCVE",
					"type": "arrow"
				},
				{
					"id": "3pAxml5B",
					"type": "arrow"
				},
				{
					"id": "6eUPNOt8",
					"type": "arrow"
				}
			],
			"updated": 1795221076940,
			"created": 1795300000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffc9c9",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"index": "aN",
			"hasTextLink": false
		},
		{
			"id": "1EoBiKTi",
			"type": "text",
			"x": 398.30006408691406,
			"y": -257.5,
			"width": 323.3998718261719,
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
			"index": "aO",
			"roundness": null,
			"seed": 2129652658,
			"version": 214,
			"versionNonce": 982635813,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076940,
			"created": 1795098990628,
			"locked": false,
			"text": "Computer's private IP",
			"rawText": "Computer's private IP",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 8,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "4vUCsMehGAkWvj7FAc9Q",
			"originalText": "Computer's private IP",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "VJqNG_H4NRlHf8z0Md23W",
			"type": "arrow",
			"x": 271.88861574759346,
			"y": -404,
			"width": 276.27742848440005,
			"height": 128,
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
			"index": "aP",
			"roundness": {
				"type": 2
			},
			"seed": 555459954,
			"version": 196,
			"versionNonce": 1376856971,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076939,
			"created": 1795098990628,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					276.27742848440005,
					128
				]
			],
			"startBinding": {
				"elementId": "FRIBXuDL7DxtpYlSXpfK",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					1
				]
			},
			"endBinding": {
				"elementId": "4vUCsMehGAkWvj7FAc9Q",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					0
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"hasTextLink": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "8xn5XCVE",
			"type": "arrow",
			"x": 558.9340850767529,
			"y": -203.99999999999997,
			"width": 37.26731688533425,
			"height": 185.78683940735493,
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
			"index": "aQ",
			"roundness": {
				"type": 2
			},
			"seed": 2017445742,
			"version": 78,
			"versionNonce": 1938908837,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076939,
			"created": 1795099055074,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					-37.26731688533425,
					185.78683940735493
				]
			],
			"startBinding": {
				"elementId": "4vUCsMehGAkWvj7FAc9Q",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					1
				]
			},
			"endBinding": {
				"elementId": "L4l18UlhApDNk4pFZi35N",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					0
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false,
			"hasTextLink": false
		},
		{
			"id": "vSwMFLZDe1f8rESQedUS",
			"type": "rectangle",
			"x": -637.3999633789062,
			"y": 74.5,
			"width": 234.7999267578125,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"seed": 1329753548,
			"version": 3,
			"versionNonce": 1326566763,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "nAtRtr01"
				},
				{
					"id": "ivMDn7et",
					"type": "arrow"
				}
			],
			"updated": 1795221076940,
			"created": 1795300000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffc9c9",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"index": "aR",
			"hasTextLink": false
		},
		{
			"id": "nAtRtr01",
			"type": "text",
			"x": -612.3999633789062,
			"y": 87.5,
			"width": 184.7999267578125,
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
			"index": "aS",
			"roundness": null,
			"seed": 255981621,
			"version": 2,
			"versionNonce": 1950087275,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795216748837,
			"created": 1795099314332,
			"locked": false,
			"text": "Router (NAT)",
			"rawText": "Router (NAT)",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 8,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "vSwMFLZDe1f8rESQedUS",
			"originalText": "Router (NAT)",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "sTy4Qwb8DwkNhFdnXsiV",
			"type": "rectangle",
			"x": -1136.5999755859375,
			"y": -16.5,
			"width": 173.199951171875,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"seed": 1063497604,
			"version": 3,
			"versionNonce": 1952071243,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "iNtrNet1"
				},
				{
					"id": "aInetRt1",
					"type": "arrow"
				}
			],
			"updated": 1795221076940,
			"created": 1795300000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffc9c9",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"index": "aT",
			"hasTextLink": false
		},
		{
			"id": "iNtrNet1",
			"type": "text",
			"x": -1111.5999755859375,
			"y": -3.5,
			"width": 123.199951171875,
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
			"index": "aU",
			"roundness": null,
			"seed": 42554716,
			"version": 2,
			"versionNonce": 1988627329,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795099314332,
			"created": 1795099314332,
			"locked": false,
			"text": "Internet",
			"rawText": "Internet",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 8,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "sTy4Qwb8DwkNhFdnXsiV",
			"originalText": "Internet",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "aInetRt1",
			"type": "arrow",
			"x": -957.9000244140626,
			"y": 13.888297558067976,
			"width": 396.13980343661433,
			"height": 8.484770216600996,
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
			"index": "aV",
			"roundness": {
				"type": 2
			},
			"seed": 1875858370,
			"version": 6,
			"versionNonce": 1436123691,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076939,
			"created": 1795099314332,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					396.13980343661433,
					-8.484770216600996
				]
			],
			"startBinding": {
				"elementId": "sTy4Qwb8DwkNhFdnXsiV",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "PopWxK7d_uw-eCvy3HDG0",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"startArrowhead": "arrow",
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false,
			"hasTextLink": false
		},
		{
			"id": "z63FfkCzJr4i0B3JrTAw",
			"type": "rectangle",
			"x": -143.8999481201172,
			"y": -287,
			"width": 287.7998962402344,
			"height": 94,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"seed": 1633982922,
			"version": 3,
			"versionNonce": 771702987,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "dfGwLan1"
				},
				{
					"id": "aIpcGw01",
					"type": "arrow"
				},
				{
					"id": "aGwRtr01",
					"type": "arrow"
				}
			],
			"updated": 1795221076940,
			"created": 1795300000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffc9c9",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"index": "aW",
			"hasTextLink": false
		},
		{
			"id": "dfGwLan1",
			"type": "text",
			"x": -138.8999481201172,
			"y": -275,
			"width": 261.7998962402344,
			"height": 70,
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
			"index": "aX",
			"roundness": null,
			"seed": 669685842,
			"version": 7,
			"versionNonce": 207047173,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076939,
			"created": 1795099314332,
			"locked": false,
			"text": "Default Gateway\n(router's LAN IP)",
			"rawText": "Default Gateway\n(router's LAN IP)",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 8,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "z63FfkCzJr4i0B3JrTAw",
			"originalText": "Default Gateway\n(router's LAN IP)",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "aIpcGw01",
			"type": "arrow",
			"x": 248.34436513513685,
			"y": -404.00000000000006,
			"width": 236.64263028824524,
			"height": 111.50000000000006,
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
			"index": "aY",
			"roundness": {
				"type": 2
			},
			"seed": 177744613,
			"version": 5,
			"versionNonce": 2132673739,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076939,
			"created": 1795099314332,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					-236.64263028824524,
					111.50000000000006
				]
			],
			"startBinding": {
				"elementId": "FRIBXuDL7DxtpYlSXpfK",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					1
				]
			},
			"endBinding": {
				"elementId": "z63FfkCzJr4i0B3JrTAw",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					0
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false,
			"hasTextLink": false
		},
		{
			"id": "aGwRtr01",
			"type": "arrow",
			"x": -149.3999481201172,
			"y": -236.0678804478752,
			"width": 332.8080452399685,
			"height": 237.36593203041224,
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
			"index": "aZ",
			"roundness": {
				"type": 2
			},
			"seed": 1812671572,
			"version": 5,
			"versionNonce": 222937445,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076939,
			"created": 1795099314332,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					-332.8080452399685,
					237.36593203041224
				]
			],
			"startBinding": {
				"elementId": "z63FfkCzJr4i0B3JrTAw",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "PopWxK7d_uw-eCvy3HDG0",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false,
			"hasTextLink": false
		},
		{
			"id": "jfljoQoaF1LlqsajAIxN",
			"type": "rectangle",
			"x": -2870.8720703125,
			"y": 742,
			"width": 770,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"seed": 1368426742,
			"version": 3,
			"versionNonce": 1121233195,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "nAtNote1"
				},
				{
					"id": "ri4ihv9C",
					"type": "arrow"
				},
				{
					"id": "MG8xui1S",
					"type": "arrow"
				},
				{
					"id": "i8RDeWgu",
					"type": "arrow"
				},
				{
					"id": "BGwBnMxa",
					"type": "arrow"
				}
			],
			"updated": 1795221076940,
			"created": 1795300000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"roughness": 0,
			"index": "aa",
			"hasTextLink": false
		},
		{
			"id": "nAtNote1",
			"type": "text",
			"x": -2813.4859313964844,
			"y": 755,
			"width": 655.2277221679688,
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
			"index": "ab",
			"roundness": null,
			"seed": 592659564,
			"version": 343,
			"versionNonce": 190870731,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795220220747,
			"created": 1795099314332,
			"locked": false,
			"text": "NAT (Network Address Translation) trên router",
			"rawText": "NAT (Network Address Translation) trên router",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "jfljoQoaF1LlqsajAIxN",
			"originalText": "NAT (Network Address Translation) trên router",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "63i6nxuK",
			"type": "rectangle",
			"x": -1616.199924045139,
			"y": -470.5,
			"width": 818,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"seed": 1713601029,
			"version": 3,
			"versionNonce": 2009849259,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "cAvtNote"
				},
				{
					"id": "nNlzm1B6",
					"type": "arrow"
				},
				{
					"id": "DPrAJ71f",
					"type": "arrow"
				},
				{
					"id": "WoGsbeKX",
					"type": "arrow"
				},
				{
					"id": "g2sye9b2",
					"type": "arrow"
				}
			],
			"updated": 1795221076940,
			"created": 1795300000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"roughness": 0,
			"index": "ac",
			"hasTextLink": false
		},
		{
			"id": "cAvtNote",
			"type": "text",
			"x": -1542.1659274631077,
			"y": -457.5,
			"width": 669.9320068359375,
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
			"index": "ad",
			"roundness": null,
			"seed": 693597115,
			"version": 542,
			"versionNonce": 2099643563,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795220220751,
			"created": 1795099314332,
			"locked": false,
			"text": "Khi curl ifconfig.me KHÔNG ra IP WAN của router:",
			"rawText": "Khi curl ifconfig.me KHÔNG ra IP WAN của router:",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "63i6nxuK",
			"originalText": "Khi curl ifconfig.me KHÔNG ra IP WAN của router:",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "gfolE3az",
			"type": "rectangle",
			"x": 896.6999359130859,
			"y": -905.5,
			"width": 441.7998352050781,
			"height": 94,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"seed": 1561692720,
			"version": 4,
			"versionNonce": 2020181451,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "es3XwQPB"
				},
				{
					"id": "rpXPWiJU",
					"type": "arrow"
				},
				{
					"id": "3pAxml5B",
					"type": "arrow"
				},
				{
					"id": "PnYrE1sL",
					"type": "arrow"
				},
				{
					"id": "xqikSHwG",
					"type": "arrow"
				}
			],
			"updated": 1795221076940,
			"created": 1795300000000,
			"link": "[[IP-address]]",
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"index": "ae",
			"hasTextLink": false
		},
		{
			"id": "es3XwQPB",
			"type": "text",
			"x": 901.6999359130859,
			"y": -893.5,
			"width": 415.7998352050781,
			"height": 70,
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
			"index": "af",
			"roundness": null,
			"seed": 385719662,
			"version": 106,
			"versionNonce": 372847467,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076939,
			"created": 1795099482691,
			"locked": false,
			"text": "IP: 192.168.1.3\nSubnet mask : 255.255.255.0",
			"rawText": "IP: 192.168.1.3\nSubnet mask : 255.255.255.0",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 8,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "gfolE3az",
			"originalText": "IP: 192.168.1.3\nSubnet mask : 255.255.255.0",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "e3nNyjOq9wMxEhh2FDEE",
			"type": "rectangle",
			"x": 1488.499771118164,
			"y": -778,
			"width": 357.9998779296875,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"seed": 1339395519,
			"version": 3,
			"versionNonce": 1271525413,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "imFUaokw"
				},
				{
					"id": "rpXPWiJU",
					"type": "arrow"
				}
			],
			"updated": 1795221076940,
			"created": 1795300000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"index": "ag",
			"hasTextLink": false
		},
		{
			"id": "imFUaokw",
			"type": "text",
			"x": 1513.499771118164,
			"y": -765,
			"width": 307.9998779296875,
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
			"index": "ah",
			"roundness": null,
			"seed": 920343278,
			"version": 38,
			"versionNonce": 1998361838,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795099538628,
			"created": 1795099524680,
			"locked": false,
			"text": "CIDR: 192.168.1.3/24",
			"rawText": "CIDR: 192.168.1.3/24",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 8,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "e3nNyjOq9wMxEhh2FDEE",
			"originalText": "CIDR: 192.168.1.3/24",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "rpXPWiJU",
			"type": "arrow",
			"x": 1343.999771118164,
			"y": -854.4207210000001,
			"width": 139,
			"height": 102.856942,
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
			"index": "ahV",
			"roundness": {
				"type": 2
			},
			"seed": 1746178158,
			"version": 40,
			"versionNonce": 1807109317,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076939,
			"created": 1795099537765,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					139,
					102.856942
				]
			],
			"startBinding": {
				"elementId": "gfolE3az",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "e3nNyjOq9wMxEhh2FDEE",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"hasTextLink": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "3pAxml5B",
			"type": "arrow",
			"x": 565.7061695885058,
			"y": -276,
			"width": 546.2690343093167,
			"height": 530,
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
			"index": "ai",
			"roundness": {
				"type": 2
			},
			"seed": 515265454,
			"version": 38,
			"versionNonce": 188059147,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076939,
			"created": 1795099539949,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					546.2690343093167,
					-530
				]
			],
			"startBinding": {
				"elementId": "4vUCsMehGAkWvj7FAc9Q",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					0
				]
			},
			"endBinding": {
				"elementId": "gfolE3az",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					1
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"hasTextLink": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "jgVvVqE1SkHbn88HxjSI",
			"type": "rectangle",
			"x": 1488.499771118164,
			"y": -1000,
			"width": 357.9998779296875,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"seed": 116146606,
			"version": 4,
			"versionNonce": 136459685,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "uAUz2QF6"
				},
				{
					"id": "PnYrE1sL",
					"type": "arrow"
				}
			],
			"updated": 1795221076940,
			"created": 1795300000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"index": "aj",
			"hasTextLink": false
		},
		{
			"id": "uAUz2QF6",
			"type": "text",
			"x": 1513.499771118164,
			"y": -987,
			"width": 307.9998779296875,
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
			"index": "al",
			"roundness": null,
			"seed": 1669043506,
			"version": 37,
			"versionNonce": 1229444978,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795099579560,
			"created": 1795099551068,
			"locked": false,
			"text": "Network: 192.168.1.0",
			"rawText": "Network: 192.168.1.0",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 8,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "jgVvVqE1SkHbn88HxjSI",
			"originalText": "Network: 192.168.1.0",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "P3fS2qHx6kwXoIIXGvOo",
			"type": "rectangle",
			"x": 1488.499771118164,
			"y": -889,
			"width": 250.19992065429688,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"seed": 838145800,
			"version": 3,
			"versionNonce": 1093849189,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "BZyATIj9"
				},
				{
					"id": "xqikSHwG",
					"type": "arrow"
				}
			],
			"updated": 1795221076940,
			"created": 1795300000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"index": "am",
			"hasTextLink": false
		},
		{
			"id": "BZyATIj9",
			"type": "text",
			"x": 1513.499771118164,
			"y": -876,
			"width": 200.19992065429688,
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
			"index": "an",
			"roundness": null,
			"seed": 106250162,
			"version": 58,
			"versionNonce": 303270386,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795099583070,
			"created": 1795099565986,
			"locked": false,
			"text": "Host: 0.0.0.3",
			"rawText": "Host: 0.0.0.3",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 8,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "P3fS2qHx6kwXoIIXGvOo",
			"originalText": "Host: 0.0.0.3",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "PnYrE1sL",
			"type": "arrow",
			"x": 1343.999771118164,
			"y": -862.560721,
			"width": 139,
			"height": 102.86305800000036,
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
			"index": "anG",
			"roundness": {
				"type": 2
			},
			"seed": 1116140530,
			"version": 41,
			"versionNonce": 1299298187,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076941,
			"created": 1795099578776,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					139,
					-102.86305800000036
				]
			],
			"startBinding": {
				"elementId": "gfolE3az",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "jgVvVqE1SkHbn88HxjSI",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"hasTextLink": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "xqikSHwG",
			"type": "arrow",
			"x": 1343.999771118164,
			"y": -858.4907209999999,
			"width": 139,
			"height": 0.003058000000123684,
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
			"index": "anV",
			"roundness": {
				"type": 2
			},
			"seed": 1680667826,
			"version": 54,
			"versionNonce": 1162844837,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076941,
			"created": 1795099581296,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					139,
					-0.003058000000123684
				]
			],
			"startBinding": {
				"elementId": "gfolE3az",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "P3fS2qHx6kwXoIIXGvOo",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false,
			"hasTextLink": false
		},
		{
			"id": "0zVZomHFwUbbYrEqmSM9",
			"type": "rectangle",
			"x": 896.6999359130859,
			"y": -503.5,
			"width": 514,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"seed": 1478675320,
			"version": 11,
			"versionNonce": 755535403,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "3K0k0HNL"
				},
				{
					"id": "6eUPNOt8",
					"type": "arrow"
				},
				{
					"id": "KaNQyyLa",
					"type": "arrow"
				},
				{
					"id": "fOhq4AUv",
					"type": "arrow"
				},
				{
					"id": "CD1IfHWG",
					"type": "arrow"
				}
			],
			"updated": 1795221076941,
			"created": 1795300000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"roughness": 0,
			"index": "ao",
			"hasTextLink": false
		},
		{
			"id": "3K0k0HNL",
			"type": "text",
			"x": 949.8977508544922,
			"y": -490.5,
			"width": 407.6043701171875,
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
			"index": "aoV",
			"roundness": null,
			"seed": 61416238,
			"version": 751,
			"versionNonce": 1882127877,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076941,
			"created": 1795099627926,
			"locked": false,
			"text": "Tại sao phải dùng private IP?",
			"rawText": "Tại sao phải dùng private IP?",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "0zVZomHFwUbbYrEqmSM9",
			"originalText": "Tại sao phải dùng private IP?",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "Z7Uw9xfogoEmvnEN5N1a",
			"type": "rectangle",
			"x": 896.6999359130859,
			"y": -118,
			"width": 370,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"seed": 2059322682,
			"version": 4,
			"versionNonce": 751538379,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "Z0hAMihh"
				},
				{
					"id": "gj9y1edL",
					"type": "arrow"
				},
				{
					"id": "CEr7n1Ay",
					"type": "arrow"
				},
				{
					"id": "T11NCue1",
					"type": "arrow"
				},
				{
					"id": "3McRTrKw",
					"type": "arrow"
				}
			],
			"updated": 1795221076941,
			"created": 1795300000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"roughness": 0,
			"index": "ap",
			"hasTextLink": false
		},
		{
			"id": "Z0hAMihh",
			"type": "text",
			"x": 936.3498687744141,
			"y": -105,
			"width": 290.70013427734375,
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
			"index": "at",
			"roundness": null,
			"seed": 2046149349,
			"version": 430,
			"versionNonce": 215104235,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795220220767,
			"created": 1795211876597,
			"locked": false,
			"text": "Tính chất Private IP",
			"rawText": "Tính chất Private IP",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "Z7Uw9xfogoEmvnEN5N1a",
			"originalText": "Tính chất Private IP",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "WfHphaPK",
			"type": "rectangle",
			"x": 896.6999359130859,
			"y": 215,
			"width": 450,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"seed": 1700113407,
			"version": 5,
			"versionNonce": 1351474987,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "wmrWpsog"
				},
				{
					"id": "tHnto2WW",
					"type": "arrow"
				},
				{
					"id": "uPngU30Z",
					"type": "arrow"
				},
				{
					"id": "p5yftIY7",
					"type": "arrow"
				},
				{
					"id": "6T2bwGfc",
					"type": "arrow"
				}
			],
			"updated": 1795221076940,
			"created": 1795300000000,
			"link": "[[IP-address]]",
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"roughness": 0,
			"index": "au",
			"hasTextLink": false
		},
		{
			"id": "wmrWpsog",
			"type": "text",
			"x": 940.453857421875,
			"y": 228,
			"width": 362.4921569824219,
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
			"index": "av",
			"roundness": null,
			"seed": 1657047115,
			"version": 308,
			"versionNonce": 1749132683,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795220220770,
			"created": 1795211980930,
			"locked": false,
			"text": "Dải Private IP (RFC 1918)",
			"rawText": "Dải Private IP (RFC 1918)",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "WfHphaPK",
			"originalText": "Dải Private IP (RFC 1918)",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "zV8fUkkibjL5DZPjN0ME",
			"type": "rectangle",
			"x": 896.6999359130859,
			"y": 852.5,
			"width": 618.0187465122768,
			"height": 71,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"seed": 1504988819,
			"version": 8,
			"versionNonce": 1495433227,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "bKlS1CeI"
				},
				{
					"id": "I2pVPG0g",
					"type": "arrow"
				},
				{
					"id": "UprPXYqj",
					"type": "arrow"
				},
				{
					"id": "hQeijxrS",
					"type": "arrow"
				},
				{
					"id": "QwG7xaPZ",
					"type": "arrow"
				}
			],
			"updated": 1795221181104,
			"created": 1795300000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#a5d8ff",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"roughness": 1,
			"index": "aw",
			"hasTextLink": false
		},
		{
			"id": "bKlS1CeI",
			"type": "text",
			"x": 921.6999097551618,
			"y": 865.5,
			"width": 568.018798828125,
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
			"index": "ax",
			"roundness": null,
			"seed": 1610526341,
			"version": 235,
			"versionNonce": 61520939,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795220220772,
			"created": 1795213555816,
			"locked": false,
			"text": "Chia 1 mạng thành các mạng con ",
			"rawText": "Chia 1 mạng thành các mạng con ",
			"fontSize": 36,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "zV8fUkkibjL5DZPjN0ME",
			"originalText": "Chia 1 mạng thành các mạng con ",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "JJibaZUPgHV7iB3m03nb",
			"type": "rectangle",
			"x": 1664.7186824253627,
			"y": 618,
			"width": 482,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"seed": 1081622283,
			"version": 3,
			"versionNonce": 1710572267,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "SpwG1VQw"
				},
				{
					"id": "hQeijxrS",
					"type": "arrow"
				},
				{
					"id": "AIhGaMyb",
					"type": "arrow"
				},
				{
					"id": "IZKhFfSk",
					"type": "arrow"
				},
				{
					"id": "A69Z7zrp",
					"type": "arrow"
				}
			],
			"updated": 1795221076940,
			"created": 1795300000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"roughness": 0,
			"index": "ay",
			"hasTextLink": false
		},
		{
			"id": "SpwG1VQw",
			"type": "text",
			"x": 1715.7743464878627,
			"y": 631,
			"width": 379.888671875,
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
			"index": "az",
			"roundness": null,
			"seed": 1529059141,
			"version": 1113,
			"versionNonce": 829997387,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795220220781,
			"created": 1795213597688,
			"locked": false,
			"text": "Tại sao phải chia mạng con?",
			"rawText": "Tại sao phải chia mạng con?",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "JJibaZUPgHV7iB3m03nb",
			"originalText": "Tại sao phải chia mạng con?",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "hQeijxrS",
			"type": "arrow",
			"x": 1520.7186824253624,
			"y": 884.800225246453,
			"width": 373.8223172429075,
			"height": 199.800225246453,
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
			"index": "azV",
			"roundness": {
				"type": 2
			},
			"seed": 1147826059,
			"version": 451,
			"versionNonce": 1010939269,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221174177,
			"created": 1795213846894,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					373.8223172429075,
					-199.800225246453
				]
			],
			"startBinding": {
				"elementId": "zV8fUkkibjL5DZPjN0ME",
				"mode": "orbit",
				"fixedPoint": [
					0.9999999999999998,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "JJibaZUPgHV7iB3m03nb",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					1
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false,
			"hasTextLink": false
		},
		{
			"id": "sGpWLuqIA1id6Vw5DQL0",
			"type": "rectangle",
			"x": 1664.7186824253627,
			"y": 927.5,
			"width": 692.389892578125,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"seed": 1806584668,
			"version": 4,
			"versionNonce": 617312651,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "5vLQons3"
				},
				{
					"id": "I2pVPG0g",
					"type": "arrow"
				},
				{
					"id": "tea733rj",
					"type": "arrow"
				}
			],
			"updated": 1795221076940,
			"created": 1795300000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"index": "b00",
			"hasTextLink": false
		},
		{
			"id": "5vLQons3",
			"type": "text",
			"x": 1689.7186824253627,
			"y": 940.5,
			"width": 642.389892578125,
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
			"index": "b02",
			"roundness": null,
			"seed": 1617822731,
			"version": 234,
			"versionNonce": 1893954693,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795215883426,
			"created": 1795213850774,
			"locked": false,
			"text": "Subnet: Chia các mạng có kích thước bằng nhau",
			"rawText": "Subnet: Chia các mạng có kích thước bằng nhau",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "sGpWLuqIA1id6Vw5DQL0",
			"originalText": "Subnet: Chia các mạng có kích thước bằng nhau",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "IjHGb3CXlMaXZjljENUh",
			"type": "rectangle",
			"x": 2507.1085750034877,
			"y": 910,
			"width": 622,
			"height": 96,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"seed": 265236939,
			"version": 4,
			"versionNonce": 67827045,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "Kek3ItcG"
				},
				{
					"id": "tea733rj",
					"type": "arrow"
				}
			],
			"updated": 1795221076941,
			"created": 1795300000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"index": "b02V",
			"hasTextLink": false
		},
		{
			"id": "Kek3ItcG",
			"type": "text",
			"x": 2512.1085750034877,
			"y": 923,
			"width": 540.6561279296875,
			"height": 70,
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
			"index": "b03",
			"roundness": null,
			"seed": 1706381317,
			"version": 162,
			"versionNonce": 1314209643,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076941,
			"created": 1795213883830,
			"locked": false,
			"text": "VD: Chia /24 thành 4 subnet bằng nhau\n→ mỗi subnet /26 (64 IP)",
			"rawText": "VD: Chia /24 thành 4 subnet bằng nhau\n→ mỗi subnet /26 (64 IP)",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "IjHGb3CXlMaXZjljENUh",
			"originalText": "VD: Chia /24 thành 4 subnet bằng nhau\n→ mỗi subnet /26 (64 IP)",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "I2pVPG0g",
			"type": "arrow",
			"x": 1520.7186824253627,
			"y": 890.80706,
			"width": 138.5,
			"height": 64.63240999999994,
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
			"index": "b05",
			"roundness": {
				"type": 2
			},
			"seed": 576227877,
			"version": 186,
			"versionNonce": 2072995557,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076939,
			"created": 1795213899617,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					138.5,
					64.63240999999994
				]
			],
			"startBinding": {
				"elementId": "zV8fUkkibjL5DZPjN0ME",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "sGpWLuqIA1id6Vw5DQL0",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false,
			"hasTextLink": false
		},
		{
			"id": "tea733rj",
			"type": "arrow",
			"x": 2362.608575003488,
			"y": 958.006228333333,
			"width": 138.99999999999955,
			"height": 0.0032433333336712167,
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
			"index": "b06",
			"roundness": {
				"type": 2
			},
			"seed": 1257603781,
			"version": 269,
			"versionNonce": 1420469739,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076939,
			"created": 1795213902237,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					138.99999999999955,
					0.0032433333336712167
				]
			],
			"startBinding": {
				"elementId": "sGpWLuqIA1id6Vw5DQL0",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "IjHGb3CXlMaXZjljENUh",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false,
			"hasTextLink": false
		},
		{
			"id": "RHHJEYXg4JdpmrcXgGCJ",
			"type": "rectangle",
			"x": 1664.7186824253627,
			"y": 1167,
			"width": 753.6453247070312,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"seed": 119682499,
			"version": 4,
			"versionNonce": 541956645,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "1WREHOwc"
				},
				{
					"id": "hpZW8mbZ",
					"type": "arrow"
				},
				{
					"id": "QwG7xaPZ",
					"type": "arrow"
				}
			],
			"updated": 1795221181104,
			"created": 1795300000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"index": "b07",
			"hasTextLink": false
		},
		{
			"id": "1WREHOwc",
			"type": "text",
			"x": 1689.7186824253627,
			"y": 1180,
			"width": 703.6453247070312,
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
			"index": "b08",
			"roundness": null,
			"seed": 1260592875,
			"version": 267,
			"versionNonce": 698780165,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795215883426,
			"created": 1795213914784,
			"locked": false,
			"text": "VLSM: Chia thành các subnet kích thước khác nhau ",
			"rawText": "VLSM: Chia thành các subnet kích thước khác nhau ",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "RHHJEYXg4JdpmrcXgGCJ",
			"originalText": "VLSM: Chia thành các subnet kích thước khác nhau ",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "QwG7xaPZ",
			"type": "arrow",
			"x": 1520.7186824253627,
			"y": 893.5723597197299,
			"width": 500.11637041320705,
			"height": 267.9276402802701,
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
			"index": "b09",
			"roundness": {
				"type": 2
			},
			"seed": 1670108299,
			"version": 593,
			"versionNonce": 1546177957,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221189533,
			"created": 1795213935223,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					204.51244686521977,
					189.69414712040123
				],
				[
					500.11637041320705,
					267.9276402802701
				]
			],
			"startBinding": {
				"elementId": "zV8fUkkibjL5DZPjN0ME",
				"mode": "orbit",
				"fixedPoint": [
					0.9999999999999998,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "RHHJEYXg4JdpmrcXgGCJ",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					0
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false,
			"hasTextLink": false
		},
		{
			"id": "CuNGMGmSrCGIZEG8pSH4",
			"type": "rectangle",
			"x": 2568.364007132394,
			"y": 1149.5,
			"width": 638,
			"height": 220,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"seed": 1114940396,
			"version": 4,
			"versionNonce": 485414571,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "zVG4bp2N"
				},
				{
					"id": "hpZW8mbZ",
					"type": "arrow"
				},
				{
					"id": "5luMu57m",
					"type": "arrow"
				},
				{
					"id": "4gi4piUf",
					"type": "arrow"
				},
				{
					"id": "gB18AIYT",
					"type": "arrow"
				}
			],
			"updated": 1795221076940,
			"created": 1795300000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"roughness": 0,
			"index": "b0A",
			"hasTextLink": false
		},
		{
			"id": "zVG4bp2N",
			"type": "text",
			"x": 2573.364007132394,
			"y": 1224.5,
			"width": 536.0318603515625,
			"height": 70,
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
			"index": "b0B",
			"roundness": null,
			"seed": 272612133,
			"version": 352,
			"versionNonce": 1922474155,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076942,
			"created": 1795213944264,
			"locked": false,
			"text": "VD: Dải mẹ 192.168.0.0/22\nchia cho 3 phòng ban có 50, 20, 10 máy",
			"rawText": "VD: Dải mẹ 192.168.0.0/22\nchia cho 3 phòng ban có 50, 20, 10 máy",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "CuNGMGmSrCGIZEG8pSH4",
			"originalText": "VD: Dải mẹ 192.168.0.0/22\nchia cho 3 phòng ban có 50, 20, 10 máy",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "hpZW8mbZ",
			"type": "arrow",
			"x": 2423.8640071323944,
			"y": 1199.7800163333336,
			"width": 138.49999999999955,
			"height": 57.261347666666325,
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
			"index": "b0C",
			"roundness": {
				"type": 2
			},
			"seed": 371071883,
			"version": 171,
			"versionNonce": 1811108683,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076955,
			"created": 1795214069931,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					138.49999999999955,
					57.261347666666325
				]
			],
			"startBinding": {
				"elementId": "RHHJEYXg4JdpmrcXgGCJ",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "CuNGMGmSrCGIZEG8pSH4",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"hasTextLink": false,
			"moveMidPointsWithElement": false
		},
		{
			"type": "ellipse",
			"version": 509,
			"versionNonce": 1112928933,
			"isDeleted": false,
			"id": "h0-63WeQoO9hfQBrr6afV",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -1987.1837245559798,
			"y": -1621.2243484028381,
			"strokeColor": "transparent",
			"backgroundColor": "transparent",
			"width": 78.0993216705532,
			"height": 55.04798003210792,
			"seed": 1589843403,
			"groupIds": [
				"xMOQLRWZBFmR8wepIR_kQ"
			],
			"boundElements": [
				{
					"id": "0nT0RFa1",
					"type": "arrow"
				}
			],
			"updated": 1795221082068,
			"index": "b0D",
			"frameId": null,
			"roundness": null,
			"created": 1795215615190,
			"link": null,
			"hasTextLink": false,
			"locked": false
		},
		{
			"type": "line",
			"version": 1159,
			"versionNonce": 1394068325,
			"isDeleted": false,
			"id": "xAhNKYLXFRqDgQZMQ9LLE",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -1986.7070926760573,
			"y": -1599.1827057614091,
			"strokeColor": "#495057",
			"backgroundColor": "#ced4da",
			"width": 76.2912166506336,
			"height": 55.40705416424723,
			"seed": 1091839083,
			"groupIds": [
				"IKiLS25j-F_tSm92LS_Kb",
				"xMOQLRWZBFmR8wepIR_kQ"
			],
			"boundElements": [],
			"updated": 1795215615190,
			"startBinding": null,
			"endBinding": null,
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"points": [
				[
					0,
					0
				],
				[
					0.11421566210438161,
					9.422956987448126
				],
				[
					39.14031821739571,
					32.14370216239012
				],
				[
					75.79154642490452,
					8.375719647746127
				],
				[
					76.2912166506336,
					-0.7329758210798047
				],
				[
					37.57926092607686,
					-23.26335200185711
				],
				[
					0,
					0
				]
			],
			"index": "b0E",
			"frameId": null,
			"roundness": null,
			"created": 1795215615190,
			"link": null,
			"hasTextLink": false,
			"locked": false,
			"polygon": false
		},
		{
			"type": "line",
			"version": 796,
			"versionNonce": 1672005995,
			"isDeleted": false,
			"id": "NHOczWkoks82EniQVq6r0",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -1986.3161435665431,
			"y": -1598.882579458968,
			"strokeColor": "#495057",
			"backgroundColor": "#ced4da",
			"width": 75.44645745680035,
			"height": 23.965648782208696,
			"seed": 1602903819,
			"groupIds": [
				"IKiLS25j-F_tSm92LS_Kb",
				"xMOQLRWZBFmR8wepIR_kQ"
			],
			"boundElements": [],
			"updated": 1795215615190,
			"startBinding": null,
			"endBinding": null,
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"points": [
				[
					0,
					0
				],
				[
					38.44304876048513,
					22.807791716704937
				],
				[
					75.44645745680035,
					-1.1578570655037597
				]
			],
			"index": "b0F",
			"frameId": null,
			"roundness": null,
			"created": 1795215615190,
			"link": null,
			"hasTextLink": false,
			"locked": false,
			"polygon": false
		},
		{
			"type": "line",
			"version": 760,
			"versionNonce": 523441861,
			"isDeleted": false,
			"id": "qbnapLQt0nZYNCzZbdR20",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -1947.740949435721,
			"y": -1567.3753952422678,
			"strokeColor": "#495057",
			"backgroundColor": "#ced4da",
			"width": 0.177311235298596,
			"height": 8.031860957629895,
			"seed": 1419789739,
			"groupIds": [
				"IKiLS25j-F_tSm92LS_Kb",
				"xMOQLRWZBFmR8wepIR_kQ"
			],
			"boundElements": [],
			"updated": 1795215615190,
			"startBinding": null,
			"endBinding": null,
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"points": [
				[
					0,
					0
				],
				[
					-0.177311235298596,
					-8.031860957629895
				]
			],
			"index": "b0G",
			"frameId": null,
			"roundness": null,
			"created": 1795215615190,
			"link": null,
			"hasTextLink": false,
			"locked": false,
			"polygon": false
		},
		{
			"type": "line",
			"version": 1433,
			"versionNonce": 1916953611,
			"isDeleted": false,
			"id": "rbwg_VVj_9YJ0BMTUe0Tx",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -1945.1300689424727,
			"y": -1602.7992246485555,
			"strokeColor": "#495057",
			"backgroundColor": "#495057",
			"width": 14.718429540091822,
			"height": 11.844837249656242,
			"seed": 125851723,
			"groupIds": [
				"xMOQLRWZBFmR8wepIR_kQ"
			],
			"boundElements": [],
			"updated": 1795215615190,
			"startBinding": null,
			"endBinding": null,
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"points": [
				[
					0,
					0
				],
				[
					-7.793075645559416,
					-6.11306230205911
				],
				[
					-11.309973383720637,
					-2.9619926037386852
				],
				[
					-11.387173043440452,
					-11.844837249656242
				],
				[
					-1.598344647608911,
					-11.130641039975357
				],
				[
					-4.888912619418325,
					-8.593509626451295
				],
				[
					3.331256496651371,
					-3.0601420224416653
				],
				[
					0,
					0
				]
			],
			"index": "b0H",
			"frameId": null,
			"roundness": null,
			"created": 1795215615190,
			"link": null,
			"hasTextLink": false,
			"locked": false,
			"polygon": false
		},
		{
			"type": "line",
			"version": 1439,
			"versionNonce": 344847909,
			"isDeleted": false,
			"id": "x6E9BnfPeqaNl4L8x_Z7v",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -1960.4643927360496,
			"y": -1592.6887685005827,
			"strokeColor": "#495057",
			"backgroundColor": "#495057",
			"width": 14.718429540091822,
			"height": 11.844837249656242,
			"seed": 369432299,
			"groupIds": [
				"xMOQLRWZBFmR8wepIR_kQ"
			],
			"boundElements": [],
			"updated": 1795215615190,
			"startBinding": null,
			"endBinding": null,
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"points": [
				[
					0,
					0
				],
				[
					-7.793075645559416,
					-6.11306230205911
				],
				[
					-11.309973383720637,
					-2.9619926037386852
				],
				[
					-11.387173043440452,
					-11.844837249656242
				],
				[
					-1.598344647608911,
					-11.130641039975357
				],
				[
					-4.888912619418325,
					-8.593509626451295
				],
				[
					3.331256496651371,
					-3.0601420224416653
				],
				[
					0,
					0
				]
			],
			"index": "b0I",
			"frameId": null,
			"roundness": null,
			"created": 1795215615190,
			"link": null,
			"hasTextLink": false,
			"locked": false,
			"polygon": false
		},
		{
			"type": "line",
			"version": 1497,
			"versionNonce": 1007659691,
			"isDeleted": false,
			"id": "YtUgLid3rB6jAGiOCvmQ0",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 3.141592653589793,
			"x": -1941.297925213695,
			"y": -1585.9576876445176,
			"strokeColor": "#495057",
			"backgroundColor": "#495057",
			"width": 14.718429540091822,
			"height": 11.844837249656242,
			"seed": 2126053771,
			"groupIds": [
				"xMOQLRWZBFmR8wepIR_kQ"
			],
			"boundElements": [],
			"updated": 1795215615190,
			"startBinding": null,
			"endBinding": null,
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"points": [
				[
					0,
					0
				],
				[
					-7.793075645559416,
					-6.11306230205911
				],
				[
					-11.309973383720637,
					-2.9619926037386852
				],
				[
					-11.387173043440452,
					-11.844837249656242
				],
				[
					-1.598344647608911,
					-11.130641039975357
				],
				[
					-4.888912619418325,
					-8.593509626451295
				],
				[
					3.331256496651371,
					-3.0601420224416653
				],
				[
					0,
					0
				]
			],
			"index": "b0J",
			"frameId": null,
			"roundness": null,
			"created": 1795215615190,
			"link": null,
			"hasTextLink": false,
			"locked": false,
			"polygon": false
		},
		{
			"type": "line",
			"version": 1512,
			"versionNonce": 236317061,
			"isDeleted": false,
			"id": "FSwG7TOba3PWwgHg4DTGB",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 3.141592653589793,
			"x": -1926.923074571928,
			"y": -1595.084576940877,
			"strokeColor": "#495057",
			"backgroundColor": "#495057",
			"width": 14.718429540091822,
			"height": 11.844837249656242,
			"seed": 181835819,
			"groupIds": [
				"xMOQLRWZBFmR8wepIR_kQ"
			],
			"boundElements": [],
			"updated": 1795215615190,
			"startBinding": null,
			"endBinding": null,
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"points": [
				[
					0,
					0
				],
				[
					-7.793075645559416,
					-6.11306230205911
				],
				[
					-11.309973383720637,
					-2.9619926037386852
				],
				[
					-11.387173043440452,
					-11.844837249656242
				],
				[
					-1.598344647608911,
					-11.130641039975357
				],
				[
					-4.888912619418325,
					-8.593509626451295
				],
				[
					3.331256496651371,
					-3.0601420224416653
				],
				[
					0,
					0
				]
			],
			"index": "b0K",
			"frameId": null,
			"roundness": null,
			"created": 1795215615190,
			"link": null,
			"hasTextLink": false,
			"locked": false,
			"polygon": false
		},
		{
			"type": "line",
			"version": 2804,
			"versionNonce": 630543621,
			"isDeleted": false,
			"id": "6aQm6iYrE2Ud61GOUX8_F",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -1979.8932583482538,
			"y": -1136.4368632354824,
			"strokeColor": "#495057",
			"backgroundColor": "#ced4da",
			"width": 67.51988661992566,
			"height": 42.52159828877349,
			"seed": 1229614277,
			"groupIds": [
				"oBf4pWe3ppy0i1qRGQnsr"
			],
			"boundElements": [],
			"updated": 1795215617129,
			"startBinding": null,
			"endBinding": null,
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"points": [
				[
					0,
					0
				],
				[
					-3.492407928616922,
					3.186056355930977
				],
				[
					-3.7374891867654236,
					7.5668838453363545
				],
				[
					-3.2487919337338624,
					17.707120901232642
				],
				[
					-1.9606500651884953,
					23.03763826596361
				],
				[
					1.1958700809232037,
					27.142749339952157
				],
				[
					5.800575559070293,
					31.3549418655951
				],
				[
					11.452762075121491,
					34.05767874466663
				],
				[
					18.01347247391849,
					35.904404318762595
				],
				[
					28.061804058008835,
					37.12981060950537
				],
				[
					37.86505438395099,
					36.70091840774548
				],
				[
					48.83244068609838,
					33.88523242218446
				],
				[
					57.62582976962708,
					28.947659408082156
				],
				[
					62.98515071254394,
					22.51500901331588
				],
				[
					63.78239743316023,
					17.58458027215863
				],
				[
					63.75176227589162,
					3.1554211986624443
				],
				[
					61.39285516621165,
					0.06127031453706655
				],
				[
					53.305173647309594,
					-1.2254062907428291
				],
				[
					12.31533322196453,
					-5.391787679268121
				],
				[
					0,
					0
				]
			],
			"index": "b0L",
			"frameId": null,
			"roundness": {
				"type": 2
			},
			"created": 1795215617129,
			"link": null,
			"hasTextLink": false,
			"locked": false,
			"polygon": false
		},
		{
			"type": "ellipse",
			"version": 972,
			"versionNonce": 1353698213,
			"isDeleted": false,
			"id": "WVfMgP3pKsRhtGqfqJrnI",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -1983.8947557130778,
			"y": -1154.084735053291,
			"strokeColor": "#495057",
			"backgroundColor": "#ced4da",
			"width": 67.97662896465694,
			"height": 42.710979260978974,
			"seed": 1833602085,
			"groupIds": [
				"oBf4pWe3ppy0i1qRGQnsr"
			],
			"boundElements": [
				{
					"id": "aQ2vcU9F",
					"type": "arrow"
				}
			],
			"updated": 1795221076940,
			"index": "b0M",
			"frameId": null,
			"roundness": null,
			"created": 1795215617129,
			"link": null,
			"hasTextLink": false,
			"locked": false
		},
		{
			"type": "line",
			"version": 2194,
			"versionNonce": 143551589,
			"isDeleted": false,
			"id": "H34eAv67H3Gh8YjjJmpMI",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 3.141592653589793,
			"x": -1958.9951836517362,
			"y": -1135.6780620342615,
			"strokeColor": "#495057",
			"backgroundColor": "#495057",
			"width": 16.679910465140814,
			"height": 12.67339451086911,
			"seed": 248496005,
			"groupIds": [
				"oBf4pWe3ppy0i1qRGQnsr"
			],
			"boundElements": [],
			"updated": 1795215617129,
			"startBinding": null,
			"endBinding": null,
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"points": [
				[
					0,
					0
				],
				[
					-7.746360818647345,
					-6.278424194165094
				],
				[
					-11.670181423616022,
					-4.003483654025771
				],
				[
					-11.756313474661507,
					-12.67339451086911
				],
				[
					-0.8348680936116399,
					-11.87656218528622
				],
				[
					-4.506171432839819,
					-9.045871827168456
				],
				[
					4.923596990479309,
					-2.355297308908259
				],
				[
					0,
					0
				]
			],
			"index": "b0N",
			"frameId": null,
			"roundness": null,
			"created": 1795215617129,
			"link": null,
			"hasTextLink": false,
			"locked": false,
			"polygon": false
		},
		{
			"type": "line",
			"version": 2048,
			"versionNonce": 1596504171,
			"isDeleted": false,
			"id": "GZOqBHsNbGXjoAIQANP_x",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -1935.3290613071508,
			"y": -1117.5726189320353,
			"strokeColor": "#495057",
			"backgroundColor": "#495057",
			"width": 16.11559478975416,
			"height": 12.96922317330706,
			"seed": 1679263461,
			"groupIds": [
				"oBf4pWe3ppy0i1qRGQnsr"
			],
			"boundElements": [],
			"updated": 1795215617129,
			"startBinding": null,
			"endBinding": null,
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"points": [
				[
					0,
					0
				],
				[
					-8.53284305418864,
					-6.693352352311601
				],
				[
					-12.383586688951164,
					-3.2431634395556355
				],
				[
					-12.468114622489345,
					-12.96922317330706
				],
				[
					-1.7500695033443732,
					-12.187230999193366
				],
				[
					-5.35299873688629,
					-9.409259227318111
				],
				[
					3.6474801672648143,
					-3.3506298140325192
				],
				[
					0,
					0
				]
			],
			"index": "b0O",
			"frameId": null,
			"roundness": null,
			"created": 1795215617129,
			"link": null,
			"hasTextLink": false,
			"locked": false,
			"polygon": false
		},
		{
			"type": "line",
			"version": 2263,
			"versionNonce": 254646213,
			"isDeleted": false,
			"id": "cHhNotvIaWdxzGYA1Mv5z",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 3.141592653589793,
			"x": -1966.1355385198322,
			"y": -1118.228729376407,
			"strokeColor": "#495057",
			"backgroundColor": "#495057",
			"width": 16.11559478975416,
			"height": 12.96922317330706,
			"seed": 2142200389,
			"groupIds": [
				"oBf4pWe3ppy0i1qRGQnsr"
			],
			"boundElements": [],
			"updated": 1795215617129,
			"startBinding": null,
			"endBinding": null,
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"points": [
				[
					0,
					0
				],
				[
					8.53284305418862,
					-6.693352352311617
				],
				[
					12.38358668895114,
					-3.2431634395556337
				],
				[
					12.468114622489335,
					-12.96922317330706
				],
				[
					1.7500695033443556,
					-12.187230999193353
				],
				[
					5.352998736886278,
					-9.409259227318092
				],
				[
					-3.6474801672648236,
					-3.3506298140325406
				],
				[
					0,
					0
				]
			],
			"index": "b0P",
			"frameId": null,
			"roundness": null,
			"created": 1795215617129,
			"link": null,
			"hasTextLink": false,
			"locked": false,
			"polygon": false
		},
		{
			"type": "line",
			"version": 2308,
			"versionNonce": 1978430219,
			"isDeleted": false,
			"id": "Jf_4ebXA7uM0JWrjr24Va",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -1945.6056980269163,
			"y": -1134.4340710013498,
			"strokeColor": "#495057",
			"backgroundColor": "#495057",
			"width": 16.11559478975416,
			"height": 12.96922317330706,
			"seed": 1182060965,
			"groupIds": [
				"oBf4pWe3ppy0i1qRGQnsr"
			],
			"boundElements": [],
			"updated": 1795215617129,
			"startBinding": null,
			"endBinding": null,
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"points": [
				[
					0,
					0
				],
				[
					8.53284305418862,
					-6.693352352311617
				],
				[
					12.38358668895114,
					-3.2431634395556337
				],
				[
					12.468114622489335,
					-12.96922317330706
				],
				[
					1.7500695033443556,
					-12.187230999193353
				],
				[
					5.352998736886278,
					-9.409259227318092
				],
				[
					-3.6474801672648236,
					-3.3506298140325406
				],
				[
					0,
					0
				]
			],
			"index": "b0Q",
			"frameId": null,
			"roundness": null,
			"created": 1795215617129,
			"link": null,
			"hasTextLink": false,
			"locked": false,
			"polygon": false
		},
		{
			"id": "1CiAhzCueQpBenQtYh5X",
			"type": "rectangle",
			"x": -2033.1340637207031,
			"y": -1523.7756515971619,
			"width": 170,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"seed": 663343194,
			"version": 3,
			"versionNonce": 1333145643,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "1HAklEWc"
				},
				{
					"id": "xz2knrTm",
					"type": "arrow"
				},
				{
					"id": "APyhzAna",
					"type": "arrow"
				},
				{
					"id": "4bnlz2MP",
					"type": "arrow"
				}
			],
			"updated": 1795221076940,
			"created": 1795300000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffc9c9",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"index": "b0R",
			"hasTextLink": false
		},
		{
			"id": "1HAklEWc",
			"type": "text",
			"x": -1992.696044921875,
			"y": -1510.7756515971619,
			"width": 89.12396240234375,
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
			"seed": 913736293,
			"version": 31,
			"versionNonce": 1042107429,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795215758852,
			"created": 1795215625283,
			"locked": false,
			"text": "Switch",
			"rawText": "Switch",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "1CiAhzCueQpBenQtYh5X",
			"originalText": "Switch",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "jq4i9DoV8gz4FkQ1okTB",
			"type": "rectangle",
			"x": -2033.1340637207031,
			"y": -1073.915264946709,
			"width": 170,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"seed": 1734349672,
			"version": 15,
			"versionNonce": 330161611,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "B5AxUY6O"
				},
				{
					"id": "ioEJP2NN",
					"type": "arrow"
				},
				{
					"id": "n66nVber",
					"type": "arrow"
				},
				{
					"id": "qA05MFsH",
					"type": "arrow"
				},
				{
					"id": "NlEXs5rb",
					"type": "arrow"
				}
			],
			"updated": 1795221119628,
			"created": 1795300000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffc9c9",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"index": "b0T",
			"hasTextLink": false
		},
		{
			"id": "B5AxUY6O",
			"type": "text",
			"x": -1995.5380401611328,
			"y": -1060.915264946709,
			"width": 94.80795288085938,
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
			"index": "b0U",
			"roundness": null,
			"seed": 1043337029,
			"version": 22,
			"versionNonce": 2013149765,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795215846999,
			"created": 1795215633256,
			"locked": false,
			"text": "Router",
			"rawText": "Router",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "jq4i9DoV8gz4FkQ1okTB",
			"originalText": "Router",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "AmwufUxbvJDCTbyvHNsG",
			"type": "rectangle",
			"x": -2656.990215110548,
			"y": -1324.0327742797333,
			"width": 353.73187255859375,
			"height": 71,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"seed": 276126872,
			"version": 29,
			"versionNonce": 1558306699,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "hrxocvSh"
				},
				{
					"id": "aQ2vcU9F",
					"type": "arrow"
				},
				{
					"id": "0nT0RFa1",
					"type": "arrow"
				}
			],
			"updated": 1795221082068,
			"created": 1795300000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#a5d8ff",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"roughness": 1,
			"index": "b0UV",
			"hasTextLink": false
		},
		{
			"id": "hrxocvSh",
			"type": "text",
			"x": -2631.990215110548,
			"y": -1311.0327742797333,
			"width": 303.73187255859375,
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
			"index": "b0V",
			"roundness": null,
			"seed": 613348581,
			"version": 51,
			"versionNonce": 2079332875,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076941,
			"created": 1795215639359,
			"locked": false,
			"text": "Switch vs Router",
			"rawText": "Switch vs Router",
			"fontSize": 36,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "AmwufUxbvJDCTbyvHNsG",
			"originalText": "Switch vs Router",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "0nT0RFa1",
			"type": "arrow",
			"x": -2297.258342551954,
			"y": -1294.3186578715938,
			"width": 305.0575671186434,
			"height": 294.5322468152028,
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
			"index": "b0X",
			"roundness": {
				"type": 2
			},
			"seed": 1993303787,
			"version": 134,
			"versionNonce": 77875435,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221083879,
			"created": 1795215645254,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					305.0575671186434,
					-294.5322468152028
				]
			],
			"startBinding": {
				"elementId": "AmwufUxbvJDCTbyvHNsG",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "h0-63WeQoO9hfQBrr6afV",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"hasTextLink": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "aQ2vcU9F",
			"type": "arrow",
			"x": -2297.2583425519542,
			"y": -1285.5985897959258,
			"width": 307.5764735906034,
			"height": 150.0503872385409,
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
			"index": "b0Y",
			"roundness": {
				"type": 2
			},
			"seed": 657548683,
			"version": 60,
			"versionNonce": 1803831755,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076939,
			"created": 1795215647478,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					307.5764735906034,
					150.0503872385409
				]
			],
			"startBinding": {
				"elementId": "AmwufUxbvJDCTbyvHNsG",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "WVfMgP3pKsRhtGqfqJrnI",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"hasTextLink": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "6Yo4gfqrc5XlrWi0B26R",
			"type": "rectangle",
			"x": -1723.1340637207031,
			"y": -1703.5,
			"width": 466,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"seed": 1110717269,
			"version": 3,
			"versionNonce": 1741874789,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "aiQylOD5"
				},
				{
					"id": "xz2knrTm",
					"type": "arrow"
				}
			],
			"updated": 1795221076940,
			"created": 1795300000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"index": "b0Z",
			"hasTextLink": false
		},
		{
			"id": "aiQylOD5",
			"type": "text",
			"x": -1687.0579986572266,
			"y": -1690.5,
			"width": 393.8478698730469,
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
			"index": "b0a",
			"roundness": null,
			"seed": 1575125989,
			"version": 333,
			"versionNonce": 487163115,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795220220810,
			"created": 1795215681735,
			"locked": false,
			"text": "Layer 2 – dùng MAC address",
			"rawText": "Layer 2 – dùng MAC address",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "6Yo4gfqrc5XlrWi0B26R",
			"originalText": "Layer 2 – dùng MAC address",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "xz2knrTm",
			"type": "arrow",
			"x": -1857.6340637207031,
			"y": -1500.3301509987014,
			"width": 129,
			"height": 165.60314959975767,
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
			"seed": 911092229,
			"version": 118,
			"versionNonce": 890653797,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076939,
			"created": 1795215758851,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					129,
					-165.60314959975767
				]
			],
			"startBinding": {
				"elementId": "1CiAhzCueQpBenQtYh5X",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "6Yo4gfqrc5XlrWi0B26R",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false,
			"hasTextLink": false
		},
		{
			"id": "jI6GKFSufrdZSlB5er8b",
			"type": "rectangle",
			"x": -1717.5691828772717,
			"y": -1293.8050390398107,
			"width": 398.52410919517143,
			"height": 57.740158196379525,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"seed": 380387730,
			"version": 184,
			"versionNonce": 754972773,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "7Cm4JDzN"
				},
				{
					"id": "NlEXs5rb",
					"type": "arrow"
				}
			],
			"updated": 1795221119628,
			"created": 1795300000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"index": "b0c",
			"hasTextLink": false
		},
		{
			"id": "7Cm4JDzN",
			"type": "text",
			"x": -1702.3510583333968,
			"y": -1282.434959941621,
			"width": 368.0878601074219,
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
			"seed": 1681030469,
			"version": 635,
			"versionNonce": 1601531461,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221119628,
			"created": 1795215764406,
			"locked": false,
			"text": "Layer 3 – dùng IP address",
			"rawText": "Layer 3 – dùng IP address",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "jI6GKFSufrdZSlB5er8b",
			"originalText": "Layer 3 – dùng IP address",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "NlEXs5rb",
			"type": "arrow",
			"x": -1857.6340637207031,
			"y": -1051.7790417214203,
			"width": 134.56488084343164,
			"height": 204.78026742967018,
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
			"index": "b0e",
			"roundness": {
				"type": 2
			},
			"seed": 1621779493,
			"version": 332,
			"versionNonce": 261309579,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221119628,
			"created": 1795215846999,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					134.56488084343164,
					-204.78026742967018
				]
			],
			"startBinding": {
				"elementId": "jq4i9DoV8gz4FkQ1okTB",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "jI6GKFSufrdZSlB5er8b",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false,
			"hasTextLink": false
		},
		{
			"id": "6eUPNOt8",
			"type": "arrow",
			"x": 752.1999359130859,
			"y": -242.7301233614723,
			"width": 389.49098107928603,
			"height": 193.76987663852776,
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
			"index": "b0f",
			"roundness": {
				"type": 2
			},
			"seed": 550723947,
			"version": 206,
			"versionNonce": 1134836261,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221149484,
			"created": 1795215862465,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					389.49098107928603,
					-193.76987663852776
				]
			],
			"startBinding": {
				"elementId": "4vUCsMehGAkWvj7FAc9Q",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "0zVZomHFwUbbYrEqmSM9",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					1
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"hasTextLink": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "gj9y1edL",
			"type": "arrow",
			"x": 752.1999359130859,
			"y": -234.40223333333319,
			"width": 138.5,
			"height": 140.80833333333334,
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
			"index": "b0g",
			"roundness": {
				"type": 2
			},
			"seed": 2125710155,
			"version": 75,
			"versionNonce": 1821283083,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076939,
			"created": 1795215888482,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					138.5,
					140.80833333333334
				]
			],
			"startBinding": {
				"elementId": "4vUCsMehGAkWvj7FAc9Q",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "Z7Uw9xfogoEmvnEN5N1a",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"hasTextLink": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "tHnto2WW",
			"type": "arrow",
			"x": 567.3150591334545,
			"y": -204,
			"width": 546.4905468018803,
			"height": 413,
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
			"index": "b0h",
			"roundness": {
				"type": 2
			},
			"seed": 1760748491,
			"version": 59,
			"versionNonce": 1470117669,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076939,
			"created": 1795215890560,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					546.4905468018803,
					413
				]
			],
			"startBinding": {
				"elementId": "4vUCsMehGAkWvj7FAc9Q",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					1
				]
			},
			"endBinding": {
				"elementId": "WfHphaPK",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					0
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"hasTextLink": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "UprPXYqj",
			"type": "arrow",
			"x": 563.3815355999997,
			"y": -204,
			"width": 638.7413620480753,
			"height": 1050.5,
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
			"index": "b0i",
			"roundness": {
				"type": 2
			},
			"seed": 744951915,
			"version": 87,
			"versionNonce": 452852139,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076939,
			"created": 1795215895070,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					638.7413620480753,
					1050.5
				]
			],
			"startBinding": {
				"elementId": "4vUCsMehGAkWvj7FAc9Q",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					1
				]
			},
			"endBinding": {
				"elementId": "zV8fUkkibjL5DZPjN0ME",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					0
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"hasTextLink": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "fM2oeq3hDavJA76rNicH",
			"type": "rectangle",
			"x": -504.7978951590402,
			"y": 334.5,
			"width": 489.5957903180804,
			"height": 71,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"seed": 1024075532,
			"version": 3,
			"versionNonce": 1228661931,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "GVzN9Ice"
				},
				{
					"id": "INHxw8Ds",
					"type": "arrow"
				},
				{
					"id": "wGVhdle9",
					"type": "arrow"
				}
			],
			"updated": 1795221076940,
			"created": 1795300000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#a5d8ff",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"roughness": 1,
			"index": "b0j",
			"hasTextLink": false
		},
		{
			"id": "GVzN9Ice",
			"type": "text",
			"x": -479.79791259765625,
			"y": 347.5,
			"width": 439.5958251953125,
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
			"index": "b0k",
			"roundness": null,
			"seed": 848151845,
			"version": 188,
			"versionNonce": 76297637,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795216211323,
			"created": 1795216168311,
			"locked": false,
			"text": "How to forward Packet? ",
			"rawText": "How to forward Packet? ",
			"fontSize": 36,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "fM2oeq3hDavJA76rNicH",
			"originalText": "How to forward Packet? ",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "W83q8VP9",
			"type": "rectangle",
			"x": -501.6589660644531,
			"y": 523,
			"width": 240.7358856201172,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"seed": 78009938,
			"version": 4,
			"versionNonce": 1898624811,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "3wo9ZPdE"
				},
				{
					"id": "wGVhdle9",
					"type": "arrow"
				},
				{
					"id": "3SitvU0A",
					"type": "arrow"
				},
				{
					"id": "ALCOfT1N",
					"type": "arrow"
				}
			],
			"updated": 1795221076940,
			"created": 1795300000000,
			"link": "[[Routing-table]]",
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"index": "b0l",
			"hasTextLink": false
		},
		{
			"id": "3wo9ZPdE",
			"type": "text",
			"x": -476.6589660644531,
			"y": 536,
			"width": 190.7358856201172,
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
			"index": "b0m",
			"roundness": null,
			"seed": 2146715557,
			"version": 29,
			"versionNonce": 1222227269,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795216601633,
			"created": 1795216198825,
			"locked": false,
			"text": "Routing Table",
			"rawText": "Routing Table",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "W83q8VP9",
			"originalText": "Routing Table",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "INHxw8Ds",
			"type": "arrow",
			"x": -5.437545701720734,
			"y": 55.5,
			"width": 249.04008623066156,
			"height": 273.00000000000006,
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
			"seed": 115232453,
			"version": 53,
			"versionNonce": 389548677,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076939,
			"created": 1795216208992,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					-249.04008623066156,
					273.00000000000006
				]
			],
			"startBinding": {
				"elementId": "u8jzPde0IgxLd6GncfBA",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					1
				]
			},
			"endBinding": {
				"elementId": "fM2oeq3hDavJA76rNicH",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					0
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"hasTextLink": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "wGVhdle9",
			"type": "arrow",
			"x": -266.14589536113147,
			"y": 411.5,
			"width": 109.44243727621807,
			"height": 106,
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
			"seed": 1944888197,
			"version": 61,
			"versionNonce": 537365579,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076939,
			"created": 1795216211322,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					-109.44243727621807,
					106
				]
			],
			"startBinding": {
				"elementId": "fM2oeq3hDavJA76rNicH",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					1
				]
			},
			"endBinding": {
				"elementId": "W83q8VP9",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					0
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"hasTextLink": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "cabUGJmGEp7CgQ0PBQFI",
			"type": "rectangle",
			"x": -140.92308044433594,
			"y": 505.5,
			"width": 750,
			"height": 96,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"seed": 1688291830,
			"version": 3,
			"versionNonce": 1574826565,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "yWDOdoL0"
				},
				{
					"id": "3SitvU0A",
					"type": "arrow"
				}
			],
			"updated": 1795221076940,
			"created": 1795300000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"index": "b0p",
			"hasTextLink": false
		},
		{
			"id": "yWDOdoL0",
			"type": "text",
			"x": -135.92308044433594,
			"y": 518.5,
			"width": 645.6661987304688,
			"height": 70,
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
			"index": "b0q",
			"roundness": null,
			"seed": 863747179,
			"version": 368,
			"versionNonce": 1866363365,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076939,
			"created": 1795216368347,
			"locked": false,
			"text": "Default route: 0.0.0.0/0 match mọi IP\n→ gửi tới default gateway (next hop mặc định)",
			"rawText": "Default route: 0.0.0.0/0 match mọi IP\n→ gửi tới default gateway (next hop mặc định)",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "cabUGJmGEp7CgQ0PBQFI",
			"originalText": "Default route: 0.0.0.0/0 match mọi IP\n→ gửi tới default gateway (next hop mặc định)",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "3SitvU0A",
			"type": "arrow",
			"x": -255.42308044433594,
			"y": 553.5062604166666,
			"width": 109,
			"height": 0.0031791666667686513,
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
			"index": "b0r",
			"roundness": {
				"type": 2
			},
			"seed": 2115107557,
			"version": 109,
			"versionNonce": 2139474667,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076939,
			"created": 1795216451718,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					109,
					0.0031791666667686513
				]
			],
			"startBinding": {
				"elementId": "W83q8VP9",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "cabUGJmGEp7CgQ0PBQFI",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false,
			"hasTextLink": false
		},
		{
			"id": "Snovm14TUOizwd1iaeOV",
			"type": "rectangle",
			"x": -575.9030838012695,
			"y": 701.5,
			"width": 389.22412109375,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"seed": 1097767345,
			"version": 3,
			"versionNonce": 870074795,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "GQ4KOsbZ"
				},
				{
					"id": "ALCOfT1N",
					"type": "arrow"
				},
				{
					"id": "8KToGnu9",
					"type": "arrow"
				},
				{
					"id": "aeGHZIbC",
					"type": "arrow"
				}
			],
			"updated": 1795221076940,
			"created": 1795300000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"index": "b0s",
			"hasTextLink": false
		},
		{
			"id": "GQ4KOsbZ",
			"type": "text",
			"x": -550.9030838012695,
			"y": 714.5,
			"width": 339.22412109375,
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
			"index": "b0t",
			"roundness": null,
			"seed": 706994661,
			"version": 64,
			"versionNonce": 448578661,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795216620600,
			"created": 1795216591142,
			"locked": false,
			"text": "Cấu hình Routing Table? ",
			"rawText": "Cấu hình Routing Table? ",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "Snovm14TUOizwd1iaeOV",
			"originalText": "Cấu hình Routing Table? ",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "ALCOfT1N",
			"type": "arrow",
			"x": -381.2662546145175,
			"y": 589.5,
			"width": 0.013458720917412847,
			"height": 106.5,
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
			"index": "b0u",
			"roundness": {
				"type": 2
			},
			"seed": 159645477,
			"version": 37,
			"versionNonce": 2093018437,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076939,
			"created": 1795216601633,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					0.013458720917412847,
					106.5
				]
			],
			"startBinding": {
				"elementId": "W83q8VP9",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					1
				]
			},
			"endBinding": {
				"elementId": "Snovm14TUOizwd1iaeOV",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					0
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"hasTextLink": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "kdfQ1y3GQsMpSscDlkrC",
			"type": "rectangle",
			"x": -1129.076919555664,
			"y": 862.5,
			"width": 251.9918975830078,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"seed": 15559427,
			"version": 3,
			"versionNonce": 1502881733,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "3HMB1RbZ"
				},
				{
					"id": "8KToGnu9",
					"type": "arrow"
				}
			],
			"updated": 1795221076940,
			"created": 1795300000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"index": "b0v",
			"hasTextLink": false
		},
		{
			"id": "3HMB1RbZ",
			"type": "text",
			"x": -1104.076919555664,
			"y": 875.5,
			"width": 201.9918975830078,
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
			"index": "b0w",
			"roundness": null,
			"seed": 1410330789,
			"version": 22,
			"versionNonce": 1620424741,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795216611757,
			"created": 1795216605873,
			"locked": false,
			"text": "Static Routing",
			"rawText": "Static Routing",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "kdfQ1y3GQsMpSscDlkrC",
			"originalText": "Static Routing",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "8KToGnu9",
			"type": "arrow",
			"x": -581.4030838012695,
			"y": 734.946183344228,
			"width": 290.1819381713867,
			"height": 155.11983331154397,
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
			"index": "b0x",
			"roundness": {
				"type": 2
			},
			"seed": 2100135653,
			"version": 35,
			"versionNonce": 1577268619,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076939,
			"created": 1795216610983,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					-290.1819381713867,
					155.11983331154397
				]
			],
			"startBinding": {
				"elementId": "Snovm14TUOizwd1iaeOV",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "kdfQ1y3GQsMpSscDlkrC",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"hasTextLink": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "x9vJupc94tnwlavyfErG",
			"type": "rectangle",
			"x": -797.0850219726562,
			"y": 908,
			"width": 273.57989501953125,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"seed": 863202765,
			"version": 3,
			"versionNonce": 972069931,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "6ee1BBgm"
				},
				{
					"id": "aeGHZIbC",
					"type": "arrow"
				},
				{
					"id": "LyuZiC8D",
					"type": "arrow"
				},
				{
					"id": "8wb19YYu",
					"type": "arrow"
				}
			],
			"updated": 1795221076940,
			"created": 1795300000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"index": "b0y",
			"hasTextLink": false
		},
		{
			"id": "6ee1BBgm",
			"type": "text",
			"x": -772.0850219726562,
			"y": 921,
			"width": 223.57989501953125,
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
			"index": "b0z",
			"roundness": null,
			"seed": 1740494469,
			"version": 34,
			"versionNonce": 2003907557,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795216665488,
			"created": 1795216614864,
			"locked": false,
			"text": "Dynamic Routing",
			"rawText": "Dynamic Routing",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "x9vJupc94tnwlavyfErG",
			"originalText": "Dynamic Routing",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "aeGHZIbC",
			"type": "arrow",
			"x": -391.7990828764504,
			"y": 768,
			"width": 257.92165156277264,
			"height": 134.5,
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
			"index": "b10",
			"roundness": {
				"type": 2
			},
			"seed": 952023621,
			"version": 48,
			"versionNonce": 1595735205,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076939,
			"created": 1795216620600,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					-257.92165156277264,
					134.5
				]
			],
			"startBinding": {
				"elementId": "Snovm14TUOizwd1iaeOV",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					1
				]
			},
			"endBinding": {
				"elementId": "x9vJupc94tnwlavyfErG",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					0
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false,
			"hasTextLink": false
		},
		{
			"id": "GXafq0fjzLczbttOofL9",
			"type": "rectangle",
			"x": -403.505126953125,
			"y": 862.5,
			"width": 770,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"seed": 666802866,
			"version": 3,
			"versionNonce": 1539546437,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "tm3VGmuV"
				},
				{
					"id": "LyuZiC8D",
					"type": "arrow"
				}
			],
			"updated": 1795221076940,
			"created": 1795300000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"index": "b11",
			"hasTextLink": false
		},
		{
			"id": "tm3VGmuV",
			"type": "text",
			"x": -325.71527099609375,
			"y": 875.5,
			"width": 614.4202880859375,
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
			"index": "b12",
			"roundness": null,
			"seed": 2094282405,
			"version": 75,
			"versionNonce": 1289194117,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795216655430,
			"created": 1795216636617,
			"locked": false,
			"text": "OSPF: trong 1 AS (1 tổ chức: công ty, ISP...)",
			"rawText": "OSPF: trong 1 AS (1 tổ chức: công ty, ISP...)",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "GXafq0fjzLczbttOofL9",
			"originalText": "OSPF: trong 1 AS (1 tổ chức: công ty, ISP...)",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "LyuZiC8D",
			"type": "arrow",
			"x": -518.005126953125,
			"y": 936.4206833333333,
			"width": 109,
			"height": 41.32916666666665,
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
			"index": "b13",
			"roundness": {
				"type": 2
			},
			"seed": 485300171,
			"version": 65,
			"versionNonce": 1790594091,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076939,
			"created": 1795216646966,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					109,
					-41.32916666666665
				]
			],
			"startBinding": {
				"elementId": "x9vJupc94tnwlavyfErG",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "GXafq0fjzLczbttOofL9",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false,
			"hasTextLink": false
		},
		{
			"id": "WuUFjsUNPjc01T5GOBUS",
			"type": "rectangle",
			"x": -403.505126953125,
			"y": 953.5,
			"width": 610,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"seed": 598321627,
			"version": 3,
			"versionNonce": 269930501,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "xZPUdtdj"
				},
				{
					"id": "8wb19YYu",
					"type": "arrow"
				}
			],
			"updated": 1795221076940,
			"created": 1795300000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"index": "b14",
			"hasTextLink": false
		},
		{
			"id": "xZPUdtdj",
			"type": "text",
			"x": -348.9911651611328,
			"y": 966.5,
			"width": 500.9720764160156,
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
			"index": "b15",
			"roundness": null,
			"seed": 258870987,
			"version": 53,
			"versionNonce": 454629835,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795216668224,
			"created": 1795216657233,
			"locked": false,
			"text": "BGP: giữa các AS (vd: giữa các ISP)",
			"rawText": "BGP: giữa các AS (vd: giữa các ISP)",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "WuUFjsUNPjc01T5GOBUS",
			"originalText": "BGP: giữa các AS (vd: giữa các ISP)",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "8wb19YYu",
			"type": "arrow",
			"x": -518.005126953125,
			"y": 940.5915166666666,
			"width": 109,
			"height": 41.32916666666665,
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
			"index": "b16",
			"roundness": {
				"type": 2
			},
			"seed": 2064972229,
			"version": 70,
			"versionNonce": 1845501957,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076939,
			"created": 1795216665488,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					109,
					41.32916666666665
				]
			],
			"startBinding": {
				"elementId": "x9vJupc94tnwlavyfErG",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "WuUFjsUNPjc01T5GOBUS",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false,
			"hasTextLink": false
		},
		{
			"id": "0RLZ5TR9SPofbciOx9gy",
			"type": "rectangle",
			"x": -2469.211962018694,
			"y": 329.5,
			"width": 238.42392403738842,
			"height": 71,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"seed": 1938688888,
			"version": 3,
			"versionNonce": 392577003,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "a937h9Wt"
				},
				{
					"id": "ivMDn7et",
					"type": "arrow"
				},
				{
					"id": "BNjluJIl",
					"type": "arrow"
				}
			],
			"updated": 1795221076940,
			"created": 1795300000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#a5d8ff",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"roughness": 1,
			"index": "b17",
			"hasTextLink": false
		},
		{
			"id": "a937h9Wt",
			"type": "text",
			"x": -2444.211959838867,
			"y": 342.5,
			"width": 188.42391967773438,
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
			"index": "b18",
			"roundness": null,
			"seed": 1995509291,
			"version": 68,
			"versionNonce": 1099992197,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795216873034,
			"created": 1795216741030,
			"locked": false,
			"text": "Why NAT? ",
			"rawText": "Why NAT? ",
			"fontSize": 36,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "0RLZ5TR9SPofbciOx9gy",
			"originalText": "Why NAT? ",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "ivMDn7et",
			"type": "arrow",
			"x": -642.8999633789062,
			"y": 105.9035621580225,
			"width": 1581.8880746023992,
			"height": 258.12448821504387,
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
			"index": "b19",
			"roundness": {
				"type": 2
			},
			"seed": 1332596875,
			"version": 112,
			"versionNonce": 160796363,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076939,
			"created": 1795216748837,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					-1581.8880746023992,
					258.12448821504387
				]
			],
			"startBinding": {
				"elementId": "vSwMFLZDe1f8rESQedUS",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "0RLZ5TR9SPofbciOx9gy",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false,
			"hasTextLink": false
		},
		{
			"id": "nNlzm1B6",
			"type": "arrow",
			"x": -673.6999240451389,
			"y": -439.99390000000005,
			"width": 118.5,
			"height": 0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b1A",
			"roundness": {
				"type": 2
			},
			"seed": 172606795,
			"version": 73,
			"versionNonce": 795334501,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076939,
			"created": 1795216797308,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					-118.5,
					0
				]
			],
			"startBinding": {
				"elementId": "fJBd0Kh8oOOL8dKLzdoc",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "63i6nxuK",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"hasTextLink": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "ObOIRpFqaDZeV7G5IfQH",
			"type": "rectangle",
			"x": -2600.7499084472656,
			"y": 500.5,
			"width": 501.49981689453125,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"seed": 283684098,
			"version": 3,
			"versionNonce": 583106859,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "jRKWEPTh"
				},
				{
					"id": "BNjluJIl",
					"type": "arrow"
				},
				{
					"id": "ri4ihv9C",
					"type": "arrow"
				}
			],
			"updated": 1795221076940,
			"created": 1795300000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"index": "b1B",
			"hasTextLink": false
		},
		{
			"id": "jRKWEPTh",
			"type": "text",
			"x": -2575.7499084472656,
			"y": 513.5,
			"width": 451.49981689453125,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "dashed",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b1C",
			"roundness": null,
			"seed": 913106757,
			"version": 131,
			"versionNonce": 106378661,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795216877880,
			"created": 1795216822338,
			"locked": false,
			"text": "Mapping private IP <-> public IP ",
			"rawText": "Mapping private IP <-> public IP ",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "ObOIRpFqaDZeV7G5IfQH",
			"originalText": "Mapping private IP <-> public IP ",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "BNjluJIl",
			"type": "arrow",
			"x": -2349.9745791522396,
			"y": 406.50000000000006,
			"width": 0.023282216518509813,
			"height": 88.49999999999994,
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
			"index": "b1D",
			"roundness": {
				"type": 2
			},
			"seed": 1556057701,
			"version": 45,
			"versionNonce": 1026522475,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076939,
			"created": 1795216873034,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					0.023282216518509813,
					88.49999999999994
				]
			],
			"startBinding": {
				"elementId": "0RLZ5TR9SPofbciOx9gy",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					1
				]
			},
			"endBinding": {
				"elementId": "ObOIRpFqaDZeV7G5IfQH",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					0
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"hasTextLink": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "ri4ihv9C",
			"type": "arrow",
			"x": -2354.0891780605157,
			"y": 567,
			"width": 127.19026166048752,
			"height": 169,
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
			"index": "b1E",
			"roundness": {
				"type": 2
			},
			"seed": 1373086597,
			"version": 120,
			"versionNonce": 228696773,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076939,
			"created": 1795216877880,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					-127.19026166048752,
					169
				]
			],
			"startBinding": {
				"elementId": "ObOIRpFqaDZeV7G5IfQH",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					1
				]
			},
			"endBinding": {
				"elementId": "jfljoQoaF1LlqsajAIxN",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					0
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false,
			"hasTextLink": false
		},
		{
			"id": "qZe2qpUWnoVPDF2yeE6R",
			"type": "rectangle",
			"x": -2781.679168701172,
			"y": 983.5,
			"width": 591.6141967773438,
			"height": 94,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"seed": 1234026409,
			"version": 3,
			"versionNonce": 1186861995,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "74e9yDtG"
				},
				{
					"id": "MG8xui1S",
					"type": "arrow"
				},
				{
					"id": "0eclPlEX",
					"type": "arrow"
				}
			],
			"updated": 1795221076940,
			"created": 1795300000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"index": "b1F",
			"hasTextLink": false
		},
		{
			"id": "74e9yDtG",
			"type": "text",
			"x": -2776.679168701172,
			"y": 995.5,
			"width": 565.6141967773438,
			"height": 70,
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
			"index": "b1G",
			"roundness": null,
			"seed": 2111451915,
			"version": 282,
			"versionNonce": 1355978763,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076939,
			"created": 1795217028410,
			"locked": false,
			"text": "Làm sao forward được 2 thiết bị private \nnếu cùng gọi 1 địa chỉ đích",
			"rawText": "Làm sao forward được 2 thiết bị private \nnếu cùng gọi 1 địa chỉ đích",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "qZe2qpUWnoVPDF2yeE6R",
			"originalText": "Làm sao forward được 2 thiết bị private \nnếu cùng gọi 1 địa chỉ đích",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "NOPmeMjvqPVStNKiaEdF",
			"type": "rectangle",
			"x": -3309.1279296875,
			"y": 1206.5,
			"width": 776.51171875,
			"height": 129,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"seed": 1154370228,
			"version": 3,
			"versionNonce": 236362347,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "RBv6MOrN"
				},
				{
					"id": "0eclPlEX",
					"type": "arrow"
				},
				{
					"id": "vyCtC4eJ",
					"type": "arrow"
				},
				{
					"id": "8kDCpQDY",
					"type": "arrow"
				},
				{
					"id": "ZWqr6hVV",
					"type": "arrow"
				}
			],
			"updated": 1795221076940,
			"created": 1795300000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"index": "b1H",
			"hasTextLink": false
		},
		{
			"id": "RBv6MOrN",
			"type": "text",
			"x": -3304.1279296875,
			"y": 1218.5,
			"width": 750.51171875,
			"height": 105,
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
			"index": "b1I",
			"roundness": null,
			"seed": 1392203307,
			"version": 61,
			"versionNonce": 1296761381,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076939,
			"created": 1795217075011,
			"locked": false,
			"text": "PAT\n(private_IP, private_port)  ↔  (public_IP, public_port)\n ",
			"rawText": "PAT\n(private_IP, private_port)  ↔  (public_IP, public_port)\n ",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "NOPmeMjvqPVStNKiaEdF",
			"originalText": "PAT\n(private_IP, private_port)  ↔  (public_IP, public_port)\n ",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "MG8xui1S",
			"type": "arrow",
			"x": -2485.7956632846985,
			"y": 809,
			"width": 0.01670205027448901,
			"height": 169,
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
			"index": "b1J",
			"roundness": {
				"type": 2
			},
			"seed": 1197776619,
			"version": 45,
			"versionNonce": 1115250347,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076939,
			"created": 1795217100411,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					-0.01670205027448901,
					169
				]
			],
			"startBinding": {
				"elementId": "jfljoQoaF1LlqsajAIxN",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					1
				]
			},
			"endBinding": {
				"elementId": "qZe2qpUWnoVPDF2yeE6R",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					0
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"hasTextLink": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "0eclPlEX",
			"type": "arrow",
			"x": -2504.3586321979606,
			"y": 1083,
			"width": 397.8900636375256,
			"height": 118,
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
			"index": "b1K",
			"roundness": {
				"type": 2
			},
			"seed": 887897035,
			"version": 81,
			"versionNonce": 1129411973,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076939,
			"created": 1795217102867,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					-397.8900636375256,
					118
				]
			],
			"startBinding": {
				"elementId": "qZe2qpUWnoVPDF2yeE6R",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					1
				]
			},
			"endBinding": {
				"elementId": "NOPmeMjvqPVStNKiaEdF",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					0
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false,
			"hasTextLink": false
		},
		{
			"id": "fX7E8hSn",
			"type": "image",
			"x": -3277.736875912958,
			"y": 1464.5,
			"width": 713.7296112009163,
			"height": 627.1919562631609,
			"angle": 0,
			"strokeColor": "transparent",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b1L",
			"roundness": null,
			"seed": 609930827,
			"version": 97,
			"versionNonce": 1354625861,
			"isDeleted": false,
			"boundElements": [
				{
					"id": "vyCtC4eJ",
					"type": "arrow"
				}
			],
			"updated": 1795221076940,
			"created": 1795217139137,
			"link": null,
			"locked": false,
			"status": "pending",
			"fileId": "e08385c7ad651f8e145128e0b58a9defd85272ce",
			"scale": [
				1,
				1
			],
			"crop": null,
			"hasTextLink": false
		},
		{
			"id": "vyCtC4eJ",
			"type": "arrow",
			"x": -2920.7946868162776,
			"y": 1341,
			"width": 0.0057185252994713665,
			"height": 117.5,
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
			"index": "b1M",
			"roundness": {
				"type": 2
			},
			"seed": 1624081099,
			"version": 75,
			"versionNonce": 1825460555,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076939,
			"created": 1795217144288,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					-0.0057185252994713665,
					117.5
				]
			],
			"startBinding": {
				"elementId": "NOPmeMjvqPVStNKiaEdF",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					1
				]
			},
			"endBinding": {
				"elementId": "fX7E8hSn",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					0
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"hasTextLink": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "SnRFsTHsDDDXh5Jmtf7E",
			"type": "rectangle",
			"x": -2412.6162109375,
			"y": 1177.5,
			"width": 722,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"seed": 75181073,
			"version": 3,
			"versionNonce": 1056155141,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "CdYNih8G"
				},
				{
					"id": "8kDCpQDY",
					"type": "arrow"
				}
			],
			"updated": 1795221076940,
			"created": 1795300000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"index": "b1N",
			"hasTextLink": false
		},
		{
			"id": "CdYNih8G",
			"type": "text",
			"x": -2369.956329345703,
			"y": 1190.5,
			"width": 636.6802368164062,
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
			"index": "b1O",
			"roundness": null,
			"seed": 1871605221,
			"version": 28,
			"versionNonce": 145772587,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795220220862,
			"created": 1795217225385,
			"locked": false,
			"text": "PAT cho outbound (LAN → Internet): tự động",
			"rawText": "PAT cho outbound (LAN → Internet): tự động",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "SnRFsTHsDDDXh5Jmtf7E",
			"originalText": "PAT cho outbound (LAN → Internet): tự động",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "8kDCpQDY",
			"type": "arrow",
			"x": -2527.1162109375,
			"y": 1268.1250883333332,
			"width": 109,
			"height": 57.23117666666667,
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
			"index": "b1P",
			"roundness": {
				"type": 2
			},
			"seed": 1166844971,
			"version": 114,
			"versionNonce": 1257405669,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076939,
			"created": 1795217238640,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					109,
					-57.23117666666667
				]
			],
			"startBinding": {
				"elementId": "NOPmeMjvqPVStNKiaEdF",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "SnRFsTHsDDDXh5Jmtf7E",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false,
			"hasTextLink": false
		},
		{
			"id": "De0G9Cryn687neLfjVHq",
			"type": "rectangle",
			"x": 1002.847286769322,
			"y": -1385.5,
			"width": 254.30542646135603,
			"height": 71,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"seed": 1544270864,
			"version": 3,
			"versionNonce": 1602300747,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "dyR8DQ4n"
				},
				{
					"id": "sNT82IeC",
					"type": "arrow"
				},
				{
					"id": "RjhuOp52",
					"type": "arrow"
				}
			],
			"updated": 1795221076940,
			"created": 1795300000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#a5d8ff",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"roughness": 1,
			"index": "b1Q",
			"hasTextLink": false
		},
		{
			"id": "dyR8DQ4n",
			"type": "text",
			"x": 1027.847282409668,
			"y": -1372.5,
			"width": 204.30543518066406,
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
			"index": "b1R",
			"roundness": null,
			"seed": 2076293253,
			"version": 25,
			"versionNonce": 1191007173,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795219761604,
			"created": 1795219741355,
			"locked": false,
			"text": "Debug mạng",
			"rawText": "Debug mạng",
			"fontSize": 36,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "De0G9Cryn687neLfjVHq",
			"originalText": "Debug mạng",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "M0OGr4hTxoF54Fzbka8F",
			"type": "rectangle",
			"x": 1377.152713230678,
			"y": -1436,
			"width": 282.7638702392578,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"seed": 1936000749,
			"version": 3,
			"versionNonce": 610551845,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "CBeYxFH7"
				},
				{
					"id": "sNT82IeC",
					"type": "arrow"
				},
				{
					"id": "u9YAbRMB",
					"type": "arrow"
				}
			],
			"updated": 1795221076940,
			"created": 1795300000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"index": "b1S",
			"hasTextLink": false
		},
		{
			"id": "CBeYxFH7",
			"type": "text",
			"x": 1402.152713230678,
			"y": -1423,
			"width": 232.7638702392578,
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
			"index": "b1T",
			"roundness": null,
			"seed": 262937669,
			"version": 42,
			"versionNonce": 825216581,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795219784486,
			"created": 1795219747114,
			"locked": false,
			"text": "Test reachability",
			"rawText": "Test reachability",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "M0OGr4hTxoF54Fzbka8F",
			"originalText": "Test reachability",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "o6jb69BE",
			"type": "rectangle",
			"x": 1779.9165834699359,
			"y": -1436,
			"width": 170,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"seed": 50343942,
			"version": 6,
			"versionNonce": 976886117,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "zW8IV0Gr"
				},
				{
					"id": "u9YAbRMB",
					"type": "arrow"
				}
			],
			"updated": 1795221076940,
			"created": 1795300000000,
			"link": "[[ping]]",
			"locked": false,
			"backgroundColor": "#a5d8ff",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"index": "b1U",
			"hasTextLink": false
		},
		{
			"id": "zW8IV0Gr",
			"type": "text",
			"x": 1836.5946001325335,
			"y": -1423,
			"width": 56.64396667480469,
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
			"index": "b1V",
			"roundness": null,
			"seed": 1730396837,
			"version": 10,
			"versionNonce": 1558220773,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076940,
			"created": 1795219757990,
			"locked": false,
			"text": "Ping",
			"rawText": "Ping",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "o6jb69BE",
			"originalText": "Ping",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "sNT82IeC",
			"type": "arrow",
			"x": 1263.152713230678,
			"y": -1352.76795,
			"width": 108.5,
			"height": 50.18215416666658,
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
			"index": "b1W",
			"roundness": {
				"type": 2
			},
			"seed": 1072369061,
			"version": 46,
			"versionNonce": 1898704875,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076939,
			"created": 1795219761604,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					108.5,
					-50.18215416666658
				]
			],
			"startBinding": {
				"elementId": "De0G9Cryn687neLfjVHq",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "M0OGr4hTxoF54Fzbka8F",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"hasTextLink": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "u9YAbRMB",
			"type": "arrow",
			"x": 1665.4165834699359,
			"y": -1405.4939,
			"width": 109,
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
			"index": "b1X",
			"roundness": {
				"type": 2
			},
			"seed": 931432997,
			"version": 31,
			"versionNonce": 702928331,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076972,
			"created": 1795219763552,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					109,
					0
				]
			],
			"startBinding": {
				"elementId": "M0OGr4hTxoF54Fzbka8F",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "o6jb69BE",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"hasTextLink": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "qxezy3Lex7BWr2drgd1Q",
			"type": "rectangle",
			"x": 1377.152713230678,
			"y": -1325,
			"width": 225.65606689453125,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"seed": 1226742262,
			"version": 3,
			"versionNonce": 1574084165,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "V7nmBg1V"
				},
				{
					"id": "RjhuOp52",
					"type": "arrow"
				},
				{
					"id": "qJ0NGGEM",
					"type": "arrow"
				}
			],
			"updated": 1795221076940,
			"created": 1795300000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"index": "b1Y",
			"hasTextLink": false
		},
		{
			"id": "V7nmBg1V",
			"type": "text",
			"x": 1402.152713230678,
			"y": -1312,
			"width": 175.65606689453125,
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
			"index": "b1Z",
			"roundness": null,
			"seed": 1866093573,
			"version": 27,
			"versionNonce": 53828037,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795219786039,
			"created": 1795219768702,
			"locked": false,
			"text": "Soi từng hop",
			"rawText": "Soi từng hop",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "qxezy3Lex7BWr2drgd1Q",
			"originalText": "Soi từng hop",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "BWydjVgn",
			"type": "rectangle",
			"x": 1722.8087801252093,
			"y": -1325,
			"width": 201.64793395996094,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"seed": 873750152,
			"version": 6,
			"versionNonce": 1222354117,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "Wz7WSO0N"
				},
				{
					"id": "qJ0NGGEM",
					"type": "arrow"
				}
			],
			"updated": 1795221076940,
			"created": 1795300000000,
			"link": "[[traceroute]]",
			"locked": false,
			"backgroundColor": "#a5d8ff",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"index": "b1a",
			"hasTextLink": false
		},
		{
			"id": "Wz7WSO0N",
			"type": "text",
			"x": 1747.8087801252093,
			"y": -1312,
			"width": 151.64793395996094,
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
			"index": "b1b",
			"roundness": null,
			"seed": 1048844069,
			"version": 26,
			"versionNonce": 1819233093,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076940,
			"created": 1795219777576,
			"locked": false,
			"text": "Traceroute",
			"rawText": "Traceroute",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "BWydjVgn",
			"originalText": "Traceroute",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "RjhuOp52",
			"type": "arrow",
			"x": 1263.152713230678,
			"y": -1347.2179499999997,
			"width": 108.5,
			"height": 50.18034583333315,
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
			"index": "b1c",
			"roundness": {
				"type": 2
			},
			"seed": 1840478245,
			"version": 22,
			"versionNonce": 1637661323,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076939,
			"created": 1795219784485,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					108.5,
					50.18034583333315
				]
			],
			"startBinding": {
				"elementId": "De0G9Cryn687neLfjVHq",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "qxezy3Lex7BWr2drgd1Q",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"hasTextLink": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "qJ0NGGEM",
			"type": "arrow",
			"x": 1608.3087801252093,
			"y": -1294.4939,
			"width": 109,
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
			"index": "b1d",
			"roundness": {
				"type": 2
			},
			"seed": 1300583333,
			"version": 51,
			"versionNonce": 434037867,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076972,
			"created": 1795219786039,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					109,
					0
				]
			],
			"startBinding": {
				"elementId": "qxezy3Lex7BWr2drgd1Q",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "BWydjVgn",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"hasTextLink": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "G2LmlZGE",
			"type": "rectangle",
			"x": -2278.1999240451387,
			"y": -596.5,
			"width": 542,
			"height": 96,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"seed": 1918102983,
			"version": 3,
			"versionNonce": 152670469,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "C3J27XDC"
				},
				{
					"id": "DPrAJ71f",
					"type": "arrow"
				}
			],
			"updated": 1795221076940,
			"created": 1795300000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"index": "b1e",
			"hasTextLink": false
		},
		{
			"id": "C3J27XDC",
			"type": "text",
			"x": -2273.1999240451387,
			"y": -583.5,
			"width": 457.9935302734375,
			"height": 70,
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
			"index": "b1f",
			"roundness": null,
			"seed": 799609894,
			"version": 5,
			"versionNonce": 1754008325,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076939,
			"created": 1795213883830,
			"locked": false,
			"text": "CGNAT: nhà mạng NAT thêm 1 lớp\n(IP WAN của router = 100.64.x.x)",
			"rawText": "CGNAT: nhà mạng NAT thêm 1 lớp\n(IP WAN của router = 100.64.x.x)",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "G2LmlZGE",
			"originalText": "CGNAT: nhà mạng NAT thêm 1 lớp\n(IP WAN của router = 100.64.x.x)",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "Mz9CPVNP",
			"type": "rectangle",
			"x": -2490.1999240451387,
			"y": -470.5,
			"width": 754,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"seed": 271291276,
			"version": 3,
			"versionNonce": 1406325701,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "jfIZ4SOc"
				},
				{
					"id": "WoGsbeKX",
					"type": "arrow"
				}
			],
			"updated": 1795221076940,
			"created": 1795300000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"index": "b1g",
			"hasTextLink": false
		},
		{
			"id": "jfIZ4SOc",
			"type": "text",
			"x": -2442.39798312717,
			"y": -457.5,
			"width": 658.3961181640625,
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
			"index": "b1h",
			"roundness": null,
			"seed": 676431976,
			"version": 1,
			"versionNonce": 64427653,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795215883426,
			"created": 1795213883830,
			"locked": false,
			"text": "Đang dùng VPN / proxy → ra IP của VPN server",
			"rawText": "Đang dùng VPN / proxy → ra IP của VPN server",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "Mz9CPVNP",
			"originalText": "Đang dùng VPN / proxy → ra IP của VPN server",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "uCL1mHoO",
			"type": "rectangle",
			"x": -2518.1999240451387,
			"y": -379.5,
			"width": 782,
			"height": 96,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"seed": 19730087,
			"version": 4,
			"versionNonce": 564815493,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "cm4pMbXD"
				},
				{
					"id": "g2sye9b2",
					"type": "arrow"
				}
			],
			"updated": 1795221076940,
			"created": 1795300000000,
			"link": "[[IPv6]]",
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"index": "b1i",
			"hasTextLink": false
		},
		{
			"id": "cm4pMbXD",
			"type": "text",
			"x": -2513.1999240451387,
			"y": -366.5,
			"width": 711.181640625,
			"height": 70,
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
			"index": "b1j",
			"roundness": null,
			"seed": 1263371381,
			"version": 5,
			"versionNonce": 1045550027,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076939,
			"created": 1795213883830,
			"locked": false,
			"text": "IPv6 (thường không NAT) → ra IPv6 của chính máy\n→ dùng  curl -4 ifconfig.me  để lấy IPv4",
			"rawText": "IPv6 (thường không NAT) → ra IPv6 của chính máy\n→ dùng  curl -4 ifconfig.me  để lấy IPv4",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "uCL1mHoO",
			"originalText": "IPv6 (thường không NAT) → ra IPv6 của chính máy\n→ dùng  curl -4 ifconfig.me  để lấy IPv4",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "DPrAJ71f",
			"type": "arrow",
			"x": -1622.1999240451387,
			"y": -445.41872499999977,
			"width": 108.5,
			"height": 98.0989187500004,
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
			"index": "b1k",
			"roundness": {
				"type": 2
			},
			"seed": 1090899112,
			"version": 5,
			"versionNonce": 1732141669,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076939,
			"created": 1795213902237,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					-108.5,
					-98.0989187500004
				]
			],
			"startBinding": {
				"elementId": "63i6nxuK",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "G2LmlZGE",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false,
			"hasTextLink": false
		},
		{
			"id": "WoGsbeKX",
			"type": "arrow",
			"x": -1622.1999240451387,
			"y": -439.9939,
			"width": 108.49999999999977,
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
			"index": "b1l",
			"roundness": {
				"type": 2
			},
			"seed": 463542575,
			"version": 5,
			"versionNonce": 2082153067,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076939,
			"created": 1795213902237,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					-108.49999999999977,
					0
				]
			],
			"startBinding": {
				"elementId": "63i6nxuK",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "Mz9CPVNP",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false,
			"hasTextLink": false
		},
		{
			"id": "g2sye9b2",
			"type": "arrow",
			"x": -1622.1999240451387,
			"y": -434.56872500000003,
			"width": 108.5,
			"height": 98.1052479166666,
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
			"seed": 2340483,
			"version": 5,
			"versionNonce": 1081003461,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076939,
			"created": 1795213902237,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					-108.5,
					98.1052479166666
				]
			],
			"startBinding": {
				"elementId": "63i6nxuK",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "uCL1mHoO",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false,
			"hasTextLink": false
		},
		{
			"id": "AeKOmXRr",
			"type": "rectangle",
			"x": -1723.1340637207031,
			"y": -1572.5,
			"width": 738,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"seed": 1336635199,
			"version": 3,
			"versionNonce": 1531726149,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "n76dEyTz"
				},
				{
					"id": "APyhzAna",
					"type": "arrow"
				}
			],
			"updated": 1795221076940,
			"created": 1795300000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"index": "b1n",
			"hasTextLink": false
		},
		{
			"id": "n76dEyTz",
			"type": "text",
			"x": -1676.5880737304688,
			"y": -1559.5,
			"width": 644.9080200195312,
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
			"index": "b1o",
			"roundness": null,
			"seed": 1446943726,
			"version": 1,
			"versionNonce": 374281492,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795215883426,
			"created": 1795213883830,
			"locked": false,
			"text": "Forward dựa trên MAC table (map MAC – port)",
			"rawText": "Forward dựa trên MAC table (map MAC – port)",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "AeKOmXRr",
			"originalText": "Forward dựa trên MAC table (map MAC – port)",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "TgadDZFl",
			"type": "rectangle",
			"x": -1723.1340637207031,
			"y": -1441.5,
			"width": 802,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"seed": 818983317,
			"version": 3,
			"versionNonce": 778337285,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "a9AW7hip"
				},
				{
					"id": "4bnlz2MP",
					"type": "arrow"
				}
			],
			"updated": 1795221076940,
			"created": 1795300000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"index": "b1p",
			"hasTextLink": false
		},
		{
			"id": "a9AW7hip",
			"type": "text",
			"x": -1652.1300659179688,
			"y": -1428.5,
			"width": 659.9920043945312,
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
			"index": "b1q",
			"roundness": null,
			"seed": 809109427,
			"version": 1,
			"versionNonce": 1921675216,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795215883426,
			"created": 1795213883830,
			"locked": false,
			"text": "Chuyển gói tin trong 1 LAN (1 broadcast domain)",
			"rawText": "Chuyển gói tin trong 1 LAN (1 broadcast domain)",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "TgadDZFl",
			"originalText": "Chuyển gói tin trong 1 LAN (1 broadcast domain)",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "APyhzAna",
			"type": "arrow",
			"x": -1857.6340637207031,
			"y": -1495.183722427273,
			"width": 129,
			"height": 44.8960067426151,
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
			"index": "b1r",
			"roundness": {
				"type": 2
			},
			"seed": 1158760586,
			"version": 5,
			"versionNonce": 1560386827,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076939,
			"created": 1795213902237,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					129,
					-44.8960067426151
				]
			],
			"startBinding": {
				"elementId": "1CiAhzCueQpBenQtYh5X",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "AeKOmXRr",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false,
			"hasTextLink": false
		},
		{
			"id": "4bnlz2MP",
			"type": "arrow",
			"x": -1857.6340637207031,
			"y": -1490.0372938558448,
			"width": 129,
			"height": 75.81113611452793,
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
			"index": "b1s",
			"roundness": {
				"type": 2
			},
			"seed": 430925918,
			"version": 5,
			"versionNonce": 591056165,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076939,
			"created": 1795213902237,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					129,
					75.81113611452793
				]
			],
			"startBinding": {
				"elementId": "1CiAhzCueQpBenQtYh5X",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "TgadDZFl",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false,
			"hasTextLink": false
		},
		{
			"id": "1syeefnL",
			"type": "rectangle",
			"x": -1723.0691828099707,
			"y": -1154.169174787934,
			"width": 850,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"seed": 1583447951,
			"version": 122,
			"versionNonce": 967345227,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "jnCqaXNv"
				},
				{
					"id": "qA05MFsH",
					"type": "arrow"
				}
			],
			"updated": 1795221124064,
			"created": 1795300000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"index": "b1t",
			"hasTextLink": false
		},
		{
			"id": "jnCqaXNv",
			"type": "text",
			"x": -1665.9671015111426,
			"y": -1141.169174787934,
			"width": 735.7958374023438,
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
			"index": "b1u",
			"roundness": null,
			"seed": 1043732569,
			"version": 120,
			"versionNonce": 709346027,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221124064,
			"created": 1795213883830,
			"locked": false,
			"text": "Forward dựa trên Routing Table (map IP – next hop)",
			"rawText": "Forward dựa trên Routing Table (map IP – next hop)",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "1syeefnL",
			"originalText": "Forward dựa trên Routing Table (map IP – next hop)",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "i3ylOjt6",
			"type": "rectangle",
			"x": -1723.1340637207031,
			"y": -1035.834587,
			"width": 898,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"seed": 815187657,
			"version": 21,
			"versionNonce": 827778891,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "NDi9LE1K"
				},
				{
					"id": "ioEJP2NN",
					"type": "arrow"
				}
			],
			"updated": 1795221128454,
			"created": 1795300000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"index": "b1v",
			"hasTextLink": false
		},
		{
			"id": "NDi9LE1K",
			"type": "text",
			"x": -1648.5103454589844,
			"y": -1022.834587,
			"width": 748.7525634765625,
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
			"index": "b1w",
			"roundness": null,
			"seed": 980899078,
			"version": 19,
			"versionNonce": 70370795,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221128454,
			"created": 1795213883830,
			"locked": false,
			"text": "Cửa ngõ giữa các LAN (mỗi cổng là 1 broadcast domain)",
			"rawText": "Cửa ngõ giữa các LAN (mỗi cổng là 1 broadcast domain)",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "i3ylOjt6",
			"originalText": "Cửa ngõ giữa các LAN (mỗi cổng là 1 broadcast domain)",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "4EMfAdgg",
			"type": "rectangle",
			"x": -1723.0691827207033,
			"y": -926.311916,
			"width": 418,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"seed": 1023951100,
			"version": 15,
			"versionNonce": 1623393221,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "VO8JmR8y"
				},
				{
					"id": "n66nVber",
					"type": "arrow"
				}
			],
			"updated": 1795221130109,
			"created": 1795300000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"index": "b1x",
			"hasTextLink": false
		},
		{
			"id": "VO8JmR8y",
			"type": "text",
			"x": -1687.989257183594,
			"y": -913.311916,
			"width": 347.84014892578125,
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
			"index": "b1y",
			"roundness": null,
			"seed": 166200090,
			"version": 13,
			"versionNonce": 1469596453,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221130109,
			"created": 1795213883830,
			"locked": false,
			"text": "Cửa ngõ giữa LAN và WAN",
			"rawText": "Cửa ngõ giữa LAN và WAN",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "4EMfAdgg",
			"originalText": "Cửa ngõ giữa LAN và WAN",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "qA05MFsH",
			"type": "arrow",
			"x": -1857.634063720703,
			"y": -1046.5605366628497,
			"width": 129.06488091073243,
			"height": 73.95116640894321,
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
			"seed": 753480674,
			"version": 124,
			"versionNonce": 1304833419,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221124064,
			"created": 1795213902237,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					129.06488091073243,
					-73.95116640894321
				]
			],
			"startBinding": {
				"elementId": "jq4i9DoV8gz4FkQ1okTB",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "1syeefnL",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false,
			"hasTextLink": false
		},
		{
			"id": "ioEJP2NN",
			"type": "arrow",
			"x": -1857.6340637207031,
			"y": -1041.913138313088,
			"width": 129,
			"height": 35.088624679467216,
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
			"seed": 318429187,
			"version": 23,
			"versionNonce": 24629387,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221128455,
			"created": 1795213902237,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					129,
					35.088624679467216
				]
			],
			"startBinding": {
				"elementId": "jq4i9DoV8gz4FkQ1okTB",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "i3ylOjt6",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false,
			"hasTextLink": false
		},
		{
			"id": "n66nVber",
			"type": "arrow",
			"x": -1857.634063720703,
			"y": -1037.613148033612,
			"width": 129.0648809999998,
			"height": 136.0113151205153,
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
			"seed": 1767063625,
			"version": 17,
			"versionNonce": 1951307397,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221130109,
			"created": 1795213902237,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					129.0648809999998,
					136.0113151205153
				]
			],
			"startBinding": {
				"elementId": "jq4i9DoV8gz4FkQ1okTB",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "4EMfAdgg",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false,
			"hasTextLink": false
		},
		{
			"id": "ifxi5CvQ",
			"type": "rectangle",
			"x": 1560.699935913086,
			"y": -667,
			"width": 642,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"seed": 76854995,
			"version": 3,
			"versionNonce": 2043963141,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "pdclsxHK"
				},
				{
					"id": "KaNQyyLa",
					"type": "arrow"
				}
			],
			"updated": 1795221076940,
			"created": 1795300000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"index": "b22",
			"hasTextLink": false
		},
		{
			"id": "pdclsxHK",
			"type": "text",
			"x": 1636.9848022460938,
			"y": -654,
			"width": 489.4302673339844,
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
			"seed": 602786565,
			"version": 1,
			"versionNonce": 150669729,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795215883426,
			"created": 1795213883830,
			"locked": false,
			"text": "Hết IPv4 public (chỉ ~4.3 tỷ địa chỉ)",
			"rawText": "Hết IPv4 public (chỉ ~4.3 tỷ địa chỉ)",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "ifxi5CvQ",
			"originalText": "Hết IPv4 public (chỉ ~4.3 tỷ địa chỉ)",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "OeEeUtui",
			"type": "rectangle",
			"x": 1560.699935913086,
			"y": -556,
			"width": 1054,
			"height": 131,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"seed": 1946010005,
			"version": 3,
			"versionNonce": 1750084037,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "6wSt9cbM"
				},
				{
					"id": "fOhq4AUv",
					"type": "arrow"
				}
			],
			"updated": 1795221076940,
			"created": 1795300000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"index": "b24",
			"hasTextLink": false
		},
		{
			"id": "6wSt9cbM",
			"type": "text",
			"x": 1565.699935913086,
			"y": -543,
			"width": 912.4021606445312,
			"height": 105,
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
			"seed": 311093323,
			"version": 5,
			"versionNonce": 2041284581,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076939,
			"created": 1795213883830,
			"locked": false,
			"text": "Bảo mật: IP thật của máy trong LAN không lộ ra ngoài,\nInternet chỉ thấy IP public của router.\nTừ ngoài không tự kết nối vào máy được (trừ khi port forwarding)",
			"rawText": "Bảo mật: IP thật của máy trong LAN không lộ ra ngoài,\nInternet chỉ thấy IP public của router.\nTừ ngoài không tự kết nối vào máy được (trừ khi port forwarding)",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "OeEeUtui",
			"originalText": "Bảo mật: IP thật của máy trong LAN không lộ ra ngoài,\nInternet chỉ thấy IP public của router.\nTừ ngoài không tự kết nối vào máy được (trừ khi port forwarding)",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "Y96vwfRE",
			"type": "rectangle",
			"x": 1560.699935913086,
			"y": -375,
			"width": 766,
			"height": 96,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"seed": 130007191,
			"version": 3,
			"versionNonce": 726285445,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "Vc57VVTi"
				},
				{
					"id": "CD1IfHWG",
					"type": "arrow"
				}
			],
			"updated": 1795221076940,
			"created": 1795300000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"index": "b26",
			"hasTextLink": false
		},
		{
			"id": "Vc57VVTi",
			"type": "text",
			"x": 1565.699935913086,
			"y": -362,
			"width": 652.7529296875,
			"height": 70,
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
			"index": "b27",
			"roundness": null,
			"seed": 333587129,
			"version": 5,
			"versionNonce": 1855788267,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076939,
			"created": 1795213883830,
			"locked": false,
			"text": "Tự do cấu hình cấu trúc mạng:\nchia mạng con (subnetting), tạo mạng ảo (VLAN)",
			"rawText": "Tự do cấu hình cấu trúc mạng:\nchia mạng con (subnetting), tạo mạng ảo (VLAN)",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "Y96vwfRE",
			"originalText": "Tự do cấu hình cấu trúc mạng:\nchia mạng con (subnetting), tạo mạng ảo (VLAN)",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "KaNQyyLa",
			"type": "arrow",
			"x": 1416.699935913086,
			"y": -479.5339000000001,
			"width": 138.5,
			"height": 150.96499999999997,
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
			"seed": 310307519,
			"version": 5,
			"versionNonce": 622543685,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076939,
			"created": 1795213902237,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					138.5,
					-150.96499999999997
				]
			],
			"startBinding": {
				"elementId": "0zVZomHFwUbbYrEqmSM9",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "ifxi5CvQ",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false,
			"hasTextLink": false
		},
		{
			"id": "fOhq4AUv",
			"type": "arrow",
			"x": 1416.699935913086,
			"y": -473.69362000000007,
			"width": 138.5,
			"height": 16.151869999999917,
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
			"seed": 1668321344,
			"version": 5,
			"versionNonce": 1067532171,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076939,
			"created": 1795213902237,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					138.5,
					-16.151869999999917
				]
			],
			"startBinding": {
				"elementId": "0zVZomHFwUbbYrEqmSM9",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "OeEeUtui",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false,
			"hasTextLink": false
		},
		{
			"id": "CD1IfHWG",
			"type": "arrow",
			"x": 1416.699935913086,
			"y": -467.1537600000001,
			"width": 138.5,
			"height": 134.80989833333325,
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
			"seed": 127946341,
			"version": 5,
			"versionNonce": 1975292581,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076939,
			"created": 1795213902237,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					138.5,
					134.80989833333325
				]
			],
			"startBinding": {
				"elementId": "0zVZomHFwUbbYrEqmSM9",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "Y96vwfRE",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false,
			"hasTextLink": false
		},
		{
			"id": "FXNQ6Fq5",
			"type": "rectangle",
			"x": 1416.699935913086,
			"y": -229,
			"width": 866,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"seed": 1292925356,
			"version": 3,
			"versionNonce": 1399758661,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "MfEbo9Sh"
				},
				{
					"id": "CEr7n1Ay",
					"type": "arrow"
				}
			],
			"updated": 1795221076940,
			"created": 1795300000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"index": "b2B",
			"hasTextLink": false
		},
		{
			"id": "MfEbo9Sh",
			"type": "text",
			"x": 1471.9100799560547,
			"y": -216,
			"width": 755.5797119140625,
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
			"index": "b2C",
			"roundness": null,
			"seed": 48564088,
			"version": 1,
			"versionNonce": 1580339019,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795215883426,
			"created": 1795213883830,
			"locked": false,
			"text": "KHÔNG routable trên Internet — router ISP drop ngay",
			"rawText": "KHÔNG routable trên Internet — router ISP drop ngay",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "FXNQ6Fq5",
			"originalText": "KHÔNG routable trên Internet — router ISP drop ngay",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "Q7CF5puz",
			"type": "rectangle",
			"x": 1416.699935913086,
			"y": -118,
			"width": 866,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"seed": 1850681125,
			"version": 3,
			"versionNonce": 912871941,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "RNmHkW5v"
				},
				{
					"id": "T11NCue1",
					"type": "arrow"
				}
			],
			"updated": 1795221076940,
			"created": 1795300000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"index": "b2D",
			"hasTextLink": false
		},
		{
			"id": "RNmHkW5v",
			"type": "text",
			"x": 1486.995346069336,
			"y": -105,
			"width": 725.4091796875,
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
			"index": "b2E",
			"roundness": null,
			"seed": 1076315813,
			"version": 1,
			"versionNonce": 852575823,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795215883426,
			"created": 1795213883830,
			"locked": false,
			"text": "Tự cấu hình nội bộ, không phải đăng ký / mua từ ISP",
			"rawText": "Tự cấu hình nội bộ, không phải đăng ký / mua từ ISP",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "Q7CF5puz",
			"originalText": "Tự cấu hình nội bộ, không phải đăng ký / mua từ ISP",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "iiFw152c",
			"type": "rectangle",
			"x": 1416.699935913086,
			"y": -7,
			"width": 434,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"seed": 726403162,
			"version": 3,
			"versionNonce": 786846917,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "4nyoL6un"
				},
				{
					"id": "3McRTrKw",
					"type": "arrow"
				}
			],
			"updated": 1795221076940,
			"created": 1795300000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"index": "b2F",
			"hasTextLink": false
		},
		{
			"id": "4nyoL6un",
			"type": "text",
			"x": 1455.1558837890625,
			"y": 6,
			"width": 357.0881042480469,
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
			"index": "b2G",
			"roundness": null,
			"seed": 275474949,
			"version": 1,
			"versionNonce": 1188829735,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795215883426,
			"created": 1795213883830,
			"locked": false,
			"text": "Ra Internet phải qua NAT",
			"rawText": "Ra Internet phải qua NAT",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "iiFw152c",
			"originalText": "Ra Internet phải qua NAT",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "CEr7n1Ay",
			"type": "arrow",
			"x": 1272.699935913086,
			"y": -91.93389999999995,
			"width": 138.5,
			"height": 102.49,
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
			"index": "b2H",
			"roundness": {
				"type": 2
			},
			"seed": 2121178559,
			"version": 5,
			"versionNonce": 1074206251,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076939,
			"created": 1795213902237,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					138.5,
					-102.49
				]
			],
			"startBinding": {
				"elementId": "Z7Uw9xfogoEmvnEN5N1a",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "FXNQ6Fq5",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false,
			"hasTextLink": false
		},
		{
			"id": "T11NCue1",
			"type": "arrow",
			"x": 1272.699935913086,
			"y": -87.4939,
			"width": 138.5,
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
			"index": "b2I",
			"roundness": {
				"type": 2
			},
			"seed": 135230396,
			"version": 5,
			"versionNonce": 2017261061,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076939,
			"created": 1795213902237,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					138.5,
					0
				]
			],
			"startBinding": {
				"elementId": "Z7Uw9xfogoEmvnEN5N1a",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "Q7CF5puz",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false,
			"hasTextLink": false
		},
		{
			"id": "3McRTrKw",
			"type": "arrow",
			"x": 1272.699935913086,
			"y": -83.05389999999986,
			"width": 138.5,
			"height": 102.49000000000001,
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
			"index": "b2J",
			"roundness": {
				"type": 2
			},
			"seed": 1327275235,
			"version": 5,
			"versionNonce": 1857624267,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076939,
			"created": 1795213902237,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					138.5,
					102.49000000000001
				]
			],
			"startBinding": {
				"elementId": "Z7Uw9xfogoEmvnEN5N1a",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "iiFw152c",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false,
			"hasTextLink": false
		},
		{
			"id": "rpXjYdOh",
			"type": "rectangle",
			"x": 1496.699935913086,
			"y": 104,
			"width": 514,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"seed": 1583481828,
			"version": 3,
			"versionNonce": 1553049477,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "PizDmbX1"
				},
				{
					"id": "uPngU30Z",
					"type": "arrow"
				}
			],
			"updated": 1795221076940,
			"created": 1795300000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"index": "b2K",
			"hasTextLink": false
		},
		{
			"id": "PizDmbX1",
			"type": "text",
			"x": 1544.2891845703125,
			"y": 117,
			"width": 418.8215026855469,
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
			"index": "b2L",
			"roundness": null,
			"seed": 1917620307,
			"version": 1,
			"versionNonce": 468238205,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795215883426,
			"created": 1795213883830,
			"locked": false,
			"text": "10.0.0.0/8 — Doanh nghiệp lớn",
			"rawText": "10.0.0.0/8 — Doanh nghiệp lớn",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "rpXjYdOh",
			"originalText": "10.0.0.0/8 — Doanh nghiệp lớn",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "aWEITclo",
			"type": "rectangle",
			"x": 1496.699935913086,
			"y": 215,
			"width": 562,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"seed": 683725999,
			"version": 3,
			"versionNonce": 1679247941,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "Rmm0EqlT"
				},
				{
					"id": "p5yftIY7",
					"type": "arrow"
				}
			],
			"updated": 1795221076940,
			"created": 1795300000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"index": "b2M",
			"hasTextLink": false
		},
		{
			"id": "Rmm0EqlT",
			"type": "text",
			"x": 1541.2458038330078,
			"y": 228,
			"width": 472.90826416015625,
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
			"index": "b2N",
			"roundness": null,
			"seed": 1169755533,
			"version": 1,
			"versionNonce": 1484939990,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795215883426,
			"created": 1795213883830,
			"locked": false,
			"text": "172.16.0.0/12 — Doanh nghiệp vừa",
			"rawText": "172.16.0.0/12 — Doanh nghiệp vừa",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "aWEITclo",
			"originalText": "172.16.0.0/12 — Doanh nghiệp vừa",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "5UyiCDmO",
			"type": "rectangle",
			"x": 1496.699935913086,
			"y": 326,
			"width": 466,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"seed": 1473592900,
			"version": 3,
			"versionNonce": 790838533,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "2YS5ofA7"
				},
				{
					"id": "6T2bwGfc",
					"type": "arrow"
				}
			],
			"updated": 1795221076940,
			"created": 1795300000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"index": "b2O",
			"hasTextLink": false
		},
		{
			"id": "2YS5ofA7",
			"type": "text",
			"x": 1533.3779754638672,
			"y": 339,
			"width": 392.6439208984375,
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
			"index": "b2P",
			"roundness": null,
			"seed": 28890407,
			"version": 1,
			"versionNonce": 1618355553,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795215883426,
			"created": 1795213883830,
			"locked": false,
			"text": "192.168.0.0/16 — SME / nhà",
			"rawText": "192.168.0.0/16 — SME / nhà",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "5UyiCDmO",
			"originalText": "192.168.0.0/16 — SME / nhà",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "uPngU30Z",
			"type": "arrow",
			"x": 1352.699935913086,
			"y": 241.06610000000015,
			"width": 138.5,
			"height": 102.49000000000001,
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
			"index": "b2Q",
			"roundness": {
				"type": 2
			},
			"seed": 530360015,
			"version": 5,
			"versionNonce": 1201270117,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076939,
			"created": 1795213902237,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					138.5,
					-102.49000000000001
				]
			],
			"startBinding": {
				"elementId": "WfHphaPK",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "rpXjYdOh",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false,
			"hasTextLink": false
		},
		{
			"id": "p5yftIY7",
			"type": "arrow",
			"x": 1352.699935913086,
			"y": 245.5061,
			"width": 138.5,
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
			"index": "b2R",
			"roundness": {
				"type": 2
			},
			"seed": 1376084886,
			"version": 5,
			"versionNonce": 156354411,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076939,
			"created": 1795213902237,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					138.5,
					0
				]
			],
			"startBinding": {
				"elementId": "WfHphaPK",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "aWEITclo",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false,
			"hasTextLink": false
		},
		{
			"id": "6T2bwGfc",
			"type": "arrow",
			"x": 1352.699935913086,
			"y": 249.94610000000006,
			"width": 138.5,
			"height": 102.49000000000001,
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
			"index": "b2S",
			"roundness": {
				"type": 2
			},
			"seed": 1893656212,
			"version": 5,
			"versionNonce": 1126234309,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076939,
			"created": 1795213902237,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					138.5,
					102.49000000000001
				]
			],
			"startBinding": {
				"elementId": "WfHphaPK",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "5UyiCDmO",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false,
			"hasTextLink": false
		},
		{
			"id": "Z3eBZclI",
			"type": "rectangle",
			"x": 2296.7186824253627,
			"y": 437,
			"width": 942,
			"height": 166,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"seed": 2021048381,
			"version": 3,
			"versionNonce": 744587205,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "JAXrF6bn"
				},
				{
					"id": "AIhGaMyb",
					"type": "arrow"
				}
			],
			"updated": 1795221076940,
			"created": 1795300000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"index": "b2T",
			"hasTextLink": false
		},
		{
			"id": "JAXrF6bn",
			"type": "text",
			"x": 2301.7186824253627,
			"y": 450,
			"width": 825.3734130859375,
			"height": 140,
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
			"index": "b2U",
			"roundness": null,
			"seed": 1438832629,
			"version": 5,
			"versionNonce": 907780619,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076939,
			"created": 1795213883830,
			"locked": false,
			"text": "Giảm nghẽn mạng, thu hẹp broadcast domain:\ntrong 1 LAN, các máy thường xuyên gửi broadcast (vd: ARP)\ntới tất cả máy khác → nhiều broadcast,\nCPU phải xử lý nhiều gói tin không cần thiết",
			"rawText": "Giảm nghẽn mạng, thu hẹp broadcast domain:\ntrong 1 LAN, các máy thường xuyên gửi broadcast (vd: ARP)\ntới tất cả máy khác → nhiều broadcast,\nCPU phải xử lý nhiều gói tin không cần thiết",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "Z3eBZclI",
			"originalText": "Giảm nghẽn mạng, thu hẹp broadcast domain:\ntrong 1 LAN, các máy thường xuyên gửi broadcast (vd: ARP)\ntới tất cả máy khác → nhiều broadcast,\nCPU phải xử lý nhiều gói tin không cần thiết",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "84FL8SfW",
			"type": "rectangle",
			"x": 2296.7186824253627,
			"y": 653,
			"width": 850,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"seed": 1246269273,
			"version": 3,
			"versionNonce": 259920517,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "H5UH1RSC"
				},
				{
					"id": "IZKhFfSk",
					"type": "arrow"
				}
			],
			"updated": 1795221076940,
			"created": 1795300000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"index": "b2V",
			"hasTextLink": false
		},
		{
			"id": "H5UH1RSC",
			"type": "text",
			"x": 2383.785851614816,
			"y": 666,
			"width": 675.8656616210938,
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
			"index": "b2W",
			"roundness": null,
			"seed": 950966607,
			"version": 1,
			"versionNonce": 1887303536,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795215883426,
			"created": 1795213883830,
			"locked": false,
			"text": "Bảo mật: cô lập các mạng con để thiết lập firewall",
			"rawText": "Bảo mật: cô lập các mạng con để thiết lập firewall",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "84FL8SfW",
			"originalText": "Bảo mật: cô lập các mạng con để thiết lập firewall",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "y9235Nnt",
			"type": "rectangle",
			"x": 2296.7186824253627,
			"y": 764,
			"width": 734,
			"height": 96,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"seed": 2137380174,
			"version": 3,
			"versionNonce": 287634757,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "HG16JqtQ"
				},
				{
					"id": "A69Z7zrp",
					"type": "arrow"
				}
			],
			"updated": 1795221076940,
			"created": 1795300000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"index": "b2X",
			"hasTextLink": false
		},
		{
			"id": "HG16JqtQ",
			"type": "text",
			"x": 2301.7186824253627,
			"y": 777,
			"width": 608.527099609375,
			"height": 70,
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
			"index": "b2Y",
			"roundness": null,
			"seed": 606236034,
			"version": 5,
			"versionNonce": 74422309,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076939,
			"created": 1795213883830,
			"locked": false,
			"text": "Tối ưu: chỉ cấp số IP vừa đủ cho số thiết bị\nVD: 10 thiết bị → cấp 16 IP (/28)",
			"rawText": "Tối ưu: chỉ cấp số IP vừa đủ cho số thiết bị\nVD: 10 thiết bị → cấp 16 IP (/28)",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "y9235Nnt",
			"originalText": "Tối ưu: chỉ cấp số IP vừa đủ cho số thiết bị\nVD: 10 thiết bị → cấp 16 IP (/28)",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "AIhGaMyb",
			"type": "arrow",
			"x": 2152.718682425363,
			"y": 643.3665199999996,
			"width": 138.49999999999955,
			"height": 118.63863833333278,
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
			"index": "b2Z",
			"roundness": {
				"type": 2
			},
			"seed": 188776368,
			"version": 5,
			"versionNonce": 1846618283,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076939,
			"created": 1795213902237,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					138.49999999999955,
					-118.63863833333278
				]
			],
			"startBinding": {
				"elementId": "JJibaZUPgHV7iB3m03nb",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "Z3eBZclI",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false,
			"hasTextLink": false
		},
		{
			"id": "IZKhFfSk",
			"type": "arrow",
			"x": 2152.718682425363,
			"y": 649.9060999999999,
			"width": 138.5,
			"height": 32.31666666666672,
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
			"index": "b2a",
			"roundness": {
				"type": 2
			},
			"seed": 283039323,
			"version": 5,
			"versionNonce": 359877509,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076939,
			"created": 1795213902237,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					138.5,
					32.31666666666672
				]
			],
			"startBinding": {
				"elementId": "JJibaZUPgHV7iB3m03nb",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "84FL8SfW",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false,
			"hasTextLink": false
		},
		{
			"id": "A69Z7zrp",
			"type": "arrow",
			"x": 2152.718682425363,
			"y": 655.0462400000001,
			"width": 138.49999999999955,
			"height": 150.96823166666684,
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
			"index": "b2b",
			"roundness": {
				"type": 2
			},
			"seed": 2032213171,
			"version": 5,
			"versionNonce": 652008267,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076939,
			"created": 1795213902237,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					138.49999999999955,
					150.96823166666684
				]
			],
			"startBinding": {
				"elementId": "JJibaZUPgHV7iB3m03nb",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "y9235Nnt",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false,
			"hasTextLink": false
		},
		{
			"id": "EHugmANb",
			"type": "rectangle",
			"x": 3356.364007132394,
			"y": 1056,
			"width": 482,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"seed": 97864883,
			"version": 3,
			"versionNonce": 788670469,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "ivB50756"
				},
				{
					"id": "5luMu57m",
					"type": "arrow"
				}
			],
			"updated": 1795221076940,
			"created": 1795300000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"index": "b2c",
			"hasTextLink": false
		},
		{
			"id": "ivB50756",
			"type": "text",
			"x": 3396.1700679234095,
			"y": 1069,
			"width": 402.38787841796875,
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
			"index": "b2d",
			"roundness": null,
			"seed": 1117648195,
			"version": 1,
			"versionNonce": 556032685,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795215883426,
			"created": 1795213883830,
			"locked": false,
			"text": "P1 – 50 máy: /26 → .0 – .63",
			"rawText": "P1 – 50 máy: /26 → .0 – .63",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "EHugmANb",
			"originalText": "P1 – 50 máy: /26 → .0 – .63",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "wpNFgFUL",
			"type": "rectangle",
			"x": 3356.364007132394,
			"y": 1167,
			"width": 498,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"seed": 849238916,
			"version": 3,
			"versionNonce": 1807854277,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "mjoaRsuU"
				},
				{
					"id": "4gi4piUf",
					"type": "arrow"
				}
			],
			"updated": 1795221076940,
			"created": 1795300000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"index": "b2e",
			"hasTextLink": false
		},
		{
			"id": "mjoaRsuU",
			"type": "text",
			"x": 3393.208062308175,
			"y": 1180,
			"width": 424.3118896484375,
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
			"index": "b2f",
			"roundness": null,
			"seed": 527350438,
			"version": 1,
			"versionNonce": 1076119705,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795215883426,
			"created": 1795213883830,
			"locked": false,
			"text": "P2 – 20 máy: /27 → .64 – .95",
			"rawText": "P2 – 20 máy: /27 → .64 – .95",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "wpNFgFUL",
			"originalText": "P2 – 20 máy: /27 → .64 – .95",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "In3OIOnH",
			"type": "rectangle",
			"x": 3356.364007132394,
			"y": 1278,
			"width": 514,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"seed": 999260189,
			"version": 3,
			"versionNonce": 252673413,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "byOA0HNk"
				},
				{
					"id": "gB18AIYT",
					"type": "arrow"
				}
			],
			"updated": 1795221076940,
			"created": 1795300000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"index": "b2g",
			"hasTextLink": false
		},
		{
			"id": "byOA0HNk",
			"type": "text",
			"x": 3404.134026663644,
			"y": 1291,
			"width": 418.4599609375,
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
			"index": "b2h",
			"roundness": null,
			"seed": 928448959,
			"version": 1,
			"versionNonce": 586115713,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795215883426,
			"created": 1795213883830,
			"locked": false,
			"text": "P3 – 10 máy: /28 → .96 – .111",
			"rawText": "P3 – 10 máy: /28 → .96 – .111",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "In3OIOnH",
			"originalText": "P3 – 10 máy: /28 → .96 – .111",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "5luMu57m",
			"type": "arrow",
			"x": 3212.364007132394,
			"y": 1252.6013640000003,
			"width": 138.50000000000045,
			"height": 159.75134766666747,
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
			"index": "b2i",
			"roundness": {
				"type": 2
			},
			"seed": 936922683,
			"version": 6,
			"versionNonce": 140554731,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076955,
			"created": 1795213902237,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					138.50000000000045,
					-159.75134766666747
				]
			],
			"startBinding": {
				"elementId": "CuNGMGmSrCGIZEG8pSH4",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "EHugmANb",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false,
			"hasTextLink": false
		},
		{
			"id": "4gi4piUf",
			"type": "arrow",
			"x": 3212.364007132394,
			"y": 1257.0413639999997,
			"width": 138.50000000000045,
			"height": 57.26134766666655,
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
			"index": "b2j",
			"roundness": {
				"type": 2
			},
			"seed": 1114533344,
			"version": 6,
			"versionNonce": 2028551307,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076956,
			"created": 1795213902237,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					138.50000000000045,
					-57.26134766666655
				]
			],
			"startBinding": {
				"elementId": "CuNGMGmSrCGIZEG8pSH4",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "wpNFgFUL",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false,
			"hasTextLink": false
		},
		{
			"id": "gB18AIYT",
			"type": "arrow",
			"x": 3212.364007132394,
			"y": 1261.481364,
			"width": 138.50000000000045,
			"height": 45.22865233333346,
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
			"index": "b2k",
			"roundness": {
				"type": 2
			},
			"seed": 541179956,
			"version": 6,
			"versionNonce": 1766290219,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076956,
			"created": 1795213902237,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					138.50000000000045,
					45.22865233333346
				]
			],
			"startBinding": {
				"elementId": "CuNGMGmSrCGIZEG8pSH4",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "In3OIOnH",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false,
			"hasTextLink": false
		},
		{
			"id": "Rw609xhT",
			"type": "rectangle",
			"x": -1980.8720703125,
			"y": 661.5,
			"width": 590,
			"height": 96,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"seed": 303019087,
			"version": 3,
			"versionNonce": 1704435781,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "zORZbgmK"
				},
				{
					"id": "i8RDeWgu",
					"type": "arrow"
				}
			],
			"updated": 1795221076940,
			"created": 1795300000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"index": "b2l",
			"hasTextLink": false
		},
		{
			"id": "zORZbgmK",
			"type": "text",
			"x": -1975.8720703125,
			"y": 674.5,
			"width": 471.8880920410156,
			"height": 70,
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
			"index": "b2m",
			"roundness": null,
			"seed": 1475307947,
			"version": 5,
			"versionNonce": 487638155,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076939,
			"created": 1795213883830,
			"locked": false,
			"text": "Gói đi ra: src = private IP của máy\n→ đổi thành public IP",
			"rawText": "Gói đi ra: src = private IP của máy\n→ đổi thành public IP",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "Rw609xhT",
			"originalText": "Gói đi ra: src = private IP của máy\n→ đổi thành public IP",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "KEjmlhnl",
			"type": "rectangle",
			"x": -1980.8720703125,
			"y": 787.5,
			"width": 574,
			"height": 96,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"seed": 409080268,
			"version": 3,
			"versionNonce": 17175301,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "gbcWJNG5"
				},
				{
					"id": "BGwBnMxa",
					"type": "arrow"
				}
			],
			"updated": 1795221076940,
			"created": 1795300000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"index": "b2n",
			"hasTextLink": false
		},
		{
			"id": "gbcWJNG5",
			"type": "text",
			"x": -1975.8720703125,
			"y": 800.5,
			"width": 475.5365905761719,
			"height": 70,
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
			"index": "b2o",
			"roundness": null,
			"seed": 678721947,
			"version": 5,
			"versionNonce": 213114277,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076939,
			"created": 1795213883830,
			"locked": false,
			"text": "Gói đi vào: dst = public IP\n→ đổi lại thành private IP của máy",
			"rawText": "Gói đi vào: dst = public IP\n→ đổi lại thành private IP của máy",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "KEjmlhnl",
			"originalText": "Gói đi vào: dst = public IP\n→ đổi lại thành private IP của máy",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "i8RDeWgu",
			"type": "arrow",
			"x": -2094.8720703125,
			"y": 769.3562749999998,
			"width": 108.5,
			"height": 56.95933541666648,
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
			"index": "b2p",
			"roundness": {
				"type": 2
			},
			"seed": 1678835592,
			"version": 5,
			"versionNonce": 792591147,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076939,
			"created": 1795213902237,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					108.5,
					-56.95933541666648
				]
			],
			"startBinding": {
				"elementId": "jfljoQoaF1LlqsajAIxN",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "Rw609xhT",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false,
			"hasTextLink": false
		},
		{
			"id": "BGwBnMxa",
			"type": "arrow",
			"x": -2094.8720703125,
			"y": 775.6562749999998,
			"width": 108.5,
			"height": 56.96566458333348,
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
			"index": "b2q",
			"roundness": {
				"type": 2
			},
			"seed": 175568139,
			"version": 5,
			"versionNonce": 1746067717,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076940,
			"created": 1795213902237,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					108.5,
					56.96566458333348
				]
			],
			"startBinding": {
				"elementId": "jfljoQoaF1LlqsajAIxN",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "KEjmlhnl",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false,
			"hasTextLink": false
		},
		{
			"id": "mMkgGYau",
			"type": "rectangle",
			"x": -2412.6162109375,
			"y": 1268.5,
			"width": 750,
			"height": 96,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"seed": 820114734,
			"version": 3,
			"versionNonce": 2013713861,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "lADxVxz6"
				},
				{
					"id": "ZWqr6hVV",
					"type": "arrow"
				}
			],
			"updated": 1795221076940,
			"created": 1795300000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"index": "b2r",
			"hasTextLink": false
		},
		{
			"id": "lADxVxz6",
			"type": "text",
			"x": -2407.6162109375,
			"y": 1281.5,
			"width": 648.8997802734375,
			"height": 70,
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
			"index": "b2s",
			"roundness": null,
			"seed": 364321087,
			"version": 5,
			"versionNonce": 2144034251,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076940,
			"created": 1795213883830,
			"locked": false,
			"text": "Port forwarding cho inbound (Internet → LAN):\nphải config tay từng port",
			"rawText": "Port forwarding cho inbound (Internet → LAN):\nphải config tay từng port",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "mMkgGYau",
			"originalText": "Port forwarding cho inbound (Internet → LAN):\nphải config tay từng port",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "ZWqr6hVV",
			"type": "arrow",
			"x": -2527.1162109375,
			"y": 1273.0981654166665,
			"width": 109,
			"height": 41.32616916666666,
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
			"index": "b2t",
			"roundness": {
				"type": 2
			},
			"seed": 687353461,
			"version": 5,
			"versionNonce": 997881957,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795221076940,
			"created": 1795213902237,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					109,
					41.32616916666666
				]
			],
			"startBinding": {
				"elementId": "NOPmeMjvqPVStNKiaEdF",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "mMkgGYau",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false,
			"hasTextLink": false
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
		"currentItemFontSize": 28,
		"currentItemTextAlign": "left",
		"currentItemStartArrowhead": null,
		"currentItemEndArrowhead": "arrow",
		"currentItemArrowType": "round",
		"currentItemFrameRole": null,
		"scrollX": 1403.1850633940207,
		"scrollY": 1050.2427244154899,
		"zoom": {
			"value": 0.525026
		},
		"currentItemRoundness": "round",
		"gridSize": 20,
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