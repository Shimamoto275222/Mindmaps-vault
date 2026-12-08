# C.2 `virtual`, `override`, `new`, `sealed`, `abstract`

Liên quan: [[oop_learning_plan]] · Trước: [[C.1_Static_dispatch_va_dynamic_dispatch]] · Sau: [[C.3_Overloading_va_overriding]] · Nền: [[C.1_Static_dispatch_va_dynamic_dispatch#3. MethodTable và slot (vtable ở mức ý tưởng)]]

> - `override` ghi đè vào slot **có sẵn** của cha.
> - `new virtual` mở **slot mới** cùng tên, slot cũ vẫn còn nguyên → một class có thể có nhiều slot cùng tên: **kiểu khai báo chọn slot, object thật chọn method trong slot**.
> - C# mặc định **không virtual** và bắt **ghi rõ `override`** để trùng tên ngẫu nhiên không thành override khi thư viện lên bản mới.
> - `new` dùng cho đúng tình huống trùng tên đó, không phải để thiết kế cây kế thừa.
> - `override` vẫn là virtual; `sealed` mới khóa.
> - `sealed class` → object thật của biến kiểu đó **luôn đúng kiểu đó** (giữ được bất biến); ở chỗ kiểu khai báo là class `sealed`, JIT gọi thẳng + inline được (devirtualization).
> - `abstract` mở slot **chưa có code**: không `new` được abstract class, lớp con concrete bắt buộc override → mọi object thật đều có code trong mọi slot.
> - `abstract override` bỏ code có sẵn của cha, bắt lớp con viết lại.

## 1. `new virtual`: hai slot cùng tên

```csharp
A a = new D();
B b = new D();
C c = new D();

Console.WriteLine(a.F());   // (1) B
Console.WriteLine(b.F());   // (2) B
Console.WriteLine(c.F());   // (3) D

class A { public virtual string F() => "A"; }
class B : A { public override string F() => "B"; }
class C : B { public new virtual string F() => "C"; }  // method MỚI trùng tên, che B.F, và là virtual
class D : C { public override string F() => "D"; }
```

| Câu hỏi | Đáp |
| --- | --- |
| 1. (1)–(3) in gì? | `B` · `B` · `D` |
| 2. `new virtual` rơi vào bước nào khi dựng MethodTable? | Bước 3: **nối slot mới** vào cuối.<br>Không ghi đè, không xóa slot cũ |
| 3. Vì sao (2) ra `B`? | `B.F` là `override` → không tạo slot, vẫn là slot 4.<br>Sau `B` không ai ghi đè slot 4 |
| 4. `D` viết `override F` sao không ghi đè được slot 4? | `override` tìm `F` virtual **gần nhất** ở lớp cha = `C.F` (slot 5) |
| 5. MethodTable chỉ để quản lý method kế thừa? | Không: là **bản mô tả kiểu** (size, parent, interface, GC map, vtable…) — [[0.1_Class_va_object#8. Thông tin kiểu (CLR)]].<br>vtable chứa mọi method **virtual** (kế thừa + mới khai báo); method không virtual không có slot |
| 6. MethodDesc có nằm trong MethodTable? | Không: **2 khối riêng**, cùng loader heap.<br>Slot chứa **địa chỉ code**, không chứa MethodDesc — [[0.1_Class_va_object#Loader heap: MethodTable và MethodDesc]] |
| 7. `A a = new D();`: kiểu khai báo, object thật là gì? | Kiểu khai báo `A` (static type) · object thật `D` (runtime type) |
| 8. `A a = new C(); a.F()` ra `A` hay `C`? | **`B`**: compiler chọn slot 4 (`A.F`); slot 4 trong MT `C` giữ `B.F` (chép từ `B`, `C` không ghi đè).<br>`C.F` nằm ở slot 5 |

```
MT A             MT B             MT C                  MT D
slot 4 F → A.F   slot 4 F → B.F   slot 4 F → B.F        slot 4 F → B.F    ← chép nguyên từ C
                                  slot 5 F → C.F (new)  slot 5 F → D.F    ← D override slot 5
```

| Lời gọi | Compiler tìm được (theo kiểu khai báo) | Slot | Slot đó trong MT `D` |
| --- | --- | --- | --- |
| (1) `a.F()`, khai báo `A` | `A.F` | 4 | `B.F` → `B` |
| (2) `b.F()`, khai báo `B` | `B.F` (`override` → vẫn slot 4) | 4 | `B.F` → `B` |
| (3) `c.F()`, khai báo `C` | `C.F` (`new virtual` → slot 5) | 5 | `D.F` → `D` |

- ⭐ **"Che" (`new`) chỉ có tác dụng lúc compile**: nó đổi kết quả tìm method theo tên.
  - Lúc chạy không slot nào bị xóa: slot 4 vẫn được chép qua `B` → `C` → `D`.
- ⭐ Bẫy khi đoán (1): "C viết mới nên `D` mất liên hệ với `A` → chạy `A.F`". Sai ở hai chỗ:
  - Slot cũ vẫn còn (đang giữ `B.F`).
  - Lúc chạy CLR chỉ tra slot trong MT của object thật, **không leo chuỗi cha** để tìm lại method của `A` (C.1).
- Từ `C` trở xuống, **không lớp nào ghi đè slot 4 được nữa**: `override F` luôn khớp với `C.F` gần hơn → slot 4 kẹt ở `B.F`.
- Cùng một object `D`, cùng tên `F`, nhưng ra `B` hay `D` là tùy biến khai báo kiểu gì → `new` trên method virtual gần như luôn là bẫy.

## 2. Kiểu khai báo, object thật và vtable

```csharp
A a = new D();
// A        → kiểu khai báo của biến a (compile-time type): compiler chỉ biết a là A
// new D()  → object thật kiểu D trên heap (runtime type), type pointer trỏ tới MethodTable D
// a        → chỉ giữ reference (địa chỉ) tới object đó
```

| Bước | Dựa vào | Ví dụ |
| --- | --- | --- |
| Compile: được gọi gì, gọi slot nào | kiểu khai báo `A` | `a.F()` → slot 4.<br>Method chỉ có ở `D` thì `a.X()` lỗi **CS1061** |
| Runtime: chạy code nào trong slot | object thật `D` | `a.GetType()` → `D`.<br>Slot 4 trong MethodTable `D` → `B.F` |

> ⭐ Câu để nhớ
> - **MethodTable** = bản mô tả kiểu (một bản cho mỗi kiểu, object chỉ giữ type pointer).
> - **vtable** = mảng slot nằm trong MethodTable, mỗi slot là địa chỉ code của một method **virtual**.
> - Gọi virtual: **kiểu khai báo chọn số slot, object thật chọn MethodTable để đọc slot đó.**

- "Static / dynamic dispatch" (C.1) lấy tên từ static type / runtime type: chọn method theo kiểu nào.
- MethodDesc **không** nằm trong MethodTable:
  - Gọi virtual đi `object → type pointer → MethodTable → slot → code`, không đụng MethodDesc.
  - Method không virtual: JIT đọc địa chỉ code trong MethodDesc **một lần** lúc dịch method gọi.

## 3. Vì sao mặc định không virtual, vì sao có `new`

- Thư viện bản 1.0: `Control` chưa có `Validate`, `Render` chỉ in `Control.Render`.
- Bạn viết `MyButton.Validate` để gửi form.
- Bản 2.0 thêm `virtual Validate()` và gọi nó trong `Render`.
- Nâng lên 2.0, build lại, không sửa dòng nào của mình:

```csharp
Control c = new MyButton();
c.Render();

// Thư viện, bản 2.0 (bạn không sửa được)
class Control
{
    public void Render()
    {
        Validate();                          // 2.0 thêm: kiểm tra trước khi vẽ
        Console.WriteLine("Control.Render");
    }
    public virtual void Validate() => Console.WriteLine("Control.Validate");
}

// Code của bạn, viết từ thời 1.0 và không đụng tới khi nâng lên 2.0
class MyButton : Control
{
    public void Validate() => Console.WriteLine("MyButton.Validate: gửi form lên server");
}
```

| Câu hỏi | Đáp |
| --- | --- |
| 1. Build lỗi, cảnh báo hay im lặng? `c.Render()` in gì? | **Cảnh báo CS0114**, build thành công, coi như `new`.<br>In `Control.Validate` rồi `Control.Render` |
| 2. Nếu C# tự coi trùng tên là `override` thì in gì, vì sao là bug khó tìm? | In `MyButton.Validate: gửi form lên server` rồi `Control.Render`.<br>Mỗi lần vẽ nút lại gửi form; code của bạn không đổi một dòng, compiler im lặng |

- (1): `MyButton.Validate` không virtual, không `override` → method riêng, **không có slot**.
  - Trong `Render`, `this` có kiểu khai báo `Control` → tra slot `Validate` → slot chép nguyên từ `Control`, không ai ghi đè → `Control.Validate`.
- Cảnh báo (CS0114 / CS0108) ≠ lỗi.
  - Lỗi là chiều ngược lại: `override` method cha không virtual → **CS0506** (C.1).
- (2) là **fragile base class problem**: lớp cha đổi làm vỡ lớp con dù lớp con không làm gì sai (đào sâu ở D.3).
  - Thư viện gọi method của bạn với nghĩa "kiểm tra trước khi vẽ", trong khi method đó vốn để gửi form.

| Thiết kế của C# | Chặn gì |
| --- | --- |
| Method **mặc định không virtual** | Lớp cha tự chọn chỗ cho lớp con can thiệp.<br>Mỗi `virtual` là **cam kết** tác giả lớp cha phải giữ (gọi khi nào, thứ tự nào) |
| Phải **ghi rõ `override`** | Trùng tên ngẫu nhiên không thành override |
| Cảnh báo **CS0114 / CS0108** + từ khóa **`new`** | Báo cho biết có trùng tên.<br>Bạn tự chọn `override` (cố ý ghi đè, xem lại ý nghĩa method) hay `new` (method riêng, tắt cảnh báo) |

- ⭐ `new` tồn tại để xử lý trùng tên khi **thư viện thêm method sau**.
  - Cách sạch hơn thường là **đổi tên** method của mình (vd `SubmitForm`): giữ `new` thì gọi qua biến `Control` và biến `MyButton` ra hai method khác nhau.
- Lợi ích phụ: method không virtual thì JIT gọi thẳng, **inline** được (C.1).
- Java mặc định virtual nên rơi đúng vào (2); `@Override` chỉ bắt chiều ngược lại (ghi `@Override` mà cha không có method đó).

## 4. `sealed`: giữ lời hứa của kiểu khai báo

```csharp
var daThanhToan = new HashSet<Money>();
Money m = new TaggedMoney(100, "VND");
daThanhToan.Add(m);

((TaggedMoney)m).Tag = "USD";
Console.WriteLine(daThanhToan.Contains(m));   // False

// Của bạn: immutable (chỉ có getter, gán trong constructor)
class Money
{
    public int Amount { get; }
    public Money(int amount) => Amount = amount;
    public override bool Equals(object? obj) => obj is Money other && other.Amount == Amount;
    public override int GetHashCode() => Amount.GetHashCode();
}

// Đồng nghiệp viết thêm
class TaggedMoney : Money
{
    public string Tag { get; set; }
    public TaggedMoney(int amount, string tag) : base(amount) => Tag = tag;
    public override bool Equals(object? obj) => obj is TaggedMoney other && other.Amount == Amount && other.Tag == Tag;
    public override int GetHashCode() => HashCode.Combine(Amount, Tag);
}
```

| Câu hỏi | Đáp |
| --- | --- |
| 1. `HashSet<Money>` gọi `GetHashCode` của class nào? | `TaggedMoney.GetHashCode`, cả lúc `Add` lẫn `Contains`.<br>Kiểu khai báo `Money` chọn slot `GetHashCode`, object thật `TaggedMoney` chọn method trong slot |
| 2. `Money` đã `override GetHashCode`, còn virtual không? | **Còn**: `override` ghi vào slot có sẵn (slot `Object` mở ra), lớp con override tiếp được.<br>Chỉ `sealed override` mới khóa (**CS0239**) |
| 3. `Contains` in gì? | `False`: `Tag` đổi → hash đổi khi object **đang trong set** (phá điều khoản B.2) → tìm ở ngăn khác |
| 4. Lỗ hổng ở đâu, chặn thế nào? | `Money` không `sealed` → object thật có thể là lớp con mutable.<br>Chặn: `sealed class Money` (tối thiểu: `sealed override` cả `Equals` lẫn `GetHashCode`) |

- ⭐ Bẫy: "`Object.GetHashCode` virtual nhưng `Money.GetHashCode` thì không" → sai.
  - Bằng chứng ngay trong code: `TaggedMoney` viết `override` vẫn compile; nếu `Money.GetHashCode` không virtual thì đã lỗi **CS0506**.
- (3): cùng một object (cùng reference) nhưng `HashSet` tìm theo hash trước → không bao giờ tới bước so sánh.
  - Object vẫn trong set (`Count = 1`) nhưng **lạc**: không tìm được, không xóa được.
- ⭐ Lỗ hổng theo cơ chế: code cầm biến `Money` chỉ biết **kiểu khai báo**, tin rằng phần tử bất biến.
  - `Money` immutable chỉ là lời hứa về **field của chính `Money`**, không ràng buộc được lớp con: kiểu khai báo hứa, object thật phá.

| Cách chặn | Chặn được | Còn hở |
| --- | --- | --- |
| `sealed override` **cả** `Equals` lẫn `GetHashCode` | Lớp con không đổi được cách so sánh / hash → `HashSet` an toàn | Lớp con vẫn kế thừa, vẫn thêm field mutable (không ảnh hưởng equality) |
| `sealed class Money` ✅ | Không ai kế thừa → object thật của biến `Money` **luôn đúng là `Money`** | Cần thêm `Tag` → composition: `TaggedMoney` **chứa** một `Money` (D.3) |

- Chỉ seal `GetHashCode` chưa đủ: lớp con override `Equals` thì mất tính **đối xứng**:
  - `money.Equals(tagged)` → `true` (`tagged` là `Money`, cùng `Amount`).
  - `tagged.Equals(money)` → `false` (`money` không phải `TaggedMoney`).
- ⭐ Class bất biến / value object → **`sealed class`**.
  - `string` `sealed` để không ai viết lớp con "string mutable" phá tính bất biến, interning và việc làm key (B.3).

## 5. `sealed` và hiệu năng: devirtualization

```csharp
Console.WriteLine(AreaOf(new Circle(1)));
Console.WriteLine(AreaOfCircle(new Circle(1)));
Console.WriteLine(AreaOfSquare(new Square(2)));

static double AreaOf(Shape s) => s.Area();          // (1)
static double AreaOfCircle(Circle c) => c.Area();   // (2)
static double AreaOfSquare(Square q) => q.Area();   // (3)

abstract class Shape
{
    public abstract double Area();
}

class Circle : Shape
{
    public double R { get; }
    public Circle(double r) => R = r;
    public override double Area() => Math.PI * R * R;
}

sealed class Square : Shape
{
    public double Side { get; }
    public Square(double side) => Side = side;
    public override double Area() => Side * Side;
}
```

| Câu hỏi | Đáp |
| --- | --- |
| 1. Hàm nào JIT biết chắc `Area` nào chạy → gọi thẳng, inline? | **Chỉ (3)**: `Square` `sealed` → object thật chỉ có thể là `Square` → inline thành `q.Side * q.Side` |
| 2. Vì sao (2) không được, dù chưa ai viết lớp con của `Circle`? | JIT dịch mỗi hàm **một lần**, dùng cho **mọi** lời gọi sau này, kể cả lớp con viết sau / assembly nạp sau (plugin).<br>Chỉ cần **có thể có** lớp con là không dám đoán |
| 3. `AreaOf(new Square(2))` có còn tra slot? | **Có**: bản dịch `AreaOf` theo kiểu khai báo `Shape`.<br>`sealed` chỉ giúp ở chỗ **kiểu khai báo** là `Square` |

| Hàm | Kiểu khai báo | Object thật có thể là | Gọi thẳng? |
| --- | --- | --- | --- |
| (1) | `Shape` (abstract) | `Circle`, `Square`, mọi lớp con viết sau | ❌ tra slot |
| (2) | `Circle` (không `sealed`) | `Circle` hoặc lớp con của `Circle` (vd `Ring : Circle` override `Area`) | ❌ tra slot |
| (3) | `Square` (`sealed`) | chỉ `Square` | ✅ |

- **Devirtualization** = JIT biết chắc method nào chạy → bỏ bước tra slot, gọi thẳng.
  - Điều kiện: **kiểu khai báo khóa chặt object thật**.
- `Circle` viết `public sealed override double Area()` → (2) cũng gọi thẳng được: lớp con của `Circle` vẫn có, nhưng không ai ghi đè slot `Area` nữa.

| Việc | Không `sealed` | `sealed` |
| --- | --- | --- |
| Gọi method virtual | type pointer → MethodTable → slot → gọi gián tiếp, **không inline** | gọi thẳng, **inline** được |
| `obj is Square`, `(Square)obj` | có thể leo chuỗi parent (C.1) | so type pointer **một lần** với MethodTable `Square` |

- Tra slot chỉ tốn vài lệnh; cái mất thật là **không inline** → JIT không tối ưu tiếp được bên trong, đáng kể trong vòng lặp nóng.
- Analyzer **CA1852** gợi ý `sealed` cho internal type không ai kế thừa.
- Nâng cao (biết là có):
  - `AreaOf` ngắn → JIT thường **inline nó vào chỗ gọi**, thấy `new Square(2)` ngay đó → biết chắc kiểu → gọi thẳng, kể cả không `sealed`.
  - **Dynamic PGO** (bật sẵn từ .NET 8): đo lúc chạy thấy (1) toàn nhận `Circle` → dịch lại thành "type pointer là `Circle` thì gọi thẳng `Circle.Area`, không thì tra slot" (**guarded devirtualization**).
  - Cả hai là tối ưu tùy tình huống (PGO còn kèm kiểm tra); chỉ (3) được **bảo đảm**.

## 6. `abstract`: slot có, code chưa có

```csharp
Shape s = new Square(2);
Console.WriteLine(s.Area());
Console.WriteLine(s);                 // Console.WriteLine gọi s.ToString()

// Shape x = new Shape();             // (1) bỏ comment dòng này → lỗi CS0144

abstract class Shape
{
    public abstract double Area();
    public abstract override string ToString();   // abstract override: ToString vốn virtual và có code sẵn ở Object,
                                                  // dòng này biến nó thành abstract kể từ Shape trở xuống
}

class Square : Shape
{
    public double Side { get; }
    public Square(double side) => Side = side;
    public override double Area() => Side * Side;
    // (2) không viết ToString → CS0534
}
```

| Câu hỏi | Đáp |
| --- | --- |
| 1. Cho phép `new Shape()` rồi gọi `x.Area()` thì slot `Area` trỏ tới code nào? Vì sao cấm? | Không có code: method abstract **có slot** (và MethodDesc) nhưng chưa có thân.<br>→ Cấm tạo object có kiểu thật `Shape` (**CS0144**) |
| 2. `Square` không viết `ToString` → build sao? `abstract override` để làm gì? | **CS0534**.<br>`abstract override` **bỏ code mặc định** của `Object.ToString` kể từ `Shape` trở xuống → mỗi lớp con concrete bắt buộc tự viết `ToString` có nghĩa |

- Method abstract vẫn cần slot: `s.Area()` phải compile được thành "gọi slot N".
  - Lớp con concrete điền code vào slot đó.
- ⭐ Hai luật bảo đảm không bao giờ gọi trúng slot trống:

| Luật | Bảo đảm |
| --- | --- |
| Không `new` được abstract class (**CS0144**) | Không có object nào kiểu thật là `Shape` |
| Lớp con concrete phải override **mọi** method abstract (**CS0534**) | Mọi object thật đều có code trong mọi slot |

⇒ Biến kiểu `Shape` luôn trỏ tới object thật là lớp con concrete → `s.Area()` luôn có code để chạy.

- "Abstract class không tạo object được" = không tạo object **có kiểu thật là `Shape`**.
  - Constructor, field, method thường của `Shape` vẫn chạy / vẫn nằm trong object `Square` (`new Square(2)` có gọi constructor `Shape` — C.4).
- `abstract override` che hẳn bản của `Object`: trong `Square` gọi `base.ToString()` → **CS0205** (không gọi được method abstract của cha).
- Thiếu `ToString` → lỗi lúc compile, thay vì log / giao diện in ra mỗi chữ `Square`.

| | Slot có code mặc định? | Lớp con concrete |
| --- | --- | --- |
| `virtual` | có | override hay không tùy ý |
| `abstract` | không | **bắt buộc** override |
| `abstract override` | **bỏ** code đang có từ lớp cha | **bắt buộc** override lại |

## 7. Tóm tắt C.2

| Từ khóa | Slot trong MethodTable lớp con | Ghi chú |
| --- | --- | --- |
| `virtual` | mở slot mới, có code | lớp con override hay không tùy ý |
| `override` | ghi đè slot **có sẵn**, không tạo slot | vẫn virtual, lớp con override tiếp được |
| `new` | **không có slot** | method riêng, gọi thẳng như method không virtual |
| `new virtual` | mở slot **mới** cùng tên, slot cũ còn nguyên | kiểu khai báo quyết định tra slot nào |
| `sealed override` | ghi đè slot rồi khóa | lớp con không override tiếp (**CS0239**) |
| `sealed class` | — | không ai kế thừa → object thật luôn đúng kiểu đó; JIT gọi thẳng |
| `abstract` | mở slot, **chưa có code** | lớp con concrete bắt buộc override (**CS0534**); không `new` được (**CS0144**) |
| `abstract override` | bỏ code đang có của cha | lớp con concrete bắt buộc viết lại |

- ⭐ MethodTable do **CLR** dựng lúc nạp class; compiler chỉ ghi metadata (`virtual`, `override`, `new`…).
- ⭐ Gọi virtual: **compiler chọn số slot theo kiểu khai báo**, runtime đọc slot đó trong MethodTable của **object thật**.
- C# mặc định không virtual + bắt ghi rõ `override`: lớp cha chủ động cam kết, lớp con chủ động ghi đè → trùng tên ngẫu nhiên khi thư viện lên bản mới chỉ ra cảnh báo.
