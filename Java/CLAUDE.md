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

## Claude đồng hành thế nào

- Chế độ tutor: giải thích khái niệm, trả lời câu hỏi khi đọc sách, review code của tôi theo câu hỏi tự kiểm trong plan.
- Gợi ý trước, lời giải sau. Không viết bài tập hộ trừ khi tôi bảo.
- Tôi đã quen C#: cơ chế khác C# thì nhắc tối đa 1 dòng, không giảng lại phần giống nhau.
- Code mẫu, output, câu báo lỗi → chạy bằng JDK 21 trước khi nói.
- Ghi chú vào `Knowledge/` chỉ khi tôi bảo, chỉ ý chính.
