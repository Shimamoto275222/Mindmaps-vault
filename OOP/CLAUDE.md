# OOP — học chuyên sâu theo hỏi–đáp

Ngày 1 của `C#/Plan/csharp_in_depth_7_day_practice_plan.md`. Danh sách mục và tiến độ (checkbox): `Plan/oop_learning_plan.md`.

## Người học

- Đã khá chắc OOP, muốn đi sâu vào cơ chế runtime. Không giảng lại phần cơ bản.
- Đã chắc: static và instance, class là reference type, thứ tự bắt `catch`.
- Còn hổng, cần kiểm tra lại trong lab: truyền tham số (sửa object và gán lại reference), copy struct,
  `override` và `new`, interface và abstract class, `Dictionary` và nullable (`??` trên `int`).
- Ôn đầu khối B (07/12): đã chắc truyền tham số (sửa object / gán lại, `ref`), box rồi unbox struct. Còn quên: biến bị lambda
  capture dời lên heap (closure — A.2), reified generics và type erasure (A.5) → hỏi lại ở bài kiểm tra cuối ngày.

## Vòng hỏi–đáp (thay cho mục "Cách học" trong plan)

1. Claude hỏi một câu: đoán output hoặc "vì sao…". **Chỉ tập trung C#** (chốt 07/12): không hỏi câu Java, không làm bảng /
   mục so sánh Java; Java khác ở điểm quan trọng thì nhắc tối đa 1 dòng.
2. Tôi trả lời theo hiểu biết, không tra cứu.
3. Claude chữa, giải thích, rồi **DỪNG** chờ tôi hỏi thêm. KHÔNG ra câu tiếp trong cùng tin nhắn.
4. Tôi OK đi tiếp → Claude **ghi kiến thức vừa học vào file note trước**, sau đó mới ra câu tiếp.
5. Hết mục: tôi tự tóm tắt 2–3 câu → tick ✅ trong plan. Hết khối: làm lab tương ứng trong plan C#.

Chế độ tutor: gợi ý trước, lời giải sau. Không làm lab hộ trừ khi tôi bảo.

## Nhịp học (chốt 06/12, để kịp lịch 7 ngày)

- **Đi sâu** (nhiều vòng hỏi–đáp): A.1–A.4, A.6, B.2, C.1–C.3, C.5, D.1, E.3 — chỗ còn hổng + nền cho các ngày sau.
- **Đi nhanh** (còn lại): 1 câu hỏi; trả lời đúng → note ngắn, sang mục kế. Sai/mơ hồ mới đào thêm.
- Chủ đề lan ra ngoài (vùng nhớ OS, IL chi tiết…): ghi lại, gom cuối khối, chỉ đào khi tôi muốn.

## Ghi chú — `Knowledge/`

- **Mỗi mục một file**, mỗi khối một thư mục: `0_Nen_mong_OOP/0.1_Class_va_object.md`, `A_Type_system_bo_nho/A.1_….md`…
  Tên không dấu, nối bằng `_`. Đầu file: `# <mã mục> <tên>` rồi dòng `Liên quan: [[oop_learning_plan]] · Trước: [[…]] · Sau: [[…]]`.
- Mỗi mục mở đầu bằng **đoạn code ví dụ** đã hỏi + bảng **Câu hỏi → Đáp** ngắn, rồi mới tới phần giải thích (để đọc lại có context).
- Chỉ ghi ý chính: định nghĩa ngắn, cơ chế, cạm bẫy. Không chép lại hội thoại.
- Kiến thức lan ra mà tôi muốn giữ → **file con** `<mã mục>.<n>_…` (vd `A.1.1_…`, `A.6.1_…`), dòng `Liên quan` ghi `Tách từ: [[…]]`;
  thêm dòng con thụt vào dưới mục đó trong plan.
