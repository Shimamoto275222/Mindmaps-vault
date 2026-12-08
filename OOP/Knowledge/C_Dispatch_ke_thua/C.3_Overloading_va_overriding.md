# C.3 Overloading và overriding

Liên quan: [[oop_learning_plan]] · Trước: [[C.2_Virtual_override_new_sealed_abstract]] · Sau: [[C.4_Thu_tu_khoi_tao]] · Nền: [[C.1_Static_dispatch_va_dynamic_dispatch#3. MethodTable và slot (vtable ở mức ý tưởng)]]

> - **Overload** (cùng tên, khác tham số) là **các method khác nhau**: mỗi method virtual có **slot riêng**.
> - Chọn overload = chọn slot → **lúc compile**, theo **kiểu khai báo** của receiver và của đối số.
> - Chọn overload đi **theo tầng class**: kiểu khai báo của receiver trước (chỉ method khai báo mới, `override` không tính) → có method dùng được thì bỏ hết lớp cha.
> - Trong tầng đã chọn mới so **cụ thể hơn**: A tốt hơn B nếu A chuyển ngầm sang B được, ngược lại không; hòa → CS0121.
> - Chọn bản override = chọn code trong slot → **lúc runtime**, theo **object thật của receiver**.
> - Overload chốt vào DLL **của bên gọi**: thư viện thêm overload → app cũ vẫn gọi method cũ, build lại app mới đổi; thư viện bỏ method cũ → `MissingMethodException`.
> - Object thật của **đối số** không bước nào xét → C# là **single dispatch**.
> - Muốn chọn theo kiểu thật của cả đối số: `dynamic` (dời việc chọn overload sang runtime) hoặc pattern Visitor (double dispatch).

## 1. Overload chọn lúc compile, override chọn lúc runtime

```csharp
Animal a = new Dog();
Dog d = new Dog();
Keeper k = new SeniorKeeper();

k.Feed(a);            // (1) SeniorKeeper.Feed(Animal)
k.Feed(d);            // (2) Keeper.Feed(Dog)
k.Feed((dynamic)a);   // (3) Keeper.Feed(Dog)

class Animal { }
class Dog : Animal { }

class Keeper
{
    public virtual void Feed(Animal x) => Console.WriteLine("Keeper.Feed(Animal)");
    public virtual void Feed(Dog x) => Console.WriteLine("Keeper.Feed(Dog)");
}

class SeniorKeeper : Keeper
{
    public override void Feed(Animal x) => Console.WriteLine("SeniorKeeper.Feed(Animal)");
}
```

| Câu hỏi | Đáp |
| --- | --- |
| 1. (1), (2) in gì? | `SeniorKeeper.Feed(Animal)` · `Keeper.Feed(Dog)` |
| 2. (1): `a` thật là `Dog`, sao không chọn `Feed(Dog)`? | Compiler chỉ biết `a` **khai báo** là `Animal` → chọn `Feed(Animal)`.<br>Runtime không chọn lại overload |
| 3. (1): sao ra bản của `SeniorKeeper`? | Object thật của `k` là `SeniorKeeper`.<br>Slot `Feed(Animal)` trong MT `SeniorKeeper` đã bị `override` ghi đè |
| 4. (2): sao ra `Keeper.Feed(Dog)`? | `d` khai báo `Dog` → compiler chọn `Feed(Dog)` (khớp sát hơn `Feed(Animal)`).<br>`SeniorKeeper` không override `Feed(Dog)` → slot chép từ cha vẫn trỏ **thẳng** code `Keeper.Feed(Dog)` |
| 5. (3): ép đối số sang `dynamic` thì sao? | Việc chọn overload dời sang runtime → lúc đó mới xét `a` thật là `Dog` → `Feed(Dog)` |

## 2. Hai bước của một lời gọi

|  | Bước 1: compile | Bước 2: runtime |
| --- | --- | --- |
| Chọn gì | **Overload** = slot nào | **Bản override** = code nằm trong slot đó |
| Dựa vào | Kiểu khai báo của receiver (`Keeper`)<br>Kiểu khai báo của đối số (`Animal` / `Dog`) | Object thật của receiver (`SeniorKeeper`) |
| Không xét | Object thật của mọi biến | Đối số |

- Overload được ghi cứng vào lời gọi ngay lúc compile.
- Runtime chỉ tra đúng slot đó trong MethodTable của object thật — IL: [[C.1.1_IL_call_va_callvirt]].
- Lớp con không override thì slot chép từ cha vẫn trỏ thẳng code của cha.
  - Tra 1 lần là ra code, không có bước "gọi sang cha" (C.1: không leo chuỗi cha).

## 3. Lớp con khai báo overload mới: xét trước lớp cha

```csharp
Dog d = new Dog();
SeniorKeeper s = new SeniorKeeper();
Keeper k = s;                 // k và s cùng trỏ một object
OnlyOverride o = new OnlyOverride();

k.Feed(d);                    // (1) Keeper.Feed(Dog)
s.Feed(d);                    // (2) SeniorKeeper.Feed(object)
s.Feed(new Animal());         // (3) SeniorKeeper.Feed(object)
o.Feed(d);                    // (4) Keeper.Feed(Dog)

class Animal { }
class Dog : Animal { }

class Keeper
{
    public virtual void Feed(Animal x) => Console.WriteLine("Keeper.Feed(Animal)");
    public virtual void Feed(Dog x) => Console.WriteLine("Keeper.Feed(Dog)");
}

class SeniorKeeper : Keeper
{
    public override void Feed(Animal x) => Console.WriteLine("SeniorKeeper.Feed(Animal)");
    public void Feed(object x) => Console.WriteLine("SeniorKeeper.Feed(object)");   // overload MỚI, không virtual
}

class OnlyOverride : Keeper
{
    public override void Feed(Animal x) => Console.WriteLine("OnlyOverride.Feed(Animal)");
}
```

| Câu hỏi | Đáp |
| --- | --- |
| 1. (1), (2) in gì? Cùng object, cùng đối số, sao khác nhau? | `Keeper.Feed(Dog)` · `SeniorKeeper.Feed(object)`.<br>Kiểu khai báo của receiver khác nhau → compiler tìm overload ở class khác nhau |
| 2. (1): sao không chọn `Feed(object)`? | Qua biến kiểu `Keeper`, compiler chỉ thấy member của `Keeper` |
| 3. (2): `Feed(Dog)` khớp sát hơn, sao thua `Feed(object)`? | `SeniorKeeper` có method khai báo mới dùng được (`Feed(object)`) → bỏ hết overload của `Keeper` **trước khi** so độ khớp |
| 4. (3): sao không vào `SeniorKeeper.Feed(Animal)` viết ngay phía trên? | `override` không tính là khai báo ở lớp con → thuộc tầng `Keeper`, bị bỏ cùng tầng đó |
| 5. (4): `OnlyOverride` chỉ có `override` thì sao? | Tầng `OnlyOverride` không có method khai báo mới → lên tầng `Keeper` → `Feed(Dog)` |
| 6. Vì sao C# thiết kế vậy? | Fragile base class (C.2): lớp cha (thư viện) lên bản mới, thêm overload sát hơn → lời gọi trong code lớp con không được tự đổi sang method đó |

## 4. Quy tắc chọn overload

- **Bước a: chọn tầng**, đi từ kiểu khai báo của receiver lên lớp cha.
  - Mỗi tầng chỉ tính method **khai báo mới** ở class đó.
  - `override` thuộc tầng của class khai báo `virtual` gốc (cùng slot).
  - Tầng nào có method dùng được với đối số → dừng, bỏ hết các tầng trên.
- **Bước b: trong tầng đã chọn, lấy method cụ thể nhất**.
  - Kiểu A tốt hơn kiểu B nếu A chuyển ngầm sang B được, còn B không chuyển ngầm ngược lại được.
  - Dựa vào chuyển ngầm, không dựa vào kích thước kiểu.
- Compiler không bao giờ chọn override: nó chọn slot, code nào nằm trong slot là việc của runtime.

| Đối số | Overload | Chọn | Vì sao |
| --- | --- | --- | --- |
| `d` (`Dog`) | `Feed(Dog)` / `Feed(Animal)` | `Feed(Dog)` | `Dog` chuyển ngầm sang `Animal`, ngược lại không |
| `1` (`int`) | `M(long)` / `M(double)` | `M(long)` | `long` chuyển ngầm sang `double`, ngược lại không.<br>Cùng 8 byte → không phải chuyện "bé hơn" |
| `null` | `N(string)` / `N(object)` | `N(string)` | `string` chuyển ngầm sang `object` |
| `(d, d)` | `P(Animal, Dog)` / `P(Dog, Animal)` | lỗi **CS0121** | Mỗi overload tốt hơn ở một tham số → không cái nào thắng hẳn |

- Bẫy: thêm overload kiểu rộng (`object`) ở lớp con → nuốt mọi lời gọi qua biến kiểu lớp con, kể cả lời gọi lẽ ra vào override (câu 4).

## 5. Single dispatch

- Runtime chỉ tra theo **một** object: receiver, cái đứng trước dấu chấm → tên gọi *single dispatch*.
- Đối số khai báo kiểu cha, object thật kiểu con → vẫn chạy overload của kiểu cha.
- Muốn chọn theo kiểu thật của cả đối số (*double dispatch* / *multiple dispatch*):
  - `dynamic`: chọn overload lúc runtime theo kiểu thật.
    - Chậm hơn; không dùng được khi build Native AOT (cảnh báo IL3050).
  - Pattern **Visitor** (GoF): dùng 2 lần virtual call để có double dispatch — để dành khi học design pattern.

## 6. Thư viện lên bản mới: overload chốt trong DLL của bên gọi

```csharp
// Lib bản 1 → Lib.dll
public class Animal { }
public class Dog : Animal { }
public class Keeper
{
    public void Feed(Animal x) => Console.WriteLine("Keeper.Feed(Animal)");
}

// Lib bản 2: thêm overload sát hơn
//  public void Feed(Dog x) => Console.WriteLine("Keeper.Feed(Dog)");

// App (Program.cs), tham chiếu Lib, build với Lib bản 1 → App.dll
new Keeper().Feed(new Dog());
```

| Câu hỏi | Đáp |
| --- | --- |
| 1. Chép đè `Lib.dll` v2, **không build lại** `App` → in gì? | `Keeper.Feed(Animal)` |
| 2. Build lại `App` với `Lib` v2 → in gì? | `Keeper.Feed(Dog)`: compile lại thì chọn lại overload, `Dog` cụ thể hơn `Animal` |
| 3. Lựa chọn overload ghi ở DLL nào? | **`App.dll`** (bên gọi): chỗ gọi lưu tham chiếu tên class + tên method + chữ ký tham số (`Feed(Animal)`).<br>`Lib.dll` không biết gì về lựa chọn này |
| 4. Ở (1), runtime có nạp `Lib.dll` v2 (đã có `Feed(Dog)`) không? | Có.<br>Nhưng runtime **không chọn lại overload**: chỉ tìm đúng chữ ký đã ghi trong `App.dll` → `Feed(Animal)` vẫn còn nên gọi nó |
| 5. Lib bản 3 **bỏ** `Feed(Animal)`, chỉ còn `Feed(Dog)`, không build lại `App`? | `MissingMethodException: Method not found: 'Void Keeper.Feed(Animal)'`.<br>Runtime không tự chuyển sang `Feed(Dog)` dù `Dog` vẫn khớp |

| Thư viện đổi gì | Không build lại app | Build lại app |
| --- | --- | --- |
| Thêm overload sát hơn | Chạy bình thường, vẫn gọi method cũ | **Âm thầm đổi** sang method mới |
| Bỏ / đổi chữ ký method cũ | `MissingMethodException` lúc chạy | Lỗi compile, hoặc chuyển sang overload khác |

- Thêm overload là **binary compatible**: app cũ không build lại vẫn chạy.
- Nhưng build lại thì hành vi có thể đổi mà không có lỗi / cảnh báo nào → cẩn thận khi thêm overload vào thư viện dùng chung (vd `das.shared.common`).
- Cùng họ "chốt lúc compile vào DLL của bên gọi" (chưa chạy thử): hằng `const`, giá trị mặc định của tham số tùy chọn.
- IL của lời gọi: [[C.1.1_IL_call_va_callvirt]].
