# Business key generation — sinh mã nghiệp vụ khi tạo đồng thời

Liên quan: [[Check-then-act-race-condition]] · [[Lost-update]]

## 1. Bài toán
- **Business key** = mã người dùng nhìn thấy, khác Id kỹ thuật: mã khoá học `KDT-0105`, số hoá đơn, số chứng nhận…
  - Định dạng cấu hình được: tiền tố + số thứ tự có độn số 0, mỗi lần tăng N.
- Yêu cầu tối thiểu: **không trùng**. Yêu cầu nặng hơn (hoá đơn, chứng từ kế toán): **liên tục, không thủng số** (*gapless*).
- Khó ở chỗ: nhiều request **tạo cùng lúc** đều xin "số kế tiếp".
- ⭐ Đây là bài toán rất phổ biến — có mặt ở mọi hệ thống cấp số chứng từ (ERP, hoá đơn, hồ sơ). Tên tra cứu: *business key generation*, *key table*,
  *sequence*, *gapless sequence*.

## 2. Ca gặp thật — iDAS tạo khoá đào tạo
- Trợ lý AI tạo khoá học trên **nhiều tab song song** ⇒ API `KhoaDaoTao/CustomDefaultInsert` bị gọi **đồng thời** nhiều lần.
- Mã lấy từ **Thiết lập mã** (bảng `ThietLap` ở service Cấu hình hệ thống, cột `NumberNext`) — đúng mẫu **Key Table** (Fowler, *PoEAA*, Identity Field).
- Bảng key nằm ở **service khác**, gọi qua HTTP ⇒ KHÔNG bọc được "lấy số + insert khoá" trong một transaction.

```
DaoTaos (DB DaoTao)                         CauHinhHeThongs (DB CauHinhHeThong)
┌───────────────────────────┐   HTTP        ┌──────────────────────────────────┐
│ AutoGenerateCodeAsync ────┼──────────────►│ GetCodeValueByName  (chỉ ĐỌC)    │
│ INSERT KhoaDaoTao         │               │ ThietLap: Value + NumberNext     │
│ (sau insert) tăng số ─────┼──────────────►│ UpdateNumberNext (UPDATE +1)     │
└───────────────────────────┘               └──────────────────────────────────┘
```

Hành vi core (soi DLL DAS.Core.V3 3.0.0 / 3.1.2 + source Cấu hình hệ thống, 03/12/2026):
- ✅ đã xác minh: `AutoGenerateCodeAsync` chỉ **đọc** số kế tiếp, **không giữ chỗ** — tên có "Generate" nhưng không sinh gì cả.
- ✅ đã xác minh: `UpdateNumberNextById` tăng bằng một câu `UPDATE NumberNext = NumberNext + NumberIncrement` (không mất lượt tăng), **nhưng** đọc
  lại giá trị bằng truy vấn riêng sau đó.
- ✅ đã xác minh: cột `KhoaDaoTao.MaKhoaDaoTao` **không unique**.
- 🔶 suy luận: `NumberNext` tăng **sau** khi insert (dữ liệu mã tăng dần 98, 100, 102…105; không thấy dòng gọi vì code core bị obfuscate).

## 3. Cách đang xử lý — vòng thử lại 50 lần
```csharp
for (retry = 0; retry < 50; retry++)
{
    ma = await AutoGenerateCodeAsync(nameof(KhoaDaoTao.MaKhoaDaoTao));   // đọc số kế tiếp
    if (await FirstOrDefaultAsync(x => x.MaKhoaDaoTao == ma, includeDeleted: true) == null)
        break;                                                           // chưa ai dùng → lấy
}
if (trungHet50Lan) ma = Guid.NewGuid().ToString();                      // cứu cánh
await DefaultInsertAsync(model);                                         // insert + tăng số
```
- Ý tưởng: thấy mã đã có người dùng thì đọc lại, chờ số được tăng.

## 4. Vấn đề của cách đang xử lý
⭐ Đây là mẫu **check-then-act** ([[Check-then-act-race-condition]]): kiểm xong mới ghi, giữa hai bước request khác chen vào được.

| Kịch bản | Vòng thử lại cứu được? |
|---|---|
| B đọc mã **sau** khi A đã insert nhưng **chưa** tăng `NumberNext` → B thấy X đã có → thử lại tới khi số tăng | ✅ Có |
| A và B cùng đọc mã **trước** khi bên nào insert → cùng X, cùng kiểm "chưa có", cùng insert | ❌ **Không** — 2 khoá trùng mã |

```
Thời gian ─────────────────────────────────────────────────────►
Tab A:  đọc X ── kiểm X? chưa có ── INSERT X ── tăng số
Tab B:     đọc X ── kiểm X? chưa có ── INSERT X ── tăng số     ← trùng X
                     └ A chưa insert nên B không thấy
```

- Kiểm tồn tại đọc theo **READ COMMITTED** → chỉ thấy dữ liệu đã commit, không thấy insert đang chạy song song.
- Cột không unique → lưu trùng **không có lỗi nào báo**.
- Mỗi lượt thử = 1 HTTP + 1 truy vấn DB; số tăng chậm thì chạy đủ 50 lượt rồi rơi về Guid.
- Test tuần tự luôn đúng → **an toàn giả**; chỉ lộ khi có tải song song thật (AI nhiều tab).

## 5. Cách thiết kế chuẩn

| Cách | Chặn trùng? | Thủng số? | Giá phải trả | Dùng khi |
|---|---|---|---|---|
| ⭐ **Unique constraint + bắt lỗi trùng → lấy mã lại** (optimistic) | ✅ DB đảm bảo | Không | Đổi DB, dọn dữ liệu trùng trước | Va chạm hiếm — lựa chọn mặc định |
| **Giữ chỗ nguyên tử**: `UPDATE … OUTPUT` / `SEQUENCE` | ✅ | Có (insert lỗi sau khi giữ) | Sửa phía key table trả số trong cùng câu | Nhiều request đồng thời, chấp nhận thủng |
| **Hi/Lo**: giữ cả khối số một lần | ✅ | Có, nhiều | Phức tạp hơn | Tạo hàng loạt, giảm lượt gọi |
| **Khoá bi quan** (`sp_getapplock`, `UPDLOCK, HOLDLOCK`) chung transaction với insert | ✅ | Không | Mọi lượt tạo xếp hàng; số và dữ liệu phải **cùng DB** | Bắt buộc liên tục (hoá đơn) |
| **Mã suy từ Id** (`"KDT-" + Id`) | ✅ miễn phí | Không | Không cấu hình được định dạng | Không yêu cầu định dạng riêng |
| Check-then-insert + vòng thử lại (đang dùng) | ❌ | — | Tốn lượt gọi | — |

### 5.1. Unique constraint + bắt lỗi trùng
```sql
CREATE UNIQUE INDEX UX_KhoaDaoTao_MaKhoaDaoTao ON KhoaDaoTao (MaKhoaDaoTao);
```
```csharp
for (var lan = 0; lan < 3; lan++)
{
    model.MaKhoaDaoTao = await AutoGenerateCodeAsync(nameof(KhoaDaoTao.MaKhoaDaoTao));
    try { return await DefaultInsertAsync(model); }
    catch (SqlException ex) when (ex.Number is 2601 or 2627) { }   // trùng unique → lấy mã khác
}
```
- ⚠️ Chưa có constraint thì không bao giờ có lỗi để bắt.
- ⚠️ Phải dọn bản ghi trùng **trước** khi tạo index (iDAS: `DEMODT-KHOAHOC-62` trùng trên DB test).

### 5.2. Giữ chỗ nguyên tử ở key table
```sql
UPDATE ThietLap SET NumberNext = NumberNext + NumberIncrement
OUTPUT inserted.NumberNext - inserted.NumberIncrement AS SoDuocCap
WHERE Name = @name;
```
- Tăng và lấy số trong **cùng một câu** → hai request luôn nhận hai số khác nhau.
- ⚠️ `UPDATE` xong rồi `SELECT` lại (như `UpdateNumberNextById` hiện tại) là **chưa đủ**: request khác tăng chen giữa → hai bên đọc cùng giá trị.
- SQL Server có sẵn `CREATE SEQUENCE` + `NEXT VALUE FOR` làm đúng việc này.

## 6. Chọn cho iDAS (03/12/2026)
- Tạm **giữ** vòng thử lại (AI tạo song song) — biết rõ nó chỉ đỡ một nửa (mục 4).
- Muốn chặn hẳn: **unique `MaKhoaDaoTao` + bắt lỗi trùng** (5.1) — không phải sửa service Cấu hình hệ thống.
- Khoá học **không** cần số liên tục ⇒ không cần khoá bi quan.
- Cùng rủi ro: `SoChungNhan` (chứng chỉ), mọi entity `[ThietLapMa]` có luồng tạo song song.

## 7. Mức cần nắm
- Middle: nhận ra check-then-act / read-modify-write; biết 3 công cụ — unique + bắt lỗi trùng, UPDATE có điều kiện + kiểm số dòng, tăng nguyên tử
  với `OUTPUT` / `SEQUENCE`; hiểu READ COMMITTED không chặn race này.
- Senior: sinh Id phân tán (Snowflake, Hi/Lo), đánh số liên tục theo luật, đồng bộ giữa các service (saga, outbox), isolation & lock escalation.
