# C.3 Overloading và overriding

Liên quan: [[oop_learning_plan]] · Trước: [[C.2_Virtual_mac_dinh_final_abstract]] · Sau: [[C.4_Thu_tu_khoi_tao]] · Nền: [[C.1_Static_dispatch_va_dynamic_dispatch#3. Klass và vtable]] · So với C#: [[Khac_biet_CSharp_Java]]

> - **Overload** (cùng tên, khác kiểu tham số) là **các method khác nhau** (descriptor khác nhau): mỗi method virtual có **ô vtable riêng**.
> - Chọn overload = chọn method → **lúc compile**, theo **kiểu khai báo** của receiver và của đối số; javac ghi tên + descriptor vào `.class` **bên gọi**.
> - Java xét **mọi** overload dùng được — khai báo ở class lẫn kế thừa từ lớp cha — **cùng lúc**, không chia tầng lớp con / lớp cha.
> - Chọn qua 3 pha: (1) không boxing, không varargs → (2) cho boxing → (3) cho varargs; pha nào có ứng viên thì dừng, lấy method **cụ thể nhất**; hòa → `error: reference to … is ambiguous`.
> - Chọn bản override = chọn code trong ô → **lúc runtime**, theo **object thật của receiver**.
> - Thư viện thêm overload → app cũ (không build lại) vẫn gọi method cũ, build lại mới đổi; thư viện bỏ method cũ → `NoSuchMethodError`.
> - Object thật của **đối số** không bước nào xét → Java là **single dispatch**.
> - Muốn chọn theo kiểu thật của cả đối số: pattern Visitor (double dispatch) hoặc `switch` theo kiểu (Java 21).

## 1. Overload chọn lúc compile, override chọn lúc runtime

```java
class Lab {
    void main() {
        Animal a = new Dog();
        Dog d = new Dog();
        Keeper k = new SeniorKeeper();

        k.feed(a);            // (1) SeniorKeeper.feed(Animal)
        k.feed(d);            // (2) Keeper.feed(Dog)
        k.feed((Dog) a);      // (3) Keeper.feed(Dog)
    }
}

class Animal { }

class Dog extends Animal { }

class Keeper {
    void feed(Animal x) { System.out.println("Keeper.feed(Animal)"); }
    void feed(Dog x)    { System.out.println("Keeper.feed(Dog)"); }
}

class SeniorKeeper extends Keeper {
    @Override void feed(Animal x) { System.out.println("SeniorKeeper.feed(Animal)"); }
}
```

| Câu hỏi | Đáp |
| --- | --- |
| 1. (1), (2) in gì? | `SeniorKeeper.feed(Animal)` · `Keeper.feed(Dog)` |
| 2. (1): `a` thật là `Dog`, sao không chọn `feed(Dog)`? | javac chỉ biết `a` **khai báo** là `Animal` → chọn `feed(Animal)`.<br>Runtime không chọn lại overload |
| 3. (1): sao ra bản của `SeniorKeeper`? | Object thật của `k` là `SeniorKeeper`.<br>Ô `feed(Animal)` trong vtable `SeniorKeeper` đã bị override ghi đè |
| 4. (2): sao ra `Keeper.feed(Dog)`? | `d` khai báo `Dog` → javac chọn `feed(Dog)` (cụ thể hơn `feed(Animal)`).<br>`SeniorKeeper` không override `feed(Dog)` → ô chép từ cha vẫn trỏ **thẳng** `Keeper.feed(Dog)` |
| 5. (3): ép đối số `(Dog) a` thì sao? | Ép đổi kiểu khai báo của đối số → javac chọn `feed(Dog)`.<br>Lúc chạy kiểm tra `a` đúng là `Dog` (sai → `ClassCastException`, C.6) |

## 2. Hai bước của một lời gọi

|  | Bước 1: compile | Bước 2: runtime |
| --- | --- | --- |
| Chọn gì | **Overload** = method nào (→ ô vtable nào) | **Bản override** = code nằm trong ô đó |
| Dựa vào | Kiểu khai báo của receiver (`Keeper`)<br>Kiểu khai báo của đối số (`Animal` / `Dog`) | Object thật của receiver (`SeniorKeeper`) |
| Không xét | Object thật của mọi biến | Đối số |

- Overload được ghi cứng vào lời gọi ngay lúc compile: tên + descriptor, vd `Keeper.feed:(LAnimal;)V`.
- Runtime chỉ tra đúng ô đó trong vtable của object thật — bytecode: [[C.1.1_Bytecode_invokevirtual_invokespecial]].
- Lớp con không override thì ô chép từ cha vẫn trỏ thẳng code của cha.
  - Tra 1 lần là ra code, không có bước "gọi sang cha" (C.1: không leo chuỗi cha).

## 3. Lớp con thêm overload: Java xét mọi overload cùng lúc

```java
class Lab {
    void main() {
        Dog d = new Dog();
        SeniorKeeper s = new SeniorKeeper();
        Keeper k = s;                  // k và s cùng trỏ một object

        k.feed(d);                     // (1) Keeper.feed(Dog)
        s.feed(d);                     // (2) Keeper.feed(Dog)
        s.feed(new Animal());          // (3) SeniorKeeper.feed(Animal)
        s.feed("meat");                // (4) SeniorKeeper.feed(Object)
    }
}

class Animal { }

class Dog extends Animal { }

class Keeper {
    void feed(Animal x) { System.out.println("Keeper.feed(Animal)"); }
    void feed(Dog x)    { System.out.println("Keeper.feed(Dog)"); }
}

class SeniorKeeper extends Keeper {
    @Override void feed(Animal x) { System.out.println("SeniorKeeper.feed(Animal)"); }
    void feed(Object x)           { System.out.println("SeniorKeeper.feed(Object)"); }   // overload MỚI
}
```

| Câu hỏi | Đáp |
| --- | --- |
| 1. (1)–(4) in gì? | `Keeper.feed(Dog)` · `Keeper.feed(Dog)` · `SeniorKeeper.feed(Animal)` · `SeniorKeeper.feed(Object)` |
| 2. (2): `SeniorKeeper` khai báo mới `feed(Object)`, sao không được chọn? | javac gom **mọi** method `feed` là member của `SeniorKeeper`: `feed(Animal)` (bản override), `feed(Dog)` (kế thừa), `feed(Object)` → `feed(Dog)` cụ thể nhất |
| 3. (2) chạy code của class nào? | `SeniorKeeper` không override `feed(Dog)` → ô chép từ cha → `Keeper.feed(Dog)` |
| 4. (3): sao vào `SeniorKeeper.feed(Animal)`? | `feed(Animal)` cụ thể hơn `feed(Object)` → chọn `feed(Animal)`; object thật `SeniorKeeper` → bản override |
| 5. Qua `k` và qua `s` có khi nào khác nhau? | Chỉ khi tập overload nhìn thấy khác nhau: qua `k` (kiểu `Keeper`) không thấy `feed(Object)`.<br>`s.feed("meat")` được, `k.feed("meat")` → `error: no suitable method found for feed(String)` |
| 6. C# ra gì? | C#: (2), (3) đều ra `SeniorKeeper.Feed(object)` — luật "method khai báo mới ở lớp con xét trước, bỏ hết overload của lớp cha" |
| 7. Không có luật đó, Java đánh đổi gì? | Lớp cha (thư viện) lên bản mới thêm overload sát hơn → build lại là lời gọi trong lớp con / bên gọi **âm thầm đổi** sang method mới (mục 6) |

## 4. Quy tắc chọn overload

- **Bước a: gom ứng viên** = mọi method cùng tên là **member** của kiểu khai báo receiver: khai báo ở class đó + kế thừa từ lớp cha / interface.
  - Method bị override chỉ còn 1 bản (bản override): cùng chữ ký, cùng ô vtable.
  - Không chia tầng: method khai báo ở lớp con không được ưu tiên.
- **Bước b: 3 pha**, pha nào có method dùng được thì dừng:
  1. Chỉ chuyển kiểu "thẳng": kiểu con → kiểu cha, nới kiểu số (`int` → `long`); **không** boxing / unboxing, **không** varargs.
  2. Cho thêm boxing / unboxing.
  3. Cho thêm varargs (`int...`).
- **Bước c: trong pha đó, lấy method cụ thể nhất**.
  - m1 cụ thể hơn m2 nếu mọi tham số của m1 chuyển ngầm được sang tham số tương ứng của m2 (kiểu con → kiểu cha; `int` → `long` → `float` → `double`).
  - Không method nào thắng hẳn → `error: reference to … is ambiguous`.
- Pha 1 đứng trước để code viết trước Java 5 (chưa có boxing, varargs) giữ nguyên overload đã chọn.
- Compiler không bao giờ chọn override: nó chọn method (tên + descriptor), code nào nằm trong ô là việc của JVM.

| Đối số | Overload | Chọn | Vì sao |
| --- | --- | --- | --- |
| `d` (`Dog`) | `feed(Dog)` / `feed(Animal)` | `feed(Dog)` | `Dog` chuyển ngầm sang `Animal`, ngược lại không |
| `1` (`int`) | `m(long)` / `m(double)` | `m(long)` | `long` chuyển ngầm sang `double`, ngược lại không.<br>Cùng 8 byte → không phải chuyện "bé hơn" |
| `1` (`int`) | `m(long)` / `m(Integer)` | `m(long)` | Pha 1 không boxing → `m(Integer)` chưa được xét |
| `1` (`int`) | `m(Integer)` / `m(int...)` | `m(Integer)` | Pha 2 (boxing) đứng trước pha 3 (varargs) |
| `null` | `n(String)` / `n(Object)` | `n(String)` | `String` chuyển ngầm sang `Object` |
| `(d, d)` | `p(Animal, Dog)` / `p(Dog, Animal)` | `error: reference to p is ambiguous` | Mỗi overload tốt hơn ở một tham số → không cái nào thắng hẳn |

- ⭐ Bẫy pha 1 hay gặp nhất: `List<Integer>` có `remove(int index)` và `remove(Object o)`.

```java
List<Integer> list = new ArrayList<>(List.of(10, 20, 1));
list.remove(1);                        // pha 1 khớp remove(int) → xóa VỊ TRÍ 1 (số 20) → [10, 1]
list.remove(Integer.valueOf(1));       // remove(Object) → xóa GIÁ TRỊ 1 → [10]
```

- Thêm overload kiểu rộng (`Object`) ở lớp con không "nuốt" lời gọi có kiểu cụ thể hơn (câu 2), chỉ nhận thêm lời gọi trước đây không compile được.

## 5. Single dispatch

- Runtime chỉ tra theo **một** object: receiver, cái đứng trước dấu chấm → tên gọi *single dispatch*.
- Đối số khai báo kiểu cha, object thật kiểu con → vẫn chạy overload của kiểu cha.
- C#: `(dynamic)a` dời việc chọn overload sang runtime; Java không có `dynamic`.
- Muốn chọn theo kiểu thật của cả đối số (*double dispatch* / *multiple dispatch*):
  - Pattern **Visitor** (GoF): dùng 2 lần gọi virtual để có double dispatch — để dành khi học design pattern.
  - Java 21: `switch` theo kiểu (pattern matching) tự rẽ nhánh theo kiểu thật; hợp khi tập kiểu cố định (`sealed`, C.2 mục 4).

```java
void feedByRealType(Keeper k, Animal a) {
    switch (a) {
        case Dog dog -> k.feed(dog);      // dog khai báo Dog → javac chọn feed(Dog)
        default      -> k.feed(a);        // feed(Animal)
    }
}
```

## 6. Thư viện lên bản mới: overload chốt trong `.class` của bên gọi

```java
// lib bản 1 → lib.jar
public class Animal { }
public class Dog extends Animal { }
public class Keeper {
    public void feed(Animal x) { System.out.println("Keeper.feed(Animal)"); }
}

// lib bản 2: thêm overload sát hơn
//  public void feed(Dog x) { System.out.println("Keeper.feed(Dog)"); }

// App.java (dùng lib.jar), build với lib bản 1 → App.class
new Keeper().feed(new Dog());
```

| Câu hỏi | Đáp |
| --- | --- |
| 1. Thay `lib.jar` bằng bản 2, **không build lại** `App` → in gì? | `Keeper.feed(Animal)` |
| 2. Build lại `App` với lib bản 2 → in gì? | `Keeper.feed(Dog)`: compile lại thì chọn lại overload, `Dog` cụ thể hơn `Animal` |
| 3. Lựa chọn overload ghi ở đâu? | **`App.class`** (bên gọi): `Keeper.feed:(LAnimal;)V` (class + tên + descriptor).<br>`lib.jar` không biết gì về lựa chọn này |
| 4. Ở (1), JVM có nạp `Keeper` bản 2 (đã có `feed(Dog)`) không? | Có.<br>Nhưng JVM **không chọn lại overload**: resolve đúng tên + descriptor đã ghi → `feed(Animal)` vẫn còn nên gọi nó |
| 5. Lib bản 3 **bỏ** `feed(Animal)`, chỉ còn `feed(Dog)`, không build lại `App`? | `NoSuchMethodError: 'void Keeper.feed(Animal)'`.<br>JVM không tự chuyển sang `feed(Dog)` dù `Dog` vẫn khớp |

| Thư viện đổi gì | Không build lại app | Build lại app |
| --- | --- | --- |
| Thêm overload sát hơn | Chạy bình thường, vẫn gọi method cũ | **Âm thầm đổi** sang method mới |
| Bỏ / đổi chữ ký method cũ (kể cả chỉ đổi kiểu trả về) | `NoSuchMethodError` lúc chạy | Lỗi compile, hoặc chuyển sang overload khác |

- Thêm overload là **binary compatible**: app cũ không build lại vẫn chạy.
- Nhưng build lại thì hành vi có thể đổi mà không có lỗi / cảnh báo nào → cẩn thận khi thêm overload vào thư viện dùng chung.
- Descriptor có cả **kiểu trả về** → đổi kiểu trả về cũng là "bỏ method cũ".
  - Ví dụ thật: JDK 9 thêm `ByteBuffer.flip()` trả `ByteBuffer` (JDK 8 chỉ có `Buffer.flip()` trả `Buffer`).
  - Code build bằng JDK 9+ với `-source 8 -target 8` ghi `ByteBuffer.flip:()Ljava/nio/ByteBuffer;` → chạy trên JDK 8 → `NoSuchMethodError`.
  - Cách đúng: build bằng `--release 8` (javac dùng API đúng của JDK 8).
- Cùng họ "chốt lúc compile vào `.class` của bên gọi": hằng `static final` kiểu nguyên thủy / `String` có giá trị compile-time.
  - javac chép thẳng giá trị vào bên gọi → thư viện đổi giá trị mà app không build lại thì app vẫn dùng giá trị cũ.
- Bytecode của lời gọi: [[C.1.1_Bytecode_invokevirtual_invokespecial]].
