# A.4 Boxing và unboxing

Liên quan: [[oop_learning_plan]] · Trước: [[A.3_Truyen_tham_so]] · Sau: [[A.5_Boxing_va_generics]] · Nền: [[A.1_Value_type_va_reference_type]] · [[0.1_Class_va_object]] (header, type pointer)

> **Boxing** xảy ra khi value type được đưa vào chỗ có kiểu `object` hoặc interface — kể cả **ngầm** (tham số `object`, `ArrayList.Add`,
> method chỉ có ở `object` như `GetType`). Runtime tạo một **hộp** trên heap (header + type pointer trỏ tới MethodTable `Int32` có sẵn
> \+ **bản copy** giá trị) rồi trả về **địa chỉ hộp**. **Unboxing** kiểm tra type pointer có **đúng kiểu đã box** (sai → `InvalidCastException`,
> kể cả `int` → `long`) rồi copy giá trị ra. Giá: mỗi lần box = **1 lần cấp phát heap + việc cho GC**; mỗi lần box là một hộp mới
> → `==` trên 2 hộp (so reference) là `False`.

```csharp
int a = 5;
object o = a;              // (1)
a = 10;
Console.WriteLine(o);      // (2) 5

int  b = (int)o;           // (3) ✅
long c = (long)o;          // (4) ❌ InvalidCastException

IComparable cmp = 7;                          // (5) box
Console.WriteLine("{0}", a);                  // (6) box
var list1 = new ArrayList();  list1.Add(a);   // (7) box
var list2 = new List<int>();  list2.Add(a);   // (8) KHÔNG box

// Vòng 2: boxing ẩn khi gọi method
int n = 42;
string s = n.ToString();          // (9)  KHÔNG box
Type   t = n.GetType();           // (10) box

object o1 = n;
object o2 = n;
Console.WriteLine(o1 == o2);      // (11) False
Console.WriteLine(o1.Equals(o2)); // (12) True
```

| Câu hỏi | Đáp |
| --- | --- |
| 1. (2) in gì? Dòng (1) làm gì trong bộ nhớ? | `5` · tạo **hộp** trên heap (header + type pointer → MethodTable `Int32` + **bản copy** giá trị), `o` giữ địa chỉ hộp |
| 2. Dòng (4) thì sao? | Compile ✅, chạy ❌ `InvalidCastException` — unboxing phải **đúng kiểu đã box** |
| 3. Dòng nào boxing? | (5), (6), (7) · (8) không — nhìn **kiểu tham số** của method |
| 4. (9), (10) có box không? | (9) ❌ — `Int32` **tự override** `ToString`, `this` = địa chỉ biến · (10) ✅ — `GetType` **chỉ có ở `object`**, cần type pointer |
| 5. (11), (12) in gì? | `False` — `==` trên `object` so **reference**, 2 lần box = 2 hộp · `True` — `Equals` virtual → `Int32.Equals` so **giá trị** |

## Boxing / unboxing là gì
- `object`, interface là reference type → biến phải trỏ tới **object thật** có header + type pointer.
  Value type chỉ là dữ liệu trần, **không header, không type pointer** (A.1) → không có gì để trỏ.
- **Boxing** — đưa value type vào chỗ cần reference (`object`, interface):
  1. Cấp phát object mới trên heap ("hộp"): header + type pointer + chỗ chứa dữ liệu.
  2. **Copy** giá trị vào hộp.
  3. Trả về địa chỉ hộp.
- **Unboxing** — chiều ngược, cast `(int)o`:
  1. Kiểm tra type pointer của hộp có **đúng kiểu** mình xin.
  2. **Copy** giá trị ra.
- IL có lệnh riêng: `box`, `unbox.any`.

```
STACK                GC HEAP
a [ 10 ]  ← a = 10 chỉ ghi vào ô a
o [ ● ]──────────► ┌ hộp ─────────────────────────────┐
                   │ header                            │
                   │ type pointer → MethodTable Int32  │ ← cho biết "trong hộp là int"
                   │ 5                                 │ ← bản copy lúc boxing
                   └───────────────────────────────────┘
```

- ⭐ Hộp chứa **bản copy** → sửa biến gốc sau đó không ảnh hưởng hộp, và ngược lại.
- Type pointer trỏ tới **MethodTable của kiểu** (`Int32`), không phải trỏ vào object.

## Vì sao có boxing — cái giá
- C# có **hệ thống kiểu thống nhất**: mọi kiểu, kể cả `int`, đều kế thừa `object` → `5.ToString()` được, biến `object` chứa được mọi thứ.
- Bình thường value type vẫn nhẹ; chỉ khi bị dùng **như object** mới tốn công tạo hộp.
- ⭐ Giá: mỗi lần box = **1 lần cấp phát heap + việc cho GC**. Box trong vòng lặp 1 triệu lần = 1 triệu object nhỏ.

## Unboxing phải đúng kiểu
`long c = (long)o;` — hộp chứa `int`:
- **Compile ✅**: compiler chỉ biết `o` là `object`, biết đâu trong hộp là `long`.
- **Chạy ❌ `InvalidCastException`**: type pointer là `Int32`, xin `Int64` → không khớp.
- ⭐ Unboxing chỉ **kiểm tra kiểu + copy byte**, **không chuyển đổi**. Đổi `int` → `long` cần lệnh IL riêng (`conv.i8`),
  compiler chỉ sinh khi **lúc compile biết chắc** nguồn là `int` — ở đây không biết.

```csharp
long c  = (int)o;             // unbox đúng kiểu int, rồi int → long ngầm định
long c2 = Convert.ToInt64(o); // xem kiểu lúc chạy rồi chuyển — linh hoạt, chậm hơn
```

### `(T)x` làm 3 việc khác nhau
Cùng cú pháp, compiler sinh lệnh khác nhau tuỳ **kiểu của `x` lúc compile**:

| `(T)x` khi…                              | Thực chất                                                | Đổi dữ liệu?                        |
| ---------------------------------------- | -------------------------------------------------------- | ----------------------------------- |
| số → số (`(int)myLong`)                  | **chuyển đổi số** — IL `conv.i4`                         | ✅ đổi cách biểu diễn               |
| `object` → value type (`(int)o`)         | **unboxing** — kiểm tra kiểu + copy ra                   | ❌ phải **đúng kiểu**               |
| reference → reference (`(Dog)animal`)    | **ép kiểu reference** — kiểm tra kiểu, giữ nguyên địa chỉ | ❌                                  |

- ⭐ `(long)o`: lúc compile `o` là `object` → compiler sinh **unboxing**, không phải chuyển đổi số
  → hộp `int` thì lỗi, dù `int` → `long` vốn là chuyển ngầm hợp lệ.
- `long c = (int)o;` = 2 bước: unbox ra `int`, rồi chuyển ngầm `int` → `long`.
- Chuyển đổi số (ngầm định/tường minh, `checked`, tràn số) và ép kiểu reference: C.6.

## Boxing ngầm — nhìn kiểu tham số
| Dòng | Boxing? | Vì sao |
| --- | --- | --- |
| (5) `IComparable cmp = 7` | ✅ | interface là reference type → `cmp` phải trỏ tới object |
| (6) `Console.WriteLine("{0}", a)` | ✅ | overload `WriteLine(string format, object? arg0)` |
| (7) `ArrayList.Add(a)` | ✅ | `Add(object? value)` — `ArrayList` có từ .NET 1.0, chưa có generic, lưu mọi thứ dạng `object` |
| (8) `List<int>.Add(a)` | ❌ | `Add(int item)` — bên trong `List<int>` là mảng `int[]` thật |

- ⭐ Boxing xảy ra mỗi khi value type đi vào chỗ có kiểu `object` / interface — kể cả **tham số của method** mình gọi, không cần tự viết `object`.
- `List<int>` không box nhờ generic **giữ nguyên kiểu tới lúc chạy** (reified) → chi tiết ở A.5.

## Gọi method trên value type: khi nào box
Hỏi: method **được định nghĩa ở đâu**?

| Dòng | Method định nghĩa ở | `this` cần gì | Box? |
| --- | --- | --- | --- |
| (9) `n.ToString()` | **`Int32` tự override** | chỉ cần **địa chỉ biến `n`** — `Int32` hiểu dữ liệu của chính nó | ❌ |
| (10) `n.GetType()` | **chỉ có ở `object`**, không override được | object thật **có type pointer** — `GetType` đọc chính type pointer | ✅ |

```
// (9): this = địa chỉ biến n, gọi thẳng Int32.ToString
ldloca.s n
call     instance string System.Int32::ToString()

// (10): phải tạo hộp trước
ldloc.0
box      System.Int32
call     instance class System.Type System.Object::GetType()
```

- ⭐ Trong method của struct, **`this` là địa chỉ của biến** (như tham số `ref`, A.3) — không phải object, không cần hộp.
- ⭐ Quy tắc: method struct **tự định nghĩa / override** → không box · method **chỉ thừa kế từ `object`/`ValueType`** → box
  (`GetType()` luôn vậy; `ToString`/`Equals`/`GetHashCode` nếu struct **không override**).
- Bẫy struct tự viết: không override `ToString`/`Equals` → mỗi lần gọi đều box; `ValueType.Equals` mặc định còn chậm (B.2).
- JIT mới có thể biến `n.GetType()` thành hằng `typeof(int)`, không cấp phát — nhưng về ngữ nghĩa / IL vẫn là boxing.

## Mỗi lần box = một hộp mới
- (11) `False`: `o1`, `o2` là **2 hộp khác nhau**. `==` được chọn **lúc compile** theo kiểu khai báo (`object`) → so **reference**.
- (12) `True`: `Equals` là **virtual** → lúc chạy đi theo type pointer tới `Int32.Equals(object)` → unbox `o2`, so **giá trị**.
- ⭐ `==` chọn lúc compile theo kiểu khai báo · `Equals` (virtual) chọn lúc chạy theo kiểu thật → B.1, C.3.

## Java
- Cùng ý tưởng, gọi là **autoboxing**: `int` → `Integer` (wrapper class).
- ⭐ Java autobox qua `Integer.valueOf` — **cache sẵn -128..127** → số nhỏ dùng chung hộp:
  `Integer a = 127, b = 127; a == b` → `true` · `128` → `false`. C# không cache → `==` trên 2 hộp luôn `False` (B.1).
- Unbox sai kiểu: `Object o = 5; long c = (long) o;` → `ClassCastException` (hộp là `Integer`, không phải `Long`).
- Generic dùng *type erasure*: `List<Integer>` bên trong là `Object[]`, không viết được `List<int>` → **luôn box** (A.5).
