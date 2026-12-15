# C.2.2 `final` và devirtualization

Liên quan: [[oop_learning_plan]] · Tách từ: [[C.2_Virtual_mac_dinh_va_Override]] · Trước: [[C.2.1_Final_class_va_sealed]] · Sau: [[C.2.3_Abstract]] · Nền: [[C.1_Static_dispatch_va_dynamic_dispatch#3. Klass và vtable]] (CHA, inline cache) · Bytecode: [[C.1.1_Bytecode_invokevirtual_invokespecial]]

> - **Devirtualization** = JIT biết chắc (hoặc đoán có rào chắn) method nào chạy → bỏ bước tra vtable, gọi thẳng, inline.
> - `final` class / method → ngôn ngữ **bảo đảm** chỉ có một bản code, không cần đoán.
> - Không `final`: JIT HotSpot vẫn gọi thẳng + inline được nhờ **CHA** (sai thì deoptimize) hoặc **profile** chỗ gọi.
> - ⇒ Trong HotSpot `final` chủ yếu là công cụ thiết kế, không phải công cụ tăng tốc.

## 1. `final` và hiệu năng: devirtualization

```java
class Lab {
    public static void main(String[] args) {
        System.out.println(areaOf(new Circle(1)));
        System.out.println(areaOfCircle(new Circle(1)));
        System.out.println(areaOfSquare(new Square(2)));
    }

    static double areaOf(Shape s) { return s.area(); }          // (1)
    static double areaOfCircle(Circle c) { return c.area(); }   // (2)
    static double areaOfSquare(Square q) { return q.area(); }   // (3)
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
- ⭐ Hệ quả: trong HotSpot, `final` chủ yếu là công cụ **thiết kế** (khóa behavior — [[C.2_Virtual_mac_dinh_va_Override]] mục 3; giữ invariant — [[C.2.1_Final_class_va_sealed]]); phần hiệu năng CHA + inline cache đã lo gần hết.
