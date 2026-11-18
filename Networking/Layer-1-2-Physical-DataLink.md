---

excalidraw-plugin: parsed
tags: [excalidraw]

---
==⚠  Switch to EXCALIDRAW VIEW in the MORE OPTIONS menu of this document. ⚠== You can decompress Drawing data with the command palette: 'Decompress current Excalidraw file'. For more info check in plugin settings under 'Saving'


# Excalidraw Data

## Text Elements
cloud ^kC6vcjBf

Wifi ^tmoxlXcX

Device ^wfFtv6eu

Cáp đồng (Etherner Cat5e/Cat6) ^ht3xFJ7b

Cáp quang (Fiber) ^KBUZ2xDQ

Multi-mode (MMF): Ánh sáng đi nhiều đường trong sợi -> Khoảng cách ngắn, trong toà nhà ^moz6SD8C

Single-mode (SMF): Ánh sáng đi 1 đường thẳng -> Đi xa km, ISP backbone ^MEMUAlIM

Cat5e - max 100Gbps - 100m  ^gqnFgWtb

Cat6 - max 10Gbps - 100m ^AmmcdWTt

Wifi 2.4G - Băng tần 2.4GHz - 30m, xuyên tường tốt  ^DyOEErJL

Wifi 5g - Băng tần 5GHz - 15m, xuyên tường kém ^VrTve7Zv

Bluetooth - 2.4GHz - 10m ^hEN6wvTr

Physical layer ^uBEEsr8L

Router ^4xjV4xjp

MAC address -> 6 bytes -> 6 cặp hex 

 a4:83:e7:  5b:c8:91
└─OUI─┘ └─Serial─┘
 (24 bit)  (24 bit) ^pPknvp55

Preamble - 8 bytes - Sync clock

DstMAC 

SrcMAC 

EtherType - 2 bytes - Payload bên trong là gì? 0x0800 = IPv4, 0x86DD = IPv6, 0x0806 = ARP

Payload - MAX 1500bytes 

FCS - 4 bytes - Checksum CRC32 — phát hiện lỗi truyền ^ssBuHrT3

Frame ^BeaiMEvr

How to know Src MAC ??? ^gvpRVlnm

ARP - Address resolution protocol ^7gt7G8pm

ARP Request: Máy bạn gửi 1 Ethernet frame với Dst MAC = FF:FF:FF:FF:FF:FF (broadcast — ai cũng nhận). Trong payload: "Ai có IP 192.168.1.5? Trả MAC về cho aa:aa:aa".
Tất cả máy LAN nhận, nhưng chỉ máy có IP 192.168.1.5 mới trả lời. Các máy khác bỏ qua.
ARP Reply: Máy bố gửi unicast về máy bạn: "Tao là 192.168.1.5, MAC = bb:bb:bb".
Máy bạn cache cặp này vào ARP table (mặc định lưu vài phút), không cần hỏi lại lần sau.
Bây giờ máy bạn có thể gói IP packet vào Ethernet frame với Dst MAC đúng và gửi. ^DP7Fpyh1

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

- ARP request
- DHCP discover ^DwUEeK8A

Switch = Layer2 (data link) ^GukFLRgz

MAC table ^alxF8MCd

- Nếu Dst MAC đã có trong table → forward chỉ ra đúng cổng đó (unicast).

- Nếu Dst MAC chưa có → flood ra tất cả cổng còn lại (giống Hub) — gọi là unknown unicast flooding.

- Nếu Dst MAC = FF:FF:FF:FF:FF:FF (broadcast) → flood ra mọi cổng. ^BQOd6dRc

Collision Domain ^Q1MirGM5

Broadcast Domain ^xm5dt4av

vùng mạng mà 2 frame có thể "đụng" nhau (collision). 
Trong vùng này, tại 1 thời điểm chỉ 1 thiết bị được truyền. ^Y7cjaicI

vùng mạng mà 1 broadcast frame (Dst MAC = FF:FF:FF:FF:FF:FF) 
lan tới được. Mọi máy trong cùng broadcast domain đều nhận broadcast. ^0N9U8DQp

## Element Links
Q1MirGM5: [[collision-domain-broadcast-domain]]

xm5dt4av: [[collision-domain-broadcast-domain]]

## Embedded Files
1e0908b21f0c25bfec0293f8b89c7b9a11ad4d97: [[Pasted Image 20261118024318_054.png]]

ca84a3a445ab112c913b42202c126e010a262d54: [[Pasted Image 20261119041709_940.png]]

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
			"version": 1831,
			"versionNonce": 1651314350,
			"isDeleted": false,
			"id": "Ls8Jqt3FRJYSVauB2RLHX",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -297.80184712060975,
			"y": -18.875245552700285,
			"strokeColor": "#000000",
			"backgroundColor": "#ced4da",
			"width": 102.76327450143602,
			"height": 36.66670827281276,
			"seed": 1994352814,
			"groupIds": [
				"8F2WYfho-Y-HNXjs_mZNt",
				"J8ou5xXRjszGmFaNfSJiP",
				"19BFD_f1blDzQIqDT9RHv"
			],
			"index": "a1",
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
			"updated": 1794943372781,
			"created": 1794943203166,
			"link": null,
			"hasTextLink": false,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 1751,
			"versionNonce": 408462450,
			"isDeleted": false,
			"id": "ukhOd3TVpipqeiNrfCxiv",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -269.3369025404023,
			"y": -60.3665207035129,
			"strokeColor": "#000000",
			"backgroundColor": "#ced4da",
			"width": 69.47376304322438,
			"height": 67.06147960422352,
			"seed": 478814958,
			"groupIds": [
				"8F2WYfho-Y-HNXjs_mZNt",
				"J8ou5xXRjszGmFaNfSJiP",
				"19BFD_f1blDzQIqDT9RHv"
			],
			"index": "a2",
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1794943203166,
			"created": 1794943203166,
			"link": null,
			"hasTextLink": false,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 2158,
			"versionNonce": 843551662,
			"isDeleted": false,
			"id": "utVQZX0suBKRc5X0cmzi5",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -314.6878311936183,
			"y": -29.97174937210179,
			"strokeColor": "#000000",
			"backgroundColor": "#ced4da",
			"width": 48.24566878001696,
			"height": 46.79829871661643,
			"seed": 694392110,
			"groupIds": [
				"8F2WYfho-Y-HNXjs_mZNt",
				"J8ou5xXRjszGmFaNfSJiP",
				"19BFD_f1blDzQIqDT9RHv"
			],
			"index": "a3",
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1794943203166,
			"created": 1794943203166,
			"link": null,
			"hasTextLink": false,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 2091,
			"versionNonce": 644826674,
			"isDeleted": false,
			"id": "Y--mKY7v-Xc4qLROnpKdw",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -288.63517005241295,
			"y": -48.78756019630857,
			"strokeColor": "#000000",
			"backgroundColor": "#ced4da",
			"width": 33.1187960148363,
			"height": 29.771288842561205,
			"seed": 919912302,
			"groupIds": [
				"8F2WYfho-Y-HNXjs_mZNt",
				"J8ou5xXRjszGmFaNfSJiP",
				"19BFD_f1blDzQIqDT9RHv"
			],
			"index": "a4",
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1794943203166,
			"created": 1794943203166,
			"link": null,
			"hasTextLink": false,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 1873,
			"versionNonce": 800386542,
			"isDeleted": false,
			"id": "GRQOH32n5xz3FENxBPYOp",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -223.02106051158364,
			"y": -20.805072303899074,
			"strokeColor": "#000000",
			"backgroundColor": "#ced4da",
			"width": 41.008818463014435,
			"height": 38.596535024013534,
			"seed": 1227268526,
			"groupIds": [
				"8F2WYfho-Y-HNXjs_mZNt",
				"J8ou5xXRjszGmFaNfSJiP",
				"19BFD_f1blDzQIqDT9RHv"
			],
			"index": "a5",
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1794943203166,
			"created": 1794943203166,
			"link": null,
			"hasTextLink": false,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 1140,
			"versionNonce": 80457714,
			"isDeleted": false,
			"id": "ArnQKcNo8pQC1-28DrYHR",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -308.553203315667,
			"y": -24.04193591159828,
			"strokeColor": "#ced4da",
			"backgroundColor": "#ced4da",
			"width": 42.491424834919776,
			"height": 41.35326166969867,
			"seed": 1937914862,
			"groupIds": [
				"J8ou5xXRjszGmFaNfSJiP",
				"19BFD_f1blDzQIqDT9RHv"
			],
			"index": "a6",
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1794943203166,
			"created": 1794943203166,
			"link": null,
			"hasTextLink": false,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 834,
			"versionNonce": 1123876910,
			"isDeleted": false,
			"id": "310EJuWVtYnXAJAObkYts",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -251.26565733287373,
			"y": -39.97622022469313,
			"strokeColor": "#ced4da",
			"backgroundColor": "#ced4da",
			"width": 51.217342434948,
			"height": 55.0112196523515,
			"seed": 2079362606,
			"groupIds": [
				"J8ou5xXRjszGmFaNfSJiP",
				"19BFD_f1blDzQIqDT9RHv"
			],
			"index": "a7",
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1794943203166,
			"created": 1794943203166,
			"link": null,
			"hasTextLink": false,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 1032,
			"versionNonce": 930406834,
			"isDeleted": false,
			"id": "961OF_tZw9nB9NH5hHRc5",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -233.43443441108104,
			"y": -20.62744641593708,
			"strokeColor": "#ced4da",
			"backgroundColor": "#ced4da",
			"width": 48.941016104505835,
			"height": 37.55938445229512,
			"seed": 2136643694,
			"groupIds": [
				"J8ou5xXRjszGmFaNfSJiP",
				"19BFD_f1blDzQIqDT9RHv"
			],
			"index": "a8",
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1794943203166,
			"created": 1794943203166,
			"link": null,
			"hasTextLink": false,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 932,
			"versionNonce": 1342753390,
			"isDeleted": false,
			"id": "bnfnpSHqe_Raj_VLZztF3",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -276.3052469677415,
			"y": -47.18458693776126,
			"strokeColor": "#ced4da",
			"backgroundColor": "#ced4da",
			"width": 40.97387394795835,
			"height": 41.353261669698725,
			"seed": 361323182,
			"groupIds": [
				"J8ou5xXRjszGmFaNfSJiP",
				"19BFD_f1blDzQIqDT9RHv"
			],
			"index": "a9",
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1794943203166,
			"created": 1794943203166,
			"link": null,
			"hasTextLink": false,
			"locked": false
		},
		{
			"type": "ellipse",
			"version": 885,
			"versionNonce": 697424754,
			"isDeleted": false,
			"id": "j_UEES0Ack2ozYuxb1ayC",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -293.75708216778787,
			"y": -36.561730729031474,
			"strokeColor": "#ced4da",
			"backgroundColor": "#ced4da",
			"width": 56.528770539312866,
			"height": 51.59673015668829,
			"seed": 1965413614,
			"groupIds": [
				"J8ou5xXRjszGmFaNfSJiP",
				"19BFD_f1blDzQIqDT9RHv"
			],
			"index": "aA",
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1794943203166,
			"created": 1794943203166,
			"link": null,
			"hasTextLink": false,
			"locked": false
		},
		{
			"type": "text",
			"version": 1097,
			"versionNonce": 1436634286,
			"isDeleted": false,
			"id": "kC6vcjBf",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -273.5485763549801,
			"y": -17.23380171495655,
			"strokeColor": "#000000",
			"backgroundColor": "#ced4da",
			"width": 50.39707946777344,
			"height": 27.714557979058117,
			"seed": 398001966,
			"groupIds": [
				"19BFD_f1blDzQIqDT9RHv"
			],
			"fontSize": 20.529302206709755,
			"fontFamily": 1,
			"text": "cloud",
			"baseline": 19.714557979058117,
			"textAlign": "center",
			"verticalAlign": "top",
			"index": "aB",
			"frameId": null,
			"roundness": null,
			"boundElements": [],
			"updated": 1794943203166,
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
			"version": 2833,
			"versionNonce": 2087660206,
			"isDeleted": false,
			"id": "FR5RZS34heqSBcLwr1urv",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -278.3368538193272,
			"y": 214.44383687868236,
			"strokeColor": "#495057",
			"backgroundColor": "#ced4da",
			"width": 67.51988661992566,
			"height": 42.52159828877349,
			"seed": 494158702,
			"groupIds": [
				"kxxxXE8BFTrPq_MstJk5I"
			],
			"boundElements": [],
			"updated": 1794943367183,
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
			"index": "aC",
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
			"version": 1003,
			"versionNonce": 1542334318,
			"isDeleted": false,
			"id": "PTbpyMiUEesMpWBRwZsAl",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -282.3383511841512,
			"y": 196.7959650608737,
			"strokeColor": "#495057",
			"backgroundColor": "#ced4da",
			"width": 67.97662896465694,
			"height": 42.710979260978974,
			"seed": 959817134,
			"groupIds": [
				"kxxxXE8BFTrPq_MstJk5I"
			],
			"boundElements": [
				{
					"id": "VQT2LXaX",
					"type": "arrow"
				},
				{
					"id": "57eo5O4B",
					"type": "arrow"
				},
				{
					"id": "VU4O5hKg",
					"type": "arrow"
				}
			],
			"updated": 1794943495749,
			"index": "aD",
			"frameId": null,
			"roundness": null,
			"created": 1794943366211,
			"link": null,
			"hasTextLink": false,
			"locked": false
		},
		{
			"type": "line",
			"version": 2223,
			"versionNonce": 996857646,
			"isDeleted": false,
			"id": "_kWE6fBVk1wdzCn6dGQqL",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 3.141592653589793,
			"x": -257.4387791228096,
			"y": 215.20263807990324,
			"strokeColor": "#495057",
			"backgroundColor": "#495057",
			"width": 16.679910465140814,
			"height": 12.67339451086911,
			"seed": 319864814,
			"groupIds": [
				"kxxxXE8BFTrPq_MstJk5I"
			],
			"boundElements": [],
			"updated": 1794943367183,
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
			"index": "aE",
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
			"version": 2077,
			"versionNonce": 1252245870,
			"isDeleted": false,
			"id": "hqrkzfxht2YWd4VjUg9tF",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -233.77265677822425,
			"y": 233.30808118212957,
			"strokeColor": "#495057",
			"backgroundColor": "#495057",
			"width": 16.11559478975416,
			"height": 12.96922317330706,
			"seed": 789484078,
			"groupIds": [
				"kxxxXE8BFTrPq_MstJk5I"
			],
			"boundElements": [],
			"updated": 1794943367183,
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
			"index": "aF",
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
			"version": 2292,
			"versionNonce": 1338336174,
			"isDeleted": false,
			"id": "EqSny5PuXU4jzJ9iQEQ2y",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 3.141592653589793,
			"x": -264.5791339909056,
			"y": 232.6519707377576,
			"strokeColor": "#495057",
			"backgroundColor": "#495057",
			"width": 16.11559478975416,
			"height": 12.96922317330706,
			"seed": 672668782,
			"groupIds": [
				"kxxxXE8BFTrPq_MstJk5I"
			],
			"boundElements": [],
			"updated": 1794943367183,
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
			"index": "aG",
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
			"version": 2337,
			"versionNonce": 2096676334,
			"isDeleted": false,
			"id": "8wELIUxDfvQAeIoQuQwqx",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -244.04929349798977,
			"y": 216.44662911281506,
			"strokeColor": "#495057",
			"backgroundColor": "#495057",
			"width": 16.11559478975416,
			"height": 12.96922317330706,
			"seed": 1408655022,
			"groupIds": [
				"kxxxXE8BFTrPq_MstJk5I"
			],
			"boundElements": [],
			"updated": 1794943367183,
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
			"index": "aH",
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
			"x": -246.46933528983686,
			"y": 23.291462720112477,
			"width": 1.8091023164274986,
			"height": 167.50454619016773,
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
			"roundness": {
				"type": 2
			},
			"seed": 1493790702,
			"version": 42,
			"versionNonce": 111408942,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "KBUZ2xDQ"
				}
			],
			"updated": 1794943503915,
			"created": 1794943372781,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					-1.8091023164274986,
					167.50454619016773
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
			"x": -332.41381869902716,
			"y": 94.54373581519634,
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
			"groupIds": [],
			"frameId": null,
			"index": "aIV",
			"roundness": null,
			"seed": 735280686,
			"version": 4,
			"versionNonce": 521984690,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1794943503916,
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
			"version": 645,
			"versionNonce": 1328180978,
			"isDeleted": false,
			"id": "PBq4YtFoljIk7tR_tfahn",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": 102.51490411166537,
			"y": 648.8920764540749,
			"strokeColor": "#343a40",
			"backgroundColor": "#ced4da",
			"width": 58.14103866046347,
			"height": 38.76069244030904,
			"seed": 765951602,
			"groupIds": [
				"UkUh36-K4JTqGY_48RseC"
			],
			"boundElements": [
				{
					"id": "VU4O5hKg",
					"type": "arrow"
				}
			],
			"updated": 1794943647403,
			"index": "aL",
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
			"version": 753,
			"versionNonce": 210557554,
			"isDeleted": false,
			"id": "OLe59wEtsghk9K1d_m6l4",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": 96.96959525729721,
			"y": 691.967041770899,
			"strokeColor": "#343a40",
			"backgroundColor": "#ced4da",
			"width": 68.31684981684984,
			"height": 9.351355868465966,
			"seed": 550690866,
			"groupIds": [
				"UkUh36-K4JTqGY_48RseC"
			],
			"boundElements": [],
			"updated": 1794943647403,
			"index": "aM",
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
			"version": 922,
			"versionNonce": 850181170,
			"isDeleted": false,
			"id": "0j9eQoAZ1eoQ4lYGtQz4p",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": 147.3374028633899,
			"y": 695.391481948084,
			"strokeColor": "#343a40",
			"backgroundColor": "#343a40",
			"width": 12.241641915449078,
			"height": 2.3597905067140177,
			"seed": 1672219122,
			"groupIds": [
				"UkUh36-K4JTqGY_48RseC"
			],
			"boundElements": [],
			"updated": 1794943647403,
			"index": "aN",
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
			"version": 1023,
			"versionNonce": 1441424882,
			"isDeleted": false,
			"id": "JMR8iq7XgdjcGFIcaFPIn",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": 125.64928174121985,
			"y": 688.2572315789483,
			"strokeColor": "#343a40",
			"backgroundColor": "#343a40",
			"width": 12.241641915449078,
			"height": 2.3597905067140177,
			"seed": 1295645618,
			"groupIds": [
				"UkUh36-K4JTqGY_48RseC"
			],
			"boundElements": [],
			"updated": 1794943647403,
			"index": "aO",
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
			"version": 1350,
			"versionNonce": 525129650,
			"isDeleted": false,
			"id": "rL9JoeTmKo91owzGuKkxB",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": 107.5080717603505,
			"y": 653.3763025245305,
			"strokeColor": "#343a40",
			"backgroundColor": "#343a40",
			"width": 48.22892577732466,
			"height": 30.250725686721108,
			"seed": 1000584562,
			"groupIds": [
				"UkUh36-K4JTqGY_48RseC"
			],
			"boundElements": [],
			"updated": 1794943647403,
			"index": "aP",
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
			"x": -243.0028675820934,
			"y": 245.26127515843137,
			"width": 369.02573764065653,
			"height": 397.63080129564344,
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
			"index": "aQ",
			"roundness": {
				"type": 2
			},
			"seed": 843909170,
			"version": 326,
			"versionNonce": 1705230514,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "ht3xFJ7b"
				}
			],
			"updated": 1794943647403,
			"created": 1794943406445,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					369.02573764065653,
					397.63080129564344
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
			"x": -153.0114602485815,
			"y": 419.0766758062531,
			"width": 189.0429229736328,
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
			"index": "aQG",
			"roundness": null,
			"seed": 1466495602,
			"version": 4,
			"versionNonce": 1504435886,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1794943494535,
			"created": 1794943493398,
			"locked": false,
			"text": "Cáp đồng (Etherner\nCat5e/Cat6)",
			"rawText": "Cáp đồng (Etherner Cat5e/Cat6)",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "VU4O5hKg",
			"originalText": "Cáp đồng (Etherner Cat5e/Cat6)",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": 0.5,
			"hasTextLink": false,
			"link": null
		},
		{
			"type": "rectangle",
			"version": 1933,
			"versionNonce": 293731442,
			"isDeleted": false,
			"id": "wFo91X5gt0eztzHWlB3li",
			"fillStyle": "cross-hatch",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -515.7054151042115,
			"y": 624.131933462871,
			"strokeColor": "#000000",
			"backgroundColor": "#868e96",
			"width": 44.89096291762419,
			"height": 68.65473186014601,
			"seed": 1709098290,
			"groupIds": [
				"UOnUBMvNR9KvPZ4nszxMb",
				"Z6aJ_Of-UpMNuysoNct9p"
			],
			"boundElements": [
				{
					"id": "57eo5O4B",
					"type": "arrow"
				}
			],
			"updated": 1794943650018,
			"link": null,
			"locked": false,
			"index": "aY",
			"frameId": null,
			"roundness": null,
			"created": 1794943464964,
			"hasTextLink": false
		},
		{
			"type": "rectangle",
			"version": 2094,
			"versionNonce": 360646642,
			"isDeleted": false,
			"id": "FBssFbbapy5rSEl9l78wv",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -510.5658933425767,
			"y": 629.3662097473244,
			"strokeColor": "#000000",
			"backgroundColor": "#fff",
			"width": 35.37268888043181,
			"height": 52.508196731676236,
			"seed": 1207127794,
			"groupIds": [
				"UOnUBMvNR9KvPZ4nszxMb",
				"Z6aJ_Of-UpMNuysoNct9p"
			],
			"boundElements": [],
			"updated": 1794943650018,
			"link": null,
			"locked": false,
			"index": "aZ",
			"frameId": null,
			"roundness": null,
			"created": 1794943464964,
			"hasTextLink": false
		},
		{
			"type": "ellipse",
			"version": 2130,
			"versionNonce": 134035890,
			"isDeleted": false,
			"id": "ecImS-7Soti2aCG_j9s8v",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -496.5016316471548,
			"y": 684.1215359401839,
			"strokeColor": "#000000",
			"backgroundColor": "#fff",
			"width": 7.24416548958712,
			"height": 7.24416548958712,
			"seed": 307273906,
			"groupIds": [
				"UOnUBMvNR9KvPZ4nszxMb",
				"Z6aJ_Of-UpMNuysoNct9p"
			],
			"boundElements": [],
			"updated": 1794943650018,
			"link": null,
			"locked": false,
			"index": "aa",
			"frameId": null,
			"roundness": null,
			"created": 1794943464964,
			"hasTextLink": false
		},
		{
			"type": "rectangle",
			"version": 1783,
			"versionNonce": 2001679218,
			"isDeleted": false,
			"id": "VMEX8T81MRAh_JEIVGmIK",
			"fillStyle": "cross-hatch",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -505.31734843795346,
			"y": 636.0502132695225,
			"strokeColor": "#000000",
			"backgroundColor": "#4c6ef588",
			"width": 24.875599071184233,
			"height": 12.608047084964703,
			"seed": 1352514162,
			"groupIds": [
				"UOnUBMvNR9KvPZ4nszxMb",
				"Z6aJ_Of-UpMNuysoNct9p"
			],
			"boundElements": [],
			"updated": 1794943650018,
			"link": null,
			"locked": false,
			"index": "ab",
			"frameId": null,
			"roundness": null,
			"created": 1794943464964,
			"hasTextLink": false
		},
		{
			"type": "rectangle",
			"version": 1827,
			"versionNonce": 633074994,
			"isDeleted": false,
			"id": "qYKJKBmR3_-kmeqHFfo9L",
			"fillStyle": "cross-hatch",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -505.31734843795346,
			"y": 658.5904884837317,
			"strokeColor": "#000000",
			"backgroundColor": "#4c6ef588",
			"width": 24.875599071184233,
			"height": 12.608047084964703,
			"seed": 27368498,
			"groupIds": [
				"UOnUBMvNR9KvPZ4nszxMb",
				"Z6aJ_Of-UpMNuysoNct9p"
			],
			"boundElements": [],
			"updated": 1794943650018,
			"link": null,
			"locked": false,
			"index": "ac",
			"frameId": null,
			"roundness": null,
			"created": 1794943464964,
			"hasTextLink": false
		},
		{
			"type": "text",
			"version": 1299,
			"versionNonce": 1957330674,
			"isDeleted": false,
			"id": "wfFtv6eu",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -524.7599336453994,
			"y": 701.078540721357,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 62.35993957519531,
			"height": 25,
			"seed": 860046834,
			"groupIds": [
				"Z6aJ_Of-UpMNuysoNct9p"
			],
			"boundElements": [],
			"updated": 1794943650018,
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
			"index": "ad",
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
			"x": -286.54476032473485,
			"y": 226.25228166142412,
			"width": 203.5935001720324,
			"height": 391.8796518014469,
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
			"index": "ae",
			"roundness": {
				"type": 2
			},
			"seed": 1447828786,
			"version": 109,
			"versionNonce": 1621990962,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "tmoxlXcX"
				}
			],
			"updated": 1794943650018,
			"created": 1794943469163,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					-203.5935001720324,
					391.8796518014469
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
			"x": -406.0514866070401,
			"y": 409.69210756214756,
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
			"groupIds": [],
			"frameId": null,
			"index": "aeV",
			"roundness": null,
			"seed": 2121037998,
			"version": 23,
			"versionNonce": 2009315698,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1794943477100,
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
			"id": "moz6SD8C",
			"type": "text",
			"x": -84.1174807338536,
			"y": 57.46764684872991,
			"width": 800,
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
			"index": "ai",
			"roundness": null,
			"seed": 1457269742,
			"version": 329,
			"versionNonce": 1801990322,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1794943813937,
			"created": 1794943714989,
			"locked": false,
			"text": "Multi-mode (MMF): Ánh sáng đi nhiều đường trong sợi -> Khoảng cách ngắn, trong\ntoà nhà",
			"rawText": "Multi-mode (MMF): Ánh sáng đi nhiều đường trong sợi -> Khoảng cách ngắn, trong toà nhà",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Multi-mode (MMF): Ánh sáng đi nhiều đường trong sợi -> Khoảng cách ngắn, trong toà nhà",
			"autoResize": false,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "MEMUAlIM",
			"type": "text",
			"x": -84.1174814305447,
			"y": 152.03075052979608,
			"width": 715.0264892578125,
			"height": 25,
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
			"index": "aj",
			"roundness": null,
			"seed": 741207986,
			"version": 230,
			"versionNonce": 837214002,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1794943816672,
			"created": 1794943752916,
			"locked": false,
			"text": "Single-mode (SMF): Ánh sáng đi 1 đường thẳng -> Đi xa km, ISP backbone",
			"rawText": "Single-mode (SMF): Ánh sáng đi 1 đường thẳng -> Đi xa km, ISP backbone",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Single-mode (SMF): Ánh sáng đi 1 đường thẳng -> Đi xa km, ISP backbone",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "FjuIYeiUQOLPvuG8mNEo8",
			"type": "freedraw",
			"x": -146.94103907025112,
			"y": 103.35424403852767,
			"width": 49.88230985753671,
			"height": 27.294132008272072,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "al",
			"roundness": null,
			"seed": 983186098,
			"version": 13,
			"versionNonce": 161027822,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1794943820248,
			"created": 1794943820029,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					0.9411980124081083
				],
				[
					2.823486328125,
					-0.941162109375
				],
				[
					7.529368681066217,
					-2.8235222311580515
				],
				[
					14.117647058823536,
					-7.529404584099268
				],
				[
					23.529411764705856,
					-14.117647058823536
				],
				[
					32.941176470588175,
					-18.823529411764696
				],
				[
					41.41177906709561,
					-21.647051642922804
				],
				[
					47.05882352941171,
					-25.411735983455856
				],
				[
					47.99998563878671,
					-25.411735983455856
				],
				[
					49.88230985753671,
					-26.352933995863964
				],
				[
					49.88230985753671,
					-26.352933995863964
				]
			],
			"pressures": [],
			"simulatePressure": true,
			"strokeOptions": {
				"variability": "constant",
				"streamline": 0.5
			},
			"hasTextLink": false
		},
		{
			"id": "YVf_Y01yzqUB7gUZ2GYHm",
			"type": "freedraw",
			"x": -146.94103907025112,
			"y": 107.11896428209388,
			"width": 49.88230985753671,
			"height": 51.76466997931982,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "an",
			"roundness": null,
			"seed": 562277810,
			"version": 19,
			"versionNonce": 585675438,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1794943822737,
			"created": 1794943822432,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					-0.941162109375
				],
				[
					2.823486328125,
					-0.941162109375
				],
				[
					4.705882352941217,
					2.8235222311580515
				],
				[
					9.41176470588232,
					8.47060259650732
				],
				[
					15.058809168198536,
					14.11764705882348
				],
				[
					21.647015739889753,
					22.588249655330856
				],
				[
					28.235294117647072,
					30.117654239430124
				],
				[
					32.941176470588175,
					35.76469870174628
				],
				[
					38.58822093290439,
					41.41177906709555
				],
				[
					42.35294117647061,
					45.17646340762866
				],
				[
					45.17642750459561,
					47.05882352941177
				],
				[
					47.05882352941171,
					47.05882352941177
				],
				[
					47.05882352941171,
					48.94118365119482
				],
				[
					47.99998563878671,
					49.88234576056982
				],
				[
					49.88230985753671,
					49.88234576056982
				],
				[
					49.88230985753671,
					50.82350786994482
				],
				[
					49.88230985753671,
					50.82350786994482
				]
			],
			"pressures": [],
			"simulatePressure": true,
			"strokeOptions": {
				"variability": "constant",
				"streamline": 0.5
			},
			"hasTextLink": false
		},
		{
			"id": "gqnFgWtb",
			"type": "text",
			"x": 167.73028867320016,
			"y": 380.5160464425948,
			"width": 291.059814453125,
			"height": 25,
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
			"index": "ao",
			"roundness": null,
			"seed": 1714047342,
			"version": 116,
			"versionNonce": 297110322,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1794943888540,
			"created": 1794943835604,
			"locked": false,
			"text": "Cat5e - max 100Gbps - 100m ",
			"rawText": "Cat5e - max 100Gbps - 100m ",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Cat5e - max 100Gbps - 100m ",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "AmmcdWTt",
			"type": "text",
			"x": 171.47063767320014,
			"y": 427.76603118380575,
			"width": 259.4798583984375,
			"height": 25,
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
			"index": "ap",
			"roundness": null,
			"seed": 927602862,
			"version": 49,
			"versionNonce": 43500718,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1794943879646,
			"created": 1794943859832,
			"locked": false,
			"text": "Cat6 - max 10Gbps - 100m",
			"rawText": "Cat6 - max 10Gbps - 100m",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Cat6 - max 10Gbps - 100m",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "BeQlkdWgjrZsese2tnLvm",
			"type": "freedraw",
			"x": 59.47066819077827,
			"y": 439.76607696017294,
			"width": 90,
			"height": 44.00005340576172,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "aq",
			"roundness": null,
			"seed": 1289071538,
			"version": 17,
			"versionNonce": 1486344814,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1794943892069,
			"created": 1794943891805,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					-1.999969482421875,
					0
				],
				[
					0,
					0
				],
				[
					8.000030517578125,
					-2.0000457763671875
				],
				[
					16.00006103515625,
					-7.0000457763671875
				],
				[
					25,
					-12.000045776367188
				],
				[
					38.99993896484375,
					-20
				],
				[
					53.000030517578125,
					-26.00006103515625
				],
				[
					68.00003051757812,
					-32.00004577636719
				],
				[
					78.99993896484375,
					-37.00004577636719
				],
				[
					85,
					-40.000038146972656
				],
				[
					86.00006103515625,
					-41.000022888183594
				],
				[
					88.00003051757812,
					-41.000022888183594
				],
				[
					88.00003051757812,
					-42.00004577636719
				],
				[
					88.00003051757812,
					-44.00005340576172
				],
				[
					88.00003051757812,
					-44.00005340576172
				]
			],
			"pressures": [],
			"simulatePressure": true,
			"strokeOptions": {
				"variability": "constant",
				"streamline": 0.5
			},
			"hasTextLink": false
		},
		{
			"id": "VjA46ZoqvuzwLwJn-6-7M",
			"type": "freedraw",
			"x": 62.470698708356394,
			"y": 440.7660617013839,
			"width": 106.99996948242188,
			"height": 0.9999847412109375,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "ar",
			"roundness": null,
			"seed": 2010943214,
			"version": 18,
			"versionNonce": 1362228014,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1794943893139,
			"created": 1794943892797,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					-1.00006103515625,
					-0.9999847412109375
				],
				[
					5,
					-0.9999847412109375
				],
				[
					13.000030517578125,
					-0.9999847412109375
				],
				[
					21.999969482421875,
					-0.9999847412109375
				],
				[
					35,
					-0.9999847412109375
				],
				[
					46.999969482421875,
					-0.9999847412109375
				],
				[
					58.000030517578125,
					-0.9999847412109375
				],
				[
					70,
					-0.9999847412109375
				],
				[
					80,
					-0.9999847412109375
				],
				[
					86.99996948242188,
					-0.9999847412109375
				],
				[
					91.99996948242188,
					-0.9999847412109375
				],
				[
					95.99990844726562,
					-0.9999847412109375
				],
				[
					100.99990844726562,
					-0.9999847412109375
				],
				[
					105,
					-0.9999847412109375
				],
				[
					105.99990844726562,
					-0.9999847412109375
				],
				[
					105.99990844726562,
					-0.9999847412109375
				]
			],
			"pressures": [],
			"simulatePressure": true,
			"strokeOptions": {
				"variability": "constant",
				"streamline": 0.5
			},
			"hasTextLink": false
		},
		{
			"id": "DyOEErJL",
			"type": "text",
			"x": -1017.3221971031669,
			"y": 392.7660499250167,
			"width": 527.8897094726562,
			"height": 25,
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
			"index": "as",
			"roundness": null,
			"seed": 1950702062,
			"version": 127,
			"versionNonce": 1705572914,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1794943924386,
			"created": 1794943899064,
			"locked": false,
			"text": "Wifi 2.4G - Băng tần 2.4GHz - 30m, xuyên tường tốt ",
			"rawText": "Wifi 2.4G - Băng tần 2.4GHz - 30m, xuyên tường tốt ",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Wifi 2.4G - Băng tần 2.4GHz - 30m, xuyên tường tốt ",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "VrTve7Zv",
			"type": "text",
			"x": -1013.7794538795342,
			"y": 443.2660617013839,
			"width": 474.9066467285156,
			"height": 25,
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
			"index": "au",
			"roundness": null,
			"seed": 541468722,
			"version": 139,
			"versionNonce": 2004442286,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1794943951815,
			"created": 1794943928158,
			"locked": false,
			"text": "Wifi 5g - Băng tần 5GHz - 15m, xuyên tường kém",
			"rawText": "Wifi 5g - Băng tần 5GHz - 15m, xuyên tường kém",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Wifi 5g - Băng tần 5GHz - 15m, xuyên tường kém",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "hEN6wvTr",
			"type": "text",
			"x": -1009.5294233619561,
			"y": 496.2660159250167,
			"width": 252.0798797607422,
			"height": 25,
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
			"seed": 1321415534,
			"version": 45,
			"versionNonce": 1881015918,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1794943969732,
			"created": 1794943952947,
			"locked": false,
			"text": "Bluetooth - 2.4GHz - 10m",
			"rawText": "Bluetooth - 2.4GHz - 10m",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Bluetooth - 2.4GHz - 10m",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "7HvhYpDQcHxZ8rJ4tiFeL",
			"type": "freedraw",
			"x": -476.529392844378,
			"y": 397.76603118380575,
			"width": 61.00006103515625,
			"height": 21.999969482421875,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "aw",
			"roundness": null,
			"seed": 1650836206,
			"version": 16,
			"versionNonce": 1835103470,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1794943974147,
			"created": 1794943973905,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					0.9999847412109375
				],
				[
					5,
					4.0000152587890625
				],
				[
					11.00006103515625,
					5.9999847412109375
				],
				[
					20,
					7.9999542236328125
				],
				[
					27.000045776367188,
					10.999984741210938
				],
				[
					33.000030517578125,
					11.999969482421875
				],
				[
					40,
					14.000015258789062
				],
				[
					46.00006103515625,
					16.999969482421875
				],
				[
					51.00006103515625,
					17.999954223632812
				],
				[
					57.00004577636719,
					19.000015258789062
				],
				[
					58.000030517578125,
					20.999984741210938
				],
				[
					61.00006103515625,
					20.999984741210938
				],
				[
					61.00006103515625,
					21.999969482421875
				],
				[
					61.00006103515625,
					21.999969482421875
				]
			],
			"pressures": [],
			"simulatePressure": true,
			"strokeOptions": {
				"variability": "constant",
				"streamline": 0.5
			},
			"hasTextLink": false
		},
		{
			"id": "dTNthWp5GS5oQPiOV7WMR",
			"type": "freedraw",
			"x": -508.52936232679986,
			"y": 454.7660006662276,
			"width": 95,
			"height": 34.00001525878906,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "ax",
			"roundness": null,
			"seed": 1937740142,
			"version": 15,
			"versionNonce": 1554503858,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1794943975030,
			"created": 1794943974715,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					-0.9999847412109375,
					0
				],
				[
					5,
					-2.9999542236328125
				],
				[
					15,
					-5
				],
				[
					26.999969482421875,
					-11.999969482421875
				],
				[
					41.999969482421875,
					-16.999969482421875
				],
				[
					56.999969482421875,
					-21.999969482421875
				],
				[
					71.99996948242188,
					-25
				],
				[
					84.00001525878906,
					-27.999954223632812
				],
				[
					91.99996948242188,
					-31.999969482421875
				],
				[
					93.00003051757812,
					-31.999969482421875
				],
				[
					94.00001525878906,
					-32.99995422363281
				],
				[
					94.00001525878906,
					-34.00001525878906
				],
				[
					94.00001525878906,
					-34.00001525878906
				]
			],
			"pressures": [],
			"simulatePressure": true,
			"strokeOptions": {
				"variability": "constant",
				"streamline": 0.5
			},
			"hasTextLink": false
		},
		{
			"id": "EXI6KRS2L7sXfmXSWhGut",
			"type": "freedraw",
			"x": -721.529392844378,
			"y": 504.7660006662276,
			"width": 303.0000305175781,
			"height": 78.99993896484375,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "ay",
			"roundness": null,
			"seed": 428528690,
			"version": 47,
			"versionNonce": 1727462318,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1794943977389,
			"created": 1794943976686,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					-0.9999847412109375,
					0
				],
				[
					-0.9999847412109375,
					0.9999847412109375
				],
				[
					2.0000457763671875,
					0.9999847412109375
				],
				[
					10,
					0.9999847412109375
				],
				[
					22.000045776367188,
					0.9999847412109375
				],
				[
					42.00004577636719,
					0.9999847412109375
				],
				[
					66.00006103515625,
					0.9999847412109375
				],
				[
					95,
					0.9999847412109375
				],
				[
					123.00003051757812,
					0.9999847412109375
				],
				[
					153.00003051757812,
					-1.999969482421875
				],
				[
					180,
					-7.9999542236328125
				],
				[
					202.0000457763672,
					-14.000015258789062
				],
				[
					220,
					-21.999969482421875
				],
				[
					236.00006103515625,
					-27.999954223632812
				],
				[
					250,
					-35
				],
				[
					260,
					-41.999969482421875
				],
				[
					265,
					-46.999969482421875
				],
				[
					267.0000457763672,
					-49.00001525878906
				],
				[
					270,
					-52.99995422363281
				],
				[
					272.0000457763672,
					-54.00001525878906
				],
				[
					273.0000305175781,
					-56.999969482421875
				],
				[
					275,
					-56.999969482421875
				],
				[
					276.00006103515625,
					-60
				],
				[
					278.0000305175781,
					-61.999969482421875
				],
				[
					281.00006103515625,
					-62.99995422363281
				],
				[
					282.0000457763672,
					-62.99995422363281
				],
				[
					283.0000305175781,
					-64.00001525878906
				],
				[
					285,
					-65
				],
				[
					286.00006103515625,
					-66.99996948242188
				],
				[
					288.0000305175781,
					-66.99996948242188
				],
				[
					288.0000305175781,
					-67.99995422363281
				],
				[
					290,
					-67.99995422363281
				],
				[
					291.00006103515625,
					-70
				],
				[
					292.0000457763672,
					-71.99996948242188
				],
				[
					295,
					-72.99995422363281
				],
				[
					296.00006103515625,
					-72.99995422363281
				],
				[
					297.0000457763672,
					-72.99995422363281
				],
				[
					297.0000457763672,
					-74.00001525878906
				],
				[
					298.0000305175781,
					-74.00001525878906
				],
				[
					298.0000305175781,
					-75
				],
				[
					300,
					-75
				],
				[
					301.00006103515625,
					-76.99996948242188
				],
				[
					302.0000457763672,
					-76.99996948242188
				],
				[
					302.0000457763672,
					-77.99995422363281
				],
				[
					302.0000457763672,
					-77.99995422363281
				]
			],
			"pressures": [],
			"simulatePressure": true,
			"strokeOptions": {
				"variability": "constant",
				"streamline": 0.5
			},
			"hasTextLink": false
		},
		{
			"id": "1apPyFbH",
			"type": "rectangle",
			"x": -1146.242188004134,
			"y": -176.96214170531687,
			"width": 1940.0001017252607,
			"height": 954.6666463216147,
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
			"index": "az",
			"roundness": {
				"type": 3
			},
			"seed": 281272690,
			"version": 98,
			"versionNonce": 1931985902,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1794944262922,
			"created": 1794944221483,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "uBEEsr8L",
			"type": "text",
			"x": -1096.2422897293945,
			"y": -148.79553607380643,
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
			"groupIds": [],
			"frameId": null,
			"index": "b01",
			"roundness": null,
			"seed": 1379536306,
			"version": 28,
			"versionNonce": 772465454,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1794944234311,
			"created": 1794944226331,
			"locked": false,
			"text": "Physical layer",
			"rawText": "Physical layer",
			"fontSize": 36,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Physical layer",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "4xjV4xjp",
			"type": "text",
			"x": -201.45409032776195,
			"y": 209.59318561728696,
			"width": 67.71995544433594,
			"height": 25,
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
			"index": "b02",
			"roundness": null,
			"seed": 189953518,
			"version": 19,
			"versionNonce": 1903085618,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1794944309570,
			"created": 1794944286048,
			"locked": false,
			"text": "Router",
			"rawText": "Router",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Router",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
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
			"x": -525.1715345086436,
			"y": 1132.6321111795571,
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
			"index": "b03",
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
			"x": -530.7168433630118,
			"y": 1175.7070764963812,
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
			"index": "b04",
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
			"x": -480.3490357569191,
			"y": 1179.1315166735662,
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
			"index": "b05",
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
			"x": -502.03715687908914,
			"y": 1171.9972663044305,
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
			"index": "b06",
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
			"x": -520.1783668599585,
			"y": 1137.1163372500127,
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
			"index": "b07",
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
			"id": "pPknvp55",
			"type": "text",
			"x": -363.0835374299045,
			"y": 1088.6432836003482,
			"width": 373.68280029296875,
			"height": 125,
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
			"index": "b08",
			"roundness": null,
			"seed": 1629406318,
			"version": 203,
			"versionNonce": 1564282610,
			"isDeleted": false,
			"boundElements": [
				{
					"id": "rCC4j3T1",
					"type": "arrow"
				}
			],
			"updated": 1794944472070,
			"created": 1794944392843,
			"locked": false,
			"text": "MAC address -> 6 bytes -> 6 cặp hex \n\n a4:83:e7:  5b:c8:91\n└─OUI─┘ └─Serial─┘\n (24 bit)  (24 bit)",
			"rawText": "MAC address -> 6 bytes -> 6 cặp hex \n\n a4:83:e7:  5b:c8:91\n└─OUI─┘ └─Serial─┘\n (24 bit)  (24 bit)",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "MAC address -> 6 bytes -> 6 cặp hex \n\n a4:83:e7:  5b:c8:91\n└─OUI─┘ └─Serial─┘\n (24 bit)  (24 bit)",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "rCC4j3T1",
			"type": "arrow",
			"x": -461.0304958481801,
			"y": 1151.966661027451,
			"width": 91.94695841827564,
			"height": 0.7612049855977148,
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
			"roundness": {
				"type": 2
			},
			"seed": 1118552306,
			"version": 95,
			"versionNonce": 1482842290,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1794944472070,
			"created": 1794944467804,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					91.94695841827564,
					-0.7612049855977148
				]
			],
			"startBinding": {
				"elementId": "yUu1wVXXYax7l1rxf3wP_",
				"mode": "orbit",
				"fixedPoint": [
					1.0000000000000004,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "pPknvp55",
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
			"x": -1023.9844821835012,
			"y": 1296.7489496011967,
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
			"index": "b0A",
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
					"id": "untdI9Lb",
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
			"x": -951.4771553108442,
			"y": 1125.2294294530293,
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
			"index": "b0G",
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
			"x": -951.0005234309217,
			"y": 1147.271072094458,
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
			"index": "b0H",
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
			"x": -950.6095743214075,
			"y": 1147.571198396899,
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
			"index": "b0I",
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
			"x": -912.0343801905854,
			"y": 1179.0783826135994,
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
			"index": "b0J",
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
			"x": -909.4234996973371,
			"y": 1143.6545532073114,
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
			"index": "b0K",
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
			"x": -924.757823490914,
			"y": 1153.7650093552845,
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
			"index": "b0L",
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
			"x": -905.5913559685594,
			"y": 1160.4960902113498,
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
			"index": "b0M",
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
			"x": -891.2165053267925,
			"y": 1151.3692009149902,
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
			"index": "b0N",
			"frameId": null,
			"roundness": null,
			"created": 1795036163499,
			"link": null,
			"hasTextLink": false,
			"locked": false,
			"polygon": false
		},
		{
			"id": "ssBuHrT3",
			"type": "text",
			"x": -52.79395261658857,
			"y": 1234.1738840297903,
			"width": 800,
			"height": 300,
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
			"seed": 710640942,
			"version": 515,
			"versionNonce": 1968892658,
			"isDeleted": false,
			"boundElements": [
				{
					"id": "RXiY5u9d",
					"type": "arrow"
				}
			],
			"updated": 1795037491355,
			"created": 1795036351529,
			"locked": false,
			"text": "Preamble - 8 bytes - Sync clock\n\nDstMAC \n\nSrcMAC \n\nEtherType - 2 bytes - Payload bên trong là gì? 0x0800 = IPv4, 0x86DD = IPv6,\n0x0806 = ARP\n\nPayload - MAX 1500bytes \n\nFCS - 4 bytes - Checksum CRC32 — phát hiện lỗi truyền",
			"rawText": "Preamble - 8 bytes - Sync clock\n\nDstMAC \n\nSrcMAC \n\nEtherType - 2 bytes - Payload bên trong là gì? 0x0800 = IPv4, 0x86DD = IPv6, 0x0806 = ARP\n\nPayload - MAX 1500bytes \n\nFCS - 4 bytes - Checksum CRC32 — phát hiện lỗi truyền",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Preamble - 8 bytes - Sync clock\n\nDstMAC \n\nSrcMAC \n\nEtherType - 2 bytes - Payload bên trong là gì? 0x0800 = IPv4, 0x86DD = IPv6, 0x0806 = ARP\n\nPayload - MAX 1500bytes \n\nFCS - 4 bytes - Checksum CRC32 — phát hiện lỗi truyền",
			"autoResize": false,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "RXiY5u9d",
			"type": "arrow",
			"x": -168.9844821835012,
			"y": 1371.3210172509087,
			"width": 110.19052956691263,
			"height": 1.049888932638396,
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
			"index": "b0Y",
			"roundness": {
				"type": 2
			},
			"seed": 1703424050,
			"version": 549,
			"versionNonce": 1567718446,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795037489673,
			"created": 1795036426278,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					110.19052956691263,
					1.049888932638396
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
				"elementId": "ssBuHrT3",
				"mode": "orbit",
				"fixedPoint": [
					0.4728616956921975,
					0.4728616956921978
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false,
			"hasTextLink": false
		},
		{
			"id": "BeaiMEvr",
			"type": "text",
			"x": -757.2545667535387,
			"y": 1128.6432842451861,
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
			"index": "b0a",
			"roundness": null,
			"seed": 1247010798,
			"version": 36,
			"versionNonce": 988880750,
			"isDeleted": false,
			"boundElements": [
				{
					"id": "kIxbZ3do",
					"type": "arrow"
				},
				{
					"id": "2woMKIas",
					"type": "arrow"
				},
				{
					"id": "4lLEsMQa",
					"type": "arrow"
				}
			],
			"updated": 1795037859480,
			"created": 1795036525182,
			"locked": false,
			"text": "Frame",
			"rawText": "Frame",
			"fontSize": 36,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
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
			"x": -867.8779360305261,
			"y": 1152.682616517632,
			"width": 104.62336927698743,
			"height": 1.4515859051105053,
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
			"index": "b0b",
			"roundness": {
				"type": 2
			},
			"seed": 764814382,
			"version": 69,
			"versionNonce": 2050917102,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795037859480,
			"created": 1795036528258,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					104.62336927698743,
					-1.4515859051105053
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
				"elementId": "BeaiMEvr",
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
			"x": -650.130604351195,
			"y": 1151.187577558844,
			"width": 118.95906984255146,
			"height": 0.7889625964537572,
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
			"roundness": {
				"type": 2
			},
			"seed": 256677934,
			"version": 58,
			"versionNonce": 1344031662,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795036542934,
			"created": 1795036531428,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					118.95906984255146,
					0.7889625964537572
				]
			],
			"startBinding": {
				"elementId": "BeaiMEvr",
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
			"x": -701.4536533128302,
			"y": 1179.6432842451861,
			"width": 96.82525128603197,
			"height": 111.1056653560106,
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
			"index": "b0d",
			"roundness": {
				"type": 2
			},
			"seed": 550120046,
			"version": 84,
			"versionNonce": 211440878,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795036545230,
			"created": 1795036533231,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					96.82525128603197,
					111.1056653560106
				]
			],
			"startBinding": {
				"elementId": "BeaiMEvr",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					1
				]
			},
			"endBinding": {
				"elementId": "zK6hTMqN",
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
			"id": "gvpRVlnm",
			"type": "text",
			"x": -815.1864892951255,
			"y": 1736.5801699896385,
			"width": 445.60784912109375,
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
			"index": "b0f",
			"roundness": null,
			"seed": 667408366,
			"version": 160,
			"versionNonce": 1160679790,
			"isDeleted": false,
			"boundElements": [
				{
					"id": "untdI9Lb",
					"type": "arrow"
				},
				{
					"id": "UHEEYRCD",
					"type": "arrow"
				},
				{
					"id": "OYzTW0gw",
					"type": "arrow"
				}
			],
			"updated": 1795037923785,
			"created": 1795036573270,
			"locked": false,
			"text": "How to know Src MAC ???",
			"rawText": "How to know Src MAC ???",
			"fontSize": 36,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "How to know Src MAC ???",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "untdI9Lb",
			"type": "arrow",
			"x": -599.2538981357349,
			"y": 1451.7489496011967,
			"width": 6.7702101383021045,
			"height": 278.83122038844203,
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
			"index": "b0g",
			"roundness": {
				"type": 2
			},
			"seed": 1756025134,
			"version": 119,
			"versionNonce": 1671238894,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795036602679,
			"created": 1795036599309,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					6.7702101383021045,
					278.83122038844203
				]
			],
			"startBinding": {
				"elementId": "zK6hTMqN",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					1
				]
			},
			"endBinding": {
				"elementId": "gvpRVlnm",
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
			"id": "7gt7G8pm",
			"type": "text",
			"x": -154.6730955469221,
			"y": 1736.580169923003,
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
			"index": "b0h",
			"roundness": null,
			"seed": 621204398,
			"version": 66,
			"versionNonce": 1440450802,
			"isDeleted": false,
			"boundElements": [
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
				}
			],
			"updated": 1795037928151,
			"created": 1795036605983,
			"locked": false,
			"text": "ARP - Address resolution protocol",
			"rawText": "ARP - Address resolution protocol",
			"fontSize": 36,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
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
			"x": -363.57864017403176,
			"y": 1759.0846699877777,
			"width": 202.9055446271097,
			"height": 6.291406862146687e-8,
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
			"roundness": {
				"type": 2
			},
			"seed": 1747383022,
			"version": 41,
			"versionNonce": 771921006,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795036623881,
			"created": 1795036621994,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					202.9055446271097,
					-6.291406862146687e-8
				]
			],
			"startBinding": {
				"elementId": "gvpRVlnm",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "7gt7G8pm",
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
			"id": "OQ7cITn6",
			"type": "image",
			"x": 602.5441668564632,
			"y": 1513.4227701173477,
			"width": 762,
			"height": 494,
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
			"index": "b0j",
			"roundness": null,
			"seed": 2000325170,
			"version": 126,
			"versionNonce": 858446962,
			"isDeleted": false,
			"boundElements": [
				{
					"id": "pbJltxZ9",
					"type": "arrow"
				}
			],
			"updated": 1795036636776,
			"created": 1795036629920,
			"link": null,
			"locked": false,
			"status": "pending",
			"fileId": "ca84a3a445ab112c913b42202c126e010a262d54",
			"scale": [
				1,
				1
			],
			"crop": null,
			"hasTextLink": false
		},
		{
			"id": "pbJltxZ9",
			"type": "arrow",
			"x": 456.8826905858904,
			"y": 1759.1395619191169,
			"width": 139.66147627057285,
			"height": 1.2777162021168351,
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
			"index": "b0v",
			"roundness": {
				"type": 2
			},
			"seed": 1378393266,
			"version": 41,
			"versionNonce": 2019164850,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795036636776,
			"created": 1795036635799,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					139.66147627057285,
					1.2777162021168351
				]
			],
			"startBinding": {
				"elementId": "7gt7G8pm",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "OQ7cITn6",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"hasTextLink": false
		},
		{
			"id": "DP7Fpyh1",
			"type": "text",
			"x": 1466.7091219981335,
			"y": 1633.7464804387128,
			"width": 800,
			"height": 250,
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
			"index": "b0w",
			"roundness": null,
			"seed": 1209248818,
			"version": 80,
			"versionNonce": 1221995186,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795036731150,
			"created": 1795036716614,
			"locked": false,
			"text": "ARP Request: Máy bạn gửi 1 Ethernet frame với Dst MAC = FF:FF:FF:FF:FF:FF\n(broadcast — ai cũng nhận). Trong payload: \"Ai có IP 192.168.1.5? Trả MAC về\ncho aa:aa:aa\".\nTất cả máy LAN nhận, nhưng chỉ máy có IP 192.168.1.5 mới trả lời. Các máy khác\nbỏ qua.\nARP Reply: Máy bố gửi unicast về máy bạn: \"Tao là 192.168.1.5, MAC = bb:bb:bb\".\nMáy bạn cache cặp này vào ARP table (mặc định lưu vài phút), không cần hỏi lại\nlần sau.\nBây giờ máy bạn có thể gói IP packet vào Ethernet frame với Dst MAC đúng và\ngửi.",
			"rawText": "ARP Request: Máy bạn gửi 1 Ethernet frame với Dst MAC = FF:FF:FF:FF:FF:FF (broadcast — ai cũng nhận). Trong payload: \"Ai có IP 192.168.1.5? Trả MAC về cho aa:aa:aa\".\nTất cả máy LAN nhận, nhưng chỉ máy có IP 192.168.1.5 mới trả lời. Các máy khác bỏ qua.\nARP Reply: Máy bố gửi unicast về máy bạn: \"Tao là 192.168.1.5, MAC = bb:bb:bb\".\nMáy bạn cache cặp này vào ARP table (mặc định lưu vài phút), không cần hỏi lại lần sau.\nBây giờ máy bạn có thể gói IP packet vào Ethernet frame với Dst MAC đúng và gửi.",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "ARP Request: Máy bạn gửi 1 Ethernet frame với Dst MAC = FF:FF:FF:FF:FF:FF (broadcast — ai cũng nhận). Trong payload: \"Ai có IP 192.168.1.5? Trả MAC về cho aa:aa:aa\".\nTất cả máy LAN nhận, nhưng chỉ máy có IP 192.168.1.5 mới trả lời. Các máy khác bỏ qua.\nARP Reply: Máy bố gửi unicast về máy bạn: \"Tao là 192.168.1.5, MAC = bb:bb:bb\".\nMáy bạn cache cặp này vào ARP table (mặc định lưu vài phút), không cần hỏi lại lần sau.\nBây giờ máy bạn có thể gói IP packet vào Ethernet frame với Dst MAC đúng và gửi.",
			"autoResize": false,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "vDwxXs2z",
			"type": "text",
			"x": -809.5802170632187,
			"y": 2072.411389925537,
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
			"index": "b0y",
			"roundness": null,
			"seed": 277672430,
			"version": 249,
			"versionNonce": 385899314,
			"isDeleted": false,
			"boundElements": [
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
			"updated": 1795037057015,
			"created": 1795037002214,
			"locked": false,
			"text": "3 types of sending Frame",
			"rawText": "3 types of sending Frame",
			"fontSize": 36,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "3 types of sending Frame",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false
		},
		{
			"id": "OYzTW0gw",
			"type": "arrow",
			"x": -592.2327434422683,
			"y": 1787.5801699896388,
			"width": 4.891652614815598,
			"height": 278.8312199358984,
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
			"index": "b0z",
			"roundness": {
				"type": 2
			},
			"seed": 706588338,
			"version": 38,
			"versionNonce": 248542446,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1795037923044,
			"created": 1795037020129,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					4.891652614815598,
					278.8312199358984
				]
			],
			"startBinding": {
				"elementId": "gvpRVlnm",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					1
				]
			},
			"endBinding": {
				"elementId": "vDwxXs2z",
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
			"id": "MPTZbwF0",
			"type": "text",
			"x": -1259.3200466178046,
			"y": 2359.8167338326584,
			"width": 132.33595275878906,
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
			"index": "b11",
			"roundness": null,
			"seed": 465334450,
			"version": 43,
			"versionNonce": 65822830,
			"isDeleted": false,
			"boundElements": [
				{
					"id": "qDPFzUN3",
					"type": "arrow"
				},
				{
					"id": "2mULv6Qe",
					"type": "arrow"
				}
			],
			"updated": 1795039424798,
			"created": 1795037031678,
			"locked": false,
			"text": "Unicast",
			"rawText": "Unicast",
			"fontSize": 36,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Unicast",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false
		},
		{
			"id": "sJlGvdpK",
			"type": "text",
			"x": -685.7418969365685,
			"y": 2366.8659208085237,
			"width": 199.07992553710938,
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
			"index": "b12",
			"roundness": null,
			"seed": 1559014062,
			"version": 55,
			"versionNonce": 266049262,
			"isDeleted": false,
			"boundElements": [
				{
					"id": "2Iu6WgDk",
					"type": "arrow"
				},
				{
					"id": "Po3N21Cj",
					"type": "arrow"
				}
			],
			"updated": 1795037522408,
			"created": 1795037036887,
			"locked": false,
			"text": "Broadcast ",
			"rawText": "Broadcast ",
			"fontSize": 36,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Broadcast ",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false
		},
		{
			"id": "BkU3Gxr4",
			"type": "text",
			"x": -134.0099184895271,
			"y": 2366.8659212869225,
			"width": 162.4319305419922,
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
			"index": "b13",
			"roundness": null,
			"seed": 2039250542,
			"version": 48,
			"versionNonce": 1312895794,
			"isDeleted": false,
			"boundElements": [
				{
					"id": "iSKdLkdb",
					"type": "arrow"
				},
				{
					"id": "k1AXnCfu",
					"type": "arrow"
				}
			],
			"updated": 1795037561757,
			"created": 1795037046126,
			"locked": false,
			"text": "Multicast",
			"rawText": "Multicast",
			"fontSize": 36,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Multicast",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false
		},
		{
			"id": "qDPFzUN3",
			"type": "arrow",
			"x": -602.2330988593636,
			"y": 2123.411389925537,
			"width": 575.9084692444629,
			"height": 230.40534390712173,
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
			"index": "b14",
			"roundness": {
				"type": 2
			},
			"seed": 1738051250,
			"version": 70,
			"versionNonce": 883040942,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1795039424799,
			"created": 1795037052807,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					-575.9084692444629,
					230.40534390712173
				]
			],
			"startBinding": {
				"elementId": "vDwxXs2z",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					1
				]
			},
			"endBinding": {
				"elementId": "MPTZbwF0",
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
			"id": "2Iu6WgDk",
			"type": "arrow",
			"x": -587.2104837174286,
			"y": 2123.411389925537,
			"width": 1.0031109393423776,
			"height": 237.45453088298655,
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
			"index": "b15",
			"roundness": {
				"type": 2
			},
			"seed": 2010119922,
			"version": 65,
			"versionNonce": 683690350,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1795037067686,
			"created": 1795037055149,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					1.0031109393423776,
					237.45453088298655
				]
			],
			"startBinding": {
				"elementId": "vDwxXs2z",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					1
				]
			},
			"endBinding": {
				"elementId": "sJlGvdpK",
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
			"id": "iSKdLkdb",
			"type": "arrow",
			"x": -574.3807873418144,
			"y": 2123.411389925537,
			"width": 508.74803433809683,
			"height": 237.45453136138485,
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
			"index": "b16",
			"roundness": {
				"type": 2
			},
			"seed": 1120513522,
			"version": 65,
			"versionNonce": 251570546,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1795037070514,
			"created": 1795037057015,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					508.74803433809683,
					237.45453136138485
				]
			],
			"startBinding": {
				"elementId": "vDwxXs2z",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					1
				]
			},
			"endBinding": {
				"elementId": "BkU3Gxr4",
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
			"id": "PWKBhqrM",
			"type": "text",
			"x": -1328.9225522282225,
			"y": 2587.626837989389,
			"width": 266.53802490234375,
			"height": 25,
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
			"index": "b17",
			"roundness": null,
			"seed": 301560302,
			"version": 175,
			"versionNonce": 331011118,
			"isDeleted": false,
			"boundElements": [
				{
					"id": "2mULv6Qe",
					"type": "arrow"
				},
				{
					"id": "PylunEwX",
					"type": "arrow"
				}
			],
			"updated": 1795037511081,
			"created": 1795037468036,
			"locked": false,
			"text": "Gửi cho 1 thiết bị duy nhất",
			"rawText": "Gửi cho 1 thiết bị duy nhất",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Gửi cho 1 thiết bị duy nhất",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false
		},
		{
			"id": "2mULv6Qe",
			"type": "arrow",
			"x": -1191.282827197438,
			"y": 2404.4476659743827,
			"width": 4.201769932948309,
			"height": 177.17917201500632,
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
			"index": "b18",
			"roundness": {
				"type": 2
			},
			"seed": 1646079794,
			"version": 98,
			"versionNonce": 1172675822,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1795039424799,
			"created": 1795037479365,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					-4.201769932948309,
					177.17917201500632
				]
			],
			"startBinding": {
				"elementId": "MPTZbwF0",
				"mode": "inside",
				"fixedPoint": [
					0.5141249826823632,
					0.9917984920383182
				]
			},
			"endBinding": {
				"elementId": "PWKBhqrM",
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
			"id": "qlXOiFi0",
			"type": "text",
			"x": -1433.444939621585,
			"y": 2741.416453672331,
			"width": 474.66363525390625,
			"height": 25,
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
			"index": "b19",
			"roundness": null,
			"seed": 268862766,
			"version": 51,
			"versionNonce": 1502924206,
			"isDeleted": false,
			"boundElements": [
				{
					"id": "PylunEwX",
					"type": "arrow"
				}
			],
			"updated": 1795037512906,
			"created": 1795037504669,
			"locked": false,
			"text": "DstMAC: MAC bình thường (vd aa:bb:cc:11:22:33)",
			"rawText": "DstMAC: MAC bình thường (vd aa:bb:cc:11:22:33)",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "DstMAC: MAC bình thường (vd aa:bb:cc:11:22:33)",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false
		},
		{
			"id": "PylunEwX",
			"type": "arrow",
			"x": -1195.6473272028793,
			"y": 2618.626837989389,
			"width": 0.3978871999081548,
			"height": 116.78961568294199,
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
			"index": "b1A",
			"roundness": {
				"type": 2
			},
			"seed": 450446702,
			"version": 61,
			"versionNonce": 1361887534,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1795037512853,
			"created": 1795037511080,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					-0.3978871999081548,
					116.78961568294199
				]
			],
			"startBinding": {
				"elementId": "PWKBhqrM",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					1
				]
			},
			"endBinding": {
				"elementId": "qlXOiFi0",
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
			"id": "5IDeCJHC",
			"type": "text",
			"x": -734.8315137607633,
			"y": 2575.1268384466953,
			"width": 300.45465087890625,
			"height": 25,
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
			"index": "b1B",
			"roundness": null,
			"seed": 523796718,
			"version": 42,
			"versionNonce": 2069434674,
			"isDeleted": false,
			"boundElements": [
				{
					"id": "Po3N21Cj",
					"type": "arrow"
				},
				{
					"id": "zFuo5d1L",
					"type": "arrow"
				}
			],
			"updated": 1795037540359,
			"created": 1795037517173,
			"locked": false,
			"text": "Gửi cho Tất cả máy trong LAN",
			"rawText": "Gửi cho Tất cả máy trong LAN",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Gửi cho Tất cả máy trong LAN",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false
		},
		{
			"id": "Po3N21Cj",
			"type": "arrow",
			"x": -586.1229348751355,
			"y": 2417.8659208085237,
			"width": 1.4897007185885514,
			"height": 151.26091763817158,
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
			"index": "b1C",
			"roundness": {
				"type": 2
			},
			"seed": 183439406,
			"version": 56,
			"versionNonce": 952702894,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1795037526017,
			"created": 1795037522408,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					1.4897007185885514,
					151.26091763817158
				]
			],
			"startBinding": {
				"elementId": "sJlGvdpK",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					1
				]
			},
			"endBinding": {
				"elementId": "5IDeCJHC",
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
			"id": "KbBsTwJo",
			"type": "text",
			"x": -724.9053012906742,
			"y": 2728.602164820195,
			"width": 277.259765625,
			"height": 25,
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
			"index": "b1D",
			"roundness": null,
			"seed": 313942770,
			"version": 52,
			"versionNonce": 1901827826,
			"isDeleted": false,
			"boundElements": [
				{
					"id": "zFuo5d1L",
					"type": "arrow"
				},
				{
					"id": "IZgLCmCN",
					"type": "arrow"
				}
			],
			"updated": 1795037584314,
			"created": 1795037532529,
			"locked": false,
			"text": "DstMAC: FF:FF:FF:FF:FF:FF",
			"rawText": "DstMAC: FF:FF:FF:FF:FF:FF",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "DstMAC: FF:FF:FF:FF:FF:FF",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false
		},
		{
			"id": "zFuo5d1L",
			"type": "arrow",
			"x": -584.6523002593267,
			"y": 2606.1268384466953,
			"width": 1.5172348391806736,
			"height": 116.47532637349923,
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
			"index": "b1E",
			"roundness": {
				"type": 2
			},
			"seed": 1875289074,
			"version": 77,
			"versionNonce": 1298837106,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1795037543507,
			"created": 1795037540359,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					-1.5172348391806736,
					116.47532637349923
				]
			],
			"startBinding": {
				"elementId": "5IDeCJHC",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					1
				]
			},
			"endBinding": {
				"elementId": "KbBsTwJo",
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
			"id": "DQOXM6sm",
			"type": "text",
			"x": -201.28513719674694,
			"y": 2562.6268380003044,
			"width": 309.034912109375,
			"height": 25,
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
			"seed": 1285997234,
			"version": 112,
			"versionNonce": 1012646066,
			"isDeleted": false,
			"boundElements": [
				{
					"id": "k1AXnCfu",
					"type": "arrow"
				},
				{
					"id": "ehQ4xIHA",
					"type": "arrow"
				}
			],
			"updated": 1795037568776,
			"created": 1795037551240,
			"locked": false,
			"text": "Gửi cho 1 nhóm thiết bị đăng ký",
			"rawText": "Gửi cho 1 nhóm thiết bị đăng ký",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Gửi cho 1 nhóm thiết bị đăng ký",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false
		},
		{
			"id": "k1AXnCfu",
			"type": "arrow",
			"x": -52.537292316179666,
			"y": 2417.8659212869225,
			"width": 5.560096956033988,
			"height": 138.7609167133819,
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
			"index": "b1G",
			"roundness": {
				"type": 2
			},
			"seed": 802915826,
			"version": 76,
			"versionNonce": 495269234,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1795037564982,
			"created": 1795037561757,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					5.560096956033988,
					138.7609167133819
				]
			],
			"startBinding": {
				"elementId": "BkU3Gxr4",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					1
				]
			},
			"endBinding": {
				"elementId": "DQOXM6sm",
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
			"id": "QLeffB11",
			"type": "text",
			"x": -187.90998316737512,
			"y": 2711.214937764325,
			"width": 283.722900390625,
			"height": 25,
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
			"seed": 331289266,
			"version": 24,
			"versionNonce": 1243428978,
			"isDeleted": false,
			"boundElements": [
				{
					"id": "ehQ4xIHA",
					"type": "arrow"
				}
			],
			"updated": 1795037571583,
			"created": 1795037566916,
			"locked": false,
			"text": "Dải 01:00:5E:xx:xx:xx (IPv4)",
			"rawText": "Dải 01:00:5E:xx:xx:xx (IPv4)",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Dải 01:00:5E:xx:xx:xx (IPv4)",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false
		},
		{
			"id": "ehQ4xIHA",
			"type": "arrow",
			"x": -46.701987069707144,
			"y": 2593.626838000305,
			"width": 0.6470358065422133,
			"height": 111.58809976402017,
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
			"index": "b1I",
			"roundness": {
				"type": 2
			},
			"seed": 398664562,
			"version": 56,
			"versionNonce": 1518426674,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1795037571583,
			"created": 1795037568776,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					0.6470358065422133,
					111.58809976402017
				]
			],
			"startBinding": {
				"elementId": "DQOXM6sm",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					1
				]
			},
			"endBinding": {
				"elementId": "QLeffB11",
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
			"id": "DwUEeK8A",
			"type": "text",
			"x": -663.4921036854249,
			"y": 2882.077491768917,
			"width": 157.21987915039062,
			"height": 50,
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
			"index": "b1J",
			"roundness": null,
			"seed": 25830702,
			"version": 30,
			"versionNonce": 622680242,
			"isDeleted": false,
			"boundElements": [
				{
					"id": "IZgLCmCN",
					"type": "arrow"
				}
			],
			"updated": 1795037586097,
			"created": 1795037576984,
			"locked": false,
			"text": "- ARP request\n- DHCP discover",
			"rawText": "- ARP request\n- DHCP discover",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "- ARP request\n- DHCP discover",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false
		},
		{
			"id": "IZgLCmCN",
			"type": "arrow",
			"x": -586.1831859346886,
			"y": 2759.6021648201945,
			"width": 1.252237245451056,
			"height": 116.47532694872234,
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
			"index": "b1K",
			"roundness": {
				"type": 2
			},
			"seed": 1217876402,
			"version": 49,
			"versionNonce": 1494446706,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1795037586097,
			"created": 1795037584313,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					1.252237245451056,
					116.47532694872234
				]
			],
			"startBinding": {
				"elementId": "KbBsTwJo",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					1
				]
			},
			"endBinding": {
				"elementId": "DwUEeK8A",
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
			"id": "GukFLRgz",
			"type": "text",
			"x": -1503.2162932618094,
			"y": 1128.0451296816095,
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
			"index": "b1M",
			"roundness": null,
			"seed": 1963381682,
			"version": 118,
			"versionNonce": 2054437230,
			"isDeleted": false,
			"boundElements": [
				{
					"id": "Lgtfjb7z",
					"type": "arrow"
				}
			],
			"updated": 1795037904011,
			"created": 1795037873266,
			"locked": false,
			"text": "Switch = Layer2 (data link)",
			"rawText": "Switch = Layer2 (data link)",
			"fontSize": 36,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Switch = Layer2 (data link)",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false
		},
		{
			"id": "Lgtfjb7z",
			"type": "arrow",
			"x": -1017.9844817383718,
			"y": 1150.746967801513,
			"width": 70.59007300014866,
			"height": 2.3216853816154526,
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
			"index": "b1N",
			"roundness": {
				"type": 2
			},
			"seed": 1555932654,
			"version": 45,
			"versionNonce": 516348846,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1795037904011,
			"created": 1795037902494,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					70.59007300014866,
					2.3216853816154526
				]
			],
			"startBinding": {
				"elementId": "GukFLRgz",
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
					0.05227633845327573,
					0.5057265264567613
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "alxF8MCd",
			"type": "text",
			"x": 394.3560754238777,
			"y": 2248.6095158658177,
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
			"index": "b1O",
			"roundness": null,
			"seed": 880153458,
			"version": 188,
			"versionNonce": 1206719346,
			"isDeleted": false,
			"boundElements": [
				{
					"id": "N9iWhWE4",
					"type": "arrow"
				},
				{
					"id": "sP9SGjeu",
					"type": "arrow"
				}
			],
			"updated": 1795037983827,
			"created": 1795037907835,
			"locked": false,
			"text": "MAC table",
			"rawText": "MAC table",
			"fontSize": 36,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "MAC table",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false
		},
		{
			"id": "N9iWhWE4",
			"type": "arrow",
			"x": 151.18280397753495,
			"y": 1787.5801699230028,
			"width": 237.17327144634282,
			"height": 471.603245764592,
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
			"index": "b1Q",
			"roundness": {
				"type": 2
			},
			"seed": 1345455026,
			"version": 146,
			"versionNonce": 1738396978,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1795037983827,
			"created": 1795037928151,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					237.17327144634282,
					471.603245764592
				]
			],
			"startBinding": {
				"elementId": "7gt7G8pm",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					1
				]
			},
			"endBinding": {
				"elementId": "alxF8MCd",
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
			"id": "BQOd6dRc",
			"type": "text",
			"x": 1535.065184001145,
			"y": 2185.6511645029655,
			"width": 800,
			"height": 150,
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
			"seed": 500099442,
			"version": 222,
			"versionNonce": 1007789618,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795037988093,
			"created": 1795037945178,
			"locked": false,
			"text": "- Nếu Dst MAC đã có trong table → forward chỉ ra đúng cổng đó (unicast).\n\n- Nếu Dst MAC chưa có → flood ra tất cả cổng còn lại (giống Hub) — gọi là\nunknown unicast flooding.\n\n- Nếu Dst MAC = FF:FF:FF:FF:FF:FF (broadcast) → flood ra mọi cổng.",
			"rawText": "- Nếu Dst MAC đã có trong table → forward chỉ ra đúng cổng đó (unicast).\n\n- Nếu Dst MAC chưa có → flood ra tất cả cổng còn lại (giống Hub) — gọi là unknown unicast flooding.\n\n- Nếu Dst MAC = FF:FF:FF:FF:FF:FF (broadcast) → flood ra mọi cổng.",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "- Nếu Dst MAC đã có trong table → forward chỉ ra đúng cổng đó (unicast).\n\n- Nếu Dst MAC chưa có → flood ra tất cả cổng còn lại (giống Hub) — gọi là unknown unicast flooding.\n\n- Nếu Dst MAC = FF:FF:FF:FF:FF:FF (broadcast) → flood ra mọi cổng.",
			"autoResize": false,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false
		},
		{
			"id": "jKARTkx4",
			"type": "image",
			"x": 641.7091221536218,
			"y": 2122.022815705725,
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
			"index": "b1W",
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
			"crop": null
		},
		{
			"id": "sP9SGjeu",
			"type": "arrow",
			"x": 577.3680230557136,
			"y": 2270.7675157219032,
			"width": 58.34109909790823,
			"height": 3.36919987226338,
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
			"index": "b1e",
			"roundness": {
				"type": 2
			},
			"seed": 605503534,
			"version": 173,
			"versionNonce": 2053582258,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1795037985410,
			"created": 1795037977840,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					58.34109909790823,
					-3.36919987226338
				]
			],
			"startBinding": {
				"elementId": "alxF8MCd",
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
			"moveMidPointsWithElement": false
		},
		{
			"type": "ellipse",
			"version": 748,
			"versionNonce": 429322158,
			"isDeleted": false,
			"id": "861hzZwI-sLoz5s-eaozf",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -626.2058842126248,
			"y": 3215.400124534913,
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
			"updated": 1795039460006,
			"index": "b1f",
			"frameId": null,
			"roundness": null,
			"created": 1795039409674,
			"link": null,
			"hasTextLink": false,
			"locked": false
		},
		{
			"type": "line",
			"version": 1392,
			"versionNonce": 623464942,
			"isDeleted": false,
			"id": "PW7AuTnV8duMPZRPAkJ9E",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -625.7292523327023,
			"y": 3237.4417671763426,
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
			"updated": 1795039414885,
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
			"index": "b1g",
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
			"version": 1029,
			"versionNonce": 1413801006,
			"isDeleted": false,
			"id": "nWaA-BjWnL6vNe8sndbgK",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -625.3383032231882,
			"y": 3237.7418934787834,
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
			"updated": 1795039414885,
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
			"index": "b1h",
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
			"version": 993,
			"versionNonce": 917778030,
			"isDeleted": false,
			"id": "6DFzN-BnImgQuzDJMZVeE",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -586.763109092366,
			"y": 3269.2490776954833,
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
			"updated": 1795039414885,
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
			"index": "b1i",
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
			"version": 1666,
			"versionNonce": 423637166,
			"isDeleted": false,
			"id": "yYplTUTmK2LX9qoqSNeGE",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -584.1522285991177,
			"y": 3233.825248289196,
			"strokeColor": "#495057",
			"backgroundColor": "#495057",
			"width": 14.718429540091822,
			"height": 11.844837249656242,
			"seed": 1467666030,
			"groupIds": [
				"edXLW45zGKar_gxgmCJBW"
			],
			"boundElements": [],
			"updated": 1795039414885,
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
			"index": "b1j",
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
			"version": 1672,
			"versionNonce": 1200745198,
			"isDeleted": false,
			"id": "HJgzOJliSRe8aGMb3Tlb8",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -599.4865523926946,
			"y": 3243.9357044371686,
			"strokeColor": "#495057",
			"backgroundColor": "#495057",
			"width": 14.718429540091822,
			"height": 11.844837249656242,
			"seed": 674418862,
			"groupIds": [
				"edXLW45zGKar_gxgmCJBW"
			],
			"boundElements": [],
			"updated": 1795039414885,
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
			"index": "b1k",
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
			"version": 1730,
			"versionNonce": 808607022,
			"isDeleted": false,
			"id": "pqUACtMGmpJ9bu-e7BEPy",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 3.141592653589793,
			"x": -580.32008487034,
			"y": 3250.6667852932346,
			"strokeColor": "#495057",
			"backgroundColor": "#495057",
			"width": 14.718429540091822,
			"height": 11.844837249656242,
			"seed": 523274990,
			"groupIds": [
				"edXLW45zGKar_gxgmCJBW"
			],
			"boundElements": [],
			"updated": 1795039414885,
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
			"index": "b1l",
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
			"version": 1745,
			"versionNonce": 143296366,
			"isDeleted": false,
			"id": "3hNj0KFi5HuBKs8P-o_uB",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 3.141592653589793,
			"x": -565.9452342285731,
			"y": 3241.5398959968747,
			"strokeColor": "#495057",
			"backgroundColor": "#495057",
			"width": 14.718429540091822,
			"height": 11.844837249656242,
			"seed": 1526529326,
			"groupIds": [
				"edXLW45zGKar_gxgmCJBW"
			],
			"boundElements": [],
			"updated": 1795039414885,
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
			"index": "b1m",
			"frameId": null,
			"roundness": null,
			"created": 1795039409675,
			"link": null,
			"hasTextLink": false,
			"locked": false,
			"polygon": false
		},
		{
			"id": "Q1MirGM5",
			"type": "text",
			"x": -1025.5288809524804,
			"y": 3518.8683534130614,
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
			"index": "b1n",
			"roundness": null,
			"seed": 579534386,
			"version": 94,
			"versionNonce": 519877682,
			"isDeleted": false,
			"boundElements": [
				{
					"id": "lAG4wYT2",
					"type": "arrow"
				},
				{
					"id": "5aMeWglv",
					"type": "arrow"
				}
			],
			"updated": 1795039760716,
			"created": 1795039425364,
			"locked": false,
			"text": "Collision Domain",
			"rawText": "Collision Domain",
			"fontSize": 36,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Collision Domain",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": "[[collision-domain-broadcast-domain]]"
		},
		{
			"id": "xm5dt4av",
			"type": "text",
			"x": -274.9073440527019,
			"y": 3520.3333306819814,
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
			"index": "b1p",
			"roundness": null,
			"seed": 1415880882,
			"version": 229,
			"versionNonce": 1207702894,
			"isDeleted": false,
			"boundElements": [
				{
					"id": "zinsk3yD",
					"type": "arrow"
				},
				{
					"id": "QoUObU4Y",
					"type": "arrow"
				}
			],
			"updated": 1795039767256,
			"created": 1795039444870,
			"locked": false,
			"text": "Broadcast Domain",
			"rawText": "Broadcast Domain",
			"fontSize": 36,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Broadcast Domain",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": "[[collision-domain-broadcast-domain]]"
		},
		{
			"id": "lAG4wYT2",
			"type": "arrow",
			"x": -593.4174998445853,
			"y": 3275.6203134027887,
			"width": 287.5615637613571,
			"height": 237.2480400102727,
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
			"index": "b1q",
			"roundness": {
				"type": 2
			},
			"seed": 722156014,
			"version": 57,
			"versionNonce": 857872366,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1795039458946,
			"created": 1795039457897,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					-287.5615637613571,
					237.2480400102727
				]
			],
			"startBinding": {
				"elementId": "861hzZwI-sLoz5s-eaozf",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					0.9999999999999962
				]
			},
			"endBinding": {
				"elementId": "Q1MirGM5",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					0
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false
		},
		{
			"id": "zinsk3yD",
			"type": "arrow",
			"x": -578.0585204155668,
			"y": 3275.252159962377,
			"width": 452.37244127889585,
			"height": 239.08117071960442,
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
			"roundness": {
				"type": 2
			},
			"seed": 670544110,
			"version": 111,
			"versionNonce": 1275665070,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1795039514403,
			"created": 1795039460005,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					452.37244127889585,
					239.08117071960442
				]
			],
			"startBinding": {
				"elementId": "861hzZwI-sLoz5s-eaozf",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					0.9999999999999962
				]
			},
			"endBinding": {
				"elementId": "xm5dt4av",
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
			"id": "Y7cjaicI",
			"type": "text",
			"x": -1171.5878100861278,
			"y": 3674.3544136653295,
			"width": 566.6177368164062,
			"height": 50,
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
			"index": "b1s",
			"roundness": null,
			"seed": 585082862,
			"version": 70,
			"versionNonce": 802491954,
			"isDeleted": false,
			"boundElements": [
				{
					"id": "5aMeWglv",
					"type": "arrow"
				}
			],
			"updated": 1795039493081,
			"created": 1795039478623,
			"locked": false,
			"text": "vùng mạng mà 2 frame có thể \"đụng\" nhau (collision). \nTrong vùng này, tại 1 thời điểm chỉ 1 thiết bị được truyền.",
			"rawText": "vùng mạng mà 2 frame có thể \"đụng\" nhau (collision). \nTrong vùng này, tại 1 thời điểm chỉ 1 thiết bị được truyền.",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "vùng mạng mà 2 frame có thể \"đụng\" nhau (collision). \nTrong vùng này, tại 1 thời điểm chỉ 1 thiết bị được truyền.",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false
		},
		{
			"id": "5aMeWglv",
			"type": "arrow",
			"x": -888.249905622583,
			"y": 3569.868353413061,
			"width": 0.026039341079354017,
			"height": 98.486060252269,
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
			"roundness": {
				"type": 2
			},
			"seed": 260031090,
			"version": 106,
			"versionNonce": 1849194482,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1795039493081,
			"created": 1795039482705,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					0.026039341079354017,
					98.486060252269
				]
			],
			"startBinding": {
				"elementId": "Q1MirGM5",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					1
				]
			},
			"endBinding": {
				"elementId": "Y7cjaicI",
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
			"id": "0N9U8DQp",
			"type": "text",
			"x": -464.9769304358659,
			"y": 3674.3544136301834,
			"width": 703.3678588867188,
			"height": 50,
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
			"index": "b1u",
			"roundness": null,
			"seed": 2130981166,
			"version": 39,
			"versionNonce": 1219668210,
			"isDeleted": false,
			"boundElements": [
				{
					"id": "QoUObU4Y",
					"type": "arrow"
				}
			],
			"updated": 1795039509095,
			"created": 1795039498129,
			"locked": false,
			"text": "vùng mạng mà 1 broadcast frame (Dst MAC = FF:FF:FF:FF:FF:FF) \nlan tới được. Mọi máy trong cùng broadcast domain đều nhận broadcast.",
			"rawText": "vùng mạng mà 1 broadcast frame (Dst MAC = FF:FF:FF:FF:FF:FF) \nlan tới được. Mọi máy trong cùng broadcast domain đều nhận broadcast.",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "vùng mạng mà 1 broadcast frame (Dst MAC = FF:FF:FF:FF:FF:FF) \nlan tới được. Mọi máy trong cùng broadcast domain đều nhận broadcast.",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false
		},
		{
			"id": "QoUObU4Y",
			"type": "arrow",
			"x": -115.32568118193569,
			"y": 3564.4881053458034,
			"width": 1.988167372660385,
			"height": 103.86630828438001,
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
			"index": "b1v",
			"roundness": {
				"type": 2
			},
			"seed": 735775730,
			"version": 109,
			"versionNonce": 1169003758,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1795039514403,
			"created": 1795039507864,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					1.988167372660385,
					103.86630828438001
				]
			],
			"startBinding": {
				"elementId": "xm5dt4av",
				"mode": "inside",
				"fixedPoint": [
					0.49700929135869704,
					0.9812172147516018
				]
			},
			"endBinding": {
				"elementId": "0N9U8DQp",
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
			"id": "Ht9r3To3",
			"type": "arrow",
			"x": 785.5561150557136,
			"y": 2269.717040354107,
			"width": 169.39326682478224,
			"height": 1.3765881683316366,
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
			"index": "b1V",
			"roundness": {
				"type": 2
			},
			"seed": 1421180018,
			"version": 121,
			"versionNonce": 1589282990,
			"isDeleted": true,
			"boundElements": null,
			"updated": 1795037971130,
			"created": 1795037957776,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					169.39326682478224,
					1.3765881683316366
				]
			],
			"startBinding": {
				"elementId": "alxF8MCd",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "BQOd6dRc",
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
			"id": "JgZBuFdG",
			"type": "text",
			"x": -804.5853392518502,
			"y": 2061.055555707566,
			"width": 8,
			"height": 25,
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
			"index": "b1X",
			"roundness": null,
			"seed": 1665506414,
			"version": 4,
			"versionNonce": 1614565042,
			"isDeleted": true,
			"boundElements": null,
			"updated": 1795037968457,
			"created": 1795037000213,
			"locked": false,
			"text": "",
			"rawText": "",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false
		},
		{
			"id": "0Fk8QYjG",
			"type": "text",
			"x": -1077.5936572972043,
			"y": 2352.751964727123,
			"width": 14.399993896484375,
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
			"index": "b1Y",
			"roundness": null,
			"seed": 161026098,
			"version": 13,
			"versionNonce": 192589166,
			"isDeleted": true,
			"boundElements": null,
			"updated": 1795037968457,
			"created": 1795037024029,
			"locked": false,
			"text": "",
			"rawText": "",
			"fontSize": 36,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false
		},
		{
			"id": "753ykJY4",
			"type": "arrow",
			"x": -956.9411186848821,
			"y": 1154.0814454095025,
			"width": 521.2306662834507,
			"height": 126.16090721084197,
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
			"index": "b1Z",
			"roundness": {
				"type": 2
			},
			"seed": 439055602,
			"version": 106,
			"versionNonce": 14919794,
			"isDeleted": true,
			"boundElements": null,
			"updated": 1795037968457,
			"created": 1795037848552,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					-521.2306662834507,
					126.16090721084197
				]
			],
			"startBinding": {
				"elementId": "DbQpurpBGwLNeMphjDQR4",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false
		},
		{
			"id": "scxLDg5s",
			"type": "arrow",
			"x": -821.1864892951255,
			"y": 1759.2835150023648,
			"width": 386.87478570037047,
			"height": 12.821353614344844,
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
			"roundness": {
				"type": 2
			},
			"seed": 48272498,
			"version": 40,
			"versionNonce": 786354094,
			"isDeleted": true,
			"boundElements": null,
			"updated": 1795037968457,
			"created": 1795037915247,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					-386.87478570037047,
					12.821353614344844
				]
			],
			"startBinding": {
				"elementId": "gvpRVlnm",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "alxF8MCd",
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
			"id": "7Cure4Yi",
			"type": "text",
			"x": 678.9387904866385,
			"y": 2203.830605324554,
			"width": 754.63720703125,
			"height": 90,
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
			"index": "b1b",
			"roundness": null,
			"seed": 652510194,
			"version": 31,
			"versionNonce": 1324993074,
			"isDeleted": true,
			"boundElements": null,
			"updated": 1795037968457,
			"created": 1795037942888,
			"link": null,
			"locked": false,
			"text": "Nếu Dst MAC đã có trong table → forward\nchỉ ra đúng cổng đó (unicast).",
			"rawText": "Nếu Dst MAC đã có trong table → forward chỉ ra đúng cổng đó (unicast).",
			"fontSize": 36,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Nếu Dst MAC đã có trong table → forward chỉ ra đúng cổng đó (unicast).",
			"autoResize": false,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "kpMAZwtJ",
			"type": "text",
			"x": 697.6685268147635,
			"y": 2281.330605324554,
			"width": 717.177734375,
			"height": 135,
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
			"seed": 176909358,
			"version": 31,
			"versionNonce": 235186670,
			"isDeleted": true,
			"boundElements": null,
			"updated": 1795037968457,
			"created": 1795037942888,
			"link": null,
			"locked": false,
			"text": "Nếu Dst MAC chưa có → flood ra tất cả\ncổng còn lại (giống Hub) — gọi là unknown\nunicast flooding.",
			"rawText": "Nếu Dst MAC chưa có → flood ra tất cả cổng còn lại (giống Hub) — gọi là unknown unicast flooding.",
			"fontSize": 36,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Nếu Dst MAC chưa có → flood ra tất cả cổng còn lại (giống Hub) — gọi là unknown unicast flooding.",
			"autoResize": false,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "AsexmNug",
			"type": "text",
			"x": 748.7247707112479,
			"y": 2448.830605324554,
			"width": 615.0652465820312,
			"height": 90,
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
			"index": "b1d",
			"roundness": null,
			"seed": 1196635570,
			"version": 31,
			"versionNonce": 1097184242,
			"isDeleted": true,
			"boundElements": null,
			"updated": 1795037968457,
			"created": 1795037942888,
			"link": null,
			"locked": false,
			"text": "Nếu Dst MAC = FF:FF:FF:FF:FF:FF\n(broadcast) → flood ra mọi cổng.",
			"rawText": "Nếu Dst MAC = FF:FF:FF:FF:FF:FF (broadcast) → flood ra mọi cổng.",
			"fontSize": 36,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Nếu Dst MAC = FF:FF:FF:FF:FF:FF (broadcast) → flood ra mọi cổng.",
			"autoResize": false,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "NoxmNm5z",
			"type": "text",
			"x": -469.06198969576735,
			"y": 3515.444701273583,
			"width": 8,
			"height": 25,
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
			"index": "b1o",
			"roundness": null,
			"seed": 782626094,
			"version": 14,
			"versionNonce": 100409966,
			"isDeleted": true,
			"boundElements": null,
			"updated": 1795039444329,
			"created": 1795039441137,
			"locked": false,
			"text": "",
			"rawText": "",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false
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
		"currentItemFontSize": 20,
		"currentItemTextAlign": "left",
		"currentItemStartArrowhead": null,
		"currentItemEndArrowhead": "arrow",
		"currentItemArrowType": "round",
		"currentItemFrameRole": null,
		"scrollX": 1497.4515286622816,
		"scrollY": -2694.0365650751914,
		"zoom": {
			"value": 0.695963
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