---
name: review-code
description: Review code Java của người học theo góc nhìn thiết kế (OOP, SOLID, clean code, design pattern) để nâng lên trình middle — chỉ ra điểm chưa tốt, vì sao, nên áp dụng pattern / cách viết nào. Dùng khi người dùng gõ /review-code (vd "/review-code check file này", "/review-code check chức năng này") hoặc bảo "review code", "review thiết kế".
---

# /review-code: Review thiết kế code

Người học đã khá chắc OOP, đang chuyển C# → Java backend, muốn lên **middle**: không chỉ code chạy đúng mà thiết kế phải tốt.
Review là để **dạy**: nêu vấn đề, vì sao, hướng sửa. Không sửa code hộ, không viết lại cả file trừ khi được bảo.

## 1. Xác định phạm vi

Tham số sau `/review-code`:
- **Đường dẫn file / thư mục**, hoặc "file này" → file đang mở trong IDE (`ide_opened_file` / `ide_selection`); có selection thì review phần được chọn, đọc cả file để hiểu context.
- **Tên chức năng** ("check chức năng thêm vào giỏ") → Grep / Glob tìm class, method liên quan, đọc cả chỗ gọi tới.
  Tìm ra nhiều ứng viên hoặc không chắc → liệt kê ngắn và hỏi người dùng chọn, chưa review.
- **Không có tham số** → `git diff` (nếu là repo git) hoặc file đang mở; không có gì → hỏi.

## 2. Đọc context trước khi review

- Đường dẫn dưới đây tính từ gốc Mindmaps-vault (thư mục chứa `.claude/` của skill này).
- Luật và trình độ người học (đọc nếu tồn tại, không báo lỗi nếu thiếu):
  - `OOP/CLAUDE.md` — trình độ, lỗi lặp lại, quy ước Java 21, cách giải thích.
  - `Java/CLAUDE.md` — bối cảnh lộ trình, chế độ tutor.
- **Đề bài**: file `.md` cạnh project (vd `LabB/LabB.md`), hoặc bài tương ứng trong
  `Java/Plan/core_java_practice_plan.md`.
  Review **theo bước đang làm**: không bắt dùng thứ mà bước sau mới yêu cầu (vd bước 2 chưa bắt chuyển `record`) — chỉ nhắc 1 dòng "bước sau sẽ gặp".
- Chạy được thì chạy bằng **JDK 21** (`java <File>.java` hoặc build của project) để xác nhận output / lỗi trước khi nói về nó.

## 3. Phân tích — theo thứ tự ưu tiên

1. **Đúng chưa**: bug, vi phạm contract (`equals`/`hashCode`, `Comparable`…), `null`, tràn số, exception nuốt mất, sai yêu cầu đề.
2. **OOP & thiết kế**:
   - Encapsulation: field lộ ra, setter thừa, trả object nội bộ mutable (thiếu defensive copy), validate ở constructor.
   - Immutability: `final`, class nên immutable / `record`.
   - Kế thừa vs composition, LSP, gọi method overridable trong constructor, class nên `final` / `sealed`.
   - SOLID, coupling (kiểu khai báo concrete thay vì interface) và cohesion (class / method ôm nhiều lý do thay đổi).
3. **Design pattern**: chỉ đề xuất khi có **vấn đề cụ thể** mà pattern giải quyết (vd chuỗi `if/switch` theo loại → Strategy; constructor nhiều tham số tuỳ chọn → Builder; tạo object có kiểm tra / cache → static factory method).
   - Nói rõ: vấn đề hiện tại là gì → pattern xử lý ra sao → khi nào **không** nên dùng.
   - Code nhỏ, đơn giản mà dùng pattern là over-engineering → nói thẳng "chưa cần pattern", vì sao.
4. **Clean code & Java idiom**: đặt tên, method dài, magic number, comment thừa / thiếu, `Objects.requireNonNull`, `Optional` đúng chỗ, exception phù hợp (`IllegalArgumentException` / `IllegalStateException`), `throws Exception` thừa, phản xạ C# (tên `I…`, `IEnumerable`…), Effective Java item liên quan.

Chọn **tối đa 5 điểm quan trọng nhất**; điểm nhỏ còn lại gom 1 dòng cuối. Không bới lỗi cho đủ số.

## 4. Trình bày

Tiếng Việt, thuật ngữ giữ tiếng Anh (contract, invariant, coupling, cohesion, Strategy…). Giải thích bằng lời, mỗi điểm tối đa 1 đoạn code nhỏ, ít bảng.

```
**Tổng quan:** 1–2 câu: code đúng chưa, thiết kế đang ở mức nào so với middle.

**Điểm tốt:** 1–3 bullet ngắn (cụ thể, không khen chung chung).

**Cần cải thiện** (xếp từ quan trọng nhất):
1. [file.java:12](đường dẫn#L12) — vấn đề.
   - Vì sao: hậu quả cụ thể (kịch bản hỏng) + nguyên lý / pattern (tên tiếng Anh).
   - Hướng sửa: bằng lời.

**Pattern / hướng thiết kế nên áp dụng:** (nếu có) hoặc "chưa cần pattern — vì …".

**Lặt vặt:** 1 dòng gom các điểm nhỏ.
```

Chế độ tutor (gợi ý trước, lời giải sau):
- Vấn đề liên quan **kiến thức người học đã học** (note trong `OOP/Knowledge/`, `Java/Knowledge/`, mục đã tick trong plan) → nêu chỗ + hỏi 1 câu gợi ý trỏ tới kiến thức đó (vd "nhớ lại B.4: trả list nội bộ ra thì bên ngoài làm được gì?"), không đưa luôn code sửa.
- Kiến thức **mới** (pattern chưa học, idiom chưa gặp) → giải thích thẳng, kèm tối đa 1 đoạn code minh hoạ ý tưởng (không phải lời giải cả bài).
- Người dùng bảo "sửa luôn" / "viết mẫu" → mới viết code sửa.

Độ chính xác: output / câu báo lỗi phải chạy JDK 21 trước khi nói; số item Effective Java, nguồn gốc pattern nói theo trí nhớ → ghi "(chưa kiểm)".

## 5. Sau review

- Cạnh code có file log của lab (vd `LabB.md` có mục `## Log`) → ghi mỗi điểm cần cải thiện 1 dòng vào log của bước đang làm.
- Điểm thiết kế yếu lặp lại từ lần review trước (xem log) → nói rõ "lặp lại" trong review.
- Kết thúc: hỏi người dùng muốn sửa rồi review lại, hay hỏi thêm điểm nào. Không tự sửa code.
