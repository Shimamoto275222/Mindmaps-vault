# OOP chuyên sâu — Kế hoạch học theo hỏi–đáp

**Mục tiêu:** Củng cố OOP và các cơ chế runtime chung của các ngôn ngữ OOP có GC (C#, Java…): dữ liệu nằm ở đâu, method nào được gọi và vì sao, object sinh ra và mất đi thế nào. Tập trung C#; Java chỉ nhắc một dòng khi khác ở điểm quan trọng.

Thuộc **Ngày 1** của [[csharp_in_depth_7_day_practice_plan]]. Lab của từng khối nằm trong plan đó.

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
- [x] **0.0 Từ code C# tới lúc chạy** — compiler, IL, metadata, CLR, JIT; so sánh với JVM.
  - **0.0.1 Đọc IL: máy stack** (đọc thêm) — evaluation stack, lệnh lấy / đẩy gì; giá trị và địa chỉ.
- [x] **0.1 Class và object** — state và behavior; instance member và static member; static constructor và instance constructor.
  - **0.1.1 IL: `this` và static** (đọc thêm) — `ldarg.0` = `this`, `ldfld`/`stfld` cần object trên stack, CS0120.
- [x] **0.2 Bốn trụ cột** — encapsulation, inheritance, polymorphism, abstraction: mỗi cái giải quyết vấn đề gì.
- [x] **0.3 Access modifier** — `public`, `private`, `protected`, `internal`, `protected internal`, `private protected`.
  - **0.3.1 IL: access modifier trong metadata** (đọc thêm) — cờ `family`, `assembly`, `famandassem` (AND), `famorassem` (OR).

## A. Type system & bộ nhớ
- [x] **A.1 Value type và reference type** — biến thực sự chứa gì; phép gán copy cái gì.
  - [x] **A.1.1 Quy tắc copy** — gán `=`, truyền tham số, `return`: cùng một quy tắc copy nội dung ô nhớ.
- [x] **A.2 Stack và heap** — dữ liệu nằm ở đâu; "value type nằm trên stack" đúng tới đâu.
- [x] **A.3 Truyền tham số** — by value, `ref`, `out`, `in`; vì sao nói "Java luôn truyền by value".
  - **A.3.1 IL: `ref`, `out`, `in`** (đọc thêm) — `ldloca` + `ldind`/`stind` ghi qua địa chỉ; cả 3 cùng kiểu `int32&`, khác cờ `[out]`/`[in]`.
- [x] **A.4 Boxing/unboxing** — khi nào xảy ra (kể cả ngầm), tốn gì, unbox sai kiểu thì sao.
  - **A.4.1 IL: boxing và unboxing** (đọc thêm) — `box`, `unbox.any`, `conv.i8`; `ldloca` khi gọi method trên `int`.
- [x] **A.5 Boxing và generics** — vì sao `List<int>` không box; reified generics (C#) và type erasure (Java).
  - **A.5.1 IL: generic và `constrained.`** (đọc thêm) — chỗ gọi ghi `Bigger<int32>`; `ldarga` + `constrained.` gọi thẳng `Int32.CompareTo`, không box.
- [x] **A.6 Struct mutable** — cạm bẫy khi copy và khi đi qua interface.
  - [x] **A.6.1 Mảng và `List<T>`** — `arr[i]` là biến, `list[i]` là lời gọi indexer; `List<T>` tăng kích thước thế nào.
  - **A.6.2 IL: biến và bản copy** (đọc thêm) — `ldflda`/`ldelema` sửa thật, `stloc temp` + `ldloca temp` sửa bản copy, defensive copy.

## B. Equality & immutability
- [x] **B.1 Identity và equality** — `ReferenceEquals`, `==`, `Equals`; cạm bẫy `Integer` cache và `==` trong Java.
  - **B.1.1 IL: `==`, `Equals`, lớp cha `Object`** (đọc thêm) — `op_Equality` / `ceq` chốt lúc compile, `callvirt Object::Equals`, `Object::.ctor()`.
- [x] **B.2 Hợp đồng `Equals`/`GetHashCode`** — ảnh hưởng tới `Dictionary`, `HashSet`.
- [x] **B.3 `string`** — reference type nhưng so sánh theo giá trị; immutable; interning.
- [x] **B.4 Immutability** — lợi ích, defensive copy, object mutable làm key.
- [x] **B.5 `record`** — value equality có sẵn; so sánh với `record` của Java.

## C. Dispatch & kế thừa
- [x] **C.1 Static dispatch và dynamic dispatch** — vtable ở mức ý tưởng.
  - **C.1.1 IL: `call` và `callvirt`** (đọc thêm) — `callvirt` kiểm tra null cả với method không virtual; `call` cho `this`, `new X()`, `base.X()`; IL ghi method tạo ra slot.
- [x] **C.2 `virtual`, `override`, `new`, `sealed`, `abstract`** — C# mặc định non-virtual, Java mặc định virtual: vì sao.
- [x] **C.3 Overloading và overriding** — cái nào chọn lúc compile, cái nào lúc runtime.
- [x] **C.4 Thứ tự khởi tạo** — field initializer, constructor lớp cha/lớp con, `: this(...)`, default constructor, static constructor.
- [x] **C.5 Gọi virtual method trong constructor** — vì sao nguy hiểm.
- [ ] **C.6 Ép kiểu** — kiểu số: ngầm định/tường minh, `checked`, tràn số; unboxing; reference: upcast, downcast, `is`, `as`, `is T t`, `InvalidCastException`.

## D. Abstraction & thiết kế
- [ ] **D.1 Interface và abstract class** — khác nhau ở đâu; default interface methods; khi nào chọn cái nào.
- [ ] **D.2 Đa kế thừa** — vì sao C#/Java chỉ cho kế thừa một class; diamond problem.
- [ ] **D.3 Composition over inheritance** — fragile base class.
- [ ] **D.4 Liskov Substitution Principle** — ví dụ `Square`/`Rectangle`.
- [ ] **D.5 Coupling và cohesion** — "program to an interface, not an implementation".
- [ ] **D.6 SOLID tổng quan** — đào sâu hơn ở Ngày 6–7.

## E. Vòng đời object
- [ ] **E.1 Garbage collector** — reachability, generation 0/1/2, large object heap.
- [ ] **E.2 GC quản lý gì, không quản lý gì** — managed memory và tài nguyên (file, connection, socket).
- [ ] **E.3 `IDisposable` và `using`** — `using` block, `using` declaration; so sánh try-with-resources của Java.
- [ ] **E.4 Finalizer** — vì sao hiếm khi tự viết.
- [ ] **E.5 Memory leak trong code managed** — static collection, event handler chưa gỡ.

---

## Kiểm tra nhanh cuối ngày
Claude ra 6–8 câu xoay quanh các khối trên, làm không tra cứu.
