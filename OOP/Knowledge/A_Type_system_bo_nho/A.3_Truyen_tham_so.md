# A.3 Truyền tham số

Liên quan: [[oop_learning_plan]] · Trước: [[A.2_Stack_va_heap]] · Sau: [[A.4_Boxing_unboxing]] · Nền: [[A.1_Value_type_va_reference_type]] (quy tắc `=`) · IL: [[A.3.1_IL_ref_out_in]]

> - Mặc định C# **truyền by value**: tham số là **ô mới chứa bản copy** (value type → copy dữ liệu, reference type → copy địa chỉ).
>   - ⇒ Bên gọi **thấy khi object bị sửa**, **không thấy khi tham số bị gán lại**.
> - **`ref`** truyền địa chỉ của chính biến → tham số là **tên khác của biến gốc**: sửa hay gán lại đều ảnh hưởng.
> - **`out`** trả thêm kết quả (bên gọi không cần gán trước; method bắt buộc gán, không đọc trước khi gán).
> - **`in`** là `ref` **chỉ đọc**, để truyền struct lớn không copy.
> - Java không có `ref`/`out` → luôn by value.
>   - "Object được truyền by reference" sai — **reference được truyền by value**.

```csharp
void Change(List<int> list)
{
    list.Add(4);
    list = new List<int> { 99 };
    list.Add(100);
}

void ChangeRef(ref List<int> list)
{
    list.Add(4);
    list = new List<int> { 99 };
    list.Add(100);
}

void Bump(int n)        { n++; }
void BumpRef(ref int n) { n++; }

var numbers = new List<int> { 1, 2, 3 };
Change(numbers);
Console.WriteLine(string.Join(",", numbers));    // (a) 1,2,3,4

var numbers2 = new List<int> { 1, 2, 3 };
ChangeRef(ref numbers2);
Console.WriteLine(string.Join(",", numbers2));   // (b) 99,100

int x = 1;
Bump(x);
BumpRef(ref x);
Console.WriteLine(x);                            // (c) 2
```

| Câu hỏi | Đáp |
| --- | --- |
| 1. Output (a), (b), (c)? | `1,2,3,4` · `99,100` · `2` |
| 2. `Change(numbers)`: `list` chứa gì? `ChangeRef(ref numbers2)`: `list` là gì? | by value: `list` là **ô mới** chứa **bản copy địa chỉ**<br>`ref`: `list` là **tên khác của chính ô `numbers2`** |
| 3. `B(out int n) { }`, `C(in int n) { n = 5; }`, `A(ref u)`, `B(out u)` với `u` chưa gán — cái nào compile? | ❌ CS0177 · ❌ CS8331 · ❌ CS0165 · ✅ (xem mục `out`/`in`) |
| 4. Java `swap(String a, String b)` hoán đổi `a`, `b` → in gì? | `XY` — chỉ 2 ô copy bị đổi.<br>Java luôn truyền by value |
| 5. Java muốn swap thì làm sao? | Không đổi được biến của bên gọi.<br>Hoán đổi phần tử trong mảng/list · trả kết quả về · bọc vào holder |

## 1. Mặc định: by value
- Gọi `Change(numbers)` → `Change` có **ô nhớ mới** `list` trong frame của nó, gán bằng **bản copy nội dung** ô `numbers` (đúng quy tắc `=` của A.1, áp cho tham số).
- `numbers` và `list` là **2 ô riêng**, cùng trỏ 1 List → `Add` thấy được, `list = new …` chỉ đổi ô `list`.

## 2. `ref`: by reference — tham số là bí danh
- Không có ô mới.
- Thứ được truyền là **địa chỉ của ô biến** (không phải địa chỉ List) → mọi thao tác trên `list` tác động thẳng vào ô `numbers2`.

```
Change(numbers): by value
frame Main              frame Change              HEAP
numbers [ ● ]─────────────────────────────────►  List#1: 1,2,3,4
list    [ ● ]─────────────────────────────────►  (cùng List#1 — list là bản copy địa chỉ)
list = new …  → chỉ ghi vào ô list:   list [ ● ]──► List#2: 99,100
                                      numbers vẫn trỏ List#1  →  (a) = 1,2,3,4

ChangeRef(ref numbers2): by reference
frame Main                frame ChangeRef
numbers2 [ ● ]──────────────────────────────────► List#1: 1,2,3,4
    ▲
    └─────────── list [ địa chỉ của Ô numbers2 ]   ← list = "tên khác" của numbers2
list = new …  → ghi vào CHÍNH Ô numbers2:  numbers2 [ ● ]──► List#2: 99,100
                List#1 không còn ai trỏ → GC dọn
```

| Dòng  | Vì sao                                                                                                                 |
| ----- | ---------------------------------------------------------------------------------------------------------------------- |
| (a)   | `Add(4)` sửa object chung.<br>`list = new` chỉ đổi ô copy                                                              |
| (b)   | `Add(4)` → List#1: 1,2,3,4<br>`list = new {99}` **ghi vào chính `numbers2`** → trỏ List#2<br>`Add(100)` → 99,100       |
| (c)   | `Bump(x)`: `n` là bản copy → `x` vẫn 1<br>`BumpRef(ref x)`: `n` là tên khác của `x` → `x` = 2                          |

## 3. ⭐ Hai trục độc lập
|                            | Truyền thường (by value)                                          | `ref` (by reference)                                       |
| -------------------------- | ----------------------------------------------------------------- | ---------------------------------------------------------- |
| **Value type** (`int`)     | copy dữ liệu → sửa `n` **không** ảnh hưởng `x`                    | alias → sửa `n` **là** sửa `x`                             |
| **Reference type** (`List`)| copy địa chỉ → **sửa object**: thấy · **gán lại**: không thấy     | alias → **sửa object**: thấy · **gán lại**: **thấy**       |

- **Value / reference type** (A.1) = *ô nhớ của biến chứa gì*.
- **By value / by reference** (A.3) = *tham số là ô mới hay chính ô của bên gọi*.
- ⭐ "Object trong C# được truyền by reference" là **sai** → đúng: **reference được truyền by value** (copy địa chỉ).
  - Chỉ khi viết `ref` mới thật sự là by reference.
- Phải viết `ref` ở **cả khai báo lẫn chỗ gọi** (`ChangeRef(ref numbers2)`) — cố ý để chỗ gọi thấy ngay biến có thể bị đổi.
- Biến truyền `ref` phải **đã được gán** trước.

## 4. `out` và `in` — 2 biến thể của `ref`
- Cả 3 đều truyền **địa chỉ của biến** (tham số là bí danh), lúc chạy giống hệt nhau.
- Chỉ khác **luật compiler bắt buộc**.
- IL từng lệnh, theo dõi stack: [[A.3.1_IL_ref_out_in]].

```csharp
void A(ref int n) { }
void B(out int n) { }          // ❌ CS0177: out phải được gán trước khi return
void C(in int n)  { n = 5; }   // ❌ CS8331: in là chỉ đọc

int u;                         // chưa gán
A(ref u);                      // ❌ CS0165: ref đòi biến đã gán
B(out u);                      // ✅ out không cần gán trước; sau lời gọi u coi như đã có giá trị
```

### `out` — trả thêm kết quả qua tham số
- Bên gọi **không cần gán trước**.
- Method **bắt buộc gán** trên mọi nhánh trước khi return, **không đọc** được trước khi gán.
```csharp
int Divide(int a, int b, out int remainder)
{
    remainder = a % b;                      // bắt buộc gán
    return a / b;
}
int q = Divide(17, 5, out int r);           // q = 3, r = 2 — khai báo r ngay tại chỗ gọi

if (int.TryParse("42", out var n))          // mẫu TryXxx
    Console.WriteLine(n + 1);
```
- ⭐ Hay gặp nhất: **mẫu `TryXxx`** (`int.TryParse`, `Dictionary.TryGetValue`) — trả `bool` thành công/thất bại, kết quả nằm trong `out`.
  - Tiện viết trong `if`.

### `in` — by reference nhưng chỉ đọc
- Method **không gán được**.
- Mục đích: truyền **struct lớn** mà không copy (struct to → copy tốn kém).
```csharp
double Score(in Snapshot s)    // truyền địa chỉ 8 byte thay vì copy 64 byte
{
    // s = default;            // ❌ chỉ đọc
    return 0;
}
Score(snap);                   // chữ "in" ở chỗ gọi có thể bỏ

readonly struct Snapshot { /* … 64 byte … */ }
```
- Với reference type gần như vô dụng (copy địa chỉ 8 byte vốn rẻ).
- ⭐ Bẫy: struct **không** `readonly` → gọi method trên tham số `in` thì compiler âm thầm tạo **bản copy phòng thủ** (để chắc không bị sửa) → mất lợi ích.
  - `in` nên đi với `readonly struct` (A.6).

### So sánh
|                          | `ref`              | `out`                  | `in`                        |
| ------------------------ | ------------------ | ---------------------- | --------------------------- |
| Bên gọi phải gán trước?  | ✅ bắt buộc         | ❌ không cần            | ✅ bắt buộc                  |
| Method đọc được?         | ✅                  | ❌ trước khi gán        | ✅                           |
| Method gán được?         | ✅ tuỳ ý            | ✅ **bắt buộc gán**     | ❌ cấm                       |
| Viết ở chỗ gọi           | bắt buộc `ref`     | bắt buộc `out`         | tuỳ chọn                    |
| Dùng để                  | sửa biến bên gọi   | trả thêm kết quả       | truyền struct lớn, chỉ đọc  |

## 5. Java: luôn truyền by value
```java
static void swap(String a, String b)
{
    String t = a;
    a = b;
    b = t;
}

String x = "X", y = "Y";
swap(x, y);
System.out.println(x + y);   // XY
```
```
frame main            frame swap              HEAP
x [ ● ]─────────────────────────────────────► "X"
y [ ● ]─────────────────────────────────────► "Y"
                      a [ ● ] → "X"   (bản copy của x)
                      b [ ● ] → "Y"   (bản copy của y)
sau hoán đổi:         a [ ● ] → "Y"
                      b [ ● ] → "X"   ← chỉ 2 ô copy bị đổi
swap return → frame bị bỏ; x, y chưa từng bị đụng → "XY"
```
- `swap` chỉ **gán lại** tham số, không **sửa object** nào → bên ngoài không thấy (như `list = new …` ở (a)).
- ⭐ Java **không có `ref`/`out`**: mọi tham số là ô mới chứa bản copy (nguyên thuỷ → giá trị, object → **địa chỉ**).
  - "Java truyền object by reference" là **sai** → **reference được truyền by value**.
- C# mặc định giống hệt Java, nhưng có `ref` khi cần:
  ```csharp
  static void Swap(ref string a, ref string b) => (a, b) = (b, a);   // đổi chỗ bằng tuple
  Swap(ref x, ref y);   // YX
  ```

### Java muốn swap thì sao
- Không đổi được biến cục bộ của bên gọi.
- Chỉ có 3 cách vòng:

```java
// 1. Hoán đổi phần tử trong mảng / list — phổ biến nhất (thuật toán sắp xếp dùng cách này)
static void swap(String[] arr, int i, int j)
{
    String t = arr[i];
    arr[i] = arr[j];          // SỬA object mảng, không gán lại tham số
    arr[j] = t;
}
Collections.swap(list, 0, 1); // có sẵn cho List

// 2. Trả kết quả về, bên gọi tự gán lại (thực tế: viết thẳng 3 dòng tại chỗ)
record Pair(String first, String second) {}
static Pair swap(String a, String b) { return new Pair(b, a); }

// 3. Bọc vào holder có thể sửa — tự làm lại `ref` bằng tay, bị coi là hack
static void swap(AtomicReference<String> a, AtomicReference<String> b)
{
    String t = a.get();
    a.set(b.get());
    b.set(t);
}
```
- ⭐ Không có `ref`, hàm chỉ ảnh hưởng được bên gọi qua **2 đường**: **sửa object dùng chung** (cách 1, 3) hoặc **trả về giá trị** (cách 2).
  - Không bao giờ **gán lại được biến** của bên gọi.
