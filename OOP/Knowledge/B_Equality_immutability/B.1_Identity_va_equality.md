# B.1 Identity và equality

Liên quan: [[oop_learning_plan]] · Trước: [[A.6_Struct_mutable]] · Sau: [[B.2_Hop_dong_Equals_GetHashCode]] · Nền: [[A.4_Boxing_unboxing]] (`==` trên 2 hộp)

> **Identity** = cùng một object (cùng địa chỉ) · **equality** = hai object được coi là bằng nhau theo nghĩa nghiệp vụ. C# có 3 cách so:
> `ReferenceEquals` luôn so identity · `Equals` là **virtual** → chọn lúc chạy theo **kiểu thật** · `==` là **static** (`op_Equality`)
> → chọn lúc compile theo **kiểu khai báo**; class không overload thì so reference. Vì vậy cùng 2 object `Money`, khai báo `object`
> thì `==` ra `False` còn `Equals` ra `True`. Java không cho overload operator → `==` trên object **luôn** so reference, so giá trị phải `.equals()`.

```csharp
var m1 = new Money(10);
var m2 = new Money(10);
object o1 = m1, o2 = m2;

Console.WriteLine(m1 == m2);                   // (1) True
Console.WriteLine(m1.Equals(m2));              // (2) True
Console.WriteLine(ReferenceEquals(m1, m2));    // (3) False
Console.WriteLine(o1 == o2);                   // (4) False
Console.WriteLine(o1.Equals(o2));              // (5) True

class Money
{
    public decimal Amount;
    public Money(decimal amount) => Amount = amount;

    public override bool Equals(object? obj) => obj is Money m && m.Amount == Amount;
    public override int GetHashCode() => Amount.GetHashCode();

    public static bool operator ==(Money? a, Money? b) => a?.Amount == b?.Amount;
    public static bool operator !=(Money? a, Money? b) => !(a == b);
}
```

| Câu hỏi | Đáp |
| --- | --- |
| 1. (1)–(5) in gì? | `True` · `True` · `False` · `False` · `True` — (4) khai báo `object` → `==` của `object` so reference; (5) virtual → `Money.Equals` |
| 2. Java viết lại `Money`, `m1 == m2` in gì? | `false` — Java không overload operator, `==` trên object luôn so reference |
| 3. `op_Equality` là hàm `Equals` à? | Không — là **tên IL của `operator ==`**, static, độc lập với `Equals` (virtual) |
| 4. `Money` không kế thừa gì sao override được `Equals`? | Compiler tự ghi `extends System.Object` — mọi class đều có gốc `Object` |

## `==` chọn lúc compile, `Equals` chọn lúc chạy
| | `==` | `Equals` |
| --- | --- | --- |
| Bản chất | **static** method `op_Equality` | **virtual** method |
| Chọn lúc | **compile**, theo **kiểu khai báo** | **runtime**, theo **type pointer** của object thật |
| (1) `m1 == m2` — khai báo `Money` | `Money.op_Equality` → so `Amount` → `True` | |
| (4) `o1 == o2` — khai báo `object` | `==` của `object` → so reference → `False` | |
| (5) `o1.Equals(o2)` | | theo type pointer → `Money.Equals` → `True` |

```
// IL
(1) m1 == m2        →  call      bool Money::op_Equality(Money, Money)   // static, chọn lúc compile
(4) o1 == o2        →  ceq                                                // object không có op_Equality → so 2 địa chỉ
(5) o1.Equals(o2)   →  callvirt  bool Object::Equals(object)              // virtual, lúc chạy tới Money.Equals
```

- ⭐ `==` **không có polymorphism** — biến khai báo `object` thì so reference, dù object thật là `Money`.
- `ReferenceEquals(a, b)` luôn so identity, không override được. `a is null` cũng không bao giờ gọi `==` đã overload.
- ⭐ Bẫy `==` trong generic — compile `Same` thì chưa biết `T` có overload `==` không → chỉ chọn được `==` của `object`:
  ```csharp
  static bool Same<T>(T a, T b) where T : class => a == b;
  Same(new Money(10), new Money(10));   // False — so reference, kể cả T = string
  ```
  Code generic muốn so giá trị → `EqualityComparer<T>.Default.Equals(a, b)`.

## `op_Equality` và `Equals` — 2 method độc lập
```csharp
public static bool operator ==(Money? a, Money? b) => ...;
// compiler dịch thành static method bình thường, tên theo quy ước:
public static bool op_Equality(Money? a, Money? b) => ...;
```

| | `op_Equality` (`operator ==`) | `Equals` |
| --- | --- | --- |
| Loại | **static**, 2 tham số, không `this` | **instance virtual**, `this` + 1 tham số |
| Có từ đâu | chỉ khi class **tự viết** `operator ==` | **mọi** object — thừa kế từ `object` |
| Mặc định của class | không có → compiler dùng `ceq` (so reference) | `object.Equals` — so reference |
| Gọi | chỉ qua ký hiệu `==` (gọi thẳng `Money.op_Equality(...)` → **CS0571**) | `a.Equals(b)` |

- Tên operator khác: `!=` → `op_Inequality` · `+` → `op_Addition` · ép kiểu ngầm → `op_Implicit`.
- Độc lập ⇒ dễ **lệch nhau** (`==` so giá trị, `Equals` so reference). Compiler chỉ cảnh báo: **CS0660** (có `==`, chưa override `Equals`),
  **CS0661** (chưa override `GetHashCode` — B.2).
- ⭐ Quy ước: logic so sánh viết **một lần** trong `Equals`, `==` gọi lại:
  ```csharp
  public static bool operator ==(Money? a, Money? b) => Equals(a, b);
  // object.Equals(a, b) static: cùng object → true · 1 bên null → false · còn lại → a.Equals(b) (virtual)
  ```
- `record` (B.5) sinh sẵn `Equals`, `GetHashCode`, `==`, `!=` khớp nhau.

## Mọi class ngầm kế thừa `Object`
```
.class private auto ansi beforefieldinit Money
       extends [System.Runtime]System.Object        // ← compiler tự ghi
{
  .method public hidebysig virtual instance bool Equals(object obj)   // virtual, không newslot → override slot của Object
  .method ... instance void .ctor(valuetype System.Decimal amount)
  {
    ldarg.0
    call instance void [System.Runtime]System.Object::.ctor()        // constructor cha luôn chạy trước (C.4)
```

| Viết | Lớp cha compiler ghi |
| --- | --- |
| `class Money` | `System.Object` |
| `struct Point` | `System.ValueType` (→ `Object`) |
| `enum Color` | `System.Enum` |
| `int[]` | `System.Array` |
| `delegate void D()` | `System.MulticastDelegate` |
| `interface IFoo` | không có lớp cha — nhưng object implement nó luôn là `Object` → biến `IFoo` vẫn gọi được `Equals`/`ToString` |

| Member của `Object` | Override? |
| --- | --- |
| `Equals(object)`, `GetHashCode()`, `ToString()` | ✅ `virtual` |
| `Finalize()` | ✅ qua cú pháp `~Money()` (E.4) |
| `GetType()`, `MemberwiseClone()` | ❌ không virtual |
| `ReferenceEquals(a, b)`, `Equals(a, b)` | ❌ static |

- MethodTable của `Money` **chép các slot virtual của `Object`**; override `Equals` → slot `Equals` trỏ sang code của `Money`
  → gọi qua biến `object` vẫn tới đúng `Money.Equals` (vtable — C.1).

## Java
| | C# | Java |
| --- | --- | --- |
| `==` trên class | reference — **trừ khi** class overload (`string`, `Money` trên) | **luôn** reference |
| So giá trị | `Equals` (hoặc `==` nếu overload) | `.equals()` |
| So identity chắc chắn | `ReferenceEquals(a, b)`, `a is null` | `==` |
| Gốc mọi class | `System.Object` | `java.lang.Object` (ngầm `extends Object`) |
| Override | phải ghi `override` | method mặc định virtual; `@Override` chỉ để compiler kiểm tra |

- Bẫy `Integer` (A.4): `Integer a = 127, b = 127; a == b` → `true` (cache) · `1000` → `false`. `String` `==` cũng so reference (B.3).
