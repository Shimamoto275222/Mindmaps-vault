# OOP — học chuyên sâu theo hỏi–đáp

Học OOP bằng **Java** (chốt 09/12: chuyển hẳn từ C#; bản C# lưu ở `D:\Doc\Temp\2026-12-09\OOP_CSharp_backup\`).
Danh sách mục và tiến độ (checkbox): `Plan/oop_learning_plan.md`. Khác biệt C# → Java: `Knowledge/Khac_biet_CSharp_Java.md`.

## Người học

- Đã khá chắc OOP, muốn đi sâu vào cơ chế runtime. Không giảng lại phần cơ bản.
- Nhật ký dưới đây ghi lúc học bằng **C#** (06–09/12): khái niệm vẫn dùng cho Java; chi tiết riêng C# (mã lỗi `CS…`, `ref`,
  `struct`, `new`, explicit implementation…) đối chiếu ở `Knowledge/Khac_biet_CSharp_Java.md` khi hỏi lại bằng Java.
- Đã chắc: static và instance, class là reference type, thứ tự bắt `catch`.
- Còn hổng, cần kiểm tra lại trong lab: truyền tham số (sửa object và gán lại reference), copy struct,
  `override` và `new`, interface và abstract class, `Dictionary` và nullable (`??` trên `int`).
- Ôn đầu khối B (07/12): đã chắc truyền tham số (sửa object / gán lại, `ref`), box rồi unbox struct. Còn quên: biến bị lambda
  capture dời lên heap (closure — A.2), reified generics và type erasure (A.5) → hỏi lại ở bài kiểm tra cuối ngày.
- B.4 (07/12): nhận ra 2 biến chung 1 object nhưng chưa tự nghĩ ra defensive copy — định sửa bằng `readonly` (khóa biến,
  không khóa object). Đọc code thì hiểu A.1, **vận dụng vào thiết kế** còn yếu → hỏi lại ở bài kiểm tra cuối ngày.
  Lúc tóm tắt vẫn quên vì sao trả `IReadOnlyList<T>` chưa đủ (ép kiểu về `List<T>`) → hỏi lại cuối ngày.
- B.5 (07/12): chưa biết `record` trước đó (đã dùng trong EShopMicroservices mà không để ý) → đã giải thích từ đầu.
- C.1 (08/12): đoán `a.Sound()` (virtual, biến khai báo `Animal`, object `Dog`) ra bản của `Animal` — dù B.1 đã gặp `o1.Equals`;
  chưa nói được chọn method dựa vào gì. Sau khi giải thích MethodTable / slot thì nắm được, tự hỏi thêm parent pointer,
  `virtual` có bắt buộc override không, override method không virtual, MethodDesc / loader heap → hỏi lại câu kiểu (2), (4) ở bài kiểm tra cuối ngày.
  Không biết gọi method không virtual trên null thì sao (`callvirt` kiểm tra null). Tóm tắt C.1 còn sai: nói **compiler** dựng
  MethodTable (đúng: CLR dựng lúc nạp class, compiler chỉ ghi metadata), "tra slot tới class dùng `new`" (đúng: class thật của
  object; method `new` không vào slot) → hỏi lại ai dựng MethodTable, lúc nào ở bài kiểm tra cuối ngày.
- C.2 (08/12): tưởng `new virtual` ghi mới slot cũ, "cắt liên hệ" với `A` → đoán `a.F()` ra `A` (đúng: `B` — slot cũ vẫn còn,
  giữ `B.F`); vẫn nghĩ lúc chạy quay lại method của `A` (C.1: không leo chuỗi cha). (2) đúng kết quả nhưng chỉ nói "do override",
  chưa chỉ ra slot nào → hỏi lại câu hai slot cùng tên ở bài kiểm tra cuối ngày.
  Hỏi thêm: tưởng MethodTable chỉ quản lý method kế thừa; hỏi lại MethodDesc có nằm trong MethodTable (đã hỏi ở C.1 câu 9);
  tóm tắt vtable thiếu nửa compile (kiểu khai báo chọn số slot) → hỏi lại ở bài kiểm tra cuối ngày.
  Câu `Validate` (thư viện lên 2.0): tưởng trùng tên thiếu `override` là **lỗi** (đúng: cảnh báo CS0114, đã gặp ở C.1), không nói
  output; câu "tự override" đúng output nhưng chưa nói vì sao là bug (fragile base class) → hỏi lại ở bài kiểm tra cuối ngày.
  Câu `sealed` (`Money` / `TaggedMoney` trong `HashSet`): cần gợi ý mới áp dụng được quy tắc slot; tưởng `override` thì hết virtual
  (`Money.GetHashCode` "không virtual"); `False` và lỗ hổng đúng hướng, cách chặn chỉ nghĩ tới khóa `GetHashCode` (thiếu `Equals`,
  chưa nghĩ tới `sealed class`). Hỏi lại `A a = new C(); a.F()` (tưởng ra `A` hoặc `C`, đúng: `B`) → còn lẫn slot cũ / slot mới,
  hỏi lại ở bài kiểm tra cuối ngày.
  Câu devirtualization (`AreaOf` / `AreaOfCircle` / `AreaOfSquare`): không trả lời được — chưa nghĩ tới "JIT dịch một lần cho mọi
  object về sau, kể cả lớp con viết sau"; tự hỏi thêm `AreaOf(new Square(2))` thì hiểu `sealed` chỉ giúp ở chỗ kiểu khai báo
  → hỏi lại ở bài kiểm tra cuối ngày.
  Câu `abstract`: đúng ý slot không có code → cấm `new`; trả lời "bắt buộc lớp con override" nhưng chưa nói được `abstract override`
  để làm gì (bỏ code mặc định của `Object.ToString`).
  Tóm tắt C.2 còn sai — **lặp lại 2 lỗi tóm tắt C.1**: nói **compiler** đăng ký slot vào vtable (đúng: CLR dựng MethodTable lúc
  nạp class), "`new` tạo thêm slot" (chỉ `new virtual`; `new` thường không có slot). Tra slot chỉ nói nửa runtime, thiếu "kiểu khai
  báo chọn số slot"; lý do mặc định không virtual chưa tách 2 vế (cha chủ động `virtual`, con chủ động `override`); `sealed` chỉ
  nói khóa override, thiếu `sealed class` (giữ bất biến, devirtualization) → hỏi lại cả 4 ý ở bài kiểm tra cuối ngày.
- C.3 (08/12): câu `Keeper` / `SeniorKeeper` đúng cả 2 output, đúng ý overload chọn lúc compile; chưa nói chọn theo **kiểu khai báo
  của đối số** (object thật của đối số bị bỏ qua). Nói slot `Feed(Dog)` của lớp con "gọi từ `Keeper`" (đúng: slot chép từ cha,
  trỏ thẳng code cha) — lặp lại hình dung "leo chuỗi cha" của C.1 / C.2 → hỏi lại ở bài kiểm tra cuối ngày.
  Câu 2 (lớp con thêm `Feed(object)`): đúng output, giải thích "kiểu khai báo `SeniorKeeper` nên chọn `SeniorKeeper.Feed`" nhưng
  chưa nói vì sao `Feed(Dog)` sát hơn lại thua (tầng lớp con xét trước). Hỏi thêm thì tưởng `override` là tầng "xét sau" (đúng:
  thuộc tầng lớp cha khai báo `virtual` gốc) → hỏi lại ở bài kiểm tra cuối ngày.
  Câu 3 (chép đè `Lib.dll` v2, không build lại app): đúng cả 2 output; chưa nói rõ lựa chọn overload ghi ở `App.dll` (bên gọi),
  nói "compile chưa có code mới" (đúng: runtime có nạp v2 nhưng không chọn lại overload, chỉ tìm đúng chữ ký đã ghi).
  Tóm tắt C.3 còn sai: overload chọn theo "class của object" receiver (đúng: **kiểu khai báo** của receiver + của đối số —
  lặp lỗi lẫn kiểu khai báo / object thật; hỏi lại thì tưởng "kiểu khai báo" chính là class của object đứng trước dấu chấm); override "dựa vào slot" (thiếu: slot chốt lúc compile, object thật của receiver
  chọn code trong slot); vẫn xếp `override` thành tầng "xét sau" dù đã chữa ở câu 2, hỏi lại thì tưởng `override` tính vào tầng lớp con; thư viện thêm overload chỉ nói "không
  ảnh hưởng tới khi build lại" (thiếu: build lại thì âm thầm đổi method) → hỏi lại cả 3 ý ở bài kiểm tra cuối ngày.
  Xem mindmap dispatch (08/12): tưởng EEClass là "prototype" của class, đọc khi `new` object (đúng: phần cold của bản mô tả
  kiểu — field, danh sách MethodDesc — cho JIT / reflection / type loader; `new` chỉ đọc MethodTable, không copy bản mẫu nào)
  → hỏi lại MethodTable / EEClass / MethodDesc ai dùng lúc nào ở bài kiểm tra cuối ngày.
- C.4 (08/12): chưa biết **static constructor** (hỏi `static Base()` và `public Base()` có phải 2 constructor) → đã giải thích,
  ghi vào 0.1 (mục *Static constructor và instance constructor*). Chưa biết constructor lớp con tự gọi `: base()`.
  Câu 8 dòng log: chỉ ghi 4/8 dòng — tưởng field initializer không chạy (hỏi "vì sao field cũng chạy": chưa biết field
  initializer là code compiler chép vào đầu constructor, trước `base()`); xếp static `Base` trước static `Derived` (đúng: con
  trước cha); lần 2 vẫn ghi `Derived: static ctor` dù tự nói static chỉ chạy 1 lần, thiếu `Base: ctor`; không trả lời câu
  "vì sao `Derived: field` ở vị trí đó" → hỏi lại thứ tự field initializer / `base()` / thân constructor ở bài kiểm tra cuối ngày.
  Hỏi thêm thì tưởng xong static `Derived` là "gọi `base()`" (static nối chuỗi như instance; đúng: static constructor không gọi
  static của cha, CS0514) và static ctor chạy trước static field initializer → hỏi lại 2 giai đoạn static / instance ở bài kiểm tra cuối ngày.
  Câu chốt (`_ = Derived.Tag` rồi `new Derived(5)` với `: this()`): không tự trả lời, nhờ Claude giải; chưa biết `: this(...)`
  là gì, hỏi lại tự viết constructor thì mất default constructor. Tóm tắt C.4 do Claude viết, chưa tự tóm tắt
  → hỏi lại cả câu chốt (static từng class, `: this()` không có field initializer) ở bài kiểm tra cuối ngày.
  Hỏi thêm object initializer `{ ... }` chạy lúc nào (sau toàn bộ constructor) → ghi vào C.4 mục 5 theo ý tôi.
- C.5 (08/12): câu `Base()` gọi `Describe()`: đúng thứ tự, chọn đúng `Derived.Describe`, nhưng đoán `prefix` rỗng (đúng
  `Hello`: field initializer trước `base()` — vừa học ở C.4); không giải thích được vì sao chạy bản `Derived` (type pointer ghi
  lúc cấp bộ nhớ) và vì sao `name` còn `null` (thân `Derived` chưa chạy). Chọn không đi sâu (bỏ vòng "cách chặn"); tóm tắt
  "tránh gọi virtual trong constructor" thiếu vì sao → hỏi lại cả 2 ý ở bài kiểm tra cuối ngày.
- Giữa C.6 (08/12), hỏi lại C.1 — **vẫn lẫn kiểu khai báo / object thật** (lặp lỗi C.1, C.3): hỏi `var d = new Derived` thì `d`
  là kiểu cha?; tưởng `this` trong `Introduce` (method của `Animal`) "là `d` nên là `Dog`" (đúng: cùng object, nhưng `this` là
  biến khác, khai báo `Animal`); tưởng `d.Name()` / `a.Name()` (không virtual) tra MethodTable `Dog` / `Animal` (đúng: không tra
  MethodTable nào, gọi thẳng; MethodTable tra qua object, biến không có MethodTable) → hỏi lại cả 3 ở bài kiểm tra cuối ngày.
  Chê trả lời nhiều đoạn code / bảng quá, không theo được → giải thích bằng lời, tối đa 1 đoạn code nhỏ, ít bảng.
- C.6 (08/12): đúng (2) `checked` → `OverflowException`, (6) `(Cat)x` → `InvalidCastException`, (7) `is Dog dog`. Sai: (1) tưởng
  `(int)` long tràn thì ra `max` (đúng: âm thầm ra `-2147483648`); (3) tưởng `(int)3.99` làm tròn ra `4` (đúng: cắt → `3`);
  (4) tưởng `(long)box` (hộp `int`) ra `42` (đúng: `InvalidCastException` — lặp lại A.4); (5) tưởng `as` sai kiểu ném lỗi
  (đúng: `null`). Không trả lời câu CS0266 và `as` / `(Cat)` → đã ra câu chốt.
  Câu chốt (`long small = 5; int h = small;` và `x as Dog` rồi `d.Bark()`): không trả lời được cả 2 ý, kể cả sau gợi ý; cần giải
  thích 2 lần (lần 2 từ đầu: hộp to / hộp nhỏ, chuông báo cháy). Chưa tự nối "compile chỉ thấy kiểu khai báo" (C.3) sang ép số;
  chưa tự ghép `as` → `null` với gọi method trên `null` (C.1) → hỏi lại cả 2 ở bài kiểm tra cuối ngày.
  Tóm tắt C.6 do Claude viết, chưa tự tóm tắt.
- D.1 (09/12): câu default interface method (`IShape.Describe` có thân, `Circle` không viết `Describe`): (1) `s.Describe()` không
  trả lời; (2) `c.Describe()` đoán `Area = 12.56` "vì `this` là `Circle`" (đúng: CS1061 — method có thân trong interface không
  chép xuống class) → **lại lẫn kiểu khai báo / object thật** (lặp C.1, C.3, giữa C.6), tưởng `this` trong method của interface
  khai báo `Circle`; (3) đúng interface không có field nhưng lý do cũ "interface chỉ có chữ ký" (đúng: không có phần bộ nhớ trong
  object), bỏ trống vế abstract class → hỏi lại cả 3 ở bài kiểm tra cuối ngày.
  Hỏi thêm: interface nằm ở MethodTable hay chung với MethodDesc (đáp: MethodTable riêng, class giữ danh sách interface + bảng tra);
  `Area()` trong `Describe` có `this` không. Tự tóm tắt `this`: gọi là "default param" (đúng: tham số ẩn); "runtime ghép `this`
  theo object thật" (đúng: bên gọi copy reference vào `this`; runtime chỉ chọn code chạy; kiểu của `this` chốt lúc compile)
  → hỏi lại ở bài kiểm tra cuối ngày.
  Câu 2 (`Exporter` / `Invoice : Entity`): (a) đúng chỉ kế thừa một class; (b) đề xuất viết thêm một abstract class
  (không giải quyết: `Invoice` vẫn vướng một class), không biết mang field / constructor / `Run()` sang interface, không trả lời
  `inv.Run()` (CS1061 — lại bẫy câu 1); (c) đúng build lại thì lỗi, không biết cách thêm không vỡ (`virtual` có thân mặc định)
  → hỏi lại (b), (c) ở bài kiểm tra cuối ngày. Hỏi code theo hướng "thêm một class" → đã giải thích interface + abstract base.
  Hỏi thêm class có method trùng tên method có thân của interface: đoán `s.C()` ra bản interface, `c.C()` ra bản class (lẫn với
  `new` giữa 2 class; đúng: cả hai `Circle.C`); tự nói đúng compile chốt `IShape.C` / `Circle.C`; tự nhận ra `s.C()` không sang
  MethodTable `IShape` nhưng tả là "tìm C" lúc chạy (đúng: tra bảng đã ghép lúc nạp class) → hỏi lại ở bài kiểm tra cuối ngày.
  Tự tóm tắt D.1 (tick): ý field / cây kế thừa đúng nhưng **thiếu "kế thừa 1 class, cài nhiều interface"**; ý method có thân
  **trộn 2 câu**: gọi được qua biến nào (compile, kiểu khai báo) và code mặc định chạy khi nào (runtime, bảng tra không có
  dòng) — ví dụ ép `((IShape)s)` với `s` đã khai báo `IShape` (thừa), dùng chữ "override" cho việc cài interface; ý chọn khi nào
  xếp "danh sách hành vi chung" vào abstract class (đúng: interface), thiếu class đã có lớp cha và cách kết hợp → hỏi lại cả 3
  ở bài kiểm tra cuối ngày.
  Sau tick, tự hỏi "cần chung dữ liệu + hành vi sao không dùng lớp cha concrete" → đã giải thích (Meyers Item 33, Template
  Method, thân giả dời lỗi sang lúc chạy), ghi ở D.1.2 mục 4.
- D.2 (09/12): câu `class D : B, C` (giả định) + diamond interface: (a) "2 ô `x`" đúng một nửa (chưa thấy `d.x` mơ hồ / 1 ô thì
  vị trí không cố định), "`Hello` chạy bản `B` vì chiếm slot trước" sai (hai cha cùng ghi đè một slot → mơ hồ), chưa nối được
  vì sao cấm với vị trí field / số slot cố định; (b) đoán compile được, in `A` "vì đăng ký `IA` trước nên tra MethodTable `IA`
  trước" (đúng: CS8705, chọn bản cụ thể nhất theo cây kế thừa) → **đoán theo luật "đứng trước thì thắng" cả 2 câu** → hỏi lại
  ở bài kiểm tra cuối ngày.
  Câu 2 (`Robot : IWalker, ISwimmer` cùng `Move` mặc định): (a) đúng `Walk` / `Swim` / CS1061 nhưng không giải thích (vì sao không
  CS8705, bảng tra); (b) thêm `public Move`, (c) explicit implementation: nhờ Claude giải luôn, chưa tự trả lời → hỏi lại (b),
  (c) ở bài kiểm tra cuối ngày.
  Tóm tắt D.2 do Claude viết, chưa tự tóm tắt.
- D.3 (09/12): câu `Bag` / `CountingBag`: (a) đúng `6`, nói đúng `Add` trong `Bag.AddRange` chạy `CountingBag.Add` nhưng tả
  "`this` ở đây là `CountingBag`" (đúng: object `CountingBag`, `this` khai báo `Bag`); hỏi lại "`var bag` khai báo `Bag` à" rồi
  "`this` trong `Bag.AddRange` khai báo `Bag` là sao" → **chưa thấy `this` là tham số ẩn kiểu lớp cha** (giải thích bằng
  `AddRange(Bag @this, …)`, truyền như `Dog` vào `Feed(Animal)`) → hỏi lại ở bài kiểm tra cuối ngày. (b) đoán `3` (đúng: `0`,
  hình dung theo bản 1.0); (c) không biết composition → hỏi lại (b), (c). Chưa tự tóm tắt D.3, chưa tick.
- Đi từng ý `Knowledge/Khac_biet_CSharp_Java.md` (09/12, đọc cả file thấy quá nhiều ý): ý 1 đúng (`Animal a = new Dog()` → `Gâu`,
  tách được kiểu khai báo / object thật); ý 2 đúng (trùng chữ ký là tự override → không che được như `new`).
  Ý 3: tự đoán trước "`==` với object giống C#" (quên C# cho `string` / `record` định nghĩa lại `==`, Java không); đoán
  `"hi" == "hi"` ra `false` (đúng: `true` — hai literal cùng trỏ một object trong string pool) → hỏi lại ở bài kiểm tra cuối ngày.
  Hỏi thêm các pool (string pool, cache wrapper -128..127, constant pool khác hẳn). Tưởng `Integer a = 127, b = 127; a.equals(b)`
  ra `false` "vì khác type" (đúng: `true` — cả hai đã bọc thành `Integer`; `false` thật khi `Long` / `Integer`, vd
  `Map<Long, …>.get(5)`) → hỏi lại ở bài kiểm tra cuối ngày.
  Ý 4 đúng cả 2: `move(Point q)` sửa `q.x` rồi gán `q` mới → in `5`; không có `ref` thì trả object mới về, gán `p = move(p)`.
  Ý 5: `list.remove(1)` đúng `[10, 30]` nhưng không nói vì sao chọn `remove(int)` (pha 1 không boxing — C.3);
  `int n = stock.get("apple")` nói "exception vì không có key" (phản xạ `KeyNotFoundException` của C#; đúng: `get` trả `null`,
  NPE ở bước unbox — `Integer n = …` thì in `null`) → hỏi lại cả 2 ý ở bài kiểm tra cuối ngày.

## Vòng hỏi–đáp (thay cho mục "Cách học" trong plan)

1. Claude hỏi một câu: đoán output hoặc "vì sao…". **Chỉ tập trung Java** (chốt 09/12, thay quyết định "chỉ C#" ngày 07/12):
   không hỏi câu C#; C# khác ở điểm quan trọng thì nhắc tối đa 1 dòng.
2. Tôi trả lời theo hiểu biết, không tra cứu.
3. Claude chữa, giải thích, rồi **DỪNG** chờ tôi hỏi thêm. KHÔNG ra câu tiếp trong cùng tin nhắn.
4. Tôi OK đi tiếp → Claude **ghi kiến thức vừa học vào file note trước**, sau đó mới ra câu tiếp.
5. Hết mục: tôi tự tóm tắt 2–3 câu → tick ✅ trong plan. Hết khối: làm lab tương ứng.
   Plan 7 ngày Java chưa có → lab và API chưa biết ghi vào mục **Lab hoãn** / **API gom** cuối `Plan/oop_learning_plan.md`.

Chế độ tutor: gợi ý trước, lời giải sau. Không làm lab hộ trừ khi tôi bảo.

Câu hỏi "sửa thế nào" (chốt 07/12): Ngày 1 hỏi **cơ chế**, không hỏi API.
- Chỉ đòi **hướng làm bằng lời** (vd "copy list khi nhận vào, không trả list nội bộ ra"), không đòi code hay tên API.
- Câu cần API / syntax tôi có thể chưa biết → ghi sẵn trong đề.

## Nhịp học (chốt 06/12, để kịp lịch 7 ngày)

- **Đi sâu** (nhiều vòng hỏi–đáp): A.1–A.4, A.6, B.2, C.1–C.3, C.5, D.1, E.3 — chỗ còn hổng + nền cho các ngày sau.
- **Đi nhanh** (còn lại): 1 câu hỏi; trả lời đúng → note ngắn, sang mục kế. Sai/mơ hồ mới đào thêm.
- Chủ đề lan ra ngoài (vùng nhớ OS, bytecode chi tiết…): ghi lại, gom cuối khối, chỉ đào khi tôi muốn.

## Ghi chú — `Knowledge/`

- **Mỗi mục một file**, mỗi khối một thư mục: `0_Nen_mong_OOP/0.1_Class_va_object.md`, `A_Type_system_bo_nho/A.1_….md`…
  Tên không dấu, nối bằng `_`. Đầu file: `# <mã mục> <tên>` rồi dòng `Liên quan: [[oop_learning_plan]] · Trước: [[…]] · Sau: [[…]]`.
- Mỗi mục mở đầu bằng **đoạn code ví dụ** đã hỏi + bảng **Câu hỏi → Đáp** ngắn, rồi mới tới phần giải thích (để đọc lại có context).
- Chỉ ghi ý chính: định nghĩa ngắn, cơ chế, cạm bẫy. Không chép lại hội thoại.
- **Mỗi ý một dòng** (chốt 08/12): không viết liền nhiều ý trong một đoạn / một bullet, không ngắt dòng cứng giữa câu.
  Ý phụ → bullet con; đoạn tóm tắt `>` đầu note viết dạng bullet; ô bảng có nhiều ý → tách bằng `<br>`.
- **Đầu mục `##` đánh số** `## 1. …`, `## 2. …` theo thứ tự trong file (chốt 08/12); `###` không đánh số.
  Link tới mục `##` ghi cả số (`[[0.1_Class_va_object#11. Bản đồ vùng nhớ]]`) → thêm / bớt mục `##` thì đánh lại số và sửa link trỏ tới.
- Code Java (chốt 09/12), cả trong câu hỏi lẫn note: `class Lab { void main() { … } }` ở trên (JDK 25: `main` không cần
  `static`, không cần `String[] args`), các `class` / `interface` / `record` khác khai báo **top-level** ở dưới, `import` ở đầu
  khi cần, in bằng `System.out.println` → lưu `Lab.java`, chạy `java Lab.java`. Trừ code "compiler sinh ra (ý tưởng)".
  - KHÔNG dùng file nguồn gọn (`void main()` trần ở cấp cao nhất): class viết dưới đó thành class lồng của class ẩn `Lab`
    → `javap` ra `Lab$X`, javac báo `Lab.Cat cannot be converted to Lab.Dog`, static factory `new X()` lỗi (đã chạy thử
    JDK 25.0.5, 09/12).
  - Code trong note phải compile / chạy thử được bằng JDK trước khi ghi (JDK 25 zip ở scratchpad nếu máy chưa cài).
- Lỗi compile ghi **đúng câu báo của javac** (tiếng Anh, vd `error: incompatible types: possible lossy conversion from long to int`);
  javac không có mã lỗi kiểu `CS…`. Lỗi lúc chạy ghi tên exception (`ClassCastException`, `NullPointerException`…).
- Runtime nói theo **HotSpot** (JVM của OpenJDK): object header (mark word + klass pointer), `Klass` trong Metaspace (vtable,
  itable), `Method*`, interpreter + JIT (C1, C2). Khái niệm CLR (MethodTable, loader heap…) chỉ nhắc 1 dòng khi so sánh.
- Kiến thức lan ra mà tôi muốn giữ → **file con** `<mã mục>.<n>_…` (vd `A.1.1_…`, `A.6.1_…`), dòng `Liên quan` ghi `Tách từ: [[…]]`;
  thêm dòng con thụt vào dưới mục đó trong plan.
- **Bytecode không để trong note chính** (chốt 07/12 cho IL, giữ cho Java): note chính chỉ giải thích bằng lời + 1 dòng link.
  Tên lệnh (`invokevirtual` / `invokespecial`, `if_acmpeq`, `checkcast`…), cờ class file (`ACC_…`), "javac ghi gì vào `.class`"
  đều để ở file bytecode. Note chính chỉ nói **hành vi / cơ chế** bằng lời (vd "gọi method trên biến null → NullPointerException")
  + link sang file bytecode. File bytecode: `<mã mục>.<n>_Bytecode_…` trong thư mục riêng `Knowledge/Bytecode/` (cùng cấp các thư
  mục khối), đọc bằng `javap -c -p`, mỗi lệnh một dòng trong bảng `Lệnh | Stack sau lệnh | Ghi chú` (giá trị cụ thể, đỉnh stack
  bên phải). Quy ước đọc bytecode: [[0.0.1_Doc_bytecode_may_stack]]. Plan: dòng con không checkbox, ghi "(đọc thêm)".

## Sơ đồ — `Mindmap/`

- Sơ đồ Excalidraw để ở `OOP/Mindmap/` (`<mã>_<tên>_mindmap.excalidraw.md`); vẽ lại / sửa thì ghi đè đúng file trong đó,
  không tạo file ở `OOP/`.
- Trước khi ghi đè sơ đồ: nhờ tôi **đóng tab sơ đồ đó trong Obsidian** (09/12: plugin Excalidraw đang mở file đã trộn bản
  trong bộ nhớ vào file vừa ghi → lẫn cũ / mới). Ghi xong kiểm tra mọi element còn `version` 1 rồi mới báo mở lại.
- Chỉ vẽ **sơ đồ** (chốt 09/12): cấu trúc bộ nhớ (biến → object → Klass / vtable → code) và luồng xử lý (javac → JVM),
  gộp chung một hình; không chép lại lý thuyết thành các hộp chữ.
