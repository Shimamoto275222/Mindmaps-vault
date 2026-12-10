# D.1.1 Interface

Liên quan: [[oop_learning_plan]] · Tách từ: [[D.1_Interface_va_abstract_class]] · Sau: [[D.1.2_Abstract_class]] · Nền: [[C.1_Static_dispatch_va_dynamic_dispatch]] (vtable, chỉ số vtable), [[0.1_Class_va_object]] (`this`) · Sơ đồ: [[D.1_Interface_mindmap.excalidraw|D.1_Interface_mindmap]], [[D.1.1_Default_trung_ten_mindmap.excalidraw|D.1.1_Default_trung_ten_mindmap]] (mục 6)

> - Interface có thể có method kèm thân: **default method** (Java 8).
> - Default method **được kế thừa xuống class** như method của lớp cha → gọi qua biến kiểu class cũng được (C#: chỉ qua biến interface).
> - Code mặc định chỉ chạy khi class (kể cả lớp cha của nó) **không có** method cùng chữ ký.
> - Class viết method cùng chữ ký → **override** default ("class wins"): gọi qua biến nào cũng ra bản của class.
> - Method của interface ngầm `public` → class cài phải để `public`.
> - Interface còn có `static` method (không kế thừa) và `private` method (Java 9).
> - Interface **không có field instance, không có constructor**: field khai báo trong interface ngầm `public static final` (hằng).
> - Một class cài được **nhiều** interface.
> - HotSpot: interface có **Klass riêng**; Klass của class giữ danh sách interface + **itable** (interface → method).
> - Default method mà class không tự viết còn có ô trong **vtable** của class.
> - `this` trong default method: **giá trị** là object thật, **kiểu khai báo** là interface.

## 1. Ví dụ

```java
class Lab {
    public static void main(String[] args) {
        IShape s = new Circle(2);
        System.out.println(s.describe());   // (1)

        Circle c = new Circle(2);
        System.out.println(c.describe());   // (2)
    }
}

interface IShape {
    double area();
    default String describe() { return "Area = " + area(); }   // method có thân sẵn trong interface
}

class Circle implements IShape {
    double r;
    Circle(double r) { this.r = r; }
    public double area() { return 3.14 * r * r; }
}
```

- Java thường không đặt tiền tố `I` cho interface (`List`, `Runnable`).
  - Note giữ `IShape` để phân biệt với abstract class `Shape` ở [[D.1.2_Abstract_class]].

| Câu hỏi | Đáp |
| --- | --- |
| 1. (1) in gì? | `Area = 12.56`<br>`Circle` không viết `describe` → chạy default method của `IShape`; trong đó `area()` tới `Circle.area` |
| 2. (2) in gì? | `Area = 12.56`<br>Default method được **kế thừa xuống class** → gọi qua biến `Circle` được (mục 2)<br>C#: lỗi compile, method có thân trong interface không chép xuống class |
| 3. Thêm field `double r;` vào `IShape`? | ❌ `error: = expected`<br>Field trong interface ngầm `public static final` → bắt buộc gán, và thành hằng chung, không phải field của object (mục 3) |
| 4. Lúc chạy interface nằm ở đâu? | Có **Klass riêng** trong Metaspace, nạp một lần, mọi class cài nó dùng chung<br>Klass của class giữ danh sách interface + **itable** (mục 4) |
| 5. Trong `describe`, `area()` có `this` không? | Có: `area()` = `this.area()`<br>`this` là chính object `Circle`, nhưng khai báo kiểu `IShape` |
| 6. `IShape s = new Circle2(2);` thì `this` trong `describe` là `Circle2`? | Trỏ tới object `Circle2`: `this.getClass()` ra `Circle2`<br>Nhưng vẫn khai báo `IShape` → `this.r` lỗi `error: cannot find symbol` |
| 7. `IShape` có `default String c() { return "IShape.c"; }`, `Circle` có `public String c() { return "Circle.c"; }`: `s.c()`, `c.c()` ra gì? | Cả hai ra `Circle.c` (mục 6): method cùng chữ ký của class override default<br>Lúc chạy `s.c()` tra itable, `c.c()` tra vtable |
| 8. `Circle` viết `double area()` không có `public`? | ❌ `error: area() in Circle cannot implement area() in IShape`<br>kèm dòng `attempting to assign weaker access privileges; was public`<br>Method của interface ngầm `public` (mục 2) |

## 2. Default method (Java 8)

- Method có thân viết trong interface, đánh dấu bằng `default`; class cài interface không viết lại cũng được.
- ⭐ Default method **được kế thừa xuống class**, như method thường của lớp cha.
  - `c.describe()` (`c` khai báo `Circle`) → javac tìm trong `Circle`, các lớp cha, **và các interface `Circle` cài** → thấy `IShape.describe` → compile được.
  - Lại là quy tắc C.1: lúc compile chỉ có **kiểu khai báo**.
  - Khác ở chỗ: kiểu `Circle` "có" cả method kế thừa từ interface.
  - C#: ngược lại, method có thân trong interface không chép xuống class → chỉ gọi được qua biến kiểu interface.
- ⭐ Luật **"class wins"**: code mặc định chỉ chạy khi class (hoặc lớp cha của nó) **không có** method cùng chữ ký.
  - Class tự viết method cùng chữ ký → override default, gọi qua biến nào cũng ra bản của class (mục 6).
  - Hệ quả: default method không thay được method của `Object`: `default String toString()` → `error: default method toString in interface IShape overrides a member of java.lang.Object` (mọi class đã có `toString` từ `Object` → default không bao giờ chạy).
- ⭐ Mục đích: thư viện thêm method vào interface ở bản mới mà **không làm hỏng các class đã cài** interface đó.
  - Trước Java 8: thêm method vào interface → mọi class cài nó lỗi compile khi build lại.
    - Không build lại → `AbstractMethodError` lúc gọi method mới.
  - Java 8 dùng chính cách này để thêm `Iterable.forEach`, `Collection.stream`, `Collection.removeIf`, `List.sort`, `Map.getOrDefault` mà không vỡ code cũ.
  - Cùng loại chuyện thư viện lên bản mới ở C.2, C.3.
  - Abstract class làm được việc này từ trước, bằng method có thân → [[D.1.2_Abstract_class]] mục 3.
- Giá của việc kế thừa xuống class:
  - trùng chữ ký với method class đã có → class thắng, default **im lặng không chạy**, dù hai bên có thể khác nghĩa;
  - default không biết invariant của class cài: Bloch (*Effective Java* Item 21) — `removeIf` mặc định không đồng bộ, phá `SynchronizedCollection` của Apache Commons vốn khoá mọi method;
  - class cài 2 interface cùng có default trùng chữ ký → lỗi compile, class phải tự override ([[D.2_Da_ke_thua]] mục 3, mục 4).
- Trong thân default method chỉ dùng được member của interface (và của `Object`).
  - Không có field (mục 3) → chỉ tính toán từ method khác (`describe` gọi `area`), không giữ dữ liệu riêng.

### `public` ngầm, `static` và `private` method

- Method không thân trong interface ngầm `public abstract`; default / `static` method ngầm `public`.
- Class cài phải để method `public`: bỏ `public` (package-private) → `error: area() in Circle cannot implement area() in IShape` + `attempting to assign weaker access privileges; was public`.
- `static` method trong interface: gọi bằng `IShape.m()`; **không** kế thừa xuống class cài hay interface con → gọi qua class / object cài là lỗi compile.
- `private` method (Java 9): code phụ dùng chung giữa các default method; class cài không thấy.
- Không có `protected`, không `final` cho method interface → không khoá được default method (abstract class thì được).

## 3. Interface không có field instance

- Thêm `double r;` vào interface → ❌ `error: = expected`.
  - Field trong interface ngầm `public static final` → bắt buộc gán giá trị.
  - `double R = 2;` compile được nhưng là **hằng** của interface (`IShape.R`), mọi object dùng chung, không đổi được.
- Lý do "interface chỉ có chữ ký method" **sai từ Java 8**: `describe` ở trên có thân.
- ⭐ Lý do thật: interface **không có phần bộ nhớ trong object**.
  - Vị trí (offset) field trong object chốt theo chuỗi kế thừa class: field của cha giữ nguyên offset ở mọi lớp con, field của con xếp thêm vào.
  - Chuỗi kế thừa class chỉ có một đường → offset mỗi field cố định.
  - Một class cài được nhiều interface, interface không nằm trong chuỗi đó → field của interface không có chỗ cố định để đặt.
- Không có field instance → không có constructor (không có gì để khởi tạo).
- Cần dữ liệu → khai báo method trừu tượng, vd `double r();` → class tự cấp (Java không có property).
- Java 8 cho đa kế thừa **behavior** (default method) nhưng vẫn cấm đa kế thừa **state** (field instance).
- Abstract class nằm trong chuỗi kế thừa nên có field, constructor: [[D.1.2_Abstract_class]].

## 4. Interface trong HotSpot: Klass riêng, itable

- Interface cũng là một kiểu → khi nạp, JVM dựng cho nó một **`InstanceKlass` riêng** trong Metaspace.
  - Dựng một lần, mọi class cài nó dùng chung.
  - Mỗi method có `Method*` riêng: `area` (abstract, không code), `describe` (default, có code).
- Klass của class **không chép** method của interface, chỉ giữ thêm:
  - **danh sách interface đã cài** (kể cả interface cha của chúng) → `instanceof` / ép sang interface kiểm tra ở đây;
  - **itable**: mỗi interface đã cài một khối; trong khối, mỗi method của interface một ô trỏ tới `Method*` sẽ chạy.
- `Circle.area` là method virtual như mọi instance method Java (C.2) → có ô trong vtable của `Circle`.
  - itable ô (`IShape`, `area`) trỏ tới đúng method đó.
- Default method mà class không tự viết (`describe`) được thêm một ô vào **vtable** của class → gọi qua biến `Circle` (2) đi đường vtable như method thường.

```
object Circle: header (mark word + klass pointer) + field r = 2.0
klass pointer ──► InstanceKlass Circle (Metaspace)
                    ├─ vtable: (method của Object: equals, hashCode, toString, …), area → Circle.area, describe → IShape.describe (default)
                    ├─ danh sách interface: → InstanceKlass IShape
                    └─ itable, khối IShape: area → Circle.area · describe → IShape.describe (default)
InstanceKlass IShape (dùng chung)
                    └─ Method*: area (abstract, không code) · describe (default, có code)
```

- ⭐ Vì sao cần itable, không dùng chỉ số vtable như virtual thường:
  - Virtual thường (C.1): lớp con chép vtable của cha, giữ nguyên chỉ số → một method có **một chỉ số vtable** đúng cho mọi lớp con.
  - Interface: class ở tầng nào cũng cài được, một class cài được nhiều interface → mỗi class đặt `area` ở chỉ số vtable khác nhau, không có chỉ số chung.
  - Trong một interface thì thứ tự method cố định → mỗi method có **chỉ số trong khối** cố định; chỉ vị trí khối là khác nhau giữa các class.
- Chỗ gọi `s.area()` chỉ ghi "gọi `IShape.area`" (tham chiếu tượng trưng); lúc chạy JVM tìm khối `IShape` trong itable của class thật → lấy ô `area`.
- Gọi qua interface thêm bước tìm khối so với virtual thường.
  - JIT cache kết quả ngay tại chỗ gọi (inline cache) → các lần sau gần nhanh bằng virtual thường.
- Đường đi của (1) `s.describe()`:
  1. object → klass pointer → `InstanceKlass Circle` → itable, khối `IShape`, ô `describe` → `Method*` của `IShape.describe` (`Circle` không tự viết).
  2. Trong `describe`, `area()` = `this.area()`, `this` khai báo `IShape` → lại đi đường interface → ô `area` → chạy `Circle.area`.
- Đường đi của (2) `c.describe()`: chỗ gọi ghi "gọi `Circle.describe`" → JVM resolve ra default `IShape.describe` + chỉ số vtable của nó trong `Circle` → ô đó trỏ code default.
- Mức cần nắm: interface có Klass riêng; class giữ danh sách interface + itable; gọi qua interface tra thêm bước tìm khối; default method có ô trong vtable của class.
- Chi tiết cài đặt (HotSpot): itable nằm ngay sau vtable trong `InstanceKlass`, gồm bảng offset (interface → vị trí khối) + các khối `Method*`; tìm khối bằng cách quét bảng offset.

## 5. `this` trong default method

- Instance method nhận `this` là **tham số ẩn**, luôn ở vị trí đầu ([[0.1_Class_va_object]] mục 3).
  - Chữ `default` của default method không liên quan: Java không có tham số mặc định (`void f(int x = 5)` không có, dùng overload thay).
- Trong thân method, viết trơn `area()` / `r` = `this.area()` / `this.r`.
- ⭐ Tách 2 vế:
  - **Giá trị** của `this`: bên gọi copy reference trong biến trước dấu chấm vào `this` (quy tắc copy A.1.1) → luôn là object thật; runtime không "ghép" gì cho `this`.
  - **Kiểu khai báo** của `this`: nơi viết method, chốt lúc compile → quyết định trong thân gọi được member nào.
- Thứ runtime chọn theo object thật là **chạy code nào** (vtable / itable), rồi truyền chính reference đó làm `this` cho code được chọn.
- Ví dụ (1): một object, ba biến trỏ tới nó:
  - `s`: khai báo `IShape`;
  - `this` trong `describe`: khai báo `IShape` → không viết được `this.r` (`IShape` không có `r`);
  - `this` trong `Circle.area`: khai báo `Circle` → `r` = `this.r`, đọc ra `2.0`.
- Gọi qua biến `Circle` (2) cũng vậy: `this` trong `describe` vẫn khai báo `IShape`, vì kiểu của `this` theo nơi viết method, không theo biến bên gọi.
- Object là class khác cũng cài `IShape` (vd `IShape s = new Circle2(2); s.describe();`):
  - `this` trong `describe` trỏ tới object `Circle2` → `this.getClass()` ra `Circle2` (đọc klass pointer = kiểu thật).
  - Nhưng `this` vẫn khai báo `IShape` → không gọi được member riêng của `Circle2` (`this.r` → `error: cannot find symbol`).
  - `describe` compile một lần cùng `IShape`, lúc chưa có `Circle2` nào.
  - `this` chỉ mang kiểu `Circle2` trong code do chính `Circle2` viết (`Circle2.area`, hoặc `Circle2.describe` nếu tự viết).
- Giống `this` trong method của lớp cha ([[C.1_Static_dispatch_va_dynamic_dispatch]] mục 2): cùng object, nhưng là biến khác, mang kiểu khai báo của nơi viết method.

## 6. Class viết trùng method default của interface

```java
class Lab {
    public static void main(String[] args) {
        IShape s = new Circle();
        Circle c = new Circle();
        System.out.println(s.c());   // Circle.c
        System.out.println(c.c());   // Circle.c
    }
}

interface IShape {
    default String c() { return "IShape.c"; }
}

class Circle implements IShape {
    @Override public String c() { return "Circle.c"; }   // cùng chữ ký → override default
}
```

- `Circle.c` cùng chữ ký (tên + kiểu tham số) với `IShape.c` → là override của default method; `@Override` hợp lệ, không bắt buộc.
- Lúc nạp `Circle`, JVM ghép **một lần** theo tên + chữ ký:
  - itable ô (`IShape`, `c`) → `Circle.c`;
  - vtable ô `c` → `Circle.c` (không thêm ô cho default vì class đã tự có).
- Compile chốt theo kiểu khai báo:
  - `s.c()` → "gọi `IShape.c`" → lúc chạy tra itable → `Circle.c`; code default không dùng tới.
  - `c.c()` → "gọi `Circle.c`" → method virtual → tra vtable → `Circle.c`.
- Code default của interface chỉ chạy khi class và các lớp cha **không có** method cùng chữ ký (như `describe`).
  - Lớp cha có sẵn `public String c()` → cũng thắng default ("class wins" tính cả lớp cha).
- ⚠️ Java không có kiểu "che" như `new` của C# → biến kiểu interface hay kiểu class đều ra bản của class.
- `Circle.c` là method virtual bình thường → lớp con của `Circle` override tiếp được; muốn khoá thì `final`.
- Không có cách nào ra 2 bản khác nhau:
  - chữ ký khác (khác kiểu tham số) → là overload, không phải override → `s.c()` chạy code default;
  - cùng chữ ký nhưng không `public` → không im lặng như C#, mà lỗi compile weaker access (mục 2);
  - Java không có explicit interface implementation (bản riêng cho từng interface) → [[D.2_Da_ke_thua]] mục 5.
- Sơ đồ đường đi: [[D.1.1_Default_trung_ten_mindmap.excalidraw|D.1.1_Default_trung_ten_mindmap]].
