# C.2.3 `abstract`

Liên quan: [[oop_learning_plan]] · Tách từ: [[C.2_Virtual_mac_dinh_va_Override]] · Trước: [[C.2.2_Final_va_devirtualization]] · Dùng ở: [[D.1.2_Abstract_class]]

> - `abstract` mở ô vtable **chưa có code**: không `new` được abstract class, lớp con concrete bắt buộc override.
> - Hai luật lúc compile bảo đảm không bao giờ gọi trúng ô trống.
> - Abstract class khai báo lại `abstract` một method cha đã có code (`toString`) → bắt lớp con viết lại.
> - Lớp con cũ không build lại gặp method abstract mới → `AbstractMethodError` lúc gọi.

## 1. `abstract`: ô vtable có, code chưa có

```java
class Lab {
    public static void main(String[] args) {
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
- "Abstract class không tạo object được" = không tạo object **có kiểu thật là `Shape`**.
  - Constructor, field, method thường của `Shape` vẫn chạy / vẫn nằm trong object `Square` (`new Square(2)` có gọi constructor `Shape` — C.4).
- Khai báo lại abstract che hẳn bản của `Object`: trong `Square` gọi `super.toString()` → `error: abstract method toString() in Shape cannot be accessed directly`.
- Thiếu `toString` → lỗi lúc compile, thay vì log / giao diện in ra chuỗi kiểu `Square@1b6d3586` (tên class + mã hash của `Object.toString`).

| | Ô có code mặc định? | Lớp con concrete |
| --- | --- | --- |
| method thường | có | override hay không tùy ý |
| `abstract` | không | **bắt buộc** override |
| khai báo lại `abstract` method cha đã có code | **bỏ** code đang có từ lớp cha | **bắt buộc** override lại |
