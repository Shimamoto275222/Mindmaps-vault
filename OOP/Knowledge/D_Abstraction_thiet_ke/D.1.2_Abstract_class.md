# D.1.2 Abstract class

Liên quan: [[oop_learning_plan]] · Tách từ: [[D.1_Interface_va_abstract_class]] · Trước: [[D.1.1_Interface]] · Nền: [[C.2_Virtual_mac_dinh_final_abstract]] (`abstract`: ô vtable có, code chưa có), [[C.1_Static_dispatch_va_dynamic_dispatch]] (vtable)

> - Abstract class nằm **trong chuỗi kế thừa** → có field, constructor như class thường.
> - Method thường của nó được lớp con **kế thừa thành member** → gọi qua biến kiểu lớp con được (default method của interface cũng vậy).
> - Khác interface ở: field, constructor, method `protected` / package-private, method `final` khoá khung.
> - Giá: một class chỉ `extends` được **một** class.
> - Thêm method ở bản mới: `abstract` → vỡ mọi lớp con (build lại: lỗi compile; không build lại: `AbstractMethodError` lúc gọi); method có thân → không vỡ.
> - Lớp còn có lớp con thì nên abstract, không concrete: chặn `new` lớp cha vô nghĩa, ép lớp con viết phần riêng ngay lúc compile.

## 1. Ví dụ

`IShape` ở [[D.1.1_Interface]] mục 1 đổi thành abstract class:

```java
class Lab {
    public static void main(String[] args) {
        Circle c = new Circle(2);
        System.out.println(c.describe());   // Area = 12.56
    }
}

abstract class Shape {
    public String describe() { return "Area = " + area(); }   // method thường, có thân
    public abstract double area();                            // không thân, lớp con bắt buộc override
}

class Circle extends Shape {
    double r;
    Circle(double r) { this.r = r; }
    @Override public double area() { return 3.14 * r * r; }
}
```

| Câu hỏi | Đáp |
| --- | --- |
| 1. Đổi `IShape` thành `abstract class Shape`: `c.describe()` qua biến `Circle`? | Chạy, in `Area = 12.56`: `describe` được kế thừa thành member của `Circle` (giống default method ở D.1.1)<br>Khác: thêm field, constructor vào `Shape` được |
| 2. `Exporter` ([[D.1_Interface_va_abstract_class]] mục 1) bản 2.0 thêm `protected abstract boolean validate(String data);`? | Build lại → lỗi compile ở mọi lớp con chưa override (`error: … is not abstract and does not override abstract method validate(String) in Exporter`)<br>Không build lại → `AbstractMethodError` lúc gọi `validate`<br>Không vỡ: `protected boolean validate(String data) { return true; }` (mục 3) |
| 3. Cần chung dữ liệu + behavior, sao không dùng lớp cha concrete? | Concrete phải có thân giả cho phần chưa có nghĩa → lỗi dời sang lúc chạy (mục 4)<br>Abstract: `new Shape()` → `error: Shape is abstract; cannot be instantiated`<br>Quên override → `error: Circle is not abstract and does not override abstract method area() in Shape` |

## 2. Nằm trong chuỗi kế thừa

- Abstract class nằm **trong chuỗi kế thừa** → có field, constructor như class thường.
  - Field của nó có offset cố định trong object, giữ nguyên ở mọi lớp con.
  - Interface nằm ngoài chuỗi nên không có field instance: [[D.1.1_Interface]] mục 3.
- Method thường của nó được lớp con **kế thừa thành member** → `c.describe()` qua biến `Circle` chạy được.
  - Default method của interface cũng được kế thừa xuống class ([[D.1.1_Interface]] mục 2) → chỗ khác nhau không nằm ở đây.
- Thứ chỉ abstract class có:
  - field instance + constructor;
  - method `protected` / package-private: giấu bước riêng khỏi bên ngoài (method interface ngầm `public`);
  - method `final`: khoá khung, lớp con không override được (default method không `final` được).
- Method `abstract`: ô vtable có, code chưa có ([[C.2_Virtual_mac_dinh_final_abstract]]):
  - lớp con không abstract bắt buộc override → thiếu thì `error: Circle is not abstract and does not override abstract method area() in Shape`;
  - không `new` được abstract class → `error: Shape is abstract; cannot be instantiated`.
- Abstract class không bắt buộc có method `abstract`: `abstract` ở class chỉ để chặn `new`.
- Giá: một class chỉ `extends` được một class → `Circle` không kế thừa thêm class nào khác được.

## 3. Thêm method ở bản mới mà không làm vỡ code cũ

- Thêm `protected abstract boolean validate(String data);` vào abstract class:
  - người dùng build lại → lỗi compile ở mọi lớp con chưa override (`… is not abstract and does not override abstract method validate(String) in Exporter`);
  - không build lại, chỉ thay file `.jar` thư viện (như C.3) → JVM vẫn nạp lớp con bình thường, ô vtable `validate` trỏ method abstract → chỉ khi **gọi** `validate` (vd `run()` bản 2.0 gọi nó) mới ném `AbstractMethodError`.
  - C#: CLR báo `TypeLoadException` ngay lúc nạp lớp con.
- ⭐ Không vỡ: method có thân mặc định `protected boolean validate(String data) { return true; }`.
  - Mọi instance method Java mặc định đã virtual → không cần từ khoá gì thêm.
  - Lớp con cũ không override → ô vtable giữ bản của cha (C.1) → chạy như cũ.
  - Lớp con cần kiểm tra thì override.
- Interface trước Java 8 không có cách tương đương → thêm method là mọi class cài đều lỗi.
  - Default method ([[D.1.1_Interface]] mục 2) sinh ra để lấp đúng chỗ này.

## 4. Vì sao lớp cha nên abstract, không concrete

- Dữ liệu + behavior chung đặt ở lớp cha concrete hay abstract đều dùng chung được như nhau.
- Khác ở 2 điểm: có cho `new` chính lớp cha không, có ép lớp con viết phần riêng không.
- Quy tắc: Scott Meyers, *More Effective C++* Item 33 — "Make non-leaf classes abstract": lớp còn có lớp con thì nên abstract.
- Khung cố định ở lớp cha + các bước riêng để lớp con điền (`run()` gọi `load` / `write`) = mẫu **Template Method** (GoF).
  - JDK: `AbstractList` — lớp con chỉ viết `get(int)` + `size()`, khung `iterator()`, `indexOf`, `contains`, `equals`… có sẵn, đều gọi lại `get` / `size`.

```java
class Lab {
    public static void main(String[] args) {
        new Exporter("a.txt").run();   // compile được → nổ lúc chạy
    }
}

class Exporter {                                         // concrete: phần chưa có nghĩa vẫn phải có thân
    protected final String fileName;
    Exporter(String fileName) { this.fileName = fileName; }

    public final void run() { String data = load(); write(data); }
    protected String load() { return ""; }               // thân giả
    protected void write(String data) { throw new UnsupportedOperationException(); }
}
```

- Lớp cha concrete → phần chưa có nghĩa phải viết thân giả → lỗi dời từ lúc compile sang lúc chạy:
  - `new Exporter(...)` vô nghĩa: abstract → `error: Exporter is abstract; cannot be instantiated`; concrete → compile được, chạy mới ném `UnsupportedOperationException`.
  - Lớp con quên override `load`: abstract → lỗi compile "is not abstract and does not override abstract method"; concrete → im lặng chạy thân giả.
  - Cùng tinh thần fail fast ở C.6: lỗi lúc compile tốt hơn lỗi lúc chạy.
- Lớp cha concrete hợp lý khi **tự nó có nghĩa**, có behavior mặc định dùng được:
  - `Exception` concrete: `new Exception("lỗi")` có nghĩa, lớp con chỉ thêm chi tiết;
  - `InputStream` abstract (`read()` abstract): "đọc từ một stream chung chung" vô nghĩa, phải là `FileInputStream` / `ByteArrayInputStream`.
- Abstract dù không có method `abstract` nào: `java.awt.event.MouseAdapter` toàn method rỗng, `abstract` chỉ để chặn `new MouseAdapter()` vô nghĩa — lớp con override method mình cần.
- Class không thiết kế cho kế thừa → đừng làm lớp cha, khoá bằng `final` (vd `String`, `Integer`).
  - Joshua Bloch, *Effective Java* Item 19: "Design and document for inheritance or else prohibit it".
  - Java cần chú ý hơn C#: mọi method mặc định virtual → class không `final` là mở cho override khắp nơi (D.3).
- Giá của abstract:
  - không `new` trực tiếp được → thử nhanh / viết test phải tạo lớp con (hoặc anonymous class `new Shape() { … }`);
  - đã phát hành dạng concrete rồi đổi sang abstract → thay đổi gây vỡ (mọi chỗ `new Base()` lỗi).
- Constructor của abstract class để `protected`: chỉ lớp con gọi; `public` đọc dễ hiểu nhầm là `new` được.
- Lớp cha chung + interface riêng như `AbstractExporter` + `Exporter` ([[D.1_Interface_va_abstract_class]] mục 3) là skeletal implementation: `AbstractList` + `List`, `AbstractMap` + `Map`.
