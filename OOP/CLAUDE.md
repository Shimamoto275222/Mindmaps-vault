# OOP — học chuyên sâu theo hỏi–đáp

Học OOP bằng **Java 21** (chốt 09/12: chuyển hẳn từ C#; bản C# lưu ở `D:\Doc\Temp\2026-12-09\OOP_CSharp_backup\`; 10/12: JDK 25 → Java 21).
Danh sách mục và tiến độ (checkbox): `Plan/oop_learning_plan.md`.

## Người học

- Đã khá chắc OOP, muốn đi sâu vào cơ chế runtime. Không giảng lại phần cơ bản.
- Học bằng C# 06–09/12 (khối 0 → D.3) rồi chuyển hẳn sang Java; khái niệm đã học vẫn dùng.
- Đã chắc: static và instance, class là reference type, truyền tham số (sửa object / gán lại reference), thứ tự bắt `catch`.
- Lỗi lặp lại nhiều nhất: lẫn **kiểu khai báo** và **object thật**, nhất là `this` (tham số ẩn, khai báo kiểu của class chứa method).
- Giải thích bằng lời, tối đa 1 đoạn code nhỏ, ít bảng (chốt 08/12: nhiều code / bảng quá thì không theo được).
- Thuật ngữ kỹ thuật / thiết kế giữ **tiếng Anh**, giải thích bằng tiếng Việt (chốt 10/12: "lời hứa", "hành vi", "code dùng" khó hiểu):
  contract, behavior, precondition, postcondition, invariant, client code, implementation detail, self-use, subtype / supertype, is-a…
  - Từ tiếng Việt đã quen trong note giữ nguyên: lớp cha / lớp con, kiểu khai báo / object thật.
- Độ chính xác (chốt 10/12, sau lỗi "D của SOLID ở phần DI" — đúng là DIP):
  - câu nối / câu tóm tắt trong chat phải đúng thuật ngữ như phần giải thích chính, không viết tắt gộp khái niệm;
  - code, output, câu báo lỗi → chạy JDK trước khi nói;
  - tên gọi, nguồn gốc, năm nói theo trí nhớ → ghi "(chưa kiểm)" trong chat, kiểm bằng nguồn trước khi ghi vào note.
- Hỏi concept lúc học (chốt 10/12): trả lời **nguyên lý chung**, ví dụ Java; KHÔNG soi codebase BE (DAS) — khung 5 phần của rule hỏi concept bỏ phần "ở codebase", trừ khi tôi hỏi về codebase.
- Chỗ làm sai (đoán sai, hiểu nhầm) ghi thẳng vào mục **Điểm yếu đang theo dõi** của `D:\Coding\Knowledge\Test-vault\progress.md`
  (chốt 15/12: bỏ Nhật ký học trong plan, plan chỉ giữ danh sách mục):
  - mẫu dòng `- [category-id] <khái niệm cụ thể>: <mô tả lỗi ngắn> (sai N lần, gần nhất YYYY-MM-DD)`, category-id lấy ở `categories.json` của Test-vault;
  - khái niệm đã có dòng → tăng N, cập nhật ngày, không thêm dòng mới;
  - chỗ chỉ thiếu / chưa nói được vì sao / chưa tóm tắt thì không ghi; không ghi vào file này.

## Vòng hỏi–đáp (thay cho mục "Cách học" trong plan)

1. Claude hỏi một câu: đoán output hoặc "vì sao…". **Chỉ tập trung Java** (chốt 09/12, thay quyết định "chỉ C#" ngày 07/12):
   không hỏi câu C#, không so sánh với C# (chốt 11/12, thay "nhắc tối đa 1 dòng").
2. Tôi trả lời theo hiểu biết, không tra cứu.
3. Claude chữa, giải thích, rồi **DỪNG** chờ tôi hỏi thêm. KHÔNG ra câu tiếp trong cùng tin nhắn.
4. Tôi OK đi tiếp → Claude **ghi kiến thức vừa học vào file note trước**, sau đó mới ra câu tiếp.
5. Hết mục: tôi tự tóm tắt 2–3 câu → tick ✅ trong plan. Hết khối: làm lab tương ứng.
   Lab và API chưa biết ghi thẳng vào mục **Lab hoãn từ Ngày 1–3** / **API gom từ Ngày 1–3** ở Ngày 4 của
   `Java/Plan/core_java_practice_plan.md`.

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
  - **Mỗi file một mảng kiến thức** (chốt 15/12): mục học ra mảng khác (vd lambda capture trong A.2, ép kiểu số trong C.6) → tách file con, không dồn vào file mục.
  - Note **không nhắc / so sánh C#** (chốt 15/12, đã dọn cả `Knowledge/`): không câu "C#: …", không khái niệm riêng của C# (`ref` / `out`, struct, property, `new` che method…) làm khung giải thích.
- Mỗi mục mở đầu bằng **đoạn code ví dụ** đã hỏi + bảng **Câu hỏi → Đáp** ngắn, rồi mới tới phần giải thích (để đọc lại có context).
  - Bảng đặt **ngay dưới code nó hỏi** (chốt 10/12): ví dụ thứ hai ở mục sau → bảng riêng ngay dưới code đó, không dồn lên bảng đầu note.
- Chỉ ghi ý chính: định nghĩa ngắn, cơ chế, cạm bẫy. Không chép lại hội thoại.
  - Cô đọng (nhắc 10/12): code chỉ giữ đoạn đã hỏi, phần giải thích trong chat không chép hết vào note; nhật ký mỗi câu 1 dòng.
- **Mỗi ý một dòng** (chốt 08/12): không viết liền nhiều ý trong một đoạn / một bullet, không ngắt dòng cứng giữa câu.
  Ý phụ → bullet con; đoạn tóm tắt `>` đầu note viết dạng bullet; ô bảng có nhiều ý → tách bằng `<br>`.
- **Đầu mục `##` đánh số** `## 1. …`, `## 2. …` theo thứ tự trong file (chốt 08/12); `###` không đánh số.
  Link tới mục `##` ghi cả số (`[[0.1.4_Ban_do_vung_nho#2. Metaspace: Klass và Method]]`) → thêm / bớt mục `##` thì đánh lại số và sửa link trỏ tới.
- Code Java — **Java 21** (chốt 10/12, thay JDK 25 chốt 09/12), cả trong câu hỏi lẫn note:
  `class Lab { public static void main(String[] args) { … } }` ở trên, các `class` / `interface` / `record` khác khai báo
  **top-level** ở dưới, `import` ở đầu khi cần, in bằng `System.out.println` → lưu `Lab.java`, chạy `java Lab.java`.
  Trừ code "compiler sinh ra (ý tưởng)".
  - Method phụ trong `Lab` mà `main` gọi tới khai báo `static` (`main` không có `this`); slot 0 của `main` là `args`.
  - KHÔNG dùng tính năng sau Java 21 (đã chạy thử JDK 21.0.13, 10/12): `main` không `static` / file nguồn gọn
    (preview ở 21 → `error: can't find main(String[]) method in class: Lab`), biến `_` (preview ở 21), stream gatherers,
    `import module`, lệnh trước `super()` (đều có từ sau 21). Nhắc tới để so sánh thì ghi rõ "JDK 2x, Java 21 chưa có".
  - Code trong note phải compile / chạy thử được bằng **JDK 21** trước khi ghi (zip Temurin 21 ở scratchpad nếu máy chưa cài).
- Lỗi compile ghi **đúng câu báo của javac** (tiếng Anh, vd `error: incompatible types: possible lossy conversion from long to int`);
  javac không có mã lỗi kiểu `CS…`. Lỗi lúc chạy ghi tên exception (`ClassCastException`, `NullPointerException`…).
- Runtime nói theo **HotSpot** (JVM của OpenJDK): object header (mark word + klass pointer), `Klass` trong Metaspace (vtable,
  itable), `Method*`, interpreter + JIT (C1, C2). Không nhắc khái niệm CLR (MethodTable, loader heap…).
- Kiến thức lan ra mà tôi muốn giữ → **file con** `<mã mục>.<n>_…` (vd `A.1.1_…`, `A.6.1_…`), dòng `Liên quan` ghi `Tách từ: [[…]]`;
  thêm dòng con thụt vào dưới mục đó trong plan.
- **Bytecode không để trong note chính** (chốt 07/12 cho IL, giữ cho Java): note chính chỉ giải thích bằng lời + 1 dòng link.
  Tên lệnh (`invokevirtual` / `invokespecial`, `if_acmpeq`, `checkcast`…), cờ class file (`ACC_…`), "javac ghi gì vào `.class`"
  đều để ở file bytecode. Note chính chỉ nói **behavior / cơ chế** bằng lời (vd "gọi method trên biến null → NullPointerException")
  + link sang file bytecode. File bytecode: `<mã mục>.<n>_Bytecode_…` trong thư mục riêng `Knowledge/Z_Bytecode/` (tiền tố `Z_` để đứng cuối danh sách thư mục) (cùng cấp các thư
  mục khối), đọc bằng `javap -c -p`, mỗi lệnh một dòng trong bảng `Lệnh | Stack sau lệnh | Ghi chú` (giá trị cụ thể, đỉnh stack
  bên phải). Quy ước đọc bytecode: [[0.0.1_Doc_bytecode_may_stack]]. Plan: dòng con không checkbox, ghi "(đọc thêm)".

## Sơ đồ — `Mindmap/`

- Sơ đồ Excalidraw để ở `OOP/Mindmap/` (`<mã>_<tên>_mindmap.excalidraw.md`); vẽ lại / sửa thì ghi đè đúng file trong đó,
  không tạo file ở `OOP/`.
- Trước khi ghi đè sơ đồ: nhờ tôi **đóng tab sơ đồ đó trong Obsidian** (09/12: plugin Excalidraw đang mở file đã trộn bản
  trong bộ nhớ vào file vừa ghi → lẫn cũ / mới). Ghi xong kiểm tra mọi element còn `version` 1 rồi mới báo mở lại.
- Chỉ vẽ **sơ đồ** (chốt 09/12): cấu trúc bộ nhớ (biến → object → Klass / vtable → code) và luồng xử lý (javac → JVM),
  gộp chung một hình; không chép lại lý thuyết thành các hộp chữ.
- Mỗi sơ đồ một ví dụ / một case: case phụ (composition, class trùng tên default…) vẽ file riêng, không dồn vào
  sơ đồ có sẵn (09/12: C và D.1 dồn nhiều case → rối, đã tách ra `D.3_Composition`, `D.1.1_Default_trung_ten`).
