# C.2 Virtual mặc định, `final`, `abstract`

Liên quan: [[oop_learning_plan]] · Trước: [[C.1_Static_dispatch_va_dynamic_dispatch]] · Sau: [[C.3_Overloading_va_overriding]] · Nền: [[C.1_Static_dispatch_va_dynamic_dispatch#3. Klass và vtable]] · So với C#: [[Khac_biet_CSharp_Java]]

> - Mọi instance method không `static` / `private` / `final` là **virtual mặc định**.
> - Lớp con viết method trùng chữ ký (tên + kiểu tham số) = **luôn override**, ghi đè cùng ô vtable; không có `new` để "che" instance method, chỉ `static` method và field bị che.
> - `@Override` không bắt buộc, chỉ để javac kiểm tra: sai chữ ký → `error: method does not override or implement a method from a supertype`.
> - Chỉ **lớp cha** tự khóa được: `final` method (cấm override), `final class` (cấm kế thừa), `sealed … permits` (chỉ các lớp con liệt kê).
> - Bẫy: thư viện bản mới thêm method trùng chữ ký method lớp con → lớp con **âm thầm override**, không lỗi, không cảnh báo, kể cả không build lại.
> - `final class` → object thật của biến kiểu đó **luôn đúng kiểu đó** (giữ được bất biến).
> - JIT HotSpot gọi thẳng + inline được cả method không `final` (CHA, profile); `final` biến điều đó thành **bảo đảm**.
> - `abstract` mở ô vtable **chưa có code**: không `new` được abstract class, lớp con concrete bắt buộc override.
> - Abstract class khai báo lại `abstract` một method cha đã có code (`toString`) → bắt lớp con viết lại.

## 1. Trùng chữ ký luôn là override: không có `new`

```java
class Lab {
    void main() {
        A a = new D();
        B b = new D();
        C c = new D();

        System.out.println(a.f());   // (1) D
        System.out.println(b.f());   // (2) D
        System.out.println(c.f());   // (3) D
    }
}

class A { String f() { return "A"; } }

class B extends A { @Override String f() { return "B"; } }

class C extends B { String f() { return "C"; } }              // không ghi @Override: vẫn là override

class D extends C { @Override String f() { return "D"; } }
```

| Câu hỏi | Đáp |
| --- | --- |
| 1. (1)–(3) in gì? | `D` · `D` · `D` |
| 2. `C.f` không ghi `@Override`, vẫn là override? | Có: JVM ghép override theo **tên + descriptor** lúc dựng vtable.<br>`@Override` chỉ để javac kiểm tra, không vào `.class` |
| 3. Có cách nào để `C.f` là method **mới** cùng tên (như `new` của C#)? | Không: trùng chữ ký luôn là override.<br>Muốn method riêng → đặt tên khác |
| 4. `C` viết `@Override String f(int x)` thì sao? | `error: method does not override or implement a method from a supertype`: khác tham số → overload, không phải override |
| 5. `A` có `private String h()`, `B` viết `String h()` — override? | Không: `B` không thấy `A.h` → method mới.<br>Code trong `A` gọi `h()` luôn chạy `A.h` |
| 6. C# ra gì nếu `C` viết `public new virtual string F()`? | C#: `new virtual` mở slot mới → (1), (2) ra `B`, (3) ra `D` |

```
vtable A        vtable B        vtable C        vtable D
5 f → A.f       5 f → B.f       5 f → C.f       5 f → D.f      ← cùng một ô, mỗi lớp ghi đè
(0–4 là method của Object, như C.1)
```

- Cả 3 biến cùng tra ô 5 trong vtable của object thật `D` → cùng ra `D`.
- Java chỉ có 2 kiểu "che", đều chọn theo kiểu khai báo (C.1): **field** và **`static` method**.
- ⭐ Bẫy kinh điển `@Override` bắt được: `public boolean equals(Money other)` → **overload**, không override `equals(Object)` → `HashSet` vẫn gọi `Object.equals` (so reference) — B.2.
  - Ghi `@Override` → javac báo lỗi ngay.
  - ⇒ Luôn ghi `@Override` khi định override.

## 2. Kiểu khai báo, object thật và vtable

```java
A a = new D();
// A        → kiểu khai báo của biến a (compile-time type): javac chỉ biết a là A
// new D()  → object thật kiểu D trên heap (runtime type), header có klass pointer trỏ tới Klass D
// a        → chỉ giữ reference (địa chỉ) tới object đó
```

| Bước | Dựa vào | Ví dụ |
| --- | --- | --- |
| Compile: được gọi gì, gọi method nào | kiểu khai báo `A` | `a.f()` → method `A.f` (→ ô 5).<br>Method chỉ có ở `D` thì `a.onlyInD()` lỗi `error: cannot find symbol` |
| Runtime: chạy code nào trong ô | object thật `D` | `a.getClass()` → `D`.<br>Ô 5 trong vtable `D` → `D.f` |

> ⭐ Câu để nhớ
> - **`Klass`** = bản mô tả kiểu trong Metaspace (một bản cho mỗi class, object chỉ giữ klass pointer).
> - **vtable** = mảng ô nằm trong `Klass`, mỗi ô là `Method*` của một method **virtual**.
> - Gọi virtual: **kiểu khai báo chọn method (→ chỉ số vtable), object thật chọn `Klass` để đọc ô đó.**

- "Static / dynamic dispatch" (C.1) lấy tên từ static type / runtime type: chọn method theo kiểu nào.
- Ô vtable chứa `Method*`, không chứa thẳng địa chỉ code: JVM nhảy tới điểm vào của method đó — code thông dịch hay code JIT tùy lúc.

## 3. Virtual mặc định: bẫy khi thư viện lên bản mới

- Thư viện bản 1.0: `Control` chưa có `validate`, `render` chỉ in `Control.render`.
- Bạn viết `MyButton.validate` để gửi form.
- Bản 2.0 thêm `validate()` (instance method → virtual sẵn) và gọi nó trong `render`.
- Nâng lên 2.0, không sửa dòng nào của mình:

```java
class Lab {
    void main() {
        Control c = new MyButton();
        c.render();
    }
}

// Thư viện, bản 2.0 (bạn không sửa được)
class Control {
    public void render() {
        validate();                                    // 2.0 thêm: kiểm tra trước khi vẽ
        System.out.println("Control.render");
    }
    public void validate() { System.out.println("Control.validate"); }
}

// Code của bạn, viết từ thời 1.0 và không đụng tới khi nâng lên 2.0
class MyButton extends Control {
    public void validate() { System.out.println("MyButton.validate: submit form"); }
}
```

| Câu hỏi | Đáp |
| --- | --- |
| 1. Build lỗi, cảnh báo hay im lặng? `c.render()` in gì? | **Im lặng**: không lỗi, không cảnh báo.<br>In `MyButton.validate: submit form` rồi `Control.render` |
| 2. Không build lại `MyButton`, chỉ thay jar thư viện? | Vẫn vậy: JVM ghép override khi dựng vtable `MyButton` (cùng tên + descriptor), không cần javac |
| 3. `@Override` có cứu được không? | Không: `@Override` chỉ bắt chiều ngược lại (ghi `@Override` mà cha không có method đó).<br>Code viết từ 1.0 không thể có `@Override` cho method cha chưa tồn tại |
| 4. C# xử lý thế nào? | C#: cảnh báo CS0114, coi như `new` → in `Control.validate` rồi `Control.render` |

- (1): `MyButton.validate` cùng tên + descriptor + `public` → JVM coi là override → ghi đè ô `validate` trong vtable `MyButton`.
  - Trong `render`, `validate()` tra ô theo object thật `MyButton` → chạy code gửi form.
  - Mỗi lần vẽ nút lại gửi form; code của bạn không đổi một dòng.
- Đây là **fragile base class problem**: lớp cha đổi làm vỡ lớp con dù lớp con không làm gì sai (đào sâu ở D.3).
  - Thư viện gọi method của bạn với nghĩa "kiểm tra trước khi vẽ", trong khi method đó vốn để gửi form.
- javac chỉ cứu khi build lại **và** chữ ký lệch nhẹ:
  - Khác kiểu trả về → `error: validate() in MyButton cannot override validate() in Control` + `return type boolean is not compatible with void`.
  - Quyền truy cập hẹp hơn → `attempting to assign weaker access privileges; was public`.

| Thiết kế của Java | Hệ quả |
| --- | --- |
| Method **mặc định virtual** | Lớp con can thiệp được mọi chỗ cha không khóa.<br>Mỗi method không `final` là một **cam kết ngầm** tác giả lớp cha phải giữ (gọi khi nào, thứ tự nào) |
| Không bắt ghi `override`, không có `new` | Trùng chữ ký = override, kể cả trùng ngẫu nhiên |
| `@Override` tùy chọn | Chỉ bắt lỗi gõ sai / cha không có method đó |
| `final` method / `final class` / `sealed` | Cách duy nhất để lớp cha tự khóa |

- Vì sao: Java (1995) chọn đơn giản — mọi method override được, chi phí gọi virtual để JIT lo (mục 5); C# (2000) chọn non-virtual mặc định chính vì bẫy versioning ở trên.
- Cách phòng:
  - Tác giả thư viện: method không định cho override → `final`; class không định cho kế thừa → `final class` ("design and document for inheritance or else prohibit it" — Effective Java).
  - Bên dùng thư viện: ưu tiên composition thay vì kế thừa class của thư viện (D.3).

## 4. `final class`: giữ lời hứa của kiểu khai báo

```java
import java.util.*;

class Lab {
    void main() {
        var daThanhToan = new HashSet<Money>();
        Money m = new TaggedMoney(100, "VND");
        daThanhToan.add(m);

        ((TaggedMoney) m).tag = "USD";
        System.out.println(daThanhToan.contains(m));   // false
    }
}

// Của bạn: immutable (field private final, gán trong constructor)
class Money {
    private final int amount;
    Money(int amount) { this.amount = amount; }
    int amount() { return amount; }
    @Override public boolean equals(Object o) { return o instanceof Money other && other.amount == amount; }
    @Override public int hashCode() { return Integer.hashCode(amount); }
}

// Đồng nghiệp viết thêm
class TaggedMoney extends Money {
    String tag;
    TaggedMoney(int amount, String tag) { super(amount); this.tag = tag; }
    @Override public boolean equals(Object o) {
        return o instanceof TaggedMoney other && other.amount() == amount() && other.tag.equals(tag);
    }
    @Override public int hashCode() { return Objects.hash(amount(), tag); }
}
```

| Câu hỏi | Đáp |
| --- | --- |
| 1. `HashSet<Money>` gọi `hashCode` của class nào? | `TaggedMoney.hashCode`, cả lúc `add` lẫn `contains`.<br>Kiểu khai báo `Money` chọn method, object thật `TaggedMoney` chọn ô trong vtable |
| 2. `Money` đã override `hashCode`, lớp con còn override tiếp được? | **Còn**: mọi method không `final` đều override được.<br>Chỉ `final` mới khóa: `error: hashCode() in TaggedMoney cannot override hashCode() in Money` + `overridden method is final` |
| 3. `contains` in gì? | `false`: `tag` đổi → hash đổi khi object **đang trong set** (phá điều khoản B.2) → tìm ở ngăn khác |
| 4. Lỗ hổng ở đâu, chặn thế nào? | `Money` không `final` → object thật có thể là lớp con mutable.<br>Chặn: `final class Money` (tối thiểu: `final` cả `equals` lẫn `hashCode`) |

- ⭐ Bẫy: "`Money` override `hashCode` rồi thì chốt luôn" → sai.
  - Bằng chứng ngay trong code: `TaggedMoney` override tiếp vẫn compile.
- (3): cùng một object (cùng reference) nhưng `HashSet` tìm theo hash trước → không bao giờ tới bước so sánh.
  - Object vẫn trong set (`size() == 1`) nhưng **lạc**: không tìm được, không xóa được.
- ⭐ Lỗ hổng theo cơ chế: code cầm biến `Money` chỉ biết **kiểu khai báo**, tin rằng phần tử bất biến.
  - `Money` immutable chỉ là lời hứa về **field của chính `Money`**, không ràng buộc được lớp con: kiểu khai báo hứa, object thật phá.

| Cách chặn | Chặn được | Còn hở |
| --- | --- | --- |
| `final` **cả** `equals` lẫn `hashCode` | Lớp con không đổi được cách so sánh / hash → `HashSet` an toàn | Lớp con vẫn kế thừa, vẫn thêm field mutable (không ảnh hưởng equality) |
| `final class Money` ✅ | Không ai kế thừa (`error: cannot inherit from final Money`) → object thật của biến `Money` **luôn đúng là `Money`** | Cần thêm `tag` → composition: `TaggedMoney` **chứa** một `Money` (D.3) |

- Chỉ khóa `hashCode` chưa đủ: lớp con override `equals` thì mất tính **đối xứng**:
  - `money.equals(tagged)` → `true` (`tagged` là `Money`, cùng `amount`).
  - `tagged.equals(money)` → `false` (`money` không phải `TaggedMoney`).
- ⭐ Class bất biến / value object → **`final class`**.
  - `String`, `Integer`… đều `final`: không ai viết lớp con "String mutable" phá tính bất biến, interning và việc làm key (B.3).
  - `record` ngầm `final` (B.5).

### `sealed` … `permits` (Java 17): giới hạn lớp con

```java
abstract sealed class Shape permits Circle, Square { }
final class Circle extends Shape { }          // lớp con được phép phải ghi: final / sealed / non-sealed
non-sealed class Square extends Shape { }     // mở lại: ai cũng kế thừa Square được
// class Triangle extends Shape { }           // error: class is not allowed to extend sealed class: Shape (as it is not listed in its 'permits' clause)
```

- `sealed` = "chỉ những lớp này được kế thừa", không phải "cấm kế thừa".
  - Lớp con được phép thiếu `final` / `sealed` / `non-sealed` → `error: sealed, non-sealed or final modifiers expected`.
- Dùng khi tập lớp con **cố định và biết trước** (kiểu kết quả, cây cú pháp): `switch` theo kiểu trên `Shape` không cần nhánh `default` (javac biết đủ các trường hợp).
- C#: `sealed` ≈ `final` của Java; C# không có từ khóa tương đương `sealed … permits`.

## 5. `final` và hiệu năng: devirtualization

```java
class Lab {
    void main() {
        System.out.println(areaOf(new Circle(1)));
        System.out.println(areaOfCircle(new Circle(1)));
        System.out.println(areaOfSquare(new Square(2)));
    }

    double areaOf(Shape s) { return s.area(); }          // (1)
    double areaOfCircle(Circle c) { return c.area(); }   // (2)
    double areaOfSquare(Square q) { return q.area(); }   // (3)
}

abstract class Shape {
    abstract double area();
}

class Circle extends Shape {
    final double r;
    Circle(double r) { this.r = r; }
    @Override double area() { return Math.PI * r * r; }
}

final class Square extends Shape {
    final double side;
    Square(double side) { this.side = side; }
    @Override double area() { return side * side; }
}
```

| Câu hỏi | Đáp |
| --- | --- |
| 1. Hàm nào **chắc chắn** biết `area` nào chạy → gọi thẳng, inline? | **(3)**: `Square` `final` → object thật chỉ có thể là `Square` → inline thành `q.side * q.side`, không cần đoán |
| 2. (2) có được gọi thẳng không, dù `Circle` không `final`? | **Thường có**: JIT dùng **CHA** — trong các class đang nạp chưa lớp con nào override `Circle.area` → gọi thẳng + inline, ghi lại điều kiện.<br>Sau này nạp `Ring extends Circle` override `area` → JVM bỏ code đã dịch (**deoptimize**), dịch lại |
| 3. (1) thì sao? | `Shape` có 2 lớp con override → CHA không giúp.<br>JIT xem **profile**: chỗ gọi chỉ gặp 1–2 kiểu → inline kèm phép so klass (sai thì rơi về đường chậm); gặp nhiều kiểu → tra vtable |

| Hàm | Kiểu khai báo | Object thật có thể là | Gọi thẳng nhờ |
| --- | --- | --- | --- |
| (1) | `Shape` (abstract) | `Circle`, `Square`, mọi lớp con nạp sau | profile + so klass, nếu chỗ gọi ít kiểu |
| (2) | `Circle` (không `final`) | `Circle` hoặc lớp con của `Circle` | CHA: đoán theo các class đang nạp, sai thì deoptimize |
| (3) | `Square` (`final`) | chỉ `Square` | ngôn ngữ **bảo đảm**, không cần đoán |

- **Devirtualization** = JIT biết chắc (hoặc đoán có rào chắn) method nào chạy → bỏ bước tra vtable, gọi thẳng, inline.
- Method `final`: JVM gọi thẳng ngay cả khi chưa JIT (interpreter), vì không ai ghi đè được — bytecode: [[C.1.1_Bytecode_invokevirtual_invokespecial]].
- Tra vtable chỉ tốn vài lệnh; cái mất thật là **không inline** → JIT không tối ưu tiếp được bên trong, đáng kể trong vòng lặp nóng.
- ⭐ Hệ quả: trong HotSpot, `final` chủ yếu là công cụ **thiết kế** (khóa hành vi, giữ bất biến — mục 3, 4); phần hiệu năng CHA + inline cache đã lo gần hết.
- C#: JIT của CLR không đoán theo cây kế thừa kiểu CHA (không có cơ chế bỏ code đã dịch cho trường hợp này) → ở đó `sealed` quan trọng cho hiệu năng hơn.

## 6. `abstract`: ô vtable có, code chưa có

```java
class Lab {
    void main() {
        Shape s = new Square(2);
        System.out.println(s.area());          // 4.0
        System.out.println(s);                 // Square(2.0) — println gọi s.toString()

        // Shape x = new Shape();              // (1) bỏ comment → error: Shape is abstract; cannot be instantiated
    }
}

abstract class Shape {
    abstract double area();
    @Override public abstract String toString();   // toString vốn có code ở Object;
                                                   // khai báo lại abstract → kể từ Shape trở xuống phải tự viết
}

class Square extends Shape {
    final double side;
    Square(double side) { this.side = side; }
    @Override double area() { return side * side; }
    @Override public String toString() { return "Square(" + side + ")"; }   // (2) xóa dòng này → lỗi
}
```

| Câu hỏi | Đáp |
| --- | --- |
| 1. Cho phép `new Shape()` rồi gọi `x.area()` thì ô `area` trỏ tới code nào? Vì sao cấm? | Không có code: method abstract **có ô** (và `Method*`) nhưng chưa có thân.<br>→ Cấm tạo object có kiểu thật `Shape`: `error: Shape is abstract; cannot be instantiated` |
| 2. Xóa `toString` ở `Square` → build sao? Khai báo lại `abstract toString()` để làm gì? | `error: Square is not abstract and does not override abstract method toString() in Shape`.<br>Bỏ code mặc định của `Object.toString` kể từ `Shape` trở xuống → mỗi lớp con concrete bắt buộc tự viết `toString` có nghĩa |

- Method abstract vẫn cần ô: `s.area()` phải compile được thành "gọi method `Shape.area`" → ô trong vtable.
  - Lớp con concrete điền code vào ô đó.
- ⭐ Hai luật bảo đảm (lúc compile) không bao giờ gọi trúng ô trống:

| Luật | Bảo đảm |
| --- | --- |
| Không `new` được abstract class (`Shape is abstract; cannot be instantiated`) | Không có object nào kiểu thật là `Shape` |
| Lớp con concrete phải override **mọi** method abstract (`… is not abstract and does not override abstract method …`) | Mọi object thật đều có code trong mọi ô |

⇒ Biến kiểu `Shape` luôn trỏ tới object thật là lớp con concrete → `s.area()` luôn có code để chạy.

- Lúc chạy vẫn còn khe hở: thư viện thêm method abstract, lớp con cũ **không build lại** → JVM vẫn nạp được; gọi tới method đó → `AbstractMethodError`.
  - C#: lỗi ngay lúc nạp class (`TypeLoadException`).
- "Abstract class không tạo object được" = không tạo object **có kiểu thật là `Shape`**.
  - Constructor, field, method thường của `Shape` vẫn chạy / vẫn nằm trong object `Square` (`new Square(2)` có gọi constructor `Shape` — C.4).
- Khai báo lại abstract che hẳn bản của `Object`: trong `Square` gọi `super.toString()` → `error: abstract method toString() in Shape cannot be accessed directly`.
- Thiếu `toString` → lỗi lúc compile, thay vì log / giao diện in ra chuỗi kiểu `Square@1b6d3586` (tên class + mã hash của `Object.toString`).

| | Ô có code mặc định? | Lớp con concrete |
| --- | --- | --- |
| method thường | có | override hay không tùy ý |
| `abstract` | không | **bắt buộc** override |
| khai báo lại `abstract` method cha đã có code | **bỏ** code đang có từ lớp cha | **bắt buộc** override lại |

## 7. Tóm tắt C.2

| Khai báo | Ô vtable trong `Klass` | Ghi chú |
| --- | --- | --- |
| instance method thường | có ô; lớp con trùng chữ ký → ghi đè **cùng ô** | virtual mặc định; `@Override` chỉ để javac kiểm tra |
| `final` method | không mở ô mới (chỉ dùng lại ô nếu nó override method cha) | lớp con không override được (`overridden method is final`); JVM gọi thẳng |
| `final class` | — | không ai kế thừa (`cannot inherit from final`) → object thật luôn đúng kiểu đó |
| `sealed … permits` | — | chỉ các lớp con liệt kê được kế thừa; mỗi lớp con ghi `final` / `sealed` / `non-sealed` |
| `abstract` | có ô, **chưa có code** | lớp con concrete bắt buộc override; không `new` được |
| khai báo lại `abstract` method cha | giữ ô, bỏ code của cha | lớp con concrete bắt buộc viết lại |
| `static` method | không có ô | lớp con trùng chữ ký → che (hiding), chọn theo kiểu khai báo |
| `private` method | không có ô | lớp con không thấy; trùng tên ở lớp con = method mới |

- ⭐ vtable do **JVM** dựng lúc nạp / link class; javac chỉ ghi tên, descriptor, cờ (`ACC_FINAL`, `ACC_ABSTRACT`…).
- ⭐ Gọi virtual: **javac chọn method theo kiểu khai báo**, JVM đọc ô tương ứng trong vtable của **object thật**.
- Java mặc định virtual + trùng chữ ký là override: linh hoạt, nhưng lớp cha phải chủ động khóa (`final`, `sealed`) và trùng tên ngẫu nhiên khi thư viện lên bản mới không có cảnh báo nào.
