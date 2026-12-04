# C# in Depth — 7-Day Reading & Practice Plan

**Mục tiêu:** Trong 7 ngày, củng cố syntax và OOP của C#, nắm các nền tảng quan trọng trong *C# in Depth (4th Edition)* và áp dụng vào một Commerce Core thực tế, làm nền cho Enterprise eCommerce Backend.

**Lộ trình 3 chặng**
1. **Nền tảng (Ngày 1–2):** ôn syntax và OOP qua Microsoft Learn, chưa đọc C# in Depth.
2. **Sách + Phần 1 (Ngày 3–5):** đọc C# in Depth, làm bài *Apply the theory* tập trung trực tiếp vào kiến thức vừa đọc.
3. **Phần 2 (Ngày 6–7):** bài *Extend with OOP & Design Patterns* — mở rộng thành bài toán nghiệp vụ eCommerce, rèn OOP, SOLID và pattern.

Nguyên tắc: 40% đọc, 50% code, 10% giải thích/ghi chú. Không chạy theo số lượng design pattern; chỉ dùng abstraction khi nó giải quyết vấn đề cụ thể.

## Lịch tổng quan

| Ngày | Ngày tháng | Chủ đề | Thời gian |
|---|---|---|---|
| 1 | 04/12 | Nền tảng 1 — Kiểu dữ liệu, encapsulation, collections | ≈ 5h30 |
| 2 | 05/12 | Nền tảng 2 — Kế thừa, đa hình, interface, unit test | ≈ 6h |
| 3 | 06/12 | Generics, delegates, LINQ, iterators (Ch 2–4) + Phần 1 | ≈ 7h15 |
| 4 | 07/12 | Async/await, Task, concurrency (Ch 5–7) + Phần 1 | ≈ 7h |
| 5 | 08/12 | Modern C#, type safety, domain modeling (Ch 8–15) + Phần 1 | ≈ 7h |
| 6 | 09/12 | Phần 2 — Inventory Reservation Workflow | ≈ 6h |
| 7 | 10/12 | Phần 2 — Order Placement Use Case | ≈ 6h (+ ≈ 3h nếu làm Product Search) |
| | | **Tổng** | **≈ 45h** |

- Thời gian là ước tính cho một ngày học tập trung (đọc + code + ghi chú), chưa tính nghỉ giải lao.
- Một bài vượt quá 1,5 lần thời gian ước tính → dừng lại, ghi chỗ kẹt, hỏi Claude rồi đi tiếp. Đừng để một bài ăn hết cả ngày.
- Số chương theo mục lục bản 4th; nếu lệch với sách đang đọc thì đối chiếu theo tên chương.

---

# 0. Bài toán xuyên suốt: Commerce Core

Xây dựng phần lõi nghiệp vụ của một hệ thống eCommerce. Khách hàng có thể tìm sản phẩm, xem giá/tồn kho, đặt hàng, thanh toán, nhận hàng hoặc hủy đơn. Hệ thống phải xử lý các tình huống thực tế như sản phẩm hết hàng, giá thay đổi, thanh toán thất bại, request gửi lặp và nhiều khách hàng cùng đặt sản phẩm cuối cùng.

Trong 7 ngày này, chỉ xây dựng domain/application logic thuần C#. Chưa cần ASP.NET Core, database, RabbitMQ hay Redis.

```text
Commerce.Core
├── Catalog       Product, ProductQueryService
├── Pricing       Money, PricingService
├── Inventory     StockItem, InventoryReservation
├── Ordering      Order, OrderItem, OrderStatus
└── Shared        Result, DomainException
```

**Nguyên tắc thiết kế**
- Dùng `decimal` cho tiền.
- Entity tự bảo vệ invariant; tránh public setter tràn lan.
- Ưu tiên composition và constructor injection.
- Tách business rules khỏi HTTP, database và message broker.
- Viết unit test cho happy path, edge cases và invalid state.
- Không tạo interface/pattern chỉ để “cho có”.

---

# Ngày 1 — Nền tảng 1: Kiểu dữ liệu, Encapsulation & Collections

**Thời gian: ≈ 5h30**

| Hoạt động | Thời gian |
|---|---|
| Đọc: value/reference type, truyền tham số + Lab | 1h |
| Đọc: class/struct, property, constructor, exception | 1h |
| Bài 1 — Product | 1h |
| Đọc: collections và null | 45' |
| Bài 2 — Cart | 1h15 |
| Ghi chú, trả lời câu hỏi | 30' |

## Mục tiêu
- Phân biệt value type và reference type; hiểu chuyện gì xảy ra khi gán và khi truyền tham số.
- Viết class tự bảo vệ dữ liệu: constructor, property `{ get; private set; }`, validate + exception.
- Dùng `List<T>`, `Dictionary<TKey, TValue>` đúng cách; xử lý null với `?`, `??`, `?.`.

## Phần đọc
Microsoft Learn — tìm theo tên trang:
- *The C# type system*, *Method parameters* (`ref`, `out`).
- *Properties*, *Constructors*, *Exceptions and Exception Handling*.
- *Collections*, *Nullable value types*, *Nullable reference types* (phần đầu).

Code Ngày 1 viết bằng file-based app của .NET 10, chưa cần solution: `dotnet run lab.cs`. Trong file, code chạy (top-level statements) đặt ở trên, khai báo `class`/`struct` đặt ở dưới cùng.

## Lab — Value type vs Reference type
1. Chép câu 2 và câu 3 của bài kiểm tra đầu vào vào `lab.cs`, chạy và giải thích kết quả.
2. Thêm `ref` vào câu 3 (`void Change(ref List<int> list)`, gọi `Change(ref numbers)`). Đoán kết quả trước rồi mới chạy.
3. Viết method nhận một struct và sửa field của nó; làm tương tự với class; so sánh.
4. Viết `bool TryParsePrice(string input, out decimal price)` — trả `false` nếu chuỗi không hợp lệ hoặc giá âm.

**Câu hỏi:** Truyền reference type vào method thì method sửa được gì, không sửa được gì? Khi nào cần `ref`, khi nào cần `out`?

## Bài 1. Product
Mở rộng từ câu 8 của bài kiểm tra đầu vào.

Yêu cầu:
1. `Product` có `Id` (`Guid`), `Name`, `Price` (`decimal`), `StockQuantity`.
2. Bên ngoài đọc được tất cả nhưng không gán trực tiếp được.
3. `Name` không rỗng; `Price` và `StockQuantity` không âm — kiểm tra ngay trong constructor.
4. `ChangePrice(decimal newPrice)`, `IncreaseStock(int quantity)`, `DecreaseStock(int quantity)`; quantity phải > 0, không giảm quá tồn kho.
5. Dữ liệu sai → ném exception phù hợp: `ArgumentException`, `ArgumentOutOfRangeException`, `InvalidOperationException`.
6. Ở top-level code, thử cả trường hợp hợp lệ lẫn không hợp lệ; bắt exception và in message.

**Giải thích:** Vì sao không để `public set`? Khi nào ném `ArgumentException`, khi nào ném `InvalidOperationException`?

## Bài 2. Cart
Yêu cầu:
1. `CartItem` gồm `Product` và `Quantity`, chỉ đọc; `Quantity` > 0.
2. `Cart` lưu item trong `private Dictionary<Guid, CartItem>` (key là Id sản phẩm).
3. `AddItem(Product product, int quantity)`: sản phẩm đã có thì cộng dồn (tạo `CartItem` mới thay vào); không thêm vượt quá `StockQuantity`.
4. `RemoveItem(Guid productId)` trả `bool` cho biết có xóa được không.
5. `GetQuantity(Guid productId)` trả 0 nếu chưa có — dùng `TryGetValue` hoặc `GetValueOrDefault`, không dùng indexer.
6. `Subtotal` = tổng `Price × Quantity`, dùng `foreach` (chưa dùng LINQ).
7. Bên ngoài chỉ đọc danh sách item qua `IReadOnlyCollection<CartItem>`.
8. Viết `Product? FindByName(List<Product> products, string name)` trả `null` nếu không thấy; chỗ gọi dùng `?.` và `??` để in kết quả.

**Giải thích:** Vì sao không public thẳng `Dictionary`? Indexer `dict[key]` khác `TryGetValue` thế nào? `?.` và `??` khác nhau ra sao?

**Deliverable:** `lab.cs`, file chứa `Product`, `CartItem`, `Cart`, ghi chú trả lời các câu hỏi.

---

# Ngày 2 — Nền tảng 2: Kế thừa, Đa hình, Interface & Unit test

**Thời gian: ≈ 6h**

| Hoạt động | Thời gian |
|---|---|
| Đọc: kế thừa, `virtual`/`override`/`abstract` + Lab | 1h |
| Đọc: interface, abstract class, composition | 45' |
| Bài 1 — Discount | 1h30 |
| Bài 2 — Solution & unit test đầu tiên | 1h45 |
| Kiểm tra nhanh cuối ngày | 30' |
| Ghi chú | 30' |

## Mục tiêu
- Hiểu kế thừa, `virtual`/`override`/`abstract`; phân biệt override với `new` (hide).
- Phân biệt interface và abstract class; biết khi nào chọn cái nào.
- Dùng đa hình và composition để thêm hành vi mới mà không sửa class đang dùng nó.
- Tạo solution và viết unit test xUnit — chuẩn bị cho Ngày 3–7.

## Phần đọc
Microsoft Learn — tìm theo tên trang:
- *Inheritance*, *Polymorphism*, *Knowing When to Use Override and New Keywords*.
- *Interfaces*, *Abstract and Sealed Classes and Class Members*.
- *Unit testing C# with xUnit*.

## Lab — Đa hình
1. Chép câu 6 của bài kiểm tra đầu vào, chạy. Đổi `new` thành `override` (thêm `virtual` ở lớp cha), chạy lại, giải thích.
2. Đổi `Animal` thành `abstract class` với `abstract string Speak();`. Thử `new Animal()` và thử tạo lớp `Cat` không override `Speak` — compiler báo gì?
3. Tạo `List<Animal>` chứa nhiều loại, duyệt và gọi `Speak()`.

**Câu hỏi:** Method nào được chọn lúc compile, method nào lúc runtime? Vì sao `new` hầu như không dùng trong code thật?

## Bài 1. Discount — đa hình & composition
**Bối cảnh:** Giỏ hàng cần áp dụng nhiều kiểu giảm giá. Thêm kiểu giảm giá mới không được sửa `Cart`.

Yêu cầu:
1. Interface `IDiscount` với `decimal CalculateDiscount(decimal subtotal)` — trả số tiền được giảm.
2. Implement `NoDiscount`, `PercentageDiscount` (0–100%), `FixedAmountDiscount`.
3. Số tiền giảm không vượt quá subtotal; tổng sau giảm không âm.
4. `Cart` có `CalculateTotal(IDiscount discount)`; `Cart` chỉ biết `IDiscount`, không biết lớp cụ thể.
5. Thêm `MinimumSpendDiscount` (giảm X khi subtotal ≥ Y) mà không sửa `Cart`.
6. Viết lại bằng `abstract class DiscountBase` gom phần dùng chung (ví dụ chặn số tiền giảm không vượt subtotal). So sánh với bản interface, ghi 3–5 dòng nhận xét.

**Câu hỏi thiết kế**
1. Vì sao `Cart` nhận `IDiscount` thay vì `if (type == "percent") ... else if ...`?
2. Interface hay abstract class hợp hơn cho Discount? Dùng cả hai cùng lúc được không?
3. Trong bài này, đâu là composition ("có một"), đâu là kế thừa ("là một")?

## Bài 2. Solution & unit test đầu tiên
1. Tạo solution theo mục *5. Gợi ý cấu trúc solution* (có sẵn lệnh).
2. Chuyển `Product` vào `Commerce.Domain/Catalog`, `Cart`/`CartItem` vào `Commerce.Domain/Ordering`, discount vào `Commerce.Domain/Pricing`.
3. Viết tests: happy path, dữ liệu sai (`Assert.Throws<...>`), `[Theory]` + `[InlineData]` cho nhiều mức giảm giá.
4. `dotnet test` chạy xanh.

**Câu hỏi:** `[Fact]` khác `[Theory]` thế nào? Đặt tên test thế nào để đọc tên là hiểu đang kiểm tra gì?

## Kiểm tra nhanh cuối ngày
Claude ra 6–8 câu kiểu bài kiểm tra đầu vào, làm không tra cứu. Còn hổng mảng nào → dành buổi sáng Ngày 3 vá trước khi vào sách.

**Deliverable:** Discount (2 phiên bản), solution có tests chạy xanh, ghi chú so sánh interface và abstract class.

---

# Ngày 3 — Generics, Delegates, LINQ & Iterators

**Thời gian: ≈ 7h15**

| Hoạt động | Thời gian |
|---|---|
| Đọc Ch 2 | 1h30 |
| Đọc Ch 3 | 1h30 |
| Đọc Ch 4 (variance) | 30' |
| Bài 1 — Generic Repository | 1h |
| Bài 2 — Product Query Engine | 1h30 |
| Bài 3 — Deferred Execution Lab | 45' |
| Ghi chú, trả lời câu hỏi | 30' |

## Mục tiêu
- Viết generic type/method và hiểu constraints.
- Hiểu delegate, lambda, `Func<>`, `Action<>`, `Predicate<>`.
- Sử dụng LINQ, deferred execution và materialization.
- Hiểu cơ bản generic variance (`in`/`out`).
- Tạo được API truy vấn sản phẩm có thể mở rộng.

## Phần đọc
- **Chapter 2 — C# 2:** đọc kỹ generics (constraints, `default(T)`, generic method, type inference), delegates (method group conversion, anonymous method, biến bị capture), iterators (`yield return`, `yield break`, `finally`). Lướt nullable value types và các tính năng nhỏ cuối chương.
- **Chapter 3 — C# 3: LINQ and everything that comes with it:** đọc kỹ lambda, expression tree, extension methods, query expression được dịch thành method call, deferred execution. Lướt `var`, initializers, anonymous types.
- **Chapter 4 — C# 4:** chỉ đọc phần generic variance; bỏ qua `dynamic` và COM interop; lướt named/optional parameters.

Ghi lại phần chưa rõ để hỏi.

**Câu hỏi mang theo khi đọc**
1. Vì sao `IEnumerable<string>` gán được cho `IEnumerable<object>`, còn `List<string>` thì không gán được cho `List<object>`?
2. Trong một iterator method, code trong thân hàm thực sự chạy lúc nào?
3. `Func<Product, bool>` khác `Expression<Func<Product, bool>>` ở chỗ nào?
4. Static field trong `Repo<T>` được chia sẻ hay tách riêng giữa `Repo<Order>` và `Repo<Product>`?

## Phần 1 — Apply the theory

### Bài 1. Generic Repository in Memory
Tạo abstraction lưu và truy xuất object có định danh.

Yêu cầu:
1. Tạo `IEntity` với `Id`.
2. Tạo `IRepository<T>` với generic constraint phù hợp.
3. Implement `InMemoryRepository<T>`.
4. Có `Add`, `GetById`, `GetAll`, `Remove`.
5. Không cho phép thêm hai entity trùng ID.
6. Xử lý trường hợp không tìm thấy entity.
7. Viết unit tests cho happy path và edge cases.

**Kiến thức cần vận dụng:** generic type/constraints, `IEnumerable<T>` hoặc `IReadOnlyCollection<T>`, nullable return/TryGet. Giải thích repository in-memory khác repository database thế nào.

### Bài 2. Product Query Engine
Mở rộng `Product` từ Ngày 1 thành gồm `Id`, `Name`, `Category`, `Price`, `StockQuantity`, `IsActive`.

Implement:
1. Lọc theo category và khoảng giá.
2. Chỉ lấy sản phẩm active, còn hàng.
3. Sắp xếp theo giá tăng/giảm hoặc tên.
4. Phân trang bằng `Skip`/`Take`.
5. Viết ít nhất một extension method.
6. Viết một truy vấn bằng Method Syntax và Query Syntax.

**Kiến thức cần vận dụng:** `Where`, `Select`, `OrderBy`, `ThenBy`, `Skip`, `Take`, `Func<T,bool>`, lambda. Phân biệt `IEnumerable<T>` và `IQueryable<T>` ở mức khái niệm.

### Bài 3. Deferred Execution Lab
1. Tạo LINQ query nhưng chưa enumerate.
2. Thay đổi collection nguồn.
3. Enumerate query và quan sát kết quả.
4. So sánh với query đã gọi `ToList()`.
5. Viết iterator method dùng `yield return`.

**Câu hỏi:** Vì sao query có thể thấy dữ liệu mới? `ToList()` thay đổi điều gì? Deferred execution có thể gây bug/performance issue trong trường hợp nào?

**Deliverable:** Generic repository, Product Query Engine có tests, deferred execution lab, ghi chú trả lời các câu hỏi.

---

# Ngày 4 — Async/Await, Task & Concurrency Fundamentals

**Thời gian: ≈ 7h**

| Hoạt động | Thời gian |
|---|---|
| Đọc Ch 5 | 1h30 |
| Đọc Ch 6 (chọn lọc) | 1h |
| Microsoft Learn: `CancellationToken`, `SemaphoreSlim` | 30' |
| Bài 1 — Async Product Service | 1h15 |
| Bài 2 — Concurrent Product Aggregator | 1h |
| Bài 3 — Bounded Concurrency | 1h15 |
| Ghi chú | 30' |

## Mục tiêu
- Hiểu `Task`, `Task<T>`, `async`, `await`.
- Biết exception propagation, `Task.WhenAll`, `Task.WhenAny`.
- Dùng `CancellationToken`.
- Phân biệt I/O-bound và CPU-bound.
- Giới hạn concurrency bằng `SemaphoreSlim`.
- Hiểu `async` không đồng nghĩa tạo thread mới; tránh `.Result`/`.Wait()` trong request pipeline.

## Phần đọc
- **Chapter 5 — Writing asynchronous code:** đọc kỹ.
- **Chapter 6 — Async implementation:** chọn lọc; hiểu ý tưởng state machine, không cần nhớ chi tiết code compiler sinh ra.
- **Chapter 7 — C# 5 bonus features:** ngắn, lướt nếu còn thời gian.

Đọc bổ sung từ Microsoft Learn về `CancellationToken`, `SemaphoreSlim`, timeout và bounded concurrency. Sách xuất bản năm 2019 nên không bao phủ mọi thay đổi mới của .NET.

## Phần 1 — Apply the theory

### Bài 1. Async Product Service
Mô phỏng external catalog service:

```csharp
public interface IProductClient
{
    Task<Product?> GetByIdAsync(
        Guid productId,
        CancellationToken cancellationToken);
}
```

Yêu cầu:
1. Fake client dùng `Task.Delay` mô phỏng network latency.
2. Tạo `ProductService` gọi client async.
3. Truyền cancellation token xuyên suốt.
4. Xử lý not found, exception và timeout.
5. Viết tests cho success, not found, exception và cancellation.

**Giải thích:** `Task` vs `Task<T>`; exception xuất hiện ở đâu khi await fail; cancellation là cooperative; vì sao tránh `.Result`/`.Wait()` trong ASP.NET Core.

### Bài 2. Concurrent Product Aggregator
Một trang chi tiết sản phẩm cần lấy dữ liệu từ:
- Catalog Service — thông tin sản phẩm.
- Inventory Service — tồn kho.
- Pricing Service — giá hiện tại.

Yêu cầu:
1. Implement ba service giả lập với latency khác nhau.
2. Viết phiên bản gọi tuần tự.
3. Viết phiên bản gọi song song bằng `Task.WhenAll`.
4. Đo và so sánh thời gian.
5. Xử lý exception và cancellation.

**Giải thích:** `WhenAll` chờ tất cả task; không tự tạo ba thread; task còn lại có tự hủy khi một task fail không?

### Bài 3. Bounded Concurrency
Một job kiểm tra trạng thái 100 sản phẩm từ external service, nhưng phải giới hạn tối đa 5 request đồng thời.

Yêu cầu:
1. Tạo 100 async jobs.
2. Dùng `SemaphoreSlim` giới hạn concurrency là 5.
3. Theo dõi số job chạy cùng lúc.
4. Xử lý lỗi từng item độc lập.
5. Hỗ trợ cancellation.
6. Test xác nhận không vượt giới hạn.

**Giải thích:** concurrency vs parallelism; semaphore giới hạn điều gì; vì sao không gọi external API không giới hạn?

**Deliverable:** Async Product Service, Async Aggregator, bounded concurrency runner và tests.

---

# Ngày 5 — Modern C#, Type Safety & Domain Modeling

**Thời gian: ≈ 7h**

| Hoạt động | Thời gian |
|---|---|
| Đọc chọn lọc Ch 8–15 | 2h |
| Microsoft Learn: tính năng sau C# 8 | 30' |
| Bài 1 — Order Domain Model | 1h30 |
| Bài 2 — Result Pattern | 1h |
| Bài 3 — Order Pricing Engine | 1h30 |
| Ghi chú | 30' |

## Mục tiêu
- Viết code C# rõ ràng, an toàn kiểu dữ liệu.
- Hiểu nullable reference types, pattern matching, tuples/deconstruction.
- Biết dùng records/immutability khi phù hợp.
- Thiết kế entity/value object và bảo vệ invariant.
- Phân biệt business failure với technical exception.

## Phần đọc
Đọc chọn lọc các Chapter 8–15:

| Chương | Nội dung chính | Mức độ |
|---|---|---|
| Ch 8 | Properties, expression-bodied members | Đọc |
| Ch 9 | String interpolation, `nameof` | Lướt |
| Ch 10 | Null-conditional operators, exception filters, … | Đọc phần này |
| Ch 11 | Tuples | Đọc |
| Ch 12 | Deconstruction, pattern matching | Đọc kỹ |
| Ch 13 | `ref`, `in`, `readonly struct` | Đọc hiểu |
| Ch 14 | Local functions, `out var`, … | Lướt |
| Ch 15 | Nullable reference types, switch expression, async streams | Đọc kỹ |

**Lưu ý:** 4th Edition tập trung đến khoảng C# 8. Bổ sung qua Microsoft Learn: `record`, `record struct`, `init`, `required`, global usings, file-scoped namespaces, collection expressions, primary constructors. Không cần nhồi tất cả vào project.

## Phần 1 — Apply the theory

### Bài 1. Order Domain Model
Tạo `Order`, `OrderItem`, `OrderStatus`.

Vòng đời tham khảo:

```text
Pending
  ├── Confirmed
  │     ├── Paid
  │     │     └── Shipped
  │     └── Cancelled
  └── Cancelled
```

Yêu cầu:
1. Tạo order từ danh sách items.
2. Không cho phép order rỗng hoặc quantity <= 0.
3. Không sửa items sau khi order đã confirm.
4. Implement `Confirm()`, `MarkAsPaid()`, `Ship()`, `Cancel()`.
5. Dùng pattern matching/switch expression phù hợp.
6. Tests cho transition hợp lệ và không hợp lệ.

**Giải thích:** encapsulation, private setter/constructor, nullable reference types, pattern matching; vì sao không public setter mọi property?

### Bài 2. Result Pattern
Một số nghiệp vụ có thể fail theo cách dự đoán được: sản phẩm không tồn tại, tồn kho không đủ, order đã bị hủy.

Tạo generic `Result<T>` biểu diễn success/failure.

Yêu cầu:
1. Có trạng thái success/failure rõ ràng.
2. Không cho đọc `Value` khi thất bại.
3. Có error code và message.
4. Áp dụng vào `ConfirmOrder` hoặc `ReserveInventory`.
5. Tests cho success/failure và truy cập value.

**Giải thích:** nullable, generics, pattern matching, business error vs technical exception, khi nào trả `Result<T>` và khi nào throw?

### Bài 3. Order Pricing Engine
Yêu cầu:
1. Tính subtotal.
2. Áp dụng discount.
3. Tính shipping fee và tax.
4. Tính grand total.
5. Không cho phép số tiền âm.
6. Dùng `decimal`.
7. Thiết kế `Money` value object nếu phù hợp.
8. Tests cho edge cases.

**Giải thích:** value object, immutability, record/record struct, constructor validation, pattern matching cho discount — so sánh với cách dùng đa hình (`IDiscount`) ở Ngày 2.

**Deliverable:** Order domain, `Result<T>`, `Money`, Pricing Engine và tests.

---

# Ngày 6 — Phần 2: Inventory Reservation Workflow

**Thời gian: ≈ 6h**

| Hoạt động | Thời gian |
|---|---|
| Đọc lại yêu cầu, phác thiết kế (state transition, các class) | 45' |
| `InventoryReservation` + state transition + tests | 1h30 |
| `IClock`, expiry + tests | 45' |
| `InventoryReservationService` + `lock`/`SemaphoreSlim` + concurrency test | 1h30 |
| Câu hỏi thiết kế, ghi chú in-process vs multi-instance | 1h |
| Self-review | 30' |

Dùng lại: `lock`/`SemaphoreSlim` (Ngày 4), `Result<T>` (Ngày 5).

**Bối cảnh:** Tồn kho sản phẩm A chỉ còn 1. Hai khách hàng đồng thời đặt A. Hệ thống không được xác nhận cả hai đơn.

Yêu cầu nghiệp vụ:
1. Có thể kiểm tra và reserve số lượng.
2. Không reserve vượt quá tồn kho khả dụng.
3. Có thể release reservation khi đơn bị hủy/thanh toán thất bại.
4. Reservation có trạng thái `Pending`, `Confirmed`, `Released`, `Expired`.
5. Không cho phép chuyển trạng thái sai.
6. Mô phỏng hai request cùng reserve item cuối cùng.

**Thiết kế đề xuất**
- `InventoryReservation`: entity bảo vệ state transition.
- `IInventoryRepository`: abstraction truy cập tồn kho.
- `IReservationPolicy`: policy nếu có nhiều quy tắc reservation.
- `IClock`: abstraction thời gian để test expiry.
- `InventoryReservationService`: điều phối use case.

**Pattern/khái niệm cần cân nhắc**
- **Strategy:** thay đổi reservation policy (ví dụ giữ hàng 10 hay 15 phút).
- **State Pattern:** cân nhắc nếu state behavior phức tạp; enum + methods có thể đủ nếu chỉ có vài transition.
- **Dependency Injection:** inject repository, clock, policy qua constructor.
- **Optimistic concurrency/locking:** hiểu vì sao check-then-update không an toàn.

**Phạm vi:** Đầu tiên mô phỏng trong một process bằng `lock` hoặc `SemaphoreSlim`. Sau đó ghi chú vì sao in-memory lock không bảo vệ được nhiều application instances; database transaction/concurrency control xử lý vấn đề ở shared storage. Chưa cần distributed lock hoặc database thật.

**Acceptance criteria**
- Hai tác vụ cùng reserve một đơn vị: chỉ một tác vụ thành công.
- State transition không hợp lệ bị từ chối.
- Reservation expiry có thể test được.
- Có unit tests và concurrency test chạy lặp lại.
- Phân biệt được in-process concurrency với multi-instance concurrency.

**Câu hỏi thiết kế**
1. Vì sao controller không nên tự check rồi update tồn kho?
2. Entity hay service nên bảo vệ state transition?
3. Khi nào State Pattern thực sự cần thiết?
4. `IClock` giúp test expiry thế nào?
5. Nếu publish `InventoryReserved` qua RabbitMQ, vì sao không publish trước khi reservation được commit?

**Deliverable:** Inventory Reservation model/service, tests và ghi chú về giới hạn in-memory locking.

---

# Ngày 7 — Phần 2: Order Placement Use Case

**Thời gian: ≈ 6h** (+ ≈ 3h nếu làm thêm Product Search)

| Hoạt động | Thời gian |
|---|---|
| Phác flow và sequence diagram | 45' |
| `PlaceOrderCommand`, `PlaceOrderHandler` + test happy path | 1h30 |
| Xử lý và test lỗi ở từng bước | 1h30 |
| Domain events (`OrderPlaced`, `InventoryReserved`) | 30' |
| Câu hỏi thiết kế, ghi chú transaction/compensation | 1h |
| Self-review theo checklist | 45' |

**Bối cảnh:** Ghép Catalog, Pricing, Inventory và Ordering thành use case đặt hàng.

```text
Customer places order
        |
        v
Validate cart and products
        |
        v
Calculate current price
        |
        v
Reserve inventory
        |
        v
Create pending order
        |
        v
Return order result
```

Nếu reserve inventory thất bại, không được tạo order thành công. Nếu lưu order thất bại sau khi reserve, phải có cách xử lý reservation đã tạo.

Yêu cầu:
1. Tạo `PlaceOrderCommand`.
2. Tạo `PlaceOrderHandler` hoặc `PlaceOrderService`.
3. Handler phối hợp Product Query, Pricing, Inventory và Order Repository.
4. Không đặt toàn bộ business logic vào handler.
5. `Order` tự bảo vệ invariant và state transition.
6. Dùng `Result<Order>` hoặc kết quả tương đương.
7. Inject dependencies qua constructor.
8. Tests cho product not found/inactive, insufficient stock, lưu order thất bại và success.

**Ranh giới trách nhiệm mong muốn**

| Thành phần | Trách nhiệm |
|---|---|
| `Order` | Bảo vệ invariant và vòng đời đơn hàng |
| `OrderItem` | Quantity, unit price, line total |
| `Money` | Quy tắc tiền tệ và phép tính tiền |
| `PricingService` | Tính giá theo chính sách |
| `InventoryReservationService` | Reserve/release tồn kho |
| `PlaceOrderHandler` | Điều phối use case |
| `IOrderRepository` | Lưu/truy xuất Order |
| `Result<T>` | Biểu diễn business failure dự kiến |

**Pattern/khái niệm cần cân nhắc**
- **Application Service/Command Handler:** điều phối use case.
- **Repository:** lưu/truy xuất aggregate.
- **Factory Method:** chỉ dùng nếu quy tắc khởi tạo Order đủ phức tạp.
- **Domain Events:** ví dụ `OrderPlaced`, `InventoryReserved`; chỉ cần phát sinh event trong domain, chưa publish RabbitMQ.
- **Unit of Work/Transaction boundary:** tìm hiểu ranh giới commit.
- **Saga/Process Manager:** đọc tổng quan cho workflow nhiều bước; chưa cần implement distributed saga.

**Câu hỏi thiết kế**
1. Vì sao handler không nên tự thực hiện mọi business rule?
2. `Order` có nên gọi `InventoryService` không?
3. Domain event khác integration event thế nào?
4. Nếu order và inventory nằm ở hai database/service khác nhau, transaction boundary thay đổi ra sao?
5. Vì sao Outbox Pattern hữu ích khi publish event sau khi lưu order?
6. Nếu client retry request do timeout, cần ý tưởng idempotency nào?

**Acceptance criteria**
- Handler chỉ điều phối, domain giữ business rules.
- Domain không phụ thuộc ASP.NET Core, EF Core hay RabbitMQ.
- Có thể thay fake dependencies trong unit tests.
- Không tạo order thành công nếu reserve thất bại.
- Có tests cho lỗi ở từng bước.
- Có ghi chú về transaction/compensation khi các bước không cùng transaction.

**Deliverable:** Place Order use case, unit tests và sequence diagram đơn giản.

## Bài thêm (nếu còn thời gian): Product Search & Discovery Module

**Thời gian: ≈ 3h.** Mở rộng từ Product Query Engine (Ngày 3). Bài này độc lập với các bài Phần 2 khác nên để cuối; có thể làm sau 7 ngày.

**Bối cảnh:** Catalog cần hỗ trợ tìm kiếm theo category, price, brand, tag, stock status và nhiều kiểu sắp xếp. Trong tương lai có thể có chính sách hiển thị khác nhau theo nhóm khách hàng.

Yêu cầu:
1. Tạo `ProductSearchCriteria` gom điều kiện tìm kiếm.
2. Tạo `IProductQueryService` và implementation.
3. Tách logic lọc thành các phần có trách nhiệm rõ ràng.
4. Thử thiết kế `IProductSpecification` để biểu diễn/kết hợp điều kiện nếu thấy cần.
5. Dùng `Func<Product,bool>` hoặc strategy object để thay đổi cách sắp xếp.
6. Không để API/controller biết chi tiết cách truy vấn.

**Pattern cần cân nhắc**
- **Specification:** đóng gói và kết hợp điều kiện nghiệp vụ/truy vấn.
- **Strategy:** thay đổi thuật toán sắp xếp hoặc chính sách hiển thị.
- **Repository vs Query Service:** phân biệt lưu/truy xuất aggregate với truy vấn đọc phức tạp.

Không bắt buộc dùng tất cả. Hãy bắt đầu đơn giản, sau đó chỉ thêm pattern nếu nó làm thiết kế rõ hơn.

**Acceptance criteria**
- Thêm tiêu chí tìm kiếm mới không khiến một method khổng lồ phình to.
- Có tests cho từng tiêu chí và tổ hợp tiêu chí.
- Có tests cho không có kết quả, page size không hợp lệ, min price lớn hơn max price.
- Giải thích được vì sao chọn hoặc không chọn từng pattern.

**Câu hỏi thiết kế**
1. Khi nào `ProductSearchCriteria` chỉ là DTO, khi nào nên dùng Specification?
2. Có cần `IProductRepository` chỉ để phục vụ tìm kiếm không?
3. Nếu chuyển từ in-memory sang database, phần nào nên thay đổi?
4. Vì sao `Func<Product,bool>` không phải lúc nào cũng chuyển được thành database query?

**Deliverable:** Product Query Engine có tests, `ProductSearchCriteria`, ghi chú ngắn về abstraction/pattern đã chọn.

---

# 4. Checklist hoàn thành

## Nền tảng
- [ ] Giải thích được value type và reference type khi gán và khi truyền tham số.
- [ ] Viết class tự bảo vệ dữ liệu bằng constructor, private setter và exception.
- [ ] Dùng `Dictionary` an toàn (`TryGetValue`); xử lý null bằng `?.`, `??`.
- [ ] Phân biệt `override` với `new`; interface với abstract class.
- [ ] Dùng đa hình để thêm hành vi mới mà không sửa code đang dùng nó.
- [ ] Viết unit test xUnit với `[Fact]`, `[Theory]`, `Assert.Throws`.

## C# fundamentals
- [ ] Tự viết generic repository và giải thích constraints.
- [ ] Hiểu delegate, lambda, `Func<>`, `Action<>`.
- [ ] Dùng LINQ và giải thích deferred execution.
- [ ] Phân biệt `IEnumerable<T>` và `IQueryable<T>` ở mức khái niệm.
- [ ] Hiểu `Task`, `async`, `await`, `WhenAll`.
- [ ] Truyền `CancellationToken`.
- [ ] Giới hạn concurrency bằng `SemaphoreSlim`.
- [ ] Dùng nullable reference types và pattern matching hợp lý.

## OOP & design
- [ ] Entity tự bảo vệ invariant.
- [ ] Value object bất biến và có validation.
- [ ] Phân biệt Entity và Value Object.
- [ ] Dùng composition và constructor injection.
- [ ] Hiểu Strategy và Specification qua bài toán thực tế.
- [ ] Biết khi nào State Pattern cần thiết, khi nào enum + methods là đủ.
- [ ] Application service/handler chỉ điều phối.
- [ ] Phân biệt domain event và integration event ở mức khái niệm.
- [ ] Hiểu transaction boundary, idempotency và Outbox ở mức kiến trúc.

## Chất lượng bài làm
- [ ] Tests cho happy path, edge cases và invalid state.
- [ ] Tests cho cancellation và exception.
- [ ] Test mô phỏng hai request cạnh tranh tồn kho.
- [ ] Giải thích được vì sao chọn từng abstraction/pattern.
- [ ] Có thể thay in-memory implementation bằng infrastructure thật mà không viết lại domain model.

---

# 5. Gợi ý cấu trúc solution

```text
Commerce.sln
├── src
│   ├── Commerce.Domain
│   │   ├── Catalog
│   │   ├── Ordering
│   │   ├── Inventory
│   │   ├── Pricing
│   │   └── Shared
│   ├── Commerce.Application
│   │   ├── Products
│   │   ├── Orders
│   │   └── Abstractions
│   └── Commerce.Infrastructure
│       └── InMemory
└── tests
    ├── Commerce.Domain.Tests
    └── Commerce.Application.Tests
```

Tạo ở Ngày 2, đặt ngoài vault (ví dụ `D:\Coding\CommerceCore`):

```powershell
mkdir D:\Coding\CommerceCore; cd D:\Coding\CommerceCore
dotnet new sln -n Commerce
dotnet new classlib -n Commerce.Domain -o src/Commerce.Domain
dotnet new classlib -n Commerce.Application -o src/Commerce.Application
dotnet new classlib -n Commerce.Infrastructure -o src/Commerce.Infrastructure
dotnet new xunit -n Commerce.Domain.Tests -o tests/Commerce.Domain.Tests
dotnet new xunit -n Commerce.Application.Tests -o tests/Commerce.Application.Tests
dotnet sln add (Get-ChildItem -Recurse -Filter *.csproj).FullName
dotnet add src/Commerce.Application reference src/Commerce.Domain
dotnet add src/Commerce.Infrastructure reference src/Commerce.Application
dotnet add tests/Commerce.Domain.Tests reference src/Commerce.Domain
dotnet add tests/Commerce.Application.Tests reference src/Commerce.Application src/Commerce.Infrastructure
```

Trong 7 ngày này, `Commerce.Infrastructure` chỉ cần fake/in-memory implementations. Chưa cần EF Core, ASP.NET Core, RabbitMQ hoặc Redis.

---

# 6. Self-review sau mỗi bài

Tự trả lời 5 câu hỏi:

1. **Correctness:** Business rule đúng ở happy path và edge cases chưa?
2. **Encapsulation:** Object có tự bảo vệ trạng thái hợp lệ không?
3. **Extensibility:** Thêm rule mới thì phải sửa bao nhiêu nơi?
4. **Testability:** Có thể test mà không cần database/network/message broker không?
5. **Trade-off:** Abstraction/pattern này giải quyết vấn đề thật hay chỉ làm code phức tạp hơn?

> **Tiêu chí thành công:** Không phải dùng được nhiều design patterns nhất. Mục tiêu là xây dựng Commerce Core có business rules rõ ràng, test được, có khả năng mở rộng và đủ sạch để sau này tích hợp ASP.NET Core, EF Core, RabbitMQ, Redis, Outbox và idempotency.
