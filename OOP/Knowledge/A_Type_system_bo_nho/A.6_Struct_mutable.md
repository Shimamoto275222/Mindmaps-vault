# A.6 Struct mutable

Liên quan: [[oop_learning_plan]] · Trước: [[A.5_Boxing_va_generics]] · Sau: [[B.1_Identity_va_equality]] · Chi tiết: [[A.1.1_Quy_tac_copy_gan_tham_so_return]] · [[A.6.1_Mang_va_List]]

> Struct mutable nguy hiểm vì dễ **sửa nhầm bản copy** mà không ai báo. Method của struct sửa đúng ô mà `this` trỏ tới:
> **biến** (field, phần tử mảng, biến cục bộ) → sửa thật; **kết quả method** (property, indexer `list[0]`) → bản copy tạm, sửa xong mất
> (gán thẳng field thì CS1612, gọi method thì lọt). Box vào interface → hộp là **bản copy tách rời** bản gốc, từ đó cư xử như reference type.
> Field `readonly` → compiler tạo **defensive copy** rồi gọi method trên bản copy. Chữa tận gốc: **`readonly struct`**, method trả
> **giá trị mới** (như `DateTime.AddDays`) — dữ liệu immutable thì copy hay chia sẻ như nhau ⇒ **không viết struct mutable**.

```csharp
struct Counter
{
    public int Value;
    public void Increment() => Value++;
}

class Holder
{
    public Counter Field;                    // field
    public Counter Prop { get; set; }        // property
}

var h = new Holder();
h.Field.Increment();                                      // (1)
h.Prop.Increment();                                       // (2)
Console.WriteLine($"{h.Field.Value} {h.Prop.Value}");     // (A) 1 0

var list = new List<Counter> { new Counter() };
list[0].Increment();                                      // (3)
Console.WriteLine(list[0].Value);                         // (B) 0

var arr = new Counter[1];
arr[0].Increment();                                       // (4)
Console.WriteLine(arr[0].Value);                          // (C) 1

list[0].Value = 5;                                        // (5) ❌ CS1612
```
```csharp
// Vòng 2: struct đi qua interface
interface ICounter
{
    int Value { get; }
    void Increment();
}

struct Counter : ICounter
{
    public int Value { get; private set; }
    public void Increment() => Value++;
}

var c = new Counter();
ICounter i = c;                                   // (6) box
i.Increment();
i.Increment();
c.Increment();
Console.WriteLine($"{c.Value} {i.Value}");        // (D) 1 2

ICounter j = i;                                   // (7) copy địa chỉ hộp
j.Increment();
Console.WriteLine($"{i.Value} {j.Value}");        // (E) 3 3
```
```csharp
// Vòng 3: field readonly (Counter của vòng 1)
class Holder
{
    public readonly Counter RO;
    public void Bump() => RO.Increment();         // (8) compile ✅
}

var h = new Holder();
h.Bump();
h.Bump();
Console.WriteLine(h.RO.Value);                    // (F) 0
```

| Câu hỏi | Đáp |
| --- | --- |
| 1. (A), (B), (C) in gì? | `1 0` · `0` · `1` — field, phần tử mảng là **biến** → sửa thật · property, indexer là **method** → sửa **bản copy** |
| 2. (5) compile không? Sao (3) được mà (5) không? | ❌ **CS1612** — gán field của giá trị tạm · (3) lọt vì compiler **không biết method có sửa struct không** → bug âm thầm |
| 3. (D), (E) in gì? | `1 2` — (6) box **bản copy**, `c` và hộp độc lập **cả 2 chiều** · `3 3` — `j = i` copy **địa chỉ** → cùng 1 hộp |
| 4. (8) compile không? (F) in gì? | ✅ compile · `0` — compiler tạo **bản copy phòng thủ** của `RO` rồi gọi `Increment` trên bản copy |
| 5. Sửa `Counter` sao cho các bug trên không xảy ra? | **`readonly struct`** + method trả **giá trị mới** (như `DateTime.AddDays`) |

## Câu 1: `this` của `Increment` trỏ vào đâu
Trong method của struct, **`this` là địa chỉ của biến** (A.4) → `Increment` sửa đúng ô được truyền làm `this`. Ô đó là **ô thật** hay **bản copy**?

| Dòng | Biểu thức là | `this` trỏ tới | Kết quả |
| --- | --- | --- | --- |
| (1) `h.Field` | **field** — ô cố định trong object | địa chỉ **chính field** | sửa thật → `1` |
| (2) `h.Prop` | **method** `get_Prop()` | **biến tạm** chứa bản copy | sửa copy rồi bỏ → `0` |
| (3) `list[0]` | **method** `get_Item(0)` | **biến tạm** chứa bản copy | sửa copy rồi bỏ → `0` |
| (4) `arr[0]` | **phần tử mảng** — ô cố định | địa chỉ **chính phần tử** | sửa thật → `1` |

```csharp
// (2) compiler dịch thành:
Counter temp = h.get_Prop();   // getter trả BẢN COPY (quy tắc return — A.1.1)
temp.Increment();              // temp.Value = 1
                               // temp bị bỏ, ô thật trong h vẫn 0
```
```
// IL
// (1) h.Field.Increment()
ldflda   Holder::Field          // ĐỊA CHỈ field trong object
call     Counter::Increment()

// (2) h.Prop.Increment()
callvirt Holder::get_Prop()     // trả BẢN COPY
stloc    temp
ldloca   temp                   // địa chỉ biến TẠM
call     Counter::Increment()

// (4) arr[0].Increment()
ldelema  Counter                // ĐỊA CHỈ phần tử trong mảng
call     Counter::Increment()
```
```
HEAP: object Holder
┌────────────────────────────────┐
│ Field.Value = 1                │ ◄── (1) Increment nhận ĐỊA CHỈ ô này
│ <Prop>k__BackingField          │
│   .Value = 0                   │ ──get_Prop() copy ra──► temp [ Value 0 → 1 ] → bỏ
└────────────────────────────────┘
```

- ⭐ **Biến** (biến cục bộ, field, phần tử mảng, tham số `ref`) — có ô cố định → sửa được thật.
  **Giá trị** (kết quả method / property / indexer) — bản copy tạm → sửa là mất.
- `h.Prop.Increment()` gọi **getter**, không phải setter (setter trả `void`, chỉ chạy khi gán thẳng `h.Prop = …`).
- Sửa struct sau property/indexer: đọc–sửa–ghi lại (`var t = list[0]; t.Increment(); list[0] = t;`).
- Đổi `Counter` thành `class` → (A), (B) thành `1 1`, `1`: getter copy **địa chỉ**, vẫn trỏ object thật.
  Java không có struct → không gặp bẫy này.

## Câu 2: CS1612 và bug âm thầm
`list[0].Value = 5;` → **CS1612**: *Cannot modify the return value of 'List<Counter>.this[int]' because it is not a variable*.
Gán vào field của bản copy tạm → mất ngay → chắc chắn là bug → compiler chặn.

| Dòng | Compile? | Vì sao |
| --- | --- | --- |
| `h.Field.Value = 5` | ✅ | field là **biến** |
| `arr[0].Value = 5` | ✅ | phần tử mảng là **biến** |
| `h.Prop.Value = 5` | ❌ CS1612 | getter trả giá trị tạm |
| `list[0].Value = 5` | ❌ CS1612 | indexer trả giá trị tạm |
| `list[0].Increment()` | ✅ ⚠️ | compiler không biết method có sửa struct → **bug âm thầm** |
| `((Counter)o).Value = 5` | ❌ CS0445 | unbox trả **giá trị** tạm, không phải biến — *Cannot modify the result of an unboxing conversion* |
| `((Counter)o).Increment()` | ✅ ⚠️ | sửa bản copy unbox ra, **hộp không đổi** — muốn sửa trong hộp phải gọi qua **interface** (Câu 3) |

- Vì sao lọt: compiler không biết method nào sửa struct (`Increment` sửa, `ToString` không), và phải cho gọi method trên giá trị tạm
  (không thì `list[0].ToString()` cũng bị cấm) → chỉ bắt được **gán thẳng field**.
- ⭐ Đây là lý do **struct mutable bị coi là nguy hiểm**. Cách .NET làm: struct **immutable** — method trả **giá trị mới** thay vì sửa:
  ```csharp
  DateTime d = DateTime.Today;
  d.AddDays(1);          // ❌ bug kinh điển: AddDays trả DateTime MỚI, kết quả bị bỏ
  d = d.AddDays(1);      // ✅ gán lại
  ```

## Câu 3: struct đi qua interface
| Dòng | `c.Value` | hộp (`i`, `j`) |
| --- | --- | --- |
| `var c = new Counter()` | 0 | — |
| `ICounter i = c` → **box** | 0 | 0 (bản copy) |
| `i.Increment()` ×2 | 0 | 2 |
| `c.Increment()` | **1** | 2 — `this` = địa chỉ `c`, không đụng hộp |
| **(D)** | `1 2` | |
| `ICounter j = i` → copy **địa chỉ** | 1 | 2 — `i`, `j` cùng hộp |
| `j.Increment()` → **(E)** | | `3 3` |

```
STACK                  HEAP
c [ Value = 1 ]        ← struct thật, sửa trực tiếp
i [ ● ]──────┐
j [ ● ]──────┴──────►  hộp [ header | type ptr → Counter | Value = 3 ]
```

- `i.Increment()`: gọi qua interface → theo type pointer của hộp tới `Counter.Increment`, `this` = **địa chỉ dữ liệu trong hộp** → sửa hộp tại chỗ.
- ⭐ Sau khi box, struct **cư xử như reference type** (chia sẻ qua địa chỉ). `c` và hộp là **2 thế giới tách rời** — sửa bên nào cũng không ảnh hưởng bên kia.
- ⭐ Bẫy thực tế — truyền struct vào method nhận **interface**:
  ```csharp
  void Bump(ICounter x) => x.Increment();
  Bump(c);              // c không đổi: method sửa một hộp copy rồi bỏ
  ```

## Câu 4: bản copy phòng thủ (defensive copy)
Compiler phải giữ lời hứa `readonly`, nhưng **không biết** `Increment()` có sửa struct không → **copy ngầm rồi gọi trên bản copy**:

```csharp
// Compiler dịch Bump() thành:
public void Bump()
{
    Counter temp = RO;     // defensive copy
    temp.Increment();      // sửa temp
}                          // temp bị bỏ → RO vẫn 0
```
```
// IL: ldfld (lấy GIÁ TRỊ = copy) thay vì ldflda (lấy ĐỊA CHỈ)
ldarg.0
ldfld    Holder::RO
stloc    temp
ldloca   temp
call     Counter::Increment()
```

| Viết | Kết quả |
| --- | --- |
| `RO.Value = 5;` | ❌ **CS0191** — field readonly chỉ gán trong constructor (compiler bắt được) |
| `RO.Increment();` | ✅ compile, sửa bản copy → **bug âm thầm**, không cảnh báo |

- Cùng mẫu hình Câu 2: gán thẳng field → bị chặn; sửa qua method → lọt.
- Tham số `in` (A.3) cũng vậy — `in` là `ref` chỉ đọc → gọi method trên struct không `readonly` cũng sinh defensive copy.

## Câu 5: `readonly struct` — struct immutable
```csharp
readonly struct Counter                                    // C# 7.2
{
    public int Value { get; }
    public Counter(int value) => Value = value;
    public Counter Increment() => new Counter(Value + 1);  // không sửa this — trả Counter MỚI
}

c       = c.Increment();                                   // thay đổi = GÁN LẠI, như DateTime
list[0] = list[0].Increment();
h.Prop  = h.Prop.Increment();
```
- `readonly struct` → compiler **bắt buộc** mọi field `readonly`; method nào sửa `this` → **lỗi compile**.

| Bẫy | Với `readonly struct` |
| --- | --- |
| Câu 1–2: sửa qua property/indexer bị mất | không method nào sửa được → buộc phải viết phép gán, thay đổi hiện rõ trong code |
| Câu 3: hộp và bản gốc lệch nhau | không ai thay đổi → copy hay chia sẻ đều như nhau |
| Câu 4: defensive copy | compiler biết method không sửa → **không copy**, truyền thẳng địa chỉ → đúng và nhanh hơn |

- ⭐ **Dữ liệu immutable → copy hay chia sẻ không còn khác nhau.** Mọi bẫy struct đều đến từ việc **sửa**.
  ⇒ Best practice: **không viết struct mutable**.
- Rủi ro còn lại: quên gán kết quả (`d.AddDays(1);`) — dễ thấy hơn vì có giá trị trả về bị bỏ.
- `readonly` member (C# 8): đánh dấu từng method không sửa struct (`public readonly int Get() => Value;`) → bỏ defensive copy cho method đó.
- `readonly record struct` (C# 10): `public readonly record struct Money(decimal Amount, string Currency);` — 1 dòng: struct immutable + so sánh theo giá trị (B.5).

## Struct mutable ngoài thực tế
Ví dụ `Counter` là dựng ra để luyện cơ chế — code nghiệp vụ không viết struct mutable (guideline .NET: **tránh**).
Nhưng bẫy gặp thật khi **đọc** code tối ưu hiệu năng:

| Gặp ở | Là gì | Bẫy |
| --- | --- | --- |
| Unity `transform.position.x = 5f;` | `Vector3` struct mutable, `position` là property | **CS1612** (Câu 2) → `var p = transform.position; p.x = 5f; transform.position = p;` |
| `List<T>.Enumerator` | struct mutable **cố ý** — `foreach` trên `List<T>` không cấp phát | gán vào `IEnumerator<T>` → box; copy enumerator → 2 bản chạy độc lập (Câu 3) |
| `SpinLock` | khoá đa luồng, struct mutable | không truyền by value, không để field `readonly` — copy khoá = khoá vô dụng |

- Chọn struct chỉ vì **hiệu năng** — tránh cấp phát heap (A.4). Guideline Microsoft, cần **đủ**: biểu diễn **một giá trị**,
  **nhỏ** (~≤ 16 byte), **immutable**, ít bị box. Ví dụ `int`, `DateTime`, `Guid`; CommerceCore: `Money`, `Quantity`.
