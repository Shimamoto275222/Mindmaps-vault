---

excalidraw-plugin: parsed
tags: [excalidraw]

---
==⚠  Switch to EXCALIDRAW VIEW in the MORE OPTIONS menu of this document. ⚠== You can decompress Drawing data with the command palette: 'Decompress current Excalidraw file'. For more info check in plugin settings under 'Saving'


# Excalidraw Data

## Text Elements
JAVAC · chỉ thấy KIỂU KHAI BÁO của biến ^vwT9OQsO

JVM (HotSpot) · đi từ OBJECT thật ^kQJ67BRG

Gọi một method trong Java: javac chọn gì, JVM đi đường nào · ví dụ IShape / Circle ^QS9O2tvS

class Lab {
    void main() {
        IShape s = new Circle(2);
        System.out.println(s.describe());   // (1) Area = 12.56
        s.c();           // (2) chạy Circle.c
        Circle c = new Circle(2);
        c.describe();    // (3) chạy được: default kế thừa
        c.toString();    // (4) virtual (của Object)
        c.getClass();    // (5) final → JVM gọi thẳng
        c.c();           // (6) chạy Circle.c
        // s.radius();   // (7) ❌ cannot find symbol
    }
}

interface IShape {
    double area();
    default String describe() { return "Area = " + area(); }
    default String c() { return "IShape.c"; }
}

class Circle implements IShape {
    double r;
    Circle(double r) { this.r = r; }
    public double area() { return 3.14 * r * r; }
    public String c() { return "Circle.c"; }   // trùng c
    public double radius() { return r; }
} ^BAXi0jDn

Luồng (1) s.describe()
1. javac: s khai báo IShape → chốt gọi interface IShape.describe
2. s không null → object → klass pointer → Klass Circle → itable
3. itable: describe → IShape.describe (Circle không tự viết)
4. chạy describe: this = object Circle, khai báo IShape
5. area() = this.area(): gọi interface → itable → Circle.area → 12.56 ^JcvvIkMn

Luồng (3) c.describe() — khác C#
1. javac: c khai báo Circle → thấy describe (default kế thừa)
2. chốt gọi virtual Circle.describe → JVM resolve ra ô 7
3. ô 7 của Klass Circle trỏ code default IShape.describe
(C#: lỗi CS1061 — method có thân không chép xuống class)
Luồng (2) s.c() / (6) c.c(): itable / ô 6 → cùng code Circle.c ^Kmg8YB1s

Lời gọi x.m(…) ^gBFyMCHV

Tìm m trong kiểu khai báo của x
+ lớp cha + interface của nó
(default method của interface cũng tính) ^97avRJJt

Thấy m? ^NdD0ECGP

❌ error: cannot find symbol
(7) s.radius():
IShape không có radius ^OxuFS4Wy

m là loại nào? ^p2O3jmIY

biến kiểu interface — (1) s.describe(), (2) s.c()
→ chốt: gọi interface IShape.describe / IShape.c
(method nào: JVM tra itable của object) ^0YO3Vpwe

biến kiểu class, method virtual — (3) c.describe(),
(4) c.toString(), (6) c.c()
→ chốt tên method, JVM resolve ra ô vtable ^IqFvTRgO

method final / private / static — (5) c.getClass()
→ JVM gọi thẳng, không tra vtable ^JTPPcMEc

không ^rmfPJm2q

có ^TrYpDaDw

biến x
chỉ chứa reference ^uEa22NL7

x null? ^lYYk1Naf

❌ NullPointerException ^vmSyM2Xs

null ^LSlLn90S

object Circle ^JDmQA7px

mark word ^HPq0SFK3

klass pointer ^eHzRFrz7

field r = 2 ^oWxVNDQy

(1)(2)(3)(4)(6)
virtual / interface ^oAWUi4cs

Klass Circle (Metaspace) ^OVf8o7vc

ô 0–4: equals, hashCode, toString… (của Object)   ◄ (4) toString ^B9EAGvgL

ô 5: area → Circle.area ^JnSKBu09

ô 6: c → Circle.c   ◄ (6) ^ZxCAoIx7

ô 7: describe → IShape.describe (default chép vào)   ◄ (3) ^X2yDwbB6

interface: ──► Klass IShape ^3Kge6zpL

itable IShape: area → Circle.area · c → Circle.c   ◄ (1) area() (2) ^18uLWiSW

itable IShape: describe → IShape.describe (default)   ◄ (1) ^ihiEztn5

Klass IShape (dùng chung) ^iav182kA

area: không có code ^dU0VS8NH

describe → code default   ◄ (1) (3) ^mRIerUQm

c → code default   ◄ không dùng (Circle có c) ^AuARXimF

(5) Object.getClass ^tt0awIjL

(4) Object.toString ^3AIyOFc0

(1) Circle.area ^qBWo5nwy

(2) (6) Circle.c ^3wq12Q14

(1) (3) IShape.describe ^kcHZGr3D

IShape.c (không chạy) ^urNRUqD1

(5) final: JVM gọi thẳng, không qua object / vtable ^HnzMYUGm

Nền xanh: object / Klass · trắng: một ô trong đó · xám: code · đỏ: lỗi
◄ (n): ô nằm trên luồng của lời gọi (n) trong code · nét đứt: có code nhưng không chạy · số ô vtable để minh hoạ ^RbKwbFz4

%%
## Drawing
```json
{
	"type": "excalidraw",
	"version": 2,
	"source": "https://github.com/zsviczian/obsidian-excalidraw-plugin/releases/tag/2.28.1",
	"elements": [
		{
			"id": "iD6W67DD",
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
			"seed": 1483032122,
			"version": 1,
			"versionNonce": 475006174,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443414,
			"created": 1796808443414,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "vwT9OQsO",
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
			"seed": 266957626,
			"version": 1,
			"versionNonce": 453706717,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443414,
			"created": 1796808443414,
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
			"id": "funthxsU",
			"type": "rectangle",
			"x": 1000,
			"y": 540,
			"width": 2820,
			"height": 878,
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
			"seed": 1255676494,
			"version": 1,
			"versionNonce": 594342636,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443414,
			"created": 1796808443414,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "kQJ67BRG",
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
			"seed": 1461496912,
			"version": 1,
			"versionNonce": 1960296366,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443414,
			"created": 1796808443414,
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
			"id": "jatF8Uyq",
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
			"seed": 844562140,
			"version": 1,
			"versionNonce": 745784700,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "QS9O2tvS"
				}
			],
			"updated": 1796808443414,
			"created": 1796808443414,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "QS9O2tvS",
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
			"seed": 370103989,
			"version": 1,
			"versionNonce": 624362701,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443414,
			"created": 1796808443414,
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
			"containerId": "jatF8Uyq",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "pra1Lxfx",
			"type": "rectangle",
			"x": 1000,
			"y": -170,
			"width": 740,
			"height": 699.0,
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
			"seed": 332560890,
			"version": 1,
			"versionNonce": 731437799,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "BAXi0jDn"
				}
			],
			"updated": 1796808443414,
			"created": 1796808443414,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "BAXi0jDn",
			"type": "text",
			"x": 1005,
			"y": -158.0,
			"width": 655.2,
			"height": 675.0,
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
			"seed": 948096216,
			"version": 1,
			"versionNonce": 3284488,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443414,
			"created": 1796808443414,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "class Lab {\n    void main() {\n        IShape s = new Circle(2);\n        System.out.println(s.describe());   // (1) Area = 12.56\n        s.c();           // (2) chạy Circle.c\n        Circle c = new Circle(2);\n        c.describe();    // (3) chạy được: default kế thừa\n        c.toString();    // (4) virtual (của Object)\n        c.getClass();    // (5) final → JVM gọi thẳng\n        c.c();           // (6) chạy Circle.c\n        // s.radius();   // (7) ❌ cannot find symbol\n    }\n}\n\ninterface IShape {\n    double area();\n    default String describe() { return \"Area = \" + area(); }\n    default String c() { return \"IShape.c\"; }\n}\n\nclass Circle implements IShape {\n    double r;\n    Circle(double r) { this.r = r; }\n    public double area() { return 3.14 * r * r; }\n    public String c() { return \"Circle.c\"; }   // trùng c\n    public double radius() { return r; }\n}",
			"rawText": "class Lab {\n    void main() {\n        IShape s = new Circle(2);\n        System.out.println(s.describe());   // (1) Area = 12.56\n        s.c();           // (2) chạy Circle.c\n        Circle c = new Circle(2);\n        c.describe();    // (3) chạy được: default kế thừa\n        c.toString();    // (4) virtual (của Object)\n        c.getClass();    // (5) final → JVM gọi thẳng\n        c.c();           // (6) chạy Circle.c\n        // s.radius();   // (7) ❌ cannot find symbol\n    }\n}\n\ninterface IShape {\n    double area();\n    default String describe() { return \"Area = \" + area(); }\n    default String c() { return \"IShape.c\"; }\n}\n\nclass Circle implements IShape {\n    double r;\n    Circle(double r) { this.r = r; }\n    public double area() { return 3.14 * r * r; }\n    public String c() { return \"Circle.c\"; }   // trùng c\n    public double radius() { return r; }\n}",
			"originalText": "class Lab {\n    void main() {\n        IShape s = new Circle(2);\n        System.out.println(s.describe());   // (1) Area = 12.56\n        s.c();           // (2) chạy Circle.c\n        Circle c = new Circle(2);\n        c.describe();    // (3) chạy được: default kế thừa\n        c.toString();    // (4) virtual (của Object)\n        c.getClass();    // (5) final → JVM gọi thẳng\n        c.c();           // (6) chạy Circle.c\n        // s.radius();   // (7) ❌ cannot find symbol\n    }\n}\n\ninterface IShape {\n    double area();\n    default String describe() { return \"Area = \" + area(); }\n    default String c() { return \"IShape.c\"; }\n}\n\nclass Circle implements IShape {\n    double r;\n    Circle(double r) { this.r = r; }\n    public double area() { return 3.14 * r * r; }\n    public String c() { return \"Circle.c\"; }   // trùng c\n    public double radius() { return r; }\n}",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "pra1Lxfx",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "GlFd0cCK",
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
			"seed": 766792343,
			"version": 1,
			"versionNonce": 1655172209,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "JcvvIkMn"
				}
			],
			"updated": 1796808443414,
			"created": 1796808443414,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "JcvvIkMn",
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
			"seed": 1166130549,
			"version": 1,
			"versionNonce": 1283060986,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443414,
			"created": 1796808443414,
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
			"containerId": "GlFd0cCK",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "dgk8PR4q",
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
			"seed": 7300661,
			"version": 1,
			"versionNonce": 909335774,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "Kmg8YB1s"
				}
			],
			"updated": 1796808443414,
			"created": 1796808443414,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "Kmg8YB1s",
			"type": "text",
			"x": 2845,
			"y": -84.0,
			"width": 644.8000000000001,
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
			"seed": 1111286882,
			"version": 1,
			"versionNonce": 9612237,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443414,
			"created": 1796808443414,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Luồng (3) c.describe() — khác C#\n1. javac: c khai báo Circle → thấy describe (default kế thừa)\n2. chốt gọi virtual Circle.describe → JVM resolve ra ô 7\n3. ô 7 của Klass Circle trỏ code default IShape.describe\n(C#: lỗi CS1061 — method có thân không chép xuống class)\nLuồng (2) s.c() / (6) c.c(): itable / ô 6 → cùng code Circle.c",
			"rawText": "Luồng (3) c.describe() — khác C#\n1. javac: c khai báo Circle → thấy describe (default kế thừa)\n2. chốt gọi virtual Circle.describe → JVM resolve ra ô 7\n3. ô 7 của Klass Circle trỏ code default IShape.describe\n(C#: lỗi CS1061 — method có thân không chép xuống class)\nLuồng (2) s.c() / (6) c.c(): itable / ô 6 → cùng code Circle.c",
			"originalText": "Luồng (3) c.describe() — khác C#\n1. javac: c khai báo Circle → thấy describe (default kế thừa)\n2. chốt gọi virtual Circle.describe → JVM resolve ra ô 7\n3. ô 7 của Klass Circle trỏ code default IShape.describe\n(C#: lỗi CS1061 — method có thân không chép xuống class)\nLuồng (2) s.c() / (6) c.c(): itable / ô 6 → cùng code Circle.c",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "dgk8PR4q",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "XpU5wPEp",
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
			"seed": 1160964891,
			"version": 1,
			"versionNonce": 1025984302,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "gBFyMCHV"
				},
				{
					"id": "negFptZ1",
					"type": "arrow"
				}
			],
			"updated": 1796808443414,
			"created": 1796808443414,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "gBFyMCHV",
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
			"seed": 48652853,
			"version": 1,
			"versionNonce": 1395050154,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443414,
			"created": 1796808443414,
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
			"containerId": "XpU5wPEp",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "EITgtHG5",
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
			"seed": 821252811,
			"version": 1,
			"versionNonce": 263608132,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "97avRJJt"
				},
				{
					"id": "negFptZ1",
					"type": "arrow"
				},
				{
					"id": "bopRZkag",
					"type": "arrow"
				}
			],
			"updated": 1796808443414,
			"created": 1796808443414,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "97avRJJt",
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
			"seed": 1724072355,
			"version": 1,
			"versionNonce": 1323697983,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443414,
			"created": 1796808443414,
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
			"containerId": "EITgtHG5",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "ohvVyRWa",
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
			"seed": 822190945,
			"version": 1,
			"versionNonce": 1027666348,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "NdD0ECGP"
				},
				{
					"id": "bopRZkag",
					"type": "arrow"
				},
				{
					"id": "LKAwdSa5",
					"type": "arrow"
				},
				{
					"id": "l3vorUd9",
					"type": "arrow"
				}
			],
			"updated": 1796808443414,
			"created": 1796808443414,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "NdD0ECGP",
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
			"seed": 1671685719,
			"version": 1,
			"versionNonce": 1177864725,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443414,
			"created": 1796808443414,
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
			"containerId": "ohvVyRWa",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "mGPRTyZ4",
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
			"seed": 1354201467,
			"version": 1,
			"versionNonce": 1434030469,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "OxuFS4Wy"
				},
				{
					"id": "LKAwdSa5",
					"type": "arrow"
				}
			],
			"updated": 1796808443414,
			"created": 1796808443414,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "OxuFS4Wy",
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
			"seed": 900143889,
			"version": 1,
			"versionNonce": 1893944080,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443414,
			"created": 1796808443414,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "❌ error: cannot find symbol\n(7) s.radius():\nIShape không có radius",
			"rawText": "❌ error: cannot find symbol\n(7) s.radius():\nIShape không có radius",
			"originalText": "❌ error: cannot find symbol\n(7) s.radius():\nIShape không có radius",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "mGPRTyZ4",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "3lAmfVCr",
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
			"seed": 1048174121,
			"version": 1,
			"versionNonce": 46633755,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "p2O3jmIY"
				},
				{
					"id": "l3vorUd9",
					"type": "arrow"
				},
				{
					"id": "nJ5ODZ1U",
					"type": "arrow"
				},
				{
					"id": "lRbGPu1r",
					"type": "arrow"
				},
				{
					"id": "gzd4Xect",
					"type": "arrow"
				}
			],
			"updated": 1796808443414,
			"created": 1796808443414,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "p2O3jmIY",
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
			"seed": 844735706,
			"version": 1,
			"versionNonce": 943859126,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443414,
			"created": 1796808443414,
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
			"containerId": "3lAmfVCr",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "vatmc2UL",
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
			"seed": 1115281501,
			"version": 1,
			"versionNonce": 259934126,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "0YO3Vpwe"
				},
				{
					"id": "nJ5ODZ1U",
					"type": "arrow"
				},
				{
					"id": "K5DslZxS",
					"type": "arrow"
				}
			],
			"updated": 1796808443414,
			"created": 1796808443414,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "0YO3Vpwe",
			"type": "text",
			"x": 45,
			"y": 656.0,
			"width": 560.5600000000001,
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
			"seed": 1947416052,
			"version": 1,
			"versionNonce": 982001989,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443414,
			"created": 1796808443414,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "biến kiểu interface — (1) s.describe(), (2) s.c()\n→ chốt: gọi interface IShape.describe / IShape.c\n(method nào: JVM tra itable của object)",
			"rawText": "biến kiểu interface — (1) s.describe(), (2) s.c()\n→ chốt: gọi interface IShape.describe / IShape.c\n(method nào: JVM tra itable của object)",
			"originalText": "biến kiểu interface — (1) s.describe(), (2) s.c()\n→ chốt: gọi interface IShape.describe / IShape.c\n(method nào: JVM tra itable của object)",
			"fontSize": 22,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "vatmc2UL",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "7zFFwGJt",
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
			"seed": 1019837919,
			"version": 1,
			"versionNonce": 1034598939,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "IqFvTRgO"
				},
				{
					"id": "lRbGPu1r",
					"type": "arrow"
				},
				{
					"id": "BcvyOlwQ",
					"type": "arrow"
				}
			],
			"updated": 1796808443414,
			"created": 1796808443414,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "IqFvTRgO",
			"type": "text",
			"x": 45,
			"y": 806.0,
			"width": 583.44,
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
			"seed": 737737186,
			"version": 1,
			"versionNonce": 1498869647,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443414,
			"created": 1796808443414,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "biến kiểu class, method virtual — (3) c.describe(),\n(4) c.toString(), (6) c.c()\n→ chốt tên method, JVM resolve ra ô vtable",
			"rawText": "biến kiểu class, method virtual — (3) c.describe(),\n(4) c.toString(), (6) c.c()\n→ chốt tên method, JVM resolve ra ô vtable",
			"originalText": "biến kiểu class, method virtual — (3) c.describe(),\n(4) c.toString(), (6) c.c()\n→ chốt tên method, JVM resolve ra ô vtable",
			"fontSize": 22,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "7zFFwGJt",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "2dZaeCf5",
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
			"seed": 105896575,
			"version": 1,
			"versionNonce": 203276087,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "JTPPcMEc"
				},
				{
					"id": "gzd4Xect",
					"type": "arrow"
				},
				{
					"id": "WsYob5T3",
					"type": "arrow"
				}
			],
			"updated": 1796808443414,
			"created": 1796808443414,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "JTPPcMEc",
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
			"seed": 55345936,
			"version": 1,
			"versionNonce": 1831681384,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443414,
			"created": 1796808443414,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "method final / private / static — (5) c.getClass()\n→ JVM gọi thẳng, không tra vtable",
			"rawText": "method final / private / static — (5) c.getClass()\n→ JVM gọi thẳng, không tra vtable",
			"originalText": "method final / private / static — (5) c.getClass()\n→ JVM gọi thẳng, không tra vtable",
			"fontSize": 22,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "2dZaeCf5",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "negFptZ1",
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
			"seed": 452160679,
			"version": 1,
			"versionNonce": 1641505190,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443414,
			"created": 1796808443414,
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
				"elementId": "XpU5wPEp",
				"mode": "orbit",
				"fixedPoint": [
					0.5,
					1
				]
			},
			"endBinding": {
				"elementId": "EITgtHG5",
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
			"id": "bopRZkag",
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
			"seed": 1013150535,
			"version": 1,
			"versionNonce": 513844667,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443414,
			"created": 1796808443414,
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
				"elementId": "EITgtHG5",
				"mode": "orbit",
				"fixedPoint": [
					0.5,
					1
				]
			},
			"endBinding": {
				"elementId": "ohvVyRWa",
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
			"id": "LKAwdSa5",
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
			"seed": 2047413938,
			"version": 1,
			"versionNonce": 1393436477,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443414,
			"created": 1796808443414,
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
				"elementId": "ohvVyRWa",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "mGPRTyZ4",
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
			"id": "rmfPJm2q",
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
			"seed": 1913381384,
			"version": 1,
			"versionNonce": 135818379,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443414,
			"created": 1796808443414,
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
			"id": "l3vorUd9",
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
			"seed": 1011071081,
			"version": 1,
			"versionNonce": 1330543154,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443414,
			"created": 1796808443414,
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
				"elementId": "ohvVyRWa",
				"mode": "orbit",
				"fixedPoint": [
					0.5,
					1
				]
			},
			"endBinding": {
				"elementId": "3lAmfVCr",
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
			"id": "TrYpDaDw",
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
			"seed": 428571725,
			"version": 1,
			"versionNonce": 268985905,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443414,
			"created": 1796808443414,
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
			"id": "nJ5ODZ1U",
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
			"seed": 979913554,
			"version": 1,
			"versionNonce": 564081446,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443414,
			"created": 1796808443414,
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
				"elementId": "3lAmfVCr",
				"mode": "orbit",
				"fixedPoint": [
					0.5,
					1
				]
			},
			"endBinding": {
				"elementId": "vatmc2UL",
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
			"id": "lRbGPu1r",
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
			"seed": 1698584516,
			"version": 1,
			"versionNonce": 137792525,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443414,
			"created": 1796808443414,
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
				"elementId": "3lAmfVCr",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5
				]
			},
			"endBinding": {
				"elementId": "7zFFwGJt",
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
			"id": "gzd4Xect",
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
			"seed": 755769301,
			"version": 1,
			"versionNonce": 7983660,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443414,
			"created": 1796808443414,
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
				"elementId": "3lAmfVCr",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5
				]
			},
			"endBinding": {
				"elementId": "2dZaeCf5",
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
			"id": "P0o5tgfy",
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
			"seed": 2130847857,
			"version": 1,
			"versionNonce": 1971175107,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "uEa22NL7"
				},
				{
					"id": "K5DslZxS",
					"type": "arrow"
				},
				{
					"id": "BcvyOlwQ",
					"type": "arrow"
				},
				{
					"id": "WsYob5T3",
					"type": "arrow"
				},
				{
					"id": "Zv3OEnt4",
					"type": "arrow"
				}
			],
			"updated": 1796808443414,
			"created": 1796808443414,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "uEa22NL7",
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
			"seed": 227630637,
			"version": 1,
			"versionNonce": 1327200961,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443414,
			"created": 1796808443414,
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
			"containerId": "P0o5tgfy",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "K5DslZxS",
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
			"seed": 1616859723,
			"version": 1,
			"versionNonce": 826553166,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443414,
			"created": 1796808443414,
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
				"elementId": "vatmc2UL",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "P0o5tgfy",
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
			"id": "BcvyOlwQ",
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
			"seed": 1182646006,
			"version": 1,
			"versionNonce": 806582106,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443414,
			"created": 1796808443414,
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
				"elementId": "7zFFwGJt",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "P0o5tgfy",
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
			"id": "WsYob5T3",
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
			"seed": 353182781,
			"version": 1,
			"versionNonce": 1191813279,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443414,
			"created": 1796808443414,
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
				"elementId": "2dZaeCf5",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "P0o5tgfy",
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
			"id": "a9dWLigv",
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
			"seed": 1476533610,
			"version": 1,
			"versionNonce": 1341036801,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "lYYk1Naf"
				},
				{
					"id": "Zv3OEnt4",
					"type": "arrow"
				},
				{
					"id": "MFBwZBKV",
					"type": "arrow"
				},
				{
					"id": "C9rrAAxz",
					"type": "arrow"
				},
				{
					"id": "yTlljDek",
					"type": "arrow"
				}
			],
			"updated": 1796808443414,
			"created": 1796808443414,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "lYYk1Naf",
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
			"seed": 619355248,
			"version": 1,
			"versionNonce": 26697932,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443414,
			"created": 1796808443414,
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
			"containerId": "a9dWLigv",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "GOTOLogt",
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
			"seed": 265112961,
			"version": 1,
			"versionNonce": 871906595,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "vmSyM2Xs"
				},
				{
					"id": "MFBwZBKV",
					"type": "arrow"
				}
			],
			"updated": 1796808443414,
			"created": 1796808443414,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "vmSyM2Xs",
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
			"seed": 863834725,
			"version": 1,
			"versionNonce": 144529418,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443414,
			"created": 1796808443414,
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
			"containerId": "GOTOLogt",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "Zv3OEnt4",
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
			"seed": 1855518926,
			"version": 1,
			"versionNonce": 1637064344,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443414,
			"created": 1796808443414,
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
				"elementId": "P0o5tgfy",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "a9dWLigv",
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
			"id": "MFBwZBKV",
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
			"seed": 103948283,
			"version": 1,
			"versionNonce": 131908871,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443414,
			"created": 1796808443414,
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
				"elementId": "a9dWLigv",
				"mode": "orbit",
				"fixedPoint": [
					0.5,
					1
				]
			},
			"endBinding": {
				"elementId": "GOTOLogt",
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
			"id": "LSlLn90S",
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
			"seed": 1226417838,
			"version": 1,
			"versionNonce": 841882476,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443414,
			"created": 1796808443414,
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
			"id": "9f5divgH",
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
			"seed": 850257843,
			"version": 1,
			"versionNonce": 712881610,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "JDmQA7px"
				},
				{
					"id": "C9rrAAxz",
					"type": "arrow"
				}
			],
			"updated": 1796808443414,
			"created": 1796808443414,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "JDmQA7px",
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
			"seed": 1106569648,
			"version": 1,
			"versionNonce": 494972354,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443414,
			"created": 1796808443414,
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
			"containerId": "9f5divgH",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "VKd8lVfi",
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
			"seed": 968590773,
			"version": 1,
			"versionNonce": 1228156069,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "HPq0SFK3"
				}
			],
			"updated": 1796808443414,
			"created": 1796808443414,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "HPq0SFK3",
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
			"seed": 2046131749,
			"version": 1,
			"versionNonce": 210044476,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443414,
			"created": 1796808443414,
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
			"containerId": "VKd8lVfi",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "uKqJSoJJ",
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
			"seed": 2127853233,
			"version": 1,
			"versionNonce": 1275090482,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "eHzRFrz7"
				},
				{
					"id": "hVmbnocP",
					"type": "arrow"
				}
			],
			"updated": 1796808443414,
			"created": 1796808443414,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "eHzRFrz7",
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
			"seed": 203024308,
			"version": 1,
			"versionNonce": 1451548454,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443414,
			"created": 1796808443414,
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
			"containerId": "uKqJSoJJ",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "2hUCplfe",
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
			"seed": 868925810,
			"version": 1,
			"versionNonce": 1560467729,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "oWxVNDQy"
				}
			],
			"updated": 1796808443414,
			"created": 1796808443414,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "oWxVNDQy",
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
			"seed": 872949165,
			"version": 1,
			"versionNonce": 1328896430,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443414,
			"created": 1796808443414,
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
			"containerId": "2hUCplfe",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "C9rrAAxz",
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
			"seed": 1437997518,
			"version": 1,
			"versionNonce": 1096990109,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443414,
			"created": 1796808443414,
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
				"elementId": "a9dWLigv",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "9f5divgH",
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
			"id": "oAWUi4cs",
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
			"seed": 1675337718,
			"version": 1,
			"versionNonce": 419007722,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443414,
			"created": 1796808443414,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "(1)(2)(3)(4)(6)\nvirtual / interface",
			"rawText": "(1)(2)(3)(4)(6)\nvirtual / interface",
			"originalText": "(1)(2)(3)(4)(6)\nvirtual / interface",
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
			"id": "qsOjqyI9",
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
			"seed": 1210919780,
			"version": 1,
			"versionNonce": 1729986602,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "OVf8o7vc"
				},
				{
					"id": "hVmbnocP",
					"type": "arrow"
				}
			],
			"updated": 1796808443414,
			"created": 1796808443414,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "OVf8o7vc",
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
			"seed": 1621908275,
			"version": 1,
			"versionNonce": 1961517246,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443414,
			"created": 1796808443414,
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
			"containerId": "qsOjqyI9",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "hgZWEHHI",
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
			"seed": 232156136,
			"version": 1,
			"versionNonce": 453246921,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "B9EAGvgL"
				},
				{
					"id": "XX2D4Fk2",
					"type": "arrow"
				}
			],
			"updated": 1796808443414,
			"created": 1796808443414,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "B9EAGvgL",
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
			"seed": 943214120,
			"version": 1,
			"versionNonce": 1889640406,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443414,
			"created": 1796808443414,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "ô 0–4: equals, hashCode, toString… (của Object)   ◄ (4) toString",
			"rawText": "ô 0–4: equals, hashCode, toString… (của Object)   ◄ (4) toString",
			"originalText": "ô 0–4: equals, hashCode, toString… (của Object)   ◄ (4) toString",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "hgZWEHHI",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "g9SDipsu",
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
			"seed": 1515247817,
			"version": 1,
			"versionNonce": 472592597,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "JnSKBu09"
				},
				{
					"id": "d4sIz7Ek",
					"type": "arrow"
				}
			],
			"updated": 1796808443414,
			"created": 1796808443414,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "JnSKBu09",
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
			"seed": 985376836,
			"version": 1,
			"versionNonce": 1751537644,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443414,
			"created": 1796808443414,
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
			"containerId": "g9SDipsu",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "Sez6YgXg",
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
			"seed": 1268602017,
			"version": 1,
			"versionNonce": 648321700,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "ZxCAoIx7"
				},
				{
					"id": "blbEMnfm",
					"type": "arrow"
				}
			],
			"updated": 1796808443414,
			"created": 1796808443414,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "ZxCAoIx7",
			"type": "text",
			"x": 2385,
			"y": 869.0,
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
			"index": "b14",
			"roundness": null,
			"seed": 1643537837,
			"version": 1,
			"versionNonce": 1499360827,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443414,
			"created": 1796808443414,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "ô 6: c → Circle.c   ◄ (6)",
			"rawText": "ô 6: c → Circle.c   ◄ (6)",
			"originalText": "ô 6: c → Circle.c   ◄ (6)",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "Sez6YgXg",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "WGdDeXad",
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
			"seed": 1163069243,
			"version": 1,
			"versionNonce": 1443005111,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "X2yDwbB6"
				},
				{
					"id": "yq8HQkLd",
					"type": "arrow"
				}
			],
			"updated": 1796808443414,
			"created": 1796808443414,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "X2yDwbB6",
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
			"seed": 495589378,
			"version": 1,
			"versionNonce": 2122142895,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443414,
			"created": 1796808443414,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "ô 7: describe → IShape.describe (default chép vào)   ◄ (3)",
			"rawText": "ô 7: describe → IShape.describe (default chép vào)   ◄ (3)",
			"originalText": "ô 7: describe → IShape.describe (default chép vào)   ◄ (3)",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "WGdDeXad",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "hPbnQvCx",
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
			"seed": 463511110,
			"version": 1,
			"versionNonce": 1330787620,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "3Kge6zpL"
				},
				{
					"id": "83tOIla4",
					"type": "arrow"
				}
			],
			"updated": 1796808443414,
			"created": 1796808443414,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "3Kge6zpL",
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
			"seed": 933821357,
			"version": 1,
			"versionNonce": 1473751763,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443414,
			"created": 1796808443414,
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
			"containerId": "hPbnQvCx",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "GOxVKNOQ",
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
			"seed": 853347917,
			"version": 1,
			"versionNonce": 1378011108,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "18uLWiSW"
				}
			],
			"updated": 1796808443414,
			"created": 1796808443414,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "18uLWiSW",
			"type": "text",
			"x": 2385,
			"y": 1016.0,
			"width": 696.8000000000001,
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
			"seed": 1585464994,
			"version": 1,
			"versionNonce": 656685340,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443414,
			"created": 1796808443414,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "itable IShape: area → Circle.area · c → Circle.c   ◄ (1) area() (2)",
			"rawText": "itable IShape: area → Circle.area · c → Circle.c   ◄ (1) area() (2)",
			"originalText": "itable IShape: area → Circle.area · c → Circle.c   ◄ (1) area() (2)",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "GOxVKNOQ",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "dgu8y5FB",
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
			"seed": 1917501518,
			"version": 1,
			"versionNonce": 1769327924,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "ihiEztn5"
				}
			],
			"updated": 1796808443414,
			"created": 1796808443414,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "ihiEztn5",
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
			"seed": 479377800,
			"version": 1,
			"versionNonce": 2112893452,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443414,
			"created": 1796808443414,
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
			"containerId": "dgu8y5FB",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "hVmbnocP",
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
			"seed": 182347085,
			"version": 1,
			"versionNonce": 2065795487,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443414,
			"created": 1796808443414,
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
				"elementId": "uKqJSoJJ",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "qsOjqyI9",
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
			"id": "VuVSu1ZC",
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
			"seed": 553335604,
			"version": 1,
			"versionNonce": 1325090881,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "iav182kA"
				},
				{
					"id": "83tOIla4",
					"type": "arrow"
				}
			],
			"updated": 1796808443414,
			"created": 1796808443414,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "iav182kA",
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
			"seed": 1126975381,
			"version": 1,
			"versionNonce": 1711542250,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443414,
			"created": 1796808443414,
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
			"containerId": "VuVSu1ZC",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "Ek66o5NL",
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
			"seed": 1816314446,
			"version": 1,
			"versionNonce": 1692903567,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "dU0VS8NH"
				}
			],
			"updated": 1796808443414,
			"created": 1796808443414,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "dU0VS8NH",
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
			"seed": 1067765089,
			"version": 1,
			"versionNonce": 142256573,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443414,
			"created": 1796808443414,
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
			"containerId": "Ek66o5NL",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "dyIC2Nnm",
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
			"seed": 384759397,
			"version": 1,
			"versionNonce": 1723859138,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "mRIerUQm"
				},
				{
					"id": "fT7oBwOm",
					"type": "arrow"
				}
			],
			"updated": 1796808443414,
			"created": 1796808443414,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "mRIerUQm",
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
			"seed": 1710039629,
			"version": 1,
			"versionNonce": 342189044,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443414,
			"created": 1796808443414,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "describe → code default   ◄ (1) (3)",
			"rawText": "describe → code default   ◄ (1) (3)",
			"originalText": "describe → code default   ◄ (1) (3)",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "dyIC2Nnm",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "Mvj2migV",
			"type": "rectangle",
			"x": 2380,
			"y": 1329,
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
			"index": "b1K",
			"roundness": {
				"type": 3
			},
			"seed": 598290375,
			"version": 1,
			"versionNonce": 1340328763,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "AuARXimF"
				},
				{
					"id": "E00ydbYh",
					"type": "arrow"
				}
			],
			"updated": 1796808443414,
			"created": 1796808443414,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "AuARXimF",
			"type": "text",
			"x": 2385,
			"y": 1341.0,
			"width": 468.0,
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
			"index": "b1L",
			"roundness": null,
			"seed": 415738963,
			"version": 1,
			"versionNonce": 1262673575,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443414,
			"created": 1796808443414,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "c → code default   ◄ không dùng (Circle có c)",
			"rawText": "c → code default   ◄ không dùng (Circle có c)",
			"originalText": "c → code default   ◄ không dùng (Circle có c)",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "Mvj2migV",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "83tOIla4",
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
			"index": "b1M",
			"roundness": null,
			"seed": 1202634259,
			"version": 1,
			"versionNonce": 205354820,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443414,
			"created": 1796808443414,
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
				"elementId": "hPbnQvCx",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5
				]
			},
			"endBinding": {
				"elementId": "VuVSu1ZC",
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
			"id": "ZfWclZxs",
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
			"index": "b1N",
			"roundness": {
				"type": 3
			},
			"seed": 575334066,
			"version": 1,
			"versionNonce": 1353029342,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "tt0awIjL"
				},
				{
					"id": "yTlljDek",
					"type": "arrow"
				}
			],
			"updated": 1796808443414,
			"created": 1796808443414,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "tt0awIjL",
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
			"index": "b1O",
			"roundness": null,
			"seed": 1799401491,
			"version": 1,
			"versionNonce": 1055307386,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443414,
			"created": 1796808443414,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "(5) Object.getClass",
			"rawText": "(5) Object.getClass",
			"originalText": "(5) Object.getClass",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "ZfWclZxs",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "Ws14TDlP",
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
			"index": "b1P",
			"roundness": {
				"type": 3
			},
			"seed": 1734788415,
			"version": 1,
			"versionNonce": 1835277626,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "3AIyOFc0"
				},
				{
					"id": "XX2D4Fk2",
					"type": "arrow"
				}
			],
			"updated": 1796808443414,
			"created": 1796808443414,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "3AIyOFc0",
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
			"index": "b1Q",
			"roundness": null,
			"seed": 505971255,
			"version": 1,
			"versionNonce": 626755981,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443414,
			"created": 1796808443414,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "(4) Object.toString",
			"rawText": "(4) Object.toString",
			"originalText": "(4) Object.toString",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "Ws14TDlP",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "5L6Mw2mC",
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
			"index": "b1R",
			"roundness": {
				"type": 3
			},
			"seed": 1649356553,
			"version": 1,
			"versionNonce": 875801875,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "qBWo5nwy"
				},
				{
					"id": "d4sIz7Ek",
					"type": "arrow"
				}
			],
			"updated": 1796808443414,
			"created": 1796808443414,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "qBWo5nwy",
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
			"index": "b1S",
			"roundness": null,
			"seed": 1713435277,
			"version": 1,
			"versionNonce": 1036272267,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443414,
			"created": 1796808443414,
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
			"containerId": "5L6Mw2mC",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "Y7qicohk",
			"type": "rectangle",
			"x": 3360,
			"y": 861.5,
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
			"seed": 785601492,
			"version": 1,
			"versionNonce": 892969772,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "3wq12Q14"
				},
				{
					"id": "blbEMnfm",
					"type": "arrow"
				}
			],
			"updated": 1796808443414,
			"created": 1796808443414,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "3wq12Q14",
			"type": "text",
			"x": 3476.8,
			"y": 869.0,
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
			"index": "b1U",
			"roundness": null,
			"seed": 866718072,
			"version": 1,
			"versionNonce": 228519382,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443414,
			"created": 1796808443414,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "(2) (6) Circle.c",
			"rawText": "(2) (6) Circle.c",
			"originalText": "(2) (6) Circle.c",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "Y7qicohk",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "b6a2oPU4",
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
			"index": "b1V",
			"roundness": {
				"type": 3
			},
			"seed": 1661935532,
			"version": 1,
			"versionNonce": 1561730082,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "kcHZGr3D"
				},
				{
					"id": "yq8HQkLd",
					"type": "arrow"
				},
				{
					"id": "fT7oBwOm",
					"type": "arrow"
				}
			],
			"updated": 1796808443414,
			"created": 1796808443414,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "kcHZGr3D",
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
			"index": "b1W",
			"roundness": null,
			"seed": 914134162,
			"version": 1,
			"versionNonce": 2002105785,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443414,
			"created": 1796808443414,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "(1) (3) IShape.describe",
			"rawText": "(1) (3) IShape.describe",
			"originalText": "(1) (3) IShape.describe",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "b6a2oPU4",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "LOMZSqGZ",
			"type": "rectangle",
			"x": 3360,
			"y": 1333.5,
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
			"index": "b1X",
			"roundness": {
				"type": 3
			},
			"seed": 1647365253,
			"version": 1,
			"versionNonce": 295528419,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "urNRUqD1"
				},
				{
					"id": "E00ydbYh",
					"type": "arrow"
				}
			],
			"updated": 1796808443414,
			"created": 1796808443414,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "urNRUqD1",
			"type": "text",
			"x": 3450.8,
			"y": 1341.0,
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
			"index": "b1Y",
			"roundness": null,
			"seed": 273307694,
			"version": 1,
			"versionNonce": 1375097618,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443414,
			"created": 1796808443414,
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
			"containerId": "LOMZSqGZ",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "yTlljDek",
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
			"index": "b1Z",
			"roundness": null,
			"seed": 799303764,
			"version": 1,
			"versionNonce": 558941741,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443414,
			"created": 1796808443414,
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
				"elementId": "a9dWLigv",
				"mode": "orbit",
				"fixedPoint": [
					0.5,
					0
				]
			},
			"endBinding": {
				"elementId": "ZfWclZxs",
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
			"id": "HnzMYUGm",
			"type": "text",
			"x": 1600,
			"y": 600,
			"width": 477.36,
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
			"index": "b1a",
			"roundness": null,
			"seed": 972600094,
			"version": 1,
			"versionNonce": 343293224,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443414,
			"created": 1796808443414,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "(5) final: JVM gọi thẳng, không qua object / vtable",
			"rawText": "(5) final: JVM gọi thẳng, không qua object / vtable",
			"originalText": "(5) final: JVM gọi thẳng, không qua object / vtable",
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
			"id": "XX2D4Fk2",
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
			"index": "b1b",
			"roundness": {
				"type": 2
			},
			"seed": 1814275422,
			"version": 1,
			"versionNonce": 1528265549,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443414,
			"created": 1796808443414,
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
				"elementId": "hgZWEHHI",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "Ws14TDlP",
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
			"id": "d4sIz7Ek",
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
			"index": "b1c",
			"roundness": {
				"type": 2
			},
			"seed": 451997233,
			"version": 1,
			"versionNonce": 1602068031,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443414,
			"created": 1796808443414,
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
				"elementId": "g9SDipsu",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "5L6Mw2mC",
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
			"id": "blbEMnfm",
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
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b1d",
			"roundness": {
				"type": 2
			},
			"seed": 1911447745,
			"version": 1,
			"versionNonce": 1620973760,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443414,
			"created": 1796808443414,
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
				"elementId": "Sez6YgXg",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "Y7qicohk",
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
			"id": "yq8HQkLd",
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
			"index": "b1e",
			"roundness": {
				"type": 2
			},
			"seed": 1664598823,
			"version": 1,
			"versionNonce": 294764096,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443414,
			"created": 1796808443414,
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
				"elementId": "WGdDeXad",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "b6a2oPU4",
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
			"id": "fT7oBwOm",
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
			"index": "b1f",
			"roundness": {
				"type": 2
			},
			"seed": 1886438007,
			"version": 1,
			"versionNonce": 1183415840,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443414,
			"created": 1796808443414,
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
				"elementId": "dyIC2Nnm",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "b6a2oPU4",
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
			"id": "E00ydbYh",
			"type": "arrow",
			"x": 3240,
			"y": 1353.5,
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
			"index": "b1g",
			"roundness": {
				"type": 2
			},
			"seed": 1570703203,
			"version": 1,
			"versionNonce": 222620427,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443414,
			"created": 1796808443414,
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
				"elementId": "Mvj2migV",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "LOMZSqGZ",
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
			"id": "RbKwbFz4",
			"type": "text",
			"x": 1000,
			"y": 1438,
			"width": 1164.8,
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
			"index": "b1h",
			"roundness": null,
			"seed": 1342772544,
			"version": 1,
			"versionNonce": 191601769,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443414,
			"created": 1796808443414,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Nền xanh: object / Klass · trắng: một ô trong đó · xám: code · đỏ: lỗi\n◄ (n): ô nằm trên luồng của lời gọi (n) trong code · nét đứt: có code nhưng không chạy · số ô vtable để minh hoạ",
			"rawText": "Nền xanh: object / Klass · trắng: một ô trong đó · xám: code · đỏ: lỗi\n◄ (n): ô nằm trên luồng của lời gọi (n) trong code · nét đứt: có code nhưng không chạy · số ô vtable để minh hoạ",
			"originalText": "Nền xanh: object / Klass · trắng: một ô trong đó · xám: code · đỏ: lỗi\n◄ (n): ô nằm trên luồng của lời gọi (n) trong code · nét đứt: có code nhưng không chạy · số ô vtable để minh hoạ",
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