# A.3.1 IL: `ref`, `out`, `in`

Liên quan: [[oop_learning_plan]] · Tách từ: [[A.3_Truyen_tham_so]] · Nền: [[0.0.1_Doc_IL_may_stack]] · [[0.1.1_IL_this_va_static]] (mẫu `count++`)

> - Truyền thường: bên gọi đẩy **giá trị** (`ldloc x`), method sửa **ô tham số của nó** (`starg`) → `x` không đổi.
> - `ref`: bên gọi đẩy **địa chỉ** biến (`ldloca x`), method đọc / ghi **qua địa chỉ** (`ldind` / `stind`) → ghi thẳng vào ô `x`.
> - `ref`, `out`, `in` cùng một kiểu tham số `int32&`, chỉ khác cờ `[out]` / `[in]` trong metadata.
>   - Luật "phải gán", "chỉ đọc" là của compiler.

```csharp
int x = 1;
Bump(x);
BumpRef(ref x);
Console.WriteLine(x);   // 2

void Bump(int n)        { n++; }
void BumpRef(ref int n) { n++; }
```

`Bump`, `BumpRef` là local function không dùng biến bên ngoài → IL là static method tên dài (`<<Main>$>g__Bump|…`), rút gọn thành `Bump`.

## 1. Chỗ gọi
`Bump(x)`, `x` = 1:

| Lệnh | Stack sau lệnh | Ghi chú |
| --- | --- | --- |
| `ldloc x` | `[1]` | copy **giá trị** của `x` |
| `call Bump(int32)` | `[]` | `n` = ô mới chứa `1` |

`BumpRef(ref x)`:

| Lệnh | Stack sau lệnh | Ghi chú |
| --- | --- | --- |
| `ldloca x` | `[&x]` | **địa chỉ** ô `x` |
| `call BumpRef(int32&)` | `[]` | `n` chứa địa chỉ `x` |

## 2. Bên trong method
`Bump` — `n++` trên ô của chính nó:

| Lệnh | Stack sau lệnh | Ghi chú |
| --- | --- | --- |
| `ldarg.0` | `[1]` | giá trị `n` |
| `ldc.i4.1` | `[1, 1]` | |
| `add` | `[2]` | |
| `starg.s n` | `[]` | ghi vào **ô tham số `n`** — `x` vẫn `1` |
| `ret` | | |

`BumpRef` — `n++` qua địa chỉ:

| Lệnh | Stack sau lệnh | Ghi chú |
| --- | --- | --- |
| `ldarg.0` | `[&x]` | bản địa chỉ dành cho `stind.i4` (cuối) |
| `ldarg.0` | `[&x, &x]` | bản địa chỉ dành cho `ldind.i4` ngay sau |
| `ldind.i4` | `[&x, 1]` | lấy địa chỉ, đẩy `int` đang nằm ở đó |
| `ldc.i4.1` | `[&x, 1, 1]` | |
| `add` | `[&x, 2]` | |
| `stind.i4` | `[]` | lấy `2` và `&x` → ghi `2` vào **ô `x`** |
| `ret` | | |

- ⭐ Cùng mẫu với `count++` trên field (0.1.1): đẩy "chỗ để ghi" trước, tính giá trị, rồi ghi.
  - Field: `ldfld` / `stfld` · qua địa chỉ: `ldind` / `stind`.

## 3. Chữ ký: 3 từ khoá, 1 kiểu tham số
```
.method static void A(int32& n)          // ref
.method static void B([out] int32& n)    // out: thêm cờ [out]
.method static void C([in] int32& n)     // in:  thêm cờ [in] + attribute IsReadOnly
```
- `int32&` = **managed pointer**: địa chỉ mà GC theo dõi được (trỏ vào object trên heap thì GC dời object vẫn cập nhật).
- CLR không kiểm tra "`out` phải gán", "`in` chỉ đọc" — đó là luật compiler (CS0177, CS8331, CS0165).
- Hệ quả: 2 overload chỉ khác `ref` / `out` / `in` → **CS0663** (chữ ký trùng nhau ở mức IL).
