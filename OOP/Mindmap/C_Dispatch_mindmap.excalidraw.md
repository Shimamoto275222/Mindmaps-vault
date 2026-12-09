---

excalidraw-plugin: parsed
tags: [excalidraw]

---
==⚠  Switch to EXCALIDRAW VIEW in the MORE OPTIONS menu of this document. ⚠== You can decompress Drawing data with the command palette: 'Decompress current Excalidraw file'. For more info check in plugin settings under 'Saving'


# Excalidraw Data

## Text Elements
JAVAC · chỉ thấy KIỂU KHAI BÁO của biến ^vwT9OQsO

JVM (HotSpot) · lúc chạy, đi từ OBJECT thật ^jatF8Uyq

JAVAC · chỉ thấy KIỂU KHAI BÁO của biến ^pra1Lxfx

JVM (HotSpot) · lúc chạy, đi từ OBJECT thật ^JcvvIkMn

Dispatch trong Java: javac chốt gì rồi dừng, JVM làm tiếp gì · C.1–C.3 (Keeper) · D.3 (Bag) ^Kmg8YB1s

A. Keeper / SeniorKeeper — overload chốt lúc compile, override chọn lúc chạy ^gBFyMCHV

class Lab {
    void main() {
        Animal a = new Dog();
        Dog d = new Dog();
        Keeper k = new SeniorKeeper();
        SeniorKeeper s = (SeniorKeeper) k;   // cùng object với k

        k.feed(a);   // (A1)
        k.feed(d);   // (A2)
        s.feed(d);   // (A3)
    }
}

class Animal { }

class Dog extends Animal { }

class Keeper {
    void feed(Animal x) { … }
    void feed(Dog x) { … }
}

class SeniorKeeper extends Keeper {
    @Override void feed(Animal x) { … }
    void feed(Object x) { … }   // overload mới, cũng virtual
} ^97avRJJt

(A1) k.feed(a)
k: Keeper · a: Animal → chỉ feed(Animal) nhận Animal
→ chốt Keeper.feed(Animal) ^NdD0ECGP

(A2) k.feed(d)
k: Keeper · d: Dog → feed(Dog) cụ thể hơn feed(Animal)
→ chốt Keeper.feed(Dog) ^OxuFS4Wy

(A3) s.feed(d)
s: SeniorKeeper → xét MỌI overload, cả kế thừa:
feed(Animal), feed(Dog), feed(Object)
→ feed(Dog) cụ thể nhất (C#: chọn feed(object)) ^p2O3jmIY

⛔ JAVAC DỪNG
ghi vào Lab.class: tên method,
chưa có số ô vtable ^0YO3Vpwe

A1: gọi virtual
Keeper.feed(Animal) ^IqFvTRgO

A2: gọi virtual
Keeper.feed(Dog) ^JTPPcMEc

A3: gọi virtual
SeniorKeeper.feed(Dog) ^bopRZkag

biến k
khai báo: Keeper ^nJ5ODZ1U

biến s
khai báo: SeniorKeeper ^gzd4Xect

null? ^WsYob5T3

❌ NullPointerException ^lYYk1Naf

null ^MFBwZBKV

object SeniorKeeper ^9f5divgH

mark word ^VKd8lVfi

klass pointer ^uKqJSoJJ

field … (nếu có) ^2hUCplfe

A1 A2 A3 ^C9rrAAxz

JVM dựng khi nạp class · lần đầu chạy lời gọi: resolve tên → ô vtable ^qsOjqyI9

Klass SeniorKeeper (Metaspace) ^hgZWEHHI

ô 0–4: equals, hashCode, toString… (của Object) ^g9SDipsu

ô 5: feed(Animal) → SeniorKeeper.feed(Animal)   ◄ A1 ^Sez6YgXg

ô 6: feed(Dog) → Keeper.feed(Dog)   ◄ A2 A3 ^WGdDeXad

ô 7: feed(Object) → SeniorKeeper.feed(Object) ^hPbnQvCx

super ──► Klass Keeper (không dùng khi gọi) ^GOxVKNOQ

Klass Keeper ^dgu8y5FB

ô 0–4: của Object ^hVmbnocP

ô 5: feed(Animal) → Keeper.feed(Animal) ^iav182kA

ô 6: feed(Dog) → Keeper.feed(Dog) ^dU0VS8NH

■ JVM DỪNG: nhảy vào code
(interpreter / code JIT dịch) ^AuARXimF

A1 → SeniorKeeper.feed(Animal) ^ZfWclZxs

A2 A3 → Keeper.feed(Dog) ^Ws14TDlP

SeniorKeeper.feed(Object) (không chạy) ^5L6Mw2mC

Keeper.feed(Animal) (không chạy) ^Y7qicohk

B. Bag / CountingBag (D.3) — this trong method lớp cha, super gọi thẳng, composition ^yTlljDek

import java.util.*;

class Lab {
    void main() {
        var bag = new CountingBag();
        bag.addAll(List.of("a", "b", "c"));   // (B1)
        System.out.println(bag.added);        // 6
    }
}

class Bag {                       // thư viện bag.jar, bản 1.0
    private final List<String> items = new ArrayList<>();
    public void addAll(Collection<String> xs) {
        for (String x : xs) add(x);   // (B3) this.add(x)
    }
    public void add(String x) { items.add(x); }
}

class CountingBag extends Bag {
    int added;
    @Override public void addAll(Collection<String> xs) {
        added += xs.size(); super.addAll(xs);   // (B2)
    }
    @Override public void add(String x) {
        added++; super.add(x);                  // (B4)
    }
} ^XX2D4Fk2

// composition: không kế thừa Bag
class CountingBag {
    private final Bag inner = new Bag();   // object Bag riêng
    int added;
    public void addAll(Collection<String> xs) {
        added += xs.size(); inner.addAll(xs);   // (B5)
    }
    public void add(String x) { added++; inner.add(x); }
}
// trong Bag.addAll: this.add(x), this = inner   // (B6) ^blbEMnfm

(B1) bag.addAll(xs)
bag: CountingBag → CountingBag.addAll (override)
→ chốt gọi virtual ^fT7oBwOm

(B3) add(x) trong Bag.addAll = this.add(x)
this: Bag (compile 1 lần trong bag.jar, chưa có CountingBag)
→ chốt gọi virtual Bag.add ^RbKwbFz4

(B5) inner.addAll(xs) — composition
inner: Bag → chốt gọi virtual Bag.addAll ^FUAxWG0m

(B6) chính lời gọi B3, không compile lại
this: Bag → vẫn "gọi virtual Bag.add" ^2jMMcilg

(B2) super.addAll(xs) trong CountingBag.addAll
→ chốt đúng Bag.addAll, gọi thẳng ^8q0g5Q1y

(B4) super.add(x) trong CountingBag.add
→ chốt đúng Bag.add, gọi thẳng ^LyFo6pkI

⛔ JAVAC DỪNG
ghi vào .class: tên method ^xxxgOEPv

B1 (Lab.class): gọi virtual
CountingBag.addAll ^8vKyMFC8

B3 (Bag.class, bag.jar):
gọi virtual Bag.add ^q2Yhnxy6

B5 (Lab.class): gọi virtual
Bag.addAll ^yjZmBu4b

B6 = B3: cùng chỗ
trong Bag.class ^rIKrPs5c

B2 (Lab.class): gọi thẳng
Bag.addAll (super) ^llX2ihR6

B4 (Lab.class): gọi thẳng
Bag.add (super) ^uDUUJr5z

bag
khai báo: CountingBag ^stYuFwGf

this trong CountingBag.addAll
khai báo: CountingBag ^7h0ggvtL

this trong Bag.addAll (kế thừa)
khai báo: Bag ^6YhP6y6u

inner (field, bản composition)
khai báo: Bag ^onQ4s8vF

this trong Bag.addAll (composition)
khai báo: Bag ^gshZxQ5l

object CountingBag ^bHd08XUu

mark word ^ZaLZY2Mp

klass pointer ^vdB3oGDW

items (field của Bag) ^lYNZERsf

added (field của CountingBag) ^Ar8pC4cG

object Bag (inner) ^1nhgsqj1

mark word ^MHbSUaoD

klass pointer ^rpatFYaB

items ^JtWMulv6

JVM dựng khi nạp class · resolve tên → ô vtable ^TcHPF38S

Klass CountingBag ^Xgh9kbhV

ô 0–4: của Object ^sL1nrbIK

ô 5: addAll → CountingBag.addAll   ◄ B1 ^odLtGooY

ô 6: add → CountingBag.add   ◄ B3 ^dvyTAhSq

super ──► Klass Bag (không dùng khi gọi) ^diTGMup6

Klass Bag ^uIYBVA0S

ô 0–4: của Object ^nTPNsQp8

ô 5: addAll → Bag.addAll   ◄ B5 ^UbZrNYfh

ô 6: add → Bag.add   ◄ B6 ^zNZC0RdP

■ JVM DỪNG: nhảy vào code
(interpreter / code JIT dịch) ^2oO0exEE

B1 → CountingBag.addAll
added += 3; super.addAll(xs) ^7fE1kNDU

B2 B5 → Bag.addAll
for: this.add(x) ^l6c4sEw9

B3 → CountingBag.add
added++; super.add(x) ^JL36jWx6

B4 B6 → Bag.add
items.add(x) ^V9yP8BvS

B2 gọi thẳng ^PeiGaXf2

B3 this.add → ô 6 ^CKii6WXf

B4 gọi thẳng ^RSvbUMoR

B6 ^0wk0lMQs

bag.jar 1.1: addAll gọi items.addAll → mất bước B3
→ CountingBag chỉ override add: added = 0 ^emQT9cA5

Kế thừa: added = 3 (B1) + 3 (B3 ×3) = 6
Composition: added = 3 (B6 không về code đếm) ^VGjU6iPs

Nền vàng: lời gọi / biến (kiểu khai báo) · đỏ: chỗ javac, JVM dừng · xanh: object / Klass · trắng: ô trong đó · xám: code
◄ X: ô nằm trên luồng của lời gọi X · nét đứt: super / code không chạy · số ô vtable để minh hoạ ^7x9IANjO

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
			"x": 840,
			"y": -90,
			"width": 920,
			"height": 830,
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
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "vwT9OQsO",
			"type": "text",
			"x": 856,
			"y": -80,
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
			"seed": 266957626,
			"version": 1,
			"versionNonce": 453706717,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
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
			"id": "funthxsU",
			"type": "rectangle",
			"x": 1800,
			"y": -90,
			"width": 460,
			"height": 830,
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
			"seed": 1255676494,
			"version": 1,
			"versionNonce": 594342636,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "kQJ67BRG",
			"type": "rectangle",
			"x": 2300,
			"y": -90,
			"width": 2700,
			"height": 830,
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
			"seed": 1461496912,
			"version": 1,
			"versionNonce": 1960296366,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "jatF8Uyq",
			"type": "text",
			"x": 2316,
			"y": -80,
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
			"seed": 844562140,
			"version": 1,
			"versionNonce": 745784700,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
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
			"id": "QS9O2tvS",
			"type": "rectangle",
			"x": 840,
			"y": 900,
			"width": 920,
			"height": 1040,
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
			"index": "b05",
			"roundness": {
				"type": 3
			},
			"seed": 370103989,
			"version": 1,
			"versionNonce": 624362701,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "pra1Lxfx",
			"type": "text",
			"x": 856,
			"y": 910,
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
			"index": "b06",
			"roundness": null,
			"seed": 332560890,
			"version": 1,
			"versionNonce": 731437799,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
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
			"id": "BAXi0jDn",
			"type": "rectangle",
			"x": 1800,
			"y": 900,
			"width": 460,
			"height": 1040,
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
			"index": "b07",
			"roundness": {
				"type": 3
			},
			"seed": 948096216,
			"version": 1,
			"versionNonce": 3284488,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "GlFd0cCK",
			"type": "rectangle",
			"x": 2300,
			"y": 900,
			"width": 2700,
			"height": 1040,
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
			"index": "b08",
			"roundness": {
				"type": 3
			},
			"seed": 766792343,
			"version": 1,
			"versionNonce": 1655172209,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "JcvvIkMn",
			"type": "text",
			"x": 2316,
			"y": 910,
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
			"index": "b09",
			"roundness": null,
			"seed": 1166130549,
			"version": 1,
			"versionNonce": 1283060986,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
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
			"id": "dgk8PR4q",
			"type": "rectangle",
			"x": 1150,
			"y": -330,
			"width": 2700,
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
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "Kmg8YB1s",
			"type": "text",
			"x": 1648.24,
			"y": -306.0,
			"width": 1703.52,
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
			"index": "b0B",
			"roundness": null,
			"seed": 1111286882,
			"version": 1,
			"versionNonce": 9612237,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Dispatch trong Java: javac chốt gì rồi dừng, JVM làm tiếp gì · C.1–C.3 (Keeper) · D.3 (Bag)",
			"rawText": "Dispatch trong Java: javac chốt gì rồi dừng, JVM làm tiếp gì · C.1–C.3 (Keeper) · D.3 (Bag)",
			"originalText": "Dispatch trong Java: javac chốt gì rồi dừng, JVM làm tiếp gì · C.1–C.3 (Keeper) · D.3 (Bag)",
			"fontSize": 36,
			"fontFamily": 5,
			"textAlign": "center",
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
			"x": 0,
			"y": -190,
			"width": 1760,
			"height": 70,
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
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "gBFyMCHV",
			"type": "text",
			"x": 326.72,
			"y": -172.5,
			"width": 1106.56,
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
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "A. Keeper / SeniorKeeper — overload chốt lúc compile, override chọn lúc chạy",
			"rawText": "A. Keeper / SeniorKeeper — overload chốt lúc compile, override chọn lúc chạy",
			"originalText": "A. Keeper / SeniorKeeper — overload chốt lúc compile, override chọn lúc chạy",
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
			"x": 0,
			"y": -90,
			"width": 780,
			"height": 674.0,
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
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "97avRJJt",
			"type": "text",
			"x": 5,
			"y": -78.0,
			"width": 676.0,
			"height": 650.0,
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
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "class Lab {\n    void main() {\n        Animal a = new Dog();\n        Dog d = new Dog();\n        Keeper k = new SeniorKeeper();\n        SeniorKeeper s = (SeniorKeeper) k;   // cùng object với k\n\n        k.feed(a);   // (A1)\n        k.feed(d);   // (A2)\n        s.feed(d);   // (A3)\n    }\n}\n\nclass Animal { }\n\nclass Dog extends Animal { }\n\nclass Keeper {\n    void feed(Animal x) { … }\n    void feed(Dog x) { … }\n}\n\nclass SeniorKeeper extends Keeper {\n    @Override void feed(Animal x) { … }\n    void feed(Object x) { … }   // overload mới, cũng virtual\n}",
			"rawText": "class Lab {\n    void main() {\n        Animal a = new Dog();\n        Dog d = new Dog();\n        Keeper k = new SeniorKeeper();\n        SeniorKeeper s = (SeniorKeeper) k;   // cùng object với k\n\n        k.feed(a);   // (A1)\n        k.feed(d);   // (A2)\n        s.feed(d);   // (A3)\n    }\n}\n\nclass Animal { }\n\nclass Dog extends Animal { }\n\nclass Keeper {\n    void feed(Animal x) { … }\n    void feed(Dog x) { … }\n}\n\nclass SeniorKeeper extends Keeper {\n    @Override void feed(Animal x) { … }\n    void feed(Object x) { … }   // overload mới, cũng virtual\n}",
			"originalText": "class Lab {\n    void main() {\n        Animal a = new Dog();\n        Dog d = new Dog();\n        Keeper k = new SeniorKeeper();\n        SeniorKeeper s = (SeniorKeeper) k;   // cùng object với k\n\n        k.feed(a);   // (A1)\n        k.feed(d);   // (A2)\n        s.feed(d);   // (A3)\n    }\n}\n\nclass Animal { }\n\nclass Dog extends Animal { }\n\nclass Keeper {\n    void feed(Animal x) { … }\n    void feed(Dog x) { … }\n}\n\nclass SeniorKeeper extends Keeper {\n    @Override void feed(Animal x) { … }\n    void feed(Object x) { … }   // overload mới, cũng virtual\n}",
			"fontSize": 20,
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
			"type": "rectangle",
			"x": 870,
			"y": 40,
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
			"index": "b0G",
			"roundness": {
				"type": 3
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
					"id": "LKAwdSa5",
					"type": "arrow"
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "NdD0ECGP",
			"type": "text",
			"x": 875,
			"y": 56.0,
			"width": 594.88,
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
			"index": "b0H",
			"roundness": null,
			"seed": 1671685719,
			"version": 1,
			"versionNonce": 1177864725,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "(A1) k.feed(a)\nk: Keeper · a: Animal → chỉ feed(Animal) nhận Animal\n→ chốt Keeper.feed(Animal)",
			"rawText": "(A1) k.feed(a)\nk: Keeper · a: Animal → chỉ feed(Animal) nhận Animal\n→ chốt Keeper.feed(Animal)",
			"originalText": "(A1) k.feed(a)\nk: Keeper · a: Animal → chỉ feed(Animal) nhận Animal\n→ chốt Keeper.feed(Animal)",
			"fontSize": 22,
			"fontFamily": 5,
			"textAlign": "left",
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
			"x": 870,
			"y": 190,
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
					"id": "rmfPJm2q",
					"type": "arrow"
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "OxuFS4Wy",
			"type": "text",
			"x": 875,
			"y": 206.0,
			"width": 617.76,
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
			"index": "b0J",
			"roundness": null,
			"seed": 900143889,
			"version": 1,
			"versionNonce": 1893944080,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "(A2) k.feed(d)\nk: Keeper · d: Dog → feed(Dog) cụ thể hơn feed(Animal)\n→ chốt Keeper.feed(Dog)",
			"rawText": "(A2) k.feed(d)\nk: Keeper · d: Dog → feed(Dog) cụ thể hơn feed(Animal)\n→ chốt Keeper.feed(Dog)",
			"originalText": "(A2) k.feed(d)\nk: Keeper · d: Dog → feed(Dog) cụ thể hơn feed(Animal)\n→ chốt Keeper.feed(Dog)",
			"fontSize": 22,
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
			"type": "rectangle",
			"x": 870,
			"y": 340,
			"width": 860,
			"height": 142.0,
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
				"type": 3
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
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "p2O3jmIY",
			"type": "text",
			"x": 875,
			"y": 356.0,
			"width": 537.6800000000001,
			"height": 110.0,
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
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "(A3) s.feed(d)\ns: SeniorKeeper → xét MỌI overload, cả kế thừa:\nfeed(Animal), feed(Dog), feed(Object)\n→ feed(Dog) cụ thể nhất (C#: chọn feed(object))",
			"rawText": "(A3) s.feed(d)\ns: SeniorKeeper → xét MỌI overload, cả kế thừa:\nfeed(Animal), feed(Dog), feed(Object)\n→ feed(Dog) cụ thể nhất (C#: chọn feed(object))",
			"originalText": "(A3) s.feed(d)\ns: SeniorKeeper → xét MỌI overload, cả kế thừa:\nfeed(Animal), feed(Dog), feed(Object)\n→ feed(Dog) cụ thể nhất (C#: chọn feed(object))",
			"fontSize": 22,
			"fontFamily": 5,
			"textAlign": "left",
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
			"x": 1840,
			"y": -75,
			"width": 380,
			"height": 114.5,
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
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "0YO3Vpwe",
			"type": "text",
			"x": 1858.4,
			"y": -59.0,
			"width": 343.2,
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
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "⛔ JAVAC DỪNG\nghi vào Lab.class: tên method,\nchưa có số ô vtable",
			"rawText": "⛔ JAVAC DỪNG\nghi vào Lab.class: tên method,\nchưa có số ô vtable",
			"originalText": "⛔ JAVAC DỪNG\nghi vào Lab.class: tên method,\nchưa có số ô vtable",
			"fontSize": 22,
			"fontFamily": 5,
			"textAlign": "center",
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
			"x": 1840,
			"y": 56.25,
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
					"id": "LKAwdSa5",
					"type": "arrow"
				},
				{
					"id": "P0o5tgfy",
					"type": "arrow"
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "IqFvTRgO",
			"type": "text",
			"x": 1845,
			"y": 72.25,
			"width": 197.6,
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
			"index": "b0P",
			"roundness": null,
			"seed": 737737186,
			"version": 1,
			"versionNonce": 1498869647,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "A1: gọi virtual\nKeeper.feed(Animal)",
			"rawText": "A1: gọi virtual\nKeeper.feed(Animal)",
			"originalText": "A1: gọi virtual\nKeeper.feed(Animal)",
			"fontSize": 20,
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
			"x": 1840,
			"y": 206.25,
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
					"id": "rmfPJm2q",
					"type": "arrow"
				},
				{
					"id": "uEa22NL7",
					"type": "arrow"
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "JTPPcMEc",
			"type": "text",
			"x": 1845,
			"y": 222.25,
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
			"index": "b0R",
			"roundness": null,
			"seed": 55345936,
			"version": 1,
			"versionNonce": 1831681384,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "A2: gọi virtual\nKeeper.feed(Dog)",
			"rawText": "A2: gọi virtual\nKeeper.feed(Dog)",
			"originalText": "A2: gọi virtual\nKeeper.feed(Dog)",
			"fontSize": 20,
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
			"type": "rectangle",
			"x": 1840,
			"y": 370.0,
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
			"index": "b0S",
			"roundness": {
				"type": 3
			},
			"seed": 452160679,
			"version": 1,
			"versionNonce": 1641505190,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "bopRZkag"
				},
				{
					"id": "l3vorUd9",
					"type": "arrow"
				},
				{
					"id": "K5DslZxS",
					"type": "arrow"
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "bopRZkag",
			"type": "text",
			"x": 1845,
			"y": 386.0,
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
			"index": "b0T",
			"roundness": null,
			"seed": 1013150535,
			"version": 1,
			"versionNonce": 513844667,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "A3: gọi virtual\nSeniorKeeper.feed(Dog)",
			"rawText": "A3: gọi virtual\nSeniorKeeper.feed(Dog)",
			"originalText": "A3: gọi virtual\nSeniorKeeper.feed(Dog)",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "negFptZ1",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "LKAwdSa5",
			"type": "arrow",
			"x": 1730,
			"y": 97.25,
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
			"index": "b0U",
			"roundness": {
				"type": 2
			},
			"seed": 2047413938,
			"version": 1,
			"versionNonce": 1393436477,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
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
				"elementId": "ohvVyRWa",
				"mode": "orbit",
				"fixedPoint": [
					1,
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
			"id": "rmfPJm2q",
			"type": "arrow",
			"x": 1730,
			"y": 247.25,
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
			"index": "b0V",
			"roundness": {
				"type": 2
			},
			"seed": 1913381384,
			"version": 1,
			"versionNonce": 135818379,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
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
				"elementId": "mGPRTyZ4",
				"mode": "orbit",
				"fixedPoint": [
					1,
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
			"id": "l3vorUd9",
			"type": "arrow",
			"x": 1730,
			"y": 411.0,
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
			"index": "b0W",
			"roundness": {
				"type": 2
			},
			"seed": 1011071081,
			"version": 1,
			"versionNonce": 1330543154,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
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
				"elementId": "3lAmfVCr",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "negFptZ1",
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
			"id": "TrYpDaDw",
			"type": "rectangle",
			"x": 2340,
			"y": 250,
			"width": 420,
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
			"index": "b0X",
			"roundness": {
				"type": 3
			},
			"seed": 428571725,
			"version": 1,
			"versionNonce": 268985905,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "nJ5ODZ1U"
				},
				{
					"id": "P0o5tgfy",
					"type": "arrow"
				},
				{
					"id": "uEa22NL7",
					"type": "arrow"
				},
				{
					"id": "GOTOLogt",
					"type": "arrow"
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "nJ5ODZ1U",
			"type": "text",
			"x": 2345,
			"y": 266.0,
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
			"index": "b0Y",
			"roundness": null,
			"seed": 979913554,
			"version": 1,
			"versionNonce": 564081446,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "biến k\nkhai báo: Keeper",
			"rawText": "biến k\nkhai báo: Keeper",
			"originalText": "biến k\nkhai báo: Keeper",
			"fontSize": 22,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "TrYpDaDw",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "lRbGPu1r",
			"type": "rectangle",
			"x": 2340,
			"y": 440,
			"width": 420,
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
			"index": "b0Z",
			"roundness": {
				"type": 3
			},
			"seed": 1698584516,
			"version": 1,
			"versionNonce": 137792525,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "gzd4Xect"
				},
				{
					"id": "K5DslZxS",
					"type": "arrow"
				},
				{
					"id": "vmSyM2Xs",
					"type": "arrow"
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "gzd4Xect",
			"type": "text",
			"x": 2345,
			"y": 456.0,
			"width": 251.68,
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
			"index": "b0a",
			"roundness": null,
			"seed": 755769301,
			"version": 1,
			"versionNonce": 7983660,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "biến s\nkhai báo: SeniorKeeper",
			"rawText": "biến s\nkhai báo: SeniorKeeper",
			"originalText": "biến s\nkhai báo: SeniorKeeper",
			"fontSize": 22,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "lRbGPu1r",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "P0o5tgfy",
			"type": "arrow",
			"x": 2220,
			"y": 97.25,
			"width": 120,
			"height": 178.85000000000002,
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
			"index": "b0b",
			"roundness": {
				"type": 2
			},
			"seed": 2130847857,
			"version": 1,
			"versionNonce": 1971175107,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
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
					178.85000000000002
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
				"elementId": "TrYpDaDw",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.3
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "uEa22NL7",
			"type": "arrow",
			"x": 2220,
			"y": 247.25,
			"width": 120,
			"height": 63.64999999999998,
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
			"index": "b0c",
			"roundness": {
				"type": 2
			},
			"seed": 227630637,
			"version": 1,
			"versionNonce": 1327200961,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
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
					63.64999999999998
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
				"elementId": "TrYpDaDw",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.7
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "K5DslZxS",
			"type": "arrow",
			"x": 2220,
			"y": 411.0,
			"width": 120,
			"height": 72.5,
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
			"updated": 1796808443272,
			"created": 1796808443272,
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
					72.5
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "negFptZ1",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "lRbGPu1r",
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
			"id": "BcvyOlwQ",
			"type": "diamond",
			"x": 2830,
			"y": 240,
			"width": 220,
			"height": 140,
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
			"index": "b0e",
			"roundness": {
				"type": 2
			},
			"seed": 1182646006,
			"version": 1,
			"versionNonce": 806582106,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "WsYob5T3"
				},
				{
					"id": "GOTOLogt",
					"type": "arrow"
				},
				{
					"id": "vmSyM2Xs",
					"type": "arrow"
				},
				{
					"id": "Zv3OEnt4",
					"type": "arrow"
				},
				{
					"id": "oWxVNDQy",
					"type": "arrow"
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "WsYob5T3",
			"type": "text",
			"x": 2908.8,
			"y": 295.0,
			"width": 62.400000000000006,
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
			"index": "b0f",
			"roundness": null,
			"seed": 353182781,
			"version": 1,
			"versionNonce": 1191813279,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "null?",
			"rawText": "null?",
			"originalText": "null?",
			"fontSize": 24,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "BcvyOlwQ",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "a9dWLigv",
			"type": "rectangle",
			"x": 2790,
			"y": 430,
			"width": 300,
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
			"index": "b0g",
			"roundness": {
				"type": 3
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
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "lYYk1Naf",
			"type": "text",
			"x": 2825.6,
			"y": 442.0,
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
			"index": "b0h",
			"roundness": null,
			"seed": 619355248,
			"version": 1,
			"versionNonce": 26697932,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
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
			"containerId": "a9dWLigv",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "GOTOLogt",
			"type": "arrow",
			"x": 2760,
			"y": 293.5,
			"width": 70,
			"height": 16.5,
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
			"index": "b0i",
			"roundness": {
				"type": 2
			},
			"seed": 265112961,
			"version": 1,
			"versionNonce": 871906595,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					70,
					16.5
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "TrYpDaDw",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "BcvyOlwQ",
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
			"id": "vmSyM2Xs",
			"type": "arrow",
			"x": 2760,
			"y": 483.5,
			"width": 70,
			"height": 173.5,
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
			"index": "b0j",
			"roundness": {
				"type": 2
			},
			"seed": 863834725,
			"version": 1,
			"versionNonce": 144529418,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					70,
					-173.5
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "lRbGPu1r",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "BcvyOlwQ",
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
			"id": "Zv3OEnt4",
			"type": "arrow",
			"x": 2940.0,
			"y": 380,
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
			"index": "b0k",
			"roundness": {
				"type": 2
			},
			"seed": 1855518926,
			"version": 1,
			"versionNonce": 1637064344,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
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
				"elementId": "BcvyOlwQ",
				"mode": "orbit",
				"fixedPoint": [
					0.5,
					1
				]
			},
			"endBinding": {
				"elementId": "a9dWLigv",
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
			"id": "MFBwZBKV",
			"type": "text",
			"x": 2950,
			"y": 385,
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
			"index": "b0l",
			"roundness": null,
			"seed": 103948283,
			"version": 1,
			"versionNonce": 131908871,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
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
			"id": "LSlLn90S",
			"type": "rectangle",
			"x": 3120,
			"y": 250,
			"width": 360,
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
			"index": "b0m",
			"roundness": {
				"type": 3
			},
			"seed": 1226417838,
			"version": 1,
			"versionNonce": 841882476,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "9f5divgH"
				},
				{
					"id": "oWxVNDQy",
					"type": "arrow"
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "9f5divgH",
			"type": "text",
			"x": 3171.56,
			"y": 263.25,
			"width": 256.88,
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
			"index": "b0n",
			"roundness": null,
			"seed": 850257843,
			"version": 1,
			"versionNonce": 712881610,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "object SeniorKeeper",
			"rawText": "object SeniorKeeper",
			"originalText": "object SeniorKeeper",
			"fontSize": 26,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "LSlLn90S",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "JDmQA7px",
			"type": "rectangle",
			"x": 3120,
			"y": 309,
			"width": 360,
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
			"index": "b0o",
			"roundness": {
				"type": 3
			},
			"seed": 1106569648,
			"version": 1,
			"versionNonce": 494972354,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "VKd8lVfi"
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "VKd8lVfi",
			"type": "text",
			"x": 3125,
			"y": 321.0,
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
			"index": "b0p",
			"roundness": null,
			"seed": 968590773,
			"version": 1,
			"versionNonce": 1228156069,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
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
			"containerId": "JDmQA7px",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "HPq0SFK3",
			"type": "rectangle",
			"x": 3120,
			"y": 358,
			"width": 360,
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
			"index": "b0q",
			"roundness": {
				"type": 3
			},
			"seed": 2046131749,
			"version": 1,
			"versionNonce": 210044476,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "uKqJSoJJ"
				},
				{
					"id": "dyIC2Nnm",
					"type": "arrow"
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "uKqJSoJJ",
			"type": "text",
			"x": 3125,
			"y": 370.0,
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
			"index": "b0r",
			"roundness": null,
			"seed": 2127853233,
			"version": 1,
			"versionNonce": 1275090482,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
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
			"containerId": "HPq0SFK3",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "eHzRFrz7",
			"type": "rectangle",
			"x": 3120,
			"y": 407,
			"width": 360,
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
			"index": "b0s",
			"roundness": {
				"type": 3
			},
			"seed": 203024308,
			"version": 1,
			"versionNonce": 1451548454,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "2hUCplfe"
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "2hUCplfe",
			"type": "text",
			"x": 3125,
			"y": 419.0,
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
			"index": "b0t",
			"roundness": null,
			"seed": 868925810,
			"version": 1,
			"versionNonce": 1560467729,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "field … (nếu có)",
			"rawText": "field … (nếu có)",
			"originalText": "field … (nếu có)",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "eHzRFrz7",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "oWxVNDQy",
			"type": "arrow",
			"x": 3050,
			"y": 310.0,
			"width": 70,
			"height": 30.5,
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
			"index": "b0u",
			"roundness": {
				"type": 2
			},
			"seed": 872949165,
			"version": 1,
			"versionNonce": 1328896430,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					70,
					-30.5
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "BcvyOlwQ",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "LSlLn90S",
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
			"id": "C9rrAAxz",
			"type": "text",
			"x": 3054,
			"y": 222,
			"width": 74.88,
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
			"index": "b0v",
			"roundness": null,
			"seed": 1437997518,
			"version": 1,
			"versionNonce": 1096990109,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "A1 A2 A3",
			"rawText": "A1 A2 A3",
			"originalText": "A1 A2 A3",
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
			"id": "oAWUi4cs",
			"type": "rectangle",
			"x": 3530,
			"y": 60,
			"width": 860,
			"height": 660,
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
			"index": "b0w",
			"roundness": {
				"type": 3
			},
			"seed": 1675337718,
			"version": 1,
			"versionNonce": 419007722,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "qsOjqyI9",
			"type": "text",
			"x": 3546,
			"y": 70,
			"width": 717.6,
			"height": 25.0,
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
			"index": "b0x",
			"roundness": null,
			"seed": 1210919780,
			"version": 1,
			"versionNonce": 1729986602,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "JVM dựng khi nạp class · lần đầu chạy lời gọi: resolve tên → ô vtable",
			"rawText": "JVM dựng khi nạp class · lần đầu chạy lời gọi: resolve tên → ô vtable",
			"originalText": "JVM dựng khi nạp class · lần đầu chạy lời gọi: resolve tên → ô vtable",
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
			"id": "OVf8o7vc",
			"type": "rectangle",
			"x": 3560,
			"y": 120,
			"width": 800,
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
			"index": "b0y",
			"roundness": {
				"type": 3
			},
			"seed": 1621908275,
			"version": 1,
			"versionNonce": 1961517246,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "hgZWEHHI"
				},
				{
					"id": "dyIC2Nnm",
					"type": "arrow"
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "hgZWEHHI",
			"type": "text",
			"x": 3757.2,
			"y": 133.25,
			"width": 405.6,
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
			"index": "b0z",
			"roundness": null,
			"seed": 232156136,
			"version": 1,
			"versionNonce": 453246921,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Klass SeniorKeeper (Metaspace)",
			"rawText": "Klass SeniorKeeper (Metaspace)",
			"originalText": "Klass SeniorKeeper (Metaspace)",
			"fontSize": 26,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "OVf8o7vc",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "B9EAGvgL",
			"type": "rectangle",
			"x": 3560,
			"y": 179,
			"width": 800,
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
			"index": "b10",
			"roundness": {
				"type": 3
			},
			"seed": 943214120,
			"version": 1,
			"versionNonce": 1889640406,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "g9SDipsu"
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "g9SDipsu",
			"type": "text",
			"x": 3565,
			"y": 191.0,
			"width": 488.8,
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
			"index": "b11",
			"roundness": null,
			"seed": 1515247817,
			"version": 1,
			"versionNonce": 472592597,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "ô 0–4: equals, hashCode, toString… (của Object)",
			"rawText": "ô 0–4: equals, hashCode, toString… (của Object)",
			"originalText": "ô 0–4: equals, hashCode, toString… (của Object)",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "B9EAGvgL",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "JnSKBu09",
			"type": "rectangle",
			"x": 3560,
			"y": 228,
			"width": 800,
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
			"index": "b12",
			"roundness": {
				"type": 3
			},
			"seed": 985376836,
			"version": 1,
			"versionNonce": 1751537644,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "Sez6YgXg"
				},
				{
					"id": "3wq12Q14",
					"type": "arrow"
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "Sez6YgXg",
			"type": "text",
			"x": 3565,
			"y": 240.0,
			"width": 540.8000000000001,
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
			"index": "b13",
			"roundness": null,
			"seed": 1268602017,
			"version": 1,
			"versionNonce": 648321700,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "ô 5: feed(Animal) → SeniorKeeper.feed(Animal)   ◄ A1",
			"rawText": "ô 5: feed(Animal) → SeniorKeeper.feed(Animal)   ◄ A1",
			"originalText": "ô 5: feed(Animal) → SeniorKeeper.feed(Animal)   ◄ A1",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "JnSKBu09",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "ZxCAoIx7",
			"type": "rectangle",
			"x": 3560,
			"y": 277,
			"width": 800,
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
			"index": "b14",
			"roundness": {
				"type": 3
			},
			"seed": 1643537837,
			"version": 1,
			"versionNonce": 1499360827,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "WGdDeXad"
				},
				{
					"id": "b6a2oPU4",
					"type": "arrow"
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "WGdDeXad",
			"type": "text",
			"x": 3565,
			"y": 289.0,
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
			"index": "b15",
			"roundness": null,
			"seed": 1163069243,
			"version": 1,
			"versionNonce": 1443005111,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "ô 6: feed(Dog) → Keeper.feed(Dog)   ◄ A2 A3",
			"rawText": "ô 6: feed(Dog) → Keeper.feed(Dog)   ◄ A2 A3",
			"originalText": "ô 6: feed(Dog) → Keeper.feed(Dog)   ◄ A2 A3",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "ZxCAoIx7",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "X2yDwbB6",
			"type": "rectangle",
			"x": 3560,
			"y": 326,
			"width": 800,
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
			"index": "b16",
			"roundness": {
				"type": 3
			},
			"seed": 495589378,
			"version": 1,
			"versionNonce": 2122142895,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "hPbnQvCx"
				},
				{
					"id": "kcHZGr3D",
					"type": "arrow"
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "hPbnQvCx",
			"type": "text",
			"x": 3565,
			"y": 338.0,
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
			"index": "b17",
			"roundness": null,
			"seed": 463511110,
			"version": 1,
			"versionNonce": 1330787620,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "ô 7: feed(Object) → SeniorKeeper.feed(Object)",
			"rawText": "ô 7: feed(Object) → SeniorKeeper.feed(Object)",
			"originalText": "ô 7: feed(Object) → SeniorKeeper.feed(Object)",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "X2yDwbB6",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "3Kge6zpL",
			"type": "rectangle",
			"x": 3560,
			"y": 375,
			"width": 800,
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
			"index": "b18",
			"roundness": {
				"type": 3
			},
			"seed": 933821357,
			"version": 1,
			"versionNonce": 1473751763,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "GOxVKNOQ"
				},
				{
					"id": "mRIerUQm",
					"type": "arrow"
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "GOxVKNOQ",
			"type": "text",
			"x": 3565,
			"y": 387.0,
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
			"index": "b19",
			"roundness": null,
			"seed": 853347917,
			"version": 1,
			"versionNonce": 1378011108,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "super ──► Klass Keeper (không dùng khi gọi)",
			"rawText": "super ──► Klass Keeper (không dùng khi gọi)",
			"originalText": "super ──► Klass Keeper (không dùng khi gọi)",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "3Kge6zpL",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "18uLWiSW",
			"type": "rectangle",
			"x": 3560,
			"y": 490,
			"width": 800,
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
			"index": "b1A",
			"roundness": {
				"type": 3
			},
			"seed": 1585464994,
			"version": 1,
			"versionNonce": 656685340,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "dgu8y5FB"
				},
				{
					"id": "mRIerUQm",
					"type": "arrow"
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "dgu8y5FB",
			"type": "text",
			"x": 3878.88,
			"y": 503.25,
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
			"index": "b1B",
			"roundness": null,
			"seed": 1917501518,
			"version": 1,
			"versionNonce": 1769327924,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Klass Keeper",
			"rawText": "Klass Keeper",
			"originalText": "Klass Keeper",
			"fontSize": 26,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "18uLWiSW",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "ihiEztn5",
			"type": "rectangle",
			"x": 3560,
			"y": 549,
			"width": 800,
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
			"index": "b1C",
			"roundness": {
				"type": 3
			},
			"seed": 479377800,
			"version": 1,
			"versionNonce": 2112893452,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "hVmbnocP"
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "hVmbnocP",
			"type": "text",
			"x": 3565,
			"y": 561.0,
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
			"index": "b1D",
			"roundness": null,
			"seed": 182347085,
			"version": 1,
			"versionNonce": 2065795487,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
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
			"containerId": "ihiEztn5",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "VuVSu1ZC",
			"type": "rectangle",
			"x": 3560,
			"y": 598,
			"width": 800,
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
					"id": "LOMZSqGZ",
					"type": "arrow"
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "iav182kA",
			"type": "text",
			"x": 3565,
			"y": 610.0,
			"width": 405.6,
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
			"index": "b1F",
			"roundness": null,
			"seed": 1126975381,
			"version": 1,
			"versionNonce": 1711542250,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "ô 5: feed(Animal) → Keeper.feed(Animal)",
			"rawText": "ô 5: feed(Animal) → Keeper.feed(Animal)",
			"originalText": "ô 5: feed(Animal) → Keeper.feed(Animal)",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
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
			"x": 3560,
			"y": 647,
			"width": 800,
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
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "dU0VS8NH",
			"type": "text",
			"x": 3565,
			"y": 659.0,
			"width": 343.2,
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
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "ô 6: feed(Dog) → Keeper.feed(Dog)",
			"rawText": "ô 6: feed(Dog) → Keeper.feed(Dog)",
			"originalText": "ô 6: feed(Dog) → Keeper.feed(Dog)",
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
			"type": "arrow",
			"x": 3480,
			"y": 382.5,
			"width": 80,
			"height": 233.0,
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
			"index": "b1I",
			"roundness": {
				"type": 2
			},
			"seed": 384759397,
			"version": 1,
			"versionNonce": 1723859138,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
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
					-233.0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "HPq0SFK3",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "OVf8o7vc",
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
			"id": "mRIerUQm",
			"type": "arrow",
			"x": 3960.0,
			"y": 424,
			"width": 0,
			"height": 66,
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
			"index": "b1J",
			"roundness": {
				"type": 2
			},
			"seed": 1710039629,
			"version": 1,
			"versionNonce": 342189044,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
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
					66
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "3Kge6zpL",
				"mode": "orbit",
				"fixedPoint": [
					0.5,
					1
				]
			},
			"endBinding": {
				"elementId": "18uLWiSW",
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
			"id": "Mvj2migV",
			"type": "rectangle",
			"x": 4460,
			"y": -70,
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
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "AuARXimF",
			"type": "text",
			"x": 4534.12,
			"y": -54.0,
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
			"index": "b1L",
			"roundness": null,
			"seed": 415738963,
			"version": 1,
			"versionNonce": 1262673575,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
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
			"containerId": "Mvj2migV",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "83tOIla4",
			"type": "rectangle",
			"x": 4460,
			"y": 232,
			"width": 480,
			"height": 41.0,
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
			"index": "b1M",
			"roundness": {
				"type": 3
			},
			"seed": 1202634259,
			"version": 1,
			"versionNonce": 205354820,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "ZfWclZxs"
				},
				{
					"id": "3wq12Q14",
					"type": "arrow"
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "ZfWclZxs",
			"type": "text",
			"x": 4544.0,
			"y": 240.0,
			"width": 312.0,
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
			"index": "b1N",
			"roundness": null,
			"seed": 575334066,
			"version": 1,
			"versionNonce": 1353029342,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "A1 → SeniorKeeper.feed(Animal)",
			"rawText": "A1 → SeniorKeeper.feed(Animal)",
			"originalText": "A1 → SeniorKeeper.feed(Animal)",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "83tOIla4",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "tt0awIjL",
			"type": "rectangle",
			"x": 4460,
			"y": 281,
			"width": 480,
			"height": 41.0,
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
			"index": "b1O",
			"roundness": {
				"type": 3
			},
			"seed": 1799401491,
			"version": 1,
			"versionNonce": 1055307386,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "Ws14TDlP"
				},
				{
					"id": "b6a2oPU4",
					"type": "arrow"
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "Ws14TDlP",
			"type": "text",
			"x": 4575.2,
			"y": 289.0,
			"width": 249.60000000000002,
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
			"index": "b1P",
			"roundness": null,
			"seed": 1734788415,
			"version": 1,
			"versionNonce": 1835277626,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "A2 A3 → Keeper.feed(Dog)",
			"rawText": "A2 A3 → Keeper.feed(Dog)",
			"originalText": "A2 A3 → Keeper.feed(Dog)",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "tt0awIjL",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "3AIyOFc0",
			"type": "rectangle",
			"x": 4460,
			"y": 330,
			"width": 480,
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
			"index": "b1Q",
			"roundness": {
				"type": 3
			},
			"seed": 505971255,
			"version": 1,
			"versionNonce": 626755981,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "5L6Mw2mC"
				},
				{
					"id": "kcHZGr3D",
					"type": "arrow"
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "5L6Mw2mC",
			"type": "text",
			"x": 4502.4,
			"y": 338.0,
			"width": 395.2,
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
			"seed": 1649356553,
			"version": 1,
			"versionNonce": 875801875,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "SeniorKeeper.feed(Object) (không chạy)",
			"rawText": "SeniorKeeper.feed(Object) (không chạy)",
			"originalText": "SeniorKeeper.feed(Object) (không chạy)",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "3AIyOFc0",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "qBWo5nwy",
			"type": "rectangle",
			"x": 4460,
			"y": 602,
			"width": 480,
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
			"index": "b1S",
			"roundness": {
				"type": 3
			},
			"seed": 1713435277,
			"version": 1,
			"versionNonce": 1036272267,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "Y7qicohk"
				},
				{
					"id": "LOMZSqGZ",
					"type": "arrow"
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "Y7qicohk",
			"type": "text",
			"x": 4533.6,
			"y": 610.0,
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
			"index": "b1T",
			"roundness": null,
			"seed": 785601492,
			"version": 1,
			"versionNonce": 892969772,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Keeper.feed(Animal) (không chạy)",
			"rawText": "Keeper.feed(Animal) (không chạy)",
			"originalText": "Keeper.feed(Animal) (không chạy)",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "qBWo5nwy",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "3wq12Q14",
			"type": "arrow",
			"x": 4360,
			"y": 252.5,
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
			"seed": 866718072,
			"version": 1,
			"versionNonce": 228519382,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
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
				"elementId": "JnSKBu09",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "83tOIla4",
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
			"id": "b6a2oPU4",
			"type": "arrow",
			"x": 4360,
			"y": 301.5,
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
			"index": "b1V",
			"roundness": {
				"type": 2
			},
			"seed": 1661935532,
			"version": 1,
			"versionNonce": 1561730082,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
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
				"elementId": "ZxCAoIx7",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "tt0awIjL",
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
			"id": "kcHZGr3D",
			"type": "arrow",
			"x": 4360,
			"y": 350.5,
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
			"seed": 914134162,
			"version": 1,
			"versionNonce": 2002105785,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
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
				"elementId": "X2yDwbB6",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "3AIyOFc0",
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
			"id": "LOMZSqGZ",
			"type": "arrow",
			"x": 4360,
			"y": 622.5,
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
			"index": "b1X",
			"roundness": {
				"type": 2
			},
			"seed": 1647365253,
			"version": 1,
			"versionNonce": 295528419,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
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
				"elementId": "VuVSu1ZC",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "qBWo5nwy",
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
			"id": "urNRUqD1",
			"type": "rectangle",
			"x": 0,
			"y": 810,
			"width": 1760,
			"height": 70,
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
			"index": "b1Y",
			"roundness": {
				"type": 3
			},
			"seed": 273307694,
			"version": 1,
			"versionNonce": 1375097618,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "yTlljDek"
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "yTlljDek",
			"type": "text",
			"x": 268.48,
			"y": 827.5,
			"width": 1223.04,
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
			"index": "b1Z",
			"roundness": null,
			"seed": 799303764,
			"version": 1,
			"versionNonce": 558941741,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "B. Bag / CountingBag (D.3) — this trong method lớp cha, super gọi thẳng, composition",
			"rawText": "B. Bag / CountingBag (D.3) — this trong method lớp cha, super gọi thẳng, composition",
			"originalText": "B. Bag / CountingBag (D.3) — this trong method lớp cha, super gọi thẳng, composition",
			"fontSize": 28,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "urNRUqD1",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "HnzMYUGm",
			"type": "rectangle",
			"x": 0,
			"y": 900,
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
			"index": "b1a",
			"roundness": {
				"type": 3
			},
			"seed": 972600094,
			"version": 1,
			"versionNonce": 343293224,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "XX2D4Fk2"
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "XX2D4Fk2",
			"type": "text",
			"x": 5,
			"y": 912.0,
			"width": 644.8000000000001,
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
			"index": "b1b",
			"roundness": null,
			"seed": 1814275422,
			"version": 1,
			"versionNonce": 1528265549,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "import java.util.*;\n\nclass Lab {\n    void main() {\n        var bag = new CountingBag();\n        bag.addAll(List.of(\"a\", \"b\", \"c\"));   // (B1)\n        System.out.println(bag.added);        // 6\n    }\n}\n\nclass Bag {                       // thư viện bag.jar, bản 1.0\n    private final List<String> items = new ArrayList<>();\n    public void addAll(Collection<String> xs) {\n        for (String x : xs) add(x);   // (B3) this.add(x)\n    }\n    public void add(String x) { items.add(x); }\n}\n\nclass CountingBag extends Bag {\n    int added;\n    @Override public void addAll(Collection<String> xs) {\n        added += xs.size(); super.addAll(xs);   // (B2)\n    }\n    @Override public void add(String x) {\n        added++; super.add(x);                  // (B4)\n    }\n}",
			"rawText": "import java.util.*;\n\nclass Lab {\n    void main() {\n        var bag = new CountingBag();\n        bag.addAll(List.of(\"a\", \"b\", \"c\"));   // (B1)\n        System.out.println(bag.added);        // 6\n    }\n}\n\nclass Bag {                       // thư viện bag.jar, bản 1.0\n    private final List<String> items = new ArrayList<>();\n    public void addAll(Collection<String> xs) {\n        for (String x : xs) add(x);   // (B3) this.add(x)\n    }\n    public void add(String x) { items.add(x); }\n}\n\nclass CountingBag extends Bag {\n    int added;\n    @Override public void addAll(Collection<String> xs) {\n        added += xs.size(); super.addAll(xs);   // (B2)\n    }\n    @Override public void add(String x) {\n        added++; super.add(x);                  // (B4)\n    }\n}",
			"originalText": "import java.util.*;\n\nclass Lab {\n    void main() {\n        var bag = new CountingBag();\n        bag.addAll(List.of(\"a\", \"b\", \"c\"));   // (B1)\n        System.out.println(bag.added);        // 6\n    }\n}\n\nclass Bag {                       // thư viện bag.jar, bản 1.0\n    private final List<String> items = new ArrayList<>();\n    public void addAll(Collection<String> xs) {\n        for (String x : xs) add(x);   // (B3) this.add(x)\n    }\n    public void add(String x) { items.add(x); }\n}\n\nclass CountingBag extends Bag {\n    int added;\n    @Override public void addAll(Collection<String> xs) {\n        added += xs.size(); super.addAll(xs);   // (B2)\n    }\n    @Override public void add(String x) {\n        added++; super.add(x);                  // (B4)\n    }\n}",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "HnzMYUGm",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "d4sIz7Ek",
			"type": "rectangle",
			"x": 0,
			"y": 1620,
			"width": 780,
			"height": 274.0,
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
			"index": "b1c",
			"roundness": {
				"type": 3
			},
			"seed": 451997233,
			"version": 1,
			"versionNonce": 1602068031,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "blbEMnfm"
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "blbEMnfm",
			"type": "text",
			"x": 5,
			"y": 1632.0,
			"width": 644.8000000000001,
			"height": 250.0,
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
			"roundness": null,
			"seed": 1911447745,
			"version": 1,
			"versionNonce": 1620973760,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "// composition: không kế thừa Bag\nclass CountingBag {\n    private final Bag inner = new Bag();   // object Bag riêng\n    int added;\n    public void addAll(Collection<String> xs) {\n        added += xs.size(); inner.addAll(xs);   // (B5)\n    }\n    public void add(String x) { added++; inner.add(x); }\n}\n// trong Bag.addAll: this.add(x), this = inner   // (B6)",
			"rawText": "// composition: không kế thừa Bag\nclass CountingBag {\n    private final Bag inner = new Bag();   // object Bag riêng\n    int added;\n    public void addAll(Collection<String> xs) {\n        added += xs.size(); inner.addAll(xs);   // (B5)\n    }\n    public void add(String x) { added++; inner.add(x); }\n}\n// trong Bag.addAll: this.add(x), this = inner   // (B6)",
			"originalText": "// composition: không kế thừa Bag\nclass CountingBag {\n    private final Bag inner = new Bag();   // object Bag riêng\n    int added;\n    public void addAll(Collection<String> xs) {\n        added += xs.size(); inner.addAll(xs);   // (B5)\n    }\n    public void add(String x) { added++; inner.add(x); }\n}\n// trong Bag.addAll: this.add(x), this = inner   // (B6)",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "d4sIz7Ek",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "yq8HQkLd",
			"type": "rectangle",
			"x": 870,
			"y": 1010,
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
			"index": "b1e",
			"roundness": {
				"type": 3
			},
			"seed": 1664598823,
			"version": 1,
			"versionNonce": 294764096,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "fT7oBwOm"
				},
				{
					"id": "54xk2Vji",
					"type": "arrow"
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "fT7oBwOm",
			"type": "text",
			"x": 875,
			"y": 1026.0,
			"width": 549.12,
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
			"index": "b1f",
			"roundness": null,
			"seed": 1886438007,
			"version": 1,
			"versionNonce": 1183415840,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "(B1) bag.addAll(xs)\nbag: CountingBag → CountingBag.addAll (override)\n→ chốt gọi virtual",
			"rawText": "(B1) bag.addAll(xs)\nbag: CountingBag → CountingBag.addAll (override)\n→ chốt gọi virtual",
			"originalText": "(B1) bag.addAll(xs)\nbag: CountingBag → CountingBag.addAll (override)\n→ chốt gọi virtual",
			"fontSize": 22,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "yq8HQkLd",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "E00ydbYh",
			"type": "rectangle",
			"x": 870,
			"y": 1160,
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
			"index": "b1g",
			"roundness": {
				"type": 3
			},
			"seed": 1570703203,
			"version": 1,
			"versionNonce": 222620427,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "RbKwbFz4"
				},
				{
					"id": "O9VfdI8W",
					"type": "arrow"
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "RbKwbFz4",
			"type": "text",
			"x": 875,
			"y": 1176.0,
			"width": 686.4,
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
			"index": "b1h",
			"roundness": null,
			"seed": 1342772544,
			"version": 1,
			"versionNonce": 191601769,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "(B3) add(x) trong Bag.addAll = this.add(x)\nthis: Bag (compile 1 lần trong bag.jar, chưa có CountingBag)\n→ chốt gọi virtual Bag.add",
			"rawText": "(B3) add(x) trong Bag.addAll = this.add(x)\nthis: Bag (compile 1 lần trong bag.jar, chưa có CountingBag)\n→ chốt gọi virtual Bag.add",
			"originalText": "(B3) add(x) trong Bag.addAll = this.add(x)\nthis: Bag (compile 1 lần trong bag.jar, chưa có CountingBag)\n→ chốt gọi virtual Bag.add",
			"fontSize": 22,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "E00ydbYh",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "qOuJSTl9",
			"type": "rectangle",
			"x": 870,
			"y": 1310,
			"width": 860,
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
			"index": "b1i",
			"roundness": {
				"type": 3
			},
			"seed": 376214715,
			"version": 1,
			"versionNonce": 1113353377,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "FUAxWG0m"
				},
				{
					"id": "5sUzCp2Y",
					"type": "arrow"
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "FUAxWG0m",
			"type": "text",
			"x": 875,
			"y": 1326.0,
			"width": 457.6,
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
			"index": "b1j",
			"roundness": null,
			"seed": 192156411,
			"version": 1,
			"versionNonce": 2048428913,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "(B5) inner.addAll(xs) — composition\ninner: Bag → chốt gọi virtual Bag.addAll",
			"rawText": "(B5) inner.addAll(xs) — composition\ninner: Bag → chốt gọi virtual Bag.addAll",
			"originalText": "(B5) inner.addAll(xs) — composition\ninner: Bag → chốt gọi virtual Bag.addAll",
			"fontSize": 22,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "qOuJSTl9",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "aeT6BKYg",
			"type": "rectangle",
			"x": 870,
			"y": 1430,
			"width": 860,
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
			"index": "b1k",
			"roundness": {
				"type": 3
			},
			"seed": 1708773735,
			"version": 1,
			"versionNonce": 1671165316,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "2jMMcilg"
				},
				{
					"id": "tWwBOqul",
					"type": "arrow"
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "2jMMcilg",
			"type": "text",
			"x": 875,
			"y": 1446.0,
			"width": 457.6,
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
			"index": "b1l",
			"roundness": null,
			"seed": 1214184215,
			"version": 1,
			"versionNonce": 373091747,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "(B6) chính lời gọi B3, không compile lại\nthis: Bag → vẫn \"gọi virtual Bag.add\"",
			"rawText": "(B6) chính lời gọi B3, không compile lại\nthis: Bag → vẫn \"gọi virtual Bag.add\"",
			"originalText": "(B6) chính lời gọi B3, không compile lại\nthis: Bag → vẫn \"gọi virtual Bag.add\"",
			"fontSize": 22,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "aeT6BKYg",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "twRPEPR5",
			"type": "rectangle",
			"x": 870,
			"y": 1550,
			"width": 860,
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
			"index": "b1m",
			"roundness": {
				"type": 3
			},
			"seed": 1244511375,
			"version": 1,
			"versionNonce": 1164746935,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "8q0g5Q1y"
				},
				{
					"id": "7cOiM3Uz",
					"type": "arrow"
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "8q0g5Q1y",
			"type": "text",
			"x": 875,
			"y": 1566.0,
			"width": 526.24,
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
			"index": "b1n",
			"roundness": null,
			"seed": 1085077159,
			"version": 1,
			"versionNonce": 182224252,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "(B2) super.addAll(xs) trong CountingBag.addAll\n→ chốt đúng Bag.addAll, gọi thẳng",
			"rawText": "(B2) super.addAll(xs) trong CountingBag.addAll\n→ chốt đúng Bag.addAll, gọi thẳng",
			"originalText": "(B2) super.addAll(xs) trong CountingBag.addAll\n→ chốt đúng Bag.addAll, gọi thẳng",
			"fontSize": 22,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "twRPEPR5",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "VTwc3Pyr",
			"type": "rectangle",
			"x": 870,
			"y": 1670,
			"width": 860,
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
			"index": "b1o",
			"roundness": {
				"type": 3
			},
			"seed": 564671646,
			"version": 1,
			"versionNonce": 1460867056,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "LyFo6pkI"
				},
				{
					"id": "XW1KgXXf",
					"type": "arrow"
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "LyFo6pkI",
			"type": "text",
			"x": 875,
			"y": 1686.0,
			"width": 446.16,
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
			"index": "b1p",
			"roundness": null,
			"seed": 1711807758,
			"version": 1,
			"versionNonce": 313835238,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "(B4) super.add(x) trong CountingBag.add\n→ chốt đúng Bag.add, gọi thẳng",
			"rawText": "(B4) super.add(x) trong CountingBag.add\n→ chốt đúng Bag.add, gọi thẳng",
			"originalText": "(B4) super.add(x) trong CountingBag.add\n→ chốt đúng Bag.add, gọi thẳng",
			"fontSize": 22,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "VTwc3Pyr",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "bRhcv5qz",
			"type": "rectangle",
			"x": 1840,
			"y": 915,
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
			"index": "b1q",
			"roundness": {
				"type": 3
			},
			"seed": 1497154965,
			"version": 1,
			"versionNonce": 774101955,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "xxxgOEPv"
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "xxxgOEPv",
			"type": "text",
			"x": 1881.28,
			"y": 931.0,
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
			"index": "b1r",
			"roundness": null,
			"seed": 450446493,
			"version": 1,
			"versionNonce": 2024940084,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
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
			"containerId": "bRhcv5qz",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "2VIKQoj2",
			"type": "rectangle",
			"x": 1840,
			"y": 1026.25,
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
			"index": "b1s",
			"roundness": {
				"type": 3
			},
			"seed": 537535451,
			"version": 1,
			"versionNonce": 272762124,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "8vKyMFC8"
				},
				{
					"id": "54xk2Vji",
					"type": "arrow"
				},
				{
					"id": "7hM1V8w8",
					"type": "arrow"
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "8vKyMFC8",
			"type": "text",
			"x": 1845,
			"y": 1042.25,
			"width": 280.8,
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
			"index": "b1t",
			"roundness": null,
			"seed": 1223011417,
			"version": 1,
			"versionNonce": 1819193102,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "B1 (Lab.class): gọi virtual\nCountingBag.addAll",
			"rawText": "B1 (Lab.class): gọi virtual\nCountingBag.addAll",
			"originalText": "B1 (Lab.class): gọi virtual\nCountingBag.addAll",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "2VIKQoj2",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "54xk2Vji",
			"type": "arrow",
			"x": 1730,
			"y": 1067.25,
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
			"index": "b1u",
			"roundness": {
				"type": 2
			},
			"seed": 1280020365,
			"version": 1,
			"versionNonce": 1392747021,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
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
				"elementId": "yq8HQkLd",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "2VIKQoj2",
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
			"id": "r8lioy6e",
			"type": "rectangle",
			"x": 1840,
			"y": 1176.25,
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
			"index": "b1v",
			"roundness": {
				"type": 3
			},
			"seed": 1830910181,
			"version": 1,
			"versionNonce": 600592410,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "q2Yhnxy6"
				},
				{
					"id": "O9VfdI8W",
					"type": "arrow"
				},
				{
					"id": "VX55u9sK",
					"type": "arrow"
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "q2Yhnxy6",
			"type": "text",
			"x": 1845,
			"y": 1192.25,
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
			"index": "b1w",
			"roundness": null,
			"seed": 1835552827,
			"version": 1,
			"versionNonce": 57987363,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "B3 (Bag.class, bag.jar):\ngọi virtual Bag.add",
			"rawText": "B3 (Bag.class, bag.jar):\ngọi virtual Bag.add",
			"originalText": "B3 (Bag.class, bag.jar):\ngọi virtual Bag.add",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "r8lioy6e",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "O9VfdI8W",
			"type": "arrow",
			"x": 1730,
			"y": 1217.25,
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
			"index": "b1x",
			"roundness": {
				"type": 2
			},
			"seed": 1221650780,
			"version": 1,
			"versionNonce": 781531925,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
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
				"elementId": "E00ydbYh",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "r8lioy6e",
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
			"id": "kFjmxQZb",
			"type": "rectangle",
			"x": 1840,
			"y": 1312.5,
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
			"index": "b1y",
			"roundness": {
				"type": 3
			},
			"seed": 853814328,
			"version": 1,
			"versionNonce": 1716990363,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "yjZmBu4b"
				},
				{
					"id": "5sUzCp2Y",
					"type": "arrow"
				},
				{
					"id": "5IzH2RE5",
					"type": "arrow"
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "yjZmBu4b",
			"type": "text",
			"x": 1845,
			"y": 1328.5,
			"width": 280.8,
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
			"index": "b1z",
			"roundness": null,
			"seed": 677013204,
			"version": 1,
			"versionNonce": 1526622502,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "B5 (Lab.class): gọi virtual\nBag.addAll",
			"rawText": "B5 (Lab.class): gọi virtual\nBag.addAll",
			"originalText": "B5 (Lab.class): gọi virtual\nBag.addAll",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "kFjmxQZb",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "5sUzCp2Y",
			"type": "arrow",
			"x": 1730,
			"y": 1353.5,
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
			"index": "b20",
			"roundness": {
				"type": 2
			},
			"seed": 1964361279,
			"version": 1,
			"versionNonce": 1235234782,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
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
				"elementId": "qOuJSTl9",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "kFjmxQZb",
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
			"id": "R6Mkyx8a",
			"type": "rectangle",
			"x": 1840,
			"y": 1432.5,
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
			"index": "b21",
			"roundness": {
				"type": 3
			},
			"seed": 494185484,
			"version": 1,
			"versionNonce": 500645877,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "rIKrPs5c"
				},
				{
					"id": "tWwBOqul",
					"type": "arrow"
				},
				{
					"id": "9u0eohel",
					"type": "arrow"
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "rIKrPs5c",
			"type": "text",
			"x": 1845,
			"y": 1448.5,
			"width": 176.8,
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
			"index": "b22",
			"roundness": null,
			"seed": 1616119314,
			"version": 1,
			"versionNonce": 851508030,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "B6 = B3: cùng chỗ\ntrong Bag.class",
			"rawText": "B6 = B3: cùng chỗ\ntrong Bag.class",
			"originalText": "B6 = B3: cùng chỗ\ntrong Bag.class",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "R6Mkyx8a",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "tWwBOqul",
			"type": "arrow",
			"x": 1730,
			"y": 1473.5,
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
			"index": "b23",
			"roundness": {
				"type": 2
			},
			"seed": 1087765280,
			"version": 1,
			"versionNonce": 659025199,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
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
				"elementId": "aeT6BKYg",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "R6Mkyx8a",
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
			"id": "Pcq7PoOZ",
			"type": "rectangle",
			"x": 1840,
			"y": 1552.5,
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
			"index": "b24",
			"roundness": {
				"type": 3
			},
			"seed": 240382237,
			"version": 1,
			"versionNonce": 1082721040,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "llX2ihR6"
				},
				{
					"id": "7cOiM3Uz",
					"type": "arrow"
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "llX2ihR6",
			"type": "text",
			"x": 1845,
			"y": 1568.5,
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
			"index": "b25",
			"roundness": null,
			"seed": 617223327,
			"version": 1,
			"versionNonce": 893002295,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "B2 (Lab.class): gọi thẳng\nBag.addAll (super)",
			"rawText": "B2 (Lab.class): gọi thẳng\nBag.addAll (super)",
			"originalText": "B2 (Lab.class): gọi thẳng\nBag.addAll (super)",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "Pcq7PoOZ",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "7cOiM3Uz",
			"type": "arrow",
			"x": 1730,
			"y": 1593.5,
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
			"index": "b26",
			"roundness": {
				"type": 2
			},
			"seed": 13038474,
			"version": 1,
			"versionNonce": 478483122,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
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
				"elementId": "twRPEPR5",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "Pcq7PoOZ",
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
			"id": "AIXxGgIB",
			"type": "rectangle",
			"x": 1840,
			"y": 1672.5,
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
			"index": "b27",
			"roundness": {
				"type": 3
			},
			"seed": 231120372,
			"version": 1,
			"versionNonce": 1662469948,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "uDUUJr5z"
				},
				{
					"id": "XW1KgXXf",
					"type": "arrow"
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "uDUUJr5z",
			"type": "text",
			"x": 1845,
			"y": 1688.5,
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
			"index": "b28",
			"roundness": null,
			"seed": 890857075,
			"version": 1,
			"versionNonce": 11792610,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "B4 (Lab.class): gọi thẳng\nBag.add (super)",
			"rawText": "B4 (Lab.class): gọi thẳng\nBag.add (super)",
			"originalText": "B4 (Lab.class): gọi thẳng\nBag.add (super)",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "AIXxGgIB",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "XW1KgXXf",
			"type": "arrow",
			"x": 1730,
			"y": 1713.5,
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
			"index": "b29",
			"roundness": {
				"type": 2
			},
			"seed": 1162384288,
			"version": 1,
			"versionNonce": 1757495774,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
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
				"elementId": "VTwc3Pyr",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "AIXxGgIB",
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
			"id": "xuyC7B8t",
			"type": "rectangle",
			"x": 2340,
			"y": 970,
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
			"index": "b2A",
			"roundness": {
				"type": 3
			},
			"seed": 1960002,
			"version": 1,
			"versionNonce": 797701032,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "stYuFwGf"
				},
				{
					"id": "7hM1V8w8",
					"type": "arrow"
				},
				{
					"id": "8Rsoi1TQ",
					"type": "arrow"
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "stYuFwGf",
			"type": "text",
			"x": 2345,
			"y": 986.0,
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
			"index": "b2B",
			"roundness": null,
			"seed": 1618970938,
			"version": 1,
			"versionNonce": 391831659,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "bag\nkhai báo: CountingBag",
			"rawText": "bag\nkhai báo: CountingBag",
			"originalText": "bag\nkhai báo: CountingBag",
			"fontSize": 22,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "xuyC7B8t",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "RsSmAXD7",
			"type": "rectangle",
			"x": 2340,
			"y": 1080,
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
			"index": "b2C",
			"roundness": {
				"type": 3
			},
			"seed": 2003237481,
			"version": 1,
			"versionNonce": 1938090033,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "7h0ggvtL"
				},
				{
					"id": "Efm9JUnC",
					"type": "arrow"
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "7h0ggvtL",
			"type": "text",
			"x": 2345,
			"y": 1096.0,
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
			"index": "b2D",
			"roundness": null,
			"seed": 1548895657,
			"version": 1,
			"versionNonce": 970476574,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "this trong CountingBag.addAll\nkhai báo: CountingBag",
			"rawText": "this trong CountingBag.addAll\nkhai báo: CountingBag",
			"originalText": "this trong CountingBag.addAll\nkhai báo: CountingBag",
			"fontSize": 22,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "RsSmAXD7",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "dQIEzdzp",
			"type": "rectangle",
			"x": 2340,
			"y": 1190,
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
			"index": "b2E",
			"roundness": {
				"type": 3
			},
			"seed": 140630040,
			"version": 1,
			"versionNonce": 207197185,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "6YhP6y6u"
				},
				{
					"id": "VX55u9sK",
					"type": "arrow"
				},
				{
					"id": "Rg9Rvna7",
					"type": "arrow"
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "6YhP6y6u",
			"type": "text",
			"x": 2345,
			"y": 1206.0,
			"width": 354.64,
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
			"index": "b2F",
			"roundness": null,
			"seed": 1677896958,
			"version": 1,
			"versionNonce": 1502437570,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "this trong Bag.addAll (kế thừa)\nkhai báo: Bag",
			"rawText": "this trong Bag.addAll (kế thừa)\nkhai báo: Bag",
			"originalText": "this trong Bag.addAll (kế thừa)\nkhai báo: Bag",
			"fontSize": 22,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "dQIEzdzp",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "zbI6zqw9",
			"type": "rectangle",
			"x": 2340,
			"y": 1420,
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
			"index": "b2G",
			"roundness": {
				"type": 3
			},
			"seed": 1298699062,
			"version": 1,
			"versionNonce": 1957289928,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "onQ4s8vF"
				},
				{
					"id": "5IzH2RE5",
					"type": "arrow"
				},
				{
					"id": "tzAnvxti",
					"type": "arrow"
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "onQ4s8vF",
			"type": "text",
			"x": 2345,
			"y": 1436.0,
			"width": 343.2,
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
			"index": "b2H",
			"roundness": null,
			"seed": 946219273,
			"version": 1,
			"versionNonce": 17786755,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "inner (field, bản composition)\nkhai báo: Bag",
			"rawText": "inner (field, bản composition)\nkhai báo: Bag",
			"originalText": "inner (field, bản composition)\nkhai báo: Bag",
			"fontSize": 22,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "zbI6zqw9",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "zjTZFihl",
			"type": "rectangle",
			"x": 2340,
			"y": 1530,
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
			"index": "b2I",
			"roundness": {
				"type": 3
			},
			"seed": 121828491,
			"version": 1,
			"versionNonce": 2125222915,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "gshZxQ5l"
				},
				{
					"id": "9u0eohel",
					"type": "arrow"
				},
				{
					"id": "w4dSIKWk",
					"type": "arrow"
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "gshZxQ5l",
			"type": "text",
			"x": 2345,
			"y": 1546.0,
			"width": 400.40000000000003,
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
			"index": "b2J",
			"roundness": null,
			"seed": 1700775809,
			"version": 1,
			"versionNonce": 1360591539,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "this trong Bag.addAll (composition)\nkhai báo: Bag",
			"rawText": "this trong Bag.addAll (composition)\nkhai báo: Bag",
			"originalText": "this trong Bag.addAll (composition)\nkhai báo: Bag",
			"fontSize": 22,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "zjTZFihl",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "7hM1V8w8",
			"type": "arrow",
			"x": 2220,
			"y": 1067.25,
			"width": 120,
			"height": 53.75,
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
			"index": "b2K",
			"roundness": {
				"type": 2
			},
			"seed": 2034380669,
			"version": 1,
			"versionNonce": 965222431,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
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
					-53.75
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "2VIKQoj2",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "xuyC7B8t",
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
			"id": "VX55u9sK",
			"type": "arrow",
			"x": 2220,
			"y": 1217.25,
			"width": 120,
			"height": 16.25,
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
			"index": "b2L",
			"roundness": {
				"type": 2
			},
			"seed": 1963354679,
			"version": 1,
			"versionNonce": 687075988,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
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
					16.25
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "r8lioy6e",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "dQIEzdzp",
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
			"id": "5IzH2RE5",
			"type": "arrow",
			"x": 2220,
			"y": 1353.5,
			"width": 120,
			"height": 110.0,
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
			"index": "b2M",
			"roundness": {
				"type": 2
			},
			"seed": 975331318,
			"version": 1,
			"versionNonce": 75306256,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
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
					110.0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "kFjmxQZb",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "zbI6zqw9",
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
			"id": "9u0eohel",
			"type": "arrow",
			"x": 2220,
			"y": 1473.5,
			"width": 120,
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
			"index": "b2N",
			"roundness": {
				"type": 2
			},
			"seed": 92183353,
			"version": 1,
			"versionNonce": 580524967,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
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
					100.0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "R6Mkyx8a",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "zjTZFihl",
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
			"id": "9nkvA0l3",
			"type": "rectangle",
			"x": 2900,
			"y": 1000,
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
			"index": "b2O",
			"roundness": {
				"type": 3
			},
			"seed": 388112941,
			"version": 1,
			"versionNonce": 1020682624,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "bHd08XUu"
				},
				{
					"id": "8Rsoi1TQ",
					"type": "arrow"
				},
				{
					"id": "Efm9JUnC",
					"type": "arrow"
				},
				{
					"id": "Rg9Rvna7",
					"type": "arrow"
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "bHd08XUu",
			"type": "text",
			"x": 2978.32,
			"y": 1013.25,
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
			"index": "b2P",
			"roundness": null,
			"seed": 504935852,
			"version": 1,
			"versionNonce": 595351543,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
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
			"containerId": "9nkvA0l3",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "z0Rzz3MP",
			"type": "rectangle",
			"x": 2900,
			"y": 1059,
			"width": 400,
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
			"index": "b2Q",
			"roundness": {
				"type": 3
			},
			"seed": 1855896193,
			"version": 1,
			"versionNonce": 331227373,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "ZaLZY2Mp"
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "ZaLZY2Mp",
			"type": "text",
			"x": 2905,
			"y": 1071.0,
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
			"index": "b2R",
			"roundness": null,
			"seed": 1880792106,
			"version": 1,
			"versionNonce": 2094302739,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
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
			"containerId": "z0Rzz3MP",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "tQfy1MIW",
			"type": "rectangle",
			"x": 2900,
			"y": 1108,
			"width": 400,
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
			"index": "b2S",
			"roundness": {
				"type": 3
			},
			"seed": 1773376525,
			"version": 1,
			"versionNonce": 937016707,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "vdB3oGDW"
				},
				{
					"id": "CO8hYiuh",
					"type": "arrow"
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "vdB3oGDW",
			"type": "text",
			"x": 2905,
			"y": 1120.0,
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
			"index": "b2T",
			"roundness": null,
			"seed": 369517917,
			"version": 1,
			"versionNonce": 1101544746,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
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
			"containerId": "tQfy1MIW",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "ZpjG5bS8",
			"type": "rectangle",
			"x": 2900,
			"y": 1157,
			"width": 400,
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
			"index": "b2U",
			"roundness": {
				"type": 3
			},
			"seed": 1856292203,
			"version": 1,
			"versionNonce": 1864015981,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "lYNZERsf"
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "lYNZERsf",
			"type": "text",
			"x": 2905,
			"y": 1169.0,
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
			"index": "b2V",
			"roundness": null,
			"seed": 2094747258,
			"version": 1,
			"versionNonce": 1438203462,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "items (field của Bag)",
			"rawText": "items (field của Bag)",
			"originalText": "items (field của Bag)",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "ZpjG5bS8",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "8B6AAOkK",
			"type": "rectangle",
			"x": 2900,
			"y": 1206,
			"width": 400,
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
			"index": "b2W",
			"roundness": {
				"type": 3
			},
			"seed": 417011557,
			"version": 1,
			"versionNonce": 381200531,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "Ar8pC4cG"
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "Ar8pC4cG",
			"type": "text",
			"x": 2905,
			"y": 1218.0,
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
			"index": "b2X",
			"roundness": null,
			"seed": 238560308,
			"version": 1,
			"versionNonce": 1262870877,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "added (field của CountingBag)",
			"rawText": "added (field của CountingBag)",
			"originalText": "added (field của CountingBag)",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "8B6AAOkK",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "8Rsoi1TQ",
			"type": "arrow",
			"x": 2820,
			"y": 1013.5,
			"width": 80,
			"height": 1.7000000000000455,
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
			"index": "b2Y",
			"roundness": {
				"type": 2
			},
			"seed": 1250463117,
			"version": 1,
			"versionNonce": 1391824242,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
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
					-1.7000000000000455
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "xuyC7B8t",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "9nkvA0l3",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.2
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "Efm9JUnC",
			"type": "arrow",
			"x": 2820,
			"y": 1123.5,
			"width": 80,
			"height": 94.0,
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
			"index": "b2Z",
			"roundness": {
				"type": 2
			},
			"seed": 273451589,
			"version": 1,
			"versionNonce": 191507408,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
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
					-94.0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "RsSmAXD7",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "9nkvA0l3",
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
			"id": "Rg9Rvna7",
			"type": "arrow",
			"x": 2820,
			"y": 1233.5,
			"width": 80,
			"height": 186.29999999999995,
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
			"index": "b2a",
			"roundness": {
				"type": 2
			},
			"seed": 814865242,
			"version": 1,
			"versionNonce": 574556222,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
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
					-186.29999999999995
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "dQIEzdzp",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "9nkvA0l3",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.8
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "pQHIxm3N",
			"type": "rectangle",
			"x": 2900,
			"y": 1430,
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
			"index": "b2b",
			"roundness": {
				"type": 3
			},
			"seed": 1402318250,
			"version": 1,
			"versionNonce": 1685546314,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "1nhgsqj1"
				},
				{
					"id": "tzAnvxti",
					"type": "arrow"
				},
				{
					"id": "w4dSIKWk",
					"type": "arrow"
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "1nhgsqj1",
			"type": "text",
			"x": 2978.32,
			"y": 1443.25,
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
			"index": "b2c",
			"roundness": null,
			"seed": 664606639,
			"version": 1,
			"versionNonce": 1548259874,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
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
			"containerId": "pQHIxm3N",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "ZFItL4uw",
			"type": "rectangle",
			"x": 2900,
			"y": 1489,
			"width": 400,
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
			"index": "b2d",
			"roundness": {
				"type": 3
			},
			"seed": 1040714086,
			"version": 1,
			"versionNonce": 782465916,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "MHbSUaoD"
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "MHbSUaoD",
			"type": "text",
			"x": 2905,
			"y": 1501.0,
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
			"index": "b2e",
			"roundness": null,
			"seed": 1114891673,
			"version": 1,
			"versionNonce": 853947801,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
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
			"containerId": "ZFItL4uw",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "GE4U3uCJ",
			"type": "rectangle",
			"x": 2900,
			"y": 1538,
			"width": 400,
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
			"index": "b2f",
			"roundness": {
				"type": 3
			},
			"seed": 1124639517,
			"version": 1,
			"versionNonce": 1714096777,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "rpatFYaB"
				},
				{
					"id": "efuWhsPl",
					"type": "arrow"
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "rpatFYaB",
			"type": "text",
			"x": 2905,
			"y": 1550.0,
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
			"index": "b2g",
			"roundness": null,
			"seed": 587237986,
			"version": 1,
			"versionNonce": 1857258978,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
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
			"containerId": "GE4U3uCJ",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "8BXOXhTi",
			"type": "rectangle",
			"x": 2900,
			"y": 1587,
			"width": 400,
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
			"index": "b2h",
			"roundness": {
				"type": 3
			},
			"seed": 1212215461,
			"version": 1,
			"versionNonce": 39774349,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "JtWMulv6"
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "JtWMulv6",
			"type": "text",
			"x": 2905,
			"y": 1599.0,
			"width": 52.0,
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
			"index": "b2i",
			"roundness": null,
			"seed": 890271575,
			"version": 1,
			"versionNonce": 213080005,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "items",
			"rawText": "items",
			"originalText": "items",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "8BXOXhTi",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "tzAnvxti",
			"type": "arrow",
			"x": 2820,
			"y": 1463.5,
			"width": 80,
			"height": 15.799999999999955,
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
			"seed": 740285583,
			"version": 1,
			"versionNonce": 1194560856,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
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
					-15.799999999999955
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "zbI6zqw9",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "pQHIxm3N",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.3
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "w4dSIKWk",
			"type": "arrow",
			"x": 2820,
			"y": 1573.5,
			"width": 80,
			"height": 102.20000000000005,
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
			"seed": 2112682306,
			"version": 1,
			"versionNonce": 1183379541,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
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
					-102.20000000000005
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "zjTZFihl",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "pQHIxm3N",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.7
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "EdytjrVs",
			"type": "rectangle",
			"x": 3360,
			"y": 960,
			"width": 840,
			"height": 680,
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
			"index": "b2l",
			"roundness": {
				"type": 3
			},
			"seed": 1834210822,
			"version": 1,
			"versionNonce": 1378259961,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "TcHPF38S",
			"type": "text",
			"x": 3376,
			"y": 970,
			"width": 488.8,
			"height": 25.0,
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
			"index": "b2m",
			"roundness": null,
			"seed": 1265954680,
			"version": 1,
			"versionNonce": 1202361532,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "JVM dựng khi nạp class · resolve tên → ô vtable",
			"rawText": "JVM dựng khi nạp class · resolve tên → ô vtable",
			"originalText": "JVM dựng khi nạp class · resolve tên → ô vtable",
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
			"id": "cfpNj20k",
			"type": "rectangle",
			"x": 3380,
			"y": 1010,
			"width": 800,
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
			"index": "b2n",
			"roundness": {
				"type": 3
			},
			"seed": 980919419,
			"version": 1,
			"versionNonce": 1758044791,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "Xgh9kbhV"
				},
				{
					"id": "CO8hYiuh",
					"type": "arrow"
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "Xgh9kbhV",
			"type": "text",
			"x": 3665.08,
			"y": 1023.25,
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
			"index": "b2o",
			"roundness": null,
			"seed": 1028312342,
			"version": 1,
			"versionNonce": 1487514979,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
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
			"containerId": "cfpNj20k",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "d4oydzmf",
			"type": "rectangle",
			"x": 3380,
			"y": 1069,
			"width": 800,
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
			"index": "b2p",
			"roundness": {
				"type": 3
			},
			"seed": 539028532,
			"version": 1,
			"versionNonce": 116862227,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "sL1nrbIK"
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "sL1nrbIK",
			"type": "text",
			"x": 3385,
			"y": 1081.0,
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
			"index": "b2q",
			"roundness": null,
			"seed": 2020927362,
			"version": 1,
			"versionNonce": 562702225,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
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
			"containerId": "d4oydzmf",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "pgvjxLkx",
			"type": "rectangle",
			"x": 3380,
			"y": 1118,
			"width": 800,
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
			"index": "b2r",
			"roundness": {
				"type": 3
			},
			"seed": 1753434306,
			"version": 1,
			"versionNonce": 1291934095,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "odLtGooY"
				},
				{
					"id": "24RUJBfH",
					"type": "arrow"
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "odLtGooY",
			"type": "text",
			"x": 3385,
			"y": 1130.0,
			"width": 405.6,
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
			"index": "b2s",
			"roundness": null,
			"seed": 2094415351,
			"version": 1,
			"versionNonce": 403532968,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "ô 5: addAll → CountingBag.addAll   ◄ B1",
			"rawText": "ô 5: addAll → CountingBag.addAll   ◄ B1",
			"originalText": "ô 5: addAll → CountingBag.addAll   ◄ B1",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "pgvjxLkx",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "ZM67r2OD",
			"type": "rectangle",
			"x": 3380,
			"y": 1167,
			"width": 800,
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
			"index": "b2t",
			"roundness": {
				"type": 3
			},
			"seed": 1661420857,
			"version": 1,
			"versionNonce": 2072625387,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "dvyTAhSq"
				},
				{
					"id": "cd4JmoDH",
					"type": "arrow"
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "dvyTAhSq",
			"type": "text",
			"x": 3385,
			"y": 1179.0,
			"width": 343.2,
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
			"index": "b2u",
			"roundness": null,
			"seed": 2005687224,
			"version": 1,
			"versionNonce": 1901247669,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "ô 6: add → CountingBag.add   ◄ B3",
			"rawText": "ô 6: add → CountingBag.add   ◄ B3",
			"originalText": "ô 6: add → CountingBag.add   ◄ B3",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "ZM67r2OD",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "xqFKUefl",
			"type": "rectangle",
			"x": 3380,
			"y": 1216,
			"width": 800,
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
			"index": "b2v",
			"roundness": {
				"type": 3
			},
			"seed": 1817916313,
			"version": 1,
			"versionNonce": 717242606,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "diTGMup6"
				},
				{
					"id": "IHGbCxjp",
					"type": "arrow"
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "diTGMup6",
			"type": "text",
			"x": 3385,
			"y": 1228.0,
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
			"index": "b2w",
			"roundness": null,
			"seed": 1197651960,
			"version": 1,
			"versionNonce": 2066322237,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "super ──► Klass Bag (không dùng khi gọi)",
			"rawText": "super ──► Klass Bag (không dùng khi gọi)",
			"originalText": "super ──► Klass Bag (không dùng khi gọi)",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "xqFKUefl",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "msjNekZl",
			"type": "rectangle",
			"x": 3380,
			"y": 1350,
			"width": 800,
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
			"index": "b2x",
			"roundness": {
				"type": 3
			},
			"seed": 1998729175,
			"version": 1,
			"versionNonce": 1496484735,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "uIYBVA0S"
				},
				{
					"id": "efuWhsPl",
					"type": "arrow"
				},
				{
					"id": "IHGbCxjp",
					"type": "arrow"
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "uIYBVA0S",
			"type": "text",
			"x": 3719.16,
			"y": 1363.25,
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
			"index": "b2y",
			"roundness": null,
			"seed": 1741943597,
			"version": 1,
			"versionNonce": 1858909100,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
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
			"containerId": "msjNekZl",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "Ahp5smNp",
			"type": "rectangle",
			"x": 3380,
			"y": 1409,
			"width": 800,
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
			"index": "b2z",
			"roundness": {
				"type": 3
			},
			"seed": 1949719439,
			"version": 1,
			"versionNonce": 1583927706,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "nTPNsQp8"
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "nTPNsQp8",
			"type": "text",
			"x": 3385,
			"y": 1421.0,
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
			"index": "b30",
			"roundness": null,
			"seed": 102521396,
			"version": 1,
			"versionNonce": 857744404,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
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
			"containerId": "Ahp5smNp",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "IPZty9rt",
			"type": "rectangle",
			"x": 3380,
			"y": 1458,
			"width": 800,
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
			"index": "b31",
			"roundness": {
				"type": 3
			},
			"seed": 445601721,
			"version": 1,
			"versionNonce": 1100540738,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "UbZrNYfh"
				},
				{
					"id": "M4IGEeDB",
					"type": "arrow"
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "UbZrNYfh",
			"type": "text",
			"x": 3385,
			"y": 1470.0,
			"width": 322.40000000000003,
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
			"index": "b32",
			"roundness": null,
			"seed": 314642808,
			"version": 1,
			"versionNonce": 243367428,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "ô 5: addAll → Bag.addAll   ◄ B5",
			"rawText": "ô 5: addAll → Bag.addAll   ◄ B5",
			"originalText": "ô 5: addAll → Bag.addAll   ◄ B5",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "IPZty9rt",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "4TFuoDlN",
			"type": "rectangle",
			"x": 3380,
			"y": 1507,
			"width": 800,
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
			"index": "b33",
			"roundness": {
				"type": 3
			},
			"seed": 2078298469,
			"version": 1,
			"versionNonce": 1905832974,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "zNZC0RdP"
				},
				{
					"id": "zqRVWXkE",
					"type": "arrow"
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "zNZC0RdP",
			"type": "text",
			"x": 3385,
			"y": 1519.0,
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
			"index": "b34",
			"roundness": null,
			"seed": 1435739086,
			"version": 1,
			"versionNonce": 24336968,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "ô 6: add → Bag.add   ◄ B6",
			"rawText": "ô 6: add → Bag.add   ◄ B6",
			"originalText": "ô 6: add → Bag.add   ◄ B6",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "4TFuoDlN",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "CO8hYiuh",
			"type": "arrow",
			"x": 3300,
			"y": 1132.5,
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
			"index": "b35",
			"roundness": {
				"type": 2
			},
			"seed": 1473174205,
			"version": 1,
			"versionNonce": 1352604473,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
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
				"elementId": "tQfy1MIW",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "cfpNj20k",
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
			"id": "efuWhsPl",
			"type": "arrow",
			"x": 3300,
			"y": 1562.5,
			"width": 80,
			"height": 183.0,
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
			"index": "b36",
			"roundness": {
				"type": 2
			},
			"seed": 954394631,
			"version": 1,
			"versionNonce": 928191963,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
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
					-183.0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "GE4U3uCJ",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "msjNekZl",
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
			"id": "IHGbCxjp",
			"type": "arrow",
			"x": 3780.0,
			"y": 1265,
			"width": 0,
			"height": 85,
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
			"index": "b37",
			"roundness": {
				"type": 2
			},
			"seed": 736619249,
			"version": 1,
			"versionNonce": 562713345,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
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
					85
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "xqFKUefl",
				"mode": "orbit",
				"fixedPoint": [
					0.5,
					1
				]
			},
			"endBinding": {
				"elementId": "msjNekZl",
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
			"id": "FbjoSLv9",
			"type": "rectangle",
			"x": 4280,
			"y": 910,
			"width": 560,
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
			"index": "b38",
			"roundness": {
				"type": 3
			},
			"seed": 167708070,
			"version": 1,
			"versionNonce": 1971081990,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "2oO0exEE"
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "2oO0exEE",
			"type": "text",
			"x": 4394.12,
			"y": 926.0,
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
			"index": "b39",
			"roundness": null,
			"seed": 141416409,
			"version": 1,
			"versionNonce": 386221003,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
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
			"containerId": "FbjoSLv9",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "8aZHLDVV",
			"type": "rectangle",
			"x": 4280,
			"y": 1030,
			"width": 560,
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
			"index": "b3A",
			"roundness": {
				"type": 3
			},
			"seed": 749590366,
			"version": 1,
			"versionNonce": 393436892,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "7fE1kNDU"
				},
				{
					"id": "24RUJBfH",
					"type": "arrow"
				},
				{
					"id": "4gavRN2g",
					"type": "arrow"
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "7fE1kNDU",
			"type": "text",
			"x": 4414.4,
			"y": 1046.0,
			"width": 291.2,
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
			"index": "b3B",
			"roundness": null,
			"seed": 634445304,
			"version": 1,
			"versionNonce": 931903031,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "B1 → CountingBag.addAll\nadded += 3; super.addAll(xs)",
			"rawText": "B1 → CountingBag.addAll\nadded += 3; super.addAll(xs)",
			"originalText": "B1 → CountingBag.addAll\nadded += 3; super.addAll(xs)",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "8aZHLDVV",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "DD3GK0fL",
			"type": "rectangle",
			"x": 4280,
			"y": 1170,
			"width": 560,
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
			"index": "b3C",
			"roundness": {
				"type": 3
			},
			"seed": 1754351724,
			"version": 1,
			"versionNonce": 1511945692,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "l6c4sEw9"
				},
				{
					"id": "M4IGEeDB",
					"type": "arrow"
				},
				{
					"id": "4gavRN2g",
					"type": "arrow"
				},
				{
					"id": "Ynuo4Qqi",
					"type": "arrow"
				},
				{
					"id": "pJA8fKJp",
					"type": "arrow"
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "l6c4sEw9",
			"type": "text",
			"x": 4466.4,
			"y": 1186.0,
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
			"index": "b3D",
			"roundness": null,
			"seed": 1956605610,
			"version": 1,
			"versionNonce": 1637580707,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "B2 B5 → Bag.addAll\nfor: this.add(x)",
			"rawText": "B2 B5 → Bag.addAll\nfor: this.add(x)",
			"originalText": "B2 B5 → Bag.addAll\nfor: this.add(x)",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "DD3GK0fL",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "IQkAvOKc",
			"type": "rectangle",
			"x": 4280,
			"y": 1310,
			"width": 560,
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
			"index": "b3E",
			"roundness": {
				"type": 3
			},
			"seed": 633169643,
			"version": 1,
			"versionNonce": 1695916480,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "JL36jWx6"
				},
				{
					"id": "cd4JmoDH",
					"type": "arrow"
				},
				{
					"id": "Ynuo4Qqi",
					"type": "arrow"
				},
				{
					"id": "HECcBdaN",
					"type": "arrow"
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "JL36jWx6",
			"type": "text",
			"x": 4450.8,
			"y": 1326.0,
			"width": 218.4,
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
			"index": "b3F",
			"roundness": null,
			"seed": 281895418,
			"version": 1,
			"versionNonce": 1933205239,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "B3 → CountingBag.add\nadded++; super.add(x)",
			"rawText": "B3 → CountingBag.add\nadded++; super.add(x)",
			"originalText": "B3 → CountingBag.add\nadded++; super.add(x)",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "IQkAvOKc",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "J3UPcSdp",
			"type": "rectangle",
			"x": 4280,
			"y": 1450,
			"width": 560,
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
			"index": "b3G",
			"roundness": {
				"type": 3
			},
			"seed": 192603448,
			"version": 1,
			"versionNonce": 1603247745,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "V9yP8BvS"
				},
				{
					"id": "zqRVWXkE",
					"type": "arrow"
				},
				{
					"id": "HECcBdaN",
					"type": "arrow"
				},
				{
					"id": "pJA8fKJp",
					"type": "arrow"
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "V9yP8BvS",
			"type": "text",
			"x": 4482.0,
			"y": 1466.0,
			"width": 156.0,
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
			"index": "b3H",
			"roundness": null,
			"seed": 1491355434,
			"version": 1,
			"versionNonce": 1704146936,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "B4 B6 → Bag.add\nitems.add(x)",
			"rawText": "B4 B6 → Bag.add\nitems.add(x)",
			"originalText": "B4 B6 → Bag.add\nitems.add(x)",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "J3UPcSdp",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "24RUJBfH",
			"type": "arrow",
			"x": 4180,
			"y": 1142.5,
			"width": 100,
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
			"index": "b3I",
			"roundness": {
				"type": 2
			},
			"seed": 1460650944,
			"version": 1,
			"versionNonce": 1899063288,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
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
					-71.5
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "pgvjxLkx",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "8aZHLDVV",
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
			"id": "cd4JmoDH",
			"type": "arrow",
			"x": 4180,
			"y": 1191.5,
			"width": 100,
			"height": 159.5,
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
			"index": "b3J",
			"roundness": {
				"type": 2
			},
			"seed": 1188546356,
			"version": 1,
			"versionNonce": 1712543843,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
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
					159.5
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "ZM67r2OD",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "IQkAvOKc",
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
			"id": "M4IGEeDB",
			"type": "arrow",
			"x": 4180,
			"y": 1482.5,
			"width": 100,
			"height": 271.5,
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
			"index": "b3K",
			"roundness": {
				"type": 2
			},
			"seed": 1904203453,
			"version": 1,
			"versionNonce": 939935274,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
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
					-271.5
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "IPZty9rt",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "DD3GK0fL",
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
			"id": "zqRVWXkE",
			"type": "arrow",
			"x": 4180,
			"y": 1531.5,
			"width": 100,
			"height": 40.5,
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
			"index": "b3L",
			"roundness": {
				"type": 2
			},
			"seed": 2144500895,
			"version": 1,
			"versionNonce": 2134560101,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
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
					-40.5
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "4TFuoDlN",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "J3UPcSdp",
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
			"id": "4gavRN2g",
			"type": "arrow",
			"x": 4560.0,
			"y": 1112.0,
			"width": 0,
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
			"index": "b3M",
			"roundness": {
				"type": 2
			},
			"seed": 552504144,
			"version": 1,
			"versionNonce": 40855206,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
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
					58.0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "8aZHLDVV",
				"mode": "orbit",
				"fixedPoint": [
					0.5,
					1
				]
			},
			"endBinding": {
				"elementId": "DD3GK0fL",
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
			"id": "PeiGaXf2",
			"type": "text",
			"x": 4570,
			"y": 1122,
			"width": 112.32000000000001,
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
			"index": "b3N",
			"roundness": null,
			"seed": 1373928595,
			"version": 1,
			"versionNonce": 1239489200,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "B2 gọi thẳng",
			"rawText": "B2 gọi thẳng",
			"originalText": "B2 gọi thẳng",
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
			"id": "Ynuo4Qqi",
			"type": "arrow",
			"x": 4560.0,
			"y": 1252.0,
			"width": 0,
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
			"index": "b3O",
			"roundness": {
				"type": 2
			},
			"seed": 1937811955,
			"version": 1,
			"versionNonce": 1699825910,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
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
					58.0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "DD3GK0fL",
				"mode": "orbit",
				"fixedPoint": [
					0.5,
					1
				]
			},
			"endBinding": {
				"elementId": "IQkAvOKc",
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
			"id": "CKii6WXf",
			"type": "text",
			"x": 4570,
			"y": 1262,
			"width": 159.12,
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
			"index": "b3P",
			"roundness": null,
			"seed": 1478781816,
			"version": 1,
			"versionNonce": 1635532414,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "B3 this.add → ô 6",
			"rawText": "B3 this.add → ô 6",
			"originalText": "B3 this.add → ô 6",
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
			"id": "HECcBdaN",
			"type": "arrow",
			"x": 4560.0,
			"y": 1392.0,
			"width": 0,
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
			"index": "b3Q",
			"roundness": {
				"type": 2
			},
			"seed": 752606200,
			"version": 1,
			"versionNonce": 1535984020,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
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
					58.0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "IQkAvOKc",
				"mode": "orbit",
				"fixedPoint": [
					0.5,
					1
				]
			},
			"endBinding": {
				"elementId": "J3UPcSdp",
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
			"id": "RSvbUMoR",
			"type": "text",
			"x": 4570,
			"y": 1402,
			"width": 112.32000000000001,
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
			"index": "b3R",
			"roundness": null,
			"seed": 545667009,
			"version": 1,
			"versionNonce": 132215193,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "B4 gọi thẳng",
			"rawText": "B4 gọi thẳng",
			"originalText": "B4 gọi thẳng",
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
			"id": "pJA8fKJp",
			"type": "arrow",
			"x": 4840,
			"y": 1211.0,
			"width": 60,
			"height": 280.0,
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
			"index": "b3S",
			"roundness": null,
			"seed": 171781901,
			"version": 1,
			"versionNonce": 496646932,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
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
					0.0
				],
				[
					60,
					280.0
				],
				[
					0,
					280.0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "DD3GK0fL",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5
				]
			},
			"endBinding": {
				"elementId": "J3UPcSdp",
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
			"id": "0wk0lMQs",
			"type": "text",
			"x": 4855,
			"y": 1310,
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
			"index": "b3T",
			"roundness": null,
			"seed": 2082009880,
			"version": 1,
			"versionNonce": 504717059,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "B6",
			"rawText": "B6",
			"originalText": "B6",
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
			"id": "rNhIm5bP",
			"type": "rectangle",
			"x": 4280,
			"y": 1600,
			"width": 700,
			"height": 82.0,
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
			"index": "b3U",
			"roundness": {
				"type": 3
			},
			"seed": 77904493,
			"version": 1,
			"versionNonce": 119815706,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "emQT9cA5"
				}
			],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "emQT9cA5",
			"type": "text",
			"x": 4285,
			"y": 1616.0,
			"width": 520.0,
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
			"index": "b3V",
			"roundness": null,
			"seed": 1576756338,
			"version": 1,
			"versionNonce": 47974263,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "bag.jar 1.1: addAll gọi items.addAll → mất bước B3\n→ CountingBag chỉ override add: added = 0",
			"rawText": "bag.jar 1.1: addAll gọi items.addAll → mất bước B3\n→ CountingBag chỉ override add: added = 0",
			"originalText": "bag.jar 1.1: addAll gọi items.addAll → mất bước B3\n→ CountingBag chỉ override add: added = 0",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "rNhIm5bP",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"baseFontSize": null
		},
		{
			"id": "VGjU6iPs",
			"type": "text",
			"x": 4280,
			"y": 1710,
			"width": 468.0,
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
			"index": "b3W",
			"roundness": null,
			"seed": 2046334658,
			"version": 1,
			"versionNonce": 344008387,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Kế thừa: added = 3 (B1) + 3 (B3 ×3) = 6\nComposition: added = 3 (B6 không về code đếm)",
			"rawText": "Kế thừa: added = 3 (B1) + 3 (B3 ×3) = 6\nComposition: added = 3 (B6 không về code đếm)",
			"originalText": "Kế thừa: added = 3 (B1) + 3 (B3 ×3) = 6\nComposition: added = 3 (B6 không về code đếm)",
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
			"id": "7x9IANjO",
			"type": "text",
			"x": 0,
			"y": 1980,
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
			"index": "b3X",
			"roundness": null,
			"seed": 169755441,
			"version": 1,
			"versionNonce": 1007583722,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1796808443272,
			"created": 1796808443272,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Nền vàng: lời gọi / biến (kiểu khai báo) · đỏ: chỗ javac, JVM dừng · xanh: object / Klass · trắng: ô trong đó · xám: code\n◄ X: ô nằm trên luồng của lời gọi X · nét đứt: super / code không chạy · số ô vtable để minh hoạ",
			"rawText": "Nền vàng: lời gọi / biến (kiểu khai báo) · đỏ: chỗ javac, JVM dừng · xanh: object / Klass · trắng: ô trong đó · xám: code\n◄ X: ô nằm trên luồng của lời gọi X · nét đứt: super / code không chạy · số ô vtable để minh hoạ",
			"originalText": "Nền vàng: lời gọi / biến (kiểu khai báo) · đỏ: chỗ javac, JVM dừng · xanh: object / Klass · trắng: ô trong đó · xám: code\n◄ X: ô nằm trên luồng của lời gọi X · nét đứt: super / code không chạy · số ô vtable để minh hoạ",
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
			"value": 0.3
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