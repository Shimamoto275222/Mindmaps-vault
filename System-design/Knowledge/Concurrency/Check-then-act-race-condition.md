# Check-then-act race condition (TOCTOU)

Liên quan: [[Lost-update]] · [[Business-key-generation]]

## 1. Là gì
- **Check-then-act**: kiểm một điều kiện rồi mới hành động dựa trên kết quả kiểm. Giữa "kiểm" và "làm", request khác chen vào làm điều kiện sai.
- Tên khác: **TOCTOU** — *time-of-check to time-of-use*.
- ⭐ Chạy tuần tự luôn đúng → test thường không thấy; chỉ lộ khi có request **song song thật** (2 tab, web + mobile, job nền chạy cùng lúc).

```
Request A:  kiểm "chưa có" ─────────── ghi
Request B:        kiểm "chưa có" ─────────── ghi      ← cả hai đều qua bước kiểm
```

## 2. Dấu hiệu nhận ra trong code
- `if (await AnyAsync(...) == false) await InsertAsync(...)` — kiểm tồn tại rồi thêm.
- `var n = await CountAsync(...); if (n > 0) { await UpdateAsync(...); await CapChungChi(...); }` — đếm rồi mới ghi + làm việc kéo theo.
- `var x = await GetAsync(...); if (x.TrangThai == ChuaNop) { x.TrangThai = DaNop; await UpdateAsync(x); }` — đọc trạng thái rồi ghi.
- ⚠️ Bọc trong transaction READ COMMITTED **không** đủ: bước kiểm chỉ thấy dữ liệu đã commit.

## 3. Cách sửa chuẩn

| Cách | Ý tưởng | Ví dụ |
|---|---|---|
| ⭐ **UPDATE có điều kiện + kiểm số dòng** | Đưa điều kiện vào `WHERE`, chỉ lượt cập nhật được (> 0 dòng) mới làm tiếp | `UPDATE … SET TrangThai = HoanThanh WHERE … AND TrangThai <> HoanThanh` → `if (soDong > 0) CapChungChi()` |
| **Unique constraint + bắt lỗi trùng** | Để DB chặn bản ghi thứ hai | Mã nghiệp vụ, mỗi (học viên, khoá) một ghi danh |
| **Thao tác nguyên tử** | Gộp đọc + ghi thành một câu | `UPDATE x = x + 1 OUTPUT inserted.x` |
| **Khoá bi quan** | Xếp hàng request (`UPDLOCK`, `sp_getapplock`) | Khi bắt buộc tuần tự, chấp nhận chậm |

- SQL Server: lượt UPDATE thứ hai chờ khoá dòng, xong mới đánh giá lại `WHERE` → thấy điều kiện đã sai → 0 dòng.

## 4. Gặp thật ở iDAS (DaoTaos)
- **Cấp chứng chỉ 2 lần (T1, 03/12/2026)**: `XetHoanThanhKhoaAsync` đếm ghi danh chưa hoàn thành rồi mới UPDATE + cấp → nộp bài thi cuối trong lúc tab
  khác hoàn thành video ⇒ 2 chứng chỉ. Sửa: UPDATE có điều kiện, cấp khi `soVuaHoanThanh > 0`.
- **Nộp bài trùng** (hết giờ + bấm nộp): UPDATE có điều kiện `TrangThai == ChuaLam`, chỉ lượt ghi được mới chấm + cấp chứng chỉ.
- **Mã khoá trùng khi AI tạo song song**: xem [[Business-key-generation]].
- Core DAS: `UpdateAsQueryableAsync` trả **số dòng** đã cập nhật — dùng được cho mẫu "chỉ một lượt qua".
