# D.4 Liskov Substitution Principle

Liên quan: [[oop_learning_plan]] · Trước: [[D.3_Composition_over_inheritance]] · Sau: [[D.5_Coupling_va_cohesion]] · Nền: [[C.1_Static_dispatch_va_dynamic_dispatch]]

> - LSP: subtype được đổi implementation, **không được đổi contract** của supertype.
> - Contract = cái method cam kết với bên gọi; implementation = cách làm bên trong.
> - javac chỉ kiểm chữ ký → vi phạm LSP không lỗi compile, chỉ ra sai.
> - Interface chung chỉ chứa method mà mọi class cài giữ được **contract**; implementation mỗi class tự viết.
> - Sửa = thu hẹp contract của supertype về phần subtype giữ được: immutable (giữ is-a), tách interface (mất is-a), hoặc bỏ class con.

## 1. Ví dụ

```java
class Lab {
    public static void main(String[] args) {
        Rectangle r = new Square(2);
        resize(r);
        System.out.println(r.area());   // (a)
    }

    static void resize(Rectangle r) {   // client code: mong area = 20
        r.setWidth(5);
        r.setHeight(4);
    }
}

class Rectangle {
    protected int width, height;
    Rectangle(int w, int h) { width = w; height = h; }
    void setWidth(int w)  { width = w; }
    void setHeight(int h) { height = h; }
    int area() { return width * height; }
}

class Square extends Rectangle {
    Square(int side) { super(side, side); }
    @Override void setWidth(int w)  { width = w; height = w; }
    @Override void setHeight(int h) { width = h; height = h; }
}
```

| Câu hỏi | Đáp |
| --- | --- |
| 1. (a) in gì? | `16`: `r` khai báo `Rectangle`, object thật `Square` → chạy `Square.setWidth` / `setHeight` |
| 2. Lỗi ở đâu? javac báo gì? | Ở `Square extends Rectangle`; javac không báo (mục 2) |
| 3. Sửa thế nào? | Bỏ kế thừa, interface chung chỉ có `area()` (mục 3) |
| 4. Interface `Resizable` có `setWidth` / `setHeight` cho cả hai cùng cài? | Vẫn `16` (mục 3) |
| 5. Bản immutable (`withWidth` / `withHeight` trả object mới): `r.withWidth(5).withHeight(4).area()`, `r.area()`? Vi phạm LSP không? | `20`, `4`; không vi phạm: không method nào đổi object → invariant của `Square` giữ được (mục 3) |

## 2. Contract

- Contract = cam kết với bên gọi, nhìn từ ngoài:
  - precondition: bên gọi lo (vd `w > 0`);
  - postcondition: method lo sau khi gọi (vd `setWidth` xong `height` không đổi);
  - invariant: object luôn giữ đúng.
- Implementation = cách làm bên trong (`width = w` hay `dims[0] = w`) → bên gọi không được dựa vào.
- Chữ ký là phần contract duy nhất javac kiểm; phần còn lại nằm trong Javadoc.
- `Square.setWidth` đổi cả `height` → vi phạm postcondition → `resize` vỡ dù code đúng.
- Is-a xét theo contract, không theo đời thực: hình vuông toán học không có thao tác "đổi width".
- Bẫy: dựa vào thứ quan sát được nhưng không có trong contract (Hyrum's Law) — JDK cố tình xáo thứ tự duyệt `Set.of` mỗi lần chạy JVM.
- Nguồn gốc: Barbara Liskov (1987), Liskov–Wing (1994); Design by Contract của Bertrand Meyer (Eiffel); bài toán `Square` / `Rectangle` còn gọi là **circle–ellipse problem**.

## 3. Sửa thiết kế

- Gốc lỗi: contract "đổi width trên chính object" xung đột invariant `width == height` của `Square` → lỗi do **mutation**, không do is-a.
- Cách 1 — immutable: bỏ setter, `withWidth` / `withHeight` trả object mới → giữ is-a, `Square extends Rectangle` hợp lệ.
  - Bẫy: override `withWidth` trả `Square` → đổi cả height → lại vi phạm.
- Cách 2 — tách interface: `interface Shape { int area(); }`, `Rectangle` / `Square` `final` cùng cài, không kế thừa nhau → mất is-a.
  - `area()` lên interface vì **contract** chung; implementation khác (`width * height`, `side * side`).
  - Setter có contract riêng → ở lại class; truyền `Square` vào `resize(Rectangle)` → `error: method resize in class Lab cannot be applied to given types;`.
  - ❌ `Resizable` có setter → vẫn `16`: contract đi theo method; `final` không gỡ is-a.
- Cách 3 — không tạo `Square`: `Rectangle` có `isSquare()` / factory `Rectangle.square(2)`.
- Chọn: value object → immutable (Bloch Item 17); cần mutation → tách interface; "vuông" không có behavior riêng → cách 3.
- JDK: `java.time` immutable (`withDayOfMonth` trả object mới); Collections chọn weaker contract ("optional operation" → `UnsupportedOperationException`) để tránh bùng nổ interface.
- Gom code chung là chuyện implementation, quyết định riêng (D.1, D.3).

## 4. So với D.3

- Cùng cơ chế: kiểu khai báo là lớp cha, object thật là lớp con → dynamic dispatch chạy code lớp con.
- D.3: lớp cha đổi implementation detail → lớp con vỡ.
- D.4: lớp con đổi contract → client code vỡ.
- Bên nào sai do contract quyết định: `Collection.add` cho phép trả `false` → `HashSet` bỏ phần tử trùng vẫn hợp lệ.
