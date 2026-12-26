# Java — Core Java: syntax, đọc sách + Commerce Core

Plan: `Plan/core_java_practice_plan.md`, lịch 08–15/12/2026 (syntax + đọc sách tới hết Chủ nhật 13/12, Phần 2 ngày 14–15/12).
Ngày 1–3 (OOP chuyên sâu) có luật riêng ở `OOP/CLAUDE.md`, gồm cả trình độ hiện tại của tôi và quy ước code Java 21.
Thay cho lộ trình C# ở `C#/` (chốt 10/12: chuyển hẳn sang Java).

## Bối cảnh

- Mục đích: chuyển từ C# sang Java backend, làm nền cho backend eCommerce enterprise.
- Lộ trình sách 3 giai đoạn:
  1. *Core Java* (Horstmann) — Java core, OOP, collections, generics, stream, concurrency: **plan này**.
  2. *Effective Java* (3rd, Bloch) — clean code, API design; plan này chỉ đọc kèm vài item khớp bài.
  3. *Learning Spring Boot 4* — Spring, JPA, Security; sau plan này.
- **Java 21** (chốt 10/12). *Core Java* bản 13 viết cho Java 21; bản 14 viết tới Java 25 → bỏ qua phần Java 22–25
  (danh sách tính năng sau 21 ở `OOP/CLAUDE.md`).
- Lab Ngày 1–4 là file `Lab.java`, chạy `java Lab.java`. Project Maven `commerce-core` tạo ở Ngày 4, đặt **ngoài vault**:
  `D:\Coding\commerce-core-java`.
  - Lab đặt trong project IntelliJ `D:\Coding\Java_Practice\ExampleProject`, mỗi lab một package: `src/labb/Lab.java`
    (dòng đầu `package labb;`), `src/labc/`… — chung package thì `class Lab`, `class Money`… của các lab trùng nhau.

## Claude đồng hành thế nào

- Chế độ tutor: giải thích khái niệm, trả lời câu hỏi khi đọc sách, review code của tôi theo câu hỏi tự kiểm trong plan.
- Gợi ý trước, lời giải sau. Không viết bài tập hộ trừ khi tôi bảo.
- Tôi đã quen C#: không giảng lại phần giống nhau; không so sánh với C# (chốt 11/12).
- Code mẫu, output, câu báo lỗi → chạy bằng JDK 21 trước khi nói.
- Mỗi khẳng định về hành vi Java / JVM ghi rõ **đã chạy thử** hay **chưa kiểm** (chốt 25/12, sau lỗi nói `super.m()` "gọi thẳng").
  - Chi tiết bên trong JVM (dispatch, bytecode, bộ nhớ) → chạy ví dụ có **trường hợp biên** trước khi nói
    (vd lớp cha trực tiếp không tự viết method, `null`, nhiều tầng kế thừa); không chạy được thì nói nguồn (JVMS / JLS / sách).
  - Tránh câu tuyệt đối ("luôn", "gọi thẳng", "không bao giờ") khi chưa thử trường hợp biên.

## Ghi chú — `Knowledge/`

- Tôi học bằng cách vào code luôn, gặp syntax / API nào mới hỏi (chốt 12/12).
  Sau mỗi câu trả lời về kiến thức Java (vd `BigDecimal`), Claude **hỏi "có ghi note không?"**; tôi đồng ý mới ghi, chỉ ý chính.
- Thư mục theo chủ đề (tạo 12/12, sắp xếp lại khi đã nhiều note); chưa rõ note thuộc đâu → hỏi tôi:
  - `01_Syntax_co_ban` — kiểu nguyên thuỷ, toán tử, `var`, `switch`, vòng lặp, mảng, cấu trúc file / class / `main`.
  - `02_String_va_so` — `String`, `StringBuilder`, text block, `BigDecimal`, `Math`.
  - `03_Class_va_package` — class, constructor, `static`, package / import, classpath, JAR, `record`.
  - `04_Ke_thua_Object_enum` — method của `Object`, `enum`, varargs, `sealed`.
  - `05_Interface_lambda` — interface, lambda, method reference, functional interface, inner class.
  - `06_Exception` — checked / unchecked, try-with-resources.
  - `07_Generics` · `08_Collections` · `09_Stream` · `10_Concurrency`.
  - `11_Maven_JUnit_IntelliJ` — build, test, phím tắt / template IntelliJ.
  - `12_Reflection` — `Class` (object mirror), reflection, annotation lúc chạy (tạo 27/12).
- Mỗi thư mục có `.gitkeep` để git giữ thư mục rỗng; có note rồi thì xoá được.
- Note **ngắn gọn, trọng tâm** (chốt 12/12): chỉ kiến thức cốt lõi, không chép giải thích trong chat,
  không cần bảng Câu hỏi → Đáp như OOP. Mẫu: [[2.1_BigDecimal]].
  - Note **không so sánh với C#** (chốt 12/12), chỉ ghi kiến thức Java; so sánh C# chỉ nói trong chat.
- Quy ước: mỗi chủ đề một file, tên không dấu nối `_`; đầu file `# <tên>` + dòng `Liên quan:`;
  1 đoạn code nhỏ (nếu cần) ở đầu, output ghi trong comment; mỗi ý một dòng; `##` đánh số;
  code Java 21 chạy thử trước khi ghi; lỗi compile ghi đúng câu báo của javac; thuật ngữ giữ tiếng Anh.
- Tên file có số đầu mục để thấy file chính / file phụ (chốt 17/12, giống `OOP/Knowledge`):
  `<số thư mục>.<n>_Ten.md` là file chính, `<số thư mục>.<n>.<m>_Ten.md` là file phụ của nó;
  vd `01_Syntax_co_ban/1.1_Kieu_nguyen_thuy.md` → `1.1.1_Kieu_char.md`, `1.1.2_Chuyen_doi_kieu_so.md`.
  Tiêu đề `# ` và link `[[...]]` dùng đúng tên có số.
- Kiến thức đã có note ở `OOP/Knowledge/` (boxing, `equals`, dispatch…) → link sang, không viết lại.
