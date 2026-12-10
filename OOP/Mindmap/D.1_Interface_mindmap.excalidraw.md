---

excalidraw-plugin: parsed
tags: [excalidraw]

---
==⚠  Switch to EXCALIDRAW VIEW in the MORE OPTIONS menu of this document. ⚠== You can decompress Drawing data with the command palette: 'Decompress current Excalidraw file'. For more info check in plugin settings under 'Saving'


# Excalidraw Data

## Text Elements
JAVAC · chỉ thấy KIỂU KHAI BÁO của biến ^4OTLBRXx

JVM (HotSpot) · đi từ OBJECT thật ^PTFufFzb

Gọi một method trong Java: javac chọn gì, JVM đi đường nào · ví dụ IShape / Circle ^hprZl6Vx

class Lab {
    public static void main(String[] args) {
        IShape s = new Circle(2);
        System.out.println(s.describe());   // (1) Area = 12.56
        Circle c = new Circle(2);
        System.out.println(c.describe());   // (2) Area = 12.56
        c.toString();     // (3) virtual (của Object)
        c.getClass();     // (4) final → gọi thẳng
        // s.radius();    // (5) ❌ cannot find symbol
    }
}

interface IShape {
    double area();
    default String describe() { return "Area = " + area(); }
}

class Circle implements IShape {
    double r;
    Circle(double r) { this.r = r; }
    public double area() { return 3.14 * r * r; }
    public double radius() { return r; }
} ^96bL7eSD

Luồng (1) s.describe()
1. javac: s khai báo IShape → chốt gọi interface IShape.describe
2. s không null → object → klass pointer → Klass Circle → itable
3. itable: describe → IShape.describe (Circle không tự viết)
4. chạy describe: this = object Circle, khai báo IShape
5. area() = this.area(): gọi interface → itable → Circle.area → 12.56 ^SjpV8mCV

Luồng (2) c.describe()
1. javac: c khai báo Circle → thấy describe (default kế thừa)
2. chốt gọi virtual Circle.describe → JVM resolve ra ô 7
3. ô 7 của Klass Circle trỏ code default IShape.describe
4. this = object Circle → area() đi như bước 5 của (1)
(C#: lỗi CS1061 — method có thân không chép xuống class) ^aMXJlcGU

Lời gọi x.m(…) ^dqyA5ZaP

Tìm m trong kiểu khai báo của x
+ lớp cha + interface của nó
(default method của interface cũng tính) ^2B3rrzxY

Thấy m? ^ffdrR0N2

❌ error: cannot find symbol
(5) s.radius():
IShape không có radius ^YFQp3FTp

m là loại nào? ^1Su0VUJE

biến kiểu interface — (1) s.describe()
→ chốt: gọi interface IShape.describe
(method nào: JVM tra itable của object) ^5AkR3mlJ

biến kiểu class, method virtual —
(2) c.describe(), (3) c.toString()
→ chốt tên method, JVM resolve ra ô vtable ^Sjs3LEbi

method final / private / static — (4) c.getClass()
→ JVM gọi thẳng, không tra vtable ^2Uw8crMS

không ^aYlVY4Hh

có ^93ZOUVHa

biến x
chỉ chứa reference ^RZ7aOBqP

x null? ^CsHVX0ve

❌ NullPointerException ^7Pvy4wHP

null ^z2eCaG5A

object Circle ^DwFWwQ7u

mark word ^cYRnw8qe

klass pointer ^rIGfP3rA

field r = 2 ^AsN5em0N

(1)(2)(3)
virtual / interface ^EHAEJSAw

Klass Circle (Metaspace) ^o79EfhKX

ô 0–4: equals, hashCode, toString… (của Object)   ◄ (3) toString ^UDRKKOLT

ô 5: area → Circle.area ^Oxkixiri

ô 6: radius → Circle.radius   (có ô, nhưng (5) bị javac chặn) ^egoJsH75

ô 7: describe → IShape.describe (default chép vào)   ◄ (2) ^m6Ez8XLF

interface: ──► Klass IShape ^1bu1Xfks

itable IShape: area → Circle.area   ◄ (1) area() ^q1s8U5e4

itable IShape: describe → IShape.describe (default)   ◄ (1) ^GXaeaS1t

Klass IShape (dùng chung) ^eV2s1IuO

area: không có code ^Wl24ENb3

describe → code default   ◄ (1) (2) ^B2Q0OeKb

(4) Object.getClass ^9UR78UNM

(3) Object.toString ^yKmQnp9R

(1) Circle.area ^0IecDE74

Circle.radius (không chạy) ^1RKR95m3

(1) (2) IShape.describe ^Dd3BBJNn

(4) final: JVM gọi thẳng code, không tra vtable ^L3eFv43i

Nền xanh: object / Klass · trắng: một ô trong đó · xám: code · đỏ: lỗi
◄ (n): ô nằm trên luồng của lời gọi (n) trong code · nét đứt: có code nhưng không chạy · số ô vtable để minh hoạ
Class viết trùng tên method default (c()): sơ đồ D.1.1_Default_trung_ten_mindmap ^BGTUM2vE

%%
## Drawing
```json
{
	"type": "excalidraw",
	"version": 2,
	"source": "https://github.com/zsviczian/obsidian-excalidraw-plugin/releases/tag/2.28.1",
	"elements": [
		{
			"id": "VIVGjPTH",
			"type": "rectangle",
			"x": 0,
			"y": -100,
			"width": 920,
			"height": 1180,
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
			"seed": 1538829851,
			"version": 1,
			"versionNonce": 1312391056,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "4OTLBRXx",
			"type": "text",
			"x": 20,
			"y": -85,
			"width": 486.72,
			"height": 30.0,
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
			"seed": 84277125,
			"version": 1,
			"versionNonce": 243548255,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "JAVAC · chỉ thấy KIỂU KHAI BÁO của biến",
			"rawText": "JAVAC · chỉ thấy KIỂU KHAI BÁO của biến",
			"originalText": "JAVAC · chỉ thấy KIỂU KHAI BÁO của biến",
			"fontSize": 24,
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
			"id": "VL7Cb5Gf",
			"type": "rectangle",
			"x": 1000,
			"y": 540,
			"width": 2820,
			"height": 829,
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
			"index": "b02",
			"roundness": {
				"type": 3
			},
			"seed": 454604885,
			"version": 1,
			"versionNonce": 1391391065,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "PTFufFzb",
			"type": "text",
			"x": 1020,
			"y": 555,
			"width": 411.84000000000003,
			"height": 30.0,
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
			"index": "b03",
			"roundness": null,
			"seed": 346826046,
			"version": 1,
			"versionNonce": 206360622,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "JVM (HotSpot) · đi từ OBJECT thật",
			"rawText": "JVM (HotSpot) · đi từ OBJECT thật",
			"originalText": "JVM (HotSpot) · đi từ OBJECT thật",
			"fontSize": 24,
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
			"id": "EcGZxLd3",
			"type": "rectangle",
			"x": 910,
			"y": -290,
			"width": 2000,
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
			"index": "b04",
			"roundness": {
				"type": 3
			},
			"seed": 892170279,
			"version": 1,
			"versionNonce": 734695316,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "hprZl6Vx"
				}
			],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "hprZl6Vx",
			"type": "text",
			"x": 1142.48,
			"y": -266.0,
			"width": 1535.04,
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
			"index": "b05",
			"roundness": null,
			"seed": 1232433359,
			"version": 1,
			"versionNonce": 208479529,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Gọi một method trong Java: javac chọn gì, JVM đi đường nào · ví dụ IShape / Circle",
			"rawText": "Gọi một method trong Java: javac chọn gì, JVM đi đường nào · ví dụ IShape / Circle",
			"originalText": "Gọi một method trong Java: javac chọn gì, JVM đi đường nào · ví dụ IShape / Circle",
			"fontSize": 36,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "EcGZxLd3",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "lW2hckWm",
			"type": "rectangle",
			"x": 1000,
			"y": -170,
			"width": 740,
			"height": 599.0,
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
			"index": "b06",
			"roundness": {
				"type": 3
			},
			"seed": 487555914,
			"version": 1,
			"versionNonce": 1869555276,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "96bL7eSD"
				}
			],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "96bL7eSD",
			"type": "text",
			"x": 1005,
			"y": -158.0,
			"width": 655.2,
			"height": 575.0,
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
			"index": "b07",
			"roundness": null,
			"seed": 1231356971,
			"version": 1,
			"versionNonce": 699621964,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "class Lab {\n    public static void main(String[] args) {\n        IShape s = new Circle(2);\n        System.out.println(s.describe());   // (1) Area = 12.56\n        Circle c = new Circle(2);\n        System.out.println(c.describe());   // (2) Area = 12.56\n        c.toString();     // (3) virtual (của Object)\n        c.getClass();     // (4) final → gọi thẳng\n        // s.radius();    // (5) ❌ cannot find symbol\n    }\n}\n\ninterface IShape {\n    double area();\n    default String describe() { return \"Area = \" + area(); }\n}\n\nclass Circle implements IShape {\n    double r;\n    Circle(double r) { this.r = r; }\n    public double area() { return 3.14 * r * r; }\n    public double radius() { return r; }\n}",
			"rawText": "class Lab {\n    public static void main(String[] args) {\n        IShape s = new Circle(2);\n        System.out.println(s.describe());   // (1) Area = 12.56\n        Circle c = new Circle(2);\n        System.out.println(c.describe());   // (2) Area = 12.56\n        c.toString();     // (3) virtual (của Object)\n        c.getClass();     // (4) final → gọi thẳng\n        // s.radius();    // (5) ❌ cannot find symbol\n    }\n}\n\ninterface IShape {\n    double area();\n    default String describe() { return \"Area = \" + area(); }\n}\n\nclass Circle implements IShape {\n    double r;\n    Circle(double r) { this.r = r; }\n    public double area() { return 3.14 * r * r; }\n    public double radius() { return r; }\n}",
			"originalText": "class Lab {\n    public static void main(String[] args) {\n        IShape s = new Circle(2);\n        System.out.println(s.describe());   // (1) Area = 12.56\n        Circle c = new Circle(2);\n        System.out.println(c.describe());   // (2) Area = 12.56\n        c.toString();     // (3) virtual (của Object)\n        c.getClass();     // (4) final → gọi thẳng\n        // s.radius();    // (5) ❌ cannot find symbol\n    }\n}\n\ninterface IShape {\n    double area();\n    default String describe() { return \"Area = \" + area(); }\n}\n\nclass Circle implements IShape {\n    double r;\n    Circle(double r) { this.r = r; }\n    public double area() { return 3.14 * r * r; }\n    public double radius() { return r; }\n}",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "lW2hckWm",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "94NNWA52",
			"type": "rectangle",
			"x": 1760,
			"y": -100,
			"width": 1000,
			"height": 182.0,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "#f1f3f5",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b08",
			"roundness": {
				"type": 3
			},
			"seed": 429240910,
			"version": 1,
			"versionNonce": 901643478,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "SjpV8mCV"
				}
			],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "SjpV8mCV",
			"type": "text",
			"x": 1765,
			"y": -84.0,
			"width": 717.6,
			"height": 150.0,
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
			"roundness": null,
			"seed": 921123954,
			"version": 1,
			"versionNonce": 288360028,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Luồng (1) s.describe()\n1. javac: s khai báo IShape → chốt gọi interface IShape.describe\n2. s không null → object → klass pointer → Klass Circle → itable\n3. itable: describe → IShape.describe (Circle không tự viết)\n4. chạy describe: this = object Circle, khai báo IShape\n5. area() = this.area(): gọi interface → itable → Circle.area → 12.56",
			"rawText": "Luồng (1) s.describe()\n1. javac: s khai báo IShape → chốt gọi interface IShape.describe\n2. s không null → object → klass pointer → Klass Circle → itable\n3. itable: describe → IShape.describe (Circle không tự viết)\n4. chạy describe: this = object Circle, khai báo IShape\n5. area() = this.area(): gọi interface → itable → Circle.area → 12.56",
			"originalText": "Luồng (1) s.describe()\n1. javac: s khai báo IShape → chốt gọi interface IShape.describe\n2. s không null → object → klass pointer → Klass Circle → itable\n3. itable: describe → IShape.describe (Circle không tự viết)\n4. chạy describe: this = object Circle, khai báo IShape\n5. area() = this.area(): gọi interface → itable → Circle.area → 12.56",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "94NNWA52",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "p9wODFMp",
			"type": "rectangle",
			"x": 2840,
			"y": -100,
			"width": 1000,
			"height": 182.0,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "#f1f3f5",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0A",
			"roundness": {
				"type": 3
			},
			"seed": 777786516,
			"version": 1,
			"versionNonce": 40703166,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "aMXJlcGU"
				}
			],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "aMXJlcGU",
			"type": "text",
			"x": 2845,
			"y": -84.0,
			"width": 634.4,
			"height": 150.0,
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
			"seed": 396834318,
			"version": 1,
			"versionNonce": 286459573,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Luồng (2) c.describe()\n1. javac: c khai báo Circle → thấy describe (default kế thừa)\n2. chốt gọi virtual Circle.describe → JVM resolve ra ô 7\n3. ô 7 của Klass Circle trỏ code default IShape.describe\n4. this = object Circle → area() đi như bước 5 của (1)\n(C#: lỗi CS1061 — method có thân không chép xuống class)",
			"rawText": "Luồng (2) c.describe()\n1. javac: c khai báo Circle → thấy describe (default kế thừa)\n2. chốt gọi virtual Circle.describe → JVM resolve ra ô 7\n3. ô 7 của Klass Circle trỏ code default IShape.describe\n4. this = object Circle → area() đi như bước 5 của (1)\n(C#: lỗi CS1061 — method có thân không chép xuống class)",
			"originalText": "Luồng (2) c.describe()\n1. javac: c khai báo Circle → thấy describe (default kế thừa)\n2. chốt gọi virtual Circle.describe → JVM resolve ra ô 7\n3. ô 7 của Klass Circle trỏ code default IShape.describe\n4. this = object Circle → area() đi như bước 5 của (1)\n(C#: lỗi CS1061 — method có thân không chép xuống class)",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "p9wODFMp",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "RP1tFggu",
			"type": "rectangle",
			"x": 220,
			"y": -20,
			"width": 400,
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
			"index": "b0C",
			"roundness": {
				"type": 3
			},
			"seed": 902932414,
			"version": 1,
			"versionNonce": 636566532,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "dqyA5ZaP"
				},
				{
					"id": "RUIUrpyq",
					"type": "arrow"
				}
			],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "dqyA5ZaP",
			"type": "text",
			"x": 318.08,
			"y": -8.0,
			"width": 203.84,
			"height": 35.0,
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
			"seed": 31043071,
			"version": 1,
			"versionNonce": 1637638508,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Lời gọi x.m(…)",
			"rawText": "Lời gọi x.m(…)",
			"originalText": "Lời gọi x.m(…)",
			"fontSize": 28,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "RP1tFggu",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "jj2gPB9U",
			"type": "rectangle",
			"x": 70,
			"y": 80,
			"width": 700,
			"height": 114.5,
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
				"type": 3
			},
			"seed": 1865046595,
			"version": 1,
			"versionNonce": 2037988922,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "2B3rrzxY"
				},
				{
					"id": "RUIUrpyq",
					"type": "arrow"
				},
				{
					"id": "xOEkGrXR",
					"type": "arrow"
				}
			],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "2B3rrzxY",
			"type": "text",
			"x": 75,
			"y": 96.0,
			"width": 457.6,
			"height": 82.5,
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
			"seed": 718523517,
			"version": 1,
			"versionNonce": 1453854059,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Tìm m trong kiểu khai báo của x\n+ lớp cha + interface của nó\n(default method của interface cũng tính)",
			"rawText": "Tìm m trong kiểu khai báo của x\n+ lớp cha + interface của nó\n(default method của interface cũng tính)",
			"originalText": "Tìm m trong kiểu khai báo của x\n+ lớp cha + interface của nó\n(default method của interface cũng tính)",
			"fontSize": 22,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "jj2gPB9U",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "xDHSpfko",
			"type": "diamond",
			"x": 300,
			"y": 240,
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
			"index": "b0G",
			"roundness": {
				"type": 2
			},
			"seed": 295420744,
			"version": 1,
			"versionNonce": 1194786722,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "ffdrR0N2"
				},
				{
					"id": "xOEkGrXR",
					"type": "arrow"
				},
				{
					"id": "uUsCg3IV",
					"type": "arrow"
				},
				{
					"id": "QO4BaZEJ",
					"type": "arrow"
				}
			],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "ffdrR0N2",
			"type": "text",
			"x": 376.32,
			"y": 290.0,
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
			"index": "b0H",
			"roundness": null,
			"seed": 308623445,
			"version": 1,
			"versionNonce": 1594977753,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Thấy m?",
			"rawText": "Thấy m?",
			"originalText": "Thấy m?",
			"fontSize": 24,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "xDHSpfko",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "mdPfCmPb",
			"type": "rectangle",
			"x": 612,
			"y": 250,
			"width": 300,
			"height": 99.5,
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
			"index": "b0I",
			"roundness": {
				"type": 3
			},
			"seed": 1799146764,
			"version": 1,
			"versionNonce": 405658221,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "YFQp3FTp"
				},
				{
					"id": "uUsCg3IV",
					"type": "arrow"
				}
			],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "YFQp3FTp",
			"type": "text",
			"x": 617,
			"y": 266.0,
			"width": 252.72,
			"height": 67.5,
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
			"seed": 315714345,
			"version": 1,
			"versionNonce": 711177253,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "❌ error: cannot find symbol\n(5) s.radius():\nIShape không có radius",
			"rawText": "❌ error: cannot find symbol\n(5) s.radius():\nIShape không có radius",
			"originalText": "❌ error: cannot find symbol\n(5) s.radius():\nIShape không có radius",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "mdPfCmPb",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "1FYwDqnO",
			"type": "diamond",
			"x": 220,
			"y": 420,
			"width": 400,
			"height": 150,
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
			"index": "b0K",
			"roundness": {
				"type": 2
			},
			"seed": 787624852,
			"version": 1,
			"versionNonce": 276286452,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "1Su0VUJE"
				},
				{
					"id": "QO4BaZEJ",
					"type": "arrow"
				},
				{
					"id": "c8fksZUC",
					"type": "arrow"
				},
				{
					"id": "sVv1ythO",
					"type": "arrow"
				},
				{
					"id": "XcDyPO01",
					"type": "arrow"
				}
			],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "1Su0VUJE",
			"type": "text",
			"x": 332.64,
			"y": 480.0,
			"width": 174.72,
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
			"index": "b0L",
			"roundness": null,
			"seed": 474121756,
			"version": 1,
			"versionNonce": 1550861909,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "m là loại nào?",
			"rawText": "m là loại nào?",
			"originalText": "m là loại nào?",
			"fontSize": 24,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "1FYwDqnO",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "Ofb6lXEa",
			"type": "rectangle",
			"x": 40,
			"y": 640,
			"width": 760,
			"height": 114.5,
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
			"index": "b0M",
			"roundness": {
				"type": 3
			},
			"seed": 385466560,
			"version": 1,
			"versionNonce": 389998575,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "5AkR3mlJ"
				},
				{
					"id": "c8fksZUC",
					"type": "arrow"
				},
				{
					"id": "6JOsULWI",
					"type": "arrow"
				}
			],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "5AkR3mlJ",
			"type": "text",
			"x": 45,
			"y": 656.0,
			"width": 446.16,
			"height": 82.5,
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
			"index": "b0N",
			"roundness": null,
			"seed": 1438915886,
			"version": 1,
			"versionNonce": 1050621204,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "biến kiểu interface — (1) s.describe()\n→ chốt: gọi interface IShape.describe\n(method nào: JVM tra itable của object)",
			"rawText": "biến kiểu interface — (1) s.describe()\n→ chốt: gọi interface IShape.describe\n(method nào: JVM tra itable của object)",
			"originalText": "biến kiểu interface — (1) s.describe()\n→ chốt: gọi interface IShape.describe\n(method nào: JVM tra itable của object)",
			"fontSize": 22,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "Ofb6lXEa",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "g5jt5wSW",
			"type": "rectangle",
			"x": 40,
			"y": 790,
			"width": 760,
			"height": 114.5,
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
			"index": "b0O",
			"roundness": {
				"type": 3
			},
			"seed": 418522789,
			"version": 1,
			"versionNonce": 1147453001,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "Sjs3LEbi"
				},
				{
					"id": "sVv1ythO",
					"type": "arrow"
				},
				{
					"id": "mqGm5LPm",
					"type": "arrow"
				}
			],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "Sjs3LEbi",
			"type": "text",
			"x": 45,
			"y": 806.0,
			"width": 480.48,
			"height": 82.5,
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
			"roundness": null,
			"seed": 1434831982,
			"version": 1,
			"versionNonce": 1869987079,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "biến kiểu class, method virtual —\n(2) c.describe(), (3) c.toString()\n→ chốt tên method, JVM resolve ra ô vtable",
			"rawText": "biến kiểu class, method virtual —\n(2) c.describe(), (3) c.toString()\n→ chốt tên method, JVM resolve ra ô vtable",
			"originalText": "biến kiểu class, method virtual —\n(2) c.describe(), (3) c.toString()\n→ chốt tên method, JVM resolve ra ô vtable",
			"fontSize": 22,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "g5jt5wSW",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "rKs3ks8x",
			"type": "rectangle",
			"x": 40,
			"y": 940,
			"width": 760,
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
			"index": "b0Q",
			"roundness": {
				"type": 3
			},
			"seed": 504385992,
			"version": 1,
			"versionNonce": 69175576,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "2Uw8crMS"
				},
				{
					"id": "XcDyPO01",
					"type": "arrow"
				},
				{
					"id": "83j9Ylw8",
					"type": "arrow"
				}
			],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "2Uw8crMS",
			"type": "text",
			"x": 45,
			"y": 956.0,
			"width": 572.0,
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
			"index": "b0R",
			"roundness": null,
			"seed": 495180226,
			"version": 1,
			"versionNonce": 662255455,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "method final / private / static — (4) c.getClass()\n→ JVM gọi thẳng, không tra vtable",
			"rawText": "method final / private / static — (4) c.getClass()\n→ JVM gọi thẳng, không tra vtable",
			"originalText": "method final / private / static — (4) c.getClass()\n→ JVM gọi thẳng, không tra vtable",
			"fontSize": 22,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "rKs3ks8x",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "RUIUrpyq",
			"type": "arrow",
			"x": 420.0,
			"y": 39,
			"width": 0,
			"height": 41.0,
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
			"index": "b0S",
			"roundness": {
				"type": 2
			},
			"seed": 630402516,
			"version": 1,
			"versionNonce": 1269759137,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661263,
			"created": 1796826661263,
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
					41.0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "RP1tFggu",
				"mode": "orbit",
				"fixedPoint": [
					0.5,
					1
				]
			},
			"endBinding": {
				"elementId": "jj2gPB9U",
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
			"id": "xOEkGrXR",
			"type": "arrow",
			"x": 420.0,
			"y": 194.5,
			"width": 0,
			"height": 45.5,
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
			"index": "b0T",
			"roundness": {
				"type": 2
			},
			"seed": 1975412938,
			"version": 1,
			"versionNonce": 244750458,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661263,
			"created": 1796826661263,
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
					45.5
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "jj2gPB9U",
				"mode": "orbit",
				"fixedPoint": [
					0.5,
					1
				]
			},
			"endBinding": {
				"elementId": "xDHSpfko",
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
			"id": "uUsCg3IV",
			"type": "arrow",
			"x": 540,
			"y": 305.0,
			"width": 72,
			"height": 5.25,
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
			"index": "b0U",
			"roundness": {
				"type": 2
			},
			"seed": 1085136290,
			"version": 1,
			"versionNonce": 1037543587,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					72,
					-5.25
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "xDHSpfko",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "mdPfCmPb",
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
			"id": "aYlVY4Hh",
			"type": "text",
			"x": 546,
			"y": 334,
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
			"index": "b0V",
			"roundness": null,
			"seed": 1708900699,
			"version": 1,
			"versionNonce": 1268141617,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661263,
			"created": 1796826661263,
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
			"id": "QO4BaZEJ",
			"type": "arrow",
			"x": 420.0,
			"y": 370,
			"width": 0,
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
			"index": "b0W",
			"roundness": {
				"type": 2
			},
			"seed": 475361269,
			"version": 1,
			"versionNonce": 1706347465,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661263,
			"created": 1796826661263,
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
					50
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "xDHSpfko",
				"mode": "orbit",
				"fixedPoint": [
					0.5,
					1
				]
			},
			"endBinding": {
				"elementId": "1FYwDqnO",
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
			"id": "93ZOUVHa",
			"type": "text",
			"x": 432,
			"y": 378,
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
			"index": "b0X",
			"roundness": null,
			"seed": 1537945474,
			"version": 1,
			"versionNonce": 1909793009,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661263,
			"created": 1796826661263,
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
			"id": "c8fksZUC",
			"type": "arrow",
			"x": 420.0,
			"y": 570,
			"width": 0,
			"height": 70.0,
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
			"index": "b0Y",
			"roundness": {
				"type": 2
			},
			"seed": 1069863147,
			"version": 1,
			"versionNonce": 2114195147,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661263,
			"created": 1796826661263,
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
					70.0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "1FYwDqnO",
				"mode": "orbit",
				"fixedPoint": [
					0.5,
					1
				]
			},
			"endBinding": {
				"elementId": "Ofb6lXEa",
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
			"id": "sVv1ythO",
			"type": "arrow",
			"x": 220,
			"y": 495.0,
			"width": 200,
			"height": 352.25,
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
			"index": "b0Z",
			"roundness": null,
			"seed": 1809854216,
			"version": 1,
			"versionNonce": 1629792068,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					-200,
					0.0
				],
				[
					-200,
					352.25
				],
				[
					-180,
					352.25
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "1FYwDqnO",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5
				]
			},
			"endBinding": {
				"elementId": "g5jt5wSW",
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
			"id": "XcDyPO01",
			"type": "arrow",
			"x": 220,
			"y": 495.0,
			"width": 200,
			"height": 488.5,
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
			"index": "b0a",
			"roundness": null,
			"seed": 1943821571,
			"version": 1,
			"versionNonce": 248866281,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					-200,
					0.0
				],
				[
					-200,
					488.5
				],
				[
					-180,
					488.5
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "1FYwDqnO",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5
				]
			},
			"endBinding": {
				"elementId": "rKs3ks8x",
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
			"id": "g0Qc7bfR",
			"type": "rectangle",
			"x": 1060,
			"y": 720,
			"width": 300,
			"height": 92.0,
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
			"index": "b0b",
			"roundness": {
				"type": 3
			},
			"seed": 44515872,
			"version": 1,
			"versionNonce": 1652845664,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "RZ7aOBqP"
				},
				{
					"id": "6JOsULWI",
					"type": "arrow"
				},
				{
					"id": "mqGm5LPm",
					"type": "arrow"
				},
				{
					"id": "83j9Ylw8",
					"type": "arrow"
				},
				{
					"id": "LBe2QOuM",
					"type": "arrow"
				}
			],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "RZ7aOBqP",
			"type": "text",
			"x": 1065,
			"y": 736.0,
			"width": 224.64000000000001,
			"height": 60.0,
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
			"seed": 1821623464,
			"version": 1,
			"versionNonce": 1868510212,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "biến x\nchỉ chứa reference",
			"rawText": "biến x\nchỉ chứa reference",
			"originalText": "biến x\nchỉ chứa reference",
			"fontSize": 24,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "g0Qc7bfR",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "6JOsULWI",
			"type": "arrow",
			"x": 800,
			"y": 697.25,
			"width": 260,
			"height": 45.75,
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
			"index": "b0d",
			"roundness": {
				"type": 2
			},
			"seed": 1636544939,
			"version": 1,
			"versionNonce": 1276964640,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					260,
					45.75
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "Ofb6lXEa",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "g0Qc7bfR",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.25
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "mqGm5LPm",
			"type": "arrow",
			"x": 800,
			"y": 847.25,
			"width": 260,
			"height": 81.25,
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
			"index": "b0e",
			"roundness": {
				"type": 2
			},
			"seed": 1235608067,
			"version": 1,
			"versionNonce": 1637250910,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					260,
					-81.25
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "g5jt5wSW",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "g0Qc7bfR",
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
			"id": "83j9Ylw8",
			"type": "arrow",
			"x": 800,
			"y": 983.5,
			"width": 260,
			"height": 194.5,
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
			"seed": 807234445,
			"version": 1,
			"versionNonce": 636725911,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					260,
					-194.5
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "rKs3ks8x",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "g0Qc7bfR",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.75
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "ydUteBpl",
			"type": "diamond",
			"x": 1440,
			"y": 690,
			"width": 240,
			"height": 150,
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
			"index": "b0g",
			"roundness": {
				"type": 2
			},
			"seed": 1293883610,
			"version": 1,
			"versionNonce": 1938268083,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "CsHVX0ve"
				},
				{
					"id": "LBe2QOuM",
					"type": "arrow"
				},
				{
					"id": "7yujbMmK",
					"type": "arrow"
				},
				{
					"id": "6cysZ99S",
					"type": "arrow"
				},
				{
					"id": "emexaJzM",
					"type": "arrow"
				}
			],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "CsHVX0ve",
			"type": "text",
			"x": 1516.32,
			"y": 750.0,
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
			"index": "b0h",
			"roundness": null,
			"seed": 473496494,
			"version": 1,
			"versionNonce": 483348132,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "x null?",
			"rawText": "x null?",
			"originalText": "x null?",
			"fontSize": 24,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "ydUteBpl",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "hM4Jcfmk",
			"type": "rectangle",
			"x": 1400,
			"y": 890,
			"width": 320,
			"height": 49,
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
			"index": "b0i",
			"roundness": {
				"type": 3
			},
			"seed": 1453001496,
			"version": 1,
			"versionNonce": 1186229512,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "7Pvy4wHP"
				},
				{
					"id": "7yujbMmK",
					"type": "arrow"
				}
			],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "7Pvy4wHP",
			"type": "text",
			"x": 1445.6,
			"y": 902.0,
			"width": 228.8,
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
			"index": "b0j",
			"roundness": null,
			"seed": 1393102719,
			"version": 1,
			"versionNonce": 2095677650,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "❌ NullPointerException",
			"rawText": "❌ NullPointerException",
			"originalText": "❌ NullPointerException",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "hM4Jcfmk",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "LBe2QOuM",
			"type": "arrow",
			"x": 1360,
			"y": 766.0,
			"width": 80,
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
			"index": "b0k",
			"roundness": {
				"type": 2
			},
			"seed": 2098963895,
			"version": 1,
			"versionNonce": 1278974009,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661263,
			"created": 1796826661263,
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
					-1.0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "g0Qc7bfR",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "ydUteBpl",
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
			"id": "7yujbMmK",
			"type": "arrow",
			"x": 1560.0,
			"y": 840,
			"width": 0,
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
			"index": "b0l",
			"roundness": {
				"type": 2
			},
			"seed": 591378306,
			"version": 1,
			"versionNonce": 1619633841,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661263,
			"created": 1796826661263,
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
					50
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "ydUteBpl",
				"mode": "orbit",
				"fixedPoint": [
					0.5,
					1
				]
			},
			"endBinding": {
				"elementId": "hM4Jcfmk",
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
			"id": "z2eCaG5A",
			"type": "text",
			"x": 1570,
			"y": 848,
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
			"index": "b0m",
			"roundness": null,
			"seed": 2081785474,
			"version": 1,
			"versionNonce": 1071523210,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "null",
			"rawText": "null",
			"originalText": "null",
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
			"id": "f2jOb4rF",
			"type": "rectangle",
			"x": 1900,
			"y": 720,
			"width": 340,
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
			"index": "b0n",
			"roundness": {
				"type": 3
			},
			"seed": 1102066924,
			"version": 1,
			"versionNonce": 1043014281,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "DwFWwQ7u"
				},
				{
					"id": "6cysZ99S",
					"type": "arrow"
				}
			],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "DwFWwQ7u",
			"type": "text",
			"x": 1982.12,
			"y": 733.25,
			"width": 175.76000000000002,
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
			"index": "b0o",
			"roundness": null,
			"seed": 1733202916,
			"version": 1,
			"versionNonce": 1456734043,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "object Circle",
			"rawText": "object Circle",
			"originalText": "object Circle",
			"fontSize": 26,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "f2jOb4rF",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "XXYgImhW",
			"type": "rectangle",
			"x": 1900,
			"y": 779,
			"width": 340,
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
			"seed": 399170422,
			"version": 1,
			"versionNonce": 1366808532,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "cYRnw8qe"
				}
			],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "cYRnw8qe",
			"type": "text",
			"x": 1905,
			"y": 791.0,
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
			"index": "b0q",
			"roundness": null,
			"seed": 910634691,
			"version": 1,
			"versionNonce": 682675628,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661263,
			"created": 1796826661263,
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
			"containerId": "XXYgImhW",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "UaRp4dRb",
			"type": "rectangle",
			"x": 1900,
			"y": 828,
			"width": 340,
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
			"seed": 1956882412,
			"version": 1,
			"versionNonce": 1620123750,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "rIGfP3rA"
				},
				{
					"id": "Kz2cTEJA",
					"type": "arrow"
				}
			],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "rIGfP3rA",
			"type": "text",
			"x": 1905,
			"y": 840.0,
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
			"index": "b0s",
			"roundness": null,
			"seed": 715183596,
			"version": 1,
			"versionNonce": 1944437080,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661263,
			"created": 1796826661263,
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
			"containerId": "UaRp4dRb",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "2ikDH7Mi",
			"type": "rectangle",
			"x": 1900,
			"y": 877,
			"width": 340,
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
			"seed": 1033764754,
			"version": 1,
			"versionNonce": 1243517813,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "AsN5em0N"
				}
			],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "AsN5em0N",
			"type": "text",
			"x": 1905,
			"y": 889.0,
			"width": 114.4,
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
			"seed": 1689066801,
			"version": 1,
			"versionNonce": 1452028672,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "field r = 2",
			"rawText": "field r = 2",
			"originalText": "field r = 2",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "2ikDH7Mi",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "6cysZ99S",
			"type": "arrow",
			"x": 1680,
			"y": 765.0,
			"width": 220,
			"height": 15.5,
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
			"seed": 290400766,
			"version": 1,
			"versionNonce": 1430517108,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					220,
					-15.5
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "ydUteBpl",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "f2jOb4rF",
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
			"id": "EHAEJSAw",
			"type": "text",
			"x": 1692,
			"y": 680,
			"width": 177.84,
			"height": 45.0,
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
			"index": "b0w",
			"roundness": null,
			"seed": 676269436,
			"version": 1,
			"versionNonce": 1237076354,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "(1)(2)(3)\nvirtual / interface",
			"rawText": "(1)(2)(3)\nvirtual / interface",
			"originalText": "(1)(2)(3)\nvirtual / interface",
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
			"id": "x9ks648v",
			"type": "rectangle",
			"x": 2380,
			"y": 700,
			"width": 860,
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
			"index": "b0x",
			"roundness": {
				"type": 3
			},
			"seed": 2109161549,
			"version": 1,
			"versionNonce": 1110004692,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "o79EfhKX"
				},
				{
					"id": "Kz2cTEJA",
					"type": "arrow"
				}
			],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "o79EfhKX",
			"type": "text",
			"x": 2647.76,
			"y": 713.25,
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
			"index": "b0y",
			"roundness": null,
			"seed": 470255918,
			"version": 1,
			"versionNonce": 2021017867,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661263,
			"created": 1796826661263,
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
			"containerId": "x9ks648v",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "8el5JECx",
			"type": "rectangle",
			"x": 2380,
			"y": 759,
			"width": 860,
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
			"index": "b0z",
			"roundness": {
				"type": 3
			},
			"seed": 196560836,
			"version": 1,
			"versionNonce": 1383584273,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "UDRKKOLT"
				},
				{
					"id": "3Jp9ls5H",
					"type": "arrow"
				}
			],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "UDRKKOLT",
			"type": "text",
			"x": 2385,
			"y": 771.0,
			"width": 665.6,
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
			"index": "b10",
			"roundness": null,
			"seed": 217586459,
			"version": 1,
			"versionNonce": 1600952419,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "ô 0–4: equals, hashCode, toString… (của Object)   ◄ (3) toString",
			"rawText": "ô 0–4: equals, hashCode, toString… (của Object)   ◄ (3) toString",
			"originalText": "ô 0–4: equals, hashCode, toString… (của Object)   ◄ (3) toString",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "8el5JECx",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "tuU7j4Ca",
			"type": "rectangle",
			"x": 2380,
			"y": 808,
			"width": 860,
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
			"index": "b11",
			"roundness": {
				"type": 3
			},
			"seed": 100673771,
			"version": 1,
			"versionNonce": 1253762555,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "Oxkixiri"
				},
				{
					"id": "09FHN6vy",
					"type": "arrow"
				}
			],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "Oxkixiri",
			"type": "text",
			"x": 2385,
			"y": 820.0,
			"width": 239.20000000000002,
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
			"index": "b12",
			"roundness": null,
			"seed": 822046334,
			"version": 1,
			"versionNonce": 1793048587,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "ô 5: area → Circle.area",
			"rawText": "ô 5: area → Circle.area",
			"originalText": "ô 5: area → Circle.area",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "tuU7j4Ca",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "nqw5Th3Z",
			"type": "rectangle",
			"x": 2380,
			"y": 857,
			"width": 860,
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
			"index": "b13",
			"roundness": {
				"type": 3
			},
			"seed": 565284352,
			"version": 1,
			"versionNonce": 123231613,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "egoJsH75"
				},
				{
					"id": "UDuguIiI",
					"type": "arrow"
				}
			],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "egoJsH75",
			"type": "text",
			"x": 2385,
			"y": 869.0,
			"width": 634.4,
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
			"index": "b14",
			"roundness": null,
			"seed": 774651172,
			"version": 1,
			"versionNonce": 1481205108,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "ô 6: radius → Circle.radius   (có ô, nhưng (5) bị javac chặn)",
			"rawText": "ô 6: radius → Circle.radius   (có ô, nhưng (5) bị javac chặn)",
			"originalText": "ô 6: radius → Circle.radius   (có ô, nhưng (5) bị javac chặn)",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "nqw5Th3Z",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "NSqG6jeI",
			"type": "rectangle",
			"x": 2380,
			"y": 906,
			"width": 860,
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
			"index": "b15",
			"roundness": {
				"type": 3
			},
			"seed": 1330767171,
			"version": 1,
			"versionNonce": 976198990,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "m6Ez8XLF"
				},
				{
					"id": "brpPQA8j",
					"type": "arrow"
				}
			],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "m6Ez8XLF",
			"type": "text",
			"x": 2385,
			"y": 918.0,
			"width": 603.2,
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
			"index": "b16",
			"roundness": null,
			"seed": 464480308,
			"version": 1,
			"versionNonce": 296406917,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "ô 7: describe → IShape.describe (default chép vào)   ◄ (2)",
			"rawText": "ô 7: describe → IShape.describe (default chép vào)   ◄ (2)",
			"originalText": "ô 7: describe → IShape.describe (default chép vào)   ◄ (2)",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "NSqG6jeI",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "kkLWCWIg",
			"type": "rectangle",
			"x": 2380,
			"y": 955,
			"width": 860,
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
			"index": "b17",
			"roundness": {
				"type": 3
			},
			"seed": 1563892464,
			"version": 1,
			"versionNonce": 372149239,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "1bu1Xfks"
				},
				{
					"id": "27vxrNSU",
					"type": "arrow"
				}
			],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "1bu1Xfks",
			"type": "text",
			"x": 2385,
			"y": 967.0,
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
			"index": "b18",
			"roundness": null,
			"seed": 150820412,
			"version": 1,
			"versionNonce": 179804623,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661263,
			"created": 1796826661263,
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
			"containerId": "kkLWCWIg",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "lHCfudq2",
			"type": "rectangle",
			"x": 2380,
			"y": 1004,
			"width": 860,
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
			"seed": 158120244,
			"version": 1,
			"versionNonce": 930064019,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "q1s8U5e4"
				}
			],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "q1s8U5e4",
			"type": "text",
			"x": 2385,
			"y": 1016.0,
			"width": 499.20000000000005,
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
			"seed": 995980466,
			"version": 1,
			"versionNonce": 797306066,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "itable IShape: area → Circle.area   ◄ (1) area()",
			"rawText": "itable IShape: area → Circle.area   ◄ (1) area()",
			"originalText": "itable IShape: area → Circle.area   ◄ (1) area()",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "lHCfudq2",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "4M6p5FFc",
			"type": "rectangle",
			"x": 2380,
			"y": 1053,
			"width": 860,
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
			"seed": 139606598,
			"version": 1,
			"versionNonce": 737201805,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "GXaeaS1t"
				}
			],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "GXaeaS1t",
			"type": "text",
			"x": 2385,
			"y": 1065.0,
			"width": 613.6,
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
			"seed": 959407663,
			"version": 1,
			"versionNonce": 619018680,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "itable IShape: describe → IShape.describe (default)   ◄ (1)",
			"rawText": "itable IShape: describe → IShape.describe (default)   ◄ (1)",
			"originalText": "itable IShape: describe → IShape.describe (default)   ◄ (1)",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "4M6p5FFc",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "Kz2cTEJA",
			"type": "arrow",
			"x": 2240,
			"y": 852.5,
			"width": 140,
			"height": 123.0,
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
			"roundness": {
				"type": 2
			},
			"seed": 1046894900,
			"version": 1,
			"versionNonce": 1547254859,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					140,
					-123.0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "UaRp4dRb",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "x9ks648v",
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
			"id": "HRtMBjlA",
			"type": "rectangle",
			"x": 2380,
			"y": 1172,
			"width": 860,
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
			"index": "b1E",
			"roundness": {
				"type": 3
			},
			"seed": 502861460,
			"version": 1,
			"versionNonce": 1855166018,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "eV2s1IuO"
				},
				{
					"id": "27vxrNSU",
					"type": "arrow"
				}
			],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "eV2s1IuO",
			"type": "text",
			"x": 2641.0,
			"y": 1185.25,
			"width": 338.0,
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
			"index": "b1F",
			"roundness": null,
			"seed": 821849643,
			"version": 1,
			"versionNonce": 1172480516,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Klass IShape (dùng chung)",
			"rawText": "Klass IShape (dùng chung)",
			"originalText": "Klass IShape (dùng chung)",
			"fontSize": 26,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "HRtMBjlA",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "Zcm3EEaQ",
			"type": "rectangle",
			"x": 2380,
			"y": 1231,
			"width": 860,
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
			"index": "b1G",
			"roundness": {
				"type": 3
			},
			"seed": 921105737,
			"version": 1,
			"versionNonce": 1418025336,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "Wl24ENb3"
				}
			],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "Wl24ENb3",
			"type": "text",
			"x": 2385,
			"y": 1243.0,
			"width": 197.6,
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
			"index": "b1H",
			"roundness": null,
			"seed": 1934435312,
			"version": 1,
			"versionNonce": 409245286,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "area: không có code",
			"rawText": "area: không có code",
			"originalText": "area: không có code",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "Zcm3EEaQ",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "ub2KwE9N",
			"type": "rectangle",
			"x": 2380,
			"y": 1280,
			"width": 860,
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
			"index": "b1I",
			"roundness": {
				"type": 3
			},
			"seed": 855269822,
			"version": 1,
			"versionNonce": 1725160807,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "B2Q0OeKb"
				},
				{
					"id": "reGMk4X3",
					"type": "arrow"
				}
			],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "B2Q0OeKb",
			"type": "text",
			"x": 2385,
			"y": 1292.0,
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
			"index": "b1J",
			"roundness": null,
			"seed": 473140443,
			"version": 1,
			"versionNonce": 743542273,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "describe → code default   ◄ (1) (2)",
			"rawText": "describe → code default   ◄ (1) (2)",
			"originalText": "describe → code default   ◄ (1) (2)",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "ub2KwE9N",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "27vxrNSU",
			"type": "arrow",
			"x": 2380,
			"y": 979.5,
			"width": 50,
			"height": 222.0,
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
			"roundness": null,
			"seed": 1191332681,
			"version": 1,
			"versionNonce": 1035367216,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					-50,
					0.0
				],
				[
					-50,
					222.0
				],
				[
					0,
					222.0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "kkLWCWIg",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5
				]
			},
			"endBinding": {
				"elementId": "HRtMBjlA",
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
			"id": "6orMklHO",
			"type": "rectangle",
			"x": 3360,
			"y": 620,
			"width": 400,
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
			"index": "b1L",
			"roundness": {
				"type": 3
			},
			"seed": 21275705,
			"version": 1,
			"versionNonce": 1655965660,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "9UR78UNM"
				},
				{
					"id": "emexaJzM",
					"type": "arrow"
				}
			],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "9UR78UNM",
			"type": "text",
			"x": 3461.2,
			"y": 627.5,
			"width": 197.6,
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
			"index": "b1M",
			"roundness": null,
			"seed": 1339758470,
			"version": 1,
			"versionNonce": 1139105952,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "(4) Object.getClass",
			"rawText": "(4) Object.getClass",
			"originalText": "(4) Object.getClass",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "6orMklHO",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "vVLiksrs",
			"type": "rectangle",
			"x": 3360,
			"y": 763.5,
			"width": 400,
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
			"index": "b1N",
			"roundness": {
				"type": 3
			},
			"seed": 526338874,
			"version": 1,
			"versionNonce": 1980651188,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "yKmQnp9R"
				},
				{
					"id": "3Jp9ls5H",
					"type": "arrow"
				}
			],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "yKmQnp9R",
			"type": "text",
			"x": 3461.2,
			"y": 771.0,
			"width": 197.6,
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
			"index": "b1O",
			"roundness": null,
			"seed": 382475086,
			"version": 1,
			"versionNonce": 1438961349,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "(3) Object.toString",
			"rawText": "(3) Object.toString",
			"originalText": "(3) Object.toString",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "vVLiksrs",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "T1ehNVdw",
			"type": "rectangle",
			"x": 3360,
			"y": 812.5,
			"width": 400,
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
			"index": "b1P",
			"roundness": {
				"type": 3
			},
			"seed": 606258830,
			"version": 1,
			"versionNonce": 1650221914,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "0IecDE74"
				},
				{
					"id": "09FHN6vy",
					"type": "arrow"
				}
			],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "0IecDE74",
			"type": "text",
			"x": 3482.0,
			"y": 820.0,
			"width": 156.0,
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
			"index": "b1Q",
			"roundness": null,
			"seed": 435882636,
			"version": 1,
			"versionNonce": 1930089258,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "(1) Circle.area",
			"rawText": "(1) Circle.area",
			"originalText": "(1) Circle.area",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "T1ehNVdw",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "zxz2nIrH",
			"type": "rectangle",
			"x": 3360,
			"y": 861.5,
			"width": 400,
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
			"index": "b1R",
			"roundness": {
				"type": 3
			},
			"seed": 826864613,
			"version": 1,
			"versionNonce": 1465248027,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "1RKR95m3"
				},
				{
					"id": "UDuguIiI",
					"type": "arrow"
				}
			],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "1RKR95m3",
			"type": "text",
			"x": 3424.8,
			"y": 869.0,
			"width": 270.40000000000003,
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
			"index": "b1S",
			"roundness": null,
			"seed": 1736124841,
			"version": 1,
			"versionNonce": 1750802771,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Circle.radius (không chạy)",
			"rawText": "Circle.radius (không chạy)",
			"originalText": "Circle.radius (không chạy)",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "zxz2nIrH",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "ukWQltxf",
			"type": "rectangle",
			"x": 3360,
			"y": 910.5,
			"width": 400,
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
			"index": "b1T",
			"roundness": {
				"type": 3
			},
			"seed": 1541994997,
			"version": 1,
			"versionNonce": 666765794,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "Dd3BBJNn"
				},
				{
					"id": "brpPQA8j",
					"type": "arrow"
				},
				{
					"id": "reGMk4X3",
					"type": "arrow"
				}
			],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "Dd3BBJNn",
			"type": "text",
			"x": 3440.4,
			"y": 918.0,
			"width": 239.20000000000002,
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
			"index": "b1U",
			"roundness": null,
			"seed": 1455623970,
			"version": 1,
			"versionNonce": 1765249159,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "(1) (2) IShape.describe",
			"rawText": "(1) (2) IShape.describe",
			"originalText": "(1) (2) IShape.describe",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "ukWQltxf",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "emexaJzM",
			"type": "arrow",
			"x": 1560.0,
			"y": 690,
			"width": 1800.0,
			"height": 50.0,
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
			"roundness": null,
			"seed": 1259539171,
			"version": 1,
			"versionNonce": 1869305824,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661263,
			"created": 1796826661263,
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
					-50.0
				],
				[
					1800.0,
					-50.0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "ydUteBpl",
				"mode": "orbit",
				"fixedPoint": [
					0.5,
					0
				]
			},
			"endBinding": {
				"elementId": "6orMklHO",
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
			"id": "L3eFv43i",
			"type": "text",
			"x": 1600,
			"y": 600,
			"width": 439.92,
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
			"index": "b1W",
			"roundness": null,
			"seed": 1198697556,
			"version": 1,
			"versionNonce": 876915766,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "(4) final: JVM gọi thẳng code, không tra vtable",
			"rawText": "(4) final: JVM gọi thẳng code, không tra vtable",
			"originalText": "(4) final: JVM gọi thẳng code, không tra vtable",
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
			"id": "3Jp9ls5H",
			"type": "arrow",
			"x": 3240,
			"y": 783.5,
			"width": 120,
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
			"index": "b1X",
			"roundness": {
				"type": 2
			},
			"seed": 1071464353,
			"version": 1,
			"versionNonce": 1551895715,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661263,
			"created": 1796826661263,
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
					0.0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "8el5JECx",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "vVLiksrs",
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
			"id": "09FHN6vy",
			"type": "arrow",
			"x": 3240,
			"y": 832.5,
			"width": 120,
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
			"index": "b1Y",
			"roundness": {
				"type": 2
			},
			"seed": 808550199,
			"version": 1,
			"versionNonce": 2058168198,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661263,
			"created": 1796826661263,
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
					0.0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "tuU7j4Ca",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "T1ehNVdw",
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
			"id": "brpPQA8j",
			"type": "arrow",
			"x": 3240,
			"y": 930.5,
			"width": 120,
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
			"index": "b1Z",
			"roundness": {
				"type": 2
			},
			"seed": 404779141,
			"version": 1,
			"versionNonce": 576018631,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661263,
			"created": 1796826661263,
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
					0.0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "NSqG6jeI",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "ukWQltxf",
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
			"id": "UDuguIiI",
			"type": "arrow",
			"x": 3240,
			"y": 881.5,
			"width": 120,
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
			"index": "b1a",
			"roundness": {
				"type": 2
			},
			"seed": 1629036152,
			"version": 1,
			"versionNonce": 39736987,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661263,
			"created": 1796826661263,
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
					0.0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "nqw5Th3Z",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "zxz2nIrH",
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
			"id": "reGMk4X3",
			"type": "arrow",
			"x": 3240,
			"y": 1304.5,
			"width": 120,
			"height": 360.0,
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
			"seed": 3119699,
			"version": 1,
			"versionNonce": 1634013548,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661263,
			"created": 1796826661263,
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
					-360.0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "ub2KwE9N",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "ukWQltxf",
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
			"id": "BGTUM2vE",
			"type": "text",
			"x": 1000,
			"y": 1389,
			"width": 1164.8,
			"height": 75.0,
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
			"index": "b1c",
			"roundness": null,
			"seed": 1834322003,
			"version": 1,
			"versionNonce": 892222359,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661263,
			"created": 1796826661263,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Nền xanh: object / Klass · trắng: một ô trong đó · xám: code · đỏ: lỗi\n◄ (n): ô nằm trên luồng của lời gọi (n) trong code · nét đứt: có code nhưng không chạy · số ô vtable để minh hoạ\nClass viết trùng tên method default (c()): sơ đồ D.1.1_Default_trung_ten_mindmap",
			"rawText": "Nền xanh: object / Klass · trắng: một ô trong đó · xám: code · đỏ: lỗi\n◄ (n): ô nằm trên luồng của lời gọi (n) trong code · nét đứt: có code nhưng không chạy · số ô vtable để minh hoạ\nClass viết trùng tên method default (c()): sơ đồ D.1.1_Default_trung_ten_mindmap",
			"originalText": "Nền xanh: object / Klass · trắng: một ô trong đó · xám: code · đỏ: lỗi\n◄ (n): ô nằm trên luồng của lời gọi (n) trong code · nét đứt: có code nhưng không chạy · số ô vtable để minh hoạ\nClass viết trùng tên method default (c()): sơ đồ D.1.1_Default_trung_ten_mindmap",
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
		"scrollX": 100,
		"scrollY": 450,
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