---

excalidraw-plugin: parsed
tags: [excalidraw]

---
==⚠  Switch to EXCALIDRAW VIEW in the MORE OPTIONS menu of this document. ⚠== You can decompress Drawing data with the command palette: 'Decompress current Excalidraw file'. For more info check in plugin settings under 'Saving'


# Excalidraw Data

## Text Elements
Day 2 — Interfaces & Cables
Nối dây UTP · Auto MDI-X · UTP vs Fiber
(bảng chuẩn & pin: file 2-Interfaces-and-Cables.md) ^fUQ1VQ3O

① Straight-through ^2pv9O5yq

Straight-through: T568B ↔ T568B (pin 1→1, 2→2, 3→3, 6→6) ^mwYfq483

PC / Router / Firewall (MDI)
đầu T568B ^ZLT2trKi

Switch (MDI-X)
đầu T568B ^N4QrCIu1

1  trắng-cam ^ATl4GjUQ

TX ^AoeaSYeU

2  cam ^0OmeHs4W

TX ^d0Wpixpx

3  trắng-xanh lá ^OPCWBRDF

RX ^Ezf5FJtR

4  xanh dương ^KvsYFJGu

5  trắng-xanh dương ^wmctuUHt

6  xanh lá ^R7n5Fdmu

RX ^DmblocOK

7  trắng-nâu ^ZA7oIzMc

8  nâu ^O6bBlKu8

1  trắng-cam ^3cmPtbx0

RX ^c2FyLPvM

2  cam ^XQf1pjwa

RX ^yrEGVkOP

3  trắng-xanh lá ^rPmoE5TZ

TX ^liic8dCO

4  xanh dương ^5aSqdWss

5  trắng-xanh dương ^LEvN7TbK

6  xanh lá ^atoaybhH

TX ^bwJuQ5gK

7  trắng-nâu ^4FEzkQxY

8  nâu ^eKoNy5cQ

TX / RX theo 10BASE-T, 100BASE-T · pin 4, 5, 7, 8 không dùng
Nét liền = dây màu trơn · nét đứt = dây sọc trắng ^m2NyEN5q

Dùng khi nối 2 thiết bị KHÁC nhóm (MDI ↔ MDI-X):
  PC–Switch · Router–Switch · Firewall–Switch
Hai đầu cùng chuẩn → dây nào ra pin nào thì vào đúng pin đó ^Ged4GJDw

② Crossover ^ei5Zb5n6

Crossover: T568B ↔ T568A (pin 1↔3, 2↔6) ^psY7JOcq

Switch (MDI-X)
đầu T568B ^MMgLpL2J

Switch (MDI-X)
đầu T568A ^Q8ZGpSqp

1  trắng-cam ^5nMQxaE3

RX ^ob1TmTsc

2  cam ^prF5AyRa

RX ^92All9KO

3  trắng-xanh lá ^sOIQsWCa

TX ^wx50Cj0z

4  xanh dương ^uAz4T0PS

5  trắng-xanh dương ^RddiiGno

6  xanh lá ^oAVxEwRF

TX ^uJefxg1Z

7  trắng-nâu ^Pt5fQPpE

8  nâu ^GdscBhuj

1  trắng-xanh lá ^83mBRK5P

RX ^xFSs25g3

2  xanh lá ^q8YYUt3p

RX ^WdKNHpZh

3  trắng-cam ^RG0aQ3x1

TX ^jBdeMGSb

4  xanh dương ^6dQcS2hj

5  trắng-xanh dương ^q8A5vlsK

6  cam ^FesNe8OK

TX ^HTOfW4cy

7  trắng-nâu ^sgaeZpKt

8  nâu ^e732Imrn

TX / RX theo 10BASE-T, 100BASE-T · pin 4, 5, 7, 8 không dùng
Nét liền = dây màu trơn · nét đứt = dây sọc trắng ^yiyFUgMQ

Dùng khi nối 2 thiết bị CÙNG nhóm:
  Switch–Switch · Router–Router · PC–PC · Router–PC
Một đầu T568B, một đầu T568A → đổi chỗ cặp cam ↔ cặp xanh lá
  → TX bên này rơi đúng vào RX bên kia ^QDvZYlQ4

⭐ Router–PC cũng là crossover: cả 2 đều MDI, cùng gửi trên pin 1, 2
⭐ Gigabit crossover (1000BASE-T) đổi thêm 4↔7, 5↔8
    (cặp xanh dương ↔ cặp nâu) vì Gigabit dùng cả 4 cặp ^5pl4Elo7

③ Auto MDI-X ^ZtO11LFj

Auto MDI-X: cổng tự phát hiện đầu bên kia đang gửi trên pin nào
  rồi tự đổi TX/RX của mình cho khớp
  → thiết bị hiện đại: cắm straight-through hay crossover đều chạy
  → thực tế ngày nay hầu như chỉ dùng cáp straight-through ^PvHHspEV

⭐ Đề hỏi "nối X với Y dùng cáp gì?" → vẫn trả lời theo quy tắc:
    khác nhóm = straight-through · cùng nhóm = crossover
    (đừng chọn "cáp nào cũng được") ^FKeWGyU3

④ UTP vs Fiber ^CGOe1rEv

Tiêu chí ^WxPufiti

UTP (cáp đồng) ^kVo7ijfR

Fiber (cáp quang) ^aqphacj8

Giá ^thETBmdv

Rẻ hơn ^IghEXY5z

Đắt hơn ^9VHkRelm

Khoảng cách ^BGsHx4M9

Tối đa 100 m ^sYIEmUTW

Xa hơn nhiều (đến hàng chục km) ^MoUwjyxm

Nhiễu EMI ^IbWSNHrx

Bị ảnh hưởng ^VxOqLBB7

Không bị ^Y17wCbHF

Cổng ^qD0UijxT

RJ45 – rẻ hơn ^TiUpS8My

SFP – đắt hơn ^uwWGng9G

Bảo mật ^nkd0tsBn

Rò tín hiệu yếu ra ngoài cáp
→ có thể bị sao chép (nghe lén) ^tNyDOuNs

Không rò tín hiệu ^n2olmWRC

📖 Viết tắt
UTP = Unshielded Twisted Pair (cáp đồng xoắn đôi, không có lớp chống nhiễu)
TX = Transmit (gửi) · RX = Receive (nhận)
MDI = Medium Dependent Interface → Router, Firewall, PC
MDI-X = MDI Crossover → Switch
T568A / T568B = 2 chuẩn thứ tự màu dây (TIA/EIA-568)
BASE-T = BASEband signaling + Twisted pair (vd 1000BASE-T)
RJ45 = Registered Jack 45 (đầu cắm cáp UTP)
SFP = Small Form-factor Pluggable (module cắm cáp quang)
EMI = Electromagnetic Interference (nhiễu điện từ) ^c7C6QNJy

%%
## Drawing
```json
{
	"type": "excalidraw",
	"version": 2,
	"source": "https://github.com/zsviczian/obsidian-excalidraw-plugin/releases/tag/2.28.1",
	"elements": [
		{
			"id": "WiL9dv4w",
			"type": "rectangle",
			"x": 0,
			"y": -82.25,
			"width": 839.7,
			"height": 164.5,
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
			"seed": 2119704941,
			"version": 1,
			"versionNonce": 643044547,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "fUQ1VQ3O"
				},
				{
					"id": "aFAwZqff",
					"type": "arrow"
				},
				{
					"id": "UWvZO31h",
					"type": "arrow"
				},
				{
					"id": "UDFEMcjf",
					"type": "arrow"
				},
				{
					"id": "2cBV1jJ2",
					"type": "arrow"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": "[[2-Interfaces-and-Cables]]",
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "fUQ1VQ3O",
			"type": "text",
			"x": 36.0,
			"y": -56.25,
			"width": 767.7,
			"height": 112.5,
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
			"seed": 1726861836,
			"version": 1,
			"versionNonce": 1450489983,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Day 2 — Interfaces & Cables\nNối dây UTP · Auto MDI-X · UTP vs Fiber\n(bảng chuẩn & pin: file 2-Interfaces-and-Cables.md)",
			"rawText": "Day 2 — Interfaces & Cables\nNối dây UTP · Auto MDI-X · UTP vs Fiber\n(bảng chuẩn & pin: file 2-Interfaces-and-Cables.md)",
			"originalText": "Day 2 — Interfaces & Cables\nNối dây UTP · Auto MDI-X · UTP vs Fiber\n(bảng chuẩn & pin: file 2-Interfaces-and-Cables.md)",
			"fontSize": 30,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "WiL9dv4w",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "kt4aQng5",
			"type": "rectangle",
			"x": 989.7,
			"y": -257.0,
			"width": 331.36,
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
			"seed": 1597563245,
			"version": 1,
			"versionNonce": 1393988147,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "2pv9O5yq"
				},
				{
					"id": "aFAwZqff",
					"type": "arrow"
				},
				{
					"id": "Nee7Tll8",
					"type": "arrow"
				},
				{
					"id": "VFDIzi6z",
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
			"id": "2pv9O5yq",
			"type": "text",
			"x": 1013.7,
			"y": -241.0,
			"width": 283.36,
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
			"seed": 158866017,
			"version": 1,
			"versionNonce": 1742557807,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "① Straight-through",
			"rawText": "① Straight-through",
			"originalText": "① Straight-through",
			"fontSize": 28,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "kt4aQng5",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "mzYumle2",
			"type": "rectangle",
			"x": 1421.06,
			"y": -542.5,
			"width": 780.96,
			"height": 505.0,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"1LGKN9be"
			],
			"frameId": null,
			"index": "b04",
			"roundness": {
				"type": 3
			},
			"seed": 2074254091,
			"version": 1,
			"versionNonce": 461406240,
			"isDeleted": false,
			"boundElements": [
				{
					"id": "Nee7Tll8",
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
			"id": "mwYfq483",
			"type": "text",
			"x": 1443.06,
			"y": -520.5,
			"width": 677.1600000000001,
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
				"1LGKN9be"
			],
			"frameId": null,
			"index": "b05",
			"roundness": null,
			"seed": 1665077281,
			"version": 1,
			"versionNonce": 1738980909,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Straight-through: T568B ↔ T568B (pin 1→1, 2→2, 3→3, 6→6)",
			"rawText": "Straight-through: T568B ↔ T568B (pin 1→1, 2→2, 3→3, 6→6)",
			"originalText": "Straight-through: T568B ↔ T568B (pin 1→1, 2→2, 3→3, 6→6)",
			"fontSize": 22,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "ZLT2trKi",
			"type": "text",
			"x": 1460.81,
			"y": -474.5,
			"width": 253.98000000000002,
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
				"1LGKN9be"
			],
			"frameId": null,
			"index": "b06",
			"roundness": null,
			"seed": 2129279210,
			"version": 1,
			"versionNonce": 145458720,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "PC / Router / Firewall (MDI)\nđầu T568B",
			"rawText": "PC / Router / Firewall (MDI)\nđầu T568B",
			"originalText": "PC / Router / Firewall (MDI)\nđầu T568B",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "N4QrCIu1",
			"type": "text",
			"x": 1966.79,
			"y": -474.5,
			"width": 136.98,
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
				"1LGKN9be"
			],
			"frameId": null,
			"index": "b07",
			"roundness": null,
			"seed": 2093966065,
			"version": 1,
			"versionNonce": 269223318,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Switch (MDI-X)\nđầu T568B",
			"rawText": "Switch (MDI-X)\nđầu T568B",
			"originalText": "Switch (MDI-X)\nđầu T568B",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "sc4UxdJD",
			"type": "rectangle",
			"x": 1489.06,
			"y": -415.5,
			"width": 197.48000000000002,
			"height": 30,
			"angle": 0,
			"strokeColor": "#f76707",
			"backgroundColor": "#ffe8cc",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"1LGKN9be"
			],
			"frameId": null,
			"index": "b08",
			"roundness": {
				"type": 3
			},
			"seed": 1189399992,
			"version": 1,
			"versionNonce": 435289484,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "ATl4GjUQ"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "ATl4GjUQ",
			"type": "text",
			"x": 1499.06,
			"y": -411.75,
			"width": 117.0,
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
				"1LGKN9be"
			],
			"frameId": null,
			"index": "b09",
			"roundness": null,
			"seed": 221586053,
			"version": 1,
			"versionNonce": 1798497489,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "1  trắng-cam",
			"rawText": "1  trắng-cam",
			"originalText": "1  trắng-cam",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "sc4UxdJD",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "AoeaSYeU",
			"type": "text",
			"x": 1447.06,
			"y": -411.75,
			"width": 22.32,
			"height": 22.5,
			"angle": 0,
			"strokeColor": "#e03131",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"1LGKN9be"
			],
			"frameId": null,
			"index": "b0A",
			"roundness": null,
			"seed": 1653523812,
			"version": 1,
			"versionNonce": 861262991,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "TX",
			"rawText": "TX",
			"originalText": "TX",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "ENOjqnMD",
			"type": "rectangle",
			"x": 1489.06,
			"y": -377.5,
			"width": 197.48000000000002,
			"height": 30,
			"angle": 0,
			"strokeColor": "#f76707",
			"backgroundColor": "#ffa94d",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"1LGKN9be"
			],
			"frameId": null,
			"index": "b0B",
			"roundness": {
				"type": 3
			},
			"seed": 2029825822,
			"version": 1,
			"versionNonce": 718236661,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "0OmeHs4W"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "0OmeHs4W",
			"type": "text",
			"x": 1499.06,
			"y": -373.75,
			"width": 57.6,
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
				"1LGKN9be"
			],
			"frameId": null,
			"index": "b0C",
			"roundness": null,
			"seed": 430957864,
			"version": 1,
			"versionNonce": 393430146,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "2  cam",
			"rawText": "2  cam",
			"originalText": "2  cam",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "ENOjqnMD",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "d0Wpixpx",
			"type": "text",
			"x": 1447.06,
			"y": -373.75,
			"width": 22.32,
			"height": 22.5,
			"angle": 0,
			"strokeColor": "#e03131",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"1LGKN9be"
			],
			"frameId": null,
			"index": "b0D",
			"roundness": null,
			"seed": 44137888,
			"version": 1,
			"versionNonce": 927718808,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "TX",
			"rawText": "TX",
			"originalText": "TX",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "4r6bSr0p",
			"type": "rectangle",
			"x": 1489.06,
			"y": -339.5,
			"width": 197.48000000000002,
			"height": 30,
			"angle": 0,
			"strokeColor": "#2f9e44",
			"backgroundColor": "#d3f9d8",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"1LGKN9be"
			],
			"frameId": null,
			"index": "b0E",
			"roundness": {
				"type": 3
			},
			"seed": 1055165667,
			"version": 1,
			"versionNonce": 929225248,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "OPCWBRDF"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "OPCWBRDF",
			"type": "text",
			"x": 1499.06,
			"y": -335.75,
			"width": 143.64000000000001,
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
				"1LGKN9be"
			],
			"frameId": null,
			"index": "b0F",
			"roundness": null,
			"seed": 1370963497,
			"version": 1,
			"versionNonce": 784763485,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "3  trắng-xanh lá",
			"rawText": "3  trắng-xanh lá",
			"originalText": "3  trắng-xanh lá",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "4r6bSr0p",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "Ezf5FJtR",
			"type": "text",
			"x": 1447.06,
			"y": -335.75,
			"width": 22.32,
			"height": 22.5,
			"angle": 0,
			"strokeColor": "#2f9e44",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"1LGKN9be"
			],
			"frameId": null,
			"index": "b0G",
			"roundness": null,
			"seed": 912327969,
			"version": 1,
			"versionNonce": 1717813095,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "RX",
			"rawText": "RX",
			"originalText": "RX",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "RAJyu5BK",
			"type": "rectangle",
			"x": 1489.06,
			"y": -301.5,
			"width": 197.48000000000002,
			"height": 30,
			"angle": 0,
			"strokeColor": "#1971c2",
			"backgroundColor": "#74c0fc",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"1LGKN9be"
			],
			"frameId": null,
			"index": "b0H",
			"roundness": {
				"type": 3
			},
			"seed": 8851148,
			"version": 1,
			"versionNonce": 952938033,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "KvsYFJGu"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "KvsYFJGu",
			"type": "text",
			"x": 1499.06,
			"y": -297.75,
			"width": 118.08,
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
				"1LGKN9be"
			],
			"frameId": null,
			"index": "b0I",
			"roundness": null,
			"seed": 195599525,
			"version": 1,
			"versionNonce": 1026539308,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "4  xanh dương",
			"rawText": "4  xanh dương",
			"originalText": "4  xanh dương",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "RAJyu5BK",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "0w6HjwXm",
			"type": "rectangle",
			"x": 1489.06,
			"y": -263.5,
			"width": 197.48000000000002,
			"height": 30,
			"angle": 0,
			"strokeColor": "#1971c2",
			"backgroundColor": "#d0ebff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"1LGKN9be"
			],
			"frameId": null,
			"index": "b0J",
			"roundness": {
				"type": 3
			},
			"seed": 993891936,
			"version": 1,
			"versionNonce": 1304541775,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "wmctuUHt"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "wmctuUHt",
			"type": "text",
			"x": 1499.06,
			"y": -259.75,
			"width": 177.48000000000002,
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
				"1LGKN9be"
			],
			"frameId": null,
			"index": "b0K",
			"roundness": null,
			"seed": 284166310,
			"version": 1,
			"versionNonce": 580815910,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "5  trắng-xanh dương",
			"rawText": "5  trắng-xanh dương",
			"originalText": "5  trắng-xanh dương",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "0w6HjwXm",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "NLU09X0f",
			"type": "rectangle",
			"x": 1489.06,
			"y": -225.5,
			"width": 197.48000000000002,
			"height": 30,
			"angle": 0,
			"strokeColor": "#2f9e44",
			"backgroundColor": "#8ce99a",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"1LGKN9be"
			],
			"frameId": null,
			"index": "b0L",
			"roundness": {
				"type": 3
			},
			"seed": 410191261,
			"version": 1,
			"versionNonce": 462812999,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "R7n5Fdmu"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "R7n5Fdmu",
			"type": "text",
			"x": 1499.06,
			"y": -221.75,
			"width": 84.24000000000001,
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
				"1LGKN9be"
			],
			"frameId": null,
			"index": "b0M",
			"roundness": null,
			"seed": 139491138,
			"version": 1,
			"versionNonce": 1085825214,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "6  xanh lá",
			"rawText": "6  xanh lá",
			"originalText": "6  xanh lá",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "NLU09X0f",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "DmblocOK",
			"type": "text",
			"x": 1447.06,
			"y": -221.75,
			"width": 22.32,
			"height": 22.5,
			"angle": 0,
			"strokeColor": "#2f9e44",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"1LGKN9be"
			],
			"frameId": null,
			"index": "b0N",
			"roundness": null,
			"seed": 1041509968,
			"version": 1,
			"versionNonce": 424425539,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "RX",
			"rawText": "RX",
			"originalText": "RX",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "7BEKAT3T",
			"type": "rectangle",
			"x": 1489.06,
			"y": -187.5,
			"width": 197.48000000000002,
			"height": 30,
			"angle": 0,
			"strokeColor": "#8d5a3b",
			"backgroundColor": "#f1e4d8",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"1LGKN9be"
			],
			"frameId": null,
			"index": "b0O",
			"roundness": {
				"type": 3
			},
			"seed": 541854003,
			"version": 1,
			"versionNonce": 1063333251,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "ZA7oIzMc"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "ZA7oIzMc",
			"type": "text",
			"x": 1499.06,
			"y": -183.75,
			"width": 112.14,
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
				"1LGKN9be"
			],
			"frameId": null,
			"index": "b0P",
			"roundness": null,
			"seed": 1775175195,
			"version": 1,
			"versionNonce": 522334108,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "7  trắng-nâu",
			"rawText": "7  trắng-nâu",
			"originalText": "7  trắng-nâu",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "7BEKAT3T",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "YJzvItJ1",
			"type": "rectangle",
			"x": 1489.06,
			"y": -149.5,
			"width": 197.48000000000002,
			"height": 30,
			"angle": 0,
			"strokeColor": "#8d5a3b",
			"backgroundColor": "#c9a27e",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"1LGKN9be"
			],
			"frameId": null,
			"index": "b0Q",
			"roundness": {
				"type": 3
			},
			"seed": 2004497150,
			"version": 1,
			"versionNonce": 1071522746,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "O6bBlKu8"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "O6bBlKu8",
			"type": "text",
			"x": 1499.06,
			"y": -145.75,
			"width": 52.74,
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
				"1LGKN9be"
			],
			"frameId": null,
			"index": "b0R",
			"roundness": null,
			"seed": 831719545,
			"version": 1,
			"versionNonce": 1767540003,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "8  nâu",
			"rawText": "8  nâu",
			"originalText": "8  nâu",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "YJzvItJ1",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "Xx7gslTk",
			"type": "rectangle",
			"x": 1936.54,
			"y": -415.5,
			"width": 197.48000000000002,
			"height": 30,
			"angle": 0,
			"strokeColor": "#f76707",
			"backgroundColor": "#ffe8cc",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"1LGKN9be"
			],
			"frameId": null,
			"index": "b0S",
			"roundness": {
				"type": 3
			},
			"seed": 430956676,
			"version": 1,
			"versionNonce": 1124911054,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "3cmPtbx0"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "3cmPtbx0",
			"type": "text",
			"x": 1946.54,
			"y": -411.75,
			"width": 117.0,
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
				"1LGKN9be"
			],
			"frameId": null,
			"index": "b0T",
			"roundness": null,
			"seed": 912076763,
			"version": 1,
			"versionNonce": 250890531,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "1  trắng-cam",
			"rawText": "1  trắng-cam",
			"originalText": "1  trắng-cam",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "Xx7gslTk",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "c2FyLPvM",
			"type": "text",
			"x": 2144.02,
			"y": -411.75,
			"width": 22.32,
			"height": 22.5,
			"angle": 0,
			"strokeColor": "#2f9e44",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"1LGKN9be"
			],
			"frameId": null,
			"index": "b0U",
			"roundness": null,
			"seed": 1085068355,
			"version": 1,
			"versionNonce": 725285152,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "RX",
			"rawText": "RX",
			"originalText": "RX",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "r2Ka1YsH",
			"type": "rectangle",
			"x": 1936.54,
			"y": -377.5,
			"width": 197.48000000000002,
			"height": 30,
			"angle": 0,
			"strokeColor": "#f76707",
			"backgroundColor": "#ffa94d",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"1LGKN9be"
			],
			"frameId": null,
			"index": "b0V",
			"roundness": {
				"type": 3
			},
			"seed": 871196598,
			"version": 1,
			"versionNonce": 1040625220,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "XQf1pjwa"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "XQf1pjwa",
			"type": "text",
			"x": 1946.54,
			"y": -373.75,
			"width": 57.6,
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
				"1LGKN9be"
			],
			"frameId": null,
			"index": "b0W",
			"roundness": null,
			"seed": 2106218463,
			"version": 1,
			"versionNonce": 1493978078,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "2  cam",
			"rawText": "2  cam",
			"originalText": "2  cam",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "r2Ka1YsH",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "yrEGVkOP",
			"type": "text",
			"x": 2144.02,
			"y": -373.75,
			"width": 22.32,
			"height": 22.5,
			"angle": 0,
			"strokeColor": "#2f9e44",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"1LGKN9be"
			],
			"frameId": null,
			"index": "b0X",
			"roundness": null,
			"seed": 445091795,
			"version": 1,
			"versionNonce": 637787351,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "RX",
			"rawText": "RX",
			"originalText": "RX",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "krZeZsRm",
			"type": "rectangle",
			"x": 1936.54,
			"y": -339.5,
			"width": 197.48000000000002,
			"height": 30,
			"angle": 0,
			"strokeColor": "#2f9e44",
			"backgroundColor": "#d3f9d8",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"1LGKN9be"
			],
			"frameId": null,
			"index": "b0Y",
			"roundness": {
				"type": 3
			},
			"seed": 2089403956,
			"version": 1,
			"versionNonce": 477769925,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "rPmoE5TZ"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "rPmoE5TZ",
			"type": "text",
			"x": 1946.54,
			"y": -335.75,
			"width": 143.64000000000001,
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
				"1LGKN9be"
			],
			"frameId": null,
			"index": "b0Z",
			"roundness": null,
			"seed": 2059664980,
			"version": 1,
			"versionNonce": 113431649,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "3  trắng-xanh lá",
			"rawText": "3  trắng-xanh lá",
			"originalText": "3  trắng-xanh lá",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "krZeZsRm",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "liic8dCO",
			"type": "text",
			"x": 2144.02,
			"y": -335.75,
			"width": 22.32,
			"height": 22.5,
			"angle": 0,
			"strokeColor": "#e03131",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"1LGKN9be"
			],
			"frameId": null,
			"index": "b0a",
			"roundness": null,
			"seed": 2079516311,
			"version": 1,
			"versionNonce": 995454261,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "TX",
			"rawText": "TX",
			"originalText": "TX",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "DTZlJf0D",
			"type": "rectangle",
			"x": 1936.54,
			"y": -301.5,
			"width": 197.48000000000002,
			"height": 30,
			"angle": 0,
			"strokeColor": "#1971c2",
			"backgroundColor": "#74c0fc",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"1LGKN9be"
			],
			"frameId": null,
			"index": "b0b",
			"roundness": {
				"type": 3
			},
			"seed": 330684665,
			"version": 1,
			"versionNonce": 693465601,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "5aSqdWss"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "5aSqdWss",
			"type": "text",
			"x": 1946.54,
			"y": -297.75,
			"width": 118.08,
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
				"1LGKN9be"
			],
			"frameId": null,
			"index": "b0c",
			"roundness": null,
			"seed": 2083954099,
			"version": 1,
			"versionNonce": 332157871,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "4  xanh dương",
			"rawText": "4  xanh dương",
			"originalText": "4  xanh dương",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "DTZlJf0D",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "o12ftQyz",
			"type": "rectangle",
			"x": 1936.54,
			"y": -263.5,
			"width": 197.48000000000002,
			"height": 30,
			"angle": 0,
			"strokeColor": "#1971c2",
			"backgroundColor": "#d0ebff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"1LGKN9be"
			],
			"frameId": null,
			"index": "b0d",
			"roundness": {
				"type": 3
			},
			"seed": 1755643049,
			"version": 1,
			"versionNonce": 1134304934,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "LEvN7TbK"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "LEvN7TbK",
			"type": "text",
			"x": 1946.54,
			"y": -259.75,
			"width": 177.48000000000002,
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
				"1LGKN9be"
			],
			"frameId": null,
			"index": "b0e",
			"roundness": null,
			"seed": 1880923581,
			"version": 1,
			"versionNonce": 1983519506,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "5  trắng-xanh dương",
			"rawText": "5  trắng-xanh dương",
			"originalText": "5  trắng-xanh dương",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "o12ftQyz",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "gQcpobB2",
			"type": "rectangle",
			"x": 1936.54,
			"y": -225.5,
			"width": 197.48000000000002,
			"height": 30,
			"angle": 0,
			"strokeColor": "#2f9e44",
			"backgroundColor": "#8ce99a",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"1LGKN9be"
			],
			"frameId": null,
			"index": "b0f",
			"roundness": {
				"type": 3
			},
			"seed": 1358573618,
			"version": 1,
			"versionNonce": 387891682,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "atoaybhH"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "atoaybhH",
			"type": "text",
			"x": 1946.54,
			"y": -221.75,
			"width": 84.24000000000001,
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
				"1LGKN9be"
			],
			"frameId": null,
			"index": "b0g",
			"roundness": null,
			"seed": 278906315,
			"version": 1,
			"versionNonce": 662806541,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "6  xanh lá",
			"rawText": "6  xanh lá",
			"originalText": "6  xanh lá",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "gQcpobB2",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "bwJuQ5gK",
			"type": "text",
			"x": 2144.02,
			"y": -221.75,
			"width": 22.32,
			"height": 22.5,
			"angle": 0,
			"strokeColor": "#e03131",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"1LGKN9be"
			],
			"frameId": null,
			"index": "b0h",
			"roundness": null,
			"seed": 149189021,
			"version": 1,
			"versionNonce": 269600638,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "TX",
			"rawText": "TX",
			"originalText": "TX",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "OLS4GMtb",
			"type": "rectangle",
			"x": 1936.54,
			"y": -187.5,
			"width": 197.48000000000002,
			"height": 30,
			"angle": 0,
			"strokeColor": "#8d5a3b",
			"backgroundColor": "#f1e4d8",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"1LGKN9be"
			],
			"frameId": null,
			"index": "b0i",
			"roundness": {
				"type": 3
			},
			"seed": 648167363,
			"version": 1,
			"versionNonce": 1234790145,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "4FEzkQxY"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "4FEzkQxY",
			"type": "text",
			"x": 1946.54,
			"y": -183.75,
			"width": 112.14,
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
				"1LGKN9be"
			],
			"frameId": null,
			"index": "b0j",
			"roundness": null,
			"seed": 1162752247,
			"version": 1,
			"versionNonce": 1492674811,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "7  trắng-nâu",
			"rawText": "7  trắng-nâu",
			"originalText": "7  trắng-nâu",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "OLS4GMtb",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "TCguXPeG",
			"type": "rectangle",
			"x": 1936.54,
			"y": -149.5,
			"width": 197.48000000000002,
			"height": 30,
			"angle": 0,
			"strokeColor": "#8d5a3b",
			"backgroundColor": "#c9a27e",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"1LGKN9be"
			],
			"frameId": null,
			"index": "b0k",
			"roundness": {
				"type": 3
			},
			"seed": 552851027,
			"version": 1,
			"versionNonce": 1769261342,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "eKoNy5cQ"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "eKoNy5cQ",
			"type": "text",
			"x": 1946.54,
			"y": -145.75,
			"width": 52.74,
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
				"1LGKN9be"
			],
			"frameId": null,
			"index": "b0l",
			"roundness": null,
			"seed": 1762930186,
			"version": 1,
			"versionNonce": 674118941,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "8  nâu",
			"rawText": "8  nâu",
			"originalText": "8  nâu",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "TCguXPeG",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "yVsOYYDV",
			"type": "line",
			"x": 1686.54,
			"y": -400.5,
			"width": 250.0,
			"height": 0.0,
			"angle": 0,
			"strokeColor": "#f76707",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 3,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"1LGKN9be"
			],
			"frameId": null,
			"index": "b0m",
			"roundness": {
				"type": 2
			},
			"seed": 2106289737,
			"version": 1,
			"versionNonce": 1200084055,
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
					250.0,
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
			"id": "XRhovvuU",
			"type": "line",
			"x": 1686.54,
			"y": -362.5,
			"width": 250.0,
			"height": 0.0,
			"angle": 0,
			"strokeColor": "#f76707",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 3,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"1LGKN9be"
			],
			"frameId": null,
			"index": "b0n",
			"roundness": {
				"type": 2
			},
			"seed": 731321745,
			"version": 1,
			"versionNonce": 930565295,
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
					250.0,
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
			"id": "EwJSuBVK",
			"type": "line",
			"x": 1686.54,
			"y": -324.5,
			"width": 250.0,
			"height": 0.0,
			"angle": 0,
			"strokeColor": "#2f9e44",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 3,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"1LGKN9be"
			],
			"frameId": null,
			"index": "b0o",
			"roundness": {
				"type": 2
			},
			"seed": 528372254,
			"version": 1,
			"versionNonce": 47266603,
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
					250.0,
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
			"id": "YeZjCpQr",
			"type": "line",
			"x": 1686.54,
			"y": -286.5,
			"width": 250.0,
			"height": 0.0,
			"angle": 0,
			"strokeColor": "#1971c2",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 3,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"1LGKN9be"
			],
			"frameId": null,
			"index": "b0p",
			"roundness": {
				"type": 2
			},
			"seed": 1622414593,
			"version": 1,
			"versionNonce": 1118411392,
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
					250.0,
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
			"id": "10dkcxaP",
			"type": "line",
			"x": 1686.54,
			"y": -248.5,
			"width": 250.0,
			"height": 0.0,
			"angle": 0,
			"strokeColor": "#1971c2",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 3,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"1LGKN9be"
			],
			"frameId": null,
			"index": "b0q",
			"roundness": {
				"type": 2
			},
			"seed": 1913472030,
			"version": 1,
			"versionNonce": 1767905021,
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
					250.0,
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
			"id": "Aqg6hnb5",
			"type": "line",
			"x": 1686.54,
			"y": -210.5,
			"width": 250.0,
			"height": 0.0,
			"angle": 0,
			"strokeColor": "#2f9e44",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 3,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"1LGKN9be"
			],
			"frameId": null,
			"index": "b0r",
			"roundness": {
				"type": 2
			},
			"seed": 650183417,
			"version": 1,
			"versionNonce": 1741785065,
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
					250.0,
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
			"id": "KW8iMPqa",
			"type": "line",
			"x": 1686.54,
			"y": -172.5,
			"width": 250.0,
			"height": 0.0,
			"angle": 0,
			"strokeColor": "#8d5a3b",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 3,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"1LGKN9be"
			],
			"frameId": null,
			"index": "b0s",
			"roundness": {
				"type": 2
			},
			"seed": 814250324,
			"version": 1,
			"versionNonce": 1241885478,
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
					250.0,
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
			"id": "86nKISEg",
			"type": "line",
			"x": 1686.54,
			"y": -134.5,
			"width": 250.0,
			"height": 0.0,
			"angle": 0,
			"strokeColor": "#8d5a3b",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 3,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"1LGKN9be"
			],
			"frameId": null,
			"index": "b0t",
			"roundness": {
				"type": 2
			},
			"seed": 912854585,
			"version": 1,
			"versionNonce": 967500523,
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
					250.0,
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
			"id": "m2NyEN5q",
			"type": "text",
			"x": 1443.06,
			"y": -99.5,
			"width": 490.40000000000003,
			"height": 40.0,
			"angle": 0,
			"strokeColor": "#495057",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"1LGKN9be"
			],
			"frameId": null,
			"index": "b0u",
			"roundness": null,
			"seed": 928942880,
			"version": 1,
			"versionNonce": 1125648265,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "TX / RX theo 10BASE-T, 100BASE-T · pin 4, 5, 7, 8 không dùng\nNét liền = dây màu trơn · nét đứt = dây sọc trắng",
			"rawText": "TX / RX theo 10BASE-T, 100BASE-T · pin 4, 5, 7, 8 không dùng\nNét liền = dây màu trơn · nét đứt = dây sọc trắng",
			"originalText": "TX / RX theo 10BASE-T, 100BASE-T · pin 4, 5, 7, 8 không dùng\nNét liền = dây màu trơn · nét đứt = dây sọc trắng",
			"fontSize": 16,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "LVar1uFJ",
			"type": "rectangle",
			"x": 1421.06,
			"y": -7.5,
			"width": 624.0,
			"height": 103.0,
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
			"index": "b0v",
			"roundness": {
				"type": 3
			},
			"seed": 665824443,
			"version": 1,
			"versionNonce": 2138966370,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "Ged4GJDw"
				},
				{
					"id": "VFDIzi6z",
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
			"id": "Ged4GJDw",
			"type": "text",
			"x": 1441.06,
			"y": 6.5,
			"width": 584.0,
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
			"index": "b0w",
			"roundness": null,
			"seed": 671768784,
			"version": 1,
			"versionNonce": 1005910072,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Dùng khi nối 2 thiết bị KHÁC nhóm (MDI ↔ MDI-X):\n  PC–Switch · Router–Switch · Firewall–Switch\nHai đầu cùng chuẩn → dây nào ra pin nào thì vào đúng pin đó",
			"rawText": "Dùng khi nối 2 thiết bị KHÁC nhóm (MDI ↔ MDI-X):\n  PC–Switch · Router–Switch · Firewall–Switch\nHai đầu cùng chuẩn → dây nào ra pin nào thì vào đúng pin đó",
			"originalText": "Dùng khi nối 2 thiết bị KHÁC nhóm (MDI ↔ MDI-X):\n  PC–Switch · Router–Switch · Firewall–Switch\nHai đầu cùng chuẩn → dây nào ra pin nào thì vào đúng pin đó",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "LVar1uFJ",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "osUovYnd",
			"type": "rectangle",
			"x": -380.0,
			"y": -257.0,
			"width": 230.0,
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
			"index": "b0x",
			"roundness": {
				"type": 3
			},
			"seed": 1583166853,
			"version": 1,
			"versionNonce": 1929785892,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "ei5Zb5n6"
				},
				{
					"id": "UWvZO31h",
					"type": "arrow"
				},
				{
					"id": "FJg276LE",
					"type": "arrow"
				},
				{
					"id": "xU7I9Cfd",
					"type": "arrow"
				},
				{
					"id": "45nk6rpc",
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
			"id": "ei5Zb5n6",
			"type": "text",
			"x": -356.0,
			"y": -241.0,
			"width": 182.0,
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
			"index": "b0y",
			"roundness": null,
			"seed": 539037917,
			"version": 1,
			"versionNonce": 895953170,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "② Crossover",
			"rawText": "② Crossover",
			"originalText": "② Crossover",
			"fontSize": 28,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "osUovYnd",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "mIq71xgL",
			"type": "rectangle",
			"x": -1294.28,
			"y": -621.5,
			"width": 780.96,
			"height": 505.0,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"31m4lbDW"
			],
			"frameId": null,
			"index": "b0z",
			"roundness": {
				"type": 3
			},
			"seed": 1589863305,
			"version": 1,
			"versionNonce": 32497542,
			"isDeleted": false,
			"boundElements": [
				{
					"id": "FJg276LE",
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
			"id": "psY7JOcq",
			"type": "text",
			"x": -1272.28,
			"y": -599.5,
			"width": 470.36,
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
				"31m4lbDW"
			],
			"frameId": null,
			"index": "b10",
			"roundness": null,
			"seed": 1696805427,
			"version": 1,
			"versionNonce": 1640122945,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Crossover: T568B ↔ T568A (pin 1↔3, 2↔6)",
			"rawText": "Crossover: T568B ↔ T568A (pin 1↔3, 2↔6)",
			"originalText": "Crossover: T568B ↔ T568A (pin 1↔3, 2↔6)",
			"fontSize": 22,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "MMgLpL2J",
			"type": "text",
			"x": -1196.03,
			"y": -553.5,
			"width": 136.98,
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
				"31m4lbDW"
			],
			"frameId": null,
			"index": "b11",
			"roundness": null,
			"seed": 1361561152,
			"version": 1,
			"versionNonce": 1645539032,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Switch (MDI-X)\nđầu T568B",
			"rawText": "Switch (MDI-X)\nđầu T568B",
			"originalText": "Switch (MDI-X)\nđầu T568B",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "Q8ZGpSqp",
			"type": "text",
			"x": -748.55,
			"y": -553.5,
			"width": 136.98,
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
				"31m4lbDW"
			],
			"frameId": null,
			"index": "b12",
			"roundness": null,
			"seed": 638578637,
			"version": 1,
			"versionNonce": 893576989,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Switch (MDI-X)\nđầu T568A",
			"rawText": "Switch (MDI-X)\nđầu T568A",
			"originalText": "Switch (MDI-X)\nđầu T568A",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "1U7Mrfxm",
			"type": "rectangle",
			"x": -1226.28,
			"y": -494.5,
			"width": 197.48000000000002,
			"height": 30,
			"angle": 0,
			"strokeColor": "#f76707",
			"backgroundColor": "#ffe8cc",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"31m4lbDW"
			],
			"frameId": null,
			"index": "b13",
			"roundness": {
				"type": 3
			},
			"seed": 550350074,
			"version": 1,
			"versionNonce": 1568703876,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "5nMQxaE3"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "5nMQxaE3",
			"type": "text",
			"x": -1216.28,
			"y": -490.75,
			"width": 117.0,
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
				"31m4lbDW"
			],
			"frameId": null,
			"index": "b14",
			"roundness": null,
			"seed": 792342704,
			"version": 1,
			"versionNonce": 541840702,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "1  trắng-cam",
			"rawText": "1  trắng-cam",
			"originalText": "1  trắng-cam",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "1U7Mrfxm",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "ob1TmTsc",
			"type": "text",
			"x": -1268.28,
			"y": -490.75,
			"width": 22.32,
			"height": 22.5,
			"angle": 0,
			"strokeColor": "#2f9e44",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"31m4lbDW"
			],
			"frameId": null,
			"index": "b15",
			"roundness": null,
			"seed": 2128842033,
			"version": 1,
			"versionNonce": 2047252542,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "RX",
			"rawText": "RX",
			"originalText": "RX",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "GjqFcf9t",
			"type": "rectangle",
			"x": -1226.28,
			"y": -456.5,
			"width": 197.48000000000002,
			"height": 30,
			"angle": 0,
			"strokeColor": "#f76707",
			"backgroundColor": "#ffa94d",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"31m4lbDW"
			],
			"frameId": null,
			"index": "b16",
			"roundness": {
				"type": 3
			},
			"seed": 1647088656,
			"version": 1,
			"versionNonce": 2112735171,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "prF5AyRa"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "prF5AyRa",
			"type": "text",
			"x": -1216.28,
			"y": -452.75,
			"width": 57.6,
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
				"31m4lbDW"
			],
			"frameId": null,
			"index": "b17",
			"roundness": null,
			"seed": 271231966,
			"version": 1,
			"versionNonce": 943888976,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "2  cam",
			"rawText": "2  cam",
			"originalText": "2  cam",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "GjqFcf9t",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "92All9KO",
			"type": "text",
			"x": -1268.28,
			"y": -452.75,
			"width": 22.32,
			"height": 22.5,
			"angle": 0,
			"strokeColor": "#2f9e44",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"31m4lbDW"
			],
			"frameId": null,
			"index": "b18",
			"roundness": null,
			"seed": 1587034225,
			"version": 1,
			"versionNonce": 339206096,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "RX",
			"rawText": "RX",
			"originalText": "RX",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "yqwGUWJR",
			"type": "rectangle",
			"x": -1226.28,
			"y": -418.5,
			"width": 197.48000000000002,
			"height": 30,
			"angle": 0,
			"strokeColor": "#2f9e44",
			"backgroundColor": "#d3f9d8",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"31m4lbDW"
			],
			"frameId": null,
			"index": "b19",
			"roundness": {
				"type": 3
			},
			"seed": 2135854070,
			"version": 1,
			"versionNonce": 1319941744,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "sOIQsWCa"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "sOIQsWCa",
			"type": "text",
			"x": -1216.28,
			"y": -414.75,
			"width": 143.64000000000001,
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
				"31m4lbDW"
			],
			"frameId": null,
			"index": "b1A",
			"roundness": null,
			"seed": 1747752043,
			"version": 1,
			"versionNonce": 390589402,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "3  trắng-xanh lá",
			"rawText": "3  trắng-xanh lá",
			"originalText": "3  trắng-xanh lá",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "yqwGUWJR",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "wx50Cj0z",
			"type": "text",
			"x": -1268.28,
			"y": -414.75,
			"width": 22.32,
			"height": 22.5,
			"angle": 0,
			"strokeColor": "#e03131",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"31m4lbDW"
			],
			"frameId": null,
			"index": "b1B",
			"roundness": null,
			"seed": 1549607950,
			"version": 1,
			"versionNonce": 787142207,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "TX",
			"rawText": "TX",
			"originalText": "TX",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "6TT0rTBo",
			"type": "rectangle",
			"x": -1226.28,
			"y": -380.5,
			"width": 197.48000000000002,
			"height": 30,
			"angle": 0,
			"strokeColor": "#1971c2",
			"backgroundColor": "#74c0fc",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"31m4lbDW"
			],
			"frameId": null,
			"index": "b1C",
			"roundness": {
				"type": 3
			},
			"seed": 1449688048,
			"version": 1,
			"versionNonce": 268810623,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "uAz4T0PS"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "uAz4T0PS",
			"type": "text",
			"x": -1216.28,
			"y": -376.75,
			"width": 118.08,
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
				"31m4lbDW"
			],
			"frameId": null,
			"index": "b1D",
			"roundness": null,
			"seed": 101743934,
			"version": 1,
			"versionNonce": 1107073527,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "4  xanh dương",
			"rawText": "4  xanh dương",
			"originalText": "4  xanh dương",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "6TT0rTBo",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "KVVKyIlB",
			"type": "rectangle",
			"x": -1226.28,
			"y": -342.5,
			"width": 197.48000000000002,
			"height": 30,
			"angle": 0,
			"strokeColor": "#1971c2",
			"backgroundColor": "#d0ebff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"31m4lbDW"
			],
			"frameId": null,
			"index": "b1E",
			"roundness": {
				"type": 3
			},
			"seed": 630402673,
			"version": 1,
			"versionNonce": 857736246,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "RddiiGno"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "RddiiGno",
			"type": "text",
			"x": -1216.28,
			"y": -338.75,
			"width": 177.48000000000002,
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
				"31m4lbDW"
			],
			"frameId": null,
			"index": "b1F",
			"roundness": null,
			"seed": 1486965737,
			"version": 1,
			"versionNonce": 572142275,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "5  trắng-xanh dương",
			"rawText": "5  trắng-xanh dương",
			"originalText": "5  trắng-xanh dương",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "KVVKyIlB",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "hHgwh7E2",
			"type": "rectangle",
			"x": -1226.28,
			"y": -304.5,
			"width": 197.48000000000002,
			"height": 30,
			"angle": 0,
			"strokeColor": "#2f9e44",
			"backgroundColor": "#8ce99a",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"31m4lbDW"
			],
			"frameId": null,
			"index": "b1G",
			"roundness": {
				"type": 3
			},
			"seed": 597999943,
			"version": 1,
			"versionNonce": 327788901,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "oAVxEwRF"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "oAVxEwRF",
			"type": "text",
			"x": -1216.28,
			"y": -300.75,
			"width": 84.24000000000001,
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
				"31m4lbDW"
			],
			"frameId": null,
			"index": "b1H",
			"roundness": null,
			"seed": 1797041751,
			"version": 1,
			"versionNonce": 3011937,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "6  xanh lá",
			"rawText": "6  xanh lá",
			"originalText": "6  xanh lá",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "hHgwh7E2",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "uJefxg1Z",
			"type": "text",
			"x": -1268.28,
			"y": -300.75,
			"width": 22.32,
			"height": 22.5,
			"angle": 0,
			"strokeColor": "#e03131",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"31m4lbDW"
			],
			"frameId": null,
			"index": "b1I",
			"roundness": null,
			"seed": 620709074,
			"version": 1,
			"versionNonce": 212236808,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "TX",
			"rawText": "TX",
			"originalText": "TX",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "aCZ4Axfk",
			"type": "rectangle",
			"x": -1226.28,
			"y": -266.5,
			"width": 197.48000000000002,
			"height": 30,
			"angle": 0,
			"strokeColor": "#8d5a3b",
			"backgroundColor": "#f1e4d8",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"31m4lbDW"
			],
			"frameId": null,
			"index": "b1J",
			"roundness": {
				"type": 3
			},
			"seed": 1062467768,
			"version": 1,
			"versionNonce": 1965868889,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "Pt5fQPpE"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "Pt5fQPpE",
			"type": "text",
			"x": -1216.28,
			"y": -262.75,
			"width": 112.14,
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
				"31m4lbDW"
			],
			"frameId": null,
			"index": "b1K",
			"roundness": null,
			"seed": 1638081514,
			"version": 1,
			"versionNonce": 2055540610,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "7  trắng-nâu",
			"rawText": "7  trắng-nâu",
			"originalText": "7  trắng-nâu",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "aCZ4Axfk",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "pyobFmic",
			"type": "rectangle",
			"x": -1226.28,
			"y": -228.5,
			"width": 197.48000000000002,
			"height": 30,
			"angle": 0,
			"strokeColor": "#8d5a3b",
			"backgroundColor": "#c9a27e",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"31m4lbDW"
			],
			"frameId": null,
			"index": "b1L",
			"roundness": {
				"type": 3
			},
			"seed": 579046773,
			"version": 1,
			"versionNonce": 241104151,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "GdscBhuj"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "GdscBhuj",
			"type": "text",
			"x": -1216.28,
			"y": -224.75,
			"width": 52.74,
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
				"31m4lbDW"
			],
			"frameId": null,
			"index": "b1M",
			"roundness": null,
			"seed": 402402491,
			"version": 1,
			"versionNonce": 797479261,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "8  nâu",
			"rawText": "8  nâu",
			"originalText": "8  nâu",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "pyobFmic",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "zwhJAReM",
			"type": "rectangle",
			"x": -778.8,
			"y": -494.5,
			"width": 197.48000000000002,
			"height": 30,
			"angle": 0,
			"strokeColor": "#2f9e44",
			"backgroundColor": "#d3f9d8",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"31m4lbDW"
			],
			"frameId": null,
			"index": "b1N",
			"roundness": {
				"type": 3
			},
			"seed": 736057514,
			"version": 1,
			"versionNonce": 921829741,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "83mBRK5P"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "83mBRK5P",
			"type": "text",
			"x": -768.8,
			"y": -490.75,
			"width": 143.64000000000001,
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
				"31m4lbDW"
			],
			"frameId": null,
			"index": "b1O",
			"roundness": null,
			"seed": 86712854,
			"version": 1,
			"versionNonce": 1653122399,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "1  trắng-xanh lá",
			"rawText": "1  trắng-xanh lá",
			"originalText": "1  trắng-xanh lá",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "zwhJAReM",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "xFSs25g3",
			"type": "text",
			"x": -571.3199999999999,
			"y": -490.75,
			"width": 22.32,
			"height": 22.5,
			"angle": 0,
			"strokeColor": "#2f9e44",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"31m4lbDW"
			],
			"frameId": null,
			"index": "b1P",
			"roundness": null,
			"seed": 329209932,
			"version": 1,
			"versionNonce": 1046953347,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "RX",
			"rawText": "RX",
			"originalText": "RX",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "m25ECrug",
			"type": "rectangle",
			"x": -778.8,
			"y": -456.5,
			"width": 197.48000000000002,
			"height": 30,
			"angle": 0,
			"strokeColor": "#2f9e44",
			"backgroundColor": "#8ce99a",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"31m4lbDW"
			],
			"frameId": null,
			"index": "b1Q",
			"roundness": {
				"type": 3
			},
			"seed": 97286793,
			"version": 1,
			"versionNonce": 1709781139,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "q8YYUt3p"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "q8YYUt3p",
			"type": "text",
			"x": -768.8,
			"y": -452.75,
			"width": 84.24000000000001,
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
				"31m4lbDW"
			],
			"frameId": null,
			"index": "b1R",
			"roundness": null,
			"seed": 462690952,
			"version": 1,
			"versionNonce": 1290542973,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "2  xanh lá",
			"rawText": "2  xanh lá",
			"originalText": "2  xanh lá",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "m25ECrug",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "WdKNHpZh",
			"type": "text",
			"x": -571.3199999999999,
			"y": -452.75,
			"width": 22.32,
			"height": 22.5,
			"angle": 0,
			"strokeColor": "#2f9e44",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"31m4lbDW"
			],
			"frameId": null,
			"index": "b1S",
			"roundness": null,
			"seed": 189446562,
			"version": 1,
			"versionNonce": 677345973,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "RX",
			"rawText": "RX",
			"originalText": "RX",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "NIqwpJ7D",
			"type": "rectangle",
			"x": -778.8,
			"y": -418.5,
			"width": 197.48000000000002,
			"height": 30,
			"angle": 0,
			"strokeColor": "#f76707",
			"backgroundColor": "#ffe8cc",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"31m4lbDW"
			],
			"frameId": null,
			"index": "b1T",
			"roundness": {
				"type": 3
			},
			"seed": 653627980,
			"version": 1,
			"versionNonce": 302820718,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "RG0aQ3x1"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "RG0aQ3x1",
			"type": "text",
			"x": -768.8,
			"y": -414.75,
			"width": 117.0,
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
				"31m4lbDW"
			],
			"frameId": null,
			"index": "b1U",
			"roundness": null,
			"seed": 523747029,
			"version": 1,
			"versionNonce": 1914877626,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "3  trắng-cam",
			"rawText": "3  trắng-cam",
			"originalText": "3  trắng-cam",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "NIqwpJ7D",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "jBdeMGSb",
			"type": "text",
			"x": -571.3199999999999,
			"y": -414.75,
			"width": 22.32,
			"height": 22.5,
			"angle": 0,
			"strokeColor": "#e03131",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"31m4lbDW"
			],
			"frameId": null,
			"index": "b1V",
			"roundness": null,
			"seed": 1586442799,
			"version": 1,
			"versionNonce": 178192028,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "TX",
			"rawText": "TX",
			"originalText": "TX",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "wbZzoYfe",
			"type": "rectangle",
			"x": -778.8,
			"y": -380.5,
			"width": 197.48000000000002,
			"height": 30,
			"angle": 0,
			"strokeColor": "#1971c2",
			"backgroundColor": "#74c0fc",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"31m4lbDW"
			],
			"frameId": null,
			"index": "b1W",
			"roundness": {
				"type": 3
			},
			"seed": 2031145873,
			"version": 1,
			"versionNonce": 953979282,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "6dQcS2hj"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "6dQcS2hj",
			"type": "text",
			"x": -768.8,
			"y": -376.75,
			"width": 118.08,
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
				"31m4lbDW"
			],
			"frameId": null,
			"index": "b1X",
			"roundness": null,
			"seed": 1565871863,
			"version": 1,
			"versionNonce": 1991102458,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "4  xanh dương",
			"rawText": "4  xanh dương",
			"originalText": "4  xanh dương",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "wbZzoYfe",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "5neHgL2d",
			"type": "rectangle",
			"x": -778.8,
			"y": -342.5,
			"width": 197.48000000000002,
			"height": 30,
			"angle": 0,
			"strokeColor": "#1971c2",
			"backgroundColor": "#d0ebff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"31m4lbDW"
			],
			"frameId": null,
			"index": "b1Y",
			"roundness": {
				"type": 3
			},
			"seed": 790168965,
			"version": 1,
			"versionNonce": 1024051955,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "q8A5vlsK"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "q8A5vlsK",
			"type": "text",
			"x": -768.8,
			"y": -338.75,
			"width": 177.48000000000002,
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
				"31m4lbDW"
			],
			"frameId": null,
			"index": "b1Z",
			"roundness": null,
			"seed": 469604188,
			"version": 1,
			"versionNonce": 1520863356,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "5  trắng-xanh dương",
			"rawText": "5  trắng-xanh dương",
			"originalText": "5  trắng-xanh dương",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "5neHgL2d",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "5ddK1VZS",
			"type": "rectangle",
			"x": -778.8,
			"y": -304.5,
			"width": 197.48000000000002,
			"height": 30,
			"angle": 0,
			"strokeColor": "#f76707",
			"backgroundColor": "#ffa94d",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"31m4lbDW"
			],
			"frameId": null,
			"index": "b1a",
			"roundness": {
				"type": 3
			},
			"seed": 1189550863,
			"version": 1,
			"versionNonce": 519081352,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "FesNe8OK"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "FesNe8OK",
			"type": "text",
			"x": -768.8,
			"y": -300.75,
			"width": 57.6,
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
				"31m4lbDW"
			],
			"frameId": null,
			"index": "b1b",
			"roundness": null,
			"seed": 399369435,
			"version": 1,
			"versionNonce": 1575234331,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "6  cam",
			"rawText": "6  cam",
			"originalText": "6  cam",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "5ddK1VZS",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "HTOfW4cy",
			"type": "text",
			"x": -571.3199999999999,
			"y": -300.75,
			"width": 22.32,
			"height": 22.5,
			"angle": 0,
			"strokeColor": "#e03131",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"31m4lbDW"
			],
			"frameId": null,
			"index": "b1c",
			"roundness": null,
			"seed": 1667611899,
			"version": 1,
			"versionNonce": 1616742461,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "TX",
			"rawText": "TX",
			"originalText": "TX",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "uXynyK9K",
			"type": "rectangle",
			"x": -778.8,
			"y": -266.5,
			"width": 197.48000000000002,
			"height": 30,
			"angle": 0,
			"strokeColor": "#8d5a3b",
			"backgroundColor": "#f1e4d8",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"31m4lbDW"
			],
			"frameId": null,
			"index": "b1d",
			"roundness": {
				"type": 3
			},
			"seed": 619402036,
			"version": 1,
			"versionNonce": 1536716267,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "sgaeZpKt"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "sgaeZpKt",
			"type": "text",
			"x": -768.8,
			"y": -262.75,
			"width": 112.14,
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
				"31m4lbDW"
			],
			"frameId": null,
			"index": "b1e",
			"roundness": null,
			"seed": 1764022739,
			"version": 1,
			"versionNonce": 2141283911,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "7  trắng-nâu",
			"rawText": "7  trắng-nâu",
			"originalText": "7  trắng-nâu",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "uXynyK9K",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "VCsiY14x",
			"type": "rectangle",
			"x": -778.8,
			"y": -228.5,
			"width": 197.48000000000002,
			"height": 30,
			"angle": 0,
			"strokeColor": "#8d5a3b",
			"backgroundColor": "#c9a27e",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"31m4lbDW"
			],
			"frameId": null,
			"index": "b1f",
			"roundness": {
				"type": 3
			},
			"seed": 1257210302,
			"version": 1,
			"versionNonce": 1059903445,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "e732Imrn"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "e732Imrn",
			"type": "text",
			"x": -768.8,
			"y": -224.75,
			"width": 52.74,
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
				"31m4lbDW"
			],
			"frameId": null,
			"index": "b1g",
			"roundness": null,
			"seed": 2129885036,
			"version": 1,
			"versionNonce": 1627580597,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "8  nâu",
			"rawText": "8  nâu",
			"originalText": "8  nâu",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "VCsiY14x",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "W0zEBBt3",
			"type": "line",
			"x": -1028.8,
			"y": -479.5,
			"width": 250.0,
			"height": 76.0,
			"angle": 0,
			"strokeColor": "#f76707",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 3,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"31m4lbDW"
			],
			"frameId": null,
			"index": "b1h",
			"roundness": {
				"type": 2
			},
			"seed": 518920359,
			"version": 1,
			"versionNonce": 106209254,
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
					250.0,
					76.0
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
			"id": "zn0MrYIi",
			"type": "line",
			"x": -1028.8,
			"y": -441.5,
			"width": 250.0,
			"height": 152.0,
			"angle": 0,
			"strokeColor": "#f76707",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 3,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"31m4lbDW"
			],
			"frameId": null,
			"index": "b1i",
			"roundness": {
				"type": 2
			},
			"seed": 2079913103,
			"version": 1,
			"versionNonce": 394821304,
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
					250.0,
					152.0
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
			"id": "9qhyjd3w",
			"type": "line",
			"x": -1028.8,
			"y": -403.5,
			"width": 250.0,
			"height": 76.0,
			"angle": 0,
			"strokeColor": "#2f9e44",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 3,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"31m4lbDW"
			],
			"frameId": null,
			"index": "b1j",
			"roundness": {
				"type": 2
			},
			"seed": 1385381069,
			"version": 1,
			"versionNonce": 414572834,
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
					250.0,
					-76.0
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
			"id": "xCkx99CB",
			"type": "line",
			"x": -1028.8,
			"y": -365.5,
			"width": 250.0,
			"height": 0.0,
			"angle": 0,
			"strokeColor": "#1971c2",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 3,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"31m4lbDW"
			],
			"frameId": null,
			"index": "b1k",
			"roundness": {
				"type": 2
			},
			"seed": 1733068243,
			"version": 1,
			"versionNonce": 1943653202,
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
					250.0,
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
			"id": "EtMlc5jb",
			"type": "line",
			"x": -1028.8,
			"y": -327.5,
			"width": 250.0,
			"height": 0.0,
			"angle": 0,
			"strokeColor": "#1971c2",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 3,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"31m4lbDW"
			],
			"frameId": null,
			"index": "b1l",
			"roundness": {
				"type": 2
			},
			"seed": 1875968999,
			"version": 1,
			"versionNonce": 1616110382,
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
					250.0,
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
			"id": "9qa0aiPO",
			"type": "line",
			"x": -1028.8,
			"y": -289.5,
			"width": 250.0,
			"height": 152.0,
			"angle": 0,
			"strokeColor": "#2f9e44",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 3,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"31m4lbDW"
			],
			"frameId": null,
			"index": "b1m",
			"roundness": {
				"type": 2
			},
			"seed": 1724485460,
			"version": 1,
			"versionNonce": 154444716,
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
					250.0,
					-152.0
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
			"id": "SdXn2P4I",
			"type": "line",
			"x": -1028.8,
			"y": -251.5,
			"width": 250.0,
			"height": 0.0,
			"angle": 0,
			"strokeColor": "#8d5a3b",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 3,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"31m4lbDW"
			],
			"frameId": null,
			"index": "b1n",
			"roundness": {
				"type": 2
			},
			"seed": 95133909,
			"version": 1,
			"versionNonce": 74515660,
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
					250.0,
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
			"id": "ASs0lUVo",
			"type": "line",
			"x": -1028.8,
			"y": -213.5,
			"width": 250.0,
			"height": 0.0,
			"angle": 0,
			"strokeColor": "#8d5a3b",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 3,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"31m4lbDW"
			],
			"frameId": null,
			"index": "b1o",
			"roundness": {
				"type": 2
			},
			"seed": 337043420,
			"version": 1,
			"versionNonce": 415359368,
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
					250.0,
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
			"id": "yiyFUgMQ",
			"type": "text",
			"x": -1272.28,
			"y": -178.5,
			"width": 490.40000000000003,
			"height": 40.0,
			"angle": 0,
			"strokeColor": "#495057",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"31m4lbDW"
			],
			"frameId": null,
			"index": "b1p",
			"roundness": null,
			"seed": 1251040262,
			"version": 1,
			"versionNonce": 170962952,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "TX / RX theo 10BASE-T, 100BASE-T · pin 4, 5, 7, 8 không dùng\nNét liền = dây màu trơn · nét đứt = dây sọc trắng",
			"rawText": "TX / RX theo 10BASE-T, 100BASE-T · pin 4, 5, 7, 8 không dùng\nNét liền = dây màu trơn · nét đứt = dây sọc trắng",
			"originalText": "TX / RX theo 10BASE-T, 100BASE-T · pin 4, 5, 7, 8 không dùng\nNét liền = dây màu trơn · nét đứt = dây sọc trắng",
			"fontSize": 16,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "zT3zkR22",
			"type": "rectangle",
			"x": -1186.12,
			"y": -86.5,
			"width": 672.8,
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
			"index": "b1q",
			"roundness": {
				"type": 3
			},
			"seed": 1166152449,
			"version": 1,
			"versionNonce": 1268529400,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "QDvZYlQ4"
				},
				{
					"id": "xU7I9Cfd",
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
			"id": "QDvZYlQ4",
			"type": "text",
			"x": -1166.12,
			"y": -72.5,
			"width": 632.8,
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
			"index": "b1r",
			"roundness": null,
			"seed": 462132331,
			"version": 1,
			"versionNonce": 1686430266,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Dùng khi nối 2 thiết bị CÙNG nhóm:\n  Switch–Switch · Router–Router · PC–PC · Router–PC\nMột đầu T568B, một đầu T568A → đổi chỗ cặp cam ↔ cặp xanh lá\n  → TX bên này rơi đúng vào RX bên kia",
			"rawText": "Dùng khi nối 2 thiết bị CÙNG nhóm:\n  Switch–Switch · Router–Router · PC–PC · Router–PC\nMột đầu T568B, một đầu T568A → đổi chỗ cặp cam ↔ cặp xanh lá\n  → TX bên này rơi đúng vào RX bên kia",
			"originalText": "Dùng khi nối 2 thiết bị CÙNG nhóm:\n  Switch–Switch · Router–Router · PC–PC · Router–PC\nMột đầu T568B, một đầu T568A → đổi chỗ cặp cam ↔ cặp xanh lá\n  → TX bên này rơi đúng vào RX bên kia",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "zT3zkR22",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "P7h8Xape",
			"type": "rectangle",
			"x": -1230.7199999999998,
			"y": 71.5,
			"width": 717.4,
			"height": 103.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffc9c9",
			"fillStyle": "solid",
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
			"seed": 1827308252,
			"version": 1,
			"versionNonce": 305304949,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "5pl4Elo7"
				},
				{
					"id": "45nk6rpc",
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
			"id": "5pl4Elo7",
			"type": "text",
			"x": -1210.7199999999998,
			"y": 85.5,
			"width": 677.4,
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
			"index": "b1t",
			"roundness": null,
			"seed": 1273760995,
			"version": 1,
			"versionNonce": 1446015830,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "⭐ Router–PC cũng là crossover: cả 2 đều MDI, cùng gửi trên pin 1, 2\n⭐ Gigabit crossover (1000BASE-T) đổi thêm 4↔7, 5↔8\n    (cặp xanh dương ↔ cặp nâu) vì Gigabit dùng cả 4 cặp",
			"rawText": "⭐ Router–PC cũng là crossover: cả 2 đều MDI, cùng gửi trên pin 1, 2\n⭐ Gigabit crossover (1000BASE-T) đổi thêm 4↔7, 5↔8\n    (cặp xanh dương ↔ cặp nâu) vì Gigabit dùng cả 4 cặp",
			"originalText": "⭐ Router–PC cũng là crossover: cả 2 đều MDI, cùng gửi trên pin 1, 2\n⭐ Gigabit crossover (1000BASE-T) đổi thêm 4↔7, 5↔8\n    (cặp xanh dương ↔ cặp nâu) vì Gigabit dùng cả 4 cặp",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "P7h8Xape",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "tW4S03h4",
			"type": "rectangle",
			"x": 989.7,
			"y": 424.5,
			"width": 252.68,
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
			"index": "b1u",
			"roundness": {
				"type": 3
			},
			"seed": 260556860,
			"version": 1,
			"versionNonce": 37896107,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "ZtO11LFj"
				},
				{
					"id": "UDFEMcjf",
					"type": "arrow"
				},
				{
					"id": "j0juaK9r",
					"type": "arrow"
				},
				{
					"id": "8sqo9fog",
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
			"id": "ZtO11LFj",
			"type": "text",
			"x": 1013.7,
			"y": 440.5,
			"width": 204.68,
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
			"index": "b1v",
			"roundness": null,
			"seed": 2027279328,
			"version": 1,
			"versionNonce": 248027625,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "③ Auto MDI-X",
			"rawText": "③ Auto MDI-X",
			"originalText": "③ Auto MDI-X",
			"fontSize": 28,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "tW4S03h4",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "NhBMjFfg",
			"type": "rectangle",
			"x": 1421.06,
			"y": 327.5,
			"width": 704.6,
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
			"index": "b1w",
			"roundness": {
				"type": 3
			},
			"seed": 1507105258,
			"version": 1,
			"versionNonce": 1387556578,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "PvHHspEV"
				},
				{
					"id": "j0juaK9r",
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
			"id": "PvHHspEV",
			"type": "text",
			"x": 1441.06,
			"y": 341.5,
			"width": 664.6,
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
			"index": "b1x",
			"roundness": null,
			"seed": 1633291156,
			"version": 1,
			"versionNonce": 689662982,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Auto MDI-X: cổng tự phát hiện đầu bên kia đang gửi trên pin nào\n  rồi tự đổi TX/RX của mình cho khớp\n  → thiết bị hiện đại: cắm straight-through hay crossover đều chạy\n  → thực tế ngày nay hầu như chỉ dùng cáp straight-through",
			"rawText": "Auto MDI-X: cổng tự phát hiện đầu bên kia đang gửi trên pin nào\n  rồi tự đổi TX/RX của mình cho khớp\n  → thiết bị hiện đại: cắm straight-through hay crossover đều chạy\n  → thực tế ngày nay hầu như chỉ dùng cáp straight-through",
			"originalText": "Auto MDI-X: cổng tự phát hiện đầu bên kia đang gửi trên pin nào\n  rồi tự đổi TX/RX của mình cho khớp\n  → thiết bị hiện đại: cắm straight-through hay crossover đều chạy\n  → thực tế ngày nay hầu như chỉ dùng cáp straight-through",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "NhBMjFfg",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "oyVXfGHu",
			"type": "rectangle",
			"x": 1421.06,
			"y": 485.5,
			"width": 660.2,
			"height": 103.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffc9c9",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b1y",
			"roundness": {
				"type": 3
			},
			"seed": 1484905913,
			"version": 1,
			"versionNonce": 687031237,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "FKeWGyU3"
				},
				{
					"id": "8sqo9fog",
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
			"id": "FKeWGyU3",
			"type": "text",
			"x": 1441.06,
			"y": 499.5,
			"width": 620.2,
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
			"index": "b1z",
			"roundness": null,
			"seed": 173312914,
			"version": 1,
			"versionNonce": 1839322862,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "⭐ Đề hỏi \"nối X với Y dùng cáp gì?\" → vẫn trả lời theo quy tắc:\n    khác nhóm = straight-through · cùng nhóm = crossover\n    (đừng chọn \"cáp nào cũng được\")",
			"rawText": "⭐ Đề hỏi \"nối X với Y dùng cáp gì?\" → vẫn trả lời theo quy tắc:\n    khác nhóm = straight-through · cùng nhóm = crossover\n    (đừng chọn \"cáp nào cũng được\")",
			"originalText": "⭐ Đề hỏi \"nối X với Y dùng cáp gì?\" → vẫn trả lời theo quy tắc:\n    khác nhóm = straight-through · cùng nhóm = crossover\n    (đừng chọn \"cáp nào cũng được\")",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "oyVXfGHu",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "MZ7QJl3Q",
			"type": "rectangle",
			"x": -413.32,
			"y": 424.5,
			"width": 263.32,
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
			"index": "b20",
			"roundness": {
				"type": 3
			},
			"seed": 1009330181,
			"version": 1,
			"versionNonce": 1936376612,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "CGOe1rEv"
				},
				{
					"id": "2cBV1jJ2",
					"type": "arrow"
				},
				{
					"id": "JPseXC19",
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
			"id": "CGOe1rEv",
			"type": "text",
			"x": -389.32,
			"y": 440.5,
			"width": 215.32,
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
			"index": "b21",
			"roundness": null,
			"seed": 1979185003,
			"version": 1,
			"versionNonce": 2122912149,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "④ UTP vs Fiber",
			"rawText": "④ UTP vs Fiber",
			"originalText": "④ UTP vs Fiber",
			"fontSize": 28,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "MZ7QJl3Q",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "yQpBrdJT",
			"type": "rectangle",
			"x": -1366.32,
			"y": 294.5,
			"width": 853.0,
			"height": 327.0,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"OzdPBi2Y"
			],
			"frameId": null,
			"index": "b22",
			"roundness": {
				"type": 3
			},
			"seed": 802286290,
			"version": 1,
			"versionNonce": 1368964346,
			"isDeleted": false,
			"boundElements": [
				{
					"id": "JPseXC19",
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
			"id": "vRCuJB99",
			"type": "rectangle",
			"x": -1350.32,
			"y": 310.5,
			"width": 148.0,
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
				"OzdPBi2Y"
			],
			"frameId": null,
			"index": "b23",
			"roundness": {
				"type": 3
			},
			"seed": 1759776624,
			"version": 1,
			"versionNonce": 666369381,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "WxPufiti"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "WxPufiti",
			"type": "text",
			"x": -1316.52,
			"y": 320.5,
			"width": 80.4,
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
				"OzdPBi2Y"
			],
			"frameId": null,
			"index": "b24",
			"roundness": null,
			"seed": 861173833,
			"version": 1,
			"versionNonce": 999900345,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Tiêu chí",
			"rawText": "Tiêu chí",
			"originalText": "Tiêu chí",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "vRCuJB99",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "BqQwh9u3",
			"type": "rectangle",
			"x": -1202.32,
			"y": 310.5,
			"width": 335.4,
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
				"OzdPBi2Y"
			],
			"frameId": null,
			"index": "b25",
			"roundness": {
				"type": 3
			},
			"seed": 1788200195,
			"version": 1,
			"versionNonce": 2039218918,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "kVo7ijfR"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "kVo7ijfR",
			"type": "text",
			"x": -1104.7199999999998,
			"y": 320.5,
			"width": 140.2,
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
				"OzdPBi2Y"
			],
			"frameId": null,
			"index": "b26",
			"roundness": null,
			"seed": 780860736,
			"version": 1,
			"versionNonce": 1808065318,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "UTP (cáp đồng)",
			"rawText": "UTP (cáp đồng)",
			"originalText": "UTP (cáp đồng)",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "BqQwh9u3",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "kfIO827E",
			"type": "rectangle",
			"x": -866.92,
			"y": 310.5,
			"width": 337.6,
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
				"OzdPBi2Y"
			],
			"frameId": null,
			"index": "b27",
			"roundness": {
				"type": 3
			},
			"seed": 1964119845,
			"version": 1,
			"versionNonce": 1431507100,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "aqphacj8"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "aqphacj8",
			"type": "text",
			"x": -781.02,
			"y": 320.5,
			"width": 165.8,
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
				"OzdPBi2Y"
			],
			"frameId": null,
			"index": "b28",
			"roundness": null,
			"seed": 1491098449,
			"version": 1,
			"versionNonce": 373574556,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Fiber (cáp quang)",
			"rawText": "Fiber (cáp quang)",
			"originalText": "Fiber (cáp quang)",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "kfIO827E",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "Q3RpDclR",
			"type": "rectangle",
			"x": -1350.32,
			"y": 355.5,
			"width": 148.0,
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
				"OzdPBi2Y"
			],
			"frameId": null,
			"index": "b29",
			"roundness": {
				"type": 3
			},
			"seed": 1047366057,
			"version": 1,
			"versionNonce": 2036149553,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "thETBmdv"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "thETBmdv",
			"type": "text",
			"x": -1291.22,
			"y": 365.5,
			"width": 29.8,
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
				"OzdPBi2Y"
			],
			"frameId": null,
			"index": "b2A",
			"roundness": null,
			"seed": 31646878,
			"version": 1,
			"versionNonce": 500187327,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Giá",
			"rawText": "Giá",
			"originalText": "Giá",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "Q3RpDclR",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "gnuzhKv5",
			"type": "rectangle",
			"x": -1202.32,
			"y": 355.5,
			"width": 335.4,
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
				"OzdPBi2Y"
			],
			"frameId": null,
			"index": "b2B",
			"roundness": {
				"type": 3
			},
			"seed": 1363590368,
			"version": 1,
			"versionNonce": 1310126011,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "IghEXY5z"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "IghEXY5z",
			"type": "text",
			"x": -1066.12,
			"y": 365.5,
			"width": 63.0,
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
				"OzdPBi2Y"
			],
			"frameId": null,
			"index": "b2C",
			"roundness": null,
			"seed": 1190301777,
			"version": 1,
			"versionNonce": 379094856,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Rẻ hơn",
			"rawText": "Rẻ hơn",
			"originalText": "Rẻ hơn",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "gnuzhKv5",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "dyWoW6U9",
			"type": "rectangle",
			"x": -866.92,
			"y": 355.5,
			"width": 337.6,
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
				"OzdPBi2Y"
			],
			"frameId": null,
			"index": "b2D",
			"roundness": {
				"type": 3
			},
			"seed": 892430743,
			"version": 1,
			"versionNonce": 576989144,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "9VHkRelm"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "9VHkRelm",
			"type": "text",
			"x": -735.1199999999999,
			"y": 365.5,
			"width": 74.0,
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
				"OzdPBi2Y"
			],
			"frameId": null,
			"index": "b2E",
			"roundness": null,
			"seed": 1851702510,
			"version": 1,
			"versionNonce": 524046974,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Đắt hơn",
			"rawText": "Đắt hơn",
			"originalText": "Đắt hơn",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "dyWoW6U9",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "tr1nrb89",
			"type": "rectangle",
			"x": -1350.32,
			"y": 400.5,
			"width": 148.0,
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
				"OzdPBi2Y"
			],
			"frameId": null,
			"index": "b2F",
			"roundness": {
				"type": 3
			},
			"seed": 648182738,
			"version": 1,
			"versionNonce": 297247447,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "BGsHx4M9"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "BGsHx4M9",
			"type": "text",
			"x": -1335.32,
			"y": 410.5,
			"width": 118.0,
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
				"OzdPBi2Y"
			],
			"frameId": null,
			"index": "b2G",
			"roundness": null,
			"seed": 1308472828,
			"version": 1,
			"versionNonce": 147084668,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Khoảng cách",
			"rawText": "Khoảng cách",
			"originalText": "Khoảng cách",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "tr1nrb89",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "uBuI5lab",
			"type": "rectangle",
			"x": -1202.32,
			"y": 400.5,
			"width": 335.4,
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
				"OzdPBi2Y"
			],
			"frameId": null,
			"index": "b2H",
			"roundness": {
				"type": 3
			},
			"seed": 2146410211,
			"version": 1,
			"versionNonce": 189057403,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "sYIEmUTW"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "sYIEmUTW",
			"type": "text",
			"x": -1097.2199999999998,
			"y": 410.5,
			"width": 125.2,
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
				"OzdPBi2Y"
			],
			"frameId": null,
			"index": "b2I",
			"roundness": null,
			"seed": 1031572632,
			"version": 1,
			"versionNonce": 1143773767,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Tối đa 100 m",
			"rawText": "Tối đa 100 m",
			"originalText": "Tối đa 100 m",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "uBuI5lab",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "8SvyUpeD",
			"type": "rectangle",
			"x": -866.92,
			"y": 400.5,
			"width": 337.6,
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
				"OzdPBi2Y"
			],
			"frameId": null,
			"index": "b2J",
			"roundness": {
				"type": 3
			},
			"seed": 1212468143,
			"version": 1,
			"versionNonce": 1134493567,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "MoUwjyxm"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "MoUwjyxm",
			"type": "text",
			"x": -851.92,
			"y": 410.5,
			"width": 307.6,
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
				"OzdPBi2Y"
			],
			"frameId": null,
			"index": "b2K",
			"roundness": null,
			"seed": 1876320270,
			"version": 1,
			"versionNonce": 469879360,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Xa hơn nhiều (đến hàng chục km)",
			"rawText": "Xa hơn nhiều (đến hàng chục km)",
			"originalText": "Xa hơn nhiều (đến hàng chục km)",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "8SvyUpeD",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "5SDWqxGM",
			"type": "rectangle",
			"x": -1350.32,
			"y": 445.5,
			"width": 148.0,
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
				"OzdPBi2Y"
			],
			"frameId": null,
			"index": "b2L",
			"roundness": {
				"type": 3
			},
			"seed": 568666654,
			"version": 1,
			"versionNonce": 1659449336,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "IbWSNHrx"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "IbWSNHrx",
			"type": "text",
			"x": -1326.12,
			"y": 455.5,
			"width": 99.6,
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
				"OzdPBi2Y"
			],
			"frameId": null,
			"index": "b2M",
			"roundness": null,
			"seed": 1354127736,
			"version": 1,
			"versionNonce": 1518906068,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Nhiễu EMI",
			"rawText": "Nhiễu EMI",
			"originalText": "Nhiễu EMI",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "5SDWqxGM",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "yJjadzOK",
			"type": "rectangle",
			"x": -1202.32,
			"y": 445.5,
			"width": 335.4,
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
				"OzdPBi2Y"
			],
			"frameId": null,
			"index": "b2N",
			"roundness": {
				"type": 3
			},
			"seed": 969131027,
			"version": 1,
			"versionNonce": 189653404,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "VxOqLBB7"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "VxOqLBB7",
			"type": "text",
			"x": -1096.92,
			"y": 455.5,
			"width": 124.6,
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
				"OzdPBi2Y"
			],
			"frameId": null,
			"index": "b2O",
			"roundness": null,
			"seed": 1340581874,
			"version": 1,
			"versionNonce": 565185447,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Bị ảnh hưởng",
			"rawText": "Bị ảnh hưởng",
			"originalText": "Bị ảnh hưởng",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "yJjadzOK",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "xbXEt0aG",
			"type": "rectangle",
			"x": -866.92,
			"y": 445.5,
			"width": 337.6,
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
				"OzdPBi2Y"
			],
			"frameId": null,
			"index": "b2P",
			"roundness": {
				"type": 3
			},
			"seed": 1247752861,
			"version": 1,
			"versionNonce": 819712122,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "Y17wCbHF"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "Y17wCbHF",
			"type": "text",
			"x": -740.6199999999999,
			"y": 455.5,
			"width": 85.0,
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
				"OzdPBi2Y"
			],
			"frameId": null,
			"index": "b2Q",
			"roundness": null,
			"seed": 1823398084,
			"version": 1,
			"versionNonce": 555311729,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Không bị",
			"rawText": "Không bị",
			"originalText": "Không bị",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "xbXEt0aG",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "6mNXECCa",
			"type": "rectangle",
			"x": -1350.32,
			"y": 490.5,
			"width": 148.0,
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
				"OzdPBi2Y"
			],
			"frameId": null,
			"index": "b2R",
			"roundness": {
				"type": 3
			},
			"seed": 708027473,
			"version": 1,
			"versionNonce": 1515392706,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "qD0UijxT"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "qD0UijxT",
			"type": "text",
			"x": -1299.02,
			"y": 500.5,
			"width": 45.4,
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
				"OzdPBi2Y"
			],
			"frameId": null,
			"index": "b2S",
			"roundness": null,
			"seed": 1838767263,
			"version": 1,
			"versionNonce": 670512525,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Cổng",
			"rawText": "Cổng",
			"originalText": "Cổng",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "6mNXECCa",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "KKGmFVMb",
			"type": "rectangle",
			"x": -1202.32,
			"y": 490.5,
			"width": 335.4,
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
				"OzdPBi2Y"
			],
			"frameId": null,
			"index": "b2T",
			"roundness": {
				"type": 3
			},
			"seed": 618263920,
			"version": 1,
			"versionNonce": 355282265,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "TiUpS8My"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "TiUpS8My",
			"type": "text",
			"x": -1102.82,
			"y": 500.5,
			"width": 136.4,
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
				"OzdPBi2Y"
			],
			"frameId": null,
			"index": "b2U",
			"roundness": null,
			"seed": 345360157,
			"version": 1,
			"versionNonce": 1991860927,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "RJ45 – rẻ hơn",
			"rawText": "RJ45 – rẻ hơn",
			"originalText": "RJ45 – rẻ hơn",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "KKGmFVMb",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "7eUPy0ZB",
			"type": "rectangle",
			"x": -866.92,
			"y": 490.5,
			"width": 337.6,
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
				"OzdPBi2Y"
			],
			"frameId": null,
			"index": "b2V",
			"roundness": {
				"type": 3
			},
			"seed": 909612917,
			"version": 1,
			"versionNonce": 929045752,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "uwWGng9G"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "uwWGng9G",
			"type": "text",
			"x": -765.6199999999999,
			"y": 500.5,
			"width": 135.0,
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
				"OzdPBi2Y"
			],
			"frameId": null,
			"index": "b2W",
			"roundness": null,
			"seed": 862605983,
			"version": 1,
			"versionNonce": 2019202784,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "SFP – đắt hơn",
			"rawText": "SFP – đắt hơn",
			"originalText": "SFP – đắt hơn",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "7eUPy0ZB",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "DlQH5iz8",
			"type": "rectangle",
			"x": -1350.32,
			"y": 535.5,
			"width": 148.0,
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
				"OzdPBi2Y"
			],
			"frameId": null,
			"index": "b2X",
			"roundness": {
				"type": 3
			},
			"seed": 957954518,
			"version": 1,
			"versionNonce": 1963200052,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "nkd0tsBn"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "nkd0tsBn",
			"type": "text",
			"x": -1316.02,
			"y": 558.0,
			"width": 79.4,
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
				"OzdPBi2Y"
			],
			"frameId": null,
			"index": "b2Y",
			"roundness": null,
			"seed": 1983152143,
			"version": 1,
			"versionNonce": 78933776,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Bảo mật",
			"rawText": "Bảo mật",
			"originalText": "Bảo mật",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "DlQH5iz8",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "ViI5IZjN",
			"type": "rectangle",
			"x": -1202.32,
			"y": 535.5,
			"width": 335.4,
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
				"OzdPBi2Y"
			],
			"frameId": null,
			"index": "b2Z",
			"roundness": {
				"type": 3
			},
			"seed": 1356655117,
			"version": 1,
			"versionNonce": 727475610,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "tNyDOuNs"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "tNyDOuNs",
			"type": "text",
			"x": -1187.32,
			"y": 545.5,
			"width": 305.4,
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
				"OzdPBi2Y"
			],
			"frameId": null,
			"index": "b2a",
			"roundness": null,
			"seed": 964269384,
			"version": 1,
			"versionNonce": 2094961233,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Rò tín hiệu yếu ra ngoài cáp\n→ có thể bị sao chép (nghe lén)",
			"rawText": "Rò tín hiệu yếu ra ngoài cáp\n→ có thể bị sao chép (nghe lén)",
			"originalText": "Rò tín hiệu yếu ra ngoài cáp\n→ có thể bị sao chép (nghe lén)",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "ViI5IZjN",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "jVYrhaFt",
			"type": "rectangle",
			"x": -866.92,
			"y": 535.5,
			"width": 337.6,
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
				"OzdPBi2Y"
			],
			"frameId": null,
			"index": "b2b",
			"roundness": {
				"type": 3
			},
			"seed": 1192878436,
			"version": 1,
			"versionNonce": 1353054000,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "n2olmWRC"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "n2olmWRC",
			"type": "text",
			"x": -783.42,
			"y": 558.0,
			"width": 170.6,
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
				"OzdPBi2Y"
			],
			"frameId": null,
			"index": "b2c",
			"roundness": null,
			"seed": 901214891,
			"version": 1,
			"versionNonce": 335855820,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Không rò tín hiệu",
			"rawText": "Không rò tín hiệu",
			"originalText": "Không rò tín hiệu",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "jVYrhaFt",
			"autoResize": true,
			"lineHeight": 1.25
		},
		{
			"id": "aFAwZqff",
			"type": "arrow",
			"x": 839.7,
			"y": 0.0,
			"width": 150.0,
			"height": 223.5,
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
			"index": "b2d",
			"roundness": {
				"type": 2
			},
			"seed": 1233143063,
			"version": 1,
			"versionNonce": 1218355860,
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
					-223.5
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "WiL9dv4w",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "kt4aQng5",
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
			"id": "Nee7Tll8",
			"type": "arrow",
			"x": 1321.06,
			"y": -223.5,
			"width": 100.0,
			"height": 66.5,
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
			"index": "b2e",
			"roundness": {
				"type": 2
			},
			"seed": 654596844,
			"version": 1,
			"versionNonce": 1187363017,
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
					-66.5
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "kt4aQng5",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "mzYumle2",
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
			"id": "VFDIzi6z",
			"type": "arrow",
			"x": 1321.06,
			"y": -223.5,
			"width": 100.0,
			"height": 267.5,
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
			"index": "b2f",
			"roundness": {
				"type": 2
			},
			"seed": 1480908392,
			"version": 1,
			"versionNonce": 661859448,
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
					267.5
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "kt4aQng5",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "LVar1uFJ",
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
			"id": "UWvZO31h",
			"type": "arrow",
			"x": 0,
			"y": 0.0,
			"width": 150.0,
			"height": 223.5,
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
			"index": "b2g",
			"roundness": {
				"type": 2
			},
			"seed": 2102418037,
			"version": 1,
			"versionNonce": 702539288,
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
					-150.0,
					-223.5
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "WiL9dv4w",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "osUovYnd",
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
			"id": "FJg276LE",
			"type": "arrow",
			"x": -380.0,
			"y": -223.5,
			"width": 133.31999999999994,
			"height": 145.5,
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
			"index": "b2h",
			"roundness": {
				"type": 2
			},
			"seed": 1943199168,
			"version": 1,
			"versionNonce": 2098670889,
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
					-133.31999999999994,
					-145.5
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "osUovYnd",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "mIq71xgL",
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
			"id": "xU7I9Cfd",
			"type": "arrow",
			"x": -380.0,
			"y": -223.5,
			"width": 133.31999999999994,
			"height": 201.0,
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
			"index": "b2i",
			"roundness": {
				"type": 2
			},
			"seed": 1486714362,
			"version": 1,
			"versionNonce": 107275637,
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
					-133.31999999999994,
					201.0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "osUovYnd",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "zT3zkR22",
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
			"id": "45nk6rpc",
			"type": "arrow",
			"x": -380.0,
			"y": -223.5,
			"width": 133.31999999999982,
			"height": 346.5,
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
			"index": "b2j",
			"roundness": {
				"type": 2
			},
			"seed": 1173360755,
			"version": 1,
			"versionNonce": 34879804,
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
					-133.31999999999982,
					346.5
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "osUovYnd",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "P7h8Xape",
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
			"id": "UDFEMcjf",
			"type": "arrow",
			"x": 839.7,
			"y": 0.0,
			"width": 150.0,
			"height": 458.0,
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
			"index": "b2k",
			"roundness": {
				"type": 2
			},
			"seed": 1926390957,
			"version": 1,
			"versionNonce": 1790656401,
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
					458.0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "WiL9dv4w",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "tW4S03h4",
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
			"id": "j0juaK9r",
			"type": "arrow",
			"x": 1242.38,
			"y": 458.0,
			"width": 178.67999999999984,
			"height": 66.5,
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
			"roundness": {
				"type": 2
			},
			"seed": 960988094,
			"version": 1,
			"versionNonce": 1392697414,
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
					178.67999999999984,
					-66.5
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "tW4S03h4",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "NhBMjFfg",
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
			"id": "8sqo9fog",
			"type": "arrow",
			"x": 1242.38,
			"y": 458.0,
			"width": 178.67999999999984,
			"height": 79.0,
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
			"index": "b2m",
			"roundness": {
				"type": 2
			},
			"seed": 12226551,
			"version": 1,
			"versionNonce": 1771917275,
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
					178.67999999999984,
					79.0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "tW4S03h4",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "oyVXfGHu",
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
			"id": "2cBV1jJ2",
			"type": "arrow",
			"x": 0,
			"y": 0.0,
			"width": 150.0,
			"height": 458.0,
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
			"index": "b2n",
			"roundness": {
				"type": 2
			},
			"seed": 1475037858,
			"version": 1,
			"versionNonce": 1767969416,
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
					-150.0,
					458.0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "WiL9dv4w",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "MZ7QJl3Q",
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
			"id": "JPseXC19",
			"type": "arrow",
			"x": -413.32,
			"y": 458.0,
			"width": 99.99999999999994,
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
			"index": "b2o",
			"roundness": {
				"type": 2
			},
			"seed": 928754017,
			"version": 1,
			"versionNonce": 1864091696,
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
					-99.99999999999994,
					0.0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "MZ7QJl3Q",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "yQpBrdJT",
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
			"id": "oCCxKr1v",
			"type": "rectangle",
			"x": 66.83000000000004,
			"y": 152.25,
			"width": 706.04,
			"height": 257.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#e7f5ff",
			"fillStyle": "solid",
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
			"seed": 1154668781,
			"version": 1,
			"versionNonce": 1615587082,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "c7C6QNJy"
				}
			],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "c7C6QNJy",
			"type": "text",
			"x": 88.83000000000004,
			"y": 168.25,
			"width": 662.04,
			"height": 225.0,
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
			"seed": 1291695972,
			"version": 1,
			"versionNonce": 620550686,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796000000000,
			"created": 1796000000000,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "📖 Viết tắt\nUTP = Unshielded Twisted Pair (cáp đồng xoắn đôi, không có lớp chống nhiễu)\nTX = Transmit (gửi) · RX = Receive (nhận)\nMDI = Medium Dependent Interface → Router, Firewall, PC\nMDI-X = MDI Crossover → Switch\nT568A / T568B = 2 chuẩn thứ tự màu dây (TIA/EIA-568)\nBASE-T = BASEband signaling + Twisted pair (vd 1000BASE-T)\nRJ45 = Registered Jack 45 (đầu cắm cáp UTP)\nSFP = Small Form-factor Pluggable (module cắm cáp quang)\nEMI = Electromagnetic Interference (nhiễu điện từ)",
			"rawText": "📖 Viết tắt\nUTP = Unshielded Twisted Pair (cáp đồng xoắn đôi, không có lớp chống nhiễu)\nTX = Transmit (gửi) · RX = Receive (nhận)\nMDI = Medium Dependent Interface → Router, Firewall, PC\nMDI-X = MDI Crossover → Switch\nT568A / T568B = 2 chuẩn thứ tự màu dây (TIA/EIA-568)\nBASE-T = BASEband signaling + Twisted pair (vd 1000BASE-T)\nRJ45 = Registered Jack 45 (đầu cắm cáp UTP)\nSFP = Small Form-factor Pluggable (module cắm cáp quang)\nEMI = Electromagnetic Interference (nhiễu điện từ)",
			"originalText": "📖 Viết tắt\nUTP = Unshielded Twisted Pair (cáp đồng xoắn đôi, không có lớp chống nhiễu)\nTX = Transmit (gửi) · RX = Receive (nhận)\nMDI = Medium Dependent Interface → Router, Firewall, PC\nMDI-X = MDI Crossover → Switch\nT568A / T568B = 2 chuẩn thứ tự màu dây (TIA/EIA-568)\nBASE-T = BASEband signaling + Twisted pair (vd 1000BASE-T)\nRJ45 = Registered Jack 45 (đầu cắm cáp UTP)\nSFP = Small Form-factor Pluggable (module cắm cáp quang)\nEMI = Electromagnetic Interference (nhiễu điện từ)",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "oCCxKr1v",
			"autoResize": true,
			"lineHeight": 1.25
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
		"scrollX": 2153.5785714285716,
		"scrollY": 1285.7142857142858
	},
	"files": {}
}
```
%%