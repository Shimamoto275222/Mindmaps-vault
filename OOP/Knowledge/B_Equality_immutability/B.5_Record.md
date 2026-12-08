# B.5 `record`

Liên quan: [[oop_learning_plan]] · Trước: [[B.4_Immutability]] · Sau: [[C.1_Static_dispatch_va_dynamic_dispatch]] · Nền: [[B.1_Identity_va_equality]], [[B.2_Hop_dong_Equals_GetHashCode]]

> - `record` = cách khai báo ngắn cho **class chỉ chứa dữ liệu**.
> - Một dòng `record Money(decimal Amount, string Currency);` → compiler sinh ctor, property `{ get; init; }`, `Equals` / `GetHashCode` / `==` / `!=` **theo property** (đúng hợp đồng B.2, không quên `==` của B.1), `ToString`, hỗ trợ `with`.
> - Vẫn là **reference type**: đổi cách so **bằng nhau**, không đổi **identity**.
> - So và khóa đều **nông**: property `List` → so reference, vẫn sửa được (B.4).

```csharp
var a = new Money(10, "VND");
var b = new Money(10, "VND");

Console.WriteLine(a == b);                    // (1) True
Console.WriteLine(ReferenceEquals(a, b));     // (2) False

var set = new HashSet<Money> { a };
Console.WriteLine(set.Contains(b));           // (3) True

var c = a with { Amount = 20 };               // with: tạo object MỚI copy từ a, chỉ đổi Amount
Console.WriteLine(a.Amount);                  // (4) 10

record Money(decimal Amount, string Currency);
```

| Câu hỏi | Đáp |
| --- | --- |
| 1. (1)–(4) in gì? | `True` · `False` · `True` · `10` |
| 2. Compiler sinh gì để (1), (3) ra `True`? | override `Equals` + `GetHashCode` theo property.<br>Sinh `operator ==` / `!=` gọi `Equals` |

## 1. Bạn viết — compiler sinh

| Bạn viết | Compiler sinh |
| --- | --- |
| `(decimal Amount, string Currency)` sau tên | ctor 2 tham số + 2 property `{ get; init; }` (`init` = chỉ gán được lúc tạo object: ctor, `with`) |
| *(không viết)* | `Equals`, `GetHashCode`, `==`, `!=` — so **từng property** |
| *(không viết)* | `ToString()` → `Money { Amount = 10, Currency = VND }` |
| *(không viết)* | copy ctor + `Clone` cho `with`.<br>`Deconstruct` |

Rút gọn (đúng ý, không đúng từng ký tự):

```csharp
class Money : IEquatable<Money>
{
    public decimal Amount { get; init; }
    public string Currency { get; init; }

    public Money(decimal Amount, string Currency) { this.Amount = Amount; this.Currency = Currency; }

    // B.2: Equals và GetHashCode đi cặp, dựa trên CÙNG các field
    public virtual bool Equals(Money? other) =>
        other is not null
        && EqualityContract == other.EqualityContract           // cùng kiểu runtime
        && EqualityComparer<decimal>.Default.Equals(Amount, other.Amount)
        && EqualityComparer<string>.Default.Equals(Currency, other.Currency);
    public override bool Equals(object? obj) => Equals(obj as Money);
    public override int GetHashCode() => /* kết hợp hash của EqualityContract, Amount, Currency */;

    // B.1: == là static, chọn lúc compile → phải sinh riêng, không thì vẫn so reference
    public static bool operator ==(Money? l, Money? r) => ReferenceEquals(l, r) || (l?.Equals(r) ?? false);
    public static bool operator !=(Money? l, Money? r) => !(l == r);

    public override string ToString() => "Money { Amount = 10, Currency = VND }";
}
```

## 2. `class` thường và `record`

| | `class` thường | `record` |
| --- | --- | --- |
| `==` / `Equals` | so **identity** (B.1) | so **giá trị** từng property |
| Mặc định | sửa được nếu có setter | immutable (nông) |
| Reference type? | có | có — 2 lần `new` = 2 object trên heap |

## 3. Khi nào dùng
- ✅ Object **chỉ là dữ liệu của nó** — cùng dữ liệu = coi như một: `Money`, `Address`, DTO request / response, command, query, event.
  - Ví dụ EShopMicroservices (Basket): `record GetBasketQuery(string UserName)`, `record DeleteBasketCommand(string UserName)` — message chở dữ liệu từ endpoint sang handler, tạo xong không đổi.
- ❌ **Entity** có danh tính riêng, state đổi theo thời gian: `Product`, `Order`.
  - 2 `Product` cùng tên, giá vẫn là 2 sản phẩm; `Id` quyết định.

## 4. Cạm bẫy: nông
- Mỗi property so bằng `Equals` **của kiểu property đó** → property `List` so reference:
  - `new Order("1", ["a"]) == new Order("1", ["a"])` → `False` (với `record Order(string Id, List<string> Items)`).
- `init` khóa **property**, không khóa object `List` → `order.Items.Add(...)` vẫn chạy.
  - Hash **không** đổi theo: `List<T>` không override `GetHashCode` → hash tính theo reference của list (đã chạy thử .NET 10: hash trước / sau `Add` bằng nhau).
  - ⇒ Không thành phần tử ma trong `HashSet` (B.2): `Contains` vẫn `True`.
  - Cái giá: equality / hash **không nhìn thấy** nội dung list — chính là cạm bẫy `==` ở trên.
- `with` copy **reference** của property (A.1.1) → object mới và object cũ **chung** `List` `Items`.
- ⇒ Value equality thật + immutable thật: **mọi property** phải immutable **và** tự so theo giá trị (`string`, `decimal`, `record` khác).
  - Collection thì không có sẵn: kể cả `ImmutableArray<T>` (B.4) cũng so reference → phải tự override `Equals` / `GetHashCode` trong record.
- `record struct`: bản value type — cũng tự sinh `Equals` / `GetHashCode` theo field, không box như `ValueType.Equals` (B.2 vòng 3).
