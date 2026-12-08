# C.1.1 IL: `call` và `callvirt`

Liên quan: [[oop_learning_plan]] · Tách từ: [[C.1_Static_dispatch_va_dynamic_dispatch]] · Nền: [[0.0.1_Doc_IL_may_stack]] · [[B.1.1_IL_equality_va_Object]] (`callvirt Object::Equals`)

> - C# gọi instance method của class bằng **`callvirt`**, kể cả method **không virtual**, để có bước **kiểm tra `this` khác null**.
> - `call` chỉ dùng khi `this` chắc chắn khác null (gọi trên `this`, trên `new X()`) mà method không virtual, hoặc khi **không được** tra slot (`base.X()`).
> - Có tra slot hay không là do **method** (cờ `virtual` trong metadata), không do lệnh gọi.
> - Với virtual method, IL luôn ghi method **tạo ra slot** (`Animal::Sound`), kể cả khi gọi qua biến `Dog`.

Đã kiểm bằng cách đọc IL qua reflection (`MethodBody.GetILAsByteArray()`), bản Release, .NET 10.

## 1. 2 lệnh gọi
| | `call` | `callvirt` |
| --- | --- | --- |
| Kiểm tra `this` khác null | ❌ | ✅ null → **NullReferenceException** |
| Method không virtual | gọi thẳng | gọi thẳng (sau khi kiểm tra null) |
| Method virtual | gọi thẳng method ghi trong IL, **không** tra slot | tra slot theo type pointer của object thật |

- ⭐ C# gọi instance method của class bằng `callvirt` **kể cả method không virtual**, chỉ để có bước kiểm tra null.
- ⭐ Có tra slot hay không là do **method** (cờ `virtual`), không do lệnh gọi: `a.Name()` và `a.Sound()` cùng là `callvirt`.

```csharp
Animal a = new Dog();
Dog d = new Dog();
a.Name();                 // (a)
a.Sound();                // (b)
d.Sound();                // (c)
new Animal().Name();      // (d)

Animal? n = null;
n.Name();                 // (e) NullReferenceException

class Animal
{
    public string Name() => "Animal";
    public virtual string Sound() => "...";
    public void Introduce() => Console.WriteLine($"{Name()} says {Sound()}");   // (f)
}

class Dog : Animal
{
    public new string Name() => "Dog";
    public override string Sound() => "Woof";
    public string CallBase() => base.Sound();                                    // (g)
}
```

| Lời gọi | Lệnh | Vì sao |
| --- | --- | --- |
| (a) `a.Name()` | `callvirt Animal::Name()` | không virtual vẫn `callvirt`, để kiểm tra null |
| (b) `a.Sound()` | `callvirt Animal::Sound()` | virtual: kiểm tra null + tra slot |
| (c) `d.Sound()`, khai báo `Dog` | `callvirt Animal::Sound()` | ghi method **tạo ra slot**, không ghi `Dog::Sound` |
| (d) `new Animal().Name()` | `call Animal::Name()` | object vừa tạo, chắc chắn khác null |
| (e) `n.Name()`, `n` = null | `callvirt Animal::Name()` | kiểm tra null → **NullReferenceException** |
| (f) `Name()` trong `Introduce` | `call Animal::Name()` | gọi trên `this`: đã vào được method thì `this` coi như khác null |
| (f) `Sound()` trong `Introduce` | `callvirt Animal::Sound()` | virtual → vẫn phải tra slot |
| (g) `base.Sound()` | `call Animal::Sound()` | **không được** tra slot (xem dưới) |

## 2. (e) Gọi trên null
| Lệnh | Stack sau lệnh | Ghi chú |
| --- | --- | --- |
| `ldloc n` | `[null]` | `this` |
| `callvirt Animal::Name()` | | bước 1 của `callvirt`: `this` = null → ném **NullReferenceException**; `Animal.Name` không chạy |

- Nếu compiler ghi `call Animal::Name()`: CLR vẫn chạy method với `this` = null → `Name` không đọc field → in `Animal`.
  - Lỗi chỉ nổ khi method đọc field (`ldfld` trên null), xa chỗ gây lỗi.
- Dùng `callvirt` thì sau này method thành virtual hay đọc thêm field, bên gọi vẫn ném lỗi như cũ.

## 3. (c) Virtual qua biến lớp con
| Lệnh | Stack sau lệnh | Ghi chú |
| --- | --- | --- |
| `ldloc d` | `[d]` | `this` |
| `callvirt Animal::Sound()` | `["Woof"]` | kiểm tra `d` khác null → type pointer → MethodTable `Dog` → slot `Sound` → `Dog.Sound` |
| `pop` | `[]` | bỏ kết quả không dùng |

## 4. (f) Bên trong `Introduce`
| Lệnh | Stack sau lệnh | Ghi chú |
| --- | --- | --- |
| `ldarg.0` | `[this]` | |
| `call Animal::Name()` | `["Animal"]` | `call`: gọi trên `this`; không virtual → chốt `Animal.Name` |
| `ldstr " says "` | `["Animal", " says "]` | |
| `ldarg.0` | `["Animal", " says ", this]` | |
| `callvirt Animal::Sound()` | `["Animal", " says ", "Woof"]` | object thật là `Dog` → `Dog.Sound` |
| `call String::Concat(string, string, string)` | `["Animal says Woof"]` | Release: chuỗi nội suy chỉ gồm `string` → `Concat` |
| `call Console::WriteLine(string)` | `[]` | |
| `ret` | | |

## 5. (g) `base.Sound()`
| Lệnh | Stack sau lệnh | Ghi chú |
| --- | --- | --- |
| `ldarg.0` | `[this]` | |
| `call Animal::Sound()` | `["..."]` | gọi thẳng code của `Animal.Sound`, không tra slot |
| `ret` | | |

- ⭐ Mẫu hay gặp `public override string Sound() => base.Sound() + "!";` — nếu `base.Sound()` là `callvirt`, tra slot của object `Dog` → lại vào `Dog.Sound` → **đệ quy vô hạn**.
  - Nên `base.X()` luôn là `call`.

## 6. Cờ của method trong metadata
```
.method public hidebysig newslot virtual instance string Sound()   // Animal: virtual  → tạo slot mới
.method public hidebysig virtual instance string Sound()           // Dog: override    → dùng lại slot của cha
.method public hidebysig instance string Name()                    // Dog: new         → method thường, không có slot
```
- Chữ **slot** là thuật ngữ thật: cờ `newslot` trong IL, enum reflection `MethodAttributes.NewSlot` / `ReuseSlot`, hàm `MethodTable::GetSlot` trong mã nguồn CLR.
- Đọc bằng reflection: `Animal.Sound` → `Public, Virtual, HideBySig, VtableLayoutMask`.
  - `NewSlot` và `VtableLayoutMask` cùng giá trị `0x0100` nên `ToString()` in ra tên `VtableLayoutMask`.
  - `Dog.Sound` không có cờ đó (= `ReuseSlot`).

## 7. C# chọn lệnh nào
| Trường hợp | Lệnh |
| --- | --- |
| instance method của class, gọi trên biến | `callvirt` (virtual hay không) |
| method không virtual, gọi trên `this` / `new X()` | `call` |
| method virtual, gọi trên `this` | `callvirt` |
| `base.X()` | `call` |
| static method | `call` |
| method của struct | `call` (`this` là địa chỉ, không null được — A.4) |
| constructor cha (`Object::.ctor()`) | `call` |
