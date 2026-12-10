---

excalidraw-plugin: parsed
tags: [excalidraw]

---
==⚠  Switch to EXCALIDRAW VIEW in the MORE OPTIONS menu of this document. ⚠== You can decompress Drawing data with the command palette: 'Decompress current Excalidraw file'. For more info check in plugin settings under 'Saving'


# Excalidraw Data

## Text Elements
JAVAC · chỉ thấy KIỂU KHAI BÁO ^tLo9QfQV

JVM (HotSpot) · lúc chạy ^NZDWrpQr

Class viết trùng method default của interface: javac kiểm gì, JVM ghép gì · D.1.1 mục 6 ^55cLnZxo

class Lab {
    public static void main(String[] args) {
        IShape s = new Circle();
        Circle c = new Circle();
        System.out.println(s.c());   // (1) Circle.c
        System.out.println(c.c());   // (2) Circle.c
    }
}

interface IShape {
    default String c() { return "IShape.c"; }
}

class Circle implements IShape {
    // cùng chữ ký với default IShape.c
    @Override public String c() { return "Circle.c"; }
} ^RODtyq9C

① compile class Circle ^ngz9RR65

c() cùng chữ ký
với IShape.c? ^xFt2XWrJ

khác kiểu tham số
= overload, không đè
default → s.c(), c.c()
vẫn chạy IShape.c ^jIFgSl1o

public? ^seB6fQcg

❌ error: c() in Circle cannot
implement c() in IShape
… weaker access privileges;
was public ^MPSspTyz

✅ override default
(class thắng) ^PIzsn5t3

khác ^Ueh24gDR

cùng ^4m6B8KaO

không ^qRZ8waow

có ^BQZxKTBC

② compile lời gọi — theo kiểu khai báo ^Flmn7SRP

(1) s.c() — s khai báo IShape
→ chốt gọi interface IShape.c ^U0SVWtkn

(2) c.c() — c khai báo Circle
→ chốt gọi virtual Circle.c ^E8AILYJZ

⛔ JAVAC DỪNG
ghi vào .class ^Lzz7osqi

Circle.class: có c()
public, override IShape.c ^0OReZfri

(1) Lab.class: gọi
interface IShape.c ^7mkHKsjq

(2) Lab.class: gọi
virtual Circle.c ^MyfSrSf7

JVM nạp Circle (1 lần): ghép itable / vtable
theo tên + chữ ký → ô c trỏ Circle.c ^Tb2AuWUD

Klass Circle (Metaspace) ^3YH5deZF

ô 0–4: của Object ^kgY3PUzn

ô 5: c → Circle.c   ◄ (2) ^2BvXQ6u7

itable IShape: c → Circle.c   ◄ (1) ^Tp112pJ7

interface: ──► Klass IShape ^w6YFidiT

Klass IShape ^EqX4Y9Go

c → code default   ◄ không dùng: Circle có c ^8vi0jJw1

s
khai báo: IShape ^bChfPwUx

c
khai báo: Circle ^CbBtALPC

object Circle (s) ^YZAfFaaf

mark word ^PqKsvJ1q

klass pointer ^h426eBHx

object Circle (c) ^2frh9TGv

mark word ^XA3qP3Pn

klass pointer ^j5ZbpmKL

2 object, cùng 1 Klass ^DALUgQza

■ JVM DỪNG: nhảy vào code
(interpreter / code JIT dịch) ^m9WHuGMq

(1) (2) Circle.c ^RvBcWM3Q

IShape.c (không chạy) ^00jiGKoc

Nền vàng: bước / lời gọi / biến · đỏ: chỗ javac, JVM dừng, lỗi · xanh: object / Klass · trắng: ô trong đó · xám: code
◄ (n): ô nằm trên luồng của lời gọi (n) · nét đứt: code không chạy · số ô vtable để minh hoạ ^1w4fAqRQ

%%
## Drawing
```json
{
	"type": "excalidraw",
	"version": 2,
	"source": "https://github.com/zsviczian/obsidian-excalidraw-plugin/releases/tag/2.28.1",
	"elements": [
		{
			"id": "9F4hhPa8",
			"type": "rectangle",
			"x": 740,
			"y": 0,
			"width": 1060,
			"height": 1260,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b00",
			"roundness": {
				"type": 3
			},
			"seed": 677474608,
			"version": 1,
			"versionNonce": 1258489587,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "tLo9QfQV",
			"type": "text",
			"x": 756,
			"y": 10,
			"width": 343.2,
			"height": 27.5,
			"angle": 0,
			"strokeColor": "#495057",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b01",
			"roundness": null,
			"seed": 1463957434,
			"version": 1,
			"versionNonce": 204642321,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "JAVAC · chỉ thấy KIỂU KHAI BÁO",
			"rawText": "JAVAC · chỉ thấy KIỂU KHAI BÁO",
			"originalText": "JAVAC · chỉ thấy KIỂU KHAI BÁO",
			"fontSize": 22,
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
			"id": "XgfTgvPX",
			"type": "rectangle",
			"x": 1840,
			"y": 0,
			"width": 460,
			"height": 1260,
			"angle": 0,
			"strokeColor": "#e03131",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b02",
			"roundness": {
				"type": 3
			},
			"seed": 1169336936,
			"version": 1,
			"versionNonce": 347451171,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "f23eYywE",
			"type": "rectangle",
			"x": 2340,
			"y": 0,
			"width": 2320,
			"height": 1260,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b03",
			"roundness": {
				"type": 3
			},
			"seed": 234986246,
			"version": 1,
			"versionNonce": 1876681495,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "NZDWrpQr",
			"type": "text",
			"x": 2356,
			"y": 10,
			"width": 274.56,
			"height": 27.5,
			"angle": 0,
			"strokeColor": "#495057",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b04",
			"roundness": null,
			"seed": 769177767,
			"version": 1,
			"versionNonce": 1373375592,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "JVM (HotSpot) · lúc chạy",
			"rawText": "JVM (HotSpot) · lúc chạy",
			"originalText": "JVM (HotSpot) · lúc chạy",
			"fontSize": 22,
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
			"id": "Jc0tTPOF",
			"type": "rectangle",
			"x": 800,
			"y": -200,
			"width": 2800,
			"height": 93.0,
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
			"index": "b05",
			"roundness": {
				"type": 3
			},
			"seed": 1463440412,
			"version": 1,
			"versionNonce": 1885129078,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "55cLnZxo"
				}
			],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "55cLnZxo",
			"type": "text",
			"x": 1385.6799999999998,
			"y": -176.0,
			"width": 1628.64,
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
			"index": "b06",
			"roundness": null,
			"seed": 49952184,
			"version": 1,
			"versionNonce": 949421304,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Class viết trùng method default của interface: javac kiểm gì, JVM ghép gì · D.1.1 mục 6",
			"rawText": "Class viết trùng method default của interface: javac kiểm gì, JVM ghép gì · D.1.1 mục 6",
			"originalText": "Class viết trùng method default của interface: javac kiểm gì, JVM ghép gì · D.1.1 mục 6",
			"fontSize": 36,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "Jc0tTPOF",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "ejAmrZPF",
			"type": "rectangle",
			"x": 0,
			"y": 0,
			"width": 680,
			"height": 449.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#e9ecef",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b07",
			"roundness": {
				"type": 3
			},
			"seed": 1924077555,
			"version": 1,
			"versionNonce": 876960092,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "RODtyq9C"
				}
			],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "RODtyq9C",
			"type": "text",
			"x": 5,
			"y": 12.0,
			"width": 561.6,
			"height": 425.0,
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
			"index": "b08",
			"roundness": null,
			"seed": 185668983,
			"version": 1,
			"versionNonce": 101306257,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "class Lab {\n    public static void main(String[] args) {\n        IShape s = new Circle();\n        Circle c = new Circle();\n        System.out.println(s.c());   // (1) Circle.c\n        System.out.println(c.c());   // (2) Circle.c\n    }\n}\n\ninterface IShape {\n    default String c() { return \"IShape.c\"; }\n}\n\nclass Circle implements IShape {\n    // cùng chữ ký với default IShape.c\n    @Override public String c() { return \"Circle.c\"; }\n}",
			"rawText": "class Lab {\n    public static void main(String[] args) {\n        IShape s = new Circle();\n        Circle c = new Circle();\n        System.out.println(s.c());   // (1) Circle.c\n        System.out.println(c.c());   // (2) Circle.c\n    }\n}\n\ninterface IShape {\n    default String c() { return \"IShape.c\"; }\n}\n\nclass Circle implements IShape {\n    // cùng chữ ký với default IShape.c\n    @Override public String c() { return \"Circle.c\"; }\n}",
			"originalText": "class Lab {\n    public static void main(String[] args) {\n        IShape s = new Circle();\n        Circle c = new Circle();\n        System.out.println(s.c());   // (1) Circle.c\n        System.out.println(c.c());   // (2) Circle.c\n    }\n}\n\ninterface IShape {\n    default String c() { return \"IShape.c\"; }\n}\n\nclass Circle implements IShape {\n    // cùng chữ ký với default IShape.c\n    @Override public String c() { return \"Circle.c\"; }\n}",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "ejAmrZPF",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "ngz9RR65",
			"type": "text",
			"x": 770,
			"y": 60,
			"width": 251.68,
			"height": 27.5,
			"angle": 0,
			"strokeColor": "#495057",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b09",
			"roundness": null,
			"seed": 872785020,
			"version": 1,
			"versionNonce": 1828125009,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "① compile class Circle",
			"rawText": "① compile class Circle",
			"originalText": "① compile class Circle",
			"fontSize": 22,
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
			"id": "aAxIhkb7",
			"type": "diamond",
			"x": 980,
			"y": 100,
			"width": 440,
			"height": 180,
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
			"index": "b0A",
			"roundness": {
				"type": 2
			},
			"seed": 95200176,
			"version": 1,
			"versionNonce": 1862198794,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "xFt2XWrJ"
				},
				{
					"id": "5WDftgza",
					"type": "arrow"
				},
				{
					"id": "HWkoY1IO",
					"type": "arrow"
				}
			],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "xFt2XWrJ",
			"type": "text",
			"x": 1114.2,
			"y": 162.5,
			"width": 171.6,
			"height": 55.0,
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
			"index": "b0B",
			"roundness": null,
			"seed": 1314871499,
			"version": 1,
			"versionNonce": 64310650,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "c() cùng chữ ký\nvới IShape.c?",
			"rawText": "c() cùng chữ ký\nvới IShape.c?",
			"originalText": "c() cùng chữ ký\nvới IShape.c?",
			"fontSize": 22,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "aAxIhkb7",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "t457UPMn",
			"type": "rectangle",
			"x": 1480,
			"y": 130,
			"width": 300,
			"height": 122.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffffff",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0C",
			"roundness": {
				"type": 3
			},
			"seed": 794063487,
			"version": 1,
			"versionNonce": 552118919,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "jIFgSl1o"
				},
				{
					"id": "5WDftgza",
					"type": "arrow"
				}
			],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "jIFgSl1o",
			"type": "text",
			"x": 1485,
			"y": 146.0,
			"width": 205.92000000000002,
			"height": 90.0,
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
			"index": "b0D",
			"roundness": null,
			"seed": 823402820,
			"version": 1,
			"versionNonce": 2076717857,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "khác kiểu tham số\n= overload, không đè\ndefault → s.c(), c.c()\nvẫn chạy IShape.c",
			"rawText": "khác kiểu tham số\n= overload, không đè\ndefault → s.c(), c.c()\nvẫn chạy IShape.c",
			"originalText": "khác kiểu tham số\n= overload, không đè\ndefault → s.c(), c.c()\nvẫn chạy IShape.c",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "t457UPMn",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "FovKH2Hc",
			"type": "diamond",
			"x": 1080,
			"y": 340,
			"width": 240,
			"height": 130,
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
			"index": "b0E",
			"roundness": {
				"type": 2
			},
			"seed": 199924654,
			"version": 1,
			"versionNonce": 210735131,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "seB6fQcg"
				},
				{
					"id": "HWkoY1IO",
					"type": "arrow"
				},
				{
					"id": "vTvPBTLs",
					"type": "arrow"
				},
				{
					"id": "GgL5JusD",
					"type": "arrow"
				}
			],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "seB6fQcg",
			"type": "text",
			"x": 1156.32,
			"y": 390.0,
			"width": 87.36,
			"height": 30.0,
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
			"index": "b0F",
			"roundness": null,
			"seed": 90800265,
			"version": 1,
			"versionNonce": 869907429,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "public?",
			"rawText": "public?",
			"originalText": "public?",
			"fontSize": 24,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "FovKH2Hc",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "14M9fIbX",
			"type": "rectangle",
			"x": 1420,
			"y": 350,
			"width": 370,
			"height": 122.0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffc9c9",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0G",
			"roundness": {
				"type": 3
			},
			"seed": 1011669229,
			"version": 1,
			"versionNonce": 698513752,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "MPSspTyz"
				},
				{
					"id": "vTvPBTLs",
					"type": "arrow"
				}
			],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "MPSspTyz",
			"type": "text",
			"x": 1425,
			"y": 366.0,
			"width": 271.44,
			"height": 90.0,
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
			"index": "b0H",
			"roundness": null,
			"seed": 1743927152,
			"version": 1,
			"versionNonce": 1653990848,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "❌ error: c() in Circle cannot\nimplement c() in IShape\n… weaker access privileges;\nwas public",
			"rawText": "❌ error: c() in Circle cannot\nimplement c() in IShape\n… weaker access privileges;\nwas public",
			"originalText": "❌ error: c() in Circle cannot\nimplement c() in IShape\n… weaker access privileges;\nwas public",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "14M9fIbX",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "8ajMzQQI",
			"type": "rectangle",
			"x": 960,
			"y": 530,
			"width": 480,
			"height": 87.0,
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
			"index": "b0I",
			"roundness": {
				"type": 3
			},
			"seed": 1956818522,
			"version": 1,
			"versionNonce": 1806409787,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "PIzsn5t3"
				},
				{
					"id": "GgL5JusD",
					"type": "arrow"
				},
				{
					"id": "HDNUT3jG",
					"type": "arrow"
				}
			],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "PIzsn5t3",
			"type": "text",
			"x": 1097.04,
			"y": 546.0,
			"width": 205.92000000000002,
			"height": 55.0,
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
			"index": "b0J",
			"roundness": null,
			"seed": 1319471585,
			"version": 1,
			"versionNonce": 624204192,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "✅ override default\n(class thắng)",
			"rawText": "✅ override default\n(class thắng)",
			"originalText": "✅ override default\n(class thắng)",
			"fontSize": 22,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "8ajMzQQI",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "5WDftgza",
			"type": "arrow",
			"x": 1420,
			"y": 190.0,
			"width": 60,
			"height": 1.0,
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
			"index": "b0K",
			"roundness": {
				"type": 2
			},
			"seed": 425259395,
			"version": 1,
			"versionNonce": 1270883977,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					60,
					1.0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "aAxIhkb7",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "t457UPMn",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "Ueh24gDR",
			"type": "text",
			"x": 1424,
			"y": 160,
			"width": 37.44,
			"height": 22.5,
			"angle": 0,
			"strokeColor": "#495057",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0L",
			"roundness": null,
			"seed": 485758262,
			"version": 1,
			"versionNonce": 1821116010,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "khác",
			"rawText": "khác",
			"originalText": "khác",
			"fontSize": 18,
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
			"id": "HWkoY1IO",
			"type": "arrow",
			"x": 1200.0,
			"y": 280,
			"width": 0,
			"height": 60,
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
			"index": "b0M",
			"roundness": {
				"type": 2
			},
			"seed": 788613906,
			"version": 1,
			"versionNonce": 1104657771,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0.0,
					60
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "aAxIhkb7",
				"mode": "orbit",
				"fixedPoint": [
					0.5,
					1
				]
			},
			"endBinding": {
				"elementId": "FovKH2Hc",
				"mode": "orbit",
				"fixedPoint": [
					0.5,
					0
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "4m6B8KaO",
			"type": "text",
			"x": 1210,
			"y": 292,
			"width": 37.44,
			"height": 22.5,
			"angle": 0,
			"strokeColor": "#495057",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0N",
			"roundness": null,
			"seed": 171655948,
			"version": 1,
			"versionNonce": 1428306228,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "cùng",
			"rawText": "cùng",
			"originalText": "cùng",
			"fontSize": 18,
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
			"id": "vTvPBTLs",
			"type": "arrow",
			"x": 1320,
			"y": 405.0,
			"width": 100,
			"height": 6.0,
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
			"index": "b0O",
			"roundness": {
				"type": 2
			},
			"seed": 1072466384,
			"version": 1,
			"versionNonce": 1140400416,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					100,
					6.0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "FovKH2Hc",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "14M9fIbX",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "qRZ8waow",
			"type": "text",
			"x": 1330,
			"y": 372,
			"width": 46.800000000000004,
			"height": 22.5,
			"angle": 0,
			"strokeColor": "#495057",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0P",
			"roundness": null,
			"seed": 447300214,
			"version": 1,
			"versionNonce": 124334387,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "không",
			"rawText": "không",
			"originalText": "không",
			"fontSize": 18,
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
			"id": "GgL5JusD",
			"type": "arrow",
			"x": 1200.0,
			"y": 470,
			"width": 0,
			"height": 60.0,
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
			"index": "b0Q",
			"roundness": {
				"type": 2
			},
			"seed": 242799585,
			"version": 1,
			"versionNonce": 33036860,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0.0,
					60.0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "FovKH2Hc",
				"mode": "orbit",
				"fixedPoint": [
					0.5,
					1
				]
			},
			"endBinding": {
				"elementId": "8ajMzQQI",
				"mode": "orbit",
				"fixedPoint": [
					0.5,
					0
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "BQZxKTBC",
			"type": "text",
			"x": 1210,
			"y": 484,
			"width": 18.72,
			"height": 22.5,
			"angle": 0,
			"strokeColor": "#495057",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0R",
			"roundness": null,
			"seed": 1028112206,
			"version": 1,
			"versionNonce": 1757751935,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "có",
			"rawText": "có",
			"originalText": "có",
			"fontSize": 18,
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
			"id": "Flmn7SRP",
			"type": "text",
			"x": 770,
			"y": 680,
			"width": 434.72,
			"height": 27.5,
			"angle": 0,
			"strokeColor": "#495057",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0S",
			"roundness": null,
			"seed": 1764591620,
			"version": 1,
			"versionNonce": 1230432979,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "② compile lời gọi — theo kiểu khai báo",
			"rawText": "② compile lời gọi — theo kiểu khai báo",
			"originalText": "② compile lời gọi — theo kiểu khai báo",
			"fontSize": 22,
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
			"id": "dES2j6ZZ",
			"type": "rectangle",
			"x": 780,
			"y": 730,
			"width": 1000,
			"height": 87.0,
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
			"index": "b0T",
			"roundness": {
				"type": 3
			},
			"seed": 1039729650,
			"version": 1,
			"versionNonce": 1767698770,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "U0SVWtkn"
				},
				{
					"id": "Ex7iwhZl",
					"type": "arrow"
				}
			],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "U0SVWtkn",
			"type": "text",
			"x": 785,
			"y": 746.0,
			"width": 331.76,
			"height": 55.0,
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
			"index": "b0U",
			"roundness": null,
			"seed": 903531978,
			"version": 1,
			"versionNonce": 2020594108,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "(1) s.c() — s khai báo IShape\n→ chốt gọi interface IShape.c",
			"rawText": "(1) s.c() — s khai báo IShape\n→ chốt gọi interface IShape.c",
			"originalText": "(1) s.c() — s khai báo IShape\n→ chốt gọi interface IShape.c",
			"fontSize": 22,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "dES2j6ZZ",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "fs5Hf2mp",
			"type": "rectangle",
			"x": 780,
			"y": 870,
			"width": 1000,
			"height": 87.0,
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
			"index": "b0V",
			"roundness": {
				"type": 3
			},
			"seed": 5379404,
			"version": 1,
			"versionNonce": 2087980429,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "E8AILYJZ"
				},
				{
					"id": "BJMFfsym",
					"type": "arrow"
				}
			],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "E8AILYJZ",
			"type": "text",
			"x": 785,
			"y": 886.0,
			"width": 331.76,
			"height": 55.0,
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
			"index": "b0W",
			"roundness": null,
			"seed": 1160245985,
			"version": 1,
			"versionNonce": 530309327,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "(2) c.c() — c khai báo Circle\n→ chốt gọi virtual Circle.c",
			"rawText": "(2) c.c() — c khai báo Circle\n→ chốt gọi virtual Circle.c",
			"originalText": "(2) c.c() — c khai báo Circle\n→ chốt gọi virtual Circle.c",
			"fontSize": 22,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "fs5Hf2mp",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "PJR0Ht4Q",
			"type": "rectangle",
			"x": 1880,
			"y": 15,
			"width": 380,
			"height": 87.0,
			"angle": 0,
			"strokeColor": "#e03131",
			"backgroundColor": "#ffc9c9",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0X",
			"roundness": {
				"type": 3
			},
			"seed": 1411123149,
			"version": 1,
			"versionNonce": 1718795564,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "Lzz7osqi"
				}
			],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "Lzz7osqi",
			"type": "text",
			"x": 1989.92,
			"y": 31.0,
			"width": 160.16,
			"height": 55.0,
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
			"roundness": null,
			"seed": 1312253875,
			"version": 1,
			"versionNonce": 1441896431,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "⛔ JAVAC DỪNG\nghi vào .class",
			"rawText": "⛔ JAVAC DỪNG\nghi vào .class",
			"originalText": "⛔ JAVAC DỪNG\nghi vào .class",
			"fontSize": 22,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "PJR0Ht4Q",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "nbYuIKqN",
			"type": "rectangle",
			"x": 1880,
			"y": 532.5,
			"width": 380,
			"height": 82.0,
			"angle": 0,
			"strokeColor": "#e03131",
			"backgroundColor": "#ffffff",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0Z",
			"roundness": {
				"type": 3
			},
			"seed": 424842743,
			"version": 1,
			"versionNonce": 1553827755,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "0OReZfri"
				},
				{
					"id": "HDNUT3jG",
					"type": "arrow"
				},
				{
					"id": "2UeDnhT6",
					"type": "arrow"
				}
			],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "0OReZfri",
			"type": "text",
			"x": 1885,
			"y": 548.5,
			"width": 260.0,
			"height": 50.0,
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
			"roundness": null,
			"seed": 906526063,
			"version": 1,
			"versionNonce": 348836637,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Circle.class: có c()\npublic, override IShape.c",
			"rawText": "Circle.class: có c()\npublic, override IShape.c",
			"originalText": "Circle.class: có c()\npublic, override IShape.c",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "nbYuIKqN",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "WZzDDcBS",
			"type": "rectangle",
			"x": 1880,
			"y": 732.5,
			"width": 380,
			"height": 82.0,
			"angle": 0,
			"strokeColor": "#e03131",
			"backgroundColor": "#ffffff",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0b",
			"roundness": {
				"type": 3
			},
			"seed": 564622241,
			"version": 1,
			"versionNonce": 949891398,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "7mkHKsjq"
				},
				{
					"id": "Ex7iwhZl",
					"type": "arrow"
				},
				{
					"id": "l2gXqEsu",
					"type": "arrow"
				}
			],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "7mkHKsjq",
			"type": "text",
			"x": 1885,
			"y": 748.5,
			"width": 187.20000000000002,
			"height": 50.0,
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
			"index": "b0c",
			"roundness": null,
			"seed": 1858687100,
			"version": 1,
			"versionNonce": 568370144,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "(1) Lab.class: gọi\ninterface IShape.c",
			"rawText": "(1) Lab.class: gọi\ninterface IShape.c",
			"originalText": "(1) Lab.class: gọi\ninterface IShape.c",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "WZzDDcBS",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "BAFHYd1a",
			"type": "rectangle",
			"x": 1880,
			"y": 872.5,
			"width": 380,
			"height": 82.0,
			"angle": 0,
			"strokeColor": "#e03131",
			"backgroundColor": "#ffffff",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0d",
			"roundness": {
				"type": 3
			},
			"seed": 1736472616,
			"version": 1,
			"versionNonce": 1053703022,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "MyfSrSf7"
				},
				{
					"id": "BJMFfsym",
					"type": "arrow"
				},
				{
					"id": "reFgoXjw",
					"type": "arrow"
				}
			],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "MyfSrSf7",
			"type": "text",
			"x": 1885,
			"y": 888.5,
			"width": 187.20000000000002,
			"height": 50.0,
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
			"roundness": null,
			"seed": 612512115,
			"version": 1,
			"versionNonce": 1754321501,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "(2) Lab.class: gọi\nvirtual Circle.c",
			"rawText": "(2) Lab.class: gọi\nvirtual Circle.c",
			"originalText": "(2) Lab.class: gọi\nvirtual Circle.c",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "BAFHYd1a",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "HDNUT3jG",
			"type": "arrow",
			"x": 1440,
			"y": 573.5,
			"width": 440,
			"height": 0,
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
			"index": "b0f",
			"roundness": {
				"type": 2
			},
			"seed": 48672237,
			"version": 1,
			"versionNonce": 190014986,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					440,
					0.0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "8ajMzQQI",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "nbYuIKqN",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "Ex7iwhZl",
			"type": "arrow",
			"x": 1780,
			"y": 773.5,
			"width": 100,
			"height": 0,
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
			"index": "b0g",
			"roundness": {
				"type": 2
			},
			"seed": 1094702911,
			"version": 1,
			"versionNonce": 1091239258,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					100,
					0.0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "dES2j6ZZ",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "WZzDDcBS",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "BJMFfsym",
			"type": "arrow",
			"x": 1780,
			"y": 913.5,
			"width": 100,
			"height": 0,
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
			"index": "b0h",
			"roundness": {
				"type": 2
			},
			"seed": 1082957876,
			"version": 1,
			"versionNonce": 1190533867,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					100,
					0.0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "fs5Hf2mp",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "BAFHYd1a",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "uRKzCy8H",
			"type": "rectangle",
			"x": 3200,
			"y": 560,
			"width": 820,
			"height": 87.0,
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
			"index": "b0i",
			"roundness": {
				"type": 3
			},
			"seed": 558459006,
			"version": 1,
			"versionNonce": 606984735,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "Tb2AuWUD"
				},
				{
					"id": "2UeDnhT6",
					"type": "arrow"
				},
				{
					"id": "Xw47dgci",
					"type": "arrow"
				}
			],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "Tb2AuWUD",
			"type": "text",
			"x": 3205,
			"y": 576.0,
			"width": 503.36,
			"height": 55.0,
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
			"index": "b0j",
			"roundness": null,
			"seed": 1854190782,
			"version": 1,
			"versionNonce": 20880258,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "JVM nạp Circle (1 lần): ghép itable / vtable\ntheo tên + chữ ký → ô c trỏ Circle.c",
			"rawText": "JVM nạp Circle (1 lần): ghép itable / vtable\ntheo tên + chữ ký → ô c trỏ Circle.c",
			"originalText": "JVM nạp Circle (1 lần): ghép itable / vtable\ntheo tên + chữ ký → ô c trỏ Circle.c",
			"fontSize": 22,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "uRKzCy8H",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "2UeDnhT6",
			"type": "arrow",
			"x": 2260,
			"y": 573.5,
			"width": 940,
			"height": 30.0,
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
			"index": "b0k",
			"roundness": {
				"type": 2
			},
			"seed": 156203542,
			"version": 1,
			"versionNonce": 1857301031,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					940,
					30.0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "nbYuIKqN",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "uRKzCy8H",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "5v6WLtGa",
			"type": "rectangle",
			"x": 3200,
			"y": 780,
			"width": 820,
			"height": 59,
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
			"index": "b0l",
			"roundness": {
				"type": 3
			},
			"seed": 1583491903,
			"version": 1,
			"versionNonce": 1617632281,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "3YH5deZF"
				},
				{
					"id": "Xw47dgci",
					"type": "arrow"
				},
				{
					"id": "ZNk1zIsa",
					"type": "arrow"
				},
				{
					"id": "2M41IkKG",
					"type": "arrow"
				}
			],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "3YH5deZF",
			"type": "text",
			"x": 3447.76,
			"y": 793.25,
			"width": 324.48,
			"height": 32.5,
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
			"roundness": null,
			"seed": 1326878013,
			"version": 1,
			"versionNonce": 1864464904,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Klass Circle (Metaspace)",
			"rawText": "Klass Circle (Metaspace)",
			"originalText": "Klass Circle (Metaspace)",
			"fontSize": 26,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "5v6WLtGa",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "F9ntZzgz",
			"type": "rectangle",
			"x": 3200,
			"y": 839,
			"width": 820,
			"height": 49,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffffff",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0n",
			"roundness": {
				"type": 3
			},
			"seed": 386268822,
			"version": 1,
			"versionNonce": 897266387,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "kgY3PUzn"
				}
			],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "kgY3PUzn",
			"type": "text",
			"x": 3205,
			"y": 851.0,
			"width": 176.8,
			"height": 25.0,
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
			"roundness": null,
			"seed": 544998400,
			"version": 1,
			"versionNonce": 2133292415,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "ô 0–4: của Object",
			"rawText": "ô 0–4: của Object",
			"originalText": "ô 0–4: của Object",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "F9ntZzgz",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "3c07NgIK",
			"type": "rectangle",
			"x": 3200,
			"y": 888,
			"width": 820,
			"height": 49,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffffff",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0p",
			"roundness": {
				"type": 3
			},
			"seed": 550499614,
			"version": 1,
			"versionNonce": 2033505985,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "2BvXQ6u7"
				},
				{
					"id": "4ZvOLseA",
					"type": "arrow"
				}
			],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "2BvXQ6u7",
			"type": "text",
			"x": 3205,
			"y": 900.0,
			"width": 260.0,
			"height": 25.0,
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
			"index": "b0q",
			"roundness": null,
			"seed": 1840740765,
			"version": 1,
			"versionNonce": 1473205625,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "ô 5: c → Circle.c   ◄ (2)",
			"rawText": "ô 5: c → Circle.c   ◄ (2)",
			"originalText": "ô 5: c → Circle.c   ◄ (2)",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "3c07NgIK",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "yxp9FQX1",
			"type": "rectangle",
			"x": 3200,
			"y": 937,
			"width": 820,
			"height": 49,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffffff",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0r",
			"roundness": {
				"type": 3
			},
			"seed": 2113113467,
			"version": 1,
			"versionNonce": 1446159682,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "Tp112pJ7"
				},
				{
					"id": "Ig7cpUsT",
					"type": "arrow"
				}
			],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "Tp112pJ7",
			"type": "text",
			"x": 3205,
			"y": 949.0,
			"width": 364.0,
			"height": 25.0,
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
			"index": "b0s",
			"roundness": null,
			"seed": 658514785,
			"version": 1,
			"versionNonce": 59529499,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "itable IShape: c → Circle.c   ◄ (1)",
			"rawText": "itable IShape: c → Circle.c   ◄ (1)",
			"originalText": "itable IShape: c → Circle.c   ◄ (1)",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "yxp9FQX1",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "4cyHPHyU",
			"type": "rectangle",
			"x": 3200,
			"y": 986,
			"width": 820,
			"height": 49,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffffff",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0t",
			"roundness": {
				"type": 3
			},
			"seed": 1780896185,
			"version": 1,
			"versionNonce": 1015747492,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "w6YFidiT"
				},
				{
					"id": "d0lCfWGm",
					"type": "arrow"
				}
			],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "w6YFidiT",
			"type": "text",
			"x": 3205,
			"y": 998.0,
			"width": 280.8,
			"height": 25.0,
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
			"roundness": null,
			"seed": 516618949,
			"version": 1,
			"versionNonce": 488251576,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "interface: ──► Klass IShape",
			"rawText": "interface: ──► Klass IShape",
			"originalText": "interface: ──► Klass IShape",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "4cyHPHyU",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "Xw47dgci",
			"type": "arrow",
			"x": 3610.0,
			"y": 647.0,
			"width": 0,
			"height": 133.0,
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
			"index": "b0v",
			"roundness": {
				"type": 2
			},
			"seed": 413536510,
			"version": 1,
			"versionNonce": 1485916135,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0.0,
					133.0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "uRKzCy8H",
				"mode": "orbit",
				"fixedPoint": [
					0.5,
					1
				]
			},
			"endBinding": {
				"elementId": "5v6WLtGa",
				"mode": "orbit",
				"fixedPoint": [
					0.5,
					0
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "Fq2ckiLn",
			"type": "rectangle",
			"x": 3200,
			"y": 1080,
			"width": 820,
			"height": 59,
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
			"index": "b0w",
			"roundness": {
				"type": 3
			},
			"seed": 1138122984,
			"version": 1,
			"versionNonce": 1157410426,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "EqX4Y9Go"
				},
				{
					"id": "d0lCfWGm",
					"type": "arrow"
				}
			],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "EqX4Y9Go",
			"type": "text",
			"x": 3528.88,
			"y": 1093.25,
			"width": 162.24,
			"height": 32.5,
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
			"roundness": null,
			"seed": 1333426894,
			"version": 1,
			"versionNonce": 2087419976,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Klass IShape",
			"rawText": "Klass IShape",
			"originalText": "Klass IShape",
			"fontSize": 26,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "Fq2ckiLn",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "jK5DIi1D",
			"type": "rectangle",
			"x": 3200,
			"y": 1139,
			"width": 820,
			"height": 49,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffffff",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0y",
			"roundness": {
				"type": 3
			},
			"seed": 1629572634,
			"version": 1,
			"versionNonce": 1142613772,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "8vi0jJw1"
				},
				{
					"id": "1EUp9n6L",
					"type": "arrow"
				}
			],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "8vi0jJw1",
			"type": "text",
			"x": 3205,
			"y": 1151.0,
			"width": 457.6,
			"height": 25.0,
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
			"index": "b0z",
			"roundness": null,
			"seed": 614681668,
			"version": 1,
			"versionNonce": 468796574,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "c → code default   ◄ không dùng: Circle có c",
			"rawText": "c → code default   ◄ không dùng: Circle có c",
			"originalText": "c → code default   ◄ không dùng: Circle có c",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "jK5DIi1D",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "d0lCfWGm",
			"type": "arrow",
			"x": 3610.0,
			"y": 1035,
			"width": 0,
			"height": 45,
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
			"index": "b10",
			"roundness": {
				"type": 2
			},
			"seed": 119008412,
			"version": 1,
			"versionNonce": 1338717242,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0.0,
					45
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "4cyHPHyU",
				"mode": "orbit",
				"fixedPoint": [
					0.5,
					1
				]
			},
			"endBinding": {
				"elementId": "Fq2ckiLn",
				"mode": "orbit",
				"fixedPoint": [
					0.5,
					0
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "onajMZ5r",
			"type": "rectangle",
			"x": 2380,
			"y": 740,
			"width": 320,
			"height": 87.0,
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
			"index": "b11",
			"roundness": {
				"type": 3
			},
			"seed": 1547442853,
			"version": 1,
			"versionNonce": 290414539,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "bChfPwUx"
				},
				{
					"id": "l2gXqEsu",
					"type": "arrow"
				},
				{
					"id": "CyVzSsau",
					"type": "arrow"
				}
			],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "bChfPwUx",
			"type": "text",
			"x": 2385,
			"y": 756.0,
			"width": 183.04000000000002,
			"height": 55.0,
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
			"index": "b12",
			"roundness": null,
			"seed": 1455046177,
			"version": 1,
			"versionNonce": 25190054,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "s\nkhai báo: IShape",
			"rawText": "s\nkhai báo: IShape",
			"originalText": "s\nkhai báo: IShape",
			"fontSize": 22,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "onajMZ5r",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "J3pJ2qYV",
			"type": "rectangle",
			"x": 2380,
			"y": 880,
			"width": 320,
			"height": 87.0,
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
			"index": "b13",
			"roundness": {
				"type": 3
			},
			"seed": 102362682,
			"version": 1,
			"versionNonce": 140598582,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "CbBtALPC"
				},
				{
					"id": "reFgoXjw",
					"type": "arrow"
				},
				{
					"id": "FoLeN3qi",
					"type": "arrow"
				}
			],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "CbBtALPC",
			"type": "text",
			"x": 2385,
			"y": 896.0,
			"width": 183.04000000000002,
			"height": 55.0,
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
			"index": "b14",
			"roundness": null,
			"seed": 2015695011,
			"version": 1,
			"versionNonce": 2023688625,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "c\nkhai báo: Circle",
			"rawText": "c\nkhai báo: Circle",
			"originalText": "c\nkhai báo: Circle",
			"fontSize": 22,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "J3pJ2qYV",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "l2gXqEsu",
			"type": "arrow",
			"x": 2260,
			"y": 773.5,
			"width": 120,
			"height": 10.0,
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
			"index": "b15",
			"roundness": {
				"type": 2
			},
			"seed": 1952894773,
			"version": 1,
			"versionNonce": 219001947,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					120,
					10.0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "WZzDDcBS",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "onajMZ5r",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "reFgoXjw",
			"type": "arrow",
			"x": 2260,
			"y": 913.5,
			"width": 120,
			"height": 10.0,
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
			"index": "b16",
			"roundness": {
				"type": 2
			},
			"seed": 1301515477,
			"version": 1,
			"versionNonce": 1455810910,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					120,
					10.0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "BAFHYd1a",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "J3pJ2qYV",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "UG1fA4WV",
			"type": "rectangle",
			"x": 2780,
			"y": 700,
			"width": 320,
			"height": 59,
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
			"index": "b17",
			"roundness": {
				"type": 3
			},
			"seed": 458096344,
			"version": 1,
			"versionNonce": 434407227,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "YZAfFaaf"
				},
				{
					"id": "CyVzSsau",
					"type": "arrow"
				}
			],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "YZAfFaaf",
			"type": "text",
			"x": 2833.92,
			"y": 714.5,
			"width": 212.16,
			"height": 30.0,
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
			"index": "b18",
			"roundness": null,
			"seed": 825380642,
			"version": 1,
			"versionNonce": 333905548,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "object Circle (s)",
			"rawText": "object Circle (s)",
			"originalText": "object Circle (s)",
			"fontSize": 24,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "UG1fA4WV",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "PRqgZsqG",
			"type": "rectangle",
			"x": 2780,
			"y": 759,
			"width": 320,
			"height": 49,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffffff",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b19",
			"roundness": {
				"type": 3
			},
			"seed": 1584891908,
			"version": 1,
			"versionNonce": 1500007980,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "PqKsvJ1q"
				}
			],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "PqKsvJ1q",
			"type": "text",
			"x": 2785,
			"y": 771.0,
			"width": 93.60000000000001,
			"height": 25.0,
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
			"index": "b1A",
			"roundness": null,
			"seed": 887279680,
			"version": 1,
			"versionNonce": 2040058193,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "mark word",
			"rawText": "mark word",
			"originalText": "mark word",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "PRqgZsqG",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "vsl87xZ3",
			"type": "rectangle",
			"x": 2780,
			"y": 808,
			"width": 320,
			"height": 49,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffffff",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b1B",
			"roundness": {
				"type": 3
			},
			"seed": 1683030616,
			"version": 1,
			"versionNonce": 1686728824,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "h426eBHx"
				},
				{
					"id": "ZNk1zIsa",
					"type": "arrow"
				}
			],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "h426eBHx",
			"type": "text",
			"x": 2785,
			"y": 820.0,
			"width": 135.20000000000002,
			"height": 25.0,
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
			"index": "b1C",
			"roundness": null,
			"seed": 1532673253,
			"version": 1,
			"versionNonce": 1274225787,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "klass pointer",
			"rawText": "klass pointer",
			"originalText": "klass pointer",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "vsl87xZ3",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "CGtJ65VX",
			"type": "rectangle",
			"x": 2780,
			"y": 900,
			"width": 320,
			"height": 59,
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
			"index": "b1D",
			"roundness": {
				"type": 3
			},
			"seed": 1901667403,
			"version": 1,
			"versionNonce": 745691074,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "2frh9TGv"
				},
				{
					"id": "FoLeN3qi",
					"type": "arrow"
				}
			],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "2frh9TGv",
			"type": "text",
			"x": 2833.92,
			"y": 914.5,
			"width": 212.16,
			"height": 30.0,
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
			"roundness": null,
			"seed": 1160928884,
			"version": 1,
			"versionNonce": 1209134138,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "object Circle (c)",
			"rawText": "object Circle (c)",
			"originalText": "object Circle (c)",
			"fontSize": 24,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "CGtJ65VX",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "D9fksVRA",
			"type": "rectangle",
			"x": 2780,
			"y": 959,
			"width": 320,
			"height": 49,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffffff",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b1F",
			"roundness": {
				"type": 3
			},
			"seed": 1732775806,
			"version": 1,
			"versionNonce": 697504462,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "XA3qP3Pn"
				}
			],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "XA3qP3Pn",
			"type": "text",
			"x": 2785,
			"y": 971.0,
			"width": 93.60000000000001,
			"height": 25.0,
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
			"index": "b1G",
			"roundness": null,
			"seed": 412836732,
			"version": 1,
			"versionNonce": 1133629298,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "mark word",
			"rawText": "mark word",
			"originalText": "mark word",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "D9fksVRA",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "Z2pxa1vm",
			"type": "rectangle",
			"x": 2780,
			"y": 1008,
			"width": 320,
			"height": 49,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffffff",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b1H",
			"roundness": {
				"type": 3
			},
			"seed": 609626519,
			"version": 1,
			"versionNonce": 848697288,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "j5ZbpmKL"
				},
				{
					"id": "2M41IkKG",
					"type": "arrow"
				}
			],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "j5ZbpmKL",
			"type": "text",
			"x": 2785,
			"y": 1020.0,
			"width": 135.20000000000002,
			"height": 25.0,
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
			"index": "b1I",
			"roundness": null,
			"seed": 1760444324,
			"version": 1,
			"versionNonce": 1829451793,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "klass pointer",
			"rawText": "klass pointer",
			"originalText": "klass pointer",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "Z2pxa1vm",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "CyVzSsau",
			"type": "arrow",
			"x": 2700,
			"y": 783.5,
			"width": 80,
			"height": 54.0,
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
			"seed": 2052818560,
			"version": 1,
			"versionNonce": 1510564740,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					80,
					-54.0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "onajMZ5r",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "UG1fA4WV",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "FoLeN3qi",
			"type": "arrow",
			"x": 2700,
			"y": 923.5,
			"width": 80,
			"height": 6.0,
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
			"index": "b1K",
			"roundness": {
				"type": 2
			},
			"seed": 1332719420,
			"version": 1,
			"versionNonce": 2057101396,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					80,
					6.0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "J3pJ2qYV",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "CGtJ65VX",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "ZNk1zIsa",
			"type": "arrow",
			"x": 3100,
			"y": 832.5,
			"width": 100,
			"height": 23.0,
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
			"roundness": {
				"type": 2
			},
			"seed": 990494219,
			"version": 1,
			"versionNonce": 1696165907,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					100,
					-23.0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "vsl87xZ3",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "5v6WLtGa",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "2M41IkKG",
			"type": "arrow",
			"x": 3100,
			"y": 1032.5,
			"width": 100,
			"height": 223.0,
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
			"seed": 397270363,
			"version": 1,
			"versionNonce": 1121681332,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					100,
					-223.0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "Z2pxa1vm",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "5v6WLtGa",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "DALUgQza",
			"type": "text",
			"x": 2790,
			"y": 1070,
			"width": 205.92000000000002,
			"height": 22.5,
			"angle": 0,
			"strokeColor": "#495057",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b1N",
			"roundness": null,
			"seed": 46187750,
			"version": 1,
			"versionNonce": 702806343,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "2 object, cùng 1 Klass",
			"rawText": "2 object, cùng 1 Klass",
			"originalText": "2 object, cùng 1 Klass",
			"fontSize": 18,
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
			"id": "1B6W148c",
			"type": "rectangle",
			"x": 4120,
			"y": 15,
			"width": 480,
			"height": 87.0,
			"angle": 0,
			"strokeColor": "#e03131",
			"backgroundColor": "#ffc9c9",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b1O",
			"roundness": {
				"type": 3
			},
			"seed": 919904507,
			"version": 1,
			"versionNonce": 830675662,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "m9WHuGMq"
				}
			],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "m9WHuGMq",
			"type": "text",
			"x": 4194.12,
			"y": 31.0,
			"width": 331.76,
			"height": 55.0,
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
			"roundness": null,
			"seed": 973759545,
			"version": 1,
			"versionNonce": 1656884027,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "■ JVM DỪNG: nhảy vào code\n(interpreter / code JIT dịch)",
			"rawText": "■ JVM DỪNG: nhảy vào code\n(interpreter / code JIT dịch)",
			"originalText": "■ JVM DỪNG: nhảy vào code\n(interpreter / code JIT dịch)",
			"fontSize": 22,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "1B6W148c",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "TVoU9jxW",
			"type": "rectangle",
			"x": 4120,
			"y": 892.5,
			"width": 480,
			"height": 40,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#e9ecef",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b1Q",
			"roundness": {
				"type": 3
			},
			"seed": 414700891,
			"version": 1,
			"versionNonce": 490521709,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "RvBcWM3Q"
				},
				{
					"id": "4ZvOLseA",
					"type": "arrow"
				},
				{
					"id": "Ig7cpUsT",
					"type": "arrow"
				}
			],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "RvBcWM3Q",
			"type": "text",
			"x": 4276.8,
			"y": 900.0,
			"width": 166.4,
			"height": 25.0,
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
			"index": "b1R",
			"roundness": null,
			"seed": 1458008556,
			"version": 1,
			"versionNonce": 2049650720,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "(1) (2) Circle.c",
			"rawText": "(1) (2) Circle.c",
			"originalText": "(1) (2) Circle.c",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "TVoU9jxW",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "5TkLfyDc",
			"type": "rectangle",
			"x": 4120,
			"y": 1143.5,
			"width": 480,
			"height": 40,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "#e9ecef",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b1S",
			"roundness": {
				"type": 3
			},
			"seed": 996383052,
			"version": 1,
			"versionNonce": 252114556,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "00jiGKoc"
				},
				{
					"id": "1EUp9n6L",
					"type": "arrow"
				}
			],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "00jiGKoc",
			"type": "text",
			"x": 4250.8,
			"y": 1151.0,
			"width": 218.4,
			"height": 25.0,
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
			"index": "b1T",
			"roundness": null,
			"seed": 989255042,
			"version": 1,
			"versionNonce": 1128669852,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "IShape.c (không chạy)",
			"rawText": "IShape.c (không chạy)",
			"originalText": "IShape.c (không chạy)",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "5TkLfyDc",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "4ZvOLseA",
			"type": "arrow",
			"x": 4020,
			"y": 912.5,
			"width": 100,
			"height": 0,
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
			"index": "b1U",
			"roundness": {
				"type": 2
			},
			"seed": 622365264,
			"version": 1,
			"versionNonce": 659889613,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					100,
					0.0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "3c07NgIK",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "TVoU9jxW",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "Ig7cpUsT",
			"type": "arrow",
			"x": 4020,
			"y": 961.5,
			"width": 100,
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
			"index": "b1V",
			"roundness": {
				"type": 2
			},
			"seed": 1536592386,
			"version": 1,
			"versionNonce": 2121474453,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					100,
					-35.0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "yxp9FQX1",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "TVoU9jxW",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.85
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "1EUp9n6L",
			"type": "arrow",
			"x": 4020,
			"y": 1163.5,
			"width": 100,
			"height": 0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b1W",
			"roundness": {
				"type": 2
			},
			"seed": 298052346,
			"version": 1,
			"versionNonce": 73251229,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					100,
					0.0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "jK5DIi1D",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "5TkLfyDc",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "1w4fAqRQ",
			"type": "text",
			"x": 0,
			"y": 1300,
			"width": 1216.8,
			"height": 50.0,
			"angle": 0,
			"strokeColor": "#495057",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b1X",
			"roundness": null,
			"seed": 1596329241,
			"version": 1,
			"versionNonce": 321903037,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661448,
			"created": 1796826661448,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Nền vàng: bước / lời gọi / biến · đỏ: chỗ javac, JVM dừng, lỗi · xanh: object / Klass · trắng: ô trong đó · xám: code\n◄ (n): ô nằm trên luồng của lời gọi (n) · nét đứt: code không chạy · số ô vtable để minh hoạ",
			"rawText": "Nền vàng: bước / lời gọi / biến · đỏ: chỗ javac, JVM dừng, lỗi · xanh: object / Klass · trắng: ô trong đó · xám: code\n◄ (n): ô nằm trên luồng của lời gọi (n) · nét đứt: code không chạy · số ô vtable để minh hoạ",
			"originalText": "Nền vàng: bước / lời gọi / biến · đỏ: chỗ javac, JVM dừng, lỗi · xanh: object / Klass · trắng: ô trong đó · xám: code\n◄ (n): ô nằm trên luồng của lời gọi (n) · nét đứt: code không chạy · số ô vtable để minh hoạ",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		}
	],
	"appState": {
		"theme": "light",
		"viewBackgroundColor": "#ffffff",
		"currentItemStrokeColor": "#1e1e1e",
		"currentItemBackgroundColor": "transparent",
		"currentItemFillStyle": "solid",
		"currentItemStrokeWidthKey": "medium",
		"currentItemStrokeStyle": "solid",
		"currentItemRoughness": 0,
		"currentItemOpacity": 100,
		"currentItemFontFamily": 5,
		"currentItemFontSize": 20,
		"currentItemTextAlign": "left",
		"currentItemStartArrowhead": null,
		"currentItemEndArrowhead": "arrow",
		"currentItemArrowType": "round",
		"scrollX": 150,
		"scrollY": 350,
		"zoom": {
			"value": 0.4
		},
		"currentItemRoundness": "round",
		"gridSize": 20,
		"gridStep": 5,
		"gridModeEnabled": false
	},
	"files": {}
}
```
%%