# OOP chuyên sâu — Kế hoạch học theo hỏi–đáp (Java)

**Mục tiêu:** Củng cố OOP và các cơ chế runtime của Java (JVM HotSpot): dữ liệu nằm ở đâu, method nào được gọi và vì sao, object sinh ra và mất đi thế nào. Tập trung Java; C# chỉ nhắc một dòng khi khác ở điểm quan trọng.

Từ 06/12 tới 09/12 học bằng C# (Ngày 1 của [[csharp_in_depth_7_day_practice_plan]]); 09/12 chuyển hẳn sang Java. Tick ✅ = đã học khái niệm (bằng C#); phần Java khác xem [[Khac_biet_CSharp_Java]]. Plan 7 ngày cho Java: chưa có.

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
| | Kiểm tra nhanh cuối ngày | 30' |
| | **Tổng** | **≈ 7h** |

---

## 0. Nền móng OOP (ôn nhanh)
- [x] **0.0 Từ code Java tới lúc chạy** — javac, bytecode, class file, JVM (class loader, interpreter, JIT C1/C2); so sánh với CLR.
  - **0.0.1 Đọc bytecode: máy stack** (đọc thêm) — operand stack, local variable slot, lệnh lấy / đẩy gì; `javap -c`.
- [x] **0.1 Class và object** — state và behavior; instance member và static member; `static { }` và constructor.
  - **0.1.1 Bytecode: `this` và static** (đọc thêm) — `aload_0` = `this`, `getfield`/`putfield` cần object trên stack, lỗi "non-static … cannot be referenced from a static context".
- [x] **0.2 Bốn trụ cột** — encapsulation, inheritance, polymorphism, abstraction: mỗi cái giải quyết vấn đề gì.
- [x] **0.3 Access modifier** — `public`, `protected`, package-private, `private`; `protected` gồm cả cùng package.
  - **0.3.1 Bytecode: access flags** (đọc thêm) — `ACC_PUBLIC`, `ACC_PROTECTED`, `ACC_PRIVATE`, không cờ = package-private.

## A. Type system & bộ nhớ
- [x] **A.1 Kiểu nguyên thuỷ và reference type** — biến thực sự chứa gì; phép gán copy cái gì.
  - [x] **A.1.1 Quy tắc copy** — gán `=`, truyền tham số, `return`: cùng một quy tắc copy nội dung ô nhớ.
- [x] **A.2 Stack và heap** — dữ liệu nằm ở đâu; escape analysis; lambda capture biến effectively final.
- [x] **A.3 Truyền tham số** — Java luôn truyền by value (cả reference); không có `ref` / `out`: mô phỏng thế nào.
  - **A.3.1 Bytecode: truyền tham số** (đọc thêm) — `aload` / `astore`, mảng 1 phần tử thay `ref`.
- [x] **A.4 Boxing/unboxing** — autoboxing ngầm, cache `Integer`, unbox `null`, unbox sai kiểu thì sao.
  - **A.4.1 Bytecode: boxing và unboxing** (đọc thêm) — `Integer.valueOf`, `intValue`, `checkcast`.
- [x] **A.5 Boxing và generics** — type erasure: vì sao không có `List<int>`, `List<Integer>` box từng phần tử; reified (C#) và erasure (Java).
  - **A.5.1 Bytecode: generic và erasure** (đọc thêm) — chữ ký xoá về `Object` / bound, `checkcast` chỗ lấy ra, attribute `Signature`.
- [x] **A.6 Object mutable và aliasing** — Java không có struct: nhiều biến cùng trỏ một object mutable; copy, `record`.
  - [x] **A.6.1 Mảng và `ArrayList`** — `arr[i]` là phần tử mảng, `list.get(i)` là lời gọi method; `ArrayList` tăng kích thước thế nào.
  - **A.6.2 Bytecode: biến và tham chiếu** (đọc thêm) — `getfield`/`putfield`, `iaload`/`iastore`; Java không có địa chỉ như `ldflda`.

## B. Equality & immutability
- [x] **B.1 Identity và equality** — `==`, `equals`; cạm bẫy cache `Integer` và `==` trên `String`.
  - **B.1.1 Bytecode: `==`, `equals`, lớp cha `Object`** (đọc thêm) — `if_acmpeq`, `invokevirtual Object.equals`, `Object.<init>`.
- [x] **B.2 Hợp đồng `equals`/`hashCode`** — ảnh hưởng tới `HashMap`, `HashSet`.
- [x] **B.3 `String`** — immutable; string pool, `intern()`; `==` và `equals`.
- [x] **B.4 Immutability** — `final`, defensive copy, `List.copyOf` và `unmodifiableList`, object mutable làm key.
- [x] **B.5 `record`** — `equals`/`hashCode`/`toString` có sẵn; immutable nông; không có `with`.

## C. Dispatch & kế thừa
- [x] **C.1 Static dispatch và dynamic dispatch** — vtable trong `Klass` ở mức ý tưởng; `static` method và field không đa hình.
  - **C.1.1 Bytecode: `invokevirtual` và `invokespecial`** (đọc thêm) — cùng `invokestatic`, `invokeinterface`; javac ghi tham chiếu tượng trưng, JVM resolve ra chỉ số vtable.
- [x] **C.2 Virtual mặc định, `@Override`, `final`, `abstract`** — Java mặc định virtual, C# mặc định không: vì sao; `static` chỉ che; `sealed` của Java.
- [x] **C.3 Overloading và overriding** — cái nào chọn lúc compile, cái nào lúc runtime; Java xét mọi overload kể cả kế thừa.
- [x] **C.4 Thứ tự khởi tạo** — `static { }`, `super(...)` chạy trước field initializer, instance initializer, `this(...)`, default constructor.
- [x] **C.5 Gọi method overridable trong constructor** — vì sao nguy hiểm: field lớp con còn `null` / 0.
- [x] **C.6 Ép kiểu** — kiểu số: widening/narrowing, tràn số, `Math.addExact`; unboxing; reference: upcast, downcast, `instanceof`, pattern matching, `ClassCastException`.

## D. Abstraction & thiết kế
- [x] **D.1 Interface và abstract class** — khác nhau ở đâu; default method; khi nào chọn cái nào.
  - [x] **D.1.1 Interface** — default method kế thừa xuống class, field chỉ là hằng, itable, `this`, class viết trùng tên.
  - [x] **D.1.2 Abstract class** — field, constructor, method kế thừa thành member; thêm method ở bản mới không vỡ lớp con.
- [x] **D.2 Đa kế thừa** — vì sao Java chỉ cho kế thừa một class; diamond với default method, `X.super.m()`.
- [ ] **D.3 Composition over inheritance** — fragile base class.
- [ ] **D.4 Liskov Substitution Principle** — ví dụ `Square`/`Rectangle`.
- [ ] **D.5 Coupling và cohesion** — "program to an interface, not an implementation".
- [ ] **D.6 SOLID tổng quan** — đào sâu hơn ở các ngày sau.

## E. Vòng đời object
- [ ] **E.1 Garbage collector** — reachability, young/old generation, G1 và humongous object.
- [ ] **E.2 GC quản lý gì, không quản lý gì** — managed memory và tài nguyên (file, connection, socket).
- [ ] **E.3 `AutoCloseable` và try-with-resources** — đóng tài nguyên, exception khi đóng (suppressed).
- [ ] **E.4 `finalize()` và `Cleaner`** — vì sao `finalize()` bị bỏ, `Cleaner` dùng khi nào.
- [ ] **E.5 Memory leak trong Java** — static collection, listener chưa gỡ, `ThreadLocal`.

---

## Kiểm tra nhanh cuối ngày
Claude ra 6–8 câu xoay quanh các khối trên, làm không tra cứu.

## Lab hoãn
- Khối B, C (hoãn từ lúc học bằng C#): làm lại bằng Java khi có plan 7 ngày Java.

## API gom
- (API Java người học chưa biết, gom ở đây trong lúc học.)
