# B.2 Hợp đồng `Equals` / `GetHashCode`

Liên quan: [[oop_learning_plan]] · Trước: [[B.1_Identity_va_equality]] · Sau: [[B.3_String]] · Nền: [[A.6.1_Mang_va_List]] (bên trong `List<T>`)

> - **Hash table** (`HashSet<T>`, `Dictionary<TKey,TValue>`) chia phần tử vào các **ngăn (bucket)**: `GetHashCode()` **chọn ngăn**, `Equals` **chốt kết quả** trong ngăn → tìm gần O(1) thay vì duyệt cả list O(n).
> - `GetHashCode` mặc định của class dựa trên **identity** (không đọc field) → override `Equals` mà quên `GetHashCode` thì 2 object bằng nhau nằm 2 ngăn → `HashSet`/`Dictionary` **không tìm thấy** (cảnh báo **CS0659**).
> - Hợp đồng bắt buộc: **`Equals` bằng ⇒ hash bằng**.
>   - Chiều ngược lại không cần (collision hợp lệ, chỉ chậm).
> - Hash được **chụp lúc `Add`**, không tính lại → sửa field dùng trong hash khi object đang ở trong set/dict thì thành **phần tử ma**.
>   - ⇒ `GetHashCode`/`Equals` chỉ dựa trên **field không đổi**, key nên immutable.
> - **Struct** không override thì `ValueType` so **theo field** (đúng) nhưng **box** mỗi lần gọi và có thể dùng reflection (chậm) → struct làm key: `IEquatable<T>` + override `GetHashCode`.

```csharp
var list = new List<Money> { new Money(10) };
Console.WriteLine(list.Contains(new Money(10)));   // (1) True

var set = new HashSet<Money> { new Money(10) };
Console.WriteLine(set.Contains(new Money(10)));    // (2) False (gần như luôn)

class Money
{
    public decimal Amount;
    public Money(decimal amount) => Amount = amount;

    public override bool Equals(object? obj) => obj is Money m && m.Amount == Amount;
    // không override GetHashCode → CS0659
}
```
```csharp
// Vòng 2: Money override ĐỦ Equals + GetHashCode (=> Amount.GetHashCode()), rồi sửa khi đang trong set
var m = new Money(10);
var set = new HashSet<Money> { m };

m.Amount = 20;

Console.WriteLine(set.Contains(m));               // (3) False
Console.WriteLine(set.Contains(new Money(20)));   // (4) False
Console.WriteLine(set.Contains(new Money(10)));   // (5) False
Console.WriteLine(set.Count);                     // (6) 1
```
```csharp
// Vòng 3: struct làm key, không override gì
var pset = new HashSet<Point> { new Point(1, 2) };
Console.WriteLine(pset.Contains(new Point(1, 2)));   // (7) True — nhưng box tới 3 lần mỗi lần gọi

struct Point
{
    public int X, Y;
    public Point(int x, int y) { X = x; Y = y; }
}
```

| Câu hỏi | Đáp |
| --- | --- |
| 1. (1), (2) in gì? | `True` — `List` duyệt hết, gọi `Equals`.<br>`False` — 2 object khác identity → 2 hash khác → `Equals` **không được gọi** |
| 2. 2 object `Equals` bằng nhau có được nằm 2 ngăn khác nhau? | **Có thể xảy ra nhưng không được phép** → set mất phần tử, chứa trùng lặp.<br>⇒ `Equals` bằng ⇒ hash bằng |
| 3. 2 object khác nhau trùng hash? | Cùng ngăn — **hợp lệ** (collision), `Equals` phân biệt, chỉ chậm hơn |
| 4. Vòng 2: (3)–(6) in gì? | `False` · `False` · `False` · `1`<br>Hash **chụp lúc `Add`** (`h(10)`), không tính lại → chính `m` cũng không tìm lại được `m` |
| 5. Vòng 3: (7) in gì? Có box không? | `True` — `ValueType` override sẵn, so **theo field**.<br>**Có box**: `ValueType` là class, `this` phải là object có type pointer |
| 6. Struct có field reference thì `Equals` so địa chỉ hay so tiếp object? | Gọi **`Equals` của chính field** — kiểu field quyết định (`string` → nội dung, class không override → identity) |

## 1. Hash table chạy thế nào
```
Add(x):       h = x.GetHashCode()  →  ngăn = h % số_ngăn  →  cất x vào ngăn, LƯU KÈM h
Contains(y):  h = y.GetHashCode()  →  ngăn = h % số_ngăn  →  CHỈ lục ngăn đó:
                                                              so hash đã lưu trước, trùng mới gọi Equals
```
```
HashSet<string>, 4 ngăn
ngăn 0: [ ]
ngăn 1: [ "An" ]
ngăn 2: [ "Bình", "Hiếu" ]   ← khác nhau nhưng cùng ngăn (collision) → Equals phân biệt
ngăn 3: [ ]
```
```csharp
// HashSet<T>.FindItemIndex (rút gọn)
if (entry.HashCode == hashCode && comparer.Equals(entry.Value, value))   // hash khác → dừng, không gọi Equals
```
- ⭐ **`GetHashCode` chọn ngăn, `Equals` chốt trong ngăn.**
- Dùng hash: key `Dictionary`, `HashSet`, LINQ `Distinct` / `GroupBy` / `ToDictionary` / `Join`.

## 2. (1) `List.Contains` — duyệt tuyến tính
- `Contains` → `IndexOf` → `Array.IndexOf` → **`EqualityComparer<T>.Default`** (B.1) → `Money` không implement `IEquatable<Money>` → gọi `Equals(object)` virtual → `Money.Equals` → `True`.
- Đúng nhưng O(n).

## 3. (2) `HashSet.Contains` — `GetHashCode` mặc định
- `object.GetHashCode()` **không đọc field**: runtime cấp cho mỗi object một số riêng, gắn với **identity**.
  - `string`, `int`, `decimal`… **override** → tính từ giá trị.
- `new Money(10)` × 2 → 2 hash khác → sai ngăn.
  - Trùng ngăn thì vế `entry.HashCode == hashCode` cũng loại → `Equals` không được gọi.
- Chỉ khi 2 identity hash **trùng y hệt** (rất hiếm) mới ra `True` → **gần như luôn `False`, không đảm bảo** → bug khó tái hiện.

```csharp
var set = new HashSet<Money>();
set.Add(new Money(10));
set.Add(new Money(10));
Console.WriteLine(set.Count);        // 2 — "set" chứa 2 phần tử bằng nhau

var dict = new Dictionary<Money, string> { [new Money(10)] = "mười" };
var s = dict[new Money(10)];         // KeyNotFoundException
```

## 4. Vòng 2: sửa object khi đang ở trong set → phần tử ma
`HashSet` **không biết** object bị sửa — hash tính **một lần lúc `Add`**, lưu vào entry, không bao giờ tính lại:
```
Lúc Add(m), Amount = 10:
ngăn k10: [ entry { HashCode = h(10), Value ● } ]──► object m { Amount = 10 }

Sau m.Amount = 20 — set giữ ĐỊA CHỈ m nên thấy 20, nhưng entry vẫn ghi h(10), vẫn ở ngăn k10:
ngăn k10: [ entry { HashCode = h(10), Value ● } ]──► object m { Amount = 20 }
```

| Dòng | Tính hash | Kết quả |
| --- | --- | --- |
| (3) `Contains(m)` | `h(20)` → ngăn k20 | không thấy.<br>Tình cờ cùng ngăn thì `h(20) ≠ h(10)` đã lưu → `False` |
| (4) `Contains(new Money(20))` | `h(20)` | như (3) → `False` |
| (5) `Contains(new Money(10))` | `h(10)` → đúng ngăn, hash khớp | `Equals(m{20}, {10})` → `False` |
| (6) `Count` | | `1` — phần tử vẫn nằm đó |

- ⭐ `HashSet` **không so identity trước** — hash không khớp là dừng → **chính `m` cũng không tìm lại được `m`**.
- Phần tử ma: vẫn đếm trong `Count`, không tra bằng hash được nữa:
  ```csharp
  set.Any(x => x.Amount == 20);   // True — duyệt tuyến tính vẫn thấy
  set.Remove(m);                  // False — không xoá được
  set.Add(m);                     // True — Count = 2, CÙNG MỘT object nằm 2 lần trong "set"
  ```
- Buộc phải sửa → `Remove` → sửa → `Add` lại.
- Tốt hơn: key **immutable** (`string`, `int`, `Guid`, `record` chỉ `init`, `readonly struct`) → B.4.
- Java ghi rõ trong doc `Map`: *"The behavior of a map is not specified if the value of an object is changed in a manner that affects equals comparisons while the object is a key in the map."*

## 5. Hợp đồng
| Điều khoản | Bắt buộc? | Vi phạm → |
| --- | --- | --- |
| `a.Equals(b)` ⇒ `a.GetHashCode() == b.GetHashCode()` | ✅ | **sai kết quả**: mất phần tử, trùng lặp |
| hash **không đổi** khi object đang ở trong set / làm key | ✅ | **phần tử ma**: không tìm thấy, không xoá được, `Add` trùng |
| hash bằng ⇒ `Equals` bằng | ❌ — collision hợp lệ | chỉ chậm |
| hash phân tán đều | nên | nhiều collision → chậm |

- Phát biểu tương đương: **hash khác ⇒ chắc chắn không `Equals`** → lý do `HashSet` được phép bỏ qua `Equals` khi hash khác.
- Cực đoan: `GetHashCode() => 0` — **đúng hợp đồng** nhưng mọi phần tử chung 1 ngăn → `HashSet` thành `List`, O(n).
- ⭐ Cách viết: `GetHashCode` dùng **đúng các field `Equals` so** (không thêm field), nhiều field → `HashCode.Combine`:
  ```csharp
  public override bool Equals(object? obj) => obj is Money m && m.Amount == Amount && m.Currency == Currency;
  public override int GetHashCode() => HashCode.Combine(Amount, Currency);
  ```
- Java cùng hợp đồng `equals` / `hashCode` — *Effective Java*: *"Always override hashCode when you override equals"*.

## 6. Vòng 3: struct làm key — `ValueType.Equals` / `GetHashCode`
- Struct có lớp cha `ValueType` (B.1), mà `ValueType` **override sẵn** `Equals`/`GetHashCode`.
  - Struct gán là copy (A.1), không có "cùng object" → so identity vô nghĩa → so **dữ liệu**:
```csharp
// ValueType.Equals (rút gọn từ source .NET)
public override bool Equals(object? obj)
{
    if (obj == null || GetType() != obj.GetType()) return false;

    if (CanCompareBits(this))                                 // không có field reference (Point: 2 int)
        return SequenceEqual(bytes(this), bytes(obj));        // so từng byte — nhanh

    foreach (FieldInfo f in GetType().GetFields(Instance | Public | NonPublic))   // có field reference → REFLECTION
    {
        object? x = f.GetValue(this);                         // field int → box
        object? y = f.GetValue(obj);
        if (x == null ? y != null : !x.Equals(y)) return false;   // virtual → Equals của KIỂU FIELD
    }
    return true;
}
```
- `GetHashCode`:
  - Không có field reference → hash **mọi byte**.
  - Có field reference → chỉ lấy **field đầu tiên khác null** (`struct Employee { string Dept; int Id; }` — 1000 người cùng phòng → cùng hash → O(n)).

| | class không override | struct không override |
| --- | --- | --- |
| `Equals` | `Object.Equals` — **identity** | `ValueType.Equals` — **so từng field** |
| `GetHashCode` | identity | từ field |
| Làm key | ❌ sai kết quả (vòng 1) | ✅ đúng nhưng **chậm** |

### Field reference → gọi `Equals` của chính field
- Byte của field reference = **địa chỉ** → so byte thì `string` bị so identity → sai.
- Nên reflection lấy từng field, gọi `Equals` của nó:

| Kiểu field | `x.Equals(y)` tới | So |
| --- | --- | --- |
| `int`, `decimal`… | `Int32.Equals`… | giá trị |
| `string` | `String.Equals` (override) | **nội dung** |
| class **không** override | `Object.Equals` | **identity** |
| class **có** override | `Equals` của class đó | theo logic của nó |
| struct lồng không override | `ValueType.Equals` | đệ quy |

```csharp
var t = new Tag();
var a = new Item { Id = 1, Name = "abc", Tag = t };
var b = new Item { Id = 1, Name = new string("abc".ToCharArray()), Tag = t };   // Name: object khác, cùng nội dung
var c = new Item { Id = 1, Name = "abc", Tag = new Tag() };                     // Tag: object khác

a.Equals(b);   // True  — String.Equals so nội dung
a.Equals(c);   // False — Object.Equals so identity

class Tag { public string Name = "x"; }      // không override Equals
struct Item { public int Id; public string Name; public Tag Tag; }
```
- Có **một** field reference → **cả struct** đi đường reflection (field `int` cũng bị box qua `GetValue`).
- Đường so byte cũng tắt khi có field `double`/`float`: `0.0 == -0.0` nhưng khác byte.
- ⭐ Ngữ nghĩa: **struct bằng nhau ⇔ mọi field `Equals` nhau**.
  - So byte chỉ là đường tắt khi chắc cho cùng kết quả.

### Boxing — vì `ValueType` là **class**
- `abstract class ValueType : Object` — code viết **một lần** cho mọi struct → `this` phải là reference tới object có **type pointer** (để `GetType()` biết là `Point` mà lấy field) → `Point` trên stack chỉ là 8 byte trần → **box** (cùng lý do `n.GetType()` — A.4).
- `HashSet<Point>` dùng `EqualityComparer<Point>.Default`; `Point` không implement `IEquatable<Point>` → chỉ gọi được bản `object`:

| Bước trong `Contains` | Box |
| --- | --- |
| `x.GetHashCode()` — không override, code ở `ValueType` | box `this` → **1** |
| `x.Equals((object)y)` (khi hash khớp) | box `this` + box tham số → **2** |
| có field reference | + reflection, `GetValue` box từng field |

### Sửa: `IEquatable<T>` + override `GetHashCode`
```csharp
readonly struct Point : IEquatable<Point>
{
    public int X { get; }
    public int Y { get; }
    public Point(int x, int y) { X = x; Y = y; }

    public bool Equals(Point other) => X == other.X && Y == other.Y;          // nhận Point → không box
    public override bool Equals(object? obj) => obj is Point p && Equals(p);   // cho ai gọi qua object
    public override int GetHashCode() => HashCode.Combine(X, Y);               // tự override → không box
}
```
- `EqualityComparer<Point>.Default` thấy `IEquatable<Point>` → gọi thẳng `Equals(Point)` trên địa chỉ struct (cùng cơ chế generic ở A.5) → **0 box**, không reflection.
  - IL: [[A.5.1_IL_generic_constrained]].
- Ngắn nhất: `readonly record struct Point(int X, int Y);` — compiler sinh hết (B.5).
- ⭐ Guideline Microsoft: struct dùng để so sánh / làm key → **luôn** override `Equals`/`GetHashCode` + `IEquatable<T>`.
- Java không có struct tự viết → không có bẫy này.
