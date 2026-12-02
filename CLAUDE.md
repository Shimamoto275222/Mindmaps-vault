# Mindmaps-vault

## Style chung cho sơ đồ Excalidraw

Chuẩn lấy theo các sơ đồ trong `Networking/Layer-4-Transport.md` và `Networking/Layer-5-Application-HTTP-TLS.md`.
Mọi mindmap / sơ đồ mới (hoặc khi sửa sơ đồ cũ) đều theo bộ style này.

### Chung

- Font **Excalifont** (fontFamily 5). Cỡ chữ: **36** node gốc · **28** nội dung chính · **20** giải thích, chú thích phụ.
- Roughness 0 (riêng node gốc roughness 1). Chữ `#1e1e1e`, chữ phụ `#495057`.
- Box bo góc, viền `#1e1e1e` nét 1. Nét 2 chỉ dùng cho node gốc, node nhánh, box tiêu đề, box trạng thái.
- Mũi tên nối node: nét 1, `#1e1e1e`, đầu mũi tên thường, gắn (bind) vào cả 2 đầu.

### Cây mindmap

| Thành phần              | Nền                  | Viền                | Chữ                  |
| ----------------------- | -------------------- | ------------------- | -------------------- |
| Node gốc (chủ đề)       | `#a5d8ff`            | nét 2, roughness 1  | 36                   |
| Node nhánh              | `#ffec99` tô đặc     | nét 2               | 28, căn giữa         |
| Box nội dung / chi tiết | `#ffec99` gạch chéo  | nét 1               | 20–28, căn trái      |
| Bảng — hàng tiêu đề     | `#a5d8ff`            | nét 1, góc vuông    | 28, căn giữa         |
| Bảng — cột đầu          | `#ffec99`            | nét 1, góc vuông    | 28                   |
| Bảng — ô dữ liệu        | `#ffffff`            | nét 1, góc vuông    | 20, căn trái         |
| Code / ví dụ thô        | `#e9ecef`            | nét 1               | 20, căn trái         |

### Sơ đồ (tuần tự, luồng, cấu trúc…)

- Đặt trong **khung**: nền trong suốt, viền `#868e96` nét 1 liền, bo góc. Node cha nối mũi tên vào khung.
- **Box tiêu đề** (`#ffec99`, nét 2, chữ 28) nằm phía trên khung, mũi tên xuống khung.
  **Chú thích** (legend, chữ 20) đặt bên phải box tiêu đề.
- Mô tả chi tiết nằm **trong khung**, cạnh bước tương ứng. Không treo box mô tả bên ngoài khung.

Sơ đồ tuần tự (sequence diagram):

| Thành phần          | Style                                                                                       |
| ------------------- | ------------------------------------------------------------------------------------------- |
| Participant         | Box chữ 28, nét 1, màu theo vai trò: `#ffc9c9` bên khởi tạo / client · `#d0bfff` bên trả lời / server · `#a5d8ff` trung gian, hệ thống, bên thứ ba |
| Lifeline            | Line `#868e96` nét 1 đứt, ngắt ở chỗ có box                                                 |
| Message             | Mũi tên thẳng `#1e1e1e` nét 1. **Nét liền = gửi đi, nét đứt = trả lời**                     |
| Nhãn message        | Text 28 căn giữa, ngay trên mũi tên, đánh số `1.` `2.`…, ngắn gọn. Chi tiết đưa vào box giải thích |
| Hành động           | Box `#ffec99` gạch chéo, nét 1, chữ 28, đặt trên lifeline                                   |
| Trạng thái          | Box `#b2f2bb` viền `#2f9e44` nét 2, chữ 28                                                  |
| Giải thích          | Box `#f1f3f5` viền `#868e96` nét đứt, chữ 20 `#495057` căn trái, đặt ngang hàng với bước    |
| Giai đoạn (nếu có)  | Box `#f8f9fa` viền `#868e96` nét đứt, chữ 28 `#495057` ở cột trái + vạch ngăn `#ced4da` nét đứt |
