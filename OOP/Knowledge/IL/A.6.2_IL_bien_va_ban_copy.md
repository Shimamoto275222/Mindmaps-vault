# A.6.2 IL: biến và bản copy

Liên quan: [[oop_learning_plan]] · Tách từ: [[A.6_Struct_mutable]] · [[A.6.1_Mang_va_List]] · Nền: [[0.0.1_Doc_IL_may_stack]] · [[A.4.1_IL_boxing_unboxing]] (`ldloca`)

> - Gọi method trên struct cần `this` là **địa chỉ**.
> - Biểu thức là **biến** → IL lấy thẳng địa chỉ ô thật (`ldflda`, `ldelema`) → sửa thật.
> - Biểu thức là **giá trị** (getter, indexer, field `readonly`) → trên stack chỉ có bản copy.
>   - Muốn có địa chỉ phải cất vào **biến tạm** (`stloc temp` + `ldloca temp`) → method sửa biến tạm, ô thật không đổi.

```csharp
var h = new Holder();
h.Field.Increment();       // (1)
h.Prop.Increment();        // (2)

var list = new List<Counter> { new Counter() };
list[0].Increment();       // (3)

var arr = new Counter[1];
arr[0].Increment();        // (4)

struct Counter
{
    public int Value;
    public void Increment() => Value++;
}

class Holder
{
    public Counter Field;
    public Counter Prop { get; set; }
    public readonly Counter RO;
    public void Bump() => RO.Increment();      // vòng 3
}
```

`{0}` trong bảng = **cả struct** `Counter` (`Value = 0`) nằm trên stack.

## 1. (1) `h.Field.Increment()` — field là biến
| Lệnh | Stack sau lệnh | Ghi chú |
| --- | --- | --- |
| `ldloc h` | `[h]` | |
| `ldflda Holder::Field` | `[&h.Field]` | lấy `h`, đẩy **địa chỉ** field trong object |
| `call Counter::Increment()` | `[]` | `this` = `&h.Field` → sửa ô thật → `1` |

## 2. (2) `h.Prop.Increment()` — property là method
| Lệnh | Stack sau lệnh | Ghi chú |
| --- | --- | --- |
| `ldloc h` | `[h]` | |
| `callvirt Holder::get_Prop()` | `[{0}]` | getter trả **giá trị** — bản copy nằm trên stack |
| `stloc temp` | `[]` | cất bản copy vào biến tạm compiler thêm |
| `ldloca temp` | `[&temp]` | địa chỉ **biến tạm** |
| `call Counter::Increment()` | `[]` | `temp.Value = 1`; ô trong `h` vẫn `0` |

(3) `list[0].Increment()` y hệt, chỉ thay getter bằng indexer: `ldloc list`, `ldc.i4.0`, `callvirt List<Counter>::get_Item(int)` → `[{0}]` → `stloc temp` …

## 3. (4) `arr[0].Increment()` — phần tử mảng là biến
| Lệnh | Stack sau lệnh | Ghi chú |
| --- | --- | --- |
| `ldloc arr` | `[arr]` | |
| `ldc.i4.0` | `[arr, 0]` | chỉ số |
| `ldelema Counter` | `[&arr[0]]` | lấy mảng + chỉ số, đẩy **địa chỉ** phần tử |
| `call Counter::Increment()` | `[]` | sửa ô thật → `1` |

- ⭐ Nhìn lệnh ngay trước `call`:
  - `ldflda` / `ldelema` → sửa thật.
  - `stloc temp` + `ldloca temp` → sửa bản copy.
- Mảng có **lệnh riêng** trong IL (A.6.1): `newarr` tạo · `ldelem` đọc giá trị (copy) · `ldelema` lấy địa chỉ · `stelem` ghi.
  - `List<T>` không có lệnh riêng: `list[0]` chỉ là `callvirt get_Item` như mọi method.
- CS1612 (`list[0].Value = 5`): ghi field của struct cần **địa chỉ** struct.
  - `get_Item` chỉ đẩy giá trị → chỉ còn cách ghi vào `temp` rồi bỏ → chắc chắn là bug → compiler chặn.

## 4. Vòng 3: `Bump()` trên field `readonly` — defensive copy
| Lệnh | Stack sau lệnh | Ghi chú |
| --- | --- | --- |
| `ldarg.0` | `[this]` | object `Holder` |
| `ldfld Holder::RO` | `[{0}]` | **`ldfld`** (giá trị = copy), không phải `ldflda` |
| `stloc temp` | `[]` | defensive copy |
| `ldloca temp` | `[&temp]` | |
| `call Counter::Increment()` | `[]` | sửa `temp`; `RO` vẫn `0` |
| `ret` | | |

- Bỏ `readonly` → `ldarg.0`, **`ldflda`** `Holder::RO`, `call Counter::Increment()` → sửa thật.
- Compiler không đưa địa chỉ field `readonly` cho method: đưa ra thì method ghi được vào field → phá lời hứa `readonly`.
