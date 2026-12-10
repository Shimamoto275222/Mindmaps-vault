# C.4 Thứ tự khởi tạo

Liên quan: [[oop_learning_plan]] · Trước: [[C.3_Overloading_va_overriding]] · Sau: [[C.5_Goi_virtual_method_trong_constructor]] · Nền: [[0.1_Class_va_object]] (static / instance, khởi tạo class) · Bytecode: [[C.1.1_Bytecode_invokevirtual_invokespecial]] (constructor `Dog()`)

> - Tạo object: cấp bộ nhớ (field = 0 / `null` / `false`, ghi klass pointer) → constructor chạy 3 bước: `super(...)` → field initializer + instance initializer block (theo thứ tự viết) → phần còn lại của thân.
> - ⇒ Cả field initializer lẫn thân constructor đều chạy từ **cha xuống con**.
> - Không ghi `super(...)` / `this(...)` → javac tự thêm `super()`.
> - `this(...)` gọi constructor khác cùng class; constructor gọi `this(...)` **không** chạy field initializer — chỉ constructor gọi `super(...)` mới chạy.
> - Khởi tạo class (static field initializer + `static { }`, theo thứ tự viết) chạy tối đa 1 lần, khi class được **dùng chủ động lần đầu**.
> - Khởi tạo class nối chuỗi lên cha: **lớp cha khởi tạo trước** lớp con.
> - Java không có object initializer `{ Name = … }` như C#.

## 1. Ví dụ

```java
class Lab {
    public static void main(String[] args) {
        System.out.println("--- A");
        String tag = Derived.TAG;         // đọc static field
        System.out.println("--- B");
        new Derived(5);
    }
}

class L {
    static String log(String s) { System.out.println(s); return s; }
}

class Base {
    static String sb = L.log("Base: static field");
    static { L.log("Base: static block"); }

    String fb = L.log("Base: field");
    { L.log("Base: instance block"); }
    Base(int x) { L.log("Base: ctor(" + x + ")"); }
}

class Derived extends Base {
    static final String TAG = L.log("Derived: static field");   // gọi method → không phải hằng compile-time
    static { L.log("Derived: static block"); }

    String fd = L.log("Derived: field");
    Derived() { super(1); L.log("Derived: ctor()"); }
    Derived(int x) { this(); L.log("Derived: ctor(" + x + ")"); }
}
```

```
--- A
Base: static field        ← Derived.TAG: khởi tạo class Derived → lớp cha Base trước
Base: static block
Derived: static field
Derived: static block
--- B                     ← Derived(int) có this() → không chạy field initializer, gọi Derived()
Base: field               ← Derived() gọi super(1) → Base(int): super() ngầm, rồi field initializer
Base: instance block
Base: ctor(1)             ← phần còn lại thân Base(int)
Derived: field            ← super(1) xong → field initializer của Derived
Derived: ctor()           ← thân Derived()
Derived: ctor(5)          ← thân Derived(int)
```

| Câu hỏi | Đáp |
| --- | --- |
| 1. Phần A sao có dòng của `Base`, lại in trước `Derived`? | Khởi tạo class `Derived` bắt buộc khởi tạo lớp cha `Base` trước (nếu chưa).<br>C#: static không nối chuỗi lên cha → phần A chỉ có `Derived` |
| 2. Phần B sao không còn dòng static? | Đã chạy ở A; khởi tạo class tối đa 1 lần |
| 3. Sao `Derived: field` in sau mọi dòng của `Base`? | Field initializer của `Derived` nằm **sau** lời gọi `super(1)` trong `Derived()`.<br>C#: ngược lại, field initializer chạy trước `base(1)` |
| 4. `Derived: field` in mấy lần? | 1 lần: `Derived(int)` gọi `this()` → không được chép field initializer |
| 5. Bỏ `super(1)` thì sao? | ❌ `error: constructor Base in class Base cannot be applied to given types;`<br>javac tự thêm `super()` nhưng `Base` chỉ có `Base(int)` |

## 2. Field initializer và initializer block là code

- Field initializer (`String fd = L.log(...)`) và instance initializer block (`{ ... }` trong thân class) không tự chạy.
- javac chép chúng, theo thứ tự viết, vào **mọi constructor gọi `super(...)`** (tường minh hoặc ngầm), ngay **sau** lời gọi `super(...)`.
  - Constructor gọi `this(...)` không được chép.
- Static field initializer + `static { }` → javac gộp theo thứ tự viết thành một method khởi tạo class (`<clinit>`).

```java
// javac sinh ra (ý tưởng)
Derived()      { super(1); fd = L.log("Derived: field"); L.log("Derived: ctor()"); }
Derived(int x) { this(); L.log("Derived: ctor(" + x + ")"); }   // không có fd = ...
static <clinit>() { TAG = L.log("Derived: static field"); L.log("Derived: static block"); }
```

| Bước | Constructor | Khởi tạo class |
| --- | --- | --- |
| 1 | `super(...)` hoặc `this(...)` | Lớp cha khởi tạo trước, nếu chưa (JVM lo, không nằm trong `<clinit>`) |
| 2 | Field initializer + instance block, theo thứ tự viết<br>Bỏ bước này nếu có `this(...)` | Static field initializer + `static { }`, theo thứ tự viết |
| 3 | Phần còn lại của thân | — |

- Field initializer chạy mỗi lần `new` → `List<Item> items = new ArrayList<>();` cho mỗi object một list riêng.
- Chạy sau `super()` → object cha đã khởi tạo xong → field initializer dùng được `this`, field khai báo phía trên, method.
  - `String b = a + "x";` (`a` là field khai báo phía trên) → hợp lệ (C#: lỗi compile).
  - Dùng tên trần của field khai báo **phía dưới** → `error: illegal forward reference`.
- Thân constructor ghi đè giá trị của field initializer, nhưng field initializer vẫn chạy.
  - ⚠️ `items = new ArrayList<>();` + thân gán `items = new ArrayList<>(1000);` → mỗi `new` tạo 2 list, list đầu thành rác.
- Field không có `= ...` → không chạy code; 0 / `null` / `false` có sẵn từ lúc cấp bộ nhớ (0.1).

## 3. `super(...)`, `this(...)` và default constructor

```java
Point() { this(0, 0); }                              // gọi constructor khác cùng class
Point(int x, int y) { this.x = x; this.y = y; }      // constructor chính: ngầm super()
```

| Cách viết | Gọi |
| --- | --- |
| `super(...)` | Constructor lớp cha |
| `this(...)` | Constructor khác cùng class, chọn overload theo đối số (C.3) |
| Không ghi | javac tự thêm `super()` |

- Constructor được gọi chạy trọn vẹn → rồi mới tới phần sau của constructor gọi nó.
- Mỗi constructor ghi tối đa 1 lời gọi `super(...)` / `this(...)`; gọi vòng tròn → `error: recursive constructor invocation`.
- Java 21: lời gọi đó bắt buộc là câu lệnh đầu tiên — viết lệnh trước `super()` → `error: call to super must be first statement in constructor`.
  - JDK 25 (flexible constructor bodies, Java 21 chưa có) cho viết lệnh **trước** nó: kiểm tra tham số, tính giá trị, gán field chưa có initializer — nhưng chưa được dùng `this` theo cách khác → ứng dụng ở [[C.5_Goi_virtual_method_trong_constructor]] mục 3.
- Object con chứa field của cha (0.1) → không có cách tạo object con mà bỏ qua constructor cha.
- `this(...)` khác từ khóa `this` (object hiện tại, 0.1).

| Bạn viết | javac sinh `X()`? |
| --- | --- |
| Không viết constructor nào | ✅ `X() { super(); }`, cùng mức truy cập với class |
| Chỉ `X(int x)` | ❌ → `new X()` và `super()` ngầm ở lớp con đều lỗi `constructor X in class X cannot be applied to given types;` |
| Chỉ `static { }` | ✅ static không tính |

- Lý do: viết `X(int x)` = muốn mọi object đều có `x`.

## 4. Khởi tạo class chạy khi nào

- Chạy khi class được **dùng chủ động lần đầu**; tối đa 1 lần:
  - `new X()`;
  - gọi static method;
  - đọc / ghi static field (trừ hằng compile-time);
  - reflection `Class.forName("X")`;
  - khởi tạo một lớp con của `X`.
- Nối chuỗi lên cha: khởi tạo `Derived` → `Base` trước (nếu chưa).
  - C#: static không nối chuỗi lên cha → `new Derived()` chạy static của con trước cha.
- Thời điểm xác định theo đặc tả (lười, lúc dùng lần đầu) — không phụ thuộc có viết `static { }` hay không.
- ⭐ Bẫy hằng: `static final String TAG = "x";` (giá trị hằng) → javac chép thẳng `"x"` vào chỗ đọc → đọc `Derived.TAG` **không** khởi tạo `Derived`.
  - Ví dụ ở mục 1 dùng `L.log(...)` để `TAG` không phải hằng.
- Đọc static field của cha qua tên lớp con (`Derived.sb`) → chỉ khởi tạo class **khai báo** field đó (`Base`), không khởi tạo `Derived`.
- JVM giữ khóa trong lúc khởi tạo class → an toàn đa luồng, chỉ một thread chạy `<clinit>` (nền của kiểu singleton lười "holder class").
- `static { }` ném exception → lần đầu `ExceptionInInitializerError`; các lần dùng sau → `NoClassDefFoundError` (class hỏng tới hết lần chạy).
- Vì sao field initializer chạy sau `super()`, và cái giá → [[C.5_Goi_virtual_method_trong_constructor]].

## 5. Không có object initializer

- C#: `new Derived { Name = "an" }` gán property sau khi constructor chạy xong; Java không có cú pháp này.
- Thay thế:
  - Giá trị constructor cần dùng (kiểm tra hợp lệ, tính field khác) → nhận qua **tham số constructor**.
  - Nhiều tham số tùy chọn → builder, vd `HttpRequest.newBuilder().uri(...).build()`.
  - Dữ liệu thuần → `record` + constructor (B.5).
- ⚠️ Trông giống nhưng khác hẳn: "double brace initialization".

```java
var list = new ArrayList<String>() {{ add("a"); add("b"); }};
System.out.println(list.getClass() == ArrayList.class);   // false
```

- Ngoặc ngoài = **lớp con ẩn danh** của `ArrayList`; ngoặc trong = instance initializer block của lớp con đó.
  - Chạy sau `super()` của lớp con ẩn danh = sau toàn bộ constructor `ArrayList` (mục 2) → cùng thứ tự như object initializer của C#.
- Cái giá:
  - Mỗi chỗ viết sinh thêm một class.
  - Viết trong instance method → lớp ẩn danh giữ reference ngầm tới object bao ngoài → dễ rò bộ nhớ.
  - `getClass()` không còn là `ArrayList`.
- ⇒ Dùng `List.of(...)` / `new ArrayList<>(List.of(...))` thay cho double brace.
