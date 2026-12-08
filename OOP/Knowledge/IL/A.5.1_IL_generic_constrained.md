# A.5.1 IL: generic và `constrained.`

Liên quan: [[oop_learning_plan]] · Tách từ: [[A.5_Boxing_va_generics]] · Nền: [[0.0.1_Doc_IL_may_stack]] · [[A.4.1_IL_boxing_unboxing]] (`box`, `ldloca`)

> - Chỗ gọi generic ghi rõ kiểu đã suy ra (`Bigger<int>`) → kiểu còn nguyên tới lúc chạy (reified).
> - Bên trong `Bigger<T>`, compiler chưa biết `T` là struct hay class nên gọi method qua **địa chỉ** của `a` với tiền tố **`constrained.`**:
>   - JIT dịch riêng cho `T = int` → gọi thẳng `Int32.CompareTo(int)`, không box.
> - `BiggerObj` nhận `IComparable` / `object` → bên gọi phải `box` cả 2 số.

```csharp
static bool Bigger<T>(T a, T b) where T : IComparable<T> => a.CompareTo(b) > 0;
static bool BiggerObj(IComparable a, object b)           => a.CompareTo(b) > 0;

Bigger(5, 3);       // (1) không box
BiggerObj(5, 3);    // (2) box 2 lần
```

## 1. Chỗ gọi
(1) `Bigger(5, 3)`:

| Lệnh | Stack sau lệnh | Ghi chú |
| --- | --- | --- |
| `ldc.i4.5` | `[5]` | |
| `ldc.i4.3` | `[5, 3]` | |
| `call Bigger<int32>(!!0, !!0)` | `[true]` | IL ghi rõ `T = int` (compiler suy ra)<br>`!!0` = tham số kiểu thứ nhất của method |
| `pop` | `[]` | kết quả không dùng |

(2) `BiggerObj(5, 3)`:

| Lệnh | Stack sau lệnh | Ghi chú |
| --- | --- | --- |
| `ldc.i4.5` | `[5]` | |
| `box Int32` | `[hộp5]` | tham số kiểu `IComparable` → cần object |
| `ldc.i4.3` | `[hộp5, 3]` | |
| `box Int32` | `[hộp5, hộp3]` | tham số kiểu `object` |
| `call BiggerObj(IComparable, object)` | `[true]` | |
| `pop` | `[]` | |

## 2. Bên trong `Bigger<T>`, `T = int`
| Lệnh | Stack sau lệnh | Ghi chú |
| --- | --- | --- |
| `ldarga a` | `[&a]` | **địa chỉ** `a` — dùng được cho cả struct lẫn class |
| `ldarg.1` | `[&a, 3]` | `b` |
| `constrained. !!T` | `[&a, 3]` | tiền tố, không đổi stack: báo cho lệnh gọi ngay sau biết `this` đang là địa chỉ một `T` |
| `callvirt IComparable<T>::CompareTo(!0)` | `[1]` | `T = int` → gọi thẳng `Int32.CompareTo(int)` với `this` = `&a` |
| `ldc.i4.0` | `[1, 0]` | |
| `cgt` | `[1]` | `1 > 0` → `1` (true) |
| `ret` | | |

`constrained.` + lệnh gọi, tuỳ `T`:

| `T` là | JIT làm gì |
| --- | --- |
| value type **tự có** method (`int` có `CompareTo(int)`) | gọi thẳng, `this` = địa chỉ → **không box** |
| value type **không tự có** (method chỉ có ở `object`) | box rồi mới gọi |
| reference type | đọc reference tại địa chỉ, gọi như bình thường |

- JIT dịch **bản riêng** của `Bigger<T>` cho mỗi value type (A.5) → với `int`, nhánh trên đã chốt lúc JIT, lúc chạy không tốn gì thêm.
- Bên trong `BiggerObj`: `a.CompareTo(b)` gọi qua interface → vào `Int32.CompareTo(object)` → unbox `b` để so.
