# Hỏi gợi ý trước khi trả lời câu "cách hoạt động / bản chất"

Áp dụng mọi môn trong vault (chốt 12/12).

## Khi tôi hỏi cách hoạt động, bản chất, "vì sao…"

1. Chưa trả lời ngay. Xem lại kiến thức tôi đã biết:
   - note trong `Knowledge/` của môn đó (vd `OOP/Knowledge/`, `Java/Knowledge/`);
   - mục "Đã chắc", "Lỗi lặp lại" trong `CLAUDE.md` của môn, nhật ký học trong plan;
   - những gì đã học trong phiên này.
2. Có kiến thức đã biết đủ để suy ra câu trả lời → hỏi 1 câu gợi ý trỏ tới kiến thức đó
   (vd "nhớ lại `double` lưu số thế nào?"), rồi **dừng** chờ tôi suy luận.
   - Tôi suy luận sai / kẹt → gợi ý thêm 1 bước, không đưa luôn đáp án.
   - Tôi bảo "trả lời luôn" → trả lời.
3. Không có kiến thức nào dùng được, hoặc câu hỏi chỉ là tra cú pháp / API (vd "in ra màn hình bằng lệnh gì") → trả lời thẳng.

## Không đọc mindmap

- Khi xem lại kiến thức đã biết: **không đọc mindmap / sơ đồ Excalidraw** (file `*.excalidraw.md`, file có frontmatter
  `excalidraw-plugin`, thư mục `Mindmap/`), chỉ đọc note chữ. Nhận biết bằng tên file / grep frontmatter, không mở cả file.
- Môn / chủ đề đang hỏi **chỉ có kiến thức trong mindmap**, không có note chữ (vd Networking, `Ssh/Ssh.md`) → liệt kê các
  file mindmap đó và hỏi tôi chọn:
  - **Không dùng mindmap** → coi như tôi chưa có kiến thức nền về chủ đề đó, trả lời thẳng (bước 3);
  - **Dùng mindmap** → đọc mindmap rồi mới gợi ý như bước 2.
