# OOP chuyên sâu — Kế hoạch học theo hỏi–đáp (Java)

**Mục tiêu:** Củng cố OOP và các cơ chế runtime của Java (JVM HotSpot): dữ liệu nằm ở đâu, method nào được gọi và vì sao, object sinh ra và mất đi thế nào. Tập trung Java; C# chỉ nhắc một dòng khi khác ở điểm quan trọng.

Từ 06/12 tới 09/12 học bằng C# (Ngày 1 của [[csharp_in_depth_7_day_practice_plan]]); 09/12 chuyển hẳn sang Java. Tick ✅ = đã học khái niệm (bằng C#). Plan Java: [[core_java_practice_plan]] — file này là Ngày 1–3 của plan đó.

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
- [x] **B.2 Contract `equals`/`hashCode`** — ảnh hưởng tới `HashMap`, `HashSet`.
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
- [x] **D.3 Composition over inheritance** — fragile base class; lớp cha thêm method mới.
- [x] **D.4 Liskov Substitution Principle** — ví dụ `Square`/`Rectangle`; contract và implementation; 3 cách sửa.
- [x] **D.5 Coupling và cohesion** — "program to an interface, not an implementation"; DI; tách class theo lý do thay đổi.
- [x] **D.6 SOLID tổng quan** — OCP, ISP; IoC / DI / DIP khác nhau; đào sâu hơn ở các ngày sau.

## E. Vòng đời object
- [ ] **E.1 Garbage collector** — reachability, young/old generation, G1 và humongous object.
- [ ] **E.2 GC quản lý gì, không quản lý gì** — managed memory và tài nguyên (file, connection, socket).
- [ ] **E.3 `AutoCloseable` và try-with-resources** — đóng tài nguyên, exception khi đóng (suppressed).
- [ ] **E.4 `finalize()` và `Cleaner`** — vì sao `finalize()` bị bỏ, `Cleaner` dùng khi nào.
- [ ] **E.5 Memory leak trong Java** — static collection, listener chưa gỡ, `ThreadLocal`.

---

## Kiểm tra nhanh cuối ngày
Claude ra 6–8 câu xoay quanh các khối trên, làm không tra cứu.

## Nhật ký học

Đúng / sai của từng câu; **→ hỏi lại** = đưa vào bài kiểm tra cuối ngày.
Mục học bằng C# (06–09/12) đã đổi sang cách nói Java; phần chỉ có ở C# (`new` che method, `struct`, `ref`, `as`, `checked`, explicit implementation, mã lỗi `CS…`) đã bỏ.

### Lỗi lặp lại
- ⭐ Lẫn **kiểu khai báo** và **object thật** (C.1, C.3, giữa C.6, D.1, D.3), nhất là `this`: cùng object nhưng là biến khác, khai báo kiểu của class chứa method.
  - 09/12 làm bằng Java (ý 1, 7, 8) đã tách đúng → vẫn hỏi lại.
- Tóm tắt nói **javac** dựng vtable (C.1, C.2) — đúng: JVM dựng trong `Klass` lúc nạp class, javac chỉ ghi tên method vào `.class`.
- Đoán theo luật "đứng trước thì thắng" (D.2).
- Lẫn contract (cam kết với bên gọi) và implementation (cách làm bên trong) (D.4, 2 lần).
- Đoán Java bằng phản xạ C# (09/12): `==` trên `String`, `KeyNotFoundException`, nối chuỗi với `null` ra rỗng; 10/12: tên interface `I…`, `IEnumerable`.

### Đầu khoá (06/12)
- Cần kiểm tra lại trong lab: interface và abstract class; `Map.get` trả `null` rồi unbox (lúc đó hỏi bằng `Dictionary` và `??` của C#).

### A. Type system & bộ nhớ
- Ôn đầu khối B (07/12, C#): đã chắc truyền tham số.
  - Còn quên lambda capture (A.2 — Java: chỉ capture biến effectively final, lambda giữ bản copy) → hỏi lại.
  - Còn quên reified và type erasure (A.5) → hỏi lại.

### B. Equality & immutability
- B.4 (07/12, C#): nhận ra 2 biến chung 1 object nhưng chưa tự nghĩ ra defensive copy.
  - Định sửa bằng `final` (lúc đó là `readonly`): khoá biến, không khoá object.
  - Đọc code thì hiểu A.1, **vận dụng vào thiết kế** còn yếu → hỏi lại.
  - Quên vì sao trả list nội bộ "chỉ đọc" chưa đủ → hỏi lại bằng Java: `Collections.unmodifiableList` chỉ là view, list gốc đổi thì thấy → `List.copyOf`.
- B.5 (07/12): chưa biết `record` trước đó → giải thích từ đầu.
- Lab B (13/12, Java, `D:\Coding\Java_Practice\LabB`):
  - Bước 1 đúng `false`, `false`, giải thích đúng ✅.
  - Bước 2: nhánh `!(obj instanceof Money m)` trả `true` → `equals(null)`, `equals("VND")` ra `true`; chỉ ra chỗ thì tự sửa ✅; không check `null` riêng — đúng (`null instanceof` → `false`).
  - Đoán (a) đúng `false`; tả `Object.hashCode` là địa chỉ, "luôn khác" (đúng: identity hash, gần như luôn khác, không đảm bảo).
  - Không thấy field `null` lọt qua constructor; gợi ý 1 bước thì tự ra `new Money(null, null)` → `Objects.requireNonNull`.
  - Bước 3: đoán xác suất 1/4 với `nextInt(3)`, gợi ý thì sửa 1/3 ✅; nói `contains(a)` tương tự nhưng chưa chạy thử.
  - Bước 3: chưa trả lời vì sao có lần `size() = 2` (hash `b` lúc `add` lệch hash đã lưu của `a` → không gọi `equals` → thêm trùng) → hỏi lại.
  - Bước 4: giải thích record `1.0` / `1.00` ra `false` thiếu vế `BigDecimal.equals` so cả scale → hỏi lại.
  - Bước 4: sửa lần đầu bằng override `equals` / `hashCode` + `stripTrailingZeros` (accessor, `toString` vẫn lệch); lần 2 viết canonical constructor + `setScale`, gặp `Rounding necessary` → bảo Claude sửa (compact constructor, từ chối giá trị lẻ thay vì làm tròn).

### C. Dispatch & kế thừa
- C.1 (08/12, C#):
  - Đoán `a.sound()` (biến `Animal`, object `Dog`) ra bản `Animal`, chưa nói được chọn method dựa vào gì; giải thích vtable / slot thì nắm được (09/12 Java, ý 1: đúng).
  - Chưa biết gọi method trên biến `null` thì sao (Java: luôn `NullPointerException`).
  - Tóm tắt nói javac dựng vtable → hỏi lại ai dựng, lúc nào.
- C.2 (08/12, C#):
  - Tưởng vtable chỉ chứa method kế thừa.
  - Tóm tắt thiếu nửa compile: kiểu khai báo chọn method (slot), object thật chọn code trong slot → hỏi lại.
  - Câu thư viện bản mới thêm method trùng tên: đúng output nhưng chưa nói vì sao là bug (fragile base class — D.3; Java còn không cảnh báo) → hỏi lại.
  - Câu `Money` / `TaggedMoney` trong `HashSet`: cần gợi ý mới áp quy tắc slot; tưởng method đã override thì hết virtual; cách chặn chỉ nghĩ khoá `hashCode` (thiếu `equals`), chưa nghĩ tới `final class` → hỏi lại.
  - Câu devirtualization (`areaOf`): không trả lời được, chưa nghĩ tới "JIT dịch một lần cho mọi object về sau" → hỏi lại bằng Java: HotSpot gọi thẳng được cả khi không `final` (CHA, deoptimize — C.2 mục 5).
  - Câu `abstract`: đúng "slot không có code → cấm `new`"; chưa nói được vì sao lớp abstract khai báo lại `toString()` thành `abstract` (bỏ code mặc định của `Object`).
- C.3 (08/12, C#):
  - Chưa nói overload chọn theo **kiểu khai báo của đối số** (object thật của đối số bị bỏ qua).
  - Tả slot `feed(Dog)` của lớp con "gọi từ `Keeper`" (đúng: slot chép từ cha, trỏ thẳng code cha) — hình dung "leo chuỗi cha" → hỏi lại.
  - Câu thay thư viện mà không build lại app: chưa nói overload đã chọn ghi ở `.class` bên gọi; JVM nạp bản mới nhưng không chọn lại, chỉ tìm đúng chữ ký đã ghi.
  - Tóm tắt nói overload chọn theo "class của object" đứng trước dấu chấm (đúng: kiểu khai báo); hỏi lại thì tưởng "kiểu khai báo" chính là class của object → hỏi lại.
  - Tóm tắt nói thư viện thêm overload "không ảnh hưởng tới khi build lại" (thiếu: build lại thì âm thầm đổi method) → hỏi lại.
  - Xem sơ đồ dispatch: tưởng class có "bản mẫu" mà `new` copy ra (đúng: `new` đọc kích thước từ `Klass`, cấp bộ nhớ, xoá về 0, ghi header) → hỏi lại `Klass` / `Method*` ai dùng lúc nào.
- C.4 (08/12, C#):
  - Chưa biết khối khởi tạo static (Java: `static { }`) và constructor lớp con tự gọi `super()` → đã giải thích (0.1).
  - Chưa biết field initializer là code compiler chép vào constructor (09/12 Java, ý 7: đúng thứ tự `super()` → field initializer → thân).
  - `new` lần 2 vẫn ghi dòng static dù tự nói static chỉ chạy 1 lần → hỏi lại 2 giai đoạn static / instance (Java: class cha khởi tạo trước class con; static field initializer và `static { }` chạy theo thứ tự viết).
  - Câu chốt (`this(...)` + static từng class): không tự trả lời; chưa biết `this(...)`, chưa biết tự viết constructor thì mất default constructor → hỏi lại.
  - Chưa tự tóm tắt (Claude viết).
- C.5 (08/12, C#): chọn đúng `Derived.describe` nhưng không giải thích được vì sao (klass pointer ghi lúc cấp bộ nhớ) và vì sao `name` còn `null`; tóm tắt "tránh gọi virtual trong constructor" thiếu vì sao → hỏi lại (09/12 Java, ý 7: tự giải thích đúng).
- Giữa C.6 (08/12, C#), hỏi lại C.1 — vẫn lẫn kiểu khai báo / object thật → hỏi lại cả 3:
  - Hỏi `var d = new Derived()` thì `d` có phải kiểu cha.
  - Tưởng `this` trong `introduce` (method của `Animal`) "là `d` nên là `Dog`" (đúng: cùng object, `this` khai báo `Animal`).
  - Tưởng gọi method không virtual (Java: `static`, `private`) cũng tra bảng theo kiểu biến (đúng: gọi thẳng; bảng tra qua object, biến không có bảng).
- C.6 (08/12, C#):
  - Ép `long` tràn về `int` tưởng ra max (đúng: cắt bit, vd `-2147483648`; ép từ `double` thì Java mới kẹp ở max).
  - `(int) 3.99` tưởng làm tròn `4` (đúng: cắt → `3`).
  - `(long) o` với `o` là `Object` giữ `Integer` tưởng ra `42` (đúng: `ClassCastException` — lặp A.4).
  - Câu chốt `long small = 5; int h = small;`: chưa tự nối "compile chỉ thấy kiểu khai báo" sang ép số (`error: incompatible types: possible lossy conversion from long to int`) → hỏi lại.
  - Chưa tự tóm tắt (Claude viết).

### D. Abstraction & thiết kế
- D.1 (09/12, C#):
  - Câu default method (`IShape.describe` có thân, `Circle` không viết): đoán `c.describe()` chạy "vì `this` là `Circle`" — Java đúng kết quả (default kế thừa xuống class) nhưng lý do sai: `this` trong method của interface khai báo kiểu interface → hỏi lại.
  - Interface không có field: lý do cũ "interface chỉ có chữ ký" (đúng: không có phần bộ nhớ trong object; Java chỉ cho hằng `static final`); bỏ trống vế abstract class → hỏi lại.
  - Tự tóm tắt `this` là "default param" (đúng: tham số ẩn) và "runtime ghép `this` theo object thật" (đúng: bên gọi copy reference vào `this`; runtime chỉ chọn code chạy; kiểu của `this` chốt lúc compile) → hỏi lại.
  - Câu `Exporter` / `Invoice extends Entity`: đề xuất thêm một abstract class (không giải quyết: `Invoice` đã có lớp cha); không biết chuyển sang interface + default method; không biết cách thêm method mà không vỡ lớp con → hỏi lại.
  - Class có method trùng tên default method: đoán gọi qua biến interface ra bản interface (đúng: cả hai ra bản class — class thắng); tả "tìm method" lúc chạy (đúng: tra bảng đã ghép lúc nạp class) → hỏi lại.
  - Tự tóm tắt (tick): thiếu "kế thừa 1 class, cài nhiều interface"; xếp "danh sách hành vi chung" vào abstract class (đúng: interface); thiếu trường hợp class đã có lớp cha và cách kết hợp → hỏi lại.
- D.2 (09/12, C#):
  - Câu `class D extends B, C` (giả định): "2 ô `x`" đúng một nửa (chưa thấy `d.x` mơ hồ); "`hello` chạy bản `B` vì đứng trước" sai (hai cha cùng ghi một slot → mơ hồ); chưa nối được vì sao cấm với vị trí field / số slot cố định.
  - Diamond interface: đoán in `A` "vì `IA` đứng trước" (đúng: lỗi compile, chọn bản cụ thể nhất theo cây kế thừa) → **cả 2 câu đoán theo luật "đứng trước thì thắng"** → hỏi lại.
  - Câu `Robot` (2 interface cùng default `move`): làm lại bằng Java 09/12 (ý 6), cần gợi ý → hỏi lại.
  - Chưa tự tóm tắt (Claude viết).
- D.3 (09/12, C#), câu `Bag` / `CountingBag`:
  - (a) đúng `6`; tả "`this` ở đây là `CountingBag`" (đúng: object `CountingBag`, `this` trong `Bag.addAll` khai báo `Bag`) → chưa thấy `this` là tham số ẩn kiểu lớp cha (giải thích bằng `addAll(Bag this, …)`) → hỏi lại.
  - (b) đoán `3` (đúng `0`, hình dung theo bản 1.0) → hỏi lại.
  - (c) không biết composition → hỏi lại.
- D.3 (10/12, Java): bảo tick, bỏ qua câu `UpperList` → hỏi lại.
  - Tự tóm tắt đúng ý chính; thiếu: chỉ overridable method mới chen vào, bản 1.0 không đổi vẫn sai (`6`), method mới vỡ không cần `this` → hỏi lại.
- D.4 (10/12, Java), câu `Square` / `Rectangle`:
  - (a) đúng `16`, tách đúng kiểu khai báo / object thật ✅.
  - (b) đúng chỗ (`extends`), chưa nói được vì sao (postcondition) → hỏi lại.
  - (c) `IResizeable` có setter cho cả hai cài → vẫn `16`; tên `I…` là phản xạ C# → hỏi lại.
  - ⭐ Lẫn contract / implementation 2 lần ("contract là bản chất hoạt động?"; `area()` lên interface vì "cùng dài × rộng") → hỏi lại.
  - Câu immutable: (a) đúng `20`, `4` ✅; (b) đúng "không vi phạm", lý do chung chung (thiếu: không method nào đổi object → invariant của `Square` không bị phá).
  - Chưa tự tóm tắt (Claude viết).
- D.5 (10/12, Java), câu `Report` / `MySqlStore`:
  - Gọi là "case DI / IoC": code đã có constructor injection, chỗ hỏng là kiểu khai báo concrete → lẫn DI với program to an interface → hỏi lại.
  - (a) đúng ý (gắn chặt `MySqlStore`, test phải dùng store thật); chưa chỉ đúng chỗ: kiểu field, tham số constructor, biến `ArrayList`.
  - (b) không biết: compile lại → lỗi kiểu; không compile lại → `NoSuchMethodError` (`.class` ghi cả kiểu trả về, lặp C.3) → hỏi lại.
  - (c) đúng hướng; `IStore`, `IEnumerable<T>` là C# → hỏi lại.
  - Hỏi "`ArrayList` khác gì `List`" → chưa tách interface / implementation trong Java (C# `List<T>` là class) → hỏi lại.
- D.5 cohesion (10/12), câu `OrderService.checkout`:
  - (a) đúng chỗ sửa từng yêu cầu; nói "nhóm 2, 3 dẫm chân" (đúng: cả 3 cùng sửa một method).
  - (b) đúng; thiếu: `checkout` trả `void` → không lấy được tổng để kiểm.
  - (c) tách đúng hướng, thiếu tách soạn email khỏi gửi mail; đoán "cohesion giảm, coupling tăng" (đúng: cohesion tăng; số phụ thuộc tăng nhưng lỏng qua interface) → hỏi lại.
  - Tự tóm tắt (tick): đúng coupling (kiểu khai báo), cách giảm (interface + `new` ở chỗ tạo), cohesion (bên trong một class); thiếu: tiêu chí tách là lý do thay đổi (nói "high cohesion, low coupling" — đó là mục tiêu), sau khi tách phụ thuộc nhiều hơn nhưng lỏng → hỏi lại.
- D.6 (10/12, Java), câu `fee` / `Device`:
  - (a) đúng `800`, đúng chỗ sửa; không biết vấn đề 10 chỗ `switch` (OCP) → hỏi lại.
  - (b) đúng exception, nhận ra `Device` đòi mọi máy làm đủ 3 việc; chưa nói cách sửa (ISP: tách interface) → hỏi lại.
  - (c) không trả lời, Claude giải thích S / O / L / I / D → hỏi lại.
  - Hỏi vì sao D là DIP (Claude lỡ nói "D ở phần DI") → đã chữa; không tự tóm tắt, bảo tick.

### E. Vòng đời object
- E.1 (10/12, Java), câu vòng `A ↔ B` / `cache`:
  - (a) đoán đúng "thu được" nhưng không nói vì sao (reachability từ GC roots, không đếm reference) → hỏi lại.
  - (b) đúng: `cache` static còn giữ `C` ✅.
  - (c) không biết GC roots → hỏi lại.
- E.2 (10/12, Java), câu `BufferedWriter` không `close`: không trả lời, bảo giải thích → hỏi lại cả câu.

### Đi từng ý `Khac_biet_CSharp_Java` (09/12, Java)
- Ý 1 đúng: `Animal a = new Dog()` → `Gâu`, tách được kiểu khai báo / object thật.
- Ý 2 đúng: trùng chữ ký là tự override → không che được method.
- Ý 3: tưởng `==` với object giống C# (quên C# cho `string` / `record` định nghĩa lại `==`, Java không); đoán `"hi" == "hi"` ra `false` (đúng `true` — string pool) → hỏi lại.
  - Tưởng `Integer a = 127, b = 127; a.equals(b)` ra `false` "vì khác type" (đúng `true`; `false` thật khi `Long` / `Integer`, vd `Map<Long, …>.get(5)`) → hỏi lại.
- Ý 4 đúng cả 2: `move(Point q)` in `5`; không có `ref` thì `p = move(p)`.
- Ý 5: `list.remove(1)` đúng `[10, 30]` nhưng không nói vì sao (pha 1 không boxing); `int n = stock.get("apple")` nói "exception vì không có key" (đúng: `get` trả `null`, NPE ở bước unbox) → hỏi lại cả 2.
- Ý 6: `Robot` 2 default `move()` — "không biết"; gợi ý 3 câu nhỏ thì tự ra lỗi compile, nêu đúng "class thắng" → hỏi lại.
- Ý 7: đúng thứ tự `super()` → field initializer → thân, tự giải thích vì sao chạy `Derived.describe`; chỉ ghi rỗng thay `null` (Java nối chuỗi với `null` ra `"null"`).
- Ý 8: `s.feed(new Dog())` đúng `Keeper.feed(Dog)`, kể đủ rổ 3 `feed`; `s.count(5)` đoán `Integer` (đúng `long` — pha 1 cho nới kiểu) → hỏi lại 3 pha.
- Chưa đi: ý 9 (runtime bên trong, đọc hiểu), ý 10 (bảng cú pháp, tra).

## Lab hoãn
- Khối B, C, D: làm bằng Java ở Ngày 4 (11/12) của [[core_java_practice_plan]] (B, C hoãn từ lúc học bằng C#; D hoãn 10/12).
  - [x] Lab B — xong 13/12 (`D:\Coding\Java_Practice\LabB`); note: [[HashSet]], [[Objects_requireNonNull]], [[Record_compact_constructor]], [[BigDecimal]] mục 4.
  - [ ] Lab C
  - [ ] Lab D

## API gom
- (API Java người học chưa biết, gom ở đây trong lúc học.)
