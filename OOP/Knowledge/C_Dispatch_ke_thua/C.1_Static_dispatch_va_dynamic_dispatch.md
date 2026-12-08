# C.1 Static dispatch và dynamic dispatch

Liên quan: [[oop_learning_plan]] · Trước: [[B.5_Record]] · Sau: [[C.2_Virtual_override_new_sealed_abstract]] · Nền: [[B.1_Identity_va_equality]] (`==` static, `Equals` virtual) · IL: [[C.1.1_IL_call_va_callvirt]]

> - Gọi method gồm 2 bước:
>   - **Lúc compile**: compiler tìm method theo **kiểu khai báo** của biến (không có thì leo lên lớp cha gần nhất) và chốt method đó.
>   - Method **không virtual** → xong, chính nó sẽ chạy (**static dispatch**).
>   - Method **virtual** → nó chỉ cho biết **số slot**; **lúc chạy** CLR theo type pointer của **object thật** tới MethodTable, gọi method nằm trong slot đó (**dynamic dispatch**).
> - Kiểu khai báo quyết định *gọi method nào*; object thật chỉ có tiếng nói khi method là virtual.

```csharp
Animal a = new Dog();
Dog d = new Dog();

Console.WriteLine(a.Name());    // (1) Animal
Console.WriteLine(a.Sound());   // (2) Woof
Console.WriteLine(d.Name());    // (3) Dog
d.Introduce();                  // (4) Animal says Woof

class Animal
{
    public string Name() => "Animal";              // không virtual
    public virtual string Sound() => "...";        // virtual
    public void Introduce() => Console.WriteLine($"{Name()} says {Sound()}");
}

class Dog : Animal
{
    public new string Name() => "Dog";             // new: method mới trùng tên, che Name của Animal (C.2)
    public override string Sound() => "Woof";
}
```

| Câu hỏi | Đáp |
| --- | --- |
| 1. (1)–(4) in gì? | `Animal` · `Woof` · `Dog` · `Animal says Woof` |
| 2. Mỗi dòng chọn method lúc nào, dựa vào gì? | Không virtual → lúc compile, theo **kiểu khai báo**.<br>Virtual → lúc chạy, theo **type pointer của object thật** |
| 3. MethodTable của `Dog` có trỏ tới MethodTable của `Animal`? | Có (con trỏ **parent**), nhưng gọi virtual **không** leo theo nó: slot của cha đã chép sẵn vào `Dog` |
| 4. "Slot" chỉ là từ cho dễ hiểu? | Không, thuật ngữ thật của CLR, IL cũng dùng (chi tiết: [[C.1.1_IL_call_va_callvirt]]) |
| 5. Cha có `virtual` thì con bắt buộc override? | Không, không override thì slot giữ method của cha.<br>Muốn ép → `abstract` (thiếu → **CS0534**) |
| 6. Cha không `virtual`/`abstract`, con override được không? | Không, **CS0506**.<br>Chỉ che được bằng `new` |
| 7. `Animal? a = null; a.Name();` — `Name` không virtual, không đọc field: in `Animal` hay lỗi? | **NullReferenceException** — C# luôn kiểm tra biến khác null trước khi gọi instance method, kể cả method không virtual |
| 8. Virtual / override ghi vào slot, vậy method không virtual cất ở đâu? | Mọi method có một **MethodDesc**.<br>Không virtual → địa chỉ code nằm **ngay trong MethodDesc**, JIT tra một lần lúc dịch method gọi rồi gọi thẳng |
| 9. MethodDesc nằm khác vùng nhớ với MethodTable? | **Khác khối, cùng vùng loader heap** (thông tin kiểu, GC không dọn).<br>Object mới ở GC heap — [[0.1_Class_va_object#Loader heap: MethodTable và MethodDesc]] |

## 1. Chọn method: 2 bước
1. **Compile (mọi method)**: tìm theo tên + tham số, bắt đầu từ **kiểu khai báo**; kiểu đó không khai báo thì leo lên cha **gần nhất** có khai báo.
   - Bước này chưa quan tâm method có virtual hay không.
2. Method tìm được:
   - **không virtual** → gọi đúng method đó. Object thật không ảnh hưởng.
   - **virtual** → chỉ dùng để biết **số slot**; lúc chạy lấy slot đó trong MethodTable của **object thật**.

| Lời gọi | Compiler tìm được | Virtual? | Method chạy |
| --- | --- | --- | --- |
| (1) `a.Name()` — khai báo `Animal` | `Animal.Name` | không | `Animal.Name` |
| (2) `a.Sound()` — khai báo `Animal` | `Animal.Sound` | có | slot `Sound` của `Dog` → `Dog.Sound` |
| (3) `d.Name()` — khai báo `Dog` | `Dog.Name` (`Dog` có khai báo, bằng `new`) | không | `Dog.Name` |
| `d.Name()` nếu `Dog` **không** khai báo `Name` | `Animal.Name` (cha gần nhất) | không | `Animal.Name` |

- (2) cùng cơ chế với `o1.Equals(o2)` ở B.1: biến khai báo kiểu cha, method virtual → vẫn tới bản của object thật.

## 2. Vì sao (4) ra `Animal says Woof`
- `Introduce` nằm trong `Animal`, **compile một lần** cùng `Animal`. Lúc đó `this` có kiểu `Animal`:
  - `Name()` → chốt cứng `Animal.Name`.
    - `Dog.Name` (`new`) là method **khác hẳn**, `Animal` không biết tới nó.
  - `Sound()` virtual → tra slot theo object thật → `Woof`.
- ⭐ Gọi qua biến `Dog` (`d.Introduce()`) không đổi gì: **bên trong method của cha, `this` có kiểu khai báo là cha**.

## 3. MethodTable và slot (vtable ở mức ý tưởng)
```
MethodTable Object              MethodTable Animal              MethodTable Dog
parent: null                    parent ──► Object               parent ──► Animal
slot 0 ToString → Object        slot 0 ToString → Object        slot 0 ToString → Object
slot 1 Equals   → Object        slot 1 Equals   → Object        slot 1 Equals   → Object
slot 2 GetHashCode → Object     slot 2 GetHashCode → Object     slot 2 GetHashCode → Object
slot 3 Finalize → Object        slot 3 Finalize → Object        slot 3 Finalize → Object
                                slot 4 Sound → Animal.Sound     slot 4 Sound → Dog.Sound   ← override ghi đè
(số thứ tự slot để minh họa)    (Name không virtual → không có slot trong vtable)
```

- ⭐ MethodTable do **CLR dựng lúc chạy, khi nạp class** — không phải compiler.
  - Compiler chỉ ghi **metadata** (method nào virtual, method nào override).
- MethodTable là **của class**, mỗi object chỉ có type pointer trỏ tới nó.

Các bước dựng MethodTable của `Dog`:
1. Chép các slot của `Animal`, **giữ nguyên số thứ tự**.
2. Method `override` → ghi đè vào slot cũ (slot 4 → `Dog.Sound`).
3. Virtual method mới của `Dog` (nếu có) → nối slot 5, 6… vào cuối.

- ⭐ Một virtual method nằm ở **cùng số slot** trong mọi lớp con → code gọi `a.Sound()` chỉ cần `object → type pointer → MethodTable → slot 4 → gọi`.
  - Không cần biết object thật (kể cả lớp con viết sau, ở assembly khác).
  - Không leo chuỗi cha.
  - Chi phí như nhau dù kế thừa sâu tới đâu.
- "Slot" là thuật ngữ thật của CLR, IL cũng dùng: [[C.1.1_IL_call_va_callvirt]].
- Method **không virtual** không có slot trong vtable: địa chỉ code nằm trong **MethodDesc** của nó (mỗi method 1 MethodDesc).
  - JIT tra **một lần** lúc dịch method chứa lời gọi rồi gọi thẳng → còn **inline** được.
  - Virtual thường không inline được, trừ khi JIT biết chắc kiểu thật (vd `sealed` — C.2).
  - MethodDesc, MethodTable nằm đâu: [[0.1_Class_va_object#11. Bản đồ vùng nhớ]].
- Con trỏ **parent** dùng cho: kiểm tra kiểu `is` / `as` / ép kiểu (leo chuỗi cha tới khi khớp — C.6), reflection `typeof(Dog).BaseType`, dựng MethodTable lớp con (bước 1).
  - **Không** dùng khi gọi virtual method.
- Chi tiết cài đặt: CoreCLR chia slot thành cụm 8 slot; cụm nào lớp con không override thì **dùng chung** với cha cho đỡ tốn bộ nhớ.

## 4. Gọi trên biến null
- ⭐ Gọi instance method trên biến `null` → **NullReferenceException ngay chỗ gọi**, kể cả method **không virtual**, không đọc field nào:
  - C# luôn kiểm tra biến khác null trước khi gọi.
- Lợi ích:
  - Lỗi nổ đúng chỗ gây ra.
  - Sau này method thành virtual hay đọc thêm field, bên gọi vẫn ném lỗi như cũ.
- C# làm việc này thế nào trong IL, khi nào bỏ qua kiểm tra (`base.X()`, gọi trên `this`…): [[C.1.1_IL_call_va_callvirt]].

## 5. Lớp con override được khi nào
| Method của lớp cha | Lớp con `override`? |
| --- | --- |
| không đánh dấu gì | ❌ **CS0506** — không có slot trong vtable để ghi đè.<br>Chỉ che được bằng `new` |
| `virtual` | ✅ không bắt buộc.<br>Không override → slot giữ method cha |
| `abstract` | ✅ **bắt buộc** (lớp con không abstract), thiếu → **CS0534** |
| `override` | ✅ override tiếp được |
| `sealed override` | ❌ **CS0239** — đã khóa |

```csharp
Animal c = new Cat();
Console.WriteLine(c.Sound());   // "..." — Cat không override → slot giữ Animal.Sound
Console.WriteLine(c.Name());    // "Cat"

abstract class Animal
{
    public virtual string Sound() => "...";   // có thân, lớp con override hay không tùy
    public abstract string Name();            // không thân, lớp con bắt buộc override; class phải abstract
}

class Cat : Animal
{
    public override string Name() => "Cat";   // bỏ dòng này → CS0534
}
```

- Che không ghi `new` → vẫn compile, cảnh báo **CS0108**.
  - Kết quả như có `new`: method mới, gọi qua biến cha vẫn ra bản cha.
- ⭐ Bẫy: cha `virtual`, con viết trùng tên + tham số nhưng **quên `override`** → chỉ cảnh báo **CS0114**, coi như `new` → **không ghi đè slot** → gọi qua biến `Animal` vẫn ra `"..."`.
- C#: **lớp cha quyết định** method nào được override.
  - Java ngược lại: method mặc định virtual.
  - Vì sao → C.2.
