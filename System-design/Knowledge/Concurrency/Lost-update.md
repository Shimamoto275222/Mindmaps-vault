# Lost update (read-modify-write)

Liên quan: [[Check-then-act-race-condition]] · [[Business-key-generation]]

## 1. Là gì
- Đọc giá trị → sửa trong code → ghi đè lại. Hai request làm cùng lúc thì lần ghi sau **xoá mất** thay đổi của lần trước.
- Nguồn tên gọi: Berenson et al., *A Critique of ANSI SQL Isolation Levels* (1995) — một trong các "anomaly" của isolation level.

```
NumberNext = 5
Request A:  đọc 5 ──── tính 6 ──── ghi 6
Request B:     đọc 5 ──── tính 6 ──── ghi 6      ← lẽ ra phải là 7, mất một lượt tăng
                                                  ← A và B còn dùng cùng số 5
```

## 2. Isolation level có chặn không?

| Mức (SQL Server) | Chặn lost update? | Ghi chú |
|---|---|---|
| READ COMMITTED (mặc định) | ❌ | Đọc xong nhả khoá ngay |
| READ COMMITTED SNAPSHOT (RCSI) | ❌ | Đọc bản đã commit, không khoá |
| REPEATABLE READ / SERIALIZABLE | ✅ nhưng dễ **deadlock** | Hai bên giữ khoá đọc rồi cùng xin khoá ghi |
| SNAPSHOT | ✅ báo lỗi update conflict (3960) | Phải bắt lỗi và thử lại |

- ⭐ Đổi isolation level hiếm khi là lời giải gọn — sửa cách viết câu lệnh thường tốt hơn.

## 3. Cách sửa chuẩn

| Cách | Câu lệnh |
|---|---|
| ⭐ **Tăng ngay trong DB** (atomic update) | `UPDATE T SET X = X + 1 WHERE Id = @id` |
| **Tăng + lấy giá trị trong cùng câu** | `UPDATE T SET X = X + 1 OUTPUT inserted.X WHERE Id = @id` |
| **Optimistic concurrency** | Cột `rowversion` / `DateUpdated`: `UPDATE … WHERE Id = @id AND RowVersion = @rv` → 0 dòng = đã có người sửa, báo lỗi / thử lại |
| **Khoá bi quan** | `SELECT … WITH (UPDLOCK, ROWLOCK)` trong transaction rồi mới UPDATE |

- ⚠️ `UPDATE X = X + 1` xong rồi mới `SELECT X` bằng câu riêng: lượt tăng không mất, nhưng giá trị đọc ra có thể đã bị request khác tăng tiếp
  ⇒ dùng `OUTPUT`.

## 4. Gặp thật ở iDAS
- Cấu hình hệ thống `UpdateNumberNextById`: tăng đúng bằng một câu UPDATE (đã sửa từ kiểu đọc rồi ghi đè) — nhưng đọc lại bằng truy vấn riêng.
- `UpdateNumberNextByMaxCode`: UPDATE có điều kiện `WHERE NumberNext < @moi` → không bao giờ ghi lùi giá trị lớn hơn của lần khác.
