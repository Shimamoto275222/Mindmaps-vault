# A.4.1 IL: boxing và unboxing

Liên quan: [[oop_learning_plan]] · Tách từ: [[A.4_Boxing_unboxing]] · Nền: [[0.0.1_Doc_IL_may_stack]]

> - Boxing là lệnh `box T`: lấy **giá trị** ở đỉnh stack, tạo hộp trên heap, đẩy **reference tới hộp**.
> - Unboxing là `unbox.any T`: lấy reference, kiểm tra type pointer đúng `T`, đẩy **bản copy** giá trị.
>   - Đổi `int` → `long` là lệnh khác (`conv.i8`), unbox không tự làm.
> - Gọi method trên value type:
>   - Method `Int32` tự có → đẩy **địa chỉ biến** (`ldloca`), không box.
>   - Method chỉ có ở `object` → `box` trước.

```csharp
using System.Collections;

int a = 5;
object o = a;              // (1) box
int  b = (int)o;           // (3) unbox
long d = (int)o;           // unbox int, rồi int → long

var list1 = new ArrayList();  list1.Add(a);   // (7) box
var list2 = new List<int>();  list2.Add(a);   // (8) KHÔNG box

int n = 42;
string s = n.ToString();   // (9)  KHÔNG box
Type   t = n.GetType();    // (10) box

long c = (long)o;          // (4) ❌ InvalidCastException
```

## 1. (1) box, (3) unbox
(1) `object o = a;`

| Lệnh | Stack sau lệnh | Ghi chú |
| --- | --- | --- |
| `ldloc a` | `[5]` | copy **giá trị** của `a` |
| `box Int32` | `[hộp]` | lấy `5`, cấp hộp trên heap (header + type pointer `Int32` + `5`), đẩy reference |
| `stloc o` | `[]` | `o` giữ địa chỉ hộp |

(3) `int b = (int)o;`

| Lệnh | Stack sau lệnh | Ghi chú |
| --- | --- | --- |
| `ldloc o` | `[hộp]` | |
| `unbox.any Int32` | `[5]` | type pointer là `Int32` ✅ → copy `5` ra |
| `stloc b` | `[]` | |

## 2. `long d = (int)o` và (4) `(long)o`
`long d = (int)o;`

| Lệnh | Stack sau lệnh | Ghi chú |
| --- | --- | --- |
| `ldloc o` | `[hộp]` | |
| `unbox.any Int32` | `[5]` | đúng kiểu ✅ |
| `conv.i8` | `[5L]` | `int` → `long`: lệnh **riêng**, sau unbox |
| `stloc d` | `[]` | |

(4) `long c = (long)o;`

| Lệnh | Stack sau lệnh | Ghi chú |
| --- | --- | --- |
| `ldloc o` | `[hộp]` | |
| `unbox.any Int64` | 💥 | type pointer `Int32` ≠ `Int64` → `InvalidCastException` |

- ⭐ `unbox.any` chỉ **kiểm tra + copy**, không có bước chuyển đổi.
  - Compiler chỉ chèn `conv.i8` khi **lúc compile biết chắc** giá trị là `int`.
  - `(long)o` thì compiler chỉ biết `o` là `object` → sinh thẳng `unbox.any Int64`.
- `(int)myLong` (số → số): chỉ có `conv.i4`, không có `unbox`.

## 3. (7), (8): box ngầm vì kiểu tham số
(7) `list1.Add(a)` — `ArrayList.Add(object)`, trả `int` (vị trí vừa thêm):

| Lệnh | Stack sau lệnh | Ghi chú |
| --- | --- | --- |
| `ldloc list1` | `[list1]` | `this` |
| `ldloc a` | `[list1, 5]` | |
| `box Int32` | `[list1, hộp]` | compiler **chèn ngầm** vì tham số kiểu `object` |
| `callvirt ArrayList::Add(object)` | `[0]` | lấy `list1` + hộp, đẩy vị trí `0` |
| `pop` | `[]` | kết quả không dùng → bỏ |

(8) `list2.Add(a)` — `List<int>.Add(T)`:

| Lệnh | Stack sau lệnh | Ghi chú |
| --- | --- | --- |
| `ldloc list2` | `[list2]` | `this` |
| `ldloc a` | `[list2, 5]` | |
| `callvirt List<int>::Add(!0)` | `[]` | `!0` = tham số kiểu thứ nhất (`T`), ở đây là `int` → đẩy thẳng giá trị, **không `box`** |

- IL ghi rõ `List<int>` — kiểu generic còn nguyên tới lúc chạy (reified, A.5).

## 4. (9), (10): gọi method trên value type
(9) `n.ToString()` — `Int32` tự override:

| Lệnh | Stack sau lệnh | Ghi chú |
| --- | --- | --- |
| `ldloca n` | `[&n]` | **địa chỉ** biến `n`, không phải giá trị |
| `call Int32::ToString()` | `["42"]` | `this` = `&n` |
| `stloc s` | `[]` | |

(10) `n.GetType()` — chỉ có ở `object`:

| Lệnh | Stack sau lệnh | Ghi chú |
| --- | --- | --- |
| `ldloc n` | `[42]` | giá trị |
| `box Int32` | `[hộp]` | `GetType` đọc type pointer → cần object thật |
| `call Object::GetType()` | `[typeof(int)]` | `this` = hộp |
| `stloc t` | `[]` | |

- ⭐ `ldloca` (hậu tố `a`) = đẩy **địa chỉ**: method của struct nhận `this` là địa chỉ biến → không cần hộp.
- (10) dùng `call`, không `callvirt`: kết quả `box` chắc chắn khác null, `GetType` không virtual.
