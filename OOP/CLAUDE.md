# OOP — học chuyên sâu theo hỏi–đáp

Ngày 1 của `C#/Plan/csharp_in_depth_7_day_practice_plan.md`. Danh sách mục và tiến độ (checkbox): `Plan/oop_learning_plan.md`.

## Người học

- Đã khá chắc OOP, muốn đi sâu vào cơ chế runtime. Không giảng lại phần cơ bản.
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

## Vòng hỏi–đáp (thay cho mục "Cách học" trong plan)

1. Claude hỏi một câu: đoán output hoặc "vì sao…". **Chỉ tập trung C#** (chốt 07/12): không hỏi câu Java, không làm bảng /
   mục so sánh Java; Java khác ở điểm quan trọng thì nhắc tối đa 1 dòng.
2. Tôi trả lời theo hiểu biết, không tra cứu.
3. Claude chữa, giải thích, rồi **DỪNG** chờ tôi hỏi thêm. KHÔNG ra câu tiếp trong cùng tin nhắn.
4. Tôi OK đi tiếp → Claude **ghi kiến thức vừa học vào file note trước**, sau đó mới ra câu tiếp.
5. Hết mục: tôi tự tóm tắt 2–3 câu → tick ✅ trong plan. Hết khối: làm lab tương ứng trong plan C#.
   Lab hoãn thì ghi vào mục **Lab hoãn từ Ngày 1** ở Ngày 2 trong plan C# (khối B hoãn 07/12, khối C hoãn 08/12).

Chế độ tutor: gợi ý trước, lời giải sau. Không làm lab hộ trừ khi tôi bảo.

Câu hỏi "sửa thế nào" (chốt 07/12): Ngày 1 hỏi **cơ chế**, không hỏi API.
- Chỉ đòi **hướng làm bằng lời** (vd "copy list khi nhận vào, không trả list nội bộ ra"), không đòi code hay tên API.
- Câu cần API / syntax tôi có thể chưa biết → ghi sẵn trong đề.
- API tôi chưa biết → thêm vào mục **API gom từ Ngày 1** ở Ngày 2 trong plan C#.

## Nhịp học (chốt 06/12, để kịp lịch 7 ngày)

- **Đi sâu** (nhiều vòng hỏi–đáp): A.1–A.4, A.6, B.2, C.1–C.3, C.5, D.1, E.3 — chỗ còn hổng + nền cho các ngày sau.
- **Đi nhanh** (còn lại): 1 câu hỏi; trả lời đúng → note ngắn, sang mục kế. Sai/mơ hồ mới đào thêm.
- Chủ đề lan ra ngoài (vùng nhớ OS, IL chi tiết…): ghi lại, gom cuối khối, chỉ đào khi tôi muốn.

## Ghi chú — `Knowledge/`

- **Mỗi mục một file**, mỗi khối một thư mục: `0_Nen_mong_OOP/0.1_Class_va_object.md`, `A_Type_system_bo_nho/A.1_….md`…
  Tên không dấu, nối bằng `_`. Đầu file: `# <mã mục> <tên>` rồi dòng `Liên quan: [[oop_learning_plan]] · Trước: [[…]] · Sau: [[…]]`.
- Mỗi mục mở đầu bằng **đoạn code ví dụ** đã hỏi + bảng **Câu hỏi → Đáp** ngắn, rồi mới tới phần giải thích (để đọc lại có context).
- Chỉ ghi ý chính: định nghĩa ngắn, cơ chế, cạm bẫy. Không chép lại hội thoại.
- **Mỗi ý một dòng** (chốt 08/12): không viết liền nhiều ý trong một đoạn / một bullet, không ngắt dòng cứng giữa câu.
  Ý phụ → bullet con; đoạn tóm tắt `>` đầu note viết dạng bullet; ô bảng có nhiều ý → tách bằng `<br>`.
- **Đầu mục `##` đánh số** `## 1. …`, `## 2. …` theo thứ tự trong file (chốt 08/12); `###` không đánh số.
  Link tới mục `##` ghi cả số (`[[0.1_Class_va_object#11. Bản đồ vùng nhớ]]`) → thêm / bớt mục `##` thì đánh lại số và sửa link trỏ tới.
- Code (cả trong câu hỏi lẫn note): **code chạy ở trên, khai báo `class`/`struct`/`record` ở dưới** (top-level statements phải
  đứng trước, không thì lỗi CS8803) → copy vào `lab.cs` là chạy được. Trừ code "compiler sinh ra (ý tưởng)".
- Kiến thức lan ra mà tôi muốn giữ → **file con** `<mã mục>.<n>_…` (vd `A.1.1_…`, `A.6.1_…`), dòng `Liên quan` ghi `Tách từ: [[…]]`;
  thêm dòng con thụt vào dưới mục đó trong plan.
- **IL không để trong note chính** (chốt 07/12): note chính chỉ giải thích bằng lời + 1 dòng link.
  **Không giải thích sâu về IL trong note chính** (chốt 08/12): tên lệnh (`call`/`callvirt`, `ceq`, `ldelema`…), cờ metadata
  (`newslot`…), "compiler ghi gì vào IL" đều để ở file IL. Note chính chỉ nói **hành vi / cơ chế** bằng lời
  (vd "gọi method trên biến null → NullReferenceException, kể cả method không virtual") + link sang file IL. IL để ở file con
  `<mã mục>.<n>_IL_…` trong thư mục riêng `Knowledge/IL/` (cùng cấp các thư mục khối), mỗi lệnh một dòng trong bảng `Lệnh | Stack sau lệnh | Ghi chú` (giá trị cụ thể, đỉnh stack bên phải).
  Quy ước đọc IL: [[0.0.1_Doc_IL_may_stack]]. Plan: dòng con không checkbox, ghi "(đọc thêm)".
