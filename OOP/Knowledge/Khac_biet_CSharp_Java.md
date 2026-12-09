# Khác biệt C# → Java (theo plan OOP)

Liên quan: [[oop_learning_plan]] · Sơ đồ: [[C_Dispatch_mindmap]], [[D.1_Interface_mindmap]]

> - Ý tưởng runtime giống nhau: biên dịch ra mã trung gian → máy ảo JIT dịch; object trên heap, biến giữ reference; gọi virtual qua bảng ô (vtable); overload chốt lúc compile, override chọn lúc chạy.
> - Java **mặc định virtual**, C# mặc định không — kéo theo: không có `new` để che, không có explicit interface implementation, thư viện thêm method trùng chữ ký là lớp con âm thầm override.
> - Java chọn overload trên **mọi** method (khai báo + kế thừa) cùng lúc; C# xét lớp con trước.
> - Java chạy `super(...)` **trước** field initializer; C# chạy field initializer **trước** `base()` → virtual gọi trong constructor thấy field lớp con là `null` / 0 ở Java.
> - Default method của interface **được kế thừa xuống class** ở Java; C# không chép xuống class.
> - Java không có kiểu giá trị tự định nghĩa (`struct`), không có `ref` / `out`, generics bằng **type erasure** (`List<int>` không viết được).
> - `==` trên object ở Java luôn so reference (kể cả `String`); C# overload được `==`.
> - javac ghi **tên method** vào `.class`, JVM resolve ra ô vtable lúc chạy; javac không có mã lỗi kiểu `CS…`.

## 1. Từ code tới lúc chạy (khối 0)

- Công cụ: C#: compiler → IL + metadata trong `.dll` → CLR → Java: `javac` → bytecode + constant pool trong `.class` (đóng gói `.jar`) → JVM (HotSpot).
- Chạy: C#: JIT dịch method trước lần chạy đầu → Java: interpreter chạy trước, method nóng mới được JIT (C1 rồi C2). [[0.0_Tu_code_Java_toi_luc_chay]]
- Nạp class: C#: CLR nạp kiểu khi cần → Java: class loader → link (verify, prepare, resolve) → khởi tạo `<clinit>` lần đầu dùng.
- Thông tin kiểu: C#: MethodTable + EEClass + MethodDesc trên loader heap → Java: `Klass` (vtable, itable) + `Method*` trong Metaspace.
- Object header: C#: sync block + type pointer → Java: mark word + klass pointer. [[0.1_Class_va_object]]
- Đóng gói: C#: một `.dll` gom nhiều kiểu → Java: mỗi class một `.class`, gom bằng `.jar`; class định danh bằng tên + class loader.
- Static field: C#: vùng riêng của kiểu → Java: nằm trong object `Class` (mirror) trên heap; `Klass` ở Metaspace (`OutOfMemoryError: Metaspace`).
- Static constructor: C#: `static Base() { }` → Java: khối `static { }` (nhiều khối gộp thành `<clinit>`); lỗi lần đầu `ExceptionInInitializerError`, các lần sau `NoClassDefFoundError` (C#: `TypeInitializationException`).
- `main`: C#: top-level statements → Java (JDK 25): `void main()` không cần `static` / `String[] args`; note viết `class Lab { void main() { … } }` + class top-level (file nguồn gọn với `void main()` trần biến các class khác thành class lồng của class ẩn).
- Dùng instance trong context static: C#: CS0120 → Java: `error: non-static variable x cannot be referenced from a static context`.
- Access modifier: C#: `internal`, `protected internal`, `private protected` → Java: package-private (không ghi gì); `protected` của Java gồm **cả cùng package**. [[0.3_Access_modifier]]
- Đọc mã trung gian: C#: IL (`ldarg.0`, `call` / `callvirt`) → Java: `javap -c -p` (`aload_0`, `invokevirtual` / `invokespecial`). [[0.0.1_Doc_bytecode_may_stack]]

## 2. Type system & bộ nhớ (khối A)

- Kiểu giá trị: C#: `struct` tự định nghĩa → Java: chỉ 8 kiểu nguyên thuỷ; mọi kiểu tự viết là reference (value class của Valhalla còn preview). [[A.1_Value_type_va_reference_type]]
- Struct mutable: C#: bẫy sửa bản copy → Java: bẫy ngược lại — nhiều biến / phần tử list cùng trỏ **một** object mutable. [[A.6_Object_mutable_va_aliasing]]
- Truyền tham số: C#: `ref`, `out`, `in` → Java: luôn by value; mô phỏng bằng mảng 1 phần tử, object chứa, hoặc trả về `record`. [[A.3_Truyen_tham_so]]
- Closure: C#: lambda capture biến → biến dời lên heap, sửa được → Java: chỉ capture biến **effectively final**, copy giá trị. [[A.2_Stack_va_heap]]
- Boxing: C#: `box` / `unbox` → Java: `Integer.valueOf` (cache -128..127) / `intValue()`; unbox `null` → `NullPointerException`. [[A.4_Boxing_unboxing]]
- Unbox sai kiểu: C#: `(long)box` → `InvalidCastException` → Java: `(long) box` → `ClassCastException`.
- Method trên kiểu nguyên thuỷ: C#: `5.ToString()` được → Java: `error: int cannot be dereferenced`; wrapper (`Integer`) thì null được → mỗi chỗ unbox ngầm có thể ném NPE (`map.get(k)` trả `null`).
- Bẫy riêng Java: `list.remove(1)` xoá theo **chỉ số**, `list.remove(Integer.valueOf(1))` mới xoá theo giá trị.
- Escape analysis: .NET JIT có thể cấp object trên stack → HotSpot C2 làm scalar replacement (tách object thành biến cục bộ).
- Generics: C#: reified — `List<int>` không box → Java: type erasure — không có `List<int>`, `List<Integer>` box từng phần tử; không `new T()`, không `instanceof List<String>`. [[A.5_Boxing_va_generics]]
- Mảng và list: C#: `list[i]` (indexer), `List<T>` tăng gấp đôi → Java: `list.get(i)` / `list.set(i, …)`, `ArrayList` tăng ~1.5 lần. [[A.6.1_Mang_va_List]]

## 3. Equality & immutability (khối B)

- `==` trên object: C#: overload được (`string` so giá trị) → Java: luôn so reference, kể cả `String`; dùng `equals`. [[B.1_Identity_va_equality]]
- Bẫy riêng Java: `Integer a = 128, b = 128; a == b` → `false` (ngoài cache).
- Tên method: C#: `Equals` / `GetHashCode` / `ToString` → Java: `equals` / `hashCode` / `toString`; collection: `Dictionary` → `HashMap`, `HashSet` → `HashSet`. [[B.2_Hop_dong_equals_hashCode]]
- Bẫy riêng Java: viết `equals(Point p)` thay vì `equals(Object o)` → thành overload, `HashSet` không dùng (`@Override` bắt được).
- Thiếu key: C#: `dict[key]` → `KeyNotFoundException` → Java: `map.get(key)` trả `null`.
- String: C#: `string` (alias) → Java: `String` final, string pool, `intern()`; so bằng `equals`. [[B.3_String]]
- Nối chuỗi với `null`: C#: `"a" + null` → `"a"` → Java: `"anull"`. [[C.5_Goi_virtual_method_trong_constructor]]
- Hash của chuỗi: C#: ngẫu nhiên theo process → Java: công thức cố định (nhờ vậy `switch` trên `String` dùng hash làm hằng).
- Khoá field: C#: `readonly` → Java: `final`; list chỉ đọc: C#: `IReadOnlyList<T>`, `ImmutableArray<T>` → Java: `List.copyOf`, `List.of`, `Collections.unmodifiableList` (view, list gốc đổi thì thấy). [[B.4_Immutability]]
- Record: C#: `record` class / struct, có `with` → Java: `record` (16+) luôn final, field `private final`, accessor `x()` (không `getX`), không có `with`. [[B.5_Record]]
- Record so bằng `==`: C#: sinh sẵn `==` so giá trị → Java: `==` vẫn so reference, phải dùng `equals`.
- Record chứa list: C#: `List<T>` so / băm theo reference → Java: `ArrayList` so / băm theo nội dung → sửa list là record đổi hash (thành phần tử ma trong `HashSet`).

## 4. Dispatch & kế thừa (khối C)

- Mặc định: C#: method không virtual, phải ghi `virtual` + `override` → Java: method instance (không `static` / `private` / `final`) **virtual mặc định**; `@Override` không bắt buộc. [[C.2_Virtual_mac_dinh_final_abstract]]
- Che method: C#: `new` che method của cha → Java: không che được method instance (trùng chữ ký = override); chỉ method `static` và **field** bị che (chọn theo kiểu khai báo). [[C.1_Static_dispatch_va_dynamic_dispatch]]
- Khoá: C#: `sealed override`, `sealed class` → Java: `final` method, `final class`; `sealed` của Java 17 nghĩa khác: giới hạn lớp con bằng `permits`.
- Thư viện thêm method trùng tên ở bản mới: C#: cảnh báo CS0114, coi như `new` → Java: lớp con **âm thầm override**.
- Gọi trên `null`: C#: `NullReferenceException` → Java: `NullPointerException`.
- Chọn overload: C#: xét tầng lớp con trước, có overload dùng được thì dừng → Java: xét **mọi** overload cùng lúc (3 pha: không boxing → có boxing → varargs), chọn cụ thể nhất. [[C.3_Overloading_va_overriding]]

```java
// Keeper: feed(Animal), feed(Dog); SeniorKeeper extends Keeper: @Override feed(Animal), thêm feed(Object)
SeniorKeeper s = new SeniorKeeper();
s.feed(new Dog());   // Java: Keeper.feed(Dog) — C#: SeniorKeeper.Feed(object)
```

- Thư viện bỏ method mà bên gọi không build lại: C#: `MissingMethodException` → Java: `NoSuchMethodError`.
- Thứ tự khởi tạo object: C#: field initializer → `base()` → thân constructor → Java: `super(...)` → field initializer + khối `{ }` → thân constructor. [[C.4_Thu_tu_khoi_tao]]
- Thứ tự static: C#: static constructor của lớp con chạy trước của lớp cha → Java: khởi tạo class cha **trước** class con.
- Object initializer: C#: `new X { A = 1 }` → Java: không có (dùng constructor / builder).
- Virtual trong constructor: C#: field có initializer đã có giá trị → Java: field lớp con còn `null` / 0 (initializer chưa chạy), trừ hằng compile-time (`final String prefix = "Hello"`). [[C.5_Goi_virtual_method_trong_constructor]]
- Cách chặn riêng Java: JDK 25 cho gán field **trước** `super(...)` (flexible constructor bodies); `javac -Xlint:this-escape` cảnh báo `this` lọt ra trong constructor.
- Hằng `static final`: javac chép giá trị vào chỗ dùng (như `const` của C#) → thư viện đổi hằng, bên gọi không build lại vẫn thấy giá trị cũ.
- Tràn số: C#: `checked(...)` → `OverflowException` → Java: không có `checked`; `Math.addExact` / `Math.toIntExact` → `ArithmeticException`. [[C.6_Ep_kieu]]
- Ép `double` quá lớn về `int`: Java kẹp ở `Integer.MAX_VALUE`, `NaN` → 0.
- Thiếu ép số: C#: CS0266 → Java: `error: incompatible types: possible lossy conversion from long to int`.
- Ép reference: C#: `as` (sai → `null`), `is T t`, `InvalidCastException` → Java: không có `as`; `instanceof` + pattern `x instanceof Dog d`; sai → `ClassCastException`.
- Bytecode gọi method: C#: `call` / `callvirt` + token method → Java: `invokevirtual` / `invokespecial` / `invokestatic` / `invokeinterface` + tên method; JVM resolve ra ô vtable lần đầu chạy. [[C.1.1_Bytecode_invokevirtual_invokespecial]]

## 5. Interface, abstract class, đa kế thừa (khối D)

- Từ khoá: C#: `class D : B, IA, IB` → Java: `class D extends B implements IA, IB`.
- Method có thân trong interface: C# 8 → Java 8 `default`. [[D.1.1_Interface]]
- ⭐ Gọi qua biến class: C#: `c.Describe()` lỗi CS1061 (không chép xuống class) → Java: `c.describe()` **chạy được** (default kế thừa xuống class).

```java
interface IShape { double area(); default String describe() { return "Area = " + area(); } }
class Circle implements IShape { public double area() { return 12.56; } }
// new Circle().describe() → Java chạy được; C#: CS1061
```

- Field trong interface: C#: không có (chỉ property) → Java: chỉ hằng `public static final`; không có property, thay bằng method (`String fileName()`).
- Method interface: Java ngầm `public`; class cài phải để `public` (`attempting to assign weaker access privileges; was public`). C#: method không `public` chỉ không được tính là phần cài, im lặng chạy code mặc định.
- Luật chọn khi trùng: Java "class thắng" (method của class hoặc lớp cha thắng default) → interface cụ thể nhất → lỗi compile; default không được override method của `Object` (`toString`, `equals`…).
- Abstract class: giống nhau; thêm method `abstract` ở bản mới mà lớp con không build lại: C#: `TypeLoadException` lúc nạp class → Java: `AbstractMethodError` lúc **gọi**. [[D.1.2_Abstract_class]]
- Diamond với default method: C#: CS8705 → Java: `error: types IA and IB are incompatible;` … `inherits unrelated defaults`; chọn bản bằng `IA.super.hello()`. [[D.2_Da_ke_thua]]
- ⭐ Hai interface **không liên quan** cùng default `move()`: C#: 2 method khác nhau, không lỗi → Java: **lỗi**, class phải override.
- Bản riêng cho từng interface: C#: explicit implementation `void IWalker.Move()` → Java: không có; chỉ một method cho một chữ ký (cách thay: `IWalker.super.move()` trong bản override, hoặc composition).
- Xung đột default chỉ lộ lúc chạy (interface compile riêng): C#: `AmbiguousImplementationException` → Java: `IncompatibleClassChangeError`.
- Composition, fragile base class, Decorator: giống nhau; ví dụ gốc của Bloch (`InstrumentedHashSet`) vốn viết bằng Java.
- Java **dễ dính fragile base class hơn**: mọi method mặc định virtual, method cài interface không bị khoá → lớp con override được, thư viện đổi bên trong là lớp con thấy. [[D.3_Composition_over_inheritance]]

## 6. Vòng đời object (khối E — chưa học)

- Giải phóng tài nguyên: C#: `IDisposable` + `using` → Java: `AutoCloseable` + try-with-resources.
- Finalizer: C#: `~X()` → Java: `finalize()` (đã bị đánh dấu bỏ) → dùng `Cleaner`.
- Thế hệ GC: C#: gen 0/1/2 + LOH → Java (G1): young (eden, survivor) / old + humongous region.
- Leak: C#: event handler chưa gỡ → Java: listener chưa gỡ, `ThreadLocal`, static collection.

## 7. Tra nhanh cú pháp

| C# | Java |
| --- | --- |
| `Console.WriteLine(x)` | `System.out.println(x)` |
| top-level statements (`lab.cs`) | `class Lab { void main() { … } }` trong `Lab.java` (JDK 25), chạy `java Lab.java` |
| `class B : A` / `: IShape` | `class B extends A` / `implements IShape` |
| `base.M()`, `: base(...)`, `: this(...)` | `super.m()`, `super(...)`, `this(...)` |
| `virtual` / `override` / `sealed` | (mặc định) / `@Override` / `final` |
| `string`, `object`, `bool` | `String`, `Object`, `boolean` |
| `GetType()`, `typeof(X)` | `getClass()`, `X.class` |
| `x is Dog d`, `x as Dog` | `x instanceof Dog d`, (không có) |
| `List<int>`, `Dictionary<K,V>` | `List<Integer>`, `Map<K,V>` (`HashMap`) |
| `readonly` | `final` |
| `IDisposable` / `using` | `AutoCloseable` / try-with-resources |
| `NullReferenceException`, `InvalidCastException` | `NullPointerException`, `ClassCastException` |
