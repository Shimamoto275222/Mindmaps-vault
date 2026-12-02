---

excalidraw-plugin: parsed
tags: [excalidraw]

---
==⚠  Switch to EXCALIDRAW VIEW in the MORE OPTIONS menu of this document. ⚠== You can decompress Drawing data with the command palette: 'Decompress current Excalidraw file'. For more info check in plugin settings under 'Saving'


# Excalidraw Data

## Text Elements
MAC address -> 6 bytes -> 6 cặp hex ^pPknvp55

Preamble - 8 bytes - Sync clock ^ssBuHrT3

Frame ^BeaiMEvr

How to know Dst MAC ??? ^gvpRVlnm

ARP - Address resolution protocol ^7gt7G8pm

3 types of sending Frame ^vDwxXs2z

Unicast ^MPTZbwF0

Broadcast  ^sJlGvdpK

Multicast ^BkU3Gxr4

Gửi cho 1 thiết bị duy nhất ^PWKBhqrM

DstMAC: MAC bình thường (vd aa:bb:cc:11:22:33) ^qlXOiFi0

Gửi cho Tất cả máy trong LAN ^5IDeCJHC

DstMAC: FF:FF:FF:FF:FF:FF ^KbBsTwJo

Gửi cho 1 nhóm thiết bị đăng ký ^DQOXM6sm

Dải 01:00:5E:xx:xx:xx (IPv4) ^QLeffB11

ARP request ^DwUEeK8A

Switch = Layer2 (data link) ^GukFLRgz

MAC table ^alxF8MCd

Nếu Dst MAC đã có trong table → forward chỉ ra đúng cổng đó (unicast). ^BQOd6dRc

Collision Domain ^Q1MirGM5

Broadcast Domain ^xm5dt4av

vùng mạng mà 2 frame có thể "đụng" nhau (collision). 
Trong vùng này, tại 1 thời điểm chỉ 1 thiết bị được truyền. ^Y7cjaicI

vùng mạng mà 1 broadcast frame (Dst MAC = FF:FF:FF:FF:FF:FF) 
lan tới được. Mọi máy trong cùng broadcast domain đều nhận broadcast. ^0N9U8DQp

 a4:83:e7 : 5b:c8:91
\__OUI___/ \_Serial_/
 (24 bit)   (24 bit) ^DY2d1XoA

DstMAC ^ZIiqFcBZ

SrcMAC ^iqPc1QMY

EtherType - 2 bytes - Payload bên trong là gì?
0x0800 = IPv4, 0x86DD = IPv6, 0x0806 = ARP ^8z0ZlkYn

Payload - min 46 bytes, MAX 1500 bytes ^Xi23t13n

FCS - 4 bytes - Checksum CRC32 — phát hiện lỗi truyền ^lXtI3bM6

Nếu Dst MAC chưa có → flood ra tất cả cổng còn lại (giống Hub)
— gọi là unknown unicast flooding. ^qvAghVLO

Nếu Dst MAC = FF:FF:FF:FF:FF:FF (broadcast) → flood ra mọi cổng
trừ cổng nhận vào (chỉ trong cùng VLAN). ^xw66v8GM

DHCP discover ^se1Sommr

cloud ^kC6vcjBf

Cáp quang (Fiber) ^KBUZ2xDQ

Cáp đồng (Ethernet Cat5e/Cat6) ^ht3xFJ7b

Device ^wfFtv6eu

Wifi ^tmoxlXcX

Multi-mode (MMF): Ánh sáng đi nhiều đường trong sợi
-> Khoảng cách ngắn, trong toà nhà ^moz6SD8C

Single-mode (SMF): Ánh sáng chỉ đi 1 đường (1 mode)
-> Đi xa km, ISP backbone ^MEMUAlIM

Cat5e - max 1Gbps - 100m ^gqnFgWtb

Cat6 - 10Gbps tới ~55m, 100m chỉ 1Gbps
-> 10Gbps đủ 100m: dùng Cat6a ^AmmcdWTt

Wifi băng tần 2.4GHz - 30m, xuyên tường tốt ^DyOEErJL

Wifi băng tần 5GHz - 15m, xuyên tường kém ^VrTve7Zv

Bluetooth - 2.4GHz - 10m ^hEN6wvTr

Physical layer ^uBEEsr8L

Router ^4xjV4xjp

Switch tự học: frame vào cổng X → ghi (Src MAC ↔ cổng X) vào table.
Đây là cách MAC table được xây dựng. ^vIFShP88

ARP chỉ dùng trong cùng subnet.
Máy đích ở mạng khác → ARP hỏi
MAC của default gateway (router),
rồi gửi frame tới router. ^RZ5QW8W5

Máy bạn
192.168.1.10
MAC aa:aa:aa ^Z1OLzCt5

Máy bố
192.168.1.5
MAC bb:bb:bb ^vlFhn6cL

Các máy khác
trong LAN ^hakVNWtE

1. ARP Request (broadcast) ^I9MDswL0

Dst MAC = FF:FF:FF:FF:FF:FF → cả LAN đều nhận
Payload: "Ai có IP 192.168.1.5? Trả MAC về cho aa:aa:aa" ^HXmv0xh9

đúng IP 192.168.1.5
→ trả lời ^FeJXN969

không phải IP của mình
→ bỏ qua ^Bg32rum9

2. ARP Reply (unicast) ^7Oow3ulH

Unicast: gửi thẳng về máy bạn (aa:aa:aa)
Payload: "Tao là 192.168.1.5, MAC = bb:bb:bb" ^wbx1YwmQ

lưu vào ARP cache
192.168.1.5 → bb:bb:bb ^J9vY2AL8

Lần sau không cần hỏi lại.
Thời gian lưu tùy OS: Windows ~15–45 giây,
Linux vài chục giây → vài phút, router Cisco 4 giờ ^vE0hZ4Sy

3. Ethernet frame (Dst MAC = bb:bb:bb) ^1JotsqY4

Giờ mới gói IP packet vào Ethernet frame
với Dst MAC đúng và gửi đi ^YykRLk2E

* MAC viết tắt cho gọn — MAC thật có 6 cặp hex, vd aa:aa:aa:aa:aa:aa ^7FyKO2RA

Quy trình ARP — hỏi MAC từ IP (cùng LAN) ^XYwdoM3G

Chú thích: ^JO8XGKXI

Hành động ^Xuv0eOzz

Giải thích ^vPU955fC

Nét liền = gửi đi, nét đứt = trả lời ^8tyPEm6n

## Element Links
bnFNCFld: [[Collision-domain-broadcast-domain]]

p4ug8oa9: [[Collision-domain-broadcast-domain]]

## Embedded Files
1e0908b21f0c25bfec0293f8b89c7b9a11ad4d97: [[Pasted Image 20261118024318_054.png]]

dc7f08f2c4a6842ed7512198002052c35a84df56: [[Pasted Image 20261119043928_455.png]]

%%
## Drawing
```json
{
	"type": "excalidraw",
	"version": 2,
	"source": "https://github.com/zsviczian/obsidian-excalidraw-plugin/releases/tag/2.28.1",
	"elements": [
		{
			"type": "rectangle",
			"version": 695,
			"versionNonce": 562885550,
			"isDeleted": false,
			"id": "yUu1wVXXYax7l1rxf3wP_",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": 1212.9303448106357,
			"y": 1440.2601430365978,
			"strokeColor": "#343a40",
			"backgroundColor": "#ced4da",
			"width": 58.14103866046347,
			"height": 38.76069244030904,
			"seed": 938971570,
			"groupIds": [
				"FyJUMdLwyz4p0YU9urQvS"
			],
			"boundElements": [
				{
					"id": "rCC4j3T1",
					"type": "arrow"
				},
				{
					"id": "kIxbZ3do",
					"type": "arrow"
				}
			],
			"updated": 1795036532253,
			"index": "ar",
			"frameId": null,
			"roundness": {
				"type": 1
			},
			"created": 1794944349271,
			"link": null,
			"hasTextLink": false,
			"locked": false
		},
		{
			"type": "rectangle",
			"version": 799,
			"versionNonce": 1257793522,
			"isDeleted": false,
			"id": "nZ2nvOO6pfh1ObtRNJWwH",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": 1207.3850359562675,
			"y": 1483.335108353422,
			"strokeColor": "#343a40",
			"backgroundColor": "#ced4da",
			"width": 68.31684981684984,
			"height": 9.351355868465966,
			"seed": 1715374962,
			"groupIds": [
				"FyJUMdLwyz4p0YU9urQvS"
			],
			"boundElements": [],
			"updated": 1794944351861,
			"index": "as",
			"frameId": null,
			"roundness": {
				"type": 1
			},
			"created": 1794944349271,
			"link": null,
			"hasTextLink": false,
			"locked": false
		},
		{
			"type": "rectangle",
			"version": 968,
			"versionNonce": 122329522,
			"isDeleted": false,
			"id": "Br_huOgcnvreHyaKCEdfE",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": 1257.7528435623603,
			"y": 1486.759548530607,
			"strokeColor": "#343a40",
			"backgroundColor": "#343a40",
			"width": 12.241641915449078,
			"height": 2.3597905067140177,
			"seed": 754994482,
			"groupIds": [
				"FyJUMdLwyz4p0YU9urQvS"
			],
			"boundElements": [],
			"updated": 1794944351861,
			"index": "at",
			"frameId": null,
			"roundness": {
				"type": 1
			},
			"created": 1794944349271,
			"link": null,
			"hasTextLink": false,
			"locked": false
		},
		{
			"type": "rectangle",
			"version": 1069,
			"versionNonce": 1710265202,
			"isDeleted": false,
			"id": "b5XWbpN_eMFxQH025B8U2",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": 1236.06472244019,
			"y": 1479.6252981614712,
			"strokeColor": "#343a40",
			"backgroundColor": "#343a40",
			"width": 12.241641915449078,
			"height": 2.3597905067140177,
			"seed": 1101256434,
			"groupIds": [
				"FyJUMdLwyz4p0YU9urQvS"
			],
			"boundElements": [],
			"updated": 1794944351861,
			"index": "au",
			"frameId": null,
			"roundness": {
				"type": 1
			},
			"created": 1794944349271,
			"link": null,
			"hasTextLink": false,
			"locked": false
		},
		{
			"type": "rectangle",
			"version": 1396,
			"versionNonce": 2033276210,
			"isDeleted": false,
			"id": "IC4TOJNHVjZIGP1fdGDKE",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": 1217.9235124593208,
			"y": 1444.7443691070534,
			"strokeColor": "#343a40",
			"backgroundColor": "#343a40",
			"width": 48.22892577732466,
			"height": 30.250725686721108,
			"seed": 347089074,
			"groupIds": [
				"FyJUMdLwyz4p0YU9urQvS"
			],
			"boundElements": [],
			"updated": 1794944351861,
			"index": "av",
			"frameId": null,
			"roundness": {
				"type": 1
			},
			"created": 1794944349271,
			"link": null,
			"hasTextLink": false,
			"locked": false
		},
		{
			"id": "pvxxGKZW",
			"type": "rectangle",
			"x": 1405.7018857731173,
			"y": 1435.973303629243,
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
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "pPknvp55"
				},
				{
					"id": "rCC4j3T1",
					"type": "arrow"
				},
				{
					"id": "XF5xOtki",
					"type": "arrow"
				}
			],
			"updated": 1795400000000,
			"created": 1795400000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"roughness": 0,
			"seed": 770553512,
			"versionNonce": 120874425,
			"version": 1,
			"index": "aw",
			"hasTextLink": false
		},
		{
			"id": "pPknvp55",
			"type": "text",
			"x": 1454.7238279117892,
			"y": 1448.973303629243,
			"width": 511.95611572265625,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "ax",
			"roundness": null,
			"seed": 1629406318,
			"version": 203,
			"versionNonce": 1564282610,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1794944472070,
			"created": 1794944392843,
			"locked": false,
			"text": "MAC address -> 6 bytes -> 6 cặp hex",
			"rawText": "MAC address -> 6 bytes -> 6 cặp hex",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "pvxxGKZW",
			"originalText": "MAC address -> 6 bytes -> 6 cặp hex",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "rCC4j3T1",
			"type": "arrow",
			"x": 1277.071383471099,
			"y": 1459.948978538591,
			"width": 122.63050230201861,
			"height": 6.225811878056902,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "ay",
			"roundness": {
				"type": 2
			},
			"seed": 1118552306,
			"version": 96,
			"versionNonce": 206811813,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795233331590,
			"created": 1794944467804,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					122.63050230201861,
					6.225811878056902
				]
			],
			"startBinding": {
				"elementId": "yUu1wVXXYax7l1rxf3wP_",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "pvxxGKZW",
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
			"id": "zK6hTMqN",
			"type": "image",
			"x": 1207.3850359562675,
			"y": 1902.973303629243,
			"width": 849,
			"height": 149,
			"angle": 0,
			"strokeColor": "transparent",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "az",
			"roundness": null,
			"seed": 1542313646,
			"version": 510,
			"versionNonce": 381876206,
			"isDeleted": false,
			"boundElements": [
				{
					"id": "RXiY5u9d",
					"type": "arrow"
				},
				{
					"id": "2woMKIas",
					"type": "arrow"
				},
				{
					"id": "GFOsDwO1",
					"type": "arrow"
				},
				{
					"id": "5HbT2rb7",
					"type": "arrow"
				},
				{
					"id": "W2xSg91R",
					"type": "arrow"
				},
				{
					"id": "9MxWe16i",
					"type": "arrow"
				},
				{
					"id": "ogBfZd1a",
					"type": "arrow"
				}
			],
			"updated": 1795036599310,
			"created": 1794944598041,
			"link": null,
			"locked": false,
			"status": "pending",
			"fileId": "1e0908b21f0c25bfec0293f8b89c7b9a11ad4d97",
			"scale": [
				1,
				1
			],
			"crop": null,
			"hasTextLink": false
		},
		{
			"type": "ellipse",
			"version": 696,
			"versionNonce": 1061717806,
			"isDeleted": false,
			"id": "DbQpurpBGwLNeMphjDQR4",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": 716.4285714285713,
			"y": 3146.560168293403,
			"strokeColor": "transparent",
			"backgroundColor": "transparent",
			"width": 78.0993216705532,
			"height": 55.04798003210792,
			"seed": 903515186,
			"groupIds": [
				"epXF0kaASNqM2E_bNiqcB"
			],
			"boundElements": [
				{
					"id": "4lLEsMQa",
					"type": "arrow"
				},
				{
					"id": "Lgtfjb7z",
					"type": "arrow"
				}
			],
			"updated": 1795037903342,
			"index": "b00",
			"frameId": null,
			"roundness": null,
			"created": 1795036163499,
			"link": null,
			"hasTextLink": false,
			"locked": false
		},
		{
			"type": "line",
			"version": 1342,
			"versionNonce": 1107063794,
			"isDeleted": false,
			"id": "P7wHGbzuqqpnIcOmOgi2k",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": 716.9052033084938,
			"y": 3168.601810934832,
			"strokeColor": "#495057",
			"backgroundColor": "#ced4da",
			"width": 76.2912166506336,
			"height": 55.40705416424723,
			"seed": 1390294514,
			"groupIds": [
				"LUId9zHD-2-RTgKI9Wwmd",
				"epXF0kaASNqM2E_bNiqcB"
			],
			"boundElements": [],
			"updated": 1795037859480,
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
			"index": "b01",
			"frameId": null,
			"roundness": null,
			"created": 1795036163499,
			"link": null,
			"hasTextLink": false,
			"locked": false,
			"polygon": false
		},
		{
			"type": "line",
			"version": 979,
			"versionNonce": 1093303342,
			"isDeleted": false,
			"id": "zvRPKt9YuunU_obxk5o0r",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": 717.296152418008,
			"y": 3168.901937237273,
			"strokeColor": "#495057",
			"backgroundColor": "#ced4da",
			"width": 75.44645745680035,
			"height": 23.965648782208696,
			"seed": 1833346994,
			"groupIds": [
				"LUId9zHD-2-RTgKI9Wwmd",
				"epXF0kaASNqM2E_bNiqcB"
			],
			"boundElements": [],
			"updated": 1795037859480,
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
			"index": "b02",
			"frameId": null,
			"roundness": null,
			"created": 1795036163499,
			"link": null,
			"hasTextLink": false,
			"locked": false,
			"polygon": false
		},
		{
			"type": "line",
			"version": 943,
			"versionNonce": 434972082,
			"isDeleted": false,
			"id": "D2mfcv8lhwRE2XNG94rLF",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": 755.8713465488302,
			"y": 3200.409121453973,
			"strokeColor": "#495057",
			"backgroundColor": "#ced4da",
			"width": 0.177311235298596,
			"height": 8.031860957629895,
			"seed": 221962610,
			"groupIds": [
				"LUId9zHD-2-RTgKI9Wwmd",
				"epXF0kaASNqM2E_bNiqcB"
			],
			"boundElements": [],
			"updated": 1795037859480,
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
			"index": "b03",
			"frameId": null,
			"roundness": null,
			"created": 1795036163499,
			"link": null,
			"hasTextLink": false,
			"locked": false,
			"polygon": false
		},
		{
			"type": "line",
			"version": 1616,
			"versionNonce": 589743726,
			"isDeleted": false,
			"id": "1hGDXqRvgY-915PwadPl8",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": 758.4822270420784,
			"y": 3164.985292047685,
			"strokeColor": "#495057",
			"backgroundColor": "#495057",
			"width": 14.718429540091822,
			"height": 11.844837249656242,
			"seed": 503440178,
			"groupIds": [
				"epXF0kaASNqM2E_bNiqcB"
			],
			"boundElements": [],
			"updated": 1795037859480,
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
			"index": "b04",
			"frameId": null,
			"roundness": null,
			"created": 1795036163499,
			"link": null,
			"hasTextLink": false,
			"locked": false,
			"polygon": false
		},
		{
			"type": "line",
			"version": 1622,
			"versionNonce": 476159858,
			"isDeleted": false,
			"id": "1oRbAEV4KEh9nL34U3Bii",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": 743.1479032485015,
			"y": 3175.0957481956584,
			"strokeColor": "#495057",
			"backgroundColor": "#495057",
			"width": 14.718429540091822,
			"height": 11.844837249656242,
			"seed": 167947506,
			"groupIds": [
				"epXF0kaASNqM2E_bNiqcB"
			],
			"boundElements": [],
			"updated": 1795037859480,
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
			"index": "b05",
			"frameId": null,
			"roundness": null,
			"created": 1795036163499,
			"link": null,
			"hasTextLink": false,
			"locked": false,
			"polygon": false
		},
		{
			"type": "line",
			"version": 1680,
			"versionNonce": 195020974,
			"isDeleted": false,
			"id": "BBAKTm3vT_ESyvDhuiBE0",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 3.141592653589793,
			"x": 762.3143707708562,
			"y": 3181.8268290517235,
			"strokeColor": "#495057",
			"backgroundColor": "#495057",
			"width": 14.718429540091822,
			"height": 11.844837249656242,
			"seed": 1455701682,
			"groupIds": [
				"epXF0kaASNqM2E_bNiqcB"
			],
			"boundElements": [],
			"updated": 1795037859480,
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
			"index": "b06",
			"frameId": null,
			"roundness": null,
			"created": 1795036163499,
			"link": null,
			"hasTextLink": false,
			"locked": false,
			"polygon": false
		},
		{
			"type": "line",
			"version": 1695,
			"versionNonce": 1436606770,
			"isDeleted": false,
			"id": "jNJ9XfnDQb4lBmx9wPVxo",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 3.141592653589793,
			"x": 776.689221412623,
			"y": 3172.699939755364,
			"strokeColor": "#495057",
			"backgroundColor": "#495057",
			"width": 14.718429540091822,
			"height": 11.844837249656242,
			"seed": 1089312882,
			"groupIds": [
				"epXF0kaASNqM2E_bNiqcB"
			],
			"boundElements": [],
			"updated": 1795037859480,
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
			"index": "b07",
			"frameId": null,
			"roundness": null,
			"created": 1795036163499,
			"link": null,
			"hasTextLink": false,
			"locked": false,
			"polygon": false
		},
		{
			"id": "y02BcHbo",
			"type": "rectangle",
			"x": 2186.3850359562675,
			"y": 1601.973303629243,
			"width": 546,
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
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "ssBuHrT3"
				},
				{
					"id": "RXiY5u9d",
					"type": "arrow"
				}
			],
			"updated": 1795400000000,
			"created": 1795400000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"seed": 1834994969,
			"versionNonce": 186760123,
			"version": 1,
			"index": "b08",
			"hasTextLink": false
		},
		{
			"id": "ssBuHrT3",
			"type": "text",
			"x": 2245.087062323455,
			"y": 1614.973303629243,
			"width": 428.595947265625,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b09",
			"roundness": null,
			"seed": 710640942,
			"version": 515,
			"versionNonce": 1968892658,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795037491355,
			"created": 1795036351529,
			"locked": false,
			"text": "Preamble - 8 bytes - Sync clock",
			"rawText": "Preamble - 8 bytes - Sync clock",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "y02BcHbo",
			"originalText": "Preamble - 8 bytes - Sync clock",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "RXiY5u9d",
			"type": "arrow",
			"x": 2062.3850359562675,
			"y": 1961.5647205523198,
			"width": 118.5,
			"height": 314.4887907692305,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0A",
			"roundness": {
				"type": 2
			},
			"seed": 1703424050,
			"version": 550,
			"versionNonce": 988351845,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795233331591,
			"created": 1795036426278,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					118.5,
					-314.4887907692305
				]
			],
			"startBinding": {
				"elementId": "zK6hTMqN",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "y02BcHbo",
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
			"id": "ynXMgWJo",
			"type": "rectangle",
			"x": 924.5278930991246,
			"y": 3137.9733036292428,
			"width": 152.85714285714286,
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
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "BeaiMEvr"
				},
				{
					"id": "4lLEsMQa",
					"type": "arrow"
				},
				{
					"id": "kIxbZ3do",
					"type": "arrow"
				},
				{
					"id": "2woMKIas",
					"type": "arrow"
				},
				{
					"id": "untdI9Lb",
					"type": "arrow"
				},
				{
					"id": "OYzTW0gw",
					"type": "arrow"
				}
			],
			"updated": 1795400000000,
			"created": 1795400000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#a5d8ff",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"roughness": 1,
			"seed": 764716921,
			"versionNonce": 334925810,
			"version": 1,
			"index": "b0B",
			"hasTextLink": false
		},
		{
			"id": "BeaiMEvr",
			"type": "text",
			"x": 950.3944833265242,
			"y": 3150.9733036292428,
			"width": 101.12396240234375,
			"height": 45,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0C",
			"roundness": null,
			"seed": 1247010798,
			"version": 36,
			"versionNonce": 988880750,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795037859480,
			"created": 1795036525182,
			"locked": false,
			"text": "Frame",
			"rawText": "Frame",
			"fontSize": 36,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "ynXMgWJo",
			"originalText": "Frame",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "4lLEsMQa",
			"type": "arrow",
			"x": 800.0278847059122,
			"y": 3174.063886784256,
			"width": 118.50000839321251,
			"height": 0.555363486787428,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0D",
			"roundness": {
				"type": 2
			},
			"seed": 764814382,
			"version": 70,
			"versionNonce": 1066145989,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795233331592,
			"created": 1795036528258,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					118.50000839321251,
					-0.555363486787428
				]
			],
			"startBinding": {
				"elementId": "DbQpurpBGwLNeMphjDQR4",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "ynXMgWJo",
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
			"id": "kIxbZ3do",
			"type": "arrow",
			"x": 1079.903985372905,
			"y": 3141.606488393034,
			"width": 131.3396693313157,
			"height": 1660.6340817941873,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0E",
			"roundness": {
				"type": 2
			},
			"seed": 256677934,
			"version": 59,
			"versionNonce": 108443685,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795233331592,
			"created": 1795036531428,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					131.3396693313157,
					-1660.6340817941873
				]
			],
			"startBinding": {
				"elementId": "ynXMgWJo",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "yUu1wVXXYax7l1rxf3wP_",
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
			"id": "2woMKIas",
			"type": "arrow",
			"x": 1080.6949256500523,
			"y": 3143.0118916643733,
			"width": 120.69011030621527,
			"height": 1110.324048035129,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0F",
			"roundness": {
				"type": 2
			},
			"seed": 550120046,
			"version": 85,
			"versionNonce": 160852869,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795233331592,
			"created": 1795036533231,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					120.69011030621527,
					-1110.324048035129
				]
			],
			"startBinding": {
				"elementId": "ynXMgWJo",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "zK6hTMqN",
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
			"id": "SrcBrFwM",
			"type": "rectangle",
			"x": 1251.0564319562677,
			"y": 3281.4733036292428,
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
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "gvpRVlnm"
				},
				{
					"id": "untdI9Lb",
					"type": "arrow"
				},
				{
					"id": "UHEEYRCD",
					"type": "arrow"
				}
			],
			"updated": 1795274084343,
			"created": 1795400000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"roughness": 0,
			"seed": 223590930,
			"versionNonce": 810300395,
			"version": 87,
			"index": "b0G",
			"hasTextLink": false
		},
		{
			"id": "gvpRVlnm",
			"type": "text",
			"x": 1282.0325061750177,
			"y": 3294.4733036292428,
			"width": 356.0478515625,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0H",
			"roundness": null,
			"seed": 667408366,
			"version": 246,
			"versionNonce": 1544846987,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795274084343,
			"created": 1795036573270,
			"locked": false,
			"text": "How to know Dst MAC ???",
			"rawText": "How to know Dst MAC ???",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "SrcBrFwM",
			"originalText": "How to know Dst MAC ???",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "untdI9Lb",
			"type": "arrow",
			"x": 1083.3850359562675,
			"y": 3178.2652675684944,
			"width": 161.6713960000002,
			"height": 128.92927212149652,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0I",
			"roundness": {
				"type": 2
			},
			"seed": 1756025134,
			"version": 202,
			"versionNonce": 163214635,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795274084343,
			"created": 1795036599309,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					161.6713960000002,
					128.92927212149652
				]
			],
			"startBinding": {
				"elementId": "ynXMgWJo",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "SrcBrFwM",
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
			"id": "xnvsDES9",
			"type": "rectangle",
			"x": 1755.3850359562675,
			"y": 3276.4733036292428,
			"width": 728.8571428571429,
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
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "7gt7G8pm"
				},
				{
					"id": "UHEEYRCD",
					"type": "arrow"
				},
				{
					"id": "pbJltxZ9",
					"type": "arrow"
				},
				{
					"id": "N9iWhWE4",
					"type": "arrow"
				},
				{
					"id": "7j4IAsx9",
					"type": "arrow"
				}
			],
			"updated": 1795400000000,
			"created": 1795400000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#a5d8ff",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"roughness": 1,
			"seed": 2065984536,
			"versionNonce": 1030415806,
			"version": 1,
			"index": "b0J",
			"hasTextLink": false
		},
		{
			"id": "7gt7G8pm",
			"type": "text",
			"x": 1817.0357143184328,
			"y": 3289.4733036292428,
			"width": 605.5557861328125,
			"height": 45,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0K",
			"roundness": null,
			"seed": 621204398,
			"version": 66,
			"versionNonce": 1440450802,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795037928151,
			"created": 1795036605983,
			"locked": false,
			"text": "ARP - Address resolution protocol",
			"rawText": "ARP - Address resolution protocol",
			"fontSize": 36,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "xnvsDES9",
			"originalText": "ARP - Address resolution protocol",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "UHEEYRCD",
			"type": "arrow",
			"x": 1675.0564319562673,
			"y": 3311.97947313112,
			"width": 74.3286040000005,
			"height": 0.0008609962460468523,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0L",
			"roundness": {
				"type": 2
			},
			"seed": 1747383022,
			"version": 128,
			"versionNonce": 145266635,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795274084344,
			"created": 1795036621994,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					74.3286040000005,
					0.0008609962460468523
				]
			],
			"startBinding": {
				"elementId": "SrcBrFwM",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "xnvsDES9",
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
			"id": "pbJltxZ9",
			"type": "arrow",
			"x": 2490.2421788134106,
			"y": 3294.8386990138583,
			"width": 124.0,
			"height": 361.86539538461557,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0M",
			"roundness": {
				"type": 2
			},
			"seed": 1378393266,
			"version": 46,
			"versionNonce": 1262827823,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796500000000,
			"created": 1795036635799,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					124.0,
					-361.86539538461557
				]
			],
			"startBinding": {
				"elementId": "xnvsDES9",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "QYsyR9s5",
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
			"id": "9kD7Jxlm",
			"type": "rectangle",
			"x": 4884.242178813411,
			"y": 2525.4733036292428,
			"width": 1230,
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
			"isDeleted": true,
			"boundElements": [
				{
					"type": "text",
					"id": "DP7Fpyh1"
				},
				{
					"id": "99eNlVB0",
					"type": "arrow"
				}
			],
			"updated": 1796400000000,
			"created": 1795400000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"seed": 944395462,
			"versionNonce": 324601683,
			"version": 6,
			"index": "b0N",
			"hasTextLink": false
		},
		{
			"id": "DP7Fpyh1",
			"type": "text",
			"x": 4889.242178813411,
			"y": 2538.4733036292428,
			"width": 1124.153564453125,
			"height": 105,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0O",
			"roundness": null,
			"seed": 1209248818,
			"version": 87,
			"versionNonce": 1392510657,
			"isDeleted": true,
			"boundElements": [],
			"updated": 1796400000000,
			"created": 1795036716614,
			"locked": false,
			"text": "① ARP Request: Máy bạn gửi 1 Ethernet frame với Dst MAC = FF:FF:FF:FF:FF:FF\n(broadcast — ai cũng nhận). Trong payload:\n\"Ai có IP 192.168.1.5? Trả MAC về cho aa:aa:aa\".",
			"rawText": "① ARP Request: Máy bạn gửi 1 Ethernet frame với Dst MAC = FF:FF:FF:FF:FF:FF\n(broadcast — ai cũng nhận). Trong payload:\n\"Ai có IP 192.168.1.5? Trả MAC về cho aa:aa:aa\".",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "9kD7Jxlm",
			"originalText": "① ARP Request: Máy bạn gửi 1 Ethernet frame với Dst MAC = FF:FF:FF:FF:FF:FF\n(broadcast — ai cũng nhận). Trong payload:\n\"Ai có IP 192.168.1.5? Trả MAC về cho aa:aa:aa\".",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "8r6XZvlp",
			"type": "rectangle",
			"x": 1963.5278930991249,
			"y": 4270.973303629243,
			"width": 543.7142857142858,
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
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "vDwxXs2z"
				},
				{
					"id": "OYzTW0gw",
					"type": "arrow"
				},
				{
					"id": "qDPFzUN3",
					"type": "arrow"
				},
				{
					"id": "2Iu6WgDk",
					"type": "arrow"
				},
				{
					"id": "iSKdLkdb",
					"type": "arrow"
				}
			],
			"updated": 1795400000000,
			"created": 1795400000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#a5d8ff",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"roughness": 1,
			"seed": 37064952,
			"versionNonce": 171897247,
			"version": 1,
			"index": "b0P",
			"hasTextLink": false
		},
		{
			"id": "vDwxXs2z",
			"type": "text",
			"x": 2013.0851091984553,
			"y": 4283.973303629243,
			"width": 444.599853515625,
			"height": 45,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0Q",
			"roundness": null,
			"seed": 277672430,
			"version": 249,
			"versionNonce": 385899314,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795037057015,
			"created": 1795037002214,
			"locked": false,
			"text": "3 types of sending Frame",
			"rawText": "3 types of sending Frame",
			"fontSize": 36,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "8r6XZvlp",
			"originalText": "3 types of sending Frame",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "OYzTW0gw",
			"type": "arrow",
			"x": 1083.3850359562678,
			"y": 3181.1518529279692,
			"width": 874.1428571428571,
			"height": 1117.6571014025467,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0R",
			"roundness": {
				"type": 2
			},
			"seed": 706588338,
			"version": 39,
			"versionNonce": 1639648837,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795233331597,
			"created": 1795037020129,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					874.1428571428571,
					1117.6571014025467
				]
			],
			"startBinding": {
				"elementId": "ynXMgWJo",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "8r6XZvlp",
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
			"id": "pNhxIGjb",
			"type": "rectangle",
			"x": 1519.3850359562675,
			"y": 4431.973303629243,
			"width": 162,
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
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "MPTZbwF0"
				},
				{
					"id": "qDPFzUN3",
					"type": "arrow"
				},
				{
					"id": "2mULv6Qe",
					"type": "arrow"
				}
			],
			"updated": 1795400000000,
			"created": 1795400000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"roughness": 0,
			"seed": 1384939777,
			"versionNonce": 1200187540,
			"version": 1,
			"index": "b0S",
			"hasTextLink": false
		},
		{
			"id": "MPTZbwF0",
			"type": "text",
			"x": 1548.921061957244,
			"y": 4444.973303629243,
			"width": 102.92794799804688,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0T",
			"roundness": null,
			"seed": 465334450,
			"version": 43,
			"versionNonce": 65822830,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795039424798,
			"created": 1795037031678,
			"locked": false,
			"text": "Unicast",
			"rawText": "Unicast",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "pNhxIGjb",
			"originalText": "Unicast",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "OhoYHGEF",
			"type": "rectangle",
			"x": 2250.3850359562675,
			"y": 4431.973303629243,
			"width": 210,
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
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "sJlGvdpK"
				},
				{
					"id": "2Iu6WgDk",
					"type": "arrow"
				},
				{
					"id": "Po3N21Cj",
					"type": "arrow"
				}
			],
			"updated": 1795400000000,
			"created": 1795400000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"roughness": 0,
			"seed": 1519288114,
			"versionNonce": 1128193758,
			"version": 1,
			"index": "b0U",
			"hasTextLink": false
		},
		{
			"id": "sJlGvdpK",
			"type": "text",
			"x": 2277.9650683049003,
			"y": 4444.973303629243,
			"width": 154.83993530273438,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0V",
			"roundness": null,
			"seed": 1559014062,
			"version": 55,
			"versionNonce": 266049262,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795037522408,
			"created": 1795037036887,
			"locked": false,
			"text": "Broadcast ",
			"rawText": "Broadcast ",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "OhoYHGEF",
			"originalText": "Broadcast ",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "R8C5VkCs",
			"type": "rectangle",
			"x": 2893.3850359562675,
			"y": 4431.973303629243,
			"width": 194,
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
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "BkU3Gxr4"
				},
				{
					"id": "iSKdLkdb",
					"type": "arrow"
				},
				{
					"id": "k1AXnCfu",
					"type": "arrow"
				}
			],
			"updated": 1795400000000,
			"created": 1795400000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"roughness": 0,
			"seed": 197552779,
			"versionNonce": 1195311056,
			"version": 1,
			"index": "b0W",
			"hasTextLink": false
		},
		{
			"id": "BkU3Gxr4",
			"type": "text",
			"x": 2927.2170672062675,
			"y": 4444.973303629243,
			"width": 126.3359375,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0X",
			"roundness": null,
			"seed": 2039250542,
			"version": 48,
			"versionNonce": 1312895794,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795037561757,
			"created": 1795037046126,
			"locked": false,
			"text": "Multicast",
			"rawText": "Multicast",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "R8C5VkCs",
			"originalText": "Multicast",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "qDPFzUN3",
			"type": "arrow",
			"x": 2193.103529289603,
			"y": 4347.973303629242,
			"width": 550.3664152380936,
			"height": 78.00000000000182,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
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
			"seed": 1738051250,
			"version": 71,
			"versionNonce": 410965637,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795233331606,
			"created": 1795037052807,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					-550.3664152380936,
					78.00000000000182
				]
			],
			"startBinding": {
				"elementId": "8r6XZvlp",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					1
				]
			},
			"endBinding": {
				"elementId": "pNhxIGjb",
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
			"id": "2Iu6WgDk",
			"type": "arrow",
			"x": 2243.437182622934,
			"y": 4347.973303629242,
			"width": 103.97107809523868,
			"height": 78.00000000000091,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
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
			"seed": 2010119922,
			"version": 66,
			"versionNonce": 902544869,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795233331608,
			"created": 1795037055149,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					103.97107809523868,
					78.00000000000091
				]
			],
			"startBinding": {
				"elementId": "8r6XZvlp",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					1
				]
			},
			"endBinding": {
				"elementId": "OhoYHGEF",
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
			"id": "iSKdLkdb",
			"type": "arrow",
			"x": 2285.770409289596,
			"y": 4347.973303629242,
			"width": 654.3030247619058,
			"height": 78.00000000000091,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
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
			"seed": 1120513522,
			"version": 66,
			"versionNonce": 465877317,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795233331610,
			"created": 1795037057015,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					654.3030247619058,
					78.00000000000091
				]
			],
			"startBinding": {
				"elementId": "8r6XZvlp",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					1
				]
			},
			"endBinding": {
				"elementId": "R8C5VkCs",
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
			"id": "v83GOSCT",
			"type": "rectangle",
			"x": 1359.3850359562675,
			"y": 4582.973303629243,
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
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "PWKBhqrM"
				},
				{
					"id": "2mULv6Qe",
					"type": "arrow"
				},
				{
					"id": "PylunEwX",
					"type": "arrow"
				}
			],
			"updated": 1795400000000,
			"created": 1795400000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"seed": 919421519,
			"versionNonce": 1224154289,
			"version": 1,
			"index": "b0b",
			"hasTextLink": false
		},
		{
			"id": "PWKBhqrM",
			"type": "text",
			"x": 1413.8084215763847,
			"y": 4595.973303629243,
			"width": 373.1532287597656,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0c",
			"roundness": null,
			"seed": 301560302,
			"version": 231,
			"versionNonce": 1680485554,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795098544257,
			"created": 1795037468036,
			"locked": false,
			"text": "Gửi cho 1 thiết bị duy nhất",
			"rawText": "Gửi cho 1 thiết bị duy nhất",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "v83GOSCT",
			"originalText": "Gửi cho 1 thiết bị duy nhất",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "2mULv6Qe",
			"type": "arrow",
			"x": 1600.4012359562676,
			"y": 4492.973303629243,
			"width": 0.030044444444229157,
			"height": 84.5,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0d",
			"roundness": {
				"type": 2
			},
			"seed": 1646079794,
			"version": 150,
			"versionNonce": 63391909,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795233331612,
			"created": 1795037479365,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					0.030044444444229157,
					84.5
				]
			],
			"startBinding": {
				"elementId": "pNhxIGjb",
				"mode": "inside",
				"fixedPoint": [
					0.5001,
					1
				]
			},
			"endBinding": {
				"elementId": "v83GOSCT",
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
			"id": "HqbRaSbi",
			"type": "rectangle",
			"x": 1207.3850359562675,
			"y": 4733.973303629243,
			"width": 786,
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
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "qlXOiFi0"
				},
				{
					"id": "PylunEwX",
					"type": "arrow"
				}
			],
			"updated": 1795400000000,
			"created": 1795400000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"seed": 1141736323,
			"versionNonce": 1805272899,
			"version": 1,
			"index": "b0e",
			"hasTextLink": false
		},
		{
			"id": "qlXOiFi0",
			"type": "text",
			"x": 1268.1203875187675,
			"y": 4746.973303629243,
			"width": 664.529296875,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0f",
			"roundness": null,
			"seed": 268862766,
			"version": 117,
			"versionNonce": 1804192498,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795098545771,
			"created": 1795037504669,
			"locked": false,
			"text": "DstMAC: MAC bình thường (vd aa:bb:cc:11:22:33)",
			"rawText": "DstMAC: MAC bình thường (vd aa:bb:cc:11:22:33)",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "HqbRaSbi",
			"originalText": "DstMAC: MAC bình thường (vd aa:bb:cc:11:22:33)",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "PylunEwX",
			"type": "arrow",
			"x": 1600.4350937340453,
			"y": 4649.473303629244,
			"width": 0.02668444444452689,
			"height": 78.99999999999909,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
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
			"seed": 450446702,
			"version": 177,
			"versionNonce": 375353029,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795233331622,
			"created": 1795037511080,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					0.02668444444452689,
					78.99999999999909
				]
			],
			"startBinding": {
				"elementId": "v83GOSCT",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					1
				]
			},
			"endBinding": {
				"elementId": "HqbRaSbi",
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
			"id": "ipmBEdJK",
			"type": "rectangle",
			"x": 2106.3850359562675,
			"y": 4582.973303629243,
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
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "5IDeCJHC"
				},
				{
					"id": "Po3N21Cj",
					"type": "arrow"
				},
				{
					"id": "zFuo5d1L",
					"type": "arrow"
				}
			],
			"updated": 1795400000000,
			"created": 1795400000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"seed": 1107737422,
			"versionNonce": 168382538,
			"version": 1,
			"index": "b0h",
			"hasTextLink": false
		},
		{
			"id": "5IDeCJHC",
			"type": "text",
			"x": 2145.066768134002,
			"y": 4595.973303629243,
			"width": 420.63653564453125,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0i",
			"roundness": null,
			"seed": 523796718,
			"version": 85,
			"versionNonce": 1996240818,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795098548332,
			"created": 1795037517173,
			"locked": false,
			"text": "Gửi cho Tất cả máy trong LAN",
			"rawText": "Gửi cho Tất cả máy trong LAN",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "ipmBEdJK",
			"originalText": "Gửi cho Tất cả máy trong LAN",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "Po3N21Cj",
			"type": "arrow",
			"x": 2355.4079559562674,
			"y": 4498.973303629243,
			"width": 0.02511999999978798,
			"height": 78.5,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0j",
			"roundness": {
				"type": 2
			},
			"seed": 183439406,
			"version": 95,
			"versionNonce": 528542725,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795233331615,
			"created": 1795037522408,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					0.02511999999978798,
					78.5
				]
			],
			"startBinding": {
				"elementId": "OhoYHGEF",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					1
				]
			},
			"endBinding": {
				"elementId": "ipmBEdJK",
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
			"id": "ABLf5zYm",
			"type": "rectangle",
			"x": 2130.3850359562675,
			"y": 4733.973303629243,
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
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "KbBsTwJo"
				},
				{
					"id": "zFuo5d1L",
					"type": "arrow"
				},
				{
					"id": "IZgLCmCN",
					"type": "arrow"
				},
				{
					"id": "CDyxrT5W",
					"type": "arrow"
				}
			],
			"updated": 1795400000000,
			"created": 1795400000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"seed": 1492407081,
			"versionNonce": 1582567056,
			"version": 1,
			"index": "b0k",
			"hasTextLink": false
		},
		{
			"id": "KbBsTwJo",
			"type": "text",
			"x": 2161.303081000213,
			"y": 4746.973303629243,
			"width": 388.1639099121094,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0l",
			"roundness": null,
			"seed": 313942770,
			"version": 90,
			"versionNonce": 34982194,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795098551521,
			"created": 1795037532529,
			"locked": false,
			"text": "DstMAC: FF:FF:FF:FF:FF:FF",
			"rawText": "DstMAC: FF:FF:FF:FF:FF:FF",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "ABLf5zYm",
			"originalText": "DstMAC: FF:FF:FF:FF:FF:FF",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "zFuo5d1L",
			"type": "arrow",
			"x": 2355.4345426229343,
			"y": 4649.473303629243,
			"width": 0.004213333333154878,
			"height": 79,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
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
			"seed": 1875289074,
			"version": 152,
			"versionNonce": 342838821,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795233331626,
			"created": 1795037540359,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					-0.004213333333154878,
					79
				]
			],
			"startBinding": {
				"elementId": "ipmBEdJK",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					1
				]
			},
			"endBinding": {
				"elementId": "ABLf5zYm",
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
			"id": "OVyKkbST",
			"type": "rectangle",
			"x": 2717.3850359562675,
			"y": 4582.973303629243,
			"width": 546,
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
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "DQOXM6sm"
				},
				{
					"id": "k1AXnCfu",
					"type": "arrow"
				},
				{
					"id": "ehQ4xIHA",
					"type": "arrow"
				}
			],
			"updated": 1795400000000,
			"created": 1795400000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"seed": 667541607,
			"versionNonce": 132693862,
			"version": 1,
			"index": "b0n",
			"hasTextLink": false
		},
		{
			"id": "DQOXM6sm",
			"type": "text",
			"x": 2774.0605730656425,
			"y": 4595.973303629243,
			"width": 432.64892578125,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0o",
			"roundness": null,
			"seed": 1285997234,
			"version": 137,
			"versionNonce": 1810837618,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795098556135,
			"created": 1795037551240,
			"locked": false,
			"text": "Gửi cho 1 nhóm thiết bị đăng ký",
			"rawText": "Gửi cho 1 nhóm thiết bị đăng ký",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "OVyKkbST",
			"originalText": "Gửi cho 1 nhóm thiết bị đăng ký",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "k1AXnCfu",
			"type": "arrow",
			"x": 2990.4067826229348,
			"y": 4498.973303629243,
			"width": 0.03070222222186203,
			"height": 78.49999999999909,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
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
			"seed": 802915826,
			"version": 97,
			"versionNonce": 250553189,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795233331619,
			"created": 1795037561757,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					0.03070222222186203,
					78.49999999999909
				]
			],
			"startBinding": {
				"elementId": "R8C5VkCs",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					1
				]
			},
			"endBinding": {
				"elementId": "OVyKkbST",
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
			"id": "Zc5e6AIm",
			"type": "rectangle",
			"x": 2741.3850359562675,
			"y": 4733.973303629243,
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
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "QLeffB11"
				},
				{
					"id": "ehQ4xIHA",
					"type": "arrow"
				}
			],
			"updated": 1795400000000,
			"created": 1795400000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"seed": 1629816969,
			"versionNonce": 422168649,
			"version": 1,
			"index": "b0q",
			"hasTextLink": false
		},
		{
			"id": "QLeffB11",
			"type": "text",
			"x": 2791.778987372283,
			"y": 4746.973303629243,
			"width": 397.21209716796875,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0r",
			"roundness": null,
			"seed": 331289266,
			"version": 42,
			"versionNonce": 996599922,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795098557135,
			"created": 1795037566916,
			"locked": false,
			"text": "Dải 01:00:5E:xx:xx:xx (IPv4)",
			"rawText": "Dải 01:00:5E:xx:xx:xx (IPv4)",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "Zc5e6AIm",
			"originalText": "Dải 01:00:5E:xx:xx:xx (IPv4)",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "ehQ4xIHA",
			"type": "arrow",
			"x": 2990.439342622934,
			"y": 4649.473303629242,
			"width": 0.004213333333609626,
			"height": 79.00000000000091,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0s",
			"roundness": {
				"type": 2
			},
			"seed": 398664562,
			"version": 95,
			"versionNonce": 1093887045,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795233331634,
			"created": 1795037568776,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					-0.004213333333609626,
					79.00000000000091
				]
			],
			"startBinding": {
				"elementId": "OVyKkbST",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					1
				]
			},
			"endBinding": {
				"elementId": "Zc5e6AIm",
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
			"id": "Twmtr7YS",
			"type": "rectangle",
			"x": 2073.3850359562675,
			"y": 4884.973303629243,
			"width": 226,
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
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "DwUEeK8A"
				},
				{
					"id": "IZgLCmCN",
					"type": "arrow"
				}
			],
			"updated": 1795400000000,
			"created": 1795400000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"seed": 2111934281,
			"versionNonce": 535670252,
			"version": 1,
			"index": "b0t",
			"hasTextLink": false
		},
		{
			"id": "DwUEeK8A",
			"type": "text",
			"x": 2100.159068549041,
			"y": 4897.973303629243,
			"width": 172.45193481445312,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0u",
			"roundness": null,
			"seed": 25830702,
			"version": 61,
			"versionNonce": 22767282,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795098553542,
			"created": 1795037576984,
			"locked": false,
			"text": "ARP request",
			"rawText": "ARP request",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "Twmtr7YS",
			"originalText": "ARP request",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "IZgLCmCN",
			"type": "arrow",
			"x": 2345.1008892896016,
			"y": 4800.473303629243,
			"width": 148.36410666666643,
			"height": 79,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0v",
			"roundness": {
				"type": 2
			},
			"seed": 1217876402,
			"version": 113,
			"versionNonce": 940327301,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795233331629,
			"created": 1795037584313,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					-148.36410666666643,
					79
				]
			],
			"startBinding": {
				"elementId": "ABLf5zYm",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					1
				]
			},
			"endBinding": {
				"elementId": "Twmtr7YS",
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
			"id": "nIMSRzLp",
			"type": "rectangle",
			"x": -19,
			"y": 3137.9733036292428,
			"width": 605.4285714285714,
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
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "GukFLRgz"
				},
				{
					"id": "Lgtfjb7z",
					"type": "arrow"
				}
			],
			"updated": 1795400000000,
			"created": 1795400000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#a5d8ff",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"roughness": 1,
			"seed": 308087204,
			"versionNonce": 1747546239,
			"version": 1,
			"index": "b0w",
			"hasTextLink": false
		},
		{
			"id": "GukFLRgz",
			"type": "text",
			"x": 44.09837995256697,
			"y": 3150.9733036292428,
			"width": 479.2318115234375,
			"height": 45,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0x",
			"roundness": null,
			"seed": 1963381682,
			"version": 118,
			"versionNonce": 2054437230,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795037904011,
			"created": 1795037873266,
			"locked": false,
			"text": "Switch = Layer2 (data link)",
			"rawText": "Switch = Layer2 (data link)",
			"fontSize": 36,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "nIMSRzLp",
			"originalText": "Switch = Layer2 (data link)",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "Lgtfjb7z",
			"type": "arrow",
			"x": 592.4285714285714,
			"y": 3173.508523297468,
			"width": 123.99999999999989,
			"height": 0.5811398099922371,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0y",
			"roundness": {
				"type": 2
			},
			"seed": 1555932654,
			"version": 46,
			"versionNonce": 2083034021,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795233331638,
			"created": 1795037902494,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					123.99999999999989,
					0.5811398099922371
				]
			],
			"startBinding": {
				"elementId": "nIMSRzLp",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "DbQpurpBGwLNeMphjDQR4",
				"mode": "inside",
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
			"id": "wufRvjRf",
			"type": "rectangle",
			"x": 2614.2421788134106,
			"y": 3921.9733036292428,
			"width": 235.14285714285717,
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
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "alxF8MCd"
				},
				{
					"id": "N9iWhWE4",
					"type": "arrow"
				},
				{
					"id": "sP9SGjeu",
					"type": "arrow"
				},
				{
					"id": "28jsvvQP",
					"type": "arrow"
				},
				{
					"id": "HvPIe1QH",
					"type": "arrow"
				},
				{
					"id": "kZFfRtkY",
					"type": "arrow"
				},
				{
					"id": "DkJUvzFj",
					"type": "arrow"
				}
			],
			"updated": 1795400000000,
			"created": 1795400000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#a5d8ff",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"roughness": 1,
			"seed": 1342079771,
			"versionNonce": 1333997257,
			"version": 1,
			"index": "b0z",
			"hasTextLink": false
		},
		{
			"id": "alxF8MCd",
			"type": "text",
			"x": 2643.307633568921,
			"y": 3934.9733036292428,
			"width": 177.01194763183594,
			"height": 45,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b10",
			"roundness": null,
			"seed": 880153458,
			"version": 188,
			"versionNonce": 1206719346,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795037983827,
			"created": 1795037907835,
			"locked": false,
			"text": "MAC table",
			"rawText": "MAC table",
			"fontSize": 36,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "wufRvjRf",
			"originalText": "MAC table",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "N9iWhWE4",
			"type": "arrow",
			"x": 2489.375728847231,
			"y": 3337.4770628528727,
			"width": 119.73129326421304,
			"height": 594.4990112702262,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b11",
			"roundness": {
				"type": 2
			},
			"seed": 1345455026,
			"version": 149,
			"versionNonce": 1120262725,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795274059530,
			"created": 1795037928151,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					119.73129326421304,
					594.4990112702262
				]
			],
			"startBinding": {
				"elementId": "xnvsDES9",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "wufRvjRf",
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
			"id": "SlWRQO7B",
			"type": "rectangle",
			"x": 2979.385035956268,
			"y": 4023.9733036292428,
			"width": 1170,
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
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "BQOd6dRc"
				},
				{
					"id": "28jsvvQP",
					"type": "arrow"
				}
			],
			"updated": 1795400000000,
			"created": 1795400000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"seed": 1570259342,
			"versionNonce": 755043089,
			"version": 1,
			"index": "b12",
			"hasTextLink": false
		},
		{
			"id": "BQOd6dRc",
			"type": "text",
			"x": 3064.0885271672055,
			"y": 4036.9733036292428,
			"width": 1000.593017578125,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b13",
			"roundness": null,
			"seed": 500099442,
			"version": 223,
			"versionNonce": 859745413,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795233331643,
			"created": 1795037945178,
			"locked": false,
			"text": "Nếu Dst MAC đã có trong table → forward chỉ ra đúng cổng đó (unicast).",
			"rawText": "Nếu Dst MAC đã có trong table → forward chỉ ra đúng cổng đó (unicast).",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "SlWRQO7B",
			"originalText": "Nếu Dst MAC đã có trong table → forward chỉ ra đúng cổng đó (unicast).",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "jKARTkx4",
			"type": "image",
			"x": 2979.385035956268,
			"y": 3517.9733036292428,
			"width": 824.9999999999999,
			"height": 290,
			"angle": 0,
			"strokeColor": "transparent",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b14",
			"roundness": null,
			"seed": 1738556914,
			"version": 100,
			"versionNonce": 1796701170,
			"isDeleted": false,
			"boundElements": [
				{
					"id": "sP9SGjeu",
					"type": "arrow"
				}
			],
			"updated": 1795037985409,
			"created": 1795037968304,
			"link": null,
			"locked": false,
			"status": "pending",
			"fileId": "dc7f08f2c4a6842ed7512198002052c35a84df56",
			"scale": [
				1,
				1
			],
			"crop": null,
			"hasTextLink": false
		},
		{
			"id": "sP9SGjeu",
			"type": "arrow",
			"x": 2855.385035956268,
			"y": 3943.8891067061672,
			"width": 118,
			"height": 267.2955061538478,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b15",
			"roundness": {
				"type": 2
			},
			"seed": 605503534,
			"version": 176,
			"versionNonce": 927469509,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795274059535,
			"created": 1795037977840,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					118,
					-267.2955061538478
				]
			],
			"startBinding": {
				"elementId": "wufRvjRf",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "jKARTkx4",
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
			"type": "ellipse",
			"version": 981,
			"versionNonce": 925232242,
			"isDeleted": false,
			"id": "861hzZwI-sLoz5s-eaozf",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": 2946,
			"y": 379.08686466415975,
			"strokeColor": "transparent",
			"backgroundColor": "transparent",
			"width": 78.0993216705532,
			"height": 55.04798003210792,
			"seed": 20968814,
			"groupIds": [
				"edXLW45zGKar_gxgmCJBW"
			],
			"boundElements": [
				{
					"id": "lAG4wYT2",
					"type": "arrow"
				},
				{
					"id": "zinsk3yD",
					"type": "arrow"
				}
			],
			"updated": 1795098794242,
			"index": "b16",
			"frameId": null,
			"roundness": null,
			"created": 1795039409674,
			"link": null,
			"hasTextLink": false,
			"locked": false
		},
		{
			"type": "line",
			"version": 1618,
			"versionNonce": 1810814706,
			"isDeleted": false,
			"id": "PW7AuTnV8duMPZRPAkJ9E",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": 2946.4766318799225,
			"y": 401.1285073055892,
			"strokeColor": "#495057",
			"backgroundColor": "#ced4da",
			"width": 76.2912166506336,
			"height": 55.40705416424723,
			"seed": 1287329710,
			"groupIds": [
				"G-UExSw9csN__uQyGQFhU",
				"edXLW45zGKar_gxgmCJBW"
			],
			"boundElements": [],
			"updated": 1795040872678,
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
			"index": "b17",
			"frameId": null,
			"roundness": null,
			"created": 1795039409674,
			"link": null,
			"hasTextLink": false,
			"locked": false,
			"polygon": false
		},
		{
			"type": "line",
			"version": 1255,
			"versionNonce": 1033578674,
			"isDeleted": false,
			"id": "nWaA-BjWnL6vNe8sndbgK",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": 2946.8675809894366,
			"y": 401.42863360802994,
			"strokeColor": "#495057",
			"backgroundColor": "#ced4da",
			"width": 75.44645745680035,
			"height": 23.965648782208696,
			"seed": 957870574,
			"groupIds": [
				"G-UExSw9csN__uQyGQFhU",
				"edXLW45zGKar_gxgmCJBW"
			],
			"boundElements": [],
			"updated": 1795040872678,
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
			"index": "b18",
			"frameId": null,
			"roundness": null,
			"created": 1795039409674,
			"link": null,
			"hasTextLink": false,
			"locked": false,
			"polygon": false
		},
		{
			"type": "line",
			"version": 1219,
			"versionNonce": 1096237682,
			"isDeleted": false,
			"id": "6DFzN-BnImgQuzDJMZVeE",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": 2985.442775120259,
			"y": 432.93581782472984,
			"strokeColor": "#495057",
			"backgroundColor": "#ced4da",
			"width": 0.177311235298596,
			"height": 8.031860957629895,
			"seed": 828343342,
			"groupIds": [
				"G-UExSw9csN__uQyGQFhU",
				"edXLW45zGKar_gxgmCJBW"
			],
			"boundElements": [],
			"updated": 1795040872678,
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
			"index": "b19",
			"frameId": null,
			"roundness": null,
			"created": 1795039409674,
			"link": null,
			"hasTextLink": false,
			"locked": false,
			"polygon": false
		},
		{
			"type": "line",
			"version": 1892,
			"versionNonce": 837428274,
			"isDeleted": false,
			"id": "yYplTUTmK2LX9qoqSNeGE",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": 2988.053655613507,
			"y": 397.5119884184428,
			"strokeColor": "#495057",
			"backgroundColor": "#495057",
			"width": 14.718429540091822,
			"height": 11.844837249656242,
			"seed": 1467666030,
			"groupIds": [
				"edXLW45zGKar_gxgmCJBW"
			],
			"boundElements": [],
			"updated": 1795040872678,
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
			"index": "b1A",
			"frameId": null,
			"roundness": null,
			"created": 1795039409674,
			"link": null,
			"hasTextLink": false,
			"locked": false,
			"polygon": false
		},
		{
			"type": "line",
			"version": 1898,
			"versionNonce": 1497026034,
			"isDeleted": false,
			"id": "HJgzOJliSRe8aGMb3Tlb8",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": 2972.71933181993,
			"y": 407.6224445664152,
			"strokeColor": "#495057",
			"backgroundColor": "#495057",
			"width": 14.718429540091822,
			"height": 11.844837249656242,
			"seed": 674418862,
			"groupIds": [
				"edXLW45zGKar_gxgmCJBW"
			],
			"boundElements": [],
			"updated": 1795040872678,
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
			"index": "b1B",
			"frameId": null,
			"roundness": null,
			"created": 1795039409674,
			"link": null,
			"hasTextLink": false,
			"locked": false,
			"polygon": false
		},
		{
			"type": "line",
			"version": 1956,
			"versionNonce": 743456690,
			"isDeleted": false,
			"id": "pqUACtMGmpJ9bu-e7BEPy",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 3.141592653589793,
			"x": 2991.885799342285,
			"y": 414.3535254224812,
			"strokeColor": "#495057",
			"backgroundColor": "#495057",
			"width": 14.718429540091822,
			"height": 11.844837249656242,
			"seed": 523274990,
			"groupIds": [
				"edXLW45zGKar_gxgmCJBW"
			],
			"boundElements": [],
			"updated": 1795040872678,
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
			"index": "b1C",
			"frameId": null,
			"roundness": null,
			"created": 1795039409674,
			"link": null,
			"hasTextLink": false,
			"locked": false,
			"polygon": false
		},
		{
			"type": "line",
			"version": 1971,
			"versionNonce": 1733392754,
			"isDeleted": false,
			"id": "3hNj0KFi5HuBKs8P-o_uB",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 3.141592653589793,
			"x": 3006.2606499840517,
			"y": 405.2266361261213,
			"strokeColor": "#495057",
			"backgroundColor": "#495057",
			"width": 14.718429540091822,
			"height": 11.844837249656242,
			"seed": 1526529326,
			"groupIds": [
				"edXLW45zGKar_gxgmCJBW"
			],
			"boundElements": [],
			"updated": 1795040872678,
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
			"index": "b1D",
			"frameId": null,
			"roundness": null,
			"created": 1795039409675,
			"link": null,
			"hasTextLink": false,
			"locked": false,
			"polygon": false
		},
		{
			"id": "bnFNCFld",
			"type": "rectangle",
			"x": 3144.0993216705533,
			"y": 262.5,
			"width": 379.14285714285717,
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
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "Q1MirGM5"
				},
				{
					"id": "lAG4wYT2",
					"type": "arrow"
				},
				{
					"id": "5aMeWglv",
					"type": "arrow"
				}
			],
			"updated": 1795400000000,
			"created": 1795400000000,
			"link": "[[Collision-domain-broadcast-domain]]",
			"locked": false,
			"backgroundColor": "#a5d8ff",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"roughness": 1,
			"seed": 1465722255,
			"versionNonce": 1962608095,
			"version": 3,
			"index": "b1E",
			"hasTextLink": false
		},
		{
			"id": "Q1MirGM5",
			"type": "text",
			"x": 3196.420811277138,
			"y": 275.5,
			"width": 274.4998779296875,
			"height": 45,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b1F",
			"roundness": null,
			"seed": 579534386,
			"version": 421,
			"versionNonce": 1444991973,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795233331644,
			"created": 1795039425364,
			"locked": false,
			"text": "Collision Domain",
			"rawText": "Collision Domain",
			"fontSize": 36,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "bnFNCFld",
			"originalText": "Collision Domain",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "p4ug8oa9",
			"type": "rectangle",
			"x": 3144.0993216705533,
			"y": 478.5,
			"width": 379.14285714285717,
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
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "xm5dt4av"
				},
				{
					"id": "zinsk3yD",
					"type": "arrow"
				},
				{
					"id": "QoUObU4Y",
					"type": "arrow"
				}
			],
			"updated": 1795400000000,
			"created": 1795400000000,
			"link": "[[Collision-domain-broadcast-domain]]",
			"locked": false,
			"backgroundColor": "#a5d8ff",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"roughness": 1,
			"seed": 1547523816,
			"versionNonce": 1574039084,
			"version": 3,
			"index": "b1G",
			"hasTextLink": false
		},
		{
			"id": "xm5dt4av",
			"type": "text",
			"x": 3173.128819089638,
			"y": 491.5,
			"width": 321.0838623046875,
			"height": 45,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b1H",
			"roundness": null,
			"seed": 1415880882,
			"version": 507,
			"versionNonce": 681951749,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795233331645,
			"created": 1795039444870,
			"locked": false,
			"text": "Broadcast Domain",
			"rawText": "Broadcast Domain",
			"fontSize": 36,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "p4ug8oa9",
			"originalText": "Broadcast Domain",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "lAG4wYT2",
			"type": "arrow",
			"x": 3029.1683583422046,
			"y": 402.0284901517505,
			"width": 108.9309633283483,
			"height": 98.59092717783903,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b1I",
			"roundness": {
				"type": 2
			},
			"seed": 722156014,
			"version": 387,
			"versionNonce": 1560743749,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795233331644,
			"created": 1795039457897,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					108.9309633283483,
					-98.59092717783903
				]
			],
			"startBinding": {
				"elementId": "861hzZwI-sLoz5s-eaozf",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "bnFNCFld",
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
			"id": "zinsk3yD",
			"type": "arrow",
			"x": 3029.174878370904,
			"y": 411.1585910833081,
			"width": 108.92444329964883,
			"height": 97.4789718906029,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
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
			"seed": 670544110,
			"version": 393,
			"versionNonce": 151599461,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795233331646,
			"created": 1795039460005,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					108.92444329964883,
					97.4789718906029
				]
			],
			"startBinding": {
				"elementId": "861hzZwI-sLoz5s-eaozf",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "p4ug8oa9",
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
			"id": "r2mSBsoH",
			"type": "rectangle",
			"x": 3643.2421788134106,
			"y": 250,
			"width": 974,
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
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "Y7cjaicI"
				},
				{
					"id": "5aMeWglv",
					"type": "arrow"
				}
			],
			"updated": 1795400000000,
			"created": 1795400000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"seed": 630046978,
			"versionNonce": 1428140171,
			"version": 1,
			"index": "b1K",
			"hasTextLink": false
		},
		{
			"id": "Y7cjaicI",
			"type": "text",
			"x": 3648.2421788134106,
			"y": 263,
			"width": 793.2650146484375,
			"height": 70,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b1L",
			"roundness": null,
			"seed": 585082862,
			"version": 436,
			"versionNonce": 1921815717,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795274059536,
			"created": 1795039478623,
			"locked": false,
			"text": "vùng mạng mà 2 frame có thể \"đụng\" nhau (collision). \nTrong vùng này, tại 1 thời điểm chỉ 1 thiết bị được truyền.",
			"rawText": "vùng mạng mà 2 frame có thể \"đụng\" nhau (collision). \nTrong vùng này, tại 1 thời điểm chỉ 1 thiết bị được truyền.",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "r2mSBsoH",
			"originalText": "vùng mạng mà 2 frame có thể \"đụng\" nhau (collision). \nTrong vùng này, tại 1 thời điểm chỉ 1 thiết bị được truyền.",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "5aMeWglv",
			"type": "arrow",
			"x": 3529.2421788134106,
			"y": 298.007225,
			"width": 108.5,
			"height": 0.00226041666655874,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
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
			"seed": 260031090,
			"version": 512,
			"versionNonce": 1448009381,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795233331645,
			"created": 1795039482705,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					108.5,
					0.00226041666655874
				]
			],
			"startBinding": {
				"elementId": "bnFNCFld",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "r2mSBsoH",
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
			"id": "kGDyMG1T",
			"type": "rectangle",
			"x": 3643.2421788134106,
			"y": 466,
			"width": 1134,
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
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "0N9U8DQp"
				},
				{
					"id": "QoUObU4Y",
					"type": "arrow"
				}
			],
			"updated": 1795400000000,
			"created": 1795400000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"seed": 1073210510,
			"versionNonce": 1976421761,
			"version": 1,
			"index": "b1N",
			"hasTextLink": false
		},
		{
			"id": "0N9U8DQp",
			"type": "text",
			"x": 3648.2421788134106,
			"y": 479,
			"width": 984.7152709960938,
			"height": 70,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b1O",
			"roundness": null,
			"seed": 2130981166,
			"version": 374,
			"versionNonce": 532461573,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795274059536,
			"created": 1795039498129,
			"locked": false,
			"text": "vùng mạng mà 1 broadcast frame (Dst MAC = FF:FF:FF:FF:FF:FF) \nlan tới được. Mọi máy trong cùng broadcast domain đều nhận broadcast.",
			"rawText": "vùng mạng mà 1 broadcast frame (Dst MAC = FF:FF:FF:FF:FF:FF) \nlan tới được. Mọi máy trong cùng broadcast domain đều nhận broadcast.",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "kGDyMG1T",
			"originalText": "vùng mạng mà 1 broadcast frame (Dst MAC = FF:FF:FF:FF:FF:FF) \nlan tới được. Mọi máy trong cùng broadcast domain đều nhận broadcast.",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "QoUObU4Y",
			"type": "arrow",
			"x": 3523.2421788134106,
			"y": 514.0071,
			"width": 114.5,
			"height": 0.002385416666584206,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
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
			"seed": 735775730,
			"version": 440,
			"versionNonce": 818332869,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795233331647,
			"created": 1795039507864,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					114.5,
					0.002385416666584206
				]
			],
			"startBinding": {
				"elementId": "p4ug8oa9",
				"mode": "inside",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "kGDyMG1T",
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
			"id": "QdgJKRtw",
			"type": "rectangle",
			"x": 2145.7018857731177,
			"y": 1400.973303629243,
			"width": 353.40000000000003,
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
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "DY2d1XoA"
				},
				{
					"id": "XF5xOtki",
					"type": "arrow"
				}
			],
			"updated": 1795400000000,
			"created": 1795400000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"seed": 73055864,
			"versionNonce": 1384115873,
			"version": 1,
			"index": "b1Q",
			"hasTextLink": false
		},
		{
			"id": "DY2d1XoA",
			"type": "text",
			"x": 2150.7018857731177,
			"y": 1413.973303629243,
			"width": 323.3998718261719,
			"height": 105,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b1R",
			"roundness": null,
			"seed": 1697758467,
			"version": 3,
			"versionNonce": 768700261,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795274059536,
			"created": 1795037504669,
			"locked": false,
			"text": " a4:83:e7 : 5b:c8:91\n\\__OUI___/ \\_Serial_/\n (24 bit)   (24 bit)",
			"rawText": " a4:83:e7 : 5b:c8:91\n\\__OUI___/ \\_Serial_/\n (24 bit)   (24 bit)",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 8,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "QdgJKRtw",
			"originalText": " a4:83:e7 : 5b:c8:91\n\\__OUI___/ \\_Serial_/\n (24 bit)   (24 bit)",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "XF5xOtki",
			"type": "arrow",
			"x": 2021.7018857731173,
			"y": 1466.479726706166,
			"width": 118.50000000000045,
			"height": 0.0063807692306454555,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b1S",
			"roundness": {
				"type": 2
			},
			"seed": 2049002166,
			"version": 2,
			"versionNonce": 1861228037,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795233331591,
			"created": 1795036621994,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					118.50000000000045,
					0.0063807692306454555
				]
			],
			"startBinding": {
				"elementId": "pvxxGKZW",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "QdgJKRtw",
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
			"id": "A7OMsy03",
			"type": "rectangle",
			"x": 2186.3850359562675,
			"y": 1732.973303629243,
			"width": 150,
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
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "ZIiqFcBZ"
				},
				{
					"id": "GFOsDwO1",
					"type": "arrow"
				}
			],
			"updated": 1795400000000,
			"created": 1795400000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"seed": 1378543651,
			"versionNonce": 636490683,
			"version": 1,
			"index": "b1T",
			"hasTextLink": false
		},
		{
			"id": "ZIiqFcBZ",
			"type": "text",
			"x": 2206.1270479801933,
			"y": 1745.973303629243,
			"width": 110.51597595214844,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b1U",
			"roundness": null,
			"seed": 1566741824,
			"version": 1,
			"versionNonce": 1226775387,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795098545771,
			"created": 1795037504669,
			"locked": false,
			"text": "DstMAC",
			"rawText": "DstMAC",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "A7OMsy03",
			"originalText": "DstMAC",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "BNQqvAXy",
			"type": "rectangle",
			"x": 2186.3850359562675,
			"y": 1863.973303629243,
			"width": 150,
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
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "iqPc1QMY"
				},
				{
					"id": "5HbT2rb7",
					"type": "arrow"
				}
			],
			"updated": 1795400000000,
			"created": 1795400000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"seed": 2115068136,
			"versionNonce": 1652060131,
			"version": 1,
			"index": "b1V",
			"hasTextLink": false
		},
		{
			"id": "iqPc1QMY",
			"type": "text",
			"x": 2210.8590426090996,
			"y": 1876.973303629243,
			"width": 101.05198669433594,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b1W",
			"roundness": null,
			"seed": 1625297388,
			"version": 1,
			"versionNonce": 1771344586,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795098545771,
			"created": 1795037504669,
			"locked": false,
			"text": "SrcMAC",
			"rawText": "SrcMAC",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "BNQqvAXy",
			"originalText": "SrcMAC",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "rH4d31P3",
			"type": "rectangle",
			"x": 2186.3850359562675,
			"y": 1994.973303629243,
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
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "8z0ZlkYn"
				},
				{
					"id": "W2xSg91R",
					"type": "arrow"
				}
			],
			"updated": 1795400000000,
			"created": 1795400000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"seed": 1541009434,
			"versionNonce": 1312091532,
			"version": 1,
			"index": "b1X",
			"hasTextLink": false
		},
		{
			"id": "8z0ZlkYn",
			"type": "text",
			"x": 2191.3850359562675,
			"y": 2007.973303629243,
			"width": 674.7437133789062,
			"height": 70,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b1Y",
			"roundness": null,
			"seed": 1093811398,
			"version": 3,
			"versionNonce": 991443653,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795274059537,
			"created": 1795037504669,
			"locked": false,
			"text": "EtherType - 2 bytes - Payload bên trong là gì?\n0x0800 = IPv4, 0x86DD = IPv6, 0x0806 = ARP",
			"rawText": "EtherType - 2 bytes - Payload bên trong là gì?\n0x0800 = IPv4, 0x86DD = IPv6, 0x0806 = ARP",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "rH4d31P3",
			"originalText": "EtherType - 2 bytes - Payload bên trong là gì?\n0x0800 = IPv4, 0x86DD = IPv6, 0x0806 = ARP",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "caZkmkmT",
			"type": "rectangle",
			"x": 2186.3850359562675,
			"y": 2160.9733036292428,
			"width": 658,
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
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "Xi23t13n"
				},
				{
					"id": "9MxWe16i",
					"type": "arrow"
				}
			],
			"updated": 1795400000000,
			"created": 1795400000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"seed": 1273833846,
			"versionNonce": 297489913,
			"version": 2,
			"index": "b1Z",
			"hasTextLink": false
		},
		{
			"id": "Xi23t13n",
			"type": "text",
			"x": 2238.5351214054863,
			"y": 2173.9733036292428,
			"width": 553.6998291015625,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b1a",
			"roundness": null,
			"seed": 105620219,
			"version": 2,
			"versionNonce": 622435681,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795098545771,
			"created": 1795037504669,
			"locked": false,
			"text": "Payload - min 46 bytes, MAX 1500 bytes",
			"rawText": "Payload - min 46 bytes, MAX 1500 bytes",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "caZkmkmT",
			"originalText": "Payload - min 46 bytes, MAX 1500 bytes",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "RFImCgHa",
			"type": "rectangle",
			"x": 2186.3850359562675,
			"y": 2291.9733036292428,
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
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "lXtI3bM6"
				},
				{
					"id": "ogBfZd1a",
					"type": "arrow"
				}
			],
			"updated": 1795400000000,
			"created": 1795400000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"seed": 543827637,
			"versionNonce": 1686876336,
			"version": 1,
			"index": "b1b",
			"hasTextLink": false
		},
		{
			"id": "lXtI3bM6",
			"type": "text",
			"x": 2251.2187761906425,
			"y": 2304.9733036292428,
			"width": 768.33251953125,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b1c",
			"roundness": null,
			"seed": 439498250,
			"version": 1,
			"versionNonce": 1566050724,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795098545771,
			"created": 1795037504669,
			"locked": false,
			"text": "FCS - 4 bytes - Checksum CRC32 — phát hiện lỗi truyền",
			"rawText": "FCS - 4 bytes - Checksum CRC32 — phát hiện lỗi truyền",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "RFImCgHa",
			"originalText": "FCS - 4 bytes - Checksum CRC32 — phát hiện lỗi truyền",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "GFOsDwO1",
			"type": "arrow",
			"x": 2062.3850359562675,
			"y": 1967.6108743984732,
			"width": 118.5,
			"height": 195.0772523076912,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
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
			"seed": 1668505096,
			"version": 2,
			"versionNonce": 2050996805,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795233331650,
			"created": 1795036621994,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					118.5,
					-195.0772523076912
				]
			],
			"startBinding": {
				"elementId": "zK6hTMqN",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "A7OMsy03",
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
			"id": "5HbT2rb7",
			"type": "arrow",
			"x": 2062.3850359562675,
			"y": 1973.6570282446273,
			"width": 118.5,
			"height": 75.66571384615372,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b1e",
			"roundness": {
				"type": 2
			},
			"seed": 665955734,
			"version": 2,
			"versionNonce": 1027221925,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795233331651,
			"created": 1795036621994,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					118.5,
					-75.66571384615372
				]
			],
			"startBinding": {
				"elementId": "zK6hTMqN",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "BNQqvAXy",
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
			"id": "W2xSg91R",
			"type": "arrow",
			"x": 2062.3850359562675,
			"y": 1980.5110359369353,
			"width": 118.5,
			"height": 59.70093807692297,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b1f",
			"roundness": {
				"type": 2
			},
			"seed": 1833236706,
			"version": 2,
			"versionNonce": 1608369253,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795233331652,
			"created": 1795036621994,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					118.5,
					59.70093807692297
				]
			],
			"startBinding": {
				"elementId": "zK6hTMqN",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "rH4d31P3",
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
			"id": "9MxWe16i",
			"type": "arrow",
			"x": 2062.3850359562675,
			"y": 1987.364720552319,
			"width": 118.5,
			"height": 195.06120923076946,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b1g",
			"roundness": {
				"type": 2
			},
			"seed": 1496432507,
			"version": 2,
			"versionNonce": 1926361029,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795233331653,
			"created": 1795036621994,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					118.5,
					195.06120923076946
				]
			],
			"startBinding": {
				"elementId": "zK6hTMqN",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "caZkmkmT",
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
			"id": "ogBfZd1a",
			"type": "arrow",
			"x": 2062.3850359562675,
			"y": 1993.4108743984732,
			"width": 118.5,
			"height": 314.4727476923074,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b1h",
			"roundness": {
				"type": 2
			},
			"seed": 1071697073,
			"version": 2,
			"versionNonce": 552185637,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795233331654,
			"created": 1795036621994,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					118.5,
					314.4727476923074
				]
			],
			"startBinding": {
				"elementId": "zK6hTMqN",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "RFImCgHa",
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
			"id": "L7ZEOnDW",
			"type": "rectangle",
			"x": 4884.242178813411,
			"y": 2726.4733036292428,
			"width": 1102,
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
			"isDeleted": true,
			"boundElements": [
				{
					"type": "text",
					"id": "hRRKN79U"
				},
				{
					"id": "XcBo6xuv",
					"type": "arrow"
				}
			],
			"updated": 1796400000000,
			"created": 1795400000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"seed": 1446243629,
			"versionNonce": 270700154,
			"version": 6,
			"index": "b1i",
			"hasTextLink": false
		},
		{
			"id": "hRRKN79U",
			"type": "text",
			"x": 4889.242178813411,
			"y": 2739.4733036292428,
			"width": 941.7164916992188,
			"height": 70,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b1j",
			"roundness": null,
			"seed": 120548042,
			"version": 8,
			"versionNonce": 465978163,
			"isDeleted": true,
			"boundElements": [],
			"updated": 1796400000000,
			"created": 1795037504669,
			"locked": false,
			"text": "② Tất cả máy LAN nhận, nhưng chỉ máy có IP 192.168.1.5 mới trả lời.\nCác máy khác bỏ qua.",
			"rawText": "② Tất cả máy LAN nhận, nhưng chỉ máy có IP 192.168.1.5 mới trả lời.\nCác máy khác bỏ qua.",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "L7ZEOnDW",
			"originalText": "② Tất cả máy LAN nhận, nhưng chỉ máy có IP 192.168.1.5 mới trả lời.\nCác máy khác bỏ qua.",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "YWR7xjth",
			"type": "rectangle",
			"x": 4884.242178813411,
			"y": 2892.4733036292428,
			"width": 718,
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
			"isDeleted": true,
			"boundElements": [
				{
					"type": "text",
					"id": "PI1uZpzf"
				},
				{
					"id": "QSE5n3oN",
					"type": "arrow"
				}
			],
			"updated": 1796400000000,
			"created": 1795400000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"seed": 2085537142,
			"versionNonce": 304815370,
			"version": 6,
			"index": "b1k",
			"hasTextLink": false
		},
		{
			"id": "PI1uZpzf",
			"type": "text",
			"x": 4889.242178813411,
			"y": 2905.4733036292428,
			"width": 620.7008056640625,
			"height": 70,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b1l",
			"roundness": null,
			"seed": 1448806887,
			"version": 8,
			"versionNonce": 594970203,
			"isDeleted": true,
			"boundElements": [],
			"updated": 1796400000000,
			"created": 1795037504669,
			"locked": false,
			"text": "③ ARP Reply: Máy bố gửi unicast về máy bạn:\n\"Tao là 192.168.1.5, MAC = bb:bb:bb\".",
			"rawText": "③ ARP Reply: Máy bố gửi unicast về máy bạn:\n\"Tao là 192.168.1.5, MAC = bb:bb:bb\".",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "YWR7xjth",
			"originalText": "③ ARP Reply: Máy bố gửi unicast về máy bạn:\n\"Tao là 192.168.1.5, MAC = bb:bb:bb\".",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "WuvMyW34",
			"type": "rectangle",
			"x": 4884.242178813411,
			"y": 3058.4733036292428,
			"width": 1214,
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
			"isDeleted": true,
			"boundElements": [
				{
					"type": "text",
					"id": "QramohEB"
				},
				{
					"id": "QEF5Z7kG",
					"type": "arrow"
				}
			],
			"updated": 1796400000000,
			"created": 1795400000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"seed": 2083033266,
			"versionNonce": 700678480,
			"version": 7,
			"index": "b1m",
			"hasTextLink": false
		},
		{
			"id": "QramohEB",
			"type": "text",
			"x": 4889.242178813411,
			"y": 3071.4733036292428,
			"width": 1026.573486328125,
			"height": 105,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b1n",
			"roundness": null,
			"seed": 1460713391,
			"version": 9,
			"versionNonce": 1546887971,
			"isDeleted": true,
			"boundElements": [],
			"updated": 1796400000000,
			"created": 1795037504669,
			"locked": false,
			"text": "④ Máy bạn cache cặp này vào ARP table, không cần hỏi lại lần sau.\nThời gian lưu tùy OS: Windows ~15–45 giây, Linux vài chục giây → vài phút,\nrouter Cisco 4 giờ.",
			"rawText": "④ Máy bạn cache cặp này vào ARP table, không cần hỏi lại lần sau.\nThời gian lưu tùy OS: Windows ~15–45 giây, Linux vài chục giây → vài phút,\nrouter Cisco 4 giờ.",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "WuvMyW34",
			"originalText": "④ Máy bạn cache cặp này vào ARP table, không cần hỏi lại lần sau.\nThời gian lưu tùy OS: Windows ~15–45 giây, Linux vài chục giây → vài phút,\nrouter Cisco 4 giờ.",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "yrNKi1IQ",
			"type": "rectangle",
			"x": 4884.242178813411,
			"y": 3259.4733036292428,
			"width": 942,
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
			"isDeleted": true,
			"boundElements": [
				{
					"type": "text",
					"id": "m4NOINxe"
				},
				{
					"id": "IXyTvm26",
					"type": "arrow"
				}
			],
			"updated": 1796400000000,
			"created": 1795400000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"seed": 1891272522,
			"versionNonce": 967021053,
			"version": 6,
			"index": "b1o",
			"hasTextLink": false
		},
		{
			"id": "m4NOINxe",
			"type": "text",
			"x": 4889.242178813411,
			"y": 3272.4733036292428,
			"width": 832.105712890625,
			"height": 70,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b1p",
			"roundness": null,
			"seed": 990034320,
			"version": 8,
			"versionNonce": 1786628939,
			"isDeleted": true,
			"boundElements": [],
			"updated": 1796400000000,
			"created": 1795037504669,
			"locked": false,
			"text": "⑤ Bây giờ máy bạn có thể gói IP packet vào Ethernet frame\nvới Dst MAC đúng và gửi.",
			"rawText": "⑤ Bây giờ máy bạn có thể gói IP packet vào Ethernet frame\nvới Dst MAC đúng và gửi.",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "yrNKi1IQ",
			"originalText": "⑤ Bây giờ máy bạn có thể gói IP packet vào Ethernet frame\nvới Dst MAC đúng và gửi.",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "xJjMNKry",
			"type": "rectangle",
			"x": 2979.385035956268,
			"y": 4144.973303629243,
			"width": 1022,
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
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "qvAghVLO"
				},
				{
					"id": "HvPIe1QH",
					"type": "arrow"
				}
			],
			"updated": 1795400000000,
			"created": 1795400000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"seed": 1441853748,
			"versionNonce": 1330745266,
			"version": 1,
			"index": "b1q",
			"hasTextLink": false
		},
		{
			"id": "qvAghVLO",
			"type": "text",
			"x": 2984.385035956268,
			"y": 4157.973303629243,
			"width": 884.08154296875,
			"height": 70,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b1r",
			"roundness": null,
			"seed": 2115008533,
			"version": 3,
			"versionNonce": 1191601445,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795274059540,
			"created": 1795037504669,
			"locked": false,
			"text": "Nếu Dst MAC chưa có → flood ra tất cả cổng còn lại (giống Hub)\n— gọi là unknown unicast flooding.",
			"rawText": "Nếu Dst MAC chưa có → flood ra tất cả cổng còn lại (giống Hub)\n— gọi là unknown unicast flooding.",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "xJjMNKry",
			"originalText": "Nếu Dst MAC chưa có → flood ra tất cả cổng còn lại (giống Hub)\n— gọi là unknown unicast flooding.",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "lNz4n8uN",
			"type": "rectangle",
			"x": 2979.385035956268,
			"y": 4300.973303629243,
			"width": 1038,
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
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "xw66v8GM"
				},
				{
					"id": "kZFfRtkY",
					"type": "arrow"
				}
			],
			"updated": 1795400000000,
			"created": 1795400000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"seed": 1576836401,
			"versionNonce": 997517820,
			"version": 2,
			"index": "b1s",
			"hasTextLink": false
		},
		{
			"id": "xw66v8GM",
			"type": "text",
			"x": 2984.385035956268,
			"y": 4313.973303629243,
			"width": 933.2806396484375,
			"height": 70,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b1t",
			"roundness": null,
			"seed": 1975334600,
			"version": 3,
			"versionNonce": 1437104261,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795274059540,
			"created": 1795037504669,
			"locked": false,
			"text": "Nếu Dst MAC = FF:FF:FF:FF:FF:FF (broadcast) → flood ra mọi cổng\ntrừ cổng nhận vào (chỉ trong cùng VLAN).",
			"rawText": "Nếu Dst MAC = FF:FF:FF:FF:FF:FF (broadcast) → flood ra mọi cổng\ntrừ cổng nhận vào (chỉ trong cùng VLAN).",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "lNz4n8uN",
			"originalText": "Nếu Dst MAC = FF:FF:FF:FF:FF:FF (broadcast) → flood ra mọi cổng\ntrừ cổng nhận vào (chỉ trong cùng VLAN).",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "28jsvvQP",
			"type": "arrow",
			"x": 2855.385035956268,
			"y": 3961.9572805523194,
			"width": 118.5,
			"height": 88.41831923076916,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b1u",
			"roundness": {
				"type": 2
			},
			"seed": 1706179536,
			"version": 4,
			"versionNonce": 832294693,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795274059535,
			"created": 1795036621994,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					118.5,
					88.41831923076916
				]
			],
			"startBinding": {
				"elementId": "wufRvjRf",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "SlWRQO7B",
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
			"id": "HvPIe1QH",
			"type": "arrow",
			"x": 2855.385035956268,
			"y": 3968.349749783088,
			"width": 118.50000000000045,
			"height": 214.66958653846314,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b1v",
			"roundness": {
				"type": 2
			},
			"seed": 434502101,
			"version": 4,
			"versionNonce": 1577099909,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795274059535,
			"created": 1795036621994,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					118.50000000000045,
					214.66958653846314
				]
			],
			"startBinding": {
				"elementId": "wufRvjRf",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "xJjMNKry",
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
			"id": "kZFfRtkY",
			"type": "arrow",
			"x": 2855.3827563745085,
			"y": 3975.5433781585625,
			"width": 118.50227958175992,
			"height": 356.87595816298835,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b1w",
			"roundness": {
				"type": 2
			},
			"seed": 1882321199,
			"version": 4,
			"versionNonce": 20187621,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795274059535,
			"created": 1795036621994,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					118.50227958175992,
					356.87595816298835
				]
			],
			"startBinding": {
				"elementId": "wufRvjRf",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "lNz4n8uN",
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
			"id": "LlEV9tDi",
			"type": "rectangle",
			"x": 2379.3850359562675,
			"y": 4884.973303629243,
			"width": 258,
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
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "se1Sommr"
				},
				{
					"id": "CDyxrT5W",
					"type": "arrow"
				}
			],
			"updated": 1795400000000,
			"created": 1795400000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"seed": 2076903184,
			"versionNonce": 1682512040,
			"version": 1,
			"index": "b1x",
			"hasTextLink": false
		},
		{
			"id": "se1Sommr",
			"type": "text",
			"x": 2409.685077154998,
			"y": 4897.973303629243,
			"width": 197.39991760253906,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b1y",
			"roundness": null,
			"seed": 524032728,
			"version": 1,
			"versionNonce": 911156924,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795098545771,
			"created": 1795037504669,
			"locked": false,
			"text": "DHCP discover",
			"rawText": "DHCP discover",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "LlEV9tDi",
			"originalText": "DHCP discover",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "CDyxrT5W",
			"type": "arrow",
			"x": 2364.778862622933,
			"y": 4800.473303629243,
			"width": 134.28314666666802,
			"height": 79,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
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
			"seed": 843859532,
			"version": 2,
			"versionNonce": 1987299557,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795233331631,
			"created": 1795036621994,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					134.28314666666802,
					79
				]
			],
			"startBinding": {
				"elementId": "ABLf5zYm",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					1
				]
			},
			"endBinding": {
				"elementId": "LlEV9tDi",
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
			"id": "QYsyR9s5",
			"type": "rectangle",
			"x": 2614.2421788134106,
			"y": 2498.9733036292428,
			"width": 2354.0,
			"height": 868.0,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"isDeleted": false,
			"boundElements": [
				{
					"id": "pbJltxZ9",
					"type": "arrow"
				},
				{
					"type": "arrow",
					"id": "C4vDFk3T"
				}
			],
			"updated": 1796500000000,
			"created": 1795400000000,
			"link": null,
			"locked": false,
			"seed": 2064956324,
			"versionNonce": 2106143563,
			"version": 4,
			"index": "b20",
			"hasTextLink": false
		},
		{
			"id": "1djdChHt",
			"type": "rectangle",
			"x": 2754.2421788134106,
			"y": 2467.4733036292428,
			"width": 400,
			"height": 131,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"isDeleted": true,
			"boundElements": [
				{
					"type": "text",
					"id": "S1HAKulq"
				}
			],
			"updated": 1796400000000,
			"created": 1795400000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffc9c9",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"seed": 1055085016,
			"versionNonce": 1662480773,
			"version": 6,
			"index": "b21",
			"hasTextLink": false
		},
		{
			"id": "S1HAKulq",
			"type": "text",
			"x": 2863.8722142138013,
			"y": 2480.4733036292428,
			"width": 180.73992919921875,
			"height": 105,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b22",
			"roundness": null,
			"seed": 1815228262,
			"version": 6,
			"versionNonce": 1476034236,
			"isDeleted": true,
			"boundElements": [],
			"updated": 1796400000000,
			"created": 1795037504669,
			"locked": false,
			"text": "Máy bạn\n192.168.1.10\nMAC aa:aa:aa",
			"rawText": "Máy bạn\n192.168.1.10\nMAC aa:aa:aa",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "1djdChHt",
			"originalText": "Máy bạn\n192.168.1.10\nMAC aa:aa:aa",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "7mj1oy3H",
			"type": "rectangle",
			"x": 3484.2421788134106,
			"y": 2484.9733036292428,
			"width": 400,
			"height": 96,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"isDeleted": true,
			"boundElements": [
				{
					"type": "text",
					"id": "nhX1JyGF"
				}
			],
			"updated": 1796400000000,
			"created": 1795400000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#a5d8ff",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"seed": 1101220250,
			"versionNonce": 1700066872,
			"version": 6,
			"index": "b23",
			"hasTextLink": false
		},
		{
			"id": "nhX1JyGF",
			"type": "text",
			"x": 3554.714209453059,
			"y": 2497.9733036292428,
			"width": 259.0559387207031,
			"height": 70,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b24",
			"roundness": null,
			"seed": 1320560060,
			"version": 6,
			"versionNonce": 1840056699,
			"isDeleted": true,
			"boundElements": [],
			"updated": 1796400000000,
			"created": 1795037504669,
			"locked": false,
			"text": "Broadcast\nFF:FF:FF:FF:FF:FF",
			"rawText": "Broadcast\nFF:FF:FF:FF:FF:FF",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "7mj1oy3H",
			"originalText": "Broadcast\nFF:FF:FF:FF:FF:FF",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "qcII6CgF",
			"type": "rectangle",
			"x": 4214.242178813411,
			"y": 2467.4733036292428,
			"width": 400,
			"height": 131,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"isDeleted": true,
			"boundElements": [
				{
					"type": "text",
					"id": "Ymi6nW2J"
				}
			],
			"updated": 1796400000000,
			"created": 1795400000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffc9c9",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"seed": 796100149,
			"versionNonce": 1687122311,
			"version": 6,
			"index": "b25",
			"hasTextLink": false
		},
		{
			"id": "Ymi6nW2J",
			"type": "text",
			"x": 4325.636206523372,
			"y": 2480.4733036292428,
			"width": 177.21194458007812,
			"height": 105,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b26",
			"roundness": null,
			"seed": 465186501,
			"version": 6,
			"versionNonce": 212783496,
			"isDeleted": true,
			"boundElements": [],
			"updated": 1796400000000,
			"created": 1795037504669,
			"locked": false,
			"text": "Máy bố\n192.168.1.5\nMAC bb:bb:bb",
			"rawText": "Máy bố\n192.168.1.5\nMAC bb:bb:bb",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "qcII6CgF",
			"originalText": "Máy bố\n192.168.1.5\nMAC bb:bb:bb",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "BtbFyw1z",
			"type": "line",
			"x": 2954.2421788134106,
			"y": 2604.4733036292428,
			"width": 0,
			"height": 778.5,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b27",
			"roundness": null,
			"seed": 364996565,
			"version": 6,
			"versionNonce": 1095118128,
			"isDeleted": true,
			"boundElements": [],
			"updated": 1796400000000,
			"created": 1795036621994,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					778.5
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"polygon": false,
			"hasTextLink": false
		},
		{
			"id": "I66HDJY1",
			"type": "line",
			"x": 3684.2421788134106,
			"y": 2604.4733036292428,
			"width": 0,
			"height": 778.5,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b28",
			"roundness": null,
			"seed": 1716405931,
			"version": 6,
			"versionNonce": 925596274,
			"isDeleted": true,
			"boundElements": [],
			"updated": 1796400000000,
			"created": 1795036621994,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					778.5
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"polygon": false,
			"hasTextLink": false
		},
		{
			"id": "2GxA5jbv",
			"type": "line",
			"x": 4414.242178813411,
			"y": 2604.4733036292428,
			"width": 0,
			"height": 778.5,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b29",
			"roundness": null,
			"seed": 312083768,
			"version": 6,
			"versionNonce": 869139883,
			"isDeleted": true,
			"boundElements": [],
			"updated": 1796400000000,
			"created": 1795036621994,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					778.5
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"polygon": false,
			"hasTextLink": false
		},
		{
			"id": "totArZGV",
			"type": "text",
			"x": 3044.4179905809888,
			"y": 2667.9733036292428,
			"width": 549.6483764648438,
			"height": 70,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b2A",
			"roundness": null,
			"seed": 1690894047,
			"version": 6,
			"versionNonce": 1606034835,
			"isDeleted": true,
			"boundElements": [],
			"updated": 1796400000000,
			"created": 1795037504669,
			"locked": false,
			"text": "① ARP Request (broadcast)\n\"Ai có 192.168.1.5? Trả MAC về aa:aa:aa\"",
			"rawText": "① ARP Request (broadcast)\n\"Ai có 192.168.1.5? Trả MAC về aa:aa:aa\"",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "① ARP Request (broadcast)\n\"Ai có 192.168.1.5? Trả MAC về aa:aa:aa\"",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "XRRc3sP9",
			"type": "arrow",
			"x": 2954.2421788134106,
			"y": 2752.9733036292428,
			"width": 730,
			"height": 0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b2B",
			"roundness": null,
			"seed": 1560297017,
			"version": 6,
			"versionNonce": 1375722857,
			"isDeleted": true,
			"boundElements": [],
			"updated": 1796400000000,
			"created": 1795036621994,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					730,
					0
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false,
			"hasTextLink": false
		},
		{
			"id": "wfPh0chZ",
			"type": "text",
			"x": 3854.5497044481763,
			"y": 2832.9733036292428,
			"width": 389.38494873046875,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b2C",
			"roundness": null,
			"seed": 604353288,
			"version": 6,
			"versionNonce": 1763083173,
			"isDeleted": true,
			"boundElements": [],
			"updated": 1796400000000,
			"created": 1795037504669,
			"locked": false,
			"text": "② Tất cả máy LAN đều nhận",
			"rawText": "② Tất cả máy LAN đều nhận",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "② Tất cả máy LAN đều nhận",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "MjiY9GIk",
			"type": "arrow",
			"x": 3684.2421788134106,
			"y": 2882.9733036292428,
			"width": 730,
			"height": 0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b2D",
			"roundness": null,
			"seed": 760420866,
			"version": 6,
			"versionNonce": 1976687735,
			"isDeleted": true,
			"boundElements": [],
			"updated": 1796400000000,
			"created": 1795036621994,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					730,
					0
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false,
			"hasTextLink": false
		},
		{
			"id": "o1zbQjsD",
			"type": "text",
			"x": 3804.60628403802,
			"y": 2942.9733036292428,
			"width": 489.27178955078125,
			"height": 70,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b2E",
			"roundness": null,
			"seed": 1957214933,
			"version": 6,
			"versionNonce": 1623901741,
			"isDeleted": true,
			"boundElements": [],
			"updated": 1796400000000,
			"created": 1795037504669,
			"locked": false,
			"text": "③ ARP Reply (unicast)\n\"Tao là 192.168.1.5, MAC = bb:bb:bb\"",
			"rawText": "③ ARP Reply (unicast)\n\"Tao là 192.168.1.5, MAC = bb:bb:bb\"",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "③ ARP Reply (unicast)\n\"Tao là 192.168.1.5, MAC = bb:bb:bb\"",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "Wk0qWasB",
			"type": "arrow",
			"x": 4414.242178813411,
			"y": 3027.9733036292428,
			"width": 1460,
			"height": 0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b2F",
			"roundness": null,
			"seed": 1862671726,
			"version": 6,
			"versionNonce": 465234188,
			"isDeleted": true,
			"boundElements": [],
			"updated": 1796400000000,
			"created": 1795036621994,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					-1460,
					0
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false,
			"hasTextLink": false
		},
		{
			"id": "xAwucKtI",
			"type": "rectangle",
			"x": 2763.2421788134106,
			"y": 3079.9733036292428,
			"width": 382,
			"height": 96,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"isDeleted": true,
			"boundElements": [
				{
					"type": "text",
					"id": "k9b7Nwws"
				}
			],
			"updated": 1796400000000,
			"created": 1795400000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"seed": 41298190,
			"versionNonce": 1898095449,
			"version": 6,
			"index": "b2G",
			"hasTextLink": false
		},
		{
			"id": "k9b7Nwws",
			"type": "text",
			"x": 2800.4662236132153,
			"y": 3092.9733036292428,
			"width": 307.5519104003906,
			"height": 70,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b2H",
			"roundness": null,
			"seed": 403776326,
			"version": 6,
			"versionNonce": 564870806,
			"isDeleted": true,
			"boundElements": [],
			"updated": 1796400000000,
			"created": 1795037504669,
			"locked": false,
			"text": "④ Lưu vào ARP cache\n192.168.1.5 → bb:bb:bb",
			"rawText": "④ Lưu vào ARP cache\n192.168.1.5 → bb:bb:bb",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "xAwucKtI",
			"originalText": "④ Lưu vào ARP cache\n192.168.1.5 → bb:bb:bb",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "N3Jui71d",
			"type": "text",
			"x": 3072.3187779345044,
			"y": 3237.9733036292428,
			"width": 493.8468017578125,
			"height": 70,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b2I",
			"roundness": null,
			"seed": 1365963021,
			"version": 6,
			"versionNonce": 547508149,
			"isDeleted": true,
			"boundElements": [],
			"updated": 1796400000000,
			"created": 1795037504669,
			"locked": false,
			"text": "⑤ Bây giờ gửi được Ethernet frame\nDst MAC = bb:bb:bb",
			"rawText": "⑤ Bây giờ gửi được Ethernet frame\nDst MAC = bb:bb:bb",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "⑤ Bây giờ gửi được Ethernet frame\nDst MAC = bb:bb:bb",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "7IQYT5n4",
			"type": "arrow",
			"x": 2954.2421788134106,
			"y": 3322.9733036292428,
			"width": 1460,
			"height": 0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b2J",
			"roundness": null,
			"seed": 522564016,
			"version": 6,
			"versionNonce": 1432438509,
			"isDeleted": true,
			"boundElements": [],
			"updated": 1796400000000,
			"created": 1795036621994,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					1460,
					0
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false,
			"hasTextLink": false
		},
		{
			"id": "99eNlVB0",
			"type": "arrow",
			"x": 4759.742178813411,
			"y": 2925.7864405523187,
			"width": 119,
			"height": 320.0096738461539,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b2K",
			"roundness": {
				"type": 2
			},
			"seed": 1462289868,
			"version": 9,
			"versionNonce": 431099263,
			"isDeleted": true,
			"boundElements": [],
			"updated": 1796400000000,
			"created": 1795036621994,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					119,
					-320.0096738461539
				]
			],
			"startBinding": {
				"elementId": "QYsyR9s5",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "9kD7Jxlm",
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
			"id": "XcBo6xuv",
			"type": "arrow",
			"x": 4759.742178813411,
			"y": 2933.549754013859,
			"width": 119,
			"height": 152.0398007692329,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b2L",
			"roundness": {
				"type": 2
			},
			"seed": 221181457,
			"version": 9,
			"versionNonce": 1470699994,
			"isDeleted": true,
			"boundElements": [],
			"updated": 1796400000000,
			"created": 1795036621994,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					119,
					-152.0398007692329
				]
			],
			"startBinding": {
				"elementId": "QYsyR9s5",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "L7ZEOnDW",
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
			"id": "QSE5n3oN",
			"type": "arrow",
			"x": 4759.742178813411,
			"y": 2940.5728309369347,
			"width": 119,
			"height": 0.08595461538470772,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b2M",
			"roundness": {
				"type": 2
			},
			"seed": 289702308,
			"version": 9,
			"versionNonce": 674870623,
			"isDeleted": true,
			"boundElements": [],
			"updated": 1796400000000,
			"created": 1795036621994,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					119,
					-0.08595461538470772
				]
			],
			"startBinding": {
				"elementId": "QYsyR9s5",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "YWR7xjth",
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
			"id": "QEF5Z7kG",
			"type": "arrow",
			"x": 4759.742178813411,
			"y": 2948.33644055232,
			"width": 119,
			"height": 167.89032615384667,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b2N",
			"roundness": {
				"type": 2
			},
			"seed": 869329477,
			"version": 9,
			"versionNonce": 1703314865,
			"isDeleted": true,
			"boundElements": [],
			"updated": 1796400000000,
			"created": 1795036621994,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					119,
					167.89032615384667
				]
			],
			"startBinding": {
				"elementId": "QYsyR9s5",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "WuvMyW34",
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
			"id": "IXyTvm26",
			"type": "arrow",
			"x": 4759.742178813411,
			"y": 2956.099754013857,
			"width": 119,
			"height": 335.8601992307704,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b2O",
			"roundness": {
				"type": 2
			},
			"seed": 578868769,
			"version": 9,
			"versionNonce": 715349386,
			"isDeleted": true,
			"boundElements": [],
			"updated": 1796400000000,
			"created": 1795036621994,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					119,
					335.8601992307704
				]
			],
			"startBinding": {
				"elementId": "QYsyR9s5",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "yrNKi1IQ",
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
			"id": "1apPyFbH",
			"type": "rectangle",
			"x": -19,
			"y": 0,
			"width": 2715,
			"height": 1100.973303629243,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"Ktey-e37LHlg2O5kBTze-"
			],
			"frameId": null,
			"index": "b2P",
			"roundness": {
				"type": 3
			},
			"seed": 281272690,
			"version": 100,
			"versionNonce": 113629957,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795233492478,
			"created": 1794944221483,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"type": "rectangle",
			"version": 1833,
			"versionNonce": 358417355,
			"isDeleted": false,
			"id": "Ls8Jqt3FRJYSVauB2RLHX",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 1400.548189500484,
			"y": 252.41228343899894,
			"strokeColor": "#000000",
			"backgroundColor": "#ced4da",
			"width": 102.76327450143602,
			"height": 36.66670827281276,
			"seed": 1994352814,
			"groupIds": [
				"8F2WYfho-Y-HNXjs_mZNt",
				"J8ou5xXRjszGmFaNfSJiP",
				"19BFD_f1blDzQIqDT9RHv",
				"Ktey-e37LHlg2O5kBTze-"
			],
			"index": "b2Q",
			"frameId": null,
			"roundness": {
				"type": 1
			},
			"boundElements": [
				{
					"id": "VQT2LXaX",
					"type": "arrow"
				}
			],
			"updated": 1795233492478,
			"created": 1794943203166,
			"link": null,
			"hasTextLink": false,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 1753,
			"versionNonce": 1035874917,
			"isDeleted": false,
			"id": "ukhOd3TVpipqeiNrfCxiv",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 1429.0131340806915,
			"y": 210.92100828818633,
			"strokeColor": "#000000",
			"backgroundColor": "#ced4da",
			"width": 69.47376304322438,
			"height": 67.06147960422352,
			"seed": 478814958,
			"groupIds": [
				"8F2WYfho-Y-HNXjs_mZNt",
				"J8ou5xXRjszGmFaNfSJiP",
				"19BFD_f1blDzQIqDT9RHv",
				"Ktey-e37LHlg2O5kBTze-"
			],
			"index": "b2R",
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1795233492478,
			"created": 1794943203166,
			"link": null,
			"hasTextLink": false,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 2160,
			"versionNonce": 708858475,
			"isDeleted": false,
			"id": "utVQZX0suBKRc5X0cmzi5",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 1383.6622054274753,
			"y": 241.31577961959744,
			"strokeColor": "#000000",
			"backgroundColor": "#ced4da",
			"width": 48.24566878001696,
			"height": 46.79829871661643,
			"seed": 694392110,
			"groupIds": [
				"8F2WYfho-Y-HNXjs_mZNt",
				"J8ou5xXRjszGmFaNfSJiP",
				"19BFD_f1blDzQIqDT9RHv",
				"Ktey-e37LHlg2O5kBTze-"
			],
			"index": "b2S",
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1795233492478,
			"created": 1794943203166,
			"link": null,
			"hasTextLink": false,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 2093,
			"versionNonce": 1450483141,
			"isDeleted": false,
			"id": "Y--mKY7v-Xc4qLROnpKdw",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 1409.714866568681,
			"y": 222.49996879539066,
			"strokeColor": "#000000",
			"backgroundColor": "#ced4da",
			"width": 33.1187960148363,
			"height": 29.771288842561205,
			"seed": 919912302,
			"groupIds": [
				"8F2WYfho-Y-HNXjs_mZNt",
				"J8ou5xXRjszGmFaNfSJiP",
				"19BFD_f1blDzQIqDT9RHv",
				"Ktey-e37LHlg2O5kBTze-"
			],
			"index": "b2T",
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1795233492478,
			"created": 1794943203166,
			"link": null,
			"hasTextLink": false,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 1875,
			"versionNonce": 1862323467,
			"isDeleted": false,
			"id": "GRQOH32n5xz3FENxBPYOp",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 1475.3289761095102,
			"y": 250.48245668780015,
			"strokeColor": "#000000",
			"backgroundColor": "#ced4da",
			"width": 41.008818463014435,
			"height": 38.596535024013534,
			"seed": 1227268526,
			"groupIds": [
				"8F2WYfho-Y-HNXjs_mZNt",
				"J8ou5xXRjszGmFaNfSJiP",
				"19BFD_f1blDzQIqDT9RHv",
				"Ktey-e37LHlg2O5kBTze-"
			],
			"index": "b2U",
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1795233492478,
			"created": 1794943203166,
			"link": null,
			"hasTextLink": false,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 1142,
			"versionNonce": 403086629,
			"isDeleted": false,
			"id": "ArnQKcNo8pQC1-28DrYHR",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 1389.7968333054268,
			"y": 247.24559308010095,
			"strokeColor": "#ced4da",
			"backgroundColor": "#ced4da",
			"width": 42.491424834919776,
			"height": 41.35326166969867,
			"seed": 1937914862,
			"groupIds": [
				"J8ou5xXRjszGmFaNfSJiP",
				"19BFD_f1blDzQIqDT9RHv",
				"Ktey-e37LHlg2O5kBTze-"
			],
			"index": "b2V",
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1795233492478,
			"created": 1794943203166,
			"link": null,
			"hasTextLink": false,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 836,
			"versionNonce": 1192817579,
			"isDeleted": false,
			"id": "310EJuWVtYnXAJAObkYts",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 1447.0843792882201,
			"y": 231.3113087670061,
			"strokeColor": "#ced4da",
			"backgroundColor": "#ced4da",
			"width": 51.217342434948,
			"height": 55.0112196523515,
			"seed": 2079362606,
			"groupIds": [
				"J8ou5xXRjszGmFaNfSJiP",
				"19BFD_f1blDzQIqDT9RHv",
				"Ktey-e37LHlg2O5kBTze-"
			],
			"index": "b2W",
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1795233492478,
			"created": 1794943203166,
			"link": null,
			"hasTextLink": false,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 1034,
			"versionNonce": 165785733,
			"isDeleted": false,
			"id": "961OF_tZw9nB9NH5hHRc5",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 1464.9156022100128,
			"y": 250.66008257576215,
			"strokeColor": "#ced4da",
			"backgroundColor": "#ced4da",
			"width": 48.941016104505835,
			"height": 37.55938445229512,
			"seed": 2136643694,
			"groupIds": [
				"J8ou5xXRjszGmFaNfSJiP",
				"19BFD_f1blDzQIqDT9RHv",
				"Ktey-e37LHlg2O5kBTze-"
			],
			"index": "b2X",
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1795233492478,
			"created": 1794943203166,
			"link": null,
			"hasTextLink": false,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 934,
			"versionNonce": 1119045195,
			"isDeleted": false,
			"id": "bnfnpSHqe_Raj_VLZztF3",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 1422.0447896533524,
			"y": 224.10294205393797,
			"strokeColor": "#ced4da",
			"backgroundColor": "#ced4da",
			"width": 40.97387394795835,
			"height": 41.353261669698725,
			"seed": 361323182,
			"groupIds": [
				"J8ou5xXRjszGmFaNfSJiP",
				"19BFD_f1blDzQIqDT9RHv",
				"Ktey-e37LHlg2O5kBTze-"
			],
			"index": "b2Y",
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1795233492478,
			"created": 1794943203166,
			"link": null,
			"hasTextLink": false,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 887,
			"versionNonce": 1774409701,
			"isDeleted": false,
			"id": "j_UEES0Ack2ozYuxb1ayC",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 1404.592954453306,
			"y": 234.72579826266775,
			"strokeColor": "#ced4da",
			"backgroundColor": "#ced4da",
			"width": 56.528770539312866,
			"height": 51.59673015668829,
			"seed": 1965413614,
			"groupIds": [
				"J8ou5xXRjszGmFaNfSJiP",
				"19BFD_f1blDzQIqDT9RHv",
				"Ktey-e37LHlg2O5kBTze-"
			],
			"index": "b2Z",
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1795233492478,
			"created": 1794943203166,
			"link": null,
			"hasTextLink": false,
			"locked": false
		},
		{
			"type": "text",
			"version": 1099,
			"versionNonce": 145376491,
			"isDeleted": false,
			"id": "kC6vcjBf",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 1424.8014602661137,
			"y": 254.05372727674268,
			"strokeColor": "#000000",
			"backgroundColor": "#ced4da",
			"width": 50.39707946777344,
			"height": 27.714557979058117,
			"seed": 398001966,
			"groupIds": [
				"19BFD_f1blDzQIqDT9RHv",
				"Ktey-e37LHlg2O5kBTze-"
			],
			"fontSize": 20.529302206709755,
			"fontFamily": 1,
			"text": "cloud",
			"baseline": 19.714557979058117,
			"textAlign": "center",
			"verticalAlign": "top",
			"index": "b2a",
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1795233492478,
			"created": 1794943203166,
			"link": null,
			"hasTextLink": false,
			"locked": false,
			"rawText": "cloud",
			"containerId": null,
			"originalText": "cloud",
			"autoResize": true,
			"lineHeight": 1.3499999999999974,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"type": "line",
			"version": 2835,
			"versionNonce": 1639519045,
			"isDeleted": false,
			"id": "FR5RZS34heqSBcLwr1urv",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": 1420.0131828824956,
			"y": 550.2590306041517,
			"strokeColor": "#495057",
			"backgroundColor": "#ced4da",
			"width": 67.51988661992566,
			"height": 42.52159828877349,
			"seed": 494158702,
			"groupIds": [
				"kxxxXE8BFTrPq_MstJk5I",
				"Ktey-e37LHlg2O5kBTze-"
			],
			"boundElements": [],
			"updated": 1795233492478,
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
			"index": "b2b",
			"frameId": null,
			"roundness": {
				"type": 2
			},
			"created": 1794943366211,
			"link": null,
			"hasTextLink": false,
			"locked": false,
			"polygon": false
		},
		{
			"type": "ellipse",
			"version": 1005,
			"versionNonce": 8941451,
			"isDeleted": false,
			"id": "PTbpyMiUEesMpWBRwZsAl",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": 1416.0116855176716,
			"y": 532.611158786343,
			"strokeColor": "#495057",
			"backgroundColor": "#ced4da",
			"width": 67.97662896465694,
			"height": 42.710979260978974,
			"seed": 959817134,
			"groupIds": [
				"kxxxXE8BFTrPq_MstJk5I",
				"Ktey-e37LHlg2O5kBTze-"
			],
			"boundElements": [
				{
					"id": "VQT2LXaX",
					"type": "arrow"
				},
				{
					"id": "VU4O5hKg",
					"type": "arrow"
				},
				{
					"id": "57eo5O4B",
					"type": "arrow"
				}
			],
			"updated": 1795233492478,
			"index": "b2c",
			"frameId": null,
			"roundness": null,
			"created": 1794943366211,
			"link": null,
			"hasTextLink": false,
			"locked": false
		},
		{
			"type": "line",
			"version": 2225,
			"versionNonce": 2116051621,
			"isDeleted": false,
			"id": "_kWE6fBVk1wdzCn6dGQqL",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 3.141592653589793,
			"x": 1440.9112575790132,
			"y": 551.0178318053726,
			"strokeColor": "#495057",
			"backgroundColor": "#495057",
			"width": 16.679910465140814,
			"height": 12.67339451086911,
			"seed": 319864814,
			"groupIds": [
				"kxxxXE8BFTrPq_MstJk5I",
				"Ktey-e37LHlg2O5kBTze-"
			],
			"boundElements": [],
			"updated": 1795233492478,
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
			"index": "b2d",
			"frameId": null,
			"roundness": null,
			"created": 1794943366211,
			"link": null,
			"hasTextLink": false,
			"locked": false,
			"polygon": false
		},
		{
			"type": "line",
			"version": 2079,
			"versionNonce": 1015563819,
			"isDeleted": false,
			"id": "hqrkzfxht2YWd4VjUg9tF",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": 1464.5773799235985,
			"y": 569.1232749075989,
			"strokeColor": "#495057",
			"backgroundColor": "#495057",
			"width": 16.11559478975416,
			"height": 12.96922317330706,
			"seed": 789484078,
			"groupIds": [
				"kxxxXE8BFTrPq_MstJk5I",
				"Ktey-e37LHlg2O5kBTze-"
			],
			"boundElements": [],
			"updated": 1795233492478,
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
			"index": "b2e",
			"frameId": null,
			"roundness": null,
			"created": 1794943366211,
			"link": null,
			"hasTextLink": false,
			"locked": false,
			"polygon": false
		},
		{
			"type": "line",
			"version": 2294,
			"versionNonce": 1671874053,
			"isDeleted": false,
			"id": "EqSny5PuXU4jzJ9iQEQ2y",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 3.141592653589793,
			"x": 1433.7709027109172,
			"y": 568.4671644632269,
			"strokeColor": "#495057",
			"backgroundColor": "#495057",
			"width": 16.11559478975416,
			"height": 12.96922317330706,
			"seed": 672668782,
			"groupIds": [
				"kxxxXE8BFTrPq_MstJk5I",
				"Ktey-e37LHlg2O5kBTze-"
			],
			"boundElements": [],
			"updated": 1795233492478,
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
			"index": "b2f",
			"frameId": null,
			"roundness": null,
			"created": 1794943366211,
			"link": null,
			"hasTextLink": false,
			"locked": false,
			"polygon": false
		},
		{
			"type": "line",
			"version": 2339,
			"versionNonce": 596920523,
			"isDeleted": false,
			"id": "8wELIUxDfvQAeIoQuQwqx",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": 1454.300743203833,
			"y": 552.2618228382844,
			"strokeColor": "#495057",
			"backgroundColor": "#495057",
			"width": 16.11559478975416,
			"height": 12.96922317330706,
			"seed": 1408655022,
			"groupIds": [
				"kxxxXE8BFTrPq_MstJk5I",
				"Ktey-e37LHlg2O5kBTze-"
			],
			"boundElements": [],
			"updated": 1795233492478,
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
			"index": "b2g",
			"frameId": null,
			"roundness": null,
			"created": 1794943366211,
			"link": null,
			"hasTextLink": false,
			"locked": false,
			"polygon": false
		},
		{
			"id": "VQT2LXaX",
			"type": "arrow",
			"x": 1451.9401030786523,
			"y": 297.0789917118117,
			"width": 1.9333054157557399,
			"height": 227.53216707453134,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"Ktey-e37LHlg2O5kBTze-"
			],
			"frameId": null,
			"index": "b2h",
			"roundness": {
				"type": 2
			},
			"seed": 1493790702,
			"version": 44,
			"versionNonce": 1162460517,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "KBUZ2xDQ"
				}
			],
			"updated": 1795233492478,
			"created": 1794943372781,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					-1.9333054157557399,
					227.53216707453134
				]
			],
			"startBinding": {
				"elementId": "Ls8Jqt3FRJYSVauB2RLHX",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					1
				]
			},
			"endBinding": {
				"elementId": "PTbpyMiUEesMpWBRwZsAl",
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
			"id": "KBUZ2xDQ",
			"type": "text",
			"x": 1365.9335181197978,
			"y": 398.34507524907735,
			"width": 170.07986450195312,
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
				"Ktey-e37LHlg2O5kBTze-"
			],
			"frameId": null,
			"index": "b2i",
			"roundness": null,
			"seed": 735280686,
			"version": 6,
			"versionNonce": 1531377515,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795233492478,
			"created": 1794943502601,
			"locked": false,
			"text": "Cáp quang (Fiber)",
			"rawText": "Cáp quang (Fiber)",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "VQT2LXaX",
			"originalText": "Cáp quang (Fiber)",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": 0.5,
			"hasTextLink": false,
			"link": null
		},
		{
			"type": "rectangle",
			"version": 647,
			"versionNonce": 441895109,
			"isDeleted": false,
			"id": "PBq4YtFoljIk7tR_tfahn",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": 1941.3868839459433,
			"y": 963.786839407355,
			"strokeColor": "#343a40",
			"backgroundColor": "#ced4da",
			"width": 58.14103866046347,
			"height": 38.76069244030904,
			"seed": 765951602,
			"groupIds": [
				"UkUh36-K4JTqGY_48RseC",
				"Ktey-e37LHlg2O5kBTze-"
			],
			"boundElements": [
				{
					"id": "VU4O5hKg",
					"type": "arrow"
				}
			],
			"updated": 1795233492478,
			"index": "b2j",
			"frameId": null,
			"roundness": {
				"type": 1
			},
			"created": 1794943400598,
			"link": null,
			"hasTextLink": false,
			"locked": false
		},
		{
			"type": "rectangle",
			"version": 755,
			"versionNonce": 1911214603,
			"isDeleted": false,
			"id": "OLe59wEtsghk9K1d_m6l4",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": 1935.8415750915751,
			"y": 1006.8618047241791,
			"strokeColor": "#343a40",
			"backgroundColor": "#ced4da",
			"width": 68.31684981684984,
			"height": 9.351355868465966,
			"seed": 550690866,
			"groupIds": [
				"UkUh36-K4JTqGY_48RseC",
				"Ktey-e37LHlg2O5kBTze-"
			],
			"boundElements": [],
			"updated": 1795233492478,
			"index": "b2k",
			"frameId": null,
			"roundness": {
				"type": 1
			},
			"created": 1794943400598,
			"link": null,
			"hasTextLink": false,
			"locked": false
		},
		{
			"type": "rectangle",
			"version": 924,
			"versionNonce": 342583333,
			"isDeleted": false,
			"id": "0j9eQoAZ1eoQ4lYGtQz4p",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": 1986.209382697668,
			"y": 1010.2862449013642,
			"strokeColor": "#343a40",
			"backgroundColor": "#343a40",
			"width": 12.241641915449078,
			"height": 2.3597905067140177,
			"seed": 1672219122,
			"groupIds": [
				"UkUh36-K4JTqGY_48RseC",
				"Ktey-e37LHlg2O5kBTze-"
			],
			"boundElements": [],
			"updated": 1795233492478,
			"index": "b2l",
			"frameId": null,
			"roundness": {
				"type": 1
			},
			"created": 1794943400598,
			"link": null,
			"hasTextLink": false,
			"locked": false
		},
		{
			"type": "rectangle",
			"version": 1025,
			"versionNonce": 1215977643,
			"isDeleted": false,
			"id": "JMR8iq7XgdjcGFIcaFPIn",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": 1964.5212615754976,
			"y": 1003.1519945322285,
			"strokeColor": "#343a40",
			"backgroundColor": "#343a40",
			"width": 12.241641915449078,
			"height": 2.3597905067140177,
			"seed": 1295645618,
			"groupIds": [
				"UkUh36-K4JTqGY_48RseC",
				"Ktey-e37LHlg2O5kBTze-"
			],
			"boundElements": [],
			"updated": 1795233492478,
			"index": "b2m",
			"frameId": null,
			"roundness": {
				"type": 1
			},
			"created": 1794943400598,
			"link": null,
			"hasTextLink": false,
			"locked": false
		},
		{
			"type": "rectangle",
			"version": 1352,
			"versionNonce": 1433738117,
			"isDeleted": false,
			"id": "rL9JoeTmKo91owzGuKkxB",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": 1946.3800515946284,
			"y": 968.2710654778107,
			"strokeColor": "#343a40",
			"backgroundColor": "#343a40",
			"width": 48.22892577732466,
			"height": 30.250725686721108,
			"seed": 1000584562,
			"groupIds": [
				"UkUh36-K4JTqGY_48RseC",
				"Ktey-e37LHlg2O5kBTze-"
			],
			"boundElements": [],
			"updated": 1795233492478,
			"index": "b2n",
			"frameId": null,
			"roundness": {
				"type": 1
			},
			"created": 1794943400598,
			"link": null,
			"hasTextLink": false,
			"locked": false
		},
		{
			"id": "VU4O5hKg",
			"type": "arrow",
			"x": 1450.0067976628966,
			"y": 583.322138047322,
			"width": 520.4564197171444,
			"height": 372.464701360033,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"Ktey-e37LHlg2O5kBTze-"
			],
			"frameId": null,
			"index": "b2o",
			"roundness": {
				"type": 2
			},
			"seed": 843909170,
			"version": 328,
			"versionNonce": 1017121611,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "ht3xFJ7b"
				}
			],
			"updated": 1795233492478,
			"created": 1794943406445,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					520.4564197171444,
					372.464701360033
				]
			],
			"startBinding": {
				"elementId": "PTbpyMiUEesMpWBRwZsAl",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					1
				]
			},
			"endBinding": {
				"elementId": "PBq4YtFoljIk7tR_tfahn",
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
			"id": "ht3xFJ7b",
			"type": "text",
			"x": 1547.563590285141,
			"y": 757.0544887273385,
			"width": 325.34283447265625,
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
				"Ktey-e37LHlg2O5kBTze-"
			],
			"frameId": null,
			"index": "b2p",
			"roundness": null,
			"seed": 1466495602,
			"version": 7,
			"versionNonce": 60650734,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795233492478,
			"created": 1794943493398,
			"locked": false,
			"text": "Cáp đồng (Ethernet Cat5e/Cat6)",
			"rawText": "Cáp đồng (Ethernet Cat5e/Cat6)",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "VU4O5hKg",
			"originalText": "Cáp đồng (Ethernet Cat5e/Cat6)",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": 0.5,
			"hasTextLink": false,
			"link": null
		},
		{
			"type": "rectangle",
			"version": 1935,
			"versionNonce": 313944555,
			"isDeleted": false,
			"id": "wFo91X5gt0eztzHWlB3li",
			"fillStyle": "cross-hatch",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": 907.8745487535904,
			"y": 939.026696370757,
			"strokeColor": "#000000",
			"backgroundColor": "#868e96",
			"width": 44.89096291762419,
			"height": 68.65473186014601,
			"seed": 1709098290,
			"groupIds": [
				"UOnUBMvNR9KvPZ4nszxMb",
				"Z6aJ_Of-UpMNuysoNct9p",
				"Ktey-e37LHlg2O5kBTze-"
			],
			"boundElements": [
				{
					"id": "57eo5O4B",
					"type": "arrow"
				}
			],
			"updated": 1795233492478,
			"link": null,
			"locked": false,
			"index": "b2q",
			"frameId": null,
			"roundness": null,
			"created": 1794943464964,
			"hasTextLink": false
		},
		{
			"type": "rectangle",
			"version": 2096,
			"versionNonce": 1772994117,
			"isDeleted": false,
			"id": "FBssFbbapy5rSEl9l78wv",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": 913.0140705152252,
			"y": 944.2609726552105,
			"strokeColor": "#000000",
			"backgroundColor": "#fff",
			"width": 35.37268888043181,
			"height": 52.508196731676236,
			"seed": 1207127794,
			"groupIds": [
				"UOnUBMvNR9KvPZ4nszxMb",
				"Z6aJ_Of-UpMNuysoNct9p",
				"Ktey-e37LHlg2O5kBTze-"
			],
			"boundElements": [],
			"updated": 1795233492478,
			"link": null,
			"locked": false,
			"index": "b2r",
			"frameId": null,
			"roundness": null,
			"created": 1794943464964,
			"hasTextLink": false
		},
		{
			"type": "ellipse",
			"version": 2132,
			"versionNonce": 533197963,
			"isDeleted": false,
			"id": "ecImS-7Soti2aCG_j9s8v",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": 927.0783322106471,
			"y": 999.0162988480699,
			"strokeColor": "#000000",
			"backgroundColor": "#fff",
			"width": 7.24416548958712,
			"height": 7.24416548958712,
			"seed": 307273906,
			"groupIds": [
				"UOnUBMvNR9KvPZ4nszxMb",
				"Z6aJ_Of-UpMNuysoNct9p",
				"Ktey-e37LHlg2O5kBTze-"
			],
			"boundElements": [],
			"updated": 1795233492478,
			"link": null,
			"locked": false,
			"index": "b2s",
			"frameId": null,
			"roundness": null,
			"created": 1794943464964,
			"hasTextLink": false
		},
		{
			"type": "rectangle",
			"version": 1785,
			"versionNonce": 407350693,
			"isDeleted": false,
			"id": "VMEX8T81MRAh_JEIVGmIK",
			"fillStyle": "cross-hatch",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": 918.2626154198484,
			"y": 950.9449761774085,
			"strokeColor": "#000000",
			"backgroundColor": "#4c6ef588",
			"width": 24.875599071184233,
			"height": 12.608047084964703,
			"seed": 1352514162,
			"groupIds": [
				"UOnUBMvNR9KvPZ4nszxMb",
				"Z6aJ_Of-UpMNuysoNct9p",
				"Ktey-e37LHlg2O5kBTze-"
			],
			"boundElements": [],
			"updated": 1795233492478,
			"link": null,
			"locked": false,
			"index": "b2t",
			"frameId": null,
			"roundness": null,
			"created": 1794943464964,
			"hasTextLink": false
		},
		{
			"type": "rectangle",
			"version": 1829,
			"versionNonce": 865020715,
			"isDeleted": false,
			"id": "qYKJKBmR3_-kmeqHFfo9L",
			"fillStyle": "cross-hatch",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": 918.2626154198484,
			"y": 973.4852513916178,
			"strokeColor": "#000000",
			"backgroundColor": "#4c6ef588",
			"width": 24.875599071184233,
			"height": 12.608047084964703,
			"seed": 27368498,
			"groupIds": [
				"UOnUBMvNR9KvPZ4nszxMb",
				"Z6aJ_Of-UpMNuysoNct9p",
				"Ktey-e37LHlg2O5kBTze-"
			],
			"boundElements": [],
			"updated": 1795233492478,
			"link": null,
			"locked": false,
			"index": "b2u",
			"frameId": null,
			"roundness": null,
			"created": 1794943464964,
			"hasTextLink": false
		},
		{
			"type": "text",
			"version": 1301,
			"versionNonce": 1890365701,
			"isDeleted": false,
			"id": "wfFtv6eu",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 898.8200302124025,
			"y": 1015.973303629243,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 62.35993957519531,
			"height": 25,
			"seed": 860046834,
			"groupIds": [
				"Z6aJ_Of-UpMNuysoNct9p",
				"Ktey-e37LHlg2O5kBTze-"
			],
			"boundElements": [],
			"updated": 1795233492478,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 1,
			"text": "Device",
			"baseline": 18,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Device",
			"index": "b2v",
			"frameId": null,
			"roundness": null,
			"created": 1794943464964,
			"hasTextLink": false,
			"rawText": "Device",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "57eo5O4B",
			"type": "arrow",
			"x": 1408.0116855176716,
			"y": 553.9709195147586,
			"width": 477.6871662089774,
			"height": 377.0557768559984,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"Ktey-e37LHlg2O5kBTze-"
			],
			"frameId": null,
			"index": "b2w",
			"roundness": {
				"type": 2
			},
			"seed": 1447828786,
			"version": 111,
			"versionNonce": 1115065803,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "tmoxlXcX"
				}
			],
			"updated": 1795233492478,
			"created": 1794943469163,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					-477.6871662089774,
					377.0557768559984
				]
			],
			"startBinding": {
				"elementId": "PTbpyMiUEesMpWBRwZsAl",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "wFo91X5gt0eztzHWlB3li",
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
			"id": "tmoxlXcX",
			"type": "text",
			"x": 1151.458126216894,
			"y": 729.9988079427579,
			"width": 35.419952392578125,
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
				"Ktey-e37LHlg2O5kBTze-"
			],
			"frameId": null,
			"index": "b2x",
			"roundness": null,
			"seed": 2121037998,
			"version": 25,
			"versionNonce": 811223141,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795233492478,
			"created": 1794943472030,
			"locked": false,
			"text": "Wifi",
			"rawText": "Wifi",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "57eo5O4B",
			"originalText": "Wifi",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": 0.5,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "ErQHQwjy",
			"type": "rectangle",
			"x": 1780,
			"y": 297,
			"width": 846,
			"height": 96,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [
				"Ktey-e37LHlg2O5kBTze-"
			],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "moz6SD8C"
				},
				{
					"id": "HETCjhmP",
					"type": "arrow"
				}
			],
			"updated": 1795233492478,
			"created": 1795400000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"seed": 46645235,
			"versionNonce": 1335401579,
			"version": 3,
			"index": "b2y",
			"hasTextLink": false
		},
		{
			"id": "moz6SD8C",
			"type": "text",
			"x": 1785,
			"y": 310,
			"width": 727.9188232421875,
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
				"Ktey-e37LHlg2O5kBTze-"
			],
			"frameId": null,
			"index": "b2z",
			"roundness": null,
			"seed": 1457269742,
			"version": 333,
			"versionNonce": 561061861,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795274059540,
			"created": 1794943714989,
			"locked": false,
			"text": "Multi-mode (MMF): Ánh sáng đi nhiều đường trong sợi\n-> Khoảng cách ngắn, trong toà nhà",
			"rawText": "Multi-mode (MMF): Ánh sáng đi nhiều đường trong sợi\n-> Khoảng cách ngắn, trong toà nhà",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "ErQHQwjy",
			"originalText": "Multi-mode (MMF): Ánh sáng đi nhiều đường trong sợi\n-> Khoảng cách ngắn, trong toà nhà",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "ErPZDS3M",
			"type": "rectangle",
			"x": 1780,
			"y": 417,
			"width": 846,
			"height": 96,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [
				"Ktey-e37LHlg2O5kBTze-"
			],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "MEMUAlIM"
				},
				{
					"id": "lqNeuE7R",
					"type": "arrow"
				}
			],
			"updated": 1795233492478,
			"created": 1795400000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"seed": 977725105,
			"versionNonce": 708452616,
			"version": 4,
			"index": "b30",
			"hasTextLink": false
		},
		{
			"id": "MEMUAlIM",
			"type": "text",
			"x": 1785,
			"y": 430,
			"width": 713.7578735351562,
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
				"Ktey-e37LHlg2O5kBTze-"
			],
			"frameId": null,
			"index": "b31",
			"roundness": null,
			"seed": 741207986,
			"version": 235,
			"versionNonce": 1886247749,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795274059541,
			"created": 1794943752916,
			"locked": false,
			"text": "Single-mode (SMF): Ánh sáng chỉ đi 1 đường (1 mode)\n-> Đi xa km, ISP backbone",
			"rawText": "Single-mode (SMF): Ánh sáng chỉ đi 1 đường (1 mode)\n-> Đi xa km, ISP backbone",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "ErPZDS3M",
			"originalText": "Single-mode (SMF): Ánh sáng chỉ đi 1 đường (1 mode)\n-> Đi xa km, ISP backbone",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "QNjCxkv5",
			"type": "rectangle",
			"x": 1930,
			"y": 684.5,
			"width": 434,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [
				"Ktey-e37LHlg2O5kBTze-"
			],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "gqnFgWtb"
				},
				{
					"id": "BPz6mk92",
					"type": "arrow"
				}
			],
			"updated": 1795233492478,
			"created": 1795400000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"seed": 903023989,
			"versionNonce": 1795425523,
			"version": 4,
			"index": "b32",
			"hasTextLink": false
		},
		{
			"id": "gqnFgWtb",
			"type": "text",
			"x": 1967.4500427246094,
			"y": 697.5,
			"width": 359.09991455078125,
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
				"Ktey-e37LHlg2O5kBTze-"
			],
			"frameId": null,
			"index": "b33",
			"roundness": null,
			"seed": 1714047342,
			"version": 119,
			"versionNonce": 1207989655,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795233492478,
			"created": 1794943835604,
			"locked": false,
			"text": "Cat5e - max 1Gbps - 100m",
			"rawText": "Cat5e - max 1Gbps - 100m",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "QNjCxkv5",
			"originalText": "Cat5e - max 1Gbps - 100m",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "K0meGR0v",
			"type": "rectangle",
			"x": 1930,
			"y": 769.5,
			"width": 638,
			"height": 96,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [
				"Ktey-e37LHlg2O5kBTze-"
			],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "AmmcdWTt"
				},
				{
					"id": "fISkUuOL",
					"type": "arrow"
				}
			],
			"updated": 1795233492478,
			"created": 1795400000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"seed": 1737805103,
			"versionNonce": 2057720846,
			"version": 4,
			"index": "b34",
			"hasTextLink": false
		},
		{
			"id": "AmmcdWTt",
			"type": "text",
			"x": 1935,
			"y": 782.5,
			"width": 558.4859008789062,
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
				"Ktey-e37LHlg2O5kBTze-"
			],
			"frameId": null,
			"index": "b35",
			"roundness": null,
			"seed": 927602862,
			"version": 53,
			"versionNonce": 1943242085,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795274059541,
			"created": 1794943859832,
			"locked": false,
			"text": "Cat6 - 10Gbps tới ~55m, 100m chỉ 1Gbps\n-> 10Gbps đủ 100m: dùng Cat6a",
			"rawText": "Cat6 - 10Gbps tới ~55m, 100m chỉ 1Gbps\n-> 10Gbps đủ 100m: dùng Cat6a",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "K0meGR0v",
			"originalText": "Cat6 - 10Gbps tới ~55m, 100m chỉ 1Gbps\n-> 10Gbps đủ 100m: dùng Cat6a",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "b6d06QGo",
			"type": "rectangle",
			"x": 232,
			"y": 659.5,
			"width": 738,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [
				"Ktey-e37LHlg2O5kBTze-"
			],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "DyOEErJL"
				},
				{
					"id": "oEU2FV4i",
					"type": "arrow"
				}
			],
			"updated": 1795233492478,
			"created": 1795400000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"seed": 390747472,
			"versionNonce": 2038594427,
			"version": 4,
			"index": "b36",
			"hasTextLink": false
		},
		{
			"id": "DyOEErJL",
			"type": "text",
			"x": 289.6611328125,
			"y": 672.5,
			"width": 622.677734375,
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
				"Ktey-e37LHlg2O5kBTze-"
			],
			"frameId": null,
			"index": "b37",
			"roundness": null,
			"seed": 1950702062,
			"version": 130,
			"versionNonce": 788475667,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795233492478,
			"created": 1794943899064,
			"locked": false,
			"text": "Wifi băng tần 2.4GHz - 30m, xuyên tường tốt",
			"rawText": "Wifi băng tần 2.4GHz - 30m, xuyên tường tốt",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "b6d06QGo",
			"originalText": "Wifi băng tần 2.4GHz - 30m, xuyên tường tốt",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "8ChQBiIu",
			"type": "rectangle",
			"x": 264,
			"y": 744.5,
			"width": 706,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [
				"Ktey-e37LHlg2O5kBTze-"
			],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "VrTve7Zv"
				},
				{
					"id": "28DMSJJo",
					"type": "arrow"
				}
			],
			"updated": 1795233492478,
			"created": 1795400000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"seed": 702330781,
			"versionNonce": 1013854359,
			"version": 4,
			"index": "b38",
			"hasTextLink": false
		},
		{
			"id": "VrTve7Zv",
			"type": "text",
			"x": 320.82525634765625,
			"y": 757.5,
			"width": 592.3494873046875,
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
				"Ktey-e37LHlg2O5kBTze-"
			],
			"frameId": null,
			"index": "b39",
			"roundness": null,
			"seed": 541468722,
			"version": 142,
			"versionNonce": 13660718,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795233492478,
			"created": 1794943928158,
			"locked": false,
			"text": "Wifi băng tần 5GHz - 15m, xuyên tường kém",
			"rawText": "Wifi băng tần 5GHz - 15m, xuyên tường kém",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "8ChQBiIu",
			"originalText": "Wifi băng tần 5GHz - 15m, xuyên tường kém",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "JkG0fzMA",
			"type": "rectangle",
			"x": 536,
			"y": 829.5,
			"width": 434,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [
				"Ktey-e37LHlg2O5kBTze-"
			],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "hEN6wvTr"
				},
				{
					"id": "Y6j5rHJM",
					"type": "arrow"
				}
			],
			"updated": 1795233492478,
			"created": 1795400000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"seed": 2016874197,
			"versionNonce": 966856747,
			"version": 3,
			"index": "b3A",
			"hasTextLink": false
		},
		{
			"id": "hEN6wvTr",
			"type": "text",
			"x": 576.5440673828125,
			"y": 842.5,
			"width": 352.911865234375,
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
				"Ktey-e37LHlg2O5kBTze-"
			],
			"frameId": null,
			"index": "b3B",
			"roundness": null,
			"seed": 1321415534,
			"version": 47,
			"versionNonce": 2027396101,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795233492478,
			"created": 1794943952947,
			"locked": false,
			"text": "Bluetooth - 2.4GHz - 10m",
			"rawText": "Bluetooth - 2.4GHz - 10m",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "JkG0fzMA",
			"originalText": "Bluetooth - 2.4GHz - 10m",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "MyIbPUf9",
			"type": "rectangle",
			"x": 51,
			"y": 54.5,
			"width": 338,
			"height": 71,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [
				"Ktey-e37LHlg2O5kBTze-"
			],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "uBEEsr8L"
				}
			],
			"updated": 1795233492478,
			"created": 1795400000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#a5d8ff",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"roughness": 1,
			"seed": 824059933,
			"versionNonce": 1459868363,
			"version": 3,
			"index": "b3C",
			"hasTextLink": false
		},
		{
			"id": "uBEEsr8L",
			"type": "text",
			"x": 101.79405975341797,
			"y": 67.5,
			"width": 236.41188049316406,
			"height": 45,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"Ktey-e37LHlg2O5kBTze-"
			],
			"frameId": null,
			"index": "b3D",
			"roundness": null,
			"seed": 1379536306,
			"version": 30,
			"versionNonce": 1777324901,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795233492478,
			"created": 1794944226331,
			"locked": false,
			"text": "Physical layer",
			"rawText": "Physical layer",
			"fontSize": 36,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "MyIbPUf9",
			"originalText": "Physical layer",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "w8x3SyRt",
			"type": "rectangle",
			"x": 1535,
			"y": 529.5,
			"width": 150,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [
				"Ktey-e37LHlg2O5kBTze-"
			],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "4xjV4xjp"
				}
			],
			"updated": 1795233492478,
			"created": 1795400000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffc9c9",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"seed": 488906455,
			"versionNonce": 1278558571,
			"version": 3,
			"index": "b3E",
			"hasTextLink": false
		},
		{
			"id": "4xjV4xjp",
			"type": "text",
			"x": 1562.5960235595703,
			"y": 542.5,
			"width": 94.80795288085938,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"Ktey-e37LHlg2O5kBTze-"
			],
			"frameId": null,
			"index": "b3F",
			"roundness": null,
			"seed": 189953518,
			"version": 21,
			"versionNonce": 768220869,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795233492478,
			"created": 1794944286048,
			"locked": false,
			"text": "Router",
			"rawText": "Router",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "w8x3SyRt",
			"originalText": "Router",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "HETCjhmP",
			"type": "arrow",
			"x": 1549.0399322509766,
			"y": 405,
			"width": 225.46006774902344,
			"height": 58.56181018698288,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"Ktey-e37LHlg2O5kBTze-"
			],
			"frameId": null,
			"index": "b3G",
			"roundness": {
				"type": 2
			},
			"seed": 1766630809,
			"version": 4,
			"versionNonce": 41933835,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795233492478,
			"created": 1795036621994,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					225.46006774902344,
					-58.56181018698288
				]
			],
			"startBinding": null,
			"endBinding": {
				"elementId": "ErQHQwjy",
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
			"id": "lqNeuE7R",
			"type": "arrow",
			"x": 1549.0399322509766,
			"y": 405,
			"width": 225.46006774902344,
			"height": 58.58055296508718,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"Ktey-e37LHlg2O5kBTze-"
			],
			"frameId": null,
			"index": "b3H",
			"roundness": {
				"type": 2
			},
			"seed": 1935859107,
			"version": 6,
			"versionNonce": 1794910885,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795274059541,
			"created": 1795036621994,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					225.46006774902344,
					58.58055296508718
				]
			],
			"startBinding": null,
			"endBinding": {
				"elementId": "ErPZDS3M",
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
			"id": "BPz6mk92",
			"type": "arrow",
			"x": 1818.5214614868164,
			"y": 775,
			"width": 105.9785385131836,
			"height": 57.03398991864424,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"Ktey-e37LHlg2O5kBTze-"
			],
			"frameId": null,
			"index": "b3I",
			"roundness": {
				"type": 2
			},
			"seed": 769419670,
			"version": 6,
			"versionNonce": 1372163589,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795274059541,
			"created": 1795036621994,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					105.9785385131836,
					-57.03398991864424
				]
			],
			"startBinding": null,
			"endBinding": {
				"elementId": "QNjCxkv5",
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
			"id": "fISkUuOL",
			"type": "arrow",
			"x": 1818.5214614868164,
			"y": 775,
			"width": 105.9785385131836,
			"height": 40.41231021563169,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"Ktey-e37LHlg2O5kBTze-"
			],
			"frameId": null,
			"index": "b3J",
			"roundness": {
				"type": 2
			},
			"seed": 730966804,
			"version": 6,
			"versionNonce": 1684508869,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795274059541,
			"created": 1795036621994,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					105.9785385131836,
					40.41231021563169
				]
			],
			"startBinding": null,
			"endBinding": {
				"elementId": "K0meGR0v",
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
			"id": "oEU2FV4i",
			"type": "arrow",
			"x": 1158.290023803711,
			"y": 775,
			"width": 182.79002380371094,
			"height": 82.51120633117705,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"Ktey-e37LHlg2O5kBTze-"
			],
			"frameId": null,
			"index": "b3K",
			"roundness": {
				"type": 2
			},
			"seed": 683845524,
			"version": 6,
			"versionNonce": 1898131493,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795274059541,
			"created": 1795036621994,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					-182.79002380371094,
					-82.51120633117705
				]
			],
			"startBinding": null,
			"endBinding": {
				"elementId": "b6d06QGo",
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
			"id": "28DMSJJo",
			"type": "arrow",
			"x": 1158.290023803711,
			"y": 775,
			"width": 182.79002380371094,
			"height": 0.005921817431840282,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"Ktey-e37LHlg2O5kBTze-"
			],
			"frameId": null,
			"index": "b3L",
			"roundness": {
				"type": 2
			},
			"seed": 638333389,
			"version": 6,
			"versionNonce": 1475601285,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795274059541,
			"created": 1795036621994,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					-182.79002380371094,
					0.005921817431840282
				]
			],
			"startBinding": null,
			"endBinding": {
				"elementId": "8ChQBiIu",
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
			"id": "Y6j5rHJM",
			"type": "arrow",
			"x": 1158.290023803711,
			"y": 775,
			"width": 182.79002380371094,
			"height": 82.52304996604062,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"Ktey-e37LHlg2O5kBTze-"
			],
			"frameId": null,
			"index": "b3M",
			"roundness": {
				"type": 2
			},
			"seed": 1063334982,
			"version": 6,
			"versionNonce": 1024928485,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795274059542,
			"created": 1795036621994,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					-182.79002380371094,
					82.52304996604062
				]
			],
			"startBinding": null,
			"endBinding": {
				"elementId": "JkG0fzMA",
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
			"id": "VX4ANCc9",
			"type": "rectangle",
			"x": 2979.385035956268,
			"y": 3867.9733036292428,
			"width": 1102,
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
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "vIFShP88"
				},
				{
					"id": "DkJUvzFj",
					"type": "arrow"
				}
			],
			"updated": 1795400000000,
			"created": 1795400000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"seed": 1582466277,
			"versionNonce": 536343059,
			"version": 2,
			"index": "b3MV",
			"hasTextLink": false
		},
		{
			"id": "vIFShP88",
			"type": "text",
			"x": 2984.385035956268,
			"y": 3880.9733036292428,
			"width": 960.1728515625,
			"height": 70,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b3MW",
			"roundness": null,
			"seed": 664916995,
			"version": 3,
			"versionNonce": 1629128261,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795274059542,
			"created": 1795037945178,
			"locked": false,
			"text": "Switch tự học: frame vào cổng X → ghi (Src MAC ↔ cổng X) vào table.\nĐây là cách MAC table được xây dựng.",
			"rawText": "Switch tự học: frame vào cổng X → ghi (Src MAC ↔ cổng X) vào table.\nĐây là cách MAC table được xây dựng.",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "VX4ANCc9",
			"originalText": "Switch tự học: frame vào cổng X → ghi (Src MAC ↔ cổng X) vào table.\nĐây là cách MAC table được xây dựng.",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "DkJUvzFj",
			"type": "arrow",
			"x": 2855.385035956268,
			"y": 3955.5651343984737,
			"width": 118.50000000000045,
			"height": 37.82656730769304,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b3MX",
			"roundness": {
				"type": 2
			},
			"seed": 802767036,
			"version": 3,
			"versionNonce": 1816364357,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795274059535,
			"created": 1795036621994,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					118.50000000000045,
					-37.82656730769304
				]
			],
			"startBinding": {
				"elementId": "wufRvjRf",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "VX4ANCc9",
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
			"id": "E30peXmn",
			"type": "rectangle",
			"x": 1840.813607384839,
			"y": 3437.4733036292428,
			"width": 558,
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
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "RZ5QW8W5"
				},
				{
					"id": "7j4IAsx9",
					"type": "arrow"
				}
			],
			"updated": 1795400000000,
			"created": 1795400000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"seed": 304628405,
			"versionNonce": 863629551,
			"version": 2,
			"index": "b3MY",
			"hasTextLink": false
		},
		{
			"id": "RZ5QW8W5",
			"type": "text",
			"x": 1845.813607384839,
			"y": 3450.4733036292428,
			"width": 476.00408935546875,
			"height": 140,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b3MZ",
			"roundness": null,
			"seed": 2045801959,
			"version": 3,
			"versionNonce": 383481253,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795274059542,
			"created": 1795037945178,
			"locked": false,
			"text": "ARP chỉ dùng trong cùng subnet.\nMáy đích ở mạng khác → ARP hỏi\nMAC của default gateway (router),\nrồi gửi frame tới router.",
			"rawText": "ARP chỉ dùng trong cùng subnet.\nMáy đích ở mạng khác → ARP hỏi\nMAC của default gateway (router),\nrồi gửi frame tới router.",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "E30peXmn",
			"originalText": "ARP chỉ dùng trong cùng subnet.\nMáy đích ở mạng khác → ARP hỏi\nMAC của default gateway (router),\nrồi gửi frame tới router.",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "7j4IAsx9",
			"type": "arrow",
			"x": 2119.8853540515056,
			"y": 3353.4733036292428,
			"width": 0.014902539682680072,
			"height": 78.5,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b3Ma",
			"roundness": {
				"type": 2
			},
			"seed": 1938411634,
			"version": 3,
			"versionNonce": 1341933989,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795274059530,
			"created": 1795036621994,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					-0.014902539682680072,
					78.5
				]
			],
			"startBinding": {
				"elementId": "xnvsDES9",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					1
				]
			},
			"endBinding": {
				"elementId": "E30peXmn",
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
			"id": "Fyrb1fkT",
			"type": "text",
			"x": 2654.2421788134106,
			"y": 3405,
			"width": 697.9149169921875,
			"height": 25,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "hachure",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b3Mb",
			"roundness": null,
			"seed": 2130350035,
			"version": 6,
			"versionNonce": 1392397880,
			"isDeleted": true,
			"boundElements": [],
			"updated": 1796400000000,
			"created": 1795037504669,
			"locked": false,
			"text": "* MAC viết tắt cho gọn — MAC thật có 6 cặp hex, vd aa:aa:aa:aa:aa:aa",
			"rawText": "* MAC viết tắt cho gọn — MAC thật có 6 cặp hex, vd aa:aa:aa:aa:aa:aa",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "* MAC viết tắt cho gọn — MAC thật có 6 cặp hex, vd aa:aa:aa:aa:aa:aa",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "lqhmPgPo",
			"type": "line",
			"x": 2854.2421788134106,
			"y": 2599.9733036292428,
			"width": 0.0,
			"height": 773.0,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b3N",
			"roundness": {
				"type": 2
			},
			"seed": 129895741,
			"version": 6,
			"versionNonce": 997182500,
			"isDeleted": true,
			"boundElements": [],
			"updated": 1796500000000,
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
					773.0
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
			"id": "B9xKWwY4",
			"type": "line",
			"x": 4354.242178813411,
			"y": 2599.9733036292428,
			"width": 0.0,
			"height": 773.0,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b3O",
			"roundness": {
				"type": 2
			},
			"seed": 1984594337,
			"version": 6,
			"versionNonce": 888244793,
			"isDeleted": true,
			"boundElements": [],
			"updated": 1796500000000,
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
					773.0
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
			"id": "rr7pPu4G",
			"type": "line",
			"x": 3604.2421788134106,
			"y": 2599.9733036292428,
			"width": 0.0,
			"height": 52.0,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b3P",
			"roundness": {
				"type": 2
			},
			"seed": 1562760170,
			"version": 6,
			"versionNonce": 922578365,
			"isDeleted": true,
			"boundElements": [],
			"updated": 1796500000000,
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
					52.0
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
			"id": "SDywiHeb",
			"type": "line",
			"x": 3604.2421788134106,
			"y": 2743.9733036292428,
			"width": 0.0,
			"height": 180.0,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b3Q",
			"roundness": {
				"type": 2
			},
			"seed": 950548958,
			"version": 6,
			"versionNonce": 1294192802,
			"isDeleted": true,
			"boundElements": [],
			"updated": 1796500000000,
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
					180.0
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
			"id": "npvWtmdK",
			"type": "line",
			"x": 3604.2421788134106,
			"y": 3015.9733036292428,
			"width": 0.0,
			"height": 250.0,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b3R",
			"roundness": {
				"type": 2
			},
			"seed": 22562861,
			"version": 6,
			"versionNonce": 188820531,
			"isDeleted": true,
			"boundElements": [],
			"updated": 1796500000000,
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
					250.0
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
			"id": "twhVr3XQ",
			"type": "line",
			"x": 3604.2421788134106,
			"y": 3322.9733036292428,
			"width": 0.0,
			"height": 50.0,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b3S",
			"roundness": {
				"type": 2
			},
			"seed": 238040992,
			"version": 6,
			"versionNonce": 1068368438,
			"isDeleted": true,
			"boundElements": [],
			"updated": 1796500000000,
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
					50.0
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
			"id": "Tj07ePdg",
			"type": "rectangle",
			"x": 2654.2421788134106,
			"y": 2466.9733036292428,
			"width": 400,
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
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b3T",
			"roundness": {
				"type": 3
			},
			"seed": 1738167173,
			"version": 6,
			"versionNonce": 1492717875,
			"isDeleted": true,
			"boundElements": [
				{
					"type": "text",
					"id": "YXYiTcCU"
				}
			],
			"updated": 1796500000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "YXYiTcCU",
			"type": "text",
			"x": 2762.6821788134107,
			"y": 2480.9733036292428,
			"width": 183.12,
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
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b3U",
			"roundness": null,
			"seed": 724371037,
			"version": 6,
			"versionNonce": 2052585682,
			"isDeleted": true,
			"boundElements": [],
			"updated": 1796500000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Máy bạn\n192.168.1.10\nMAC aa:aa:aa",
			"rawText": "Máy bạn\n192.168.1.10\nMAC aa:aa:aa",
			"originalText": "Máy bạn\n192.168.1.10\nMAC aa:aa:aa",
			"fontSize": 28,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "Tj07ePdg",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "6F2xrSO8",
			"type": "rectangle",
			"x": 3404.2421788134106,
			"y": 2466.9733036292428,
			"width": 400,
			"height": 133,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#e9ecef",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b3V",
			"roundness": {
				"type": 3
			},
			"seed": 122293843,
			"version": 6,
			"versionNonce": 11616187,
			"isDeleted": true,
			"boundElements": [
				{
					"type": "text",
					"id": "RLpXmOHG"
				}
			],
			"updated": 1796500000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "RLpXmOHG",
			"type": "text",
			"x": 3513.2421788134106,
			"y": 2498.4733036292428,
			"width": 182.0,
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
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b3W",
			"roundness": null,
			"seed": 1935899956,
			"version": 6,
			"versionNonce": 1709834782,
			"isDeleted": true,
			"boundElements": [],
			"updated": 1796500000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Các máy khác\ntrong LAN",
			"rawText": "Các máy khác\ntrong LAN",
			"originalText": "Các máy khác\ntrong LAN",
			"fontSize": 28,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "6F2xrSO8",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "Tzwq1kp2",
			"type": "rectangle",
			"x": 4154.242178813411,
			"y": 2466.9733036292428,
			"width": 400,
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
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b3X",
			"roundness": {
				"type": 3
			},
			"seed": 1479719651,
			"version": 6,
			"versionNonce": 1657824598,
			"isDeleted": true,
			"boundElements": [
				{
					"type": "text",
					"id": "FJ2J4n4Q"
				}
			],
			"updated": 1796500000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "FJ2J4n4Q",
			"type": "text",
			"x": 4265.622178813411,
			"y": 2480.9733036292428,
			"width": 177.24,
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
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b3Y",
			"roundness": null,
			"seed": 409942234,
			"version": 6,
			"versionNonce": 724941193,
			"isDeleted": true,
			"boundElements": [],
			"updated": 1796500000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Máy bố\n192.168.1.5\nMAC bb:bb:bb",
			"rawText": "Máy bố\n192.168.1.5\nMAC bb:bb:bb",
			"originalText": "Máy bố\n192.168.1.5\nMAC bb:bb:bb",
			"fontSize": 28,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "Tzwq1kp2",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "ohNaqdrV",
			"type": "text",
			"x": 3063.9821788134104,
			"y": 2659.9733036292428,
			"width": 1080.52,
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
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b3Z",
			"roundness": null,
			"seed": 720270766,
			"version": 6,
			"versionNonce": 2058438780,
			"isDeleted": true,
			"boundElements": [],
			"updated": 1796500000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "① ARP Request — broadcast (Dst MAC = FF:FF:FF:FF:FF:FF) → cả LAN đều nhận\npayload: \"Ai có IP 192.168.1.5? Trả MAC về cho aa:aa:aa\"",
			"rawText": "① ARP Request — broadcast (Dst MAC = FF:FF:FF:FF:FF:FF) → cả LAN đều nhận\npayload: \"Ai có IP 192.168.1.5? Trả MAC về cho aa:aa:aa\"",
			"originalText": "① ARP Request — broadcast (Dst MAC = FF:FF:FF:FF:FF:FF) → cả LAN đều nhận\npayload: \"Ai có IP 192.168.1.5? Trả MAC về cho aa:aa:aa\"",
			"fontSize": 28,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "FOR56GUq",
			"type": "arrow",
			"x": 2854.2421788134106,
			"y": 2743.9733036292428,
			"width": 750.0,
			"height": 0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b3a",
			"roundness": null,
			"seed": 575080031,
			"version": 6,
			"versionNonce": 1395743997,
			"isDeleted": true,
			"boundElements": [],
			"updated": 1796500000000,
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
					750.0,
					0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": "triangle",
			"elbowed": false
		},
		{
			"id": "f2CkfAXM",
			"type": "arrow",
			"x": 3604.2421788134106,
			"y": 2743.9733036292428,
			"width": 750.0,
			"height": 0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b3b",
			"roundness": null,
			"seed": 2567393,
			"version": 6,
			"versionNonce": 608068116,
			"isDeleted": true,
			"boundElements": [],
			"updated": 1796500000000,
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
					750.0,
					0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": "triangle",
			"elbowed": false
		},
		{
			"id": "jHG2SSzi",
			"type": "rectangle",
			"x": 3404.9421788134105,
			"y": 2783.9733036292428,
			"width": 398.6,
			"height": 98,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffec99",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b3c",
			"roundness": {
				"type": 3
			},
			"seed": 967546197,
			"version": 6,
			"versionNonce": 391036996,
			"isDeleted": true,
			"boundElements": [
				{
					"type": "text",
					"id": "QZVVO5y1"
				}
			],
			"updated": 1796500000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "QZVVO5y1",
			"type": "text",
			"x": 3422.9421788134105,
			"y": 2797.9733036292428,
			"width": 362.6,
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
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b3d",
			"roundness": null,
			"seed": 1414892591,
			"version": 6,
			"versionNonce": 1401893723,
			"isDeleted": true,
			"boundElements": [],
			"updated": 1796500000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "② Không phải IP của mình\n→ bỏ qua",
			"rawText": "② Không phải IP của mình\n→ bỏ qua",
			"originalText": "② Không phải IP của mình\n→ bỏ qua",
			"fontSize": 28,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "jHG2SSzi",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "UzwNltQX",
			"type": "rectangle",
			"x": 4174.262178813411,
			"y": 2783.9733036292428,
			"width": 359.96,
			"height": 98,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffec99",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b3e",
			"roundness": {
				"type": 3
			},
			"seed": 636896541,
			"version": 6,
			"versionNonce": 848958421,
			"isDeleted": true,
			"boundElements": [
				{
					"type": "text",
					"id": "PVPnP8U7"
				}
			],
			"updated": 1796500000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "PVPnP8U7",
			"type": "text",
			"x": 4192.262178813411,
			"y": 2797.9733036292428,
			"width": 323.96,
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
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b3f",
			"roundness": null,
			"seed": 1944876141,
			"version": 6,
			"versionNonce": 1342593712,
			"isDeleted": true,
			"boundElements": [],
			"updated": 1796500000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "② Đúng IP 192.168.1.5\n→ trả lời",
			"rawText": "② Đúng IP 192.168.1.5\n→ trả lời",
			"originalText": "② Đúng IP 192.168.1.5\n→ trả lời",
			"fontSize": 28,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "UzwNltQX",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "O6gIuWvG",
			"type": "text",
			"x": 3296.9421788134105,
			"y": 2931.9733036292428,
			"width": 614.6,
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
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b3g",
			"roundness": null,
			"seed": 696150852,
			"version": 6,
			"versionNonce": 1263312597,
			"isDeleted": true,
			"boundElements": [],
			"updated": 1796500000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "③ ARP Reply — unicast, gửi thẳng về máy bạn\n\"Tao là 192.168.1.5, MAC = bb:bb:bb\"",
			"rawText": "③ ARP Reply — unicast, gửi thẳng về máy bạn\n\"Tao là 192.168.1.5, MAC = bb:bb:bb\"",
			"originalText": "③ ARP Reply — unicast, gửi thẳng về máy bạn\n\"Tao là 192.168.1.5, MAC = bb:bb:bb\"",
			"fontSize": 28,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "ywaHhJ4M",
			"type": "arrow",
			"x": 4354.242178813411,
			"y": 3015.9733036292428,
			"width": 1500.0,
			"height": 0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b3h",
			"roundness": null,
			"seed": 375157770,
			"version": 6,
			"versionNonce": 404986918,
			"isDeleted": true,
			"boundElements": [],
			"updated": 1796500000000,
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
					-1500.0,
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
			"id": "kfHLguCG",
			"type": "rectangle",
			"x": 2654.2421788134106,
			"y": 3055.9733036292428,
			"width": 717.8000000000001,
			"height": 168,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffec99",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b3i",
			"roundness": {
				"type": 3
			},
			"seed": 738879459,
			"version": 6,
			"versionNonce": 73602087,
			"isDeleted": true,
			"boundElements": [
				{
					"type": "text",
					"id": "YV7DTieN"
				}
			],
			"updated": 1796500000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "YV7DTieN",
			"type": "text",
			"x": 2672.2421788134106,
			"y": 3069.9733036292428,
			"width": 681.8000000000001,
			"height": 140.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b3j",
			"roundness": null,
			"seed": 1315630151,
			"version": 6,
			"versionNonce": 1490029194,
			"isDeleted": true,
			"boundElements": [],
			"updated": 1796500000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "④ Lưu vào ARP cache (ARP table):\n192.168.1.5 → bb:bb:bb, lần sau không cần hỏi lại\nThời gian lưu tùy OS: Windows ~15–45 giây,\nLinux vài chục giây → vài phút, router Cisco 4 giờ",
			"rawText": "④ Lưu vào ARP cache (ARP table):\n192.168.1.5 → bb:bb:bb, lần sau không cần hỏi lại\nThời gian lưu tùy OS: Windows ~15–45 giây,\nLinux vài chục giây → vài phút, router Cisco 4 giờ",
			"originalText": "④ Lưu vào ARP cache (ARP table):\n192.168.1.5 → bb:bb:bb, lần sau không cần hỏi lại\nThời gian lưu tùy OS: Windows ~15–45 giây,\nLinux vài chục giây → vài phút, router Cisco 4 giờ",
			"fontSize": 28,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "kfHLguCG",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "s3B7g2bR",
			"type": "text",
			"x": 3155.8221788134106,
			"y": 3273.9733036292428,
			"width": 896.84,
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
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b3k",
			"roundness": null,
			"seed": 272205463,
			"version": 6,
			"versionNonce": 529333465,
			"isDeleted": true,
			"boundElements": [],
			"updated": 1796500000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "⑤ Gói IP packet vào Ethernet frame (Dst MAC = bb:bb:bb) rồi gửi",
			"rawText": "⑤ Gói IP packet vào Ethernet frame (Dst MAC = bb:bb:bb) rồi gửi",
			"originalText": "⑤ Gói IP packet vào Ethernet frame (Dst MAC = bb:bb:bb) rồi gửi",
			"fontSize": 28,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "c7noC5QA",
			"type": "arrow",
			"x": 2854.2421788134106,
			"y": 3322.9733036292428,
			"width": 1500.0,
			"height": 0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b3l",
			"roundness": null,
			"seed": 1893142263,
			"version": 6,
			"versionNonce": 304630695,
			"isDeleted": true,
			"boundElements": [],
			"updated": 1796500000000,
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
					1500.0,
					0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": "triangle",
			"elbowed": false
		},
		{
			"id": "WzxUOkh6",
			"type": "text",
			"x": 2654.2421788134106,
			"y": 3396.9733036292428,
			"width": 673.0,
			"height": 25.0,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b3m",
			"roundness": null,
			"seed": 1056711983,
			"version": 6,
			"versionNonce": 154794598,
			"isDeleted": true,
			"boundElements": [],
			"updated": 1796500000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "* MAC viết tắt cho gọn — MAC thật có 6 cặp hex, vd aa:aa:aa:aa:aa:aa",
			"rawText": "* MAC viết tắt cho gọn — MAC thật có 6 cặp hex, vd aa:aa:aa:aa:aa:aa",
			"originalText": "* MAC viết tắt cho gọn — MAC thật có 6 cặp hex, vd aa:aa:aa:aa:aa:aa",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "WFV9Exoi",
			"type": "line",
			"x": 2804.2421788134106,
			"y": 2661.9733036292428,
			"width": 0,
			"height": 392.0,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b3n",
			"roundness": {
				"type": 2
			},
			"seed": 778561133,
			"version": 1,
			"versionNonce": 1373159990,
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
					0,
					392.0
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
			"id": "krUOlXSM",
			"type": "line",
			"x": 2804.2421788134106,
			"y": 3147.9733036292428,
			"width": 0,
			"height": 144.0,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b3o",
			"roundness": {
				"type": 2
			},
			"seed": 971045543,
			"version": 1,
			"versionNonce": 1189288823,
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
					0,
					144.0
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
			"id": "A6yg5Mlf",
			"type": "line",
			"x": 3454.2421788134106,
			"y": 2661.9733036292428,
			"width": 0,
			"height": 149.0,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b3p",
			"roundness": {
				"type": 2
			},
			"seed": 1230812369,
			"version": 1,
			"versionNonce": 1532128181,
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
					0,
					149.0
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
			"id": "xAWPDg1a",
			"type": "line",
			"x": 3454.2421788134106,
			"y": 2904.9733036292428,
			"width": 0,
			"height": 387.0,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b3q",
			"roundness": {
				"type": 2
			},
			"seed": 288082536,
			"version": 1,
			"versionNonce": 803164488,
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
					0,
					387.0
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
			"id": "aZi0Azov",
			"type": "line",
			"x": 4104.242178813411,
			"y": 2661.9733036292428,
			"width": 0,
			"height": 149.0,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b3r",
			"roundness": {
				"type": 2
			},
			"seed": 1477657960,
			"version": 1,
			"versionNonce": 145799084,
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
					0,
					149.0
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
			"id": "OjTb5M50",
			"type": "line",
			"x": 4104.242178813411,
			"y": 2904.9733036292428,
			"width": 0,
			"height": 387.0,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b3s",
			"roundness": {
				"type": 2
			},
			"seed": 1231416888,
			"version": 1,
			"versionNonce": 2025172766,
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
					0,
					387.0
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
			"id": "EQ5Kven3",
			"type": "rectangle",
			"x": 2654.2421788134106,
			"y": 2528.9733036292428,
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
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b3t",
			"roundness": {
				"type": 3
			},
			"seed": 512516871,
			"version": 1,
			"versionNonce": 373018421,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "Z1OLzCt5"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "Z1OLzCt5",
			"type": "text",
			"x": 2712.6821788134107,
			"y": 2542.9733036292428,
			"width": 183.12,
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
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b3u",
			"roundness": null,
			"seed": 1149844881,
			"version": 1,
			"versionNonce": 265979944,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Máy bạn\n192.168.1.10\nMAC aa:aa:aa",
			"rawText": "Máy bạn\n192.168.1.10\nMAC aa:aa:aa",
			"originalText": "Máy bạn\n192.168.1.10\nMAC aa:aa:aa",
			"fontSize": 28,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "EQ5Kven3",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "kxAp7DzR",
			"type": "rectangle",
			"x": 3304.2421788134106,
			"y": 2528.9733036292428,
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
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b3v",
			"roundness": {
				"type": 3
			},
			"seed": 1159773873,
			"version": 1,
			"versionNonce": 176899434,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "vlFhn6cL"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "vlFhn6cL",
			"type": "text",
			"x": 3365.6221788134108,
			"y": 2542.9733036292428,
			"width": 177.24,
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
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b3w",
			"roundness": null,
			"seed": 1387740216,
			"version": 1,
			"versionNonce": 835727911,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Máy bố\n192.168.1.5\nMAC bb:bb:bb",
			"rawText": "Máy bố\n192.168.1.5\nMAC bb:bb:bb",
			"originalText": "Máy bố\n192.168.1.5\nMAC bb:bb:bb",
			"fontSize": 28,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "kxAp7DzR",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "usCACbjZ",
			"type": "rectangle",
			"x": 3954.2421788134106,
			"y": 2528.9733036292428,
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
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b3x",
			"roundness": {
				"type": 3
			},
			"seed": 1548503120,
			"version": 1,
			"versionNonce": 1961312202,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "hakVNWtE"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "hakVNWtE",
			"type": "text",
			"x": 4013.2421788134106,
			"y": 2560.4733036292428,
			"width": 182.0,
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
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b3y",
			"roundness": null,
			"seed": 164929185,
			"version": 1,
			"versionNonce": 1795209130,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Các máy khác\ntrong LAN",
			"rawText": "Các máy khác\ntrong LAN",
			"originalText": "Các máy khác\ntrong LAN",
			"fontSize": 28,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "usCACbjZ",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "I9MDswL0",
			"type": "text",
			"x": 2943.042178813411,
			"y": 2701.9733036292428,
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
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b3z",
			"roundness": null,
			"seed": 1462149779,
			"version": 1,
			"versionNonce": 42702318,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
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
			"id": "aFBBybjG",
			"type": "arrow",
			"x": 2804.2421788134106,
			"y": 2746.9733036292428,
			"width": 650.0,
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
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b40",
			"roundness": null,
			"seed": 1591855610,
			"version": 1,
			"versionNonce": 823811155,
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
					650.0,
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
			"id": "MzKSl4oR",
			"type": "arrow",
			"x": 3454.2421788134106,
			"y": 2746.9733036292428,
			"width": 650.0,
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
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b41",
			"roundness": null,
			"seed": 790822420,
			"version": 1,
			"versionNonce": 654458907,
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
					650.0,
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
			"id": "GnZV2Jc8",
			"type": "rectangle",
			"x": 4334.242178813411,
			"y": 2701.9733036292428,
			"width": 594.0,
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
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b42",
			"roundness": {
				"type": 3
			},
			"seed": 691388531,
			"version": 1,
			"versionNonce": 2065571866,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "HXmv0xh9"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "HXmv0xh9",
			"type": "text",
			"x": 4348.242178813411,
			"y": 2713.9733036292428,
			"width": 566.0,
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
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b43",
			"roundness": null,
			"seed": 802173242,
			"version": 1,
			"versionNonce": 1761740751,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Dst MAC = FF:FF:FF:FF:FF:FF → cả LAN đều nhận\nPayload: \"Ai có IP 192.168.1.5? Trả MAC về cho aa:aa:aa\"",
			"rawText": "Dst MAC = FF:FF:FF:FF:FF:FF → cả LAN đều nhận\nPayload: \"Ai có IP 192.168.1.5? Trả MAC về cho aa:aa:aa\"",
			"originalText": "Dst MAC = FF:FF:FF:FF:FF:FF → cả LAN đều nhận\nPayload: \"Ai có IP 192.168.1.5? Trả MAC về cho aa:aa:aa\"",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "GnZV2Jc8",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "1le2yTcb",
			"type": "rectangle",
			"x": 3297.9621788134104,
			"y": 2810.9733036292428,
			"width": 312.56,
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
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b44",
			"roundness": {
				"type": 3
			},
			"seed": 999478716,
			"version": 1,
			"versionNonce": 13475164,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "FeJXN969"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "FeJXN969",
			"type": "text",
			"x": 3313.9621788134104,
			"y": 2822.9733036292428,
			"width": 280.56,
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
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b45",
			"roundness": null,
			"seed": 1284190579,
			"version": 1,
			"versionNonce": 922357951,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "đúng IP 192.168.1.5\n→ trả lời",
			"rawText": "đúng IP 192.168.1.5\n→ trả lời",
			"originalText": "đúng IP 192.168.1.5\n→ trả lời",
			"fontSize": 28,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "1le2yTcb",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "S7L8mvWI",
			"type": "rectangle",
			"x": 3928.6421788134107,
			"y": 2810.9733036292428,
			"width": 351.20000000000005,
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
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b46",
			"roundness": {
				"type": 3
			},
			"seed": 323498274,
			"version": 1,
			"versionNonce": 677793159,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "Bg32rum9"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "Bg32rum9",
			"type": "text",
			"x": 3944.6421788134107,
			"y": 2822.9733036292428,
			"width": 319.20000000000005,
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
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b47",
			"roundness": null,
			"seed": 1208742372,
			"version": 1,
			"versionNonce": 403813790,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "không phải IP của mình\n→ bỏ qua",
			"rawText": "không phải IP của mình\n→ bỏ qua",
			"originalText": "không phải IP của mình\n→ bỏ qua",
			"fontSize": 28,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "S7L8mvWI",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "7Oow3ulH",
			"type": "text",
			"x": 2980.2821788134106,
			"y": 2944.9733036292428,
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
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b48",
			"roundness": null,
			"seed": 2693163,
			"version": 1,
			"versionNonce": 418207031,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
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
			"id": "0HUM2Qbq",
			"type": "arrow",
			"x": 3454.2421788134106,
			"y": 2989.9733036292428,
			"width": 650.0,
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
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b49",
			"roundness": null,
			"seed": 1789940480,
			"version": 1,
			"versionNonce": 1003066706,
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
					-650.0,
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
			"id": "sjhSR2mJ",
			"type": "rectangle",
			"x": 4334.242178813411,
			"y": 2944.9733036292428,
			"width": 477.40000000000003,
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
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b4A",
			"roundness": {
				"type": 3
			},
			"seed": 38176797,
			"version": 1,
			"versionNonce": 879200674,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "wbx1YwmQ"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "wbx1YwmQ",
			"type": "text",
			"x": 4348.242178813411,
			"y": 2956.9733036292428,
			"width": 449.40000000000003,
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
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b4B",
			"roundness": null,
			"seed": 1063665200,
			"version": 1,
			"versionNonce": 1421315565,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Unicast: gửi thẳng về máy bạn (aa:aa:aa)\nPayload: \"Tao là 192.168.1.5, MAC = bb:bb:bb\"",
			"rawText": "Unicast: gửi thẳng về máy bạn (aa:aa:aa)\nPayload: \"Tao là 192.168.1.5, MAC = bb:bb:bb\"",
			"originalText": "Unicast: gửi thẳng về máy bạn (aa:aa:aa)\nPayload: \"Tao là 192.168.1.5, MAC = bb:bb:bb\"",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "sjhSR2mJ",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "WvwwJDeA",
			"type": "rectangle",
			"x": 2626.9621788134104,
			"y": 3053.9733036292428,
			"width": 354.56,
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
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b4C",
			"roundness": {
				"type": 3
			},
			"seed": 1385620803,
			"version": 1,
			"versionNonce": 2112510489,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "J9vY2AL8"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "J9vY2AL8",
			"type": "text",
			"x": 2642.9621788134104,
			"y": 3065.9733036292428,
			"width": 322.56,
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
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b4D",
			"roundness": null,
			"seed": 680511260,
			"version": 1,
			"versionNonce": 1890772061,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "lưu vào ARP cache\n192.168.1.5 → bb:bb:bb",
			"rawText": "lưu vào ARP cache\n192.168.1.5 → bb:bb:bb",
			"originalText": "lưu vào ARP cache\n192.168.1.5 → bb:bb:bb",
			"fontSize": 28,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "WvwwJDeA",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "xLu66eX3",
			"type": "rectangle",
			"x": 4334.242178813411,
			"y": 3053.9733036292428,
			"width": 515.0,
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
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b4E",
			"roundness": {
				"type": 3
			},
			"seed": 1527359793,
			"version": 1,
			"versionNonce": 1848858979,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "vE0hZ4Sy"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "vE0hZ4Sy",
			"type": "text",
			"x": 4348.242178813411,
			"y": 3065.9733036292428,
			"width": 487.0,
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
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b4F",
			"roundness": null,
			"seed": 1532772072,
			"version": 1,
			"versionNonce": 1917447092,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Lần sau không cần hỏi lại.\nThời gian lưu tùy OS: Windows ~15–45 giây,\nLinux vài chục giây → vài phút, router Cisco 4 giờ",
			"rawText": "Lần sau không cần hỏi lại.\nThời gian lưu tùy OS: Windows ~15–45 giây,\nLinux vài chục giây → vài phút, router Cisco 4 giờ",
			"originalText": "Lần sau không cần hỏi lại.\nThời gian lưu tùy OS: Windows ~15–45 giây,\nLinux vài chục giây → vài phút, router Cisco 4 giờ",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "xLu66eX3",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "1JotsqY4",
			"type": "text",
			"x": 2858.7621788134106,
			"y": 3187.9733036292428,
			"width": 540.96,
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
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b4G",
			"roundness": null,
			"seed": 1309516386,
			"version": 1,
			"versionNonce": 479804706,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "3. Ethernet frame (Dst MAC = bb:bb:bb)",
			"rawText": "3. Ethernet frame (Dst MAC = bb:bb:bb)",
			"originalText": "3. Ethernet frame (Dst MAC = bb:bb:bb)",
			"fontSize": 28,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "6JGEx3m9",
			"type": "arrow",
			"x": 2804.2421788134106,
			"y": 3232.9733036292428,
			"width": 650.0,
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
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b4H",
			"roundness": null,
			"seed": 9241148,
			"version": 1,
			"versionNonce": 481096907,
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
					650.0,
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
			"id": "pEmiL6hG",
			"type": "rectangle",
			"x": 4334.242178813411,
			"y": 3187.9733036292428,
			"width": 439.8,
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
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b4I",
			"roundness": {
				"type": 3
			},
			"seed": 2001503292,
			"version": 1,
			"versionNonce": 12759025,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "YykRLk2E"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "YykRLk2E",
			"type": "text",
			"x": 4348.242178813411,
			"y": 3199.9733036292428,
			"width": 411.8,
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
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b4J",
			"roundness": null,
			"seed": 152528177,
			"version": 1,
			"versionNonce": 1669070439,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Giờ mới gói IP packet vào Ethernet frame\nvới Dst MAC đúng và gửi đi",
			"rawText": "Giờ mới gói IP packet vào Ethernet frame\nvới Dst MAC đúng và gửi đi",
			"originalText": "Giờ mới gói IP packet vào Ethernet frame\nvới Dst MAC đúng và gửi đi",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "pEmiL6hG",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "7FyKO2RA",
			"type": "text",
			"x": 2654.2421788134106,
			"y": 3311.9733036292428,
			"width": 673.0,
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
				"LHYUFGQQTN2Tvwztibe4"
			],
			"frameId": null,
			"index": "b4K",
			"roundness": null,
			"seed": 49502031,
			"version": 1,
			"versionNonce": 1970340826,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "* MAC viết tắt cho gọn — MAC thật có 6 cặp hex, vd aa:aa:aa:aa:aa:aa",
			"rawText": "* MAC viết tắt cho gọn — MAC thật có 6 cặp hex, vd aa:aa:aa:aa:aa:aa",
			"originalText": "* MAC viết tắt cho gọn — MAC thật có 6 cặp hex, vd aa:aa:aa:aa:aa:aa",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "lcSsamlU",
			"type": "rectangle",
			"x": 2614.2421788134106,
			"y": 2392.9733036292428,
			"width": 611.76,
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
			"index": "b4L",
			"roundness": {
				"type": 3
			},
			"seed": 565700849,
			"version": 1,
			"versionNonce": 104051943,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "XYwdoM3G"
				},
				{
					"type": "arrow",
					"id": "C4vDFk3T"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "XYwdoM3G",
			"type": "text",
			"x": 2634.2421788134106,
			"y": 2405.9733036292428,
			"width": 571.76,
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
			"index": "b4M",
			"roundness": null,
			"seed": 775091330,
			"version": 1,
			"versionNonce": 738344446,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Quy trình ARP — hỏi MAC từ IP (cùng LAN)",
			"rawText": "Quy trình ARP — hỏi MAC từ IP (cùng LAN)",
			"originalText": "Quy trình ARP — hỏi MAC từ IP (cùng LAN)",
			"fontSize": 28,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "lcSsamlU",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "C4vDFk3T",
			"type": "arrow",
			"x": 2920.1221788134108,
			"y": 2453.9733036292428,
			"width": 0,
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
			"index": "b4N",
			"roundness": {
				"type": 2
			},
			"seed": 47495578,
			"version": 1,
			"versionNonce": 724215072,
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
					0,
					45.0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "lcSsamlU",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					1
				]
			},
			"endBinding": {
				"elementId": "QYsyR9s5",
				"mode": "orbit",
				"fixedPoint": [
					0.12994052676295673,
					0
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false
		},
		{
			"id": "JO8XGKXI",
			"type": "text",
			"x": 3286.002178813411,
			"y": 2410.9733036292428,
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
			"index": "b4O",
			"roundness": null,
			"seed": 2127346015,
			"version": 1,
			"versionNonce": 2090875361,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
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
			"id": "AXb2Afh9",
			"type": "rectangle",
			"x": 3404.402178813411,
			"y": 2404.9733036292428,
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
			"index": "b4P",
			"roundness": {
				"type": 3
			},
			"seed": 385103077,
			"version": 1,
			"versionNonce": 1892147372,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "Xuv0eOzz"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "Xuv0eOzz",
			"type": "text",
			"x": 3416.402178813411,
			"y": 2410.9733036292428,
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
			"index": "b4Q",
			"roundness": null,
			"seed": 1807567078,
			"version": 1,
			"versionNonce": 379641854,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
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
			"containerId": "AXb2Afh9",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "WCXYWQxm",
			"type": "rectangle",
			"x": 3538.402178813411,
			"y": 2404.9733036292428,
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
			"index": "b4R",
			"roundness": {
				"type": 3
			},
			"seed": 491758295,
			"version": 1,
			"versionNonce": 208643558,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "vPU955fC"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "vPU955fC",
			"type": "text",
			"x": 3550.402178813411,
			"y": 2410.9733036292428,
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
			"index": "b4S",
			"roundness": null,
			"seed": 1571749306,
			"version": 1,
			"versionNonce": 1508085504,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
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
			"containerId": "WCXYWQxm",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "8tyPEm6n",
			"type": "text",
			"x": 3684.202178813411,
			"y": 2410.9733036292428,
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
			"index": "b4T",
			"roundness": null,
			"seed": 1799296469,
			"version": 1,
			"versionNonce": 406279633,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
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
		}
	],
	"appState": {
		"theme": "light",
		"viewBackgroundColor": "#ffffff",
		"currentItemStrokeColor": "#1e1e1e",
		"currentItemBackgroundColor": "transparent",
		"currentItemFillStyle": "hachure",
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
		"scrollX": -1362.587140228732,
		"scrollY": -1683.8120963128324,
		"zoom": {
			"value": 0.395963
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