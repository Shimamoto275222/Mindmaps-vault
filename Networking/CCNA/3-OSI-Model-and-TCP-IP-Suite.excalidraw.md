---

excalidraw-plugin: parsed
tags: [excalidraw]

---
==⚠  Switch to EXCALIDRAW VIEW in the MORE OPTIONS menu of this document. ⚠== You can decompress Drawing data with the command palette: 'Decompress current Excalidraw file'. For more info check in plugin settings under 'Saving'


# Excalidraw Data

## Text Elements
Day 3 — OSI Model & TCP/IP Suite ^CSVYMUo8

① Protocol & Standard ^05BHZnR9

Protocol = tập luật để các thiết bị giao tiếp qua mạng
  (“ngôn ngữ” của máy tính)
  Proprietary: protocol riêng của 1 hãng → khác hãng khó nói chuyện ^E1SMEMzC

Standard = đặc tả được thống nhất: protocol / công nghệ hoạt động thế nào
  Vendor-neutral → thiết bị mọi hãng giao tiếp được với nhau ^Fhgibk9G

② Encapsulation & PDU ^HsjwqOVZ

Encapsulation (bên gửi): data đi từ trên xuống, mỗi tầng bọc thêm
  header của nó (riêng L2 bọc thêm cả trailer)
Decapsulation (bên nhận): đi từ dưới lên, mỗi tầng bóc header của nó ra ^Rz5XTJLG

PDU (Protocol Data Unit) = tên của message ở mỗi tầng ^ym3FsYXU

L2
header ^qapGge4h

L3
header ^qMONvvn6

L4
header ^f5YimS2m

Data ^3A9yW90u

L2
trailer ^DyJMmC9Q

Segment (TCP) / Datagram (UDP) = L4PDU ^s7IVRmJ3

Packet = L3PDU ^9omx7ZYO

Frame = L2PDU → thứ thực sự đi trên dây ^tFSoj5HW

Payload = mọi thứ nằm bên trong header/trailer của tầng đó
  - segment → payload là data · 
  - packet → payload là segment
  - frame → payload là packet ^ClHwlF7y

③ Quan hệ giữa các tầng ^xjLO74VD

Adjacent-layer: tầng dưới cung cấp service cho tầng ngay trên nó
  (vd TCP ở L4 nhờ IP ở L3 đưa segment tới máy đích)
Độc lập: mỗi tầng chỉ lo việc của mình → đổi 1 tầng không ảnh hưởng tầng khác
  (vd đổi Ethernet sang Wi-Fi, IP, TCP và app phía trên vẫn y nguyên) ^p2NgIKYV

Tầng ^Gre1BoTr

Same-layer: 2 máy “nói chuyện” qua header bằng ^GbWPNkNR

L4 Transport ^kMEbfyyp

Port number (TCP / UDP) ^xJi1FLM8

L3 Network ^e9crkxvb

IP address (máy nguồn → máy đích) ^GArwl6wo

L2 Data Link ^YK2b2n9u

MAC address (trong từng chặng / LAN) ^5LFp6hxe

⭐ PDU theo từng tầng (từ trên xuống):
  - L5–7: Data
  - L4: Segment (TCP) / Datagram (UDP)
  - L3: Packet
  - L2: Frame
  - L1: Bits
  Mẹo nhớ: Do Some People Fear Birthdays ^Jqt18DBv

%%
## Drawing
```json
{
	"type": "excalidraw",
	"version": 2,
	"source": "https://github.com/zsviczian/obsidian-excalidraw-plugin/releases/tag/2.28.1",
	"elements": [
		{
			"id": "3xGMsLkq",
			"type": "rectangle",
			"x": 0,
			"y": -46,
			"width": 606.08,
			"height": 92,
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
			"seed": 1818917030,
			"version": 2,
			"versionNonce": 984276423,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "CSVYMUo8"
				},
				{
					"id": "Ke5CFW44",
					"type": "arrow"
				},
				{
					"id": "ffjzDCK9",
					"type": "arrow"
				},
				{
					"id": "YV0YiUII",
					"type": "arrow"
				}
			],
			"updated": 1796100500000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "CSVYMUo8",
			"type": "text",
			"x": 13.344107666015645,
			"y": -20,
			"width": 579.3917846679688,
			"height": 40,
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
			"seed": 2146976741,
			"version": 1,
			"versionNonce": 26391025,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Day 3 — OSI Model & TCP/IP Suite",
			"rawText": "Day 3 — OSI Model & TCP/IP Suite",
			"originalText": "Day 3 — OSI Model & TCP/IP Suite",
			"fontSize": 32,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "3xGMsLkq",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "xX3LbjU4",
			"type": "rectangle",
			"x": 756.08,
			"y": -33.5,
			"width": 367.20000000000005,
			"height": 67,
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
			"seed": 182868649,
			"version": 1,
			"versionNonce": 1391744926,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "05BHZnR9"
				},
				{
					"id": "Ke5CFW44",
					"type": "arrow"
				},
				{
					"id": "Ts7zX1K3",
					"type": "arrow"
				},
				{
					"id": "qHlssSko",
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
			"id": "05BHZnR9",
			"type": "text",
			"x": 777.4900738525391,
			"y": -17.5,
			"width": 324.3798522949219,
			"height": 35,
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
			"seed": 442544563,
			"version": 2,
			"versionNonce": 83303231,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796064836869,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "① Protocol & Standard",
			"rawText": "① Protocol & Standard",
			"originalText": "① Protocol & Standard",
			"fontSize": 28,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "xX3LbjU4",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "jjMZZ26T",
			"type": "rectangle",
			"x": 1223.2800000000002,
			"y": -105.5,
			"width": 708.6,
			"height": 103,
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
			"index": "b04",
			"roundness": {
				"type": 3
			},
			"seed": 677685448,
			"version": 1,
			"versionNonce": 859676077,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "E1SMEMzC"
				},
				{
					"id": "Ts7zX1K3",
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
			"id": "E1SMEMzC",
			"type": "text",
			"x": 1228.2800000000002,
			"y": -91.5,
			"width": 662.9257202148438,
			"height": 75,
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
			"index": "b05",
			"roundness": null,
			"seed": 422715798,
			"version": 2,
			"versionNonce": 1799966623,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796064836874,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Protocol = tập luật để các thiết bị giao tiếp qua mạng\n  (“ngôn ngữ” của máy tính)\n  Proprietary: protocol riêng của 1 hãng → khác hãng khó nói chuyện",
			"rawText": "Protocol = tập luật để các thiết bị giao tiếp qua mạng\n  (“ngôn ngữ” của máy tính)\n  Proprietary: protocol riêng của 1 hãng → khác hãng khó nói chuyện",
			"originalText": "Protocol = tập luật để các thiết bị giao tiếp qua mạng\n  (“ngôn ngữ” của máy tính)\n  Proprietary: protocol riêng của 1 hãng → khác hãng khó nói chuyện",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "jjMZZ26T",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "o1joJnGH",
			"type": "rectangle",
			"x": 1223.2800000000002,
			"y": 27.5,
			"width": 773.6,
			"height": 78,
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
			"index": "b06",
			"roundness": {
				"type": 3
			},
			"seed": 2052683800,
			"version": 1,
			"versionNonce": 113078102,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "Fhgibk9G"
				},
				{
					"id": "qHlssSko",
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
			"id": "Fhgibk9G",
			"type": "text",
			"x": 1228.2800000000002,
			"y": 41.5,
			"width": 757.827880859375,
			"height": 50,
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
			"index": "b07",
			"roundness": null,
			"seed": 1400175491,
			"version": 2,
			"versionNonce": 903611327,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796064836875,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Standard = đặc tả được thống nhất: protocol / công nghệ hoạt động thế nào\n  Vendor-neutral → thiết bị mọi hãng giao tiếp được với nhau",
			"rawText": "Standard = đặc tả được thống nhất: protocol / công nghệ hoạt động thế nào\n  Vendor-neutral → thiết bị mọi hãng giao tiếp được với nhau",
			"originalText": "Standard = đặc tả được thống nhất: protocol / công nghệ hoạt động thế nào\n  Vendor-neutral → thiết bị mọi hãng giao tiếp được với nhau",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "o1joJnGH",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "Ke5CFW44",
			"type": "arrow",
			"x": 612.08,
			"y": 0.009099999999999966,
			"width": 138,
			"height": 0.002299999999997907,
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
			"index": "b08",
			"roundness": {
				"type": 2
			},
			"seed": 1548782801,
			"version": 2,
			"versionNonce": 1892369119,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796064836855,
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
					138,
					-0.002299999999997907
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "3xGMsLkq",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "xX3LbjU4",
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
			"id": "Ts7zX1K3",
			"type": "arrow",
			"x": 1129.2800000000002,
			"y": -3.2330839999999377,
			"width": 88.5,
			"height": 47.78681400000018,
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
			"index": "b09",
			"roundness": {
				"type": 2
			},
			"seed": 28795350,
			"version": 2,
			"versionNonce": 1527733087,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796064836870,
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
					88.5,
					-47.78681400000018
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "xX3LbjU4",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "jjMZZ26T",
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
			"id": "qHlssSko",
			"type": "arrow",
			"x": 1129.2800000000002,
			"y": 3.9967659999998704,
			"width": 88.5,
			"height": 58.85347350000008,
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
			"index": "b0A",
			"roundness": {
				"type": 2
			},
			"seed": 1973788667,
			"version": 2,
			"versionNonce": 543856511,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796064836874,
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
					88.5,
					58.85347350000008
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "xX3LbjU4",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "o1joJnGH",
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
			"id": "PuT44wvZ",
			"type": "rectangle",
			"x": 756.08,
			"y": 503.75,
			"width": 364.68,
			"height": 67,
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
			"index": "b0l",
			"roundness": {
				"type": 3
			},
			"seed": 92274641,
			"version": 2,
			"versionNonce": 1381319032,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "HsjwqOVZ"
				},
				{
					"id": "ffjzDCK9",
					"type": "arrow"
				},
				{
					"id": "EjQmJOmA",
					"type": "arrow"
				},
				{
					"id": "MkxBv1UB",
					"type": "arrow"
				},
				{
					"id": "cvtrvqAS",
					"type": "arrow"
				},
				{
					"id": "1zDV3bcZ",
					"type": "arrow"
				}
			],
			"updated": 1796101000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "HsjwqOVZ",
			"type": "text",
			"x": 773.3460559082032,
			"y": 519.75,
			"width": 330.14788818359375,
			"height": 35,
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
			"index": "b0m",
			"roundness": null,
			"seed": 1549731136,
			"version": 1,
			"versionNonce": 2099850622,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "② Encapsulation & PDU",
			"rawText": "② Encapsulation & PDU",
			"originalText": "② Encapsulation & PDU",
			"fontSize": 28,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "PuT44wvZ",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "phoDefhi",
			"type": "rectangle",
			"x": 1223.2800000000002,
			"y": 245.5,
			"width": 724.6,
			"height": 103,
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
			"index": "b0n",
			"roundness": {
				"type": 3
			},
			"seed": 1112850136,
			"version": 1,
			"versionNonce": 1911383554,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "Rz5XTJLG"
				},
				{
					"id": "EjQmJOmA",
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
			"id": "Rz5XTJLG",
			"type": "text",
			"x": 1228.2800000000002,
			"y": 259.5,
			"width": 697.1243286132812,
			"height": 75,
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
			"index": "b0o",
			"roundness": null,
			"seed": 507029917,
			"version": 2,
			"versionNonce": 46705727,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796064836877,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Encapsulation (bên gửi): data đi từ trên xuống, mỗi tầng bọc thêm\n  header của nó (riêng L2 bọc thêm cả trailer)\nDecapsulation (bên nhận): đi từ dưới lên, mỗi tầng bóc header của nó ra",
			"rawText": "Encapsulation (bên gửi): data đi từ trên xuống, mỗi tầng bọc thêm\n  header của nó (riêng L2 bọc thêm cả trailer)\nDecapsulation (bên nhận): đi từ dưới lên, mỗi tầng bóc header của nó ra",
			"originalText": "Encapsulation (bên gửi): data đi từ trên xuống, mỗi tầng bọc thêm\n  header của nó (riêng L2 bọc thêm cả trailer)\nDecapsulation (bên nhận): đi từ dưới lên, mỗi tầng bóc header của nó ra",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "phoDefhi",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "ngsGOKZR",
			"type": "rectangle",
			"x": 1223.2800000000002,
			"y": 378.5,
			"width": 594,
			"height": 317.5,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"149Q4iMx"
			],
			"frameId": null,
			"index": "b0p",
			"roundness": {
				"type": 3
			},
			"seed": 892801675,
			"version": 1,
			"versionNonce": 1847257221,
			"isDeleted": false,
			"boundElements": [
				{
					"id": "MkxBv1UB",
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
			"id": "ym3FsYXU",
			"type": "text",
			"x": 1245.2800000000002,
			"y": 400.5,
			"width": 557.2041015625,
			"height": 25,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"149Q4iMx"
			],
			"frameId": null,
			"index": "b0q",
			"roundness": null,
			"seed": 1351578681,
			"version": 1,
			"versionNonce": 389002281,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "PDU (Protocol Data Unit) = tên của message ở mỗi tầng",
			"rawText": "PDU (Protocol Data Unit) = tên của message ở mỗi tầng",
			"originalText": "PDU (Protocol Data Unit) = tên của message ở mỗi tầng",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "TRBQp790",
			"type": "rectangle",
			"x": 1245.2800000000002,
			"y": 610,
			"width": 95,
			"height": 64,
			"angle": 0,
			"strokeColor": "#e03131",
			"backgroundColor": "#ffc9c9",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"149Q4iMx"
			],
			"frameId": null,
			"index": "b0r",
			"roundness": {
				"type": 3
			},
			"seed": 286139632,
			"version": 1,
			"versionNonce": 762055653,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "qapGge4h"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "qapGge4h",
			"type": "text",
			"x": 1263.674012451172,
			"y": 619.5,
			"width": 58.21197509765625,
			"height": 45,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"149Q4iMx"
			],
			"frameId": null,
			"index": "b0s",
			"roundness": null,
			"seed": 1358740092,
			"version": 1,
			"versionNonce": 325955846,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "L2\nheader",
			"rawText": "L2\nheader",
			"originalText": "L2\nheader",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "TRBQp790",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "1ZovdcUp",
			"type": "rectangle",
			"x": 1340.2800000000002,
			"y": 610,
			"width": 95,
			"height": 64,
			"angle": 0,
			"strokeColor": "#2f9e44",
			"backgroundColor": "#d3f9d8",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"149Q4iMx"
			],
			"frameId": null,
			"index": "b0t",
			"roundness": {
				"type": 3
			},
			"seed": 598617865,
			"version": 1,
			"versionNonce": 180030919,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "qMONvvn6"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "qMONvvn6",
			"type": "text",
			"x": 1358.674012451172,
			"y": 619.5,
			"width": 58.21197509765625,
			"height": 45,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"149Q4iMx"
			],
			"frameId": null,
			"index": "b0u",
			"roundness": null,
			"seed": 720061162,
			"version": 1,
			"versionNonce": 1814379781,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "L3\nheader",
			"rawText": "L3\nheader",
			"originalText": "L3\nheader",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "1ZovdcUp",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "cTjYrJuo",
			"type": "rectangle",
			"x": 1435.2800000000002,
			"y": 610,
			"width": 95,
			"height": 64,
			"angle": 0,
			"strokeColor": "#7048e8",
			"backgroundColor": "#e5dbff",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"149Q4iMx"
			],
			"frameId": null,
			"index": "b0v",
			"roundness": {
				"type": 3
			},
			"seed": 446447696,
			"version": 1,
			"versionNonce": 1028038497,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "f5YimS2m"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "f5YimS2m",
			"type": "text",
			"x": 1453.674012451172,
			"y": 619.5,
			"width": 58.21197509765625,
			"height": 45,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"149Q4iMx"
			],
			"frameId": null,
			"index": "b0w",
			"roundness": null,
			"seed": 1416504328,
			"version": 1,
			"versionNonce": 285080710,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "L4\nheader",
			"rawText": "L4\nheader",
			"originalText": "L4\nheader",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "cTjYrJuo",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "4gOLetLX",
			"type": "rectangle",
			"x": 1530.2800000000002,
			"y": 610,
			"width": 170,
			"height": 64,
			"angle": 0,
			"strokeColor": "#f08c00",
			"backgroundColor": "#fff3bf",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"149Q4iMx"
			],
			"frameId": null,
			"index": "b0x",
			"roundness": {
				"type": 3
			},
			"seed": 93703360,
			"version": 1,
			"versionNonce": 421778254,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "3A9yW90u"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "3A9yW90u",
			"type": "text",
			"x": 1592.9150097656252,
			"y": 630.75,
			"width": 44.72998046875,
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
				"149Q4iMx"
			],
			"frameId": null,
			"index": "b0y",
			"roundness": null,
			"seed": 1462687395,
			"version": 1,
			"versionNonce": 1540034903,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Data",
			"rawText": "Data",
			"originalText": "Data",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "4gOLetLX",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "pVOI8suV",
			"type": "rectangle",
			"x": 1700.2800000000002,
			"y": 610,
			"width": 95,
			"height": 64,
			"angle": 0,
			"strokeColor": "#e03131",
			"backgroundColor": "#ffc9c9",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"149Q4iMx"
			],
			"frameId": null,
			"index": "b0z",
			"roundness": {
				"type": 3
			},
			"seed": 1945663018,
			"version": 1,
			"versionNonce": 615986134,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "DyJMmC9Q"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "DyJMmC9Q",
			"type": "text",
			"x": 1721.5090267944338,
			"y": 619.5,
			"width": 52.54194641113281,
			"height": 45,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"149Q4iMx"
			],
			"frameId": null,
			"index": "b10",
			"roundness": null,
			"seed": 1473398043,
			"version": 1,
			"versionNonce": 1417036807,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "L2\ntrailer",
			"rawText": "L2\ntrailer",
			"originalText": "L2\ntrailer",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "pVOI8suV",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "nC0BHL64",
			"type": "line",
			"x": 1439.2800000000002,
			"y": 606,
			"width": 257,
			"height": 10,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"149Q4iMx"
			],
			"frameId": null,
			"index": "b11",
			"roundness": {
				"type": 2
			},
			"seed": 128090202,
			"version": 1,
			"versionNonce": 420520676,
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
					-10
				],
				[
					257,
					-10
				],
				[
					257,
					0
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
			"id": "9SjlzsXq",
			"type": "line",
			"x": 1567.7800000000002,
			"y": 596,
			"width": 0,
			"height": 8,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"149Q4iMx"
			],
			"frameId": null,
			"index": "b12",
			"roundness": {
				"type": 2
			},
			"seed": 1763094191,
			"version": 1,
			"versionNonce": 1970800504,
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
					-8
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
			"id": "s7IVRmJ3",
			"type": "text",
			"x": 1373.659119873047,
			"y": 563.5,
			"width": 388.24176025390625,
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
				"149Q4iMx"
			],
			"frameId": null,
			"index": "b13",
			"roundness": null,
			"seed": 860916143,
			"version": 1,
			"versionNonce": 560191368,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Segment (TCP) / Datagram (UDP) = L4PDU",
			"rawText": "Segment (TCP) / Datagram (UDP) = L4PDU",
			"originalText": "Segment (TCP) / Datagram (UDP) = L4PDU",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "WXfY7dpa",
			"type": "line",
			"x": 1344.2800000000002,
			"y": 548,
			"width": 352,
			"height": 10,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"149Q4iMx"
			],
			"frameId": null,
			"index": "b14",
			"roundness": {
				"type": 2
			},
			"seed": 1685969113,
			"version": 1,
			"versionNonce": 928917168,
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
					-10
				],
				[
					352,
					-10
				],
				[
					352,
					0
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
			"id": "YMV09cmk",
			"type": "line",
			"x": 1520.2800000000002,
			"y": 538,
			"width": 0,
			"height": 8,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"149Q4iMx"
			],
			"frameId": null,
			"index": "b15",
			"roundness": {
				"type": 2
			},
			"seed": 441991651,
			"version": 1,
			"versionNonce": 313891442,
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
					-8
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
			"id": "9omx7ZYO",
			"type": "text",
			"x": 1447.6500332641604,
			"y": 505.5,
			"width": 145.2599334716797,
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
				"149Q4iMx"
			],
			"frameId": null,
			"index": "b16",
			"roundness": null,
			"seed": 1909985957,
			"version": 1,
			"versionNonce": 1953804086,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Packet = L3PDU",
			"rawText": "Packet = L3PDU",
			"originalText": "Packet = L3PDU",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "DRUpoMLx",
			"type": "line",
			"x": 1249.2800000000002,
			"y": 490,
			"width": 542,
			"height": 10,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"149Q4iMx"
			],
			"frameId": null,
			"index": "b17",
			"roundness": {
				"type": 2
			},
			"seed": 1923646926,
			"version": 1,
			"versionNonce": 1685889502,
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
					-10
				],
				[
					542,
					-10
				],
				[
					542,
					0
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
			"id": "U04UPKow",
			"type": "line",
			"x": 1520.2800000000002,
			"y": 480,
			"width": 0,
			"height": 8,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"149Q4iMx"
			],
			"frameId": null,
			"index": "b18",
			"roundness": {
				"type": 2
			},
			"seed": 1269289067,
			"version": 1,
			"versionNonce": 780381817,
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
					-8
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
			"id": "tFSoj5HW",
			"type": "text",
			"x": 1328.730378417969,
			"y": 447.5,
			"width": 383.0992431640625,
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
				"149Q4iMx"
			],
			"frameId": null,
			"index": "b19",
			"roundness": null,
			"seed": 178426278,
			"version": 1,
			"versionNonce": 1897888312,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Frame = L2PDU → thứ thực sự đi trên dây",
			"rawText": "Frame = L2PDU → thứ thực sự đi trên dây",
			"originalText": "Frame = L2PDU → thứ thực sự đi trên dây",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "29eAwA32",
			"type": "rectangle",
			"x": 1223.2800000000002,
			"y": 726,
			"width": 627.8,
			"height": 110,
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
			"index": "b1A",
			"roundness": {
				"type": 3
			},
			"seed": 732173126,
			"version": 2,
			"versionNonce": 1556548625,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "ClHwlF7y"
				},
				{
					"id": "cvtrvqAS",
					"type": "arrow"
				}
			],
			"updated": 1796064908067,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "ClHwlF7y",
			"type": "text",
			"x": 1228.2800000000002,
			"y": 731,
			"width": 586.240478515625,
			"height": 100,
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
			"index": "b1B",
			"roundness": null,
			"seed": 1421694152,
			"version": 12,
			"versionNonce": 321411793,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796064913244,
			"created": 1796000000000,
			"locked": false,
			"hasTextLink": false,
			"text": "Payload = mọi thứ nằm bên trong header/trailer của tầng đó\n  - segment → payload là data · \n  - packet → payload là segment\n  - frame → payload là packet",
			"rawText": "Payload = mọi thứ nằm bên trong header/trailer của tầng đó\n  - segment → payload là data · \n  - packet → payload là segment\n  - frame → payload là packet",
			"originalText": "Payload = mọi thứ nằm bên trong header/trailer của tầng đó\n  - segment → payload là data · \n  - packet → payload là segment\n  - frame → payload là packet",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "29eAwA32",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "9XuMnmxO",
			"type": "rectangle",
			"x": -533.72,
			"y": -33.5,
			"width": 383.72,
			"height": 67,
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
			"index": "b1C",
			"roundness": {
				"type": 3
			},
			"seed": 368435793,
			"version": 1,
			"versionNonce": 2049290717,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "xjLO74VD"
				},
				{
					"id": "YV0YiUII",
					"type": "arrow"
				},
				{
					"id": "Y3TFlE6Z",
					"type": "arrow"
				},
				{
					"id": "C6wbJ4DN",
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
			"id": "xjLO74VD",
			"type": "text",
			"x": -514.420287475586,
			"y": -17.5,
			"width": 345.1205749511719,
			"height": 35,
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
			"index": "b1D",
			"roundness": null,
			"seed": 1693027470,
			"version": 1,
			"versionNonce": 2100297401,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "③ Quan hệ giữa các tầng",
			"rawText": "③ Quan hệ giữa các tầng",
			"originalText": "③ Quan hệ giữa các tầng",
			"fontSize": 28,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "9XuMnmxO",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "SX9VpP6Q",
			"type": "rectangle",
			"x": -1440.92,
			"y": -185,
			"width": 807.2,
			"height": 128,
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
			"index": "b1E",
			"roundness": {
				"type": 3
			},
			"seed": 554716337,
			"version": 1,
			"versionNonce": 816049103,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "p2NgIKYV"
				},
				{
					"id": "Y3TFlE6Z",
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
			"id": "p2NgIKYV",
			"type": "text",
			"x": -1435.92,
			"y": -171,
			"width": 764.5374145507812,
			"height": 100,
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
			"seed": 1362620147,
			"version": 2,
			"versionNonce": 1239225535,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796064836880,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Adjacent-layer: tầng dưới cung cấp service cho tầng ngay trên nó\n  (vd TCP ở L4 nhờ IP ở L3 đưa segment tới máy đích)\nĐộc lập: mỗi tầng chỉ lo việc của mình → đổi 1 tầng không ảnh hưởng tầng khác\n  (vd đổi Ethernet sang Wi-Fi, IP, TCP và app phía trên vẫn y nguyên)",
			"rawText": "Adjacent-layer: tầng dưới cung cấp service cho tầng ngay trên nó\n  (vd TCP ở L4 nhờ IP ở L3 đưa segment tới máy đích)\nĐộc lập: mỗi tầng chỉ lo việc của mình → đổi 1 tầng không ảnh hưởng tầng khác\n  (vd đổi Ethernet sang Wi-Fi, IP, TCP và app phía trên vẫn y nguyên)",
			"originalText": "Adjacent-layer: tầng dưới cung cấp service cho tầng ngay trên nó\n  (vd TCP ở L4 nhờ IP ở L3 đưa segment tới máy đích)\nĐộc lập: mỗi tầng chỉ lo việc của mình → đổi 1 tầng không ảnh hưởng tầng khác\n  (vd đổi Ethernet sang Wi-Fi, IP, TCP và app phía trên vẫn y nguyên)",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "SX9VpP6Q",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "nwp1aA7D",
			"type": "rectangle",
			"x": -1356.52,
			"y": -27,
			"width": 722.8,
			"height": 212,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"HwCj8NFw"
			],
			"frameId": null,
			"index": "b1G",
			"roundness": {
				"type": 3
			},
			"seed": 935992094,
			"version": 1,
			"versionNonce": 1282198487,
			"isDeleted": false,
			"boundElements": [
				{
					"id": "C6wbJ4DN",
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
			"id": "vUM03QuK",
			"type": "rectangle",
			"x": -1340.52,
			"y": -11,
			"width": 161.8,
			"height": 45,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ced4da",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"HwCj8NFw"
			],
			"frameId": null,
			"index": "b1H",
			"roundness": {
				"type": 3
			},
			"seed": 58724385,
			"version": 1,
			"versionNonce": 599052521,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "Gre1BoTr"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "Gre1BoTr",
			"type": "text",
			"x": -1284.5615130615233,
			"y": -1,
			"width": 49.883026123046875,
			"height": 25,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"HwCj8NFw"
			],
			"frameId": null,
			"index": "b1I",
			"roundness": null,
			"seed": 1853937213,
			"version": 1,
			"versionNonce": 25747953,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Tầng",
			"rawText": "Tầng",
			"originalText": "Tầng",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "vUM03QuK",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "xRWeF1Q9",
			"type": "rectangle",
			"x": -1178.72,
			"y": -11,
			"width": 529,
			"height": 45,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ced4da",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"HwCj8NFw"
			],
			"frameId": null,
			"index": "b1J",
			"roundness": {
				"type": 3
			},
			"seed": 2106101647,
			"version": 1,
			"versionNonce": 833284390,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "GbWPNkNR"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "GbWPNkNR",
			"type": "text",
			"x": -1145.0129077148438,
			"y": -1,
			"width": 461.5858154296875,
			"height": 25,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"HwCj8NFw"
			],
			"frameId": null,
			"index": "b1K",
			"roundness": null,
			"seed": 1256154990,
			"version": 1,
			"versionNonce": 1030029384,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Same-layer: 2 máy “nói chuyện” qua header bằng",
			"rawText": "Same-layer: 2 máy “nói chuyện” qua header bằng",
			"originalText": "Same-layer: 2 máy “nói chuyện” qua header bằng",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "xRWeF1Q9",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "PFyE10Fh",
			"type": "rectangle",
			"x": -1340.52,
			"y": 34,
			"width": 161.8,
			"height": 45,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#e7f5ff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"HwCj8NFw"
			],
			"frameId": null,
			"index": "b1L",
			"roundness": {
				"type": 3
			},
			"seed": 1073425180,
			"version": 1,
			"versionNonce": 1044841884,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "kMEbfyyp"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "kMEbfyyp",
			"type": "text",
			"x": -1324.15995513916,
			"y": 44,
			"width": 129.0799102783203,
			"height": 25,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"HwCj8NFw"
			],
			"frameId": null,
			"index": "b1M",
			"roundness": null,
			"seed": 1935514355,
			"version": 1,
			"versionNonce": 1856359741,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "L4 Transport",
			"rawText": "L4 Transport",
			"originalText": "L4 Transport",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "PFyE10Fh",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "23pZYpdn",
			"type": "rectangle",
			"x": -1178.72,
			"y": 34,
			"width": 529,
			"height": 45,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffffff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"HwCj8NFw"
			],
			"frameId": null,
			"index": "b1N",
			"roundness": {
				"type": 3
			},
			"seed": 899527486,
			"version": 1,
			"versionNonce": 402992986,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "xJi1FLM8"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "xJi1FLM8",
			"type": "text",
			"x": -1043.2199237060547,
			"y": 44,
			"width": 257.9998474121094,
			"height": 25,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"HwCj8NFw"
			],
			"frameId": null,
			"index": "b1O",
			"roundness": null,
			"seed": 1841028918,
			"version": 1,
			"versionNonce": 1208915392,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Port number (TCP / UDP)",
			"rawText": "Port number (TCP / UDP)",
			"originalText": "Port number (TCP / UDP)",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "23pZYpdn",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "73SWHSlO",
			"type": "rectangle",
			"x": -1340.52,
			"y": 79,
			"width": 161.8,
			"height": 45,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#e7f5ff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"HwCj8NFw"
			],
			"frameId": null,
			"index": "b1P",
			"roundness": {
				"type": 3
			},
			"seed": 102307943,
			"version": 1,
			"versionNonce": 1415176242,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "e9crkxvb"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "e9crkxvb",
			"type": "text",
			"x": -1314.6299639892577,
			"y": 89,
			"width": 110.01992797851562,
			"height": 25,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"HwCj8NFw"
			],
			"frameId": null,
			"index": "b1Q",
			"roundness": null,
			"seed": 1040258816,
			"version": 1,
			"versionNonce": 226421769,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "L3 Network",
			"rawText": "L3 Network",
			"originalText": "L3 Network",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "73SWHSlO",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "JbgQWqwZ",
			"type": "rectangle",
			"x": -1178.72,
			"y": 79,
			"width": 529,
			"height": 45,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffffff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"HwCj8NFw"
			],
			"frameId": null,
			"index": "b1R",
			"roundness": {
				"type": 3
			},
			"seed": 1411701218,
			"version": 1,
			"versionNonce": 939080359,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "GArwl6wo"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "GArwl6wo",
			"type": "text",
			"x": -1088.201414794922,
			"y": 89,
			"width": 347.96282958984375,
			"height": 25,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"HwCj8NFw"
			],
			"frameId": null,
			"index": "b1S",
			"roundness": null,
			"seed": 1345606800,
			"version": 1,
			"versionNonce": 2061080798,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "IP address (máy nguồn → máy đích)",
			"rawText": "IP address (máy nguồn → máy đích)",
			"originalText": "IP address (máy nguồn → máy đích)",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "JbgQWqwZ",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "zzGaZWMP",
			"type": "rectangle",
			"x": -1340.52,
			"y": 124,
			"width": 161.8,
			"height": 45,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#e7f5ff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"HwCj8NFw"
			],
			"frameId": null,
			"index": "b1T",
			"roundness": {
				"type": 3
			},
			"seed": 216645011,
			"version": 1,
			"versionNonce": 1962806272,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "YK2b2n9u"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "YK2b2n9u",
			"type": "text",
			"x": -1323.3599520874022,
			"y": 134,
			"width": 127.47990417480469,
			"height": 25,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"HwCj8NFw"
			],
			"frameId": null,
			"index": "b1U",
			"roundness": null,
			"seed": 2010342312,
			"version": 1,
			"versionNonce": 217679538,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "L2 Data Link",
			"rawText": "L2 Data Link",
			"originalText": "L2 Data Link",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "zzGaZWMP",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "xdH3z4EH",
			"type": "rectangle",
			"x": -1178.72,
			"y": 124,
			"width": 529,
			"height": 45,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffffff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"HwCj8NFw"
			],
			"frameId": null,
			"index": "b1V",
			"roundness": {
				"type": 3
			},
			"seed": 526388545,
			"version": 1,
			"versionNonce": 389466768,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "5LFp6hxe"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "5LFp6hxe",
			"type": "text",
			"x": -1106.065718383789,
			"y": 134,
			"width": 383.6914367675781,
			"height": 25,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"HwCj8NFw"
			],
			"frameId": null,
			"index": "b1W",
			"roundness": null,
			"seed": 1232837772,
			"version": 2,
			"versionNonce": 1408902367,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796064836882,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "MAC address (trong từng chặng / LAN)",
			"rawText": "MAC address (trong từng chặng / LAN)",
			"originalText": "MAC address (trong từng chặng / LAN)",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "xdH3z4EH",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "ffjzDCK9",
			"type": "arrow",
			"x": 612.08,
			"y": 21.49909999999987,
			"width": 138.21707852084546,
			"height": 495.0418707672194,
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
			"index": "b1X",
			"roundness": {
				"type": 2
			},
			"seed": 227590468,
			"version": 2,
			"versionNonce": 1966968575,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796064836868,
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
					138.21707852084546,
					495.0418707672194
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "3xGMsLkq",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "PuT44wvZ",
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
			"id": "EjQmJOmA",
			"type": "arrow",
			"x": 1126.76,
			"y": 523.1962396020289,
			"width": 91.02000000000021,
			"height": 213.29718423722215,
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
			"index": "b1Y",
			"roundness": {
				"type": 2
			},
			"seed": 1660294790,
			"version": 2,
			"versionNonce": 1615016927,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796064836876,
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
					91.02000000000021,
					-213.29718423722215
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "PuT44wvZ",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "phoDefhi",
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
			"id": "MkxBv1UB",
			"type": "arrow",
			"x": 1126.76,
			"y": 537.2581660554039,
			"width": 91.02000000000021,
			"height": 0.022240060475951395,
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
			"index": "b1Z",
			"roundness": {
				"type": 2
			},
			"seed": 592198043,
			"version": 2,
			"versionNonce": 1921998847,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796064836876,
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
					91.02000000000021,
					0.022240060475951395
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "PuT44wvZ",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "ngsGOKZR",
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
			"id": "cvtrvqAS",
			"type": "arrow",
			"x": 1126.76,
			"y": 551.5224608271552,
			"width": 91.02000000000021,
			"height": 216.41159174795223,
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
			"index": "b1a",
			"roundness": {
				"type": 2
			},
			"seed": 1505452921,
			"version": 3,
			"versionNonce": 1506671569,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796064908068,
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
					91.02000000000021,
					216.41159174795223
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "PuT44wvZ",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "29eAwA32",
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
			"id": "YV0YiUII",
			"type": "arrow",
			"x": -6,
			"y": 0.009099999999999966,
			"width": 138,
			"height": 0.002299999999997908,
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
			"index": "b1b",
			"roundness": {
				"type": 2
			},
			"seed": 414678624,
			"version": 2,
			"versionNonce": 701585183,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796064836869,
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
					-138,
					-0.002299999999997908
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "3xGMsLkq",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "9XuMnmxO",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "Y3TFlE6Z",
			"type": "arrow",
			"x": -539.72,
			"y": -7.252934000000024,
			"width": 88.5,
			"height": 107.07960149999991,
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
			"index": "b1c",
			"roundness": {
				"type": 2
			},
			"seed": 1897328987,
			"version": 2,
			"versionNonce": 1372317823,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796064836879,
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
					-88.5,
					-107.07960149999991
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "9XuMnmxO",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "SX9VpP6Q",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "C6wbJ4DN",
			"type": "arrow",
			"x": -539.72,
			"y": 4.747570000000006,
			"width": 88.5,
			"height": 69.92783249999995,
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
			"index": "b1d",
			"roundness": {
				"type": 2
			},
			"seed": 1924750017,
			"version": 2,
			"versionNonce": 1717076127,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796064836879,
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
					-88.5,
					69.92783249999995
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "9XuMnmxO",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "nwp1aA7D",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "KVIaP4hO",
			"type": "rectangle",
			"x": 1223.2800000000002,
			"y": 866,
			"width": 448.8,
			"height": 203.0,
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
			"index": "b1e",
			"roundness": {
				"type": 3
			},
			"seed": 871797372,
			"version": 1,
			"versionNonce": 1891397326,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "Jqt18DBv"
				},
				{
					"id": "1zDV3bcZ",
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
			"id": "Jqt18DBv",
			"type": "text",
			"x": 1243.2800000000002,
			"y": 880.0,
			"width": 408.8,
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
			"index": "b1f",
			"roundness": null,
			"seed": 345697388,
			"version": 1,
			"versionNonce": 354189410,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "⭐ PDU theo từng tầng (từ trên xuống):\n  - L5–7: Data\n  - L4: Segment (TCP) / Datagram (UDP)\n  - L3: Packet\n  - L2: Frame\n  - L1: Bits\n  Mẹo nhớ: Do Some People Fear Birthdays",
			"rawText": "⭐ PDU theo từng tầng (từ trên xuống):\n  - L5–7: Data\n  - L4: Segment (TCP) / Datagram (UDP)\n  - L3: Packet\n  - L2: Frame\n  - L1: Bits\n  Mẹo nhớ: Do Some People Fear Birthdays",
			"originalText": "⭐ PDU theo từng tầng (từ trên xuống):\n  - L5–7: Data\n  - L4: Segment (TCP) / Datagram (UDP)\n  - L3: Packet\n  - L2: Frame\n  - L1: Bits\n  Mẹo nhớ: Do Some People Fear Birthdays",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "KVIaP4hO",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "1zDV3bcZ",
			"type": "arrow",
			"x": 1120.76,
			"y": 537.25,
			"width": 102.52000000000021,
			"height": 430.25,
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
			"index": "b1g",
			"roundness": {
				"type": 2
			},
			"seed": 806311927,
			"version": 1,
			"versionNonce": 1988030602,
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
					102.52000000000021,
					430.25
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "PuT44wvZ",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "KVIaP4hO",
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
		"currentItemRoughness": 0,
		"currentItemOpacity": 100,
		"currentItemFontFamily": 5,
		"currentItemFontSize": 20,
		"currentItemTextAlign": "left",
		"currentItemStartArrowhead": null,
		"currentItemEndArrowhead": "arrow",
		"currentItemArrowType": "round",
		"currentItemFrameRole": null,
		"scrollX": 1611.1863570591354,
		"scrollY": 557.6214794262773,
		"zoom": {
			"value": 1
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