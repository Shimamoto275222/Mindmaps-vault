# C.5 Gọi virtual method trong constructor

Liên quan: [[oop_learning_plan]] · Trước: [[C.4_Thu_tu_khoi_tao]] · Sau: [[C.6_Ep_kieu]] · Nền: [[C.1_Static_dispatch_va_dynamic_dispatch#3. Klass và vtable]] · [[C.4_Thu_tu_khoi_tao]] (`super()` trước field initializer)

> - Klass pointer ghi lúc `new` cấp bộ nhớ, trước mọi constructor → trong constructor `Base`, object đã là `Derived`.
> - Constructor `Base` gọi method bị override → chạy bản của `Derived` khi `Derived` **chưa khởi tạo gì**.
> - Mọi field của `Derived` còn 0 / `null` / `false` — **kể cả field có initializer** (`String prefix = "Hello"` còn `null`), vì field initializer chạy sau `super()` (C.4).
> - Quy tắc: **không gọi method override được trong constructor**, kể cả gọi gián tiếp; chỉ gọi method `private` / `final` / `static`.
> - Lớp con cần tùy biến lúc khởi tạo → tham số constructor, factory method, hoặc (JDK 25 — Java 21 chưa có) gán field trước `super()`.

## 1. Ví dụ

```java
class Lab {
    public static void main(String[] args) {
        var d = new Derived("an");
    }
}

class Base {
    Base() {
        System.out.println("Base ctor");
        describe();
    }

    void describe() { System.out.println("Base.describe"); }
}

class Derived extends Base {
    String prefix = "Hello";
    final String name;
    int size = 3;

    Derived(String name) {
        this.name = name;
        System.out.println("Derived ctor");
    }

    @Override
    void describe() { System.out.println("Derived.describe: prefix=" + prefix + ", name=" + name + ", size=" + size); }
}
```

```
Base ctor
Derived.describe: prefix=null, name=null, size=0    ← Derived chưa chạy dòng nào
Derived ctor
```

| Câu hỏi | Đáp |
| --- | --- |
| 1. `Base()` gọi `describe()` → bản nào? | `Derived.describe`: klass pointer đã trỏ `Klass` `Derived` từ lúc cấp bộ nhớ → tra vtable ra bản override (C.1) |
| 2. `prefix` có initializer `= "Hello"`, sao còn `null`? | Field initializer của `Derived` chạy **sau** khi `super()` trả về (C.4) — lúc `describe()` chạy nó chưa tới lượt.<br>C#: field initializer chạy trước `base()` → in `prefix=Hello` |
| 3. Vì sao `name` là `null`, `size` là 0? | Chưa ai gán: thân `Derived(...)` và initializer `size = 3` đều chạy sau `Base()`.<br>Giá trị đang thấy có sẵn từ lúc cấp bộ nhớ |
| 4. Đổi thành `final String prefix = "Hello";` thì sao? | In `prefix=Hello`: field `final` + giá trị hằng = **hằng compile-time** → javac chép thẳng `"Hello"` vào chỗ dùng, không đọc field |
| 5. `prefix=null` hay `prefix=` (rỗng)? | `prefix=null`: Java nối chuỗi với reference `null` ra chữ `"null"`.<br>C#: `"a" + null` → `"a"` (null thành chuỗi rỗng) |

## 2. Vì sao nguy hiểm

- Override chạy trên object **chưa khởi tạo xong**.
  - `describe` viết `name.toUpperCase()` → `NullPointerException` ngay trong `new`.
  - Field `final` vẫn bị thấy 2 giá trị: `null` rồi `"an"`.
- Hai bên không biết nhau:
  - Người viết `Base` không biết override đụng field nào.
  - Người viết `Derived` không biết `Base` gọi method đó trong constructor.
- Java nặng hơn C#: field initializer của lớp con cũng chưa chạy → **không field nào** của lớp con dùng được.
- Vì sao Java vẫn đặt `super()` trước field initializer: initializer được dùng `this`, gọi method, đọc field cha → phần cha phải khởi tạo xong trước.
- javac (JDK 21+) có lint `-Xlint:this-escape` cảnh báo constructor để lộ `this` ra ngoài trước khi lớp con khởi tạo xong (gọi method override được là một kiểu) — phải bật bằng tay.

## 3. Cách tránh

- Không gọi method override được trong constructor; gọi qua method `final` mà method đó lại gọi method override được → vẫn dính.
- Gọi an toàn: method `private`, `final`, `static`, mọi method của `final class` (C.2).
- Lớp con cần tùy biến lúc khởi tạo → truyền qua tham số constructor (`super(x)`), lớp cha tự lưu.
- JDK 25 (flexible constructor bodies): gán field **trước** `super()` — Java 21 báo `error: call to super must be first statement in constructor`:

```java
Derived(String name) {
    this.name = name;              // trước super(): Base() gọi describe() đã thấy name = "an"
    super();
    System.out.println("Derived ctor");
}
```

- Trước `super()` chỉ được gán field **chưa có initializer**; chưa được đọc field / gọi method của object.
  - `prefix = "Hello"` có initializer → vẫn chạy sau `super()`, vẫn `null` lúc `Base()` gọi `describe()`.
- Factory method: constructor chỉ gán field; bước cần gọi method override được → gọi sau khi `new` xong:

```java
static Derived create(String name) {
    var d = new Derived(name);
    d.init();                      // object đã khởi tạo xong mới gọi
    return d;
}
```

- Constructor để `private` (hoặc không `public`) → bên ngoài buộc đi qua `create`, không quên gọi `init()`.
