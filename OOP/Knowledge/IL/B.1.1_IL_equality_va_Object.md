# B.1.1 IL: `==`, `Equals` và lớp cha `Object`

Liên quan: [[oop_learning_plan]] · Tách từ: [[B.1_Identity_va_equality]] · Nền: [[0.0.1_Doc_IL_may_stack]] · [[0.1.1_IL_this_va_static]] (`arg.0` = `this`)

> - `==` được compiler **chốt xong lúc compile**:
>   - Class có `operator ==` → `call op_Equality` (static).
>   - Không có → lệnh `ceq` so 2 địa chỉ.
> - `Equals` luôn ra `callvirt Object::Equals` — IL **không ghi** `Money.Equals`.
>   - Lúc chạy CLR theo type pointer mới tìm ra code của `Money`.
> - Class không ghi lớp cha → compiler ghi `extends System.Object`.
>   - Constructor nào cũng gọi `Object::.ctor()` trước.

```csharp
var m1 = new Money(10);
var m2 = new Money(10);
object o1 = m1, o2 = m2;

Console.WriteLine(m1 == m2);                   // (1) True
Console.WriteLine(m1.Equals(m2));              // (2) True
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

## 1. (1), (4): `==` chốt lúc compile
(1) `m1 == m2` — khai báo `Money`:

| Lệnh | Stack sau lệnh | Ghi chú |
| --- | --- | --- |
| `ldloc m1` | `[m1]` | |
| `ldloc m2` | `[m1, m2]` | |
| `call Money::op_Equality(Money, Money)` | `[true]` | static, 2 tham số, **không có `this`**<br>Method nào chạy đã ghi cứng lúc compile |
| `call Console::WriteLine(bool)` | `[]` | |

(4) `o1 == o2` — khai báo `object`:

| Lệnh | Stack sau lệnh | Ghi chú |
| --- | --- | --- |
| `ldloc o1` | `[o1]` | |
| `ldloc o2` | `[o1, o2]` | |
| `ceq` | `[0]` | `object` không có `op_Equality` → so **2 địa chỉ**: khác nhau → `0` (false) |
| `call Console::WriteLine(bool)` | `[]` | |

## 2. (2), (5): `Equals` chọn lúc chạy
(5) `o1.Equals(o2)`:

| Lệnh | Stack sau lệnh | Ghi chú |
| --- | --- | --- |
| `ldloc o1` | `[o1]` | `this` |
| `ldloc o2` | `[o1, o2]` | tham số `obj` |
| `callvirt Object::Equals(object)` | `[true]` | lúc chạy: type pointer của `o1` → MethodTable `Money` → slot `Equals` → `Money.Equals` |
| `call Console::WriteLine(bool)` | `[]` | |

(2) `m1.Equals(m2)` ra **đúng lệnh `callvirt Object::Equals(object)`**, dù `m1` khai báo `Money`.

- ⭐ `override` không tạo method mới — chỉ thay code trong **slot** `Equals` mà `Money` thừa kế từ `Object` → IL gọi theo slot gốc, CLR chọn code lúc chạy (vtable — C.1).
- So sánh: với `==`, IL đã chốt code nào chạy (`op_Equality` hay `ceq`); với `Equals` thì chưa.

## 3. Lớp cha ngầm
```
.class private auto ansi beforefieldinit Money
       extends [System.Runtime]System.Object                          // ← compiler tự ghi
{
  .method public hidebysig virtual instance bool Equals(object obj)   // virtual, không newslot → override slot của Object
  ...
}
```
- `.class private` = `internal` của C# (class không ghi access modifier — 0.3).
- `virtual` không kèm `newslot` = `override` (dùng lại slot cũ).
- `virtual newslot` = `virtual` mới, tạo slot mới (C.2).

## 4. Constructor gọi `Object::.ctor()` trước
`Money(decimal amount) => Amount = amount;` — gọi `new Money(10)`:

| Lệnh | Stack sau lệnh | Ghi chú |
| --- | --- | --- |
| `ldarg.0` | `[this]` | |
| `call Object::.ctor()` | `[]` | constructor cha chạy **trước** thân constructor (C.4) |
| `ldarg.0` | `[this]` | |
| `ldarg.1` | `[this, 10]` | `arg.1` = `amount`, vì `arg.0` là `this` |
| `stfld Money::Amount` | `[]` | `this.Amount = 10` |
| `ret` | | |
