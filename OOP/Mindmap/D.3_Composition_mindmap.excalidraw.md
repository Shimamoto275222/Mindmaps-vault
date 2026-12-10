---

excalidraw-plugin: parsed
tags: [excalidraw]

---
==⚠  Switch to EXCALIDRAW VIEW in the MORE OPTIONS menu of this document. ⚠== You can decompress Drawing data with the command palette: 'Decompress current Excalidraw file'. For more info check in plugin settings under 'Saving'


# Excalidraw Data

## Text Elements
JAVAC · chỉ thấy KIỂU KHAI BÁO của biến ^aVkW2NMV

JVM (HotSpot) · lúc chạy, đi từ OBJECT thật ^WJK5wO4Q

Composition (D.3): CountingBag giữ một Bag bên trong — 2 object, code đếm chỉ chạy khi chính nó gọi ^LWhJ7UZS

import java.util.*;

class Lab {
    public static void main(String[] args) {
        CountingBag bag = new CountingBag();
        bag.addAll(List.of("a", "b", "c"));      // (1)
        System.out.println(bag.getAddCount());   // 3
    }
}

class CountingBag {                       // không kế thừa Bag
    private final Bag inner = new Bag();  // giữ một Bag bên trong
    private int addCount;
    public void addAll(Collection<String> xs) {
        addCount += xs.size(); inner.addAll(xs);   // (2)
    }
    public void add(String x) { addCount++; inner.add(x); }
    public int getAddCount() { return addCount; }
}

class Bag {                               // thư viện bag.jar
    private final List<String> items = new ArrayList<>();
    public void addAll(Collection<String> xs) {
        for (String x : xs) add(x);       // (3) this.add(x)
    }
    public void add(String x) { items.add(x); }
} ^weyQdot4

(1) bag.addAll(xs) trong main
bag: CountingBag → CountingBag.addAll
→ chốt gọi virtual ^hB9hEawP

(2) inner.addAll(xs) trong CountingBag.addAll
inner: field khai báo Bag
→ chốt gọi virtual Bag.addAll ^KUU8dlFG

(3) add(x) trong Bag.addAll = this.add(x)
this: Bag (compile 1 lần trong bag.jar)
→ chốt gọi virtual Bag.add ^AjvR3q5e

⛔ JAVAC DỪNG
ghi vào .class: tên method ^7tSM2X1r

(1) Lab.class: gọi virtual
CountingBag.addAll ^CCGF503t

(2) CountingBag.class:
gọi virtual Bag.addAll ^5RUTWuNs

(3) Bag.class (bag.jar):
gọi virtual Bag.add ^QxXzZJRN

bag (biến của main)
khai báo: CountingBag ^ugdK4LxT

this trong Bag.addAll
khai báo: Bag (= inner) ^MYCB1BtS

object CountingBag ^6NSLNnMQ

mark word ^NnyRyHEh

klass pointer ^yFsxNz1T

inner ● (field, khai báo Bag) ^MNGJYZ0t

addCount = 3 ^Ixjfrytd

object Bag (inner) ^zkizbBxD

mark word ^MK9dwdMm

klass pointer ^VnrzS8eh

items ● (ArrayList, không vẽ) ^WdImlJRZ

(2) đọc
field inner ^3HUnTCIB

Klass CountingBag ^1iXDkpzp

ô 0–4: của Object ^TJ7977B0

ô 5: addAll → CountingBag.addAll   ◄ (1) ^rDaoa53a

ô 6: add → CountingBag.add   (không ai gọi) ^EkjQKEhv

Klass Bag ^j29qncxd

ô 0–4: của Object ^pX7CjeZz

ô 5: addAll → Bag.addAll   ◄ (2) ^lv73t44q

ô 6: add → Bag.add   ◄ (3) ×3 ^4CqlPwFQ

■ JVM DỪNG: nhảy vào code
(interpreter / code JIT dịch) ^G6xxzSBN

(1) CountingBag.addAll
addCount += 3; inner.addAll(xs) ^qslQtLLI

CountingBag.add (không chạy) ^2PXBycQP

(2) Bag.addAll
for: this.add(x) ^pNBQTu0c

(3) Bag.add (×3)
items.add(x) ^enFz51Yu

(2) inner.addAll
→ object Bag ^uBrGhuaw

(3) this.add ×3 → ô 6 của Bag ^Irg6hwHo

Composition: 2 object · this ở (3) = inner (object Bag) → ô 6 của Klass Bag → Bag.add → addCount = 3
Kế thừa (sơ đồ C phần B): 1 object · this ở B3 = object CountingBag → CountingBag.add → 6
bag.jar 1.1 đổi addAll → vẫn 3: phần đếm nằm trong code CountingBag, chạy trước khi chuyển lời gọi ^QMHbE7fx

Nền vàng: lời gọi / biến (kiểu khai báo) · đỏ: chỗ javac, JVM dừng · xanh: object / Klass · trắng: ô trong đó · xám: code
◄ (n): ô nằm trên luồng của lời gọi (n) · ● = reference · nét đứt: code không chạy · số ô vtable để minh hoạ ^93Lw4JnJ

%%
## Drawing
```json
{
	"type": "excalidraw",
	"version": 2,
	"source": "https://github.com/zsviczian/obsidian-excalidraw-plugin/releases/tag/2.28.1",
	"elements": [
		{
			"id": "OHq2Ud4u",
			"type": "rectangle",
			"x": 840,
			"y": 0,
			"width": 920,
			"height": 780,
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
			"seed": 914423973,
			"version": 1,
			"versionNonce": 752837529,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "aVkW2NMV",
			"type": "text",
			"x": 856,
			"y": 10,
			"width": 446.16,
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
			"seed": 1763854678,
			"version": 1,
			"versionNonce": 1247235268,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "JAVAC · chỉ thấy KIỂU KHAI BÁO của biến",
			"rawText": "JAVAC · chỉ thấy KIỂU KHAI BÁO của biến",
			"originalText": "JAVAC · chỉ thấy KIỂU KHAI BÁO của biến",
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
			"id": "cHXAnClm",
			"type": "rectangle",
			"x": 1800,
			"y": 0,
			"width": 460,
			"height": 780,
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
			"seed": 942385926,
			"version": 1,
			"versionNonce": 2010958848,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "ztmvbJ0S",
			"type": "rectangle",
			"x": 2300,
			"y": 0,
			"width": 2860,
			"height": 780,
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
			"seed": 1029106300,
			"version": 1,
			"versionNonce": 75098292,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "WJK5wO4Q",
			"type": "text",
			"x": 2316,
			"y": 10,
			"width": 491.92,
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
			"seed": 49134004,
			"version": 1,
			"versionNonce": 191770116,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "JVM (HotSpot) · lúc chạy, đi từ OBJECT thật",
			"rawText": "JVM (HotSpot) · lúc chạy, đi từ OBJECT thật",
			"originalText": "JVM (HotSpot) · lúc chạy, đi từ OBJECT thật",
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
			"id": "ZZNfCmXo",
			"type": "rectangle",
			"x": 900,
			"y": -200,
			"width": 3000,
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
			"seed": 564681068,
			"version": 1,
			"versionNonce": 1838478706,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "LWhJ7UZS"
				}
			],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "LWhJ7UZS",
			"type": "text",
			"x": 1473.3600000000001,
			"y": -176.0,
			"width": 1853.28,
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
			"seed": 1412963105,
			"version": 1,
			"versionNonce": 733805456,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Composition (D.3): CountingBag giữ một Bag bên trong — 2 object, code đếm chỉ chạy khi chính nó gọi",
			"rawText": "Composition (D.3): CountingBag giữ một Bag bên trong — 2 object, code đếm chỉ chạy khi chính nó gọi",
			"originalText": "Composition (D.3): CountingBag giữ một Bag bên trong — 2 object, code đếm chỉ chạy khi chính nó gọi",
			"fontSize": 36,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "ZZNfCmXo",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "pjUxFssc",
			"type": "rectangle",
			"x": 0,
			"y": 0,
			"width": 780,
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
			"index": "b07",
			"roundness": {
				"type": 3
			},
			"seed": 864976959,
			"version": 1,
			"versionNonce": 2036822700,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "weyQdot4"
				}
			],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "weyQdot4",
			"type": "text",
			"x": 5,
			"y": 12.0,
			"width": 686.4,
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
			"index": "b08",
			"roundness": null,
			"seed": 951574268,
			"version": 1,
			"versionNonce": 1671703609,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "import java.util.*;\n\nclass Lab {\n    public static void main(String[] args) {\n        CountingBag bag = new CountingBag();\n        bag.addAll(List.of(\"a\", \"b\", \"c\"));      // (1)\n        System.out.println(bag.getAddCount());   // 3\n    }\n}\n\nclass CountingBag {                       // không kế thừa Bag\n    private final Bag inner = new Bag();  // giữ một Bag bên trong\n    private int addCount;\n    public void addAll(Collection<String> xs) {\n        addCount += xs.size(); inner.addAll(xs);   // (2)\n    }\n    public void add(String x) { addCount++; inner.add(x); }\n    public int getAddCount() { return addCount; }\n}\n\nclass Bag {                               // thư viện bag.jar\n    private final List<String> items = new ArrayList<>();\n    public void addAll(Collection<String> xs) {\n        for (String x : xs) add(x);       // (3) this.add(x)\n    }\n    public void add(String x) { items.add(x); }\n}",
			"rawText": "import java.util.*;\n\nclass Lab {\n    public static void main(String[] args) {\n        CountingBag bag = new CountingBag();\n        bag.addAll(List.of(\"a\", \"b\", \"c\"));      // (1)\n        System.out.println(bag.getAddCount());   // 3\n    }\n}\n\nclass CountingBag {                       // không kế thừa Bag\n    private final Bag inner = new Bag();  // giữ một Bag bên trong\n    private int addCount;\n    public void addAll(Collection<String> xs) {\n        addCount += xs.size(); inner.addAll(xs);   // (2)\n    }\n    public void add(String x) { addCount++; inner.add(x); }\n    public int getAddCount() { return addCount; }\n}\n\nclass Bag {                               // thư viện bag.jar\n    private final List<String> items = new ArrayList<>();\n    public void addAll(Collection<String> xs) {\n        for (String x : xs) add(x);       // (3) this.add(x)\n    }\n    public void add(String x) { items.add(x); }\n}",
			"originalText": "import java.util.*;\n\nclass Lab {\n    public static void main(String[] args) {\n        CountingBag bag = new CountingBag();\n        bag.addAll(List.of(\"a\", \"b\", \"c\"));      // (1)\n        System.out.println(bag.getAddCount());   // 3\n    }\n}\n\nclass CountingBag {                       // không kế thừa Bag\n    private final Bag inner = new Bag();  // giữ một Bag bên trong\n    private int addCount;\n    public void addAll(Collection<String> xs) {\n        addCount += xs.size(); inner.addAll(xs);   // (2)\n    }\n    public void add(String x) { addCount++; inner.add(x); }\n    public int getAddCount() { return addCount; }\n}\n\nclass Bag {                               // thư viện bag.jar\n    private final List<String> items = new ArrayList<>();\n    public void addAll(Collection<String> xs) {\n        for (String x : xs) add(x);       // (3) this.add(x)\n    }\n    public void add(String x) { items.add(x); }\n}",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "pjUxFssc",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "0r4MLT7b",
			"type": "rectangle",
			"x": 870,
			"y": 140,
			"width": 860,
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
			"index": "b09",
			"roundness": {
				"type": 3
			},
			"seed": 1083905782,
			"version": 1,
			"versionNonce": 22179000,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "hB9hEawP"
				},
				{
					"id": "oGRFptuJ",
					"type": "arrow"
				}
			],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "hB9hEawP",
			"type": "text",
			"x": 875,
			"y": 156.0,
			"width": 423.28000000000003,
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
			"index": "b0A",
			"roundness": null,
			"seed": 647471845,
			"version": 1,
			"versionNonce": 1925406737,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "(1) bag.addAll(xs) trong main\nbag: CountingBag → CountingBag.addAll\n→ chốt gọi virtual",
			"rawText": "(1) bag.addAll(xs) trong main\nbag: CountingBag → CountingBag.addAll\n→ chốt gọi virtual",
			"originalText": "(1) bag.addAll(xs) trong main\nbag: CountingBag → CountingBag.addAll\n→ chốt gọi virtual",
			"fontSize": 22,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "0r4MLT7b",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "JCByg6zR",
			"type": "rectangle",
			"x": 870,
			"y": 320,
			"width": 860,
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
			"index": "b0B",
			"roundness": {
				"type": 3
			},
			"seed": 1008693319,
			"version": 1,
			"versionNonce": 1897165940,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "KUU8dlFG"
				},
				{
					"id": "UKVdFUA2",
					"type": "arrow"
				}
			],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "KUU8dlFG",
			"type": "text",
			"x": 875,
			"y": 336.0,
			"width": 514.8000000000001,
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
			"index": "b0C",
			"roundness": null,
			"seed": 1399536976,
			"version": 1,
			"versionNonce": 1821990655,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "(2) inner.addAll(xs) trong CountingBag.addAll\ninner: field khai báo Bag\n→ chốt gọi virtual Bag.addAll",
			"rawText": "(2) inner.addAll(xs) trong CountingBag.addAll\ninner: field khai báo Bag\n→ chốt gọi virtual Bag.addAll",
			"originalText": "(2) inner.addAll(xs) trong CountingBag.addAll\ninner: field khai báo Bag\n→ chốt gọi virtual Bag.addAll",
			"fontSize": 22,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "JCByg6zR",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "RkYnhOg2",
			"type": "rectangle",
			"x": 870,
			"y": 500,
			"width": 860,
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
			"index": "b0D",
			"roundness": {
				"type": 3
			},
			"seed": 302543776,
			"version": 1,
			"versionNonce": 248231971,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "AjvR3q5e"
				},
				{
					"id": "Xpb9YlBr",
					"type": "arrow"
				}
			],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "AjvR3q5e",
			"type": "text",
			"x": 875,
			"y": 516.0,
			"width": 469.04,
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
			"index": "b0E",
			"roundness": null,
			"seed": 1939671599,
			"version": 1,
			"versionNonce": 2139942696,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "(3) add(x) trong Bag.addAll = this.add(x)\nthis: Bag (compile 1 lần trong bag.jar)\n→ chốt gọi virtual Bag.add",
			"rawText": "(3) add(x) trong Bag.addAll = this.add(x)\nthis: Bag (compile 1 lần trong bag.jar)\n→ chốt gọi virtual Bag.add",
			"originalText": "(3) add(x) trong Bag.addAll = this.add(x)\nthis: Bag (compile 1 lần trong bag.jar)\n→ chốt gọi virtual Bag.add",
			"fontSize": 22,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "RkYnhOg2",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "iiTANDOh",
			"type": "rectangle",
			"x": 1840,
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
			"index": "b0F",
			"roundness": {
				"type": 3
			},
			"seed": 148679364,
			"version": 1,
			"versionNonce": 239616809,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "7tSM2X1r"
				}
			],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "7tSM2X1r",
			"type": "text",
			"x": 1881.28,
			"y": 31.0,
			"width": 297.44,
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
			"index": "b0G",
			"roundness": null,
			"seed": 1249793664,
			"version": 1,
			"versionNonce": 615433282,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "⛔ JAVAC DỪNG\nghi vào .class: tên method",
			"rawText": "⛔ JAVAC DỪNG\nghi vào .class: tên method",
			"originalText": "⛔ JAVAC DỪNG\nghi vào .class: tên method",
			"fontSize": 22,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "iiTANDOh",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "790fmaut",
			"type": "rectangle",
			"x": 1840,
			"y": 156.25,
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
			"index": "b0H",
			"roundness": {
				"type": 3
			},
			"seed": 897772734,
			"version": 1,
			"versionNonce": 2058754423,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "CCGF503t"
				},
				{
					"id": "oGRFptuJ",
					"type": "arrow"
				},
				{
					"id": "AoiYKEr0",
					"type": "arrow"
				}
			],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "CCGF503t",
			"type": "text",
			"x": 1845,
			"y": 172.25,
			"width": 270.40000000000003,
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
			"index": "b0I",
			"roundness": null,
			"seed": 1124841501,
			"version": 1,
			"versionNonce": 233969110,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "(1) Lab.class: gọi virtual\nCountingBag.addAll",
			"rawText": "(1) Lab.class: gọi virtual\nCountingBag.addAll",
			"originalText": "(1) Lab.class: gọi virtual\nCountingBag.addAll",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "790fmaut",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "iFnw21ma",
			"type": "rectangle",
			"x": 1840,
			"y": 336.25,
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
			"index": "b0J",
			"roundness": {
				"type": 3
			},
			"seed": 1796040466,
			"version": 1,
			"versionNonce": 2095486841,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "5RUTWuNs"
				},
				{
					"id": "UKVdFUA2",
					"type": "arrow"
				},
				{
					"id": "4b3gM3yF",
					"type": "arrow"
				}
			],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "5RUTWuNs",
			"type": "text",
			"x": 1845,
			"y": 352.25,
			"width": 228.8,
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
			"index": "b0K",
			"roundness": null,
			"seed": 919386701,
			"version": 1,
			"versionNonce": 1857414568,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "(2) CountingBag.class:\ngọi virtual Bag.addAll",
			"rawText": "(2) CountingBag.class:\ngọi virtual Bag.addAll",
			"originalText": "(2) CountingBag.class:\ngọi virtual Bag.addAll",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "iFnw21ma",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "R0nljCAD",
			"type": "rectangle",
			"x": 1840,
			"y": 516.25,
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
			"index": "b0L",
			"roundness": {
				"type": 3
			},
			"seed": 960410319,
			"version": 1,
			"versionNonce": 1358301974,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "QxXzZJRN"
				},
				{
					"id": "Xpb9YlBr",
					"type": "arrow"
				},
				{
					"id": "jDCPHRrN",
					"type": "arrow"
				}
			],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "QxXzZJRN",
			"type": "text",
			"x": 1845,
			"y": 532.25,
			"width": 249.60000000000002,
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
			"index": "b0M",
			"roundness": null,
			"seed": 1457802421,
			"version": 1,
			"versionNonce": 1746530652,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "(3) Bag.class (bag.jar):\ngọi virtual Bag.add",
			"rawText": "(3) Bag.class (bag.jar):\ngọi virtual Bag.add",
			"originalText": "(3) Bag.class (bag.jar):\ngọi virtual Bag.add",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "R0nljCAD",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "oGRFptuJ",
			"type": "arrow",
			"x": 1730,
			"y": 197.25,
			"width": 110,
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
			"index": "b0N",
			"roundness": {
				"type": 2
			},
			"seed": 1974935296,
			"version": 1,
			"versionNonce": 1048182420,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					110,
					0.0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "0r4MLT7b",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "790fmaut",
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
			"id": "UKVdFUA2",
			"type": "arrow",
			"x": 1730,
			"y": 377.25,
			"width": 110,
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
			"index": "b0O",
			"roundness": {
				"type": 2
			},
			"seed": 2057576842,
			"version": 1,
			"versionNonce": 1802658272,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					110,
					0.0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "JCByg6zR",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "iFnw21ma",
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
			"id": "Xpb9YlBr",
			"type": "arrow",
			"x": 1730,
			"y": 557.25,
			"width": 110,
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
			"index": "b0P",
			"roundness": {
				"type": 2
			},
			"seed": 636083532,
			"version": 1,
			"versionNonce": 518244008,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					110,
					0.0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "RkYnhOg2",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "R0nljCAD",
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
			"id": "tSZP4DSG",
			"type": "rectangle",
			"x": 2340,
			"y": 154,
			"width": 460,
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
			"seed": 118409195,
			"version": 1,
			"versionNonce": 799977896,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "ugdK4LxT"
				},
				{
					"id": "AoiYKEr0",
					"type": "arrow"
				},
				{
					"id": "1Smcfz4J",
					"type": "arrow"
				}
			],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "ugdK4LxT",
			"type": "text",
			"x": 2345,
			"y": 170.0,
			"width": 240.24,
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
			"seed": 1408983155,
			"version": 1,
			"versionNonce": 815668896,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "bag (biến của main)\nkhai báo: CountingBag",
			"rawText": "bag (biến của main)\nkhai báo: CountingBag",
			"originalText": "bag (biến của main)\nkhai báo: CountingBag",
			"fontSize": 22,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "tSZP4DSG",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "5OtDSHmb",
			"type": "rectangle",
			"x": 2340,
			"y": 514,
			"width": 460,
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
			"index": "b0S",
			"roundness": {
				"type": 3
			},
			"seed": 934167633,
			"version": 1,
			"versionNonce": 1997887846,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "MYCB1BtS"
				},
				{
					"id": "jDCPHRrN",
					"type": "arrow"
				},
				{
					"id": "GxwEvovB",
					"type": "arrow"
				}
			],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "MYCB1BtS",
			"type": "text",
			"x": 2345,
			"y": 530.0,
			"width": 263.12,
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
			"index": "b0T",
			"roundness": null,
			"seed": 1352078425,
			"version": 1,
			"versionNonce": 1744182110,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "this trong Bag.addAll\nkhai báo: Bag (= inner)",
			"rawText": "this trong Bag.addAll\nkhai báo: Bag (= inner)",
			"originalText": "this trong Bag.addAll\nkhai báo: Bag (= inner)",
			"fontSize": 22,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "5OtDSHmb",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "AoiYKEr0",
			"type": "arrow",
			"x": 2220,
			"y": 197.25,
			"width": 120,
			"height": 0.25,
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
			"seed": 955517492,
			"version": 1,
			"versionNonce": 1162997551,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661049,
			"created": 1796826661049,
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
					0.25
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "790fmaut",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "tSZP4DSG",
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
			"id": "jDCPHRrN",
			"type": "arrow",
			"x": 2220,
			"y": 557.25,
			"width": 120,
			"height": 0.25,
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
			"index": "b0V",
			"roundness": {
				"type": 2
			},
			"seed": 1122267184,
			"version": 1,
			"versionNonce": 1054956292,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661049,
			"created": 1796826661049,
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
					0.25
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "R0nljCAD",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "5OtDSHmb",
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
			"id": "Y6kwPZ3c",
			"type": "rectangle",
			"x": 2880,
			"y": 120,
			"width": 440,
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
			"index": "b0W",
			"roundness": {
				"type": 3
			},
			"seed": 1614756750,
			"version": 1,
			"versionNonce": 818502413,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "6NSLNnMQ"
				},
				{
					"id": "1Smcfz4J",
					"type": "arrow"
				}
			],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "6NSLNnMQ",
			"type": "text",
			"x": 2978.32,
			"y": 133.25,
			"width": 243.36,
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
			"index": "b0X",
			"roundness": null,
			"seed": 228917638,
			"version": 1,
			"versionNonce": 192513312,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "object CountingBag",
			"rawText": "object CountingBag",
			"originalText": "object CountingBag",
			"fontSize": 26,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "Y6kwPZ3c",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "y0fwnBzl",
			"type": "rectangle",
			"x": 2880,
			"y": 179,
			"width": 440,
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
			"index": "b0Y",
			"roundness": {
				"type": 3
			},
			"seed": 1921681891,
			"version": 1,
			"versionNonce": 1541448027,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "NnyRyHEh"
				}
			],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "NnyRyHEh",
			"type": "text",
			"x": 2885,
			"y": 191.0,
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
			"index": "b0Z",
			"roundness": null,
			"seed": 2097715524,
			"version": 1,
			"versionNonce": 1351851615,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661049,
			"created": 1796826661049,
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
			"containerId": "y0fwnBzl",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "y0F1ztR3",
			"type": "rectangle",
			"x": 2880,
			"y": 228,
			"width": 440,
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
			"index": "b0a",
			"roundness": {
				"type": 3
			},
			"seed": 483982889,
			"version": 1,
			"versionNonce": 1665979699,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "yFsxNz1T"
				},
				{
					"id": "o8N9iO9j",
					"type": "arrow"
				}
			],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "yFsxNz1T",
			"type": "text",
			"x": 2885,
			"y": 240.0,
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
			"index": "b0b",
			"roundness": null,
			"seed": 1539065190,
			"version": 1,
			"versionNonce": 804794945,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661049,
			"created": 1796826661049,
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
			"containerId": "y0F1ztR3",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "mKur30Te",
			"type": "rectangle",
			"x": 2880,
			"y": 277,
			"width": 440,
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
			"index": "b0c",
			"roundness": {
				"type": 3
			},
			"seed": 951010622,
			"version": 1,
			"versionNonce": 690991896,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "MNGJYZ0t"
				},
				{
					"id": "4b3gM3yF",
					"type": "arrow"
				},
				{
					"id": "uUEFBhli",
					"type": "arrow"
				}
			],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "MNGJYZ0t",
			"type": "text",
			"x": 2885,
			"y": 289.0,
			"width": 301.6,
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
			"index": "b0d",
			"roundness": null,
			"seed": 99086695,
			"version": 1,
			"versionNonce": 2126010225,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "inner ● (field, khai báo Bag)",
			"rawText": "inner ● (field, khai báo Bag)",
			"originalText": "inner ● (field, khai báo Bag)",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "mKur30Te",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "BQVYI8Lh",
			"type": "rectangle",
			"x": 2880,
			"y": 326,
			"width": 440,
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
			"index": "b0e",
			"roundness": {
				"type": 3
			},
			"seed": 658169090,
			"version": 1,
			"versionNonce": 499638441,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "Ixjfrytd"
				}
			],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "Ixjfrytd",
			"type": "text",
			"x": 2885,
			"y": 338.0,
			"width": 124.80000000000001,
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
			"index": "b0f",
			"roundness": null,
			"seed": 473204575,
			"version": 1,
			"versionNonce": 2107791331,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "addCount = 3",
			"rawText": "addCount = 3",
			"originalText": "addCount = 3",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "BQVYI8Lh",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "w3SUOYGG",
			"type": "rectangle",
			"x": 2880,
			"y": 470,
			"width": 440,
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
			"index": "b0g",
			"roundness": {
				"type": 3
			},
			"seed": 205395333,
			"version": 1,
			"versionNonce": 1700476537,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "zkizbBxD"
				},
				{
					"id": "uUEFBhli",
					"type": "arrow"
				},
				{
					"id": "GxwEvovB",
					"type": "arrow"
				}
			],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "zkizbBxD",
			"type": "text",
			"x": 2978.32,
			"y": 483.25,
			"width": 243.36,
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
			"index": "b0h",
			"roundness": null,
			"seed": 145788465,
			"version": 1,
			"versionNonce": 5622627,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "object Bag (inner)",
			"rawText": "object Bag (inner)",
			"originalText": "object Bag (inner)",
			"fontSize": 26,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "w3SUOYGG",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "OlKEtPpq",
			"type": "rectangle",
			"x": 2880,
			"y": 529,
			"width": 440,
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
			"index": "b0i",
			"roundness": {
				"type": 3
			},
			"seed": 1416360615,
			"version": 1,
			"versionNonce": 620732292,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "MK9dwdMm"
				}
			],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "MK9dwdMm",
			"type": "text",
			"x": 2885,
			"y": 541.0,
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
			"index": "b0j",
			"roundness": null,
			"seed": 1369179889,
			"version": 1,
			"versionNonce": 284038769,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661049,
			"created": 1796826661049,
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
			"containerId": "OlKEtPpq",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "YWTJUL5P",
			"type": "rectangle",
			"x": 2880,
			"y": 578,
			"width": 440,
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
			"index": "b0k",
			"roundness": {
				"type": 3
			},
			"seed": 1987239071,
			"version": 1,
			"versionNonce": 607332199,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "VnrzS8eh"
				},
				{
					"id": "OYT8vL8w",
					"type": "arrow"
				}
			],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "VnrzS8eh",
			"type": "text",
			"x": 2885,
			"y": 590.0,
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
			"index": "b0l",
			"roundness": null,
			"seed": 650134459,
			"version": 1,
			"versionNonce": 1144886618,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661049,
			"created": 1796826661049,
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
			"containerId": "YWTJUL5P",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "3gZd2Ci5",
			"type": "rectangle",
			"x": 2880,
			"y": 627,
			"width": 440,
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
			"index": "b0m",
			"roundness": {
				"type": 3
			},
			"seed": 1082269294,
			"version": 1,
			"versionNonce": 1828225503,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "WdImlJRZ"
				}
			],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "WdImlJRZ",
			"type": "text",
			"x": 2885,
			"y": 639.0,
			"width": 301.6,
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
			"index": "b0n",
			"roundness": null,
			"seed": 237885558,
			"version": 1,
			"versionNonce": 1253945072,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "items ● (ArrayList, không vẽ)",
			"rawText": "items ● (ArrayList, không vẽ)",
			"originalText": "items ● (ArrayList, không vẽ)",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "3gZd2Ci5",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "1Smcfz4J",
			"type": "arrow",
			"x": 2800,
			"y": 197.5,
			"width": 80,
			"height": 48.0,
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
			"roundness": {
				"type": 2
			},
			"seed": 879181582,
			"version": 1,
			"versionNonce": 1627855794,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661049,
			"created": 1796826661049,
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
					-48.0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "tSZP4DSG",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "Y6kwPZ3c",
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
			"id": "4b3gM3yF",
			"type": "arrow",
			"x": 2220,
			"y": 377.25,
			"width": 660,
			"height": 75.75,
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
			"index": "b0p",
			"roundness": {
				"type": 2
			},
			"seed": 96815528,
			"version": 1,
			"versionNonce": 1504669392,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					660,
					-75.75
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "iFnw21ma",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "mKur30Te",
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
			"id": "uUEFBhli",
			"type": "arrow",
			"x": 3320,
			"y": 301.5,
			"width": 30,
			"height": 198.0,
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
			"index": "b0q",
			"roundness": null,
			"seed": 545741301,
			"version": 1,
			"versionNonce": 981472463,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					30,
					0.0
				],
				[
					30,
					198.0
				],
				[
					0,
					198.0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "mKur30Te",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "w3SUOYGG",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "3HUnTCIB",
			"type": "text",
			"x": 3360,
			"y": 390,
			"width": 102.96000000000001,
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
			"index": "b0r",
			"roundness": null,
			"seed": 97642747,
			"version": 1,
			"versionNonce": 744882809,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "(2) đọc\nfield inner",
			"rawText": "(2) đọc\nfield inner",
			"originalText": "(2) đọc\nfield inner",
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
			"id": "GxwEvovB",
			"type": "arrow",
			"x": 2800,
			"y": 557.5,
			"width": 80,
			"height": 58.0,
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
			"index": "b0s",
			"roundness": {
				"type": 2
			},
			"seed": 741146640,
			"version": 1,
			"versionNonce": 236894005,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661049,
			"created": 1796826661049,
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
					-58.0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "5OtDSHmb",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "w3SUOYGG",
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
			"id": "IJoF6wKO",
			"type": "rectangle",
			"x": 3400,
			"y": 100,
			"width": 760,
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
			"index": "b0t",
			"roundness": {
				"type": 3
			},
			"seed": 1035196742,
			"version": 1,
			"versionNonce": 1371936786,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "1iXDkpzp"
				},
				{
					"id": "o8N9iO9j",
					"type": "arrow"
				}
			],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "1iXDkpzp",
			"type": "text",
			"x": 3665.08,
			"y": 113.25,
			"width": 229.84,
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
			"index": "b0u",
			"roundness": null,
			"seed": 1075008088,
			"version": 1,
			"versionNonce": 1914926143,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Klass CountingBag",
			"rawText": "Klass CountingBag",
			"originalText": "Klass CountingBag",
			"fontSize": 26,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "IJoF6wKO",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "vcgSJbLW",
			"type": "rectangle",
			"x": 3400,
			"y": 159,
			"width": 760,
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
			"index": "b0v",
			"roundness": {
				"type": 3
			},
			"seed": 55338310,
			"version": 1,
			"versionNonce": 1165101259,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "TJ7977B0"
				}
			],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "TJ7977B0",
			"type": "text",
			"x": 3405,
			"y": 171.0,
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
			"index": "b0w",
			"roundness": null,
			"seed": 820438125,
			"version": 1,
			"versionNonce": 403138533,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661049,
			"created": 1796826661049,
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
			"containerId": "vcgSJbLW",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "5ONGmgYn",
			"type": "rectangle",
			"x": 3400,
			"y": 208,
			"width": 760,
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
			"index": "b0x",
			"roundness": {
				"type": 3
			},
			"seed": 1223640371,
			"version": 1,
			"versionNonce": 27435446,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "rDaoa53a"
				},
				{
					"id": "sckUtwIn",
					"type": "arrow"
				}
			],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "rDaoa53a",
			"type": "text",
			"x": 3405,
			"y": 220.0,
			"width": 416.0,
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
			"index": "b0y",
			"roundness": null,
			"seed": 843429116,
			"version": 1,
			"versionNonce": 289702107,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "ô 5: addAll → CountingBag.addAll   ◄ (1)",
			"rawText": "ô 5: addAll → CountingBag.addAll   ◄ (1)",
			"originalText": "ô 5: addAll → CountingBag.addAll   ◄ (1)",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "5ONGmgYn",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "t3TiUUo2",
			"type": "rectangle",
			"x": 3400,
			"y": 257,
			"width": 760,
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
			"seed": 1738805083,
			"version": 1,
			"versionNonce": 1069147173,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "EkjQKEhv"
				},
				{
					"id": "uf5dRyZu",
					"type": "arrow"
				}
			],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "EkjQKEhv",
			"type": "text",
			"x": 3405,
			"y": 269.0,
			"width": 447.2,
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
			"seed": 1951753601,
			"version": 1,
			"versionNonce": 1596138400,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "ô 6: add → CountingBag.add   (không ai gọi)",
			"rawText": "ô 6: add → CountingBag.add   (không ai gọi)",
			"originalText": "ô 6: add → CountingBag.add   (không ai gọi)",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "t3TiUUo2",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "y4OQfXJV",
			"type": "rectangle",
			"x": 3400,
			"y": 480,
			"width": 760,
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
			"index": "b11",
			"roundness": {
				"type": 3
			},
			"seed": 1030569216,
			"version": 1,
			"versionNonce": 211878280,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "j29qncxd"
				},
				{
					"id": "OYT8vL8w",
					"type": "arrow"
				}
			],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "j29qncxd",
			"type": "text",
			"x": 3719.16,
			"y": 493.25,
			"width": 121.68,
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
			"index": "b12",
			"roundness": null,
			"seed": 324590212,
			"version": 1,
			"versionNonce": 114711159,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Klass Bag",
			"rawText": "Klass Bag",
			"originalText": "Klass Bag",
			"fontSize": 26,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "y4OQfXJV",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "5off5t9J",
			"type": "rectangle",
			"x": 3400,
			"y": 539,
			"width": 760,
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
			"seed": 169185066,
			"version": 1,
			"versionNonce": 1549896365,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "pX7CjeZz"
				}
			],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "pX7CjeZz",
			"type": "text",
			"x": 3405,
			"y": 551.0,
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
			"index": "b14",
			"roundness": null,
			"seed": 1132742471,
			"version": 1,
			"versionNonce": 1721739528,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661049,
			"created": 1796826661049,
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
			"containerId": "5off5t9J",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "sNIb1sTU",
			"type": "rectangle",
			"x": 3400,
			"y": 588,
			"width": 760,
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
			"seed": 588073146,
			"version": 1,
			"versionNonce": 767055310,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "lv73t44q"
				},
				{
					"id": "OAbimOt7",
					"type": "arrow"
				}
			],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "lv73t44q",
			"type": "text",
			"x": 3405,
			"y": 600.0,
			"width": 332.8,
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
			"seed": 1764877434,
			"version": 1,
			"versionNonce": 1847882597,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "ô 5: addAll → Bag.addAll   ◄ (2)",
			"rawText": "ô 5: addAll → Bag.addAll   ◄ (2)",
			"originalText": "ô 5: addAll → Bag.addAll   ◄ (2)",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "sNIb1sTU",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "RzfGFyZk",
			"type": "rectangle",
			"x": 3400,
			"y": 637,
			"width": 760,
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
			"seed": 1061502110,
			"version": 1,
			"versionNonce": 2100561197,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "4CqlPwFQ"
				},
				{
					"id": "Edx8nW09",
					"type": "arrow"
				}
			],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "4CqlPwFQ",
			"type": "text",
			"x": 3405,
			"y": 649.0,
			"width": 301.6,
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
			"seed": 685060945,
			"version": 1,
			"versionNonce": 878524366,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "ô 6: add → Bag.add   ◄ (3) ×3",
			"rawText": "ô 6: add → Bag.add   ◄ (3) ×3",
			"originalText": "ô 6: add → Bag.add   ◄ (3) ×3",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "RzfGFyZk",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "o8N9iO9j",
			"type": "arrow",
			"x": 3320,
			"y": 252.5,
			"width": 80,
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
			"index": "b19",
			"roundness": {
				"type": 2
			},
			"seed": 488491162,
			"version": 1,
			"versionNonce": 873745067,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661049,
			"created": 1796826661049,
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
					-123.0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "y0F1ztR3",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "IJoF6wKO",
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
			"id": "OYT8vL8w",
			"type": "arrow",
			"x": 3320,
			"y": 602.5,
			"width": 80,
			"height": 93.0,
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
			"index": "b1A",
			"roundness": {
				"type": 2
			},
			"seed": 972458647,
			"version": 1,
			"versionNonce": 822196993,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661049,
			"created": 1796826661049,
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
					-93.0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "YWTJUL5P",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "y4OQfXJV",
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
			"id": "dBxWVzZ1",
			"type": "rectangle",
			"x": 4240,
			"y": 15,
			"width": 600,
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
			"index": "b1B",
			"roundness": {
				"type": 3
			},
			"seed": 938072312,
			"version": 1,
			"versionNonce": 1877925048,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "G6xxzSBN"
				}
			],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "G6xxzSBN",
			"type": "text",
			"x": 4374.12,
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
			"index": "b1C",
			"roundness": null,
			"seed": 840541233,
			"version": 1,
			"versionNonce": 1118093589,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661049,
			"created": 1796826661049,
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
			"containerId": "dBxWVzZ1",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "AwfLzUNc",
			"type": "rectangle",
			"x": 4240,
			"y": 150,
			"width": 600,
			"height": 82.0,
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
			"index": "b1D",
			"roundness": {
				"type": 3
			},
			"seed": 200388832,
			"version": 1,
			"versionNonce": 936330052,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "qslQtLLI"
				},
				{
					"id": "sckUtwIn",
					"type": "arrow"
				},
				{
					"id": "eWI4oj6v",
					"type": "arrow"
				}
			],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "qslQtLLI",
			"type": "text",
			"x": 4378.8,
			"y": 166.0,
			"width": 322.40000000000003,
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
			"index": "b1E",
			"roundness": null,
			"seed": 542451345,
			"version": 1,
			"versionNonce": 80636485,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "(1) CountingBag.addAll\naddCount += 3; inner.addAll(xs)",
			"rawText": "(1) CountingBag.addAll\naddCount += 3; inner.addAll(xs)",
			"originalText": "(1) CountingBag.addAll\naddCount += 3; inner.addAll(xs)",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "AwfLzUNc",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "hJZgUkeA",
			"type": "rectangle",
			"x": 4240,
			"y": 261.5,
			"width": 600,
			"height": 41.0,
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
			"index": "b1F",
			"roundness": {
				"type": 3
			},
			"seed": 1010643497,
			"version": 1,
			"versionNonce": 1759715333,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "2PXBycQP"
				},
				{
					"id": "uf5dRyZu",
					"type": "arrow"
				}
			],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "2PXBycQP",
			"type": "text",
			"x": 4394.4,
			"y": 269.5,
			"width": 291.2,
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
			"seed": 2050502651,
			"version": 1,
			"versionNonce": 867133863,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "CountingBag.add (không chạy)",
			"rawText": "CountingBag.add (không chạy)",
			"originalText": "CountingBag.add (không chạy)",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "hJZgUkeA",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "AyF4T3sv",
			"type": "rectangle",
			"x": 4240,
			"y": 500,
			"width": 600,
			"height": 82.0,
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
			"index": "b1H",
			"roundness": {
				"type": 3
			},
			"seed": 228894317,
			"version": 1,
			"versionNonce": 808744547,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "pNBQTu0c"
				},
				{
					"id": "OAbimOt7",
					"type": "arrow"
				},
				{
					"id": "eWI4oj6v",
					"type": "arrow"
				},
				{
					"id": "dKYiq8aF",
					"type": "arrow"
				}
			],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "pNBQTu0c",
			"type": "text",
			"x": 4456.8,
			"y": 516.0,
			"width": 166.4,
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
			"index": "b1I",
			"roundness": null,
			"seed": 1997284422,
			"version": 1,
			"versionNonce": 204062528,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "(2) Bag.addAll\nfor: this.add(x)",
			"rawText": "(2) Bag.addAll\nfor: this.add(x)",
			"originalText": "(2) Bag.addAll\nfor: this.add(x)",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "AyF4T3sv",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "fCq0voTi",
			"type": "rectangle",
			"x": 4240,
			"y": 630,
			"width": 600,
			"height": 82.0,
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
			"index": "b1J",
			"roundness": {
				"type": 3
			},
			"seed": 288209382,
			"version": 1,
			"versionNonce": 1194181060,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "enFz51Yu"
				},
				{
					"id": "Edx8nW09",
					"type": "arrow"
				},
				{
					"id": "dKYiq8aF",
					"type": "arrow"
				}
			],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "enFz51Yu",
			"type": "text",
			"x": 4456.8,
			"y": 646.0,
			"width": 166.4,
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
			"index": "b1K",
			"roundness": null,
			"seed": 1809833219,
			"version": 1,
			"versionNonce": 746212453,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "(3) Bag.add (×3)\nitems.add(x)",
			"rawText": "(3) Bag.add (×3)\nitems.add(x)",
			"originalText": "(3) Bag.add (×3)\nitems.add(x)",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "fCq0voTi",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "sckUtwIn",
			"type": "arrow",
			"x": 4160,
			"y": 232.5,
			"width": 80,
			"height": 41.5,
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
			"seed": 1242832690,
			"version": 1,
			"versionNonce": 218438841,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661049,
			"created": 1796826661049,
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
					-41.5
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "5ONGmgYn",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "AwfLzUNc",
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
			"id": "uf5dRyZu",
			"type": "arrow",
			"x": 4160,
			"y": 281.5,
			"width": 80,
			"height": 0.5,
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
			"index": "b1M",
			"roundness": {
				"type": 2
			},
			"seed": 782211541,
			"version": 1,
			"versionNonce": 908531363,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661049,
			"created": 1796826661049,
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
					0.5
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "t3TiUUo2",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "hJZgUkeA",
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
			"id": "OAbimOt7",
			"type": "arrow",
			"x": 4160,
			"y": 612.5,
			"width": 80,
			"height": 71.5,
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
			"index": "b1N",
			"roundness": {
				"type": 2
			},
			"seed": 1960794272,
			"version": 1,
			"versionNonce": 1440839086,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661049,
			"created": 1796826661049,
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
					-71.5
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "sNIb1sTU",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "AyF4T3sv",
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
			"id": "Edx8nW09",
			"type": "arrow",
			"x": 4160,
			"y": 661.5,
			"width": 80,
			"height": 9.5,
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
			"index": "b1O",
			"roundness": {
				"type": 2
			},
			"seed": 345549756,
			"version": 1,
			"versionNonce": 1161093993,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661049,
			"created": 1796826661049,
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
					9.5
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "RzfGFyZk",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "fCq0voTi",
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
			"id": "eWI4oj6v",
			"type": "arrow",
			"x": 4840,
			"y": 191.0,
			"width": 50,
			"height": 350.0,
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
			"index": "b1P",
			"roundness": null,
			"seed": 187053190,
			"version": 1,
			"versionNonce": 1466167903,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					50,
					0.0
				],
				[
					50,
					350.0
				],
				[
					0,
					350.0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "AwfLzUNc",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "AyF4T3sv",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "uBrGhuaw",
			"type": "text",
			"x": 4900,
			"y": 340,
			"width": 149.76,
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
			"index": "b1Q",
			"roundness": null,
			"seed": 1383534768,
			"version": 1,
			"versionNonce": 2041859681,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "(2) inner.addAll\n→ object Bag",
			"rawText": "(2) inner.addAll\n→ object Bag",
			"originalText": "(2) inner.addAll\n→ object Bag",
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
			"id": "dKYiq8aF",
			"type": "arrow",
			"x": 4540.0,
			"y": 582.0,
			"width": 0,
			"height": 48.0,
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
			"index": "b1R",
			"roundness": {
				"type": 2
			},
			"seed": 19893561,
			"version": 1,
			"versionNonce": 2052941338,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661049,
			"created": 1796826661049,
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
					48.0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "AyF4T3sv",
				"mode": "orbit",
				"fixedPoint": [
					0.5,
					1
				]
			},
			"endBinding": {
				"elementId": "fCq0voTi",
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
			"id": "Irg6hwHo",
			"type": "text",
			"x": 4560,
			"y": 594,
			"width": 271.44,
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
			"index": "b1S",
			"roundness": null,
			"seed": 1208803820,
			"version": 1,
			"versionNonce": 7791975,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "(3) this.add ×3 → ô 6 của Bag",
			"rawText": "(3) this.add ×3 → ô 6 của Bag",
			"originalText": "(3) this.add ×3 → ô 6 của Bag",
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
			"id": "QMHbE7fx",
			"type": "text",
			"x": 2340,
			"y": 810,
			"width": 1040.0,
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
			"index": "b1T",
			"roundness": null,
			"seed": 1121018954,
			"version": 1,
			"versionNonce": 375390671,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Composition: 2 object · this ở (3) = inner (object Bag) → ô 6 của Klass Bag → Bag.add → addCount = 3\nKế thừa (sơ đồ C phần B): 1 object · this ở B3 = object CountingBag → CountingBag.add → 6\nbag.jar 1.1 đổi addAll → vẫn 3: phần đếm nằm trong code CountingBag, chạy trước khi chuyển lời gọi",
			"rawText": "Composition: 2 object · this ở (3) = inner (object Bag) → ô 6 của Klass Bag → Bag.add → addCount = 3\nKế thừa (sơ đồ C phần B): 1 object · this ở B3 = object CountingBag → CountingBag.add → 6\nbag.jar 1.1 đổi addAll → vẫn 3: phần đếm nằm trong code CountingBag, chạy trước khi chuyển lời gọi",
			"originalText": "Composition: 2 object · this ở (3) = inner (object Bag) → ô 6 của Klass Bag → Bag.add → addCount = 3\nKế thừa (sơ đồ C phần B): 1 object · this ở B3 = object CountingBag → CountingBag.add → 6\nbag.jar 1.1 đổi addAll → vẫn 3: phần đếm nằm trong code CountingBag, chạy trước khi chuyển lời gọi",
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
			"id": "93Lw4JnJ",
			"type": "text",
			"x": 0,
			"y": 940,
			"width": 1258.4,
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
			"index": "b1U",
			"roundness": null,
			"seed": 551267641,
			"version": 1,
			"versionNonce": 730566507,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796826661049,
			"created": 1796826661049,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Nền vàng: lời gọi / biến (kiểu khai báo) · đỏ: chỗ javac, JVM dừng · xanh: object / Klass · trắng: ô trong đó · xám: code\n◄ (n): ô nằm trên luồng của lời gọi (n) · ● = reference · nét đứt: code không chạy · số ô vtable để minh hoạ",
			"rawText": "Nền vàng: lời gọi / biến (kiểu khai báo) · đỏ: chỗ javac, JVM dừng · xanh: object / Klass · trắng: ô trong đó · xám: code\n◄ (n): ô nằm trên luồng của lời gọi (n) · ● = reference · nét đứt: code không chạy · số ô vtable để minh hoạ",
			"originalText": "Nền vàng: lời gọi / biến (kiểu khai báo) · đỏ: chỗ javac, JVM dừng · xanh: object / Klass · trắng: ô trong đó · xám: code\n◄ (n): ô nằm trên luồng của lời gọi (n) · ● = reference · nét đứt: code không chạy · số ô vtable để minh hoạ",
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
		"scrollY": 450,
		"zoom": {
			"value": 0.35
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