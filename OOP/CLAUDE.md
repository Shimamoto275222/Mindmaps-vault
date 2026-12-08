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

## Vòng hỏi–đáp (thay cho mục "Cách học" trong plan)

1. Claude hỏi một câu: đoán output hoặc "vì sao…". **Chỉ tập trung C#** (chốt 07/12): không hỏi câu Java, không làm bảng /
   mục so sánh Java; Java khác ở điểm quan trọng thì nhắc tối đa 1 dòng.
2. Tôi trả lời theo hiểu biết, không tra cứu.
3. Claude chữa, giải thích, rồi **DỪNG** chờ tôi hỏi thêm. KHÔNG ra câu tiếp trong cùng tin nhắn.
4. Tôi OK đi tiếp → Claude **ghi kiến thức vừa học vào file note trước**, sau đó mới ra câu tiếp.
5. Hết mục: tôi tự tóm tắt 2–3 câu → tick ✅ trong plan. Hết khối: làm lab tương ứng trong plan C#.
   Lab hoãn thì ghi vào mục **Lab hoãn từ Ngày 1** ở Ngày 2 trong plan C# (khối B hoãn, 07/12).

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
