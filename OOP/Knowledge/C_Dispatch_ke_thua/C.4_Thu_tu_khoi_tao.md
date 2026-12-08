# C.4 Thứ tự khởi tạo

Liên quan: [[oop_learning_plan]] · Trước: [[C.3_Overloading_va_overriding]] · Sau: [[C.5_Goi_virtual_method_trong_constructor]] · Nền: [[0.1_Class_va_object#Static constructor và instance constructor]]

> - Instance constructor chạy 3 bước: field initializer → `base(...)` → thân.
> - ⇒ Field initializer chạy từ **con lên cha**, thân constructor chạy từ **cha xuống con**.
> - Không ghi `: base(...)` → compiler tự thêm `: base()`.
> - `: this(...)` gọi constructor khác cùng class; chỉ constructor cuối chuỗi chạy field initializer và gọi `base`.
> - Phần static (static field initializer → thân static constructor) chạy tối đa 1 lần, khi **chính class đó** được dùng lần đầu.
> - Static không nối chuỗi lên cha → `new Derived()`: static của **con chạy trước cha**.
> - Object initializer `{ ... }` chạy **sau khi toàn bộ constructor xong** → constructor không thấy giá trị gán qua `{ }`.

## 1. Ví dụ

```csharp
Console.WriteLine("--- A");
_ = Derived.Tag;          // đọc static field rồi bỏ đi (_ = discard)
Console.WriteLine("--- B");
new Derived(5);

static class L
{
    public static string Log(string s) { Console.WriteLine(s); return s; }
}

class Base
{
    static string sb = L.Log("Base: static field");
    static Base() { L.Log("Base: static ctor"); }

    string fb = L.Log("Base: field");
    public Base(int x) { L.Log($"Base: ctor({x})"); }
}

class Derived : Base
{
    public static string Tag = L.Log("Derived: static field");
    static Derived() { L.Log("Derived: static ctor"); }

    string fd = L.Log("Derived: field");
    public Derived() : base(1) { L.Log("Derived: ctor()"); }
    public Derived(int x) : this() { L.Log($"Derived: ctor({x})"); }
}
```

```
--- A
Derived: static field     ← Derived.Tag: Derived dùng lần đầu → phần static của Derived
Derived: static ctor
--- B                     ← Derived(int) có : this() → không có field initializer, gọi Derived()
Derived: field            ← Derived(): field initializer, trước base(1)
Base: static field        ← base(1): Base dùng lần đầu → phần static của Base
Base: static ctor
Base: field               ← Base(int): field initializer
Base: ctor(1)             ← thân Base(int)
Derived: ctor()           ← thân Derived()
Derived: ctor(5)          ← thân Derived(int)
```

| Câu hỏi | Đáp |
| --- | --- |
| 1. Phần A sao không có dòng nào của `Base`? | Chỉ dùng static của `Derived`.<br>Static constructor không gọi static của cha → `Base` chưa bị dùng |
| 2. Phần B sao không còn static của `Derived`? | Đã chạy ở A; static chạy tối đa 1 lần |
| 3. Sao `Derived: field` in trước mọi dòng của `Base`? | Field initializer nằm ở đầu `Derived()`, trước `base(1)` |
| 4. `Derived: field` in mấy lần? | 1 lần: `Derived(int)` có `: this()` → không được chép field initializer |
| 5. Bỏ `: base(1)` thì sao? | ❌ CS7036: compiler tự thêm `base()` nhưng `Base` chỉ có `Base(int)` |

## 2. Field initializer là code

- Field initializer (`string fd = L.Log(...)`) nằm trong thân class, không tự chạy.
- Compiler chép nó vào **đầu mọi instance constructor**, trừ constructor có `: this(...)`.
- Static field initializer → chép vào static constructor (không viết thì compiler tự tạo).

```csharp
// compiler hiểu là (ý tưởng, C# không cho viết như vậy)
public Derived()      { fd = L.Log("Derived: field"); base(1); L.Log("Derived: ctor()"); }
public Derived(int x) { this(); L.Log($"Derived: ctor({x})"); }   // không có fd = ...
```

| Bước | Instance constructor | Static constructor |
| --- | --- | --- |
| 1 | Field initializer, theo thứ tự khai báo<br>Bỏ bước này nếu có `: this(...)` | Static field initializer, theo thứ tự khai báo |
| 2 | `base(...)` hoặc `this(...)` | Không có: không gọi static của cha.<br>Ghi `static Derived() : base()` → ❌ CS0514 |
| 3 | Thân `{ }` | Thân `{ }` |

- Field initializer chạy mỗi lần `new` → `List<Item> _items = new();` cho mỗi object một list riêng.
- Chạy trước `base()` → object chưa khởi tạo xong → field initializer không dùng được `this`.
  - `string b = a + "x";` (`a` là field instance) → ❌ CS0236 → gán trong thân constructor.
- Thân constructor ghi đè giá trị của field initializer, nhưng field initializer vẫn chạy.
  - ⚠️ `_items = new();` + thân gán `_items = new List<Item>(1000);` → mỗi `new` tạo 2 list, list đầu thành rác.
- Field không có `= ...` → không chạy code; 0 / `null` có sẵn từ lúc cấp bộ nhớ (0.1).

## 3. `: base(...)`, `: this(...)` và default constructor

```csharp
public Point() : this(0, 0) { }                // gọi constructor khác cùng class
public Point(int x, int y) { X = x; Y = y; }   // constructor chính: ngầm : base()
```

| Cách viết | Gọi |
| --- | --- |
| `: base(...)` | Constructor lớp cha |
| `: this(...)` | Constructor khác cùng class, chọn overload theo đối số (C.3) |
| Không ghi | Compiler tự thêm `: base()` |

- Constructor được gọi chạy trọn vẹn → rồi mới tới thân của constructor gọi nó.
- Mỗi constructor ghi tối đa 1 trong 2; gọi vòng tròn → ❌ CS0768.
- Object con chứa field của cha (0.1) → không có cách tạo object con mà bỏ qua constructor cha.
- `: this(...)` khác từ khóa `this` (object hiện tại, 0.1).

| Bạn viết | Compiler sinh `public X()`? |
| --- | --- |
| Không viết constructor nào | ✅ `public X() : base() { }` |
| Chỉ `X(int x)` | ❌ → `new X()` và `: base()` ngầm ở lớp con đều lỗi CS7036 |
| Chỉ `static X()` | ✅ static không tính |

- Lý do: viết `X(int x)` = muốn mọi object đều có `x`.
- `struct` khác: `new S()` luôn dùng được, mọi field = 0.

## 4. Phần static chạy khi nào

- Chạy khi **chính class đó** được dùng lần đầu (tạo object hoặc dùng static member); tối đa 1 lần.
- Không nối chuỗi lên cha:
  - Static của `Derived` chỉ khởi tạo field static của riêng `Derived` → không cần gì từ `Base`.
  - Khác object: object con chứa field của cha → bắt buộc gọi `base()`.
- ⇒ `new Derived()`: static `Derived` trước; static `Base` chen vào lúc `base()` được gọi, sau field initializer của `Derived`.
- Chỉ chắc chắn khi class **có static constructor viết tay**; không có → thời điểm không chắc chắn (lan ra, chưa đào).
- Vì sao field initializer chạy trước `base()` → [[C.5_Goi_virtual_method_trong_constructor]].
- Java ngược lại: `super()` trước, rồi mới tới field initializer của lớp con.

## 5. Object initializer chạy sau constructor

```csharp
var d = new Derived { Name = "an", Age = 30 };

// compiler hiểu là (ý tưởng)
var tmp = new Derived();   // chạy trọn chuỗi constructor
tmp.Name = "an";           // rồi mới gán, theo thứ tự viết
tmp.Age = 30;
var d = tmp;               // gán xong hết mới vào d
```

| Bước | Chạy gì |
| --- | --- |
| 1 | Cấp bộ nhớ: field = 0 / `null`, ghi type pointer |
| 2 | Field initializer: con lên cha |
| 3 | Thân constructor: cha xuống con |
| 4 | **Object initializer** `{ ... }`: theo thứ tự viết |
| 5 | Gán vào biến `d` |

- Constructor (kể cả thân `Derived`) **không thấy** giá trị gán qua `{ }`.
- Property `init`, `required` cũng gán ở bước 4.
- Giá trị constructor cần dùng (kiểm tra hợp lệ, tính field khác) → nhận qua **tham số constructor**.
- Phép gán trong `{ }` ném exception → `d` không được gán (chưa tới bước 5).
