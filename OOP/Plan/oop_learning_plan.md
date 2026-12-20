# OOP chuyên sâu — Kế hoạch học theo hỏi–đáp (Java)

**Mục tiêu:** Củng cố OOP và các cơ chế runtime của Java (JVM HotSpot): dữ liệu nằm ở đâu, method nào được gọi và vì sao, object sinh ra và mất đi thế nào. Chỉ tập trung Java.

Tick ✅ = đã học khái niệm. Plan Java: [[core_java_practice_plan]] — file này là Ngày 1–3 của plan đó.

## Cách học

Mỗi mục đi theo một vòng hỏi–đáp:
1. Claude hỏi một câu mở: đoán output của một đoạn code, hoặc "vì sao…".
2. Bạn trả lời theo hiểu biết của mình, sai cũng được, không tra cứu.
3. Claude chữa, giải thích phần còn thiếu, rồi hỏi tiếp một câu sâu hơn.
4. Kết thúc mục: bạn tự tóm tắt 2–3 câu → tick ✅.

Trả lời đúng ngay từ câu đầu thì đi nhanh qua mục đó. Hết mỗi khối thì làm lab tương ứng.

## Lịch

| Khối | Nội dung | Thời gian |
|---|---|---|
| 0 | Nền móng OOP (ôn nhanh) | 15' |
| A | Type system & bộ nhớ | 1h45 |
| B | Equality & immutability | 1h |
| C | Dispatch & kế thừa | 1h30 |
| D | Abstraction & thiết kế | 1h15 |
| E | Vòng đời object | 45' |
| | **Tổng** | **≈ 6h30** |

---

## 0. Nền móng OOP (ôn nhanh)
- [x] **0.0 Từ code Java tới lúc chạy** — javac, bytecode, class file, JVM (class loader, interpreter, JIT C1/C2).
  - **0.0.1 Đọc bytecode: máy stack** (đọc thêm) — operand stack, local variable slot, lệnh lấy / đẩy gì; `javap -c`.
- [x] **0.1 Class và object** — instance member và static member; `this` là tham số ẩn; `private` tính theo class.
  - [x] **0.1.2 Object trong bộ nhớ** — header (mark word + klass pointer), Klass, các bước của `new`.
  - [x] **0.1.3 Static field và static initializer** — static nằm trong object `Class`; `static { }` và constructor.
  - [x] **0.1.4 Bản đồ vùng nhớ** — heap, stack, Metaspace, code cache.
  - **0.1.1 Bytecode: `this` và static** (đọc thêm) — `aload_0` = `this`, `getfield`/`putfield` cần object trên stack, lỗi "non-static … cannot be referenced from a static context".
- [x] **0.2 Bốn trụ cột** — encapsulation, inheritance, polymorphism, abstraction: mỗi cái giải quyết vấn đề gì.
  - [x] **0.2.1 Encapsulation** — field `private`, method ý định; accessor / mutator; đổi implementation không sửa client code; defensive copy.
  - [x] **0.2.2 Abstraction** — chỉ lộ ra cái bên ngoài cần biết; khác encapsulation.
  - [x] **0.2.3 Inheritance** — dùng lại code lớp cha, is-a; chỉ một cách để có polymorphism.
  - [x] **0.2.4 Polymorphism** — interface, override, generics, overloading; không cần inheritance.
- [x] **0.3 Access modifier** — `public`, `protected`, package-private, `private`; `protected` gồm cả cùng package.
  - **0.3.1 Bytecode: access flags** (đọc thêm) — `ACC_PUBLIC`, `ACC_PROTECTED`, `ACC_PRIVATE`, không cờ = package-private.

## A. Type system & bộ nhớ
- [x] **A.1 Kiểu nguyên thuỷ và reference type** — biến thực sự chứa gì; phép gán copy cái gì.
  - [x] **A.1.1 Quy tắc copy** — gán `=`, truyền tham số, `return`: cùng một quy tắc copy nội dung ô nhớ.
- [x] **A.2 Stack và heap** — dữ liệu nằm ở đâu; escape analysis.
  - [x] **A.2.1 Lambda capture** — copy giá trị, biến phải effectively final.
- [x] **A.3 Truyền tham số** — Java luôn truyền by value (cả reference); trả kết quả ngược qua tham số thế nào.
  - **A.3.1 Bytecode: truyền tham số** (đọc thêm) — `aload` / `astore`, trả kết quả qua mảng 1 phần tử.
- [x] **A.4 Boxing/unboxing** — autoboxing ngầm, cache `Integer`, unbox `null`, unbox sai kiểu thì sao.
  - **A.4.1 Bytecode: boxing và unboxing** (đọc thêm) — `Integer.valueOf`, `intValue`, `checkcast`.
- [x] **A.5 Boxing và generics** — type erasure: vì sao không có `List<int>`, `List<Integer>` box từng phần tử; erasure và reified.
  - **A.5.1 Bytecode: generic và erasure** (đọc thêm) — chữ ký xoá về `Object` / bound, `checkcast` chỗ lấy ra, attribute `Signature`.
- [x] **A.6 Object mutable và aliasing** — nhiều biến cùng trỏ một object mutable; copy, `record`.
  - [x] **A.6.1 Mảng và `ArrayList`** — `arr[i]` là phần tử mảng, `list.get(i)` là lời gọi method; `ArrayList` tăng kích thước thế nào.
  - **A.6.2 Bytecode: biến và tham chiếu** (đọc thêm) — `getfield`/`putfield`, `iaload`/`iastore`; không có lệnh lấy địa chỉ field.

## B. Equality & immutability
- [x] **B.1 Identity và equality** — `==`, `equals`; cạm bẫy cache `Integer` và `==` trên `String`.
  - **B.1.1 Bytecode: `==`, `equals`, lớp cha `Object`** (đọc thêm) — `if_acmpeq`, `invokevirtual Object.equals`, `Object.<init>`.
- [x] **B.2 Contract `equals`/`hashCode`** — ảnh hưởng tới `HashMap`, `HashSet`.
- [x] **B.3 `String`** — immutable; string pool, `intern()`; `==` và `equals`.
- [x] **B.4 Immutability** — `final`, defensive copy, `List.copyOf` và `unmodifiableList`, object mutable làm key.
- [x] **B.5 `record`** — `equals`/`hashCode`/`toString` có sẵn; immutable nông; "sửa" = tạo record mới.

## C. Dispatch & kế thừa
- [x] **C.1 Static dispatch và dynamic dispatch** — vtable trong `Klass` ở mức ý tưởng; `static` method và field không đa hình.
  - **C.1.1 Bytecode: `invokevirtual` và `invokespecial`** (đọc thêm) — cùng `invokestatic`, `invokeinterface`; javac ghi tham chiếu tượng trưng, JVM resolve ra chỉ số vtable.
- [x] **C.2 Virtual mặc định và `@Override`** — trùng chữ ký luôn là override; `static` chỉ che; bẫy thư viện lên bản mới.
  - [x] **C.2.1 `final class` và `sealed`** — giữ contract của kiểu khai báo; `sealed … permits`.
  - [x] **C.2.2 `final` và devirtualization** — CHA, profile, inline.
  - [x] **C.2.3 `abstract`** — ô vtable có, code chưa có; khai báo lại `abstract`.
- [x] **C.3 Overloading và overriding** — cái nào chọn lúc compile, cái nào lúc runtime; Java xét mọi overload kể cả kế thừa.
- [x] **C.4 Thứ tự khởi tạo** — `static { }`, `super(...)` chạy trước field initializer, instance initializer, `this(...)`, default constructor.
- [x] **C.5 Gọi method overridable trong constructor** — vì sao nguy hiểm: field lớp con còn `null` / 0.
- [x] **C.6 Ép kiểu reference** — upcast, downcast, `instanceof`, pattern matching, `ClassCastException`.
  - [x] **C.6.1 Ép kiểu số** — widening/narrowing, tràn số, `Math.addExact`; unboxing đúng wrapper.

## D. Abstraction & thiết kế
- [x] **D.1 Interface và abstract class** — khác nhau ở đâu; default method; khi nào chọn cái nào.
  - [x] **D.1.1 Interface** — default method kế thừa xuống class, field chỉ là hằng, itable, `this`, class viết trùng tên.
  - [x] **D.1.2 Abstract class** — field, constructor, method kế thừa thành member; thêm method ở bản mới không vỡ lớp con.
- [x] **D.2 Đa kế thừa** — vì sao Java chỉ cho kế thừa một class; diamond với default method, `X.super.m()`.
- [x] **D.3 Composition over inheritance** — fragile base class; lớp cha thêm method mới.
- [x] **D.4 Liskov Substitution Principle** — ví dụ `Square`/`Rectangle`; contract và implementation; 3 cách sửa.
- [x] **D.5 Coupling và cohesion** — "program to an interface, not an implementation"; tách class theo lý do thay đổi.
- [x] **D.6 SOLID tổng quan** — OCP, ISP; năm chữ SOLID; đào sâu hơn ở các ngày sau.
  - [x] **D.6.1 IoC, DI, DIP và DI container** — 3 khái niệm khác nhau; composition root.

## E. Vòng đời object
- [x] **E.1 Garbage collector** — reachability, young/old generation, G1 và humongous object.
- [x] **E.2 GC quản lý gì, không quản lý gì** — managed memory và tài nguyên (file, connection, socket).
- [x] **E.3 `AutoCloseable` và try-with-resources** — đóng tài nguyên, exception khi đóng (suppressed).
- [x] **E.4 `finalize()` và `Cleaner`** — vì sao `finalize()` bị bỏ, `Cleaner` dùng khi nào.
- [x] **E.5 Memory leak trong Java** — static collection, listener chưa gỡ, `ThreadLocal`.
