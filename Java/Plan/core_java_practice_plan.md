# Core Java — Reading & Practice Plan (08–15/12)

**Mục tiêu:** Chuyển từ C# sang Java: củng cố OOP chuyên sâu và cơ chế JVM, nắm syntax Java 21, đọc chọn lọc *Core Java* (Horstmann) và áp dụng vào một Commerce Core thực tế, làm nền cho Enterprise eCommerce Backend bằng Spring Boot ở giai đoạn sau.

**Lộ trình 3 chặng**
1. **Nền tảng (Ngày 1–4):** Ngày 1–3 OOP chuyên sâu và cơ chế JVM (hỏi–đáp theo [[oop_learning_plan]]); Ngày 4 syntax Java (đọc lướt các chương cú pháp của *Core Java*), Maven và unit test JUnit.
2. **Sách + Phần 1 (Ngày 5–6):** đọc *Core Java* chọn lọc, làm bài *Apply the theory* tập trung trực tiếp vào kiến thức vừa đọc.
3. **Phần 2 (Ngày 7–8):** bài *Extend with OOP & Design Patterns* — mở rộng thành bài toán nghiệp vụ eCommerce, rèn OOP, SOLID và pattern.

Nguyên tắc: 40% đọc, 50% code, 10% giải thích/ghi chú. Đã biết C# → đọc sách theo kiểu **"chỗ nào khác C#"**, không đọc từ đầu tới cuối; phần đã học trong note OOP thì lướt. Không chạy theo số lượng design pattern; chỉ dùng abstraction khi nó giải quyết vấn đề cụ thể.

**Sách**
- *Core Java, Volume I — Fundamentals* và *Volume II — Advanced Features* (Cay Horstmann). Bản 13 viết cho Java 21; bản 14 viết tới Java 25 → bỏ qua phần Java 22–25 (danh sách ở `OOP/CLAUDE.md`).
- *Effective Java* (3rd, Joshua Bloch) — sách của giai đoạn 2. Trong plan này chỉ **đọc kèm** vài item khớp bài, không bắt buộc, không tính giờ.

## Lịch tổng quan

| Ngày | Ngày tháng | Chủ đề | Thời gian |
|---|---|---|---|
| 1–3 | 08–10/12 | Nền tảng 1 — OOP chuyên sâu & cơ chế JVM (bộ nhớ, boxing, equality, dispatch, GC) | ✅ khối 0–E và lab B–E xong (15/12) |
| 4 | 11/12 (T6) | Nền tảng 2 — Syntax Java, collections cơ bản, `Optional`, exception, Maven, JUnit; lab hoãn B/C/D | ≈ 7h30 |
| 5 | 12/12 (T7) | Generics, collections, lambda, Stream + Phần 1 | ≈ 7h15 |
| 6 | 13/12 (CN) | Concurrency, virtual thread, Java hiện đại cho domain modeling + Phần 1 | ≈ 7h15 |
| 7 | 14/12 (T2) | Phần 2 — Inventory Reservation Workflow | ≈ 6h |
| 8 | 15/12 (T3) | Phần 2 — Order Placement Use Case | ≈ 7h (+ ≈ 3h nếu làm Product Search) |

- Thời gian là ước tính cho một ngày học tập trung (đọc + code + ghi chú), chưa tính nghỉ giải lao.
- Một bài vượt quá 1,5 lần thời gian ước tính → dừng lại, ghi chỗ kẹt, hỏi Claude rồi đi tiếp. Đừng để một bài ăn hết cả ngày.
- Ngày 1–3 dự kiến 1 ngày, thực tế 3 ngày → mỗi ngày từ Ngày 4 có dòng **Nếu trễ**: cắt theo đúng thứ tự đó, phần bị cắt ghi vào mục **Hoãn** cuối file; không kéo dài ngày để bù.
- Số chương: *Core Java* bản 13, tập I: Ch 3 *Fundamental Programming Structures in Java*, Ch 4 *Objects and Classes*, Ch 5 *Inheritance*; tập II: Ch 1 *Streams*. Các chương khác ghi theo **tên chương** — đối chiếu mục lục sách đang đọc.

---

# 0. Bài toán xuyên suốt: Commerce Core

Xây dựng phần lõi nghiệp vụ của một hệ thống eCommerce. Khách hàng có thể tìm sản phẩm, xem giá/tồn kho, đặt hàng, thanh toán, nhận hàng hoặc hủy đơn. Hệ thống phải xử lý các tình huống thực tế như sản phẩm hết hàng, giá thay đổi, thanh toán thất bại, request gửi lặp và nhiều khách hàng cùng đặt sản phẩm cuối cùng.

Trong plan này, chỉ xây dựng domain/application logic thuần Java. Chưa cần Spring Boot, JPA/Hibernate, database, RabbitMQ hay Redis.

```text
com.commerce.domain
├── catalog       Product, ProductQueryService
├── pricing       Money, PricingService
├── inventory     StockItem, InventoryReservation
├── ordering      Order, OrderItem, OrderStatus
└── shared        Result, DomainException
```

**Nguyên tắc thiết kế**
- Dùng `BigDecimal` cho tiền (không dùng `double`); so sánh giá trị tiền bằng `compareTo`.
- Entity tự bảo vệ invariant: field `private`, không sinh getter/setter hàng loạt (Java không có property như C#).
- Ưu tiên composition và constructor injection.
- Tách business rules khỏi HTTP, database và message broker.
- Viết unit test cho happy path, edge cases và invalid state.
- Không tạo interface/pattern chỉ để “cho có”. Tên interface **không** có tiền tố `I` (`Discount`, không phải `IDiscount`).
- "Có thể không có" → trả `Optional<T>`, không trả `null`; không dùng `Optional` làm field hay tham số.

---

# Ngày 1–3 — OOP chuyên sâu & cơ chế JVM (08–10/12)

**Thời gian:** ✅ xong khối 0–E và lab B–E (15/12).

Học bằng hỏi–đáp với Claude, đi lần lượt từng mục trong [[oop_learning_plan]] (luật và quy ước ở `OOP/CLAUDE.md`). Code ví dụ và lab viết thành `Lab.java` (`class Lab { public static void main(String[] args) { … } }` ở trên, class khác khai báo top-level ở dưới), chạy `java Lab.java` bằng JDK 21.

| Khối | Trạng thái |
|---|---|
| 0. Nền móng OOP | ✅ |
| A. Type system & bộ nhớ | ✅ |
| B. Equality & immutability | ✅ — lab xong (15/12, `D:\Coding\Java_Practice`) |
| C. Dispatch & kế thừa | ✅ — lab xong (15/12, `D:\Coding\Java_Practice`) |
| D. Abstraction & thiết kế | ✅ — lab xong (15/12, `D:\Coding\Java_Practice`) |
| E. Vòng đời object | ✅ — lab xong (15/12) |

## Mục tiêu
- Giải thích được dữ liệu nằm ở đâu (frame trên stack, heap, Metaspace) và chuyện gì xảy ra khi gán, truyền tham số, boxing/unboxing.
- Phân biệt identity và equality; viết đúng `equals`/`hashCode`.
- Hiểu cơ chế dispatch: method nào được gọi, quyết định lúc compile hay runtime, vì sao (vtable / itable).
- Chọn interface, abstract class hay composition dựa trên lý do cụ thể.
- Hiểu GC làm gì, không làm gì, và vì sao cần `AutoCloseable` + try-with-resources.

## Lab E — Vòng đời object — ✅ xong (15/12)
1. Class `LogFileWriter implements AutoCloseable` in log khi tạo và khi `close()`. Mở 2 writer trong cùng một try-with-resources — đoán trước thứ tự đóng rồi mới chạy.
2. Thân `try` ném exception, `close()` cũng ném exception — exception nào bay ra ngoài, cái còn lại nằm ở đâu (`getSuppressed()`)?
3. Quên `close()` một `BufferedWriter` rồi đọc lại file, xoá file — chuyện gì xảy ra (câu E.2)?

**Câu hỏi:** GC có tự đóng file/connection cho bạn không? Một `static List` cứ thêm phần tử mãi thì sao?

## Kiểm tra nhanh cuối khối OOP
Claude ra 6–8 câu xoay quanh 5 khối, ưu tiên các dòng "→ hỏi lại" trong Nhật ký học của [[oop_learning_plan]]. Có thể thay bằng đề ở Test-vault: `tests/2026-12-10/1128_nen-mong-oop-type-system-bo-nho-equality` (chưa làm).

**Deliverable:** note khối E, lab E, tick xong khối E trong [[oop_learning_plan]].

---

# Ngày 4 — Syntax Java, Maven & Unit test (11/12)

**Thời gian: ≈ 7h30**

| Hoạt động | Thời gian |
|---|---|
| Bài 0 — Cài JDK 21, IntelliJ, tạo project Maven | 30' |
| Đọc lướt *Core Java* tập I: cú pháp, class, kế thừa, exception + JUnit | 2h |
| ~~Lab hoãn B, C, D~~ ✅ xong 15/12 | — |
| Bài 1 — Product | 45' |
| Bài 2 — Cart | 1h |
| Bài 3 — Discount | 45' |
| Bài 4 — Unit test JUnit | 1h15 |
| Kiểm tra nhanh cuối ngày, ghi chú | 30' |

## Mục tiêu
- Viết class tự bảo vệ dữ liệu theo cách của Java: field `private final`, constructor validate, getter khi thật cần; `record` cho dữ liệu bất biến.
- Dùng `List`, `Map` đúng cách; xử lý "không có" bằng `Optional`, `Map.getOrDefault`, `Objects.requireNonNull` (Java không có `?.`, `??`).
- Phân biệt checked và unchecked exception; chọn exception chuẩn (`IllegalArgumentException`, `IllegalStateException`).
- Áp dụng đa hình và composition vào bài toán domain.
- Tạo project Maven và viết unit test JUnit — chuẩn bị cho Ngày 5–8.

## Bài 0. Cài đặt
```powershell
winget install EclipseAdoptium.Temurin.21.JDK
winget install JetBrains.IntelliJIDEA.Community
```
1. Mở terminal mới: `java -version` phải ra 21.
2. IntelliJ: *New Project* → *Maven*, JDK 21, GroupId `com.commerce`, ArtifactId `commerce-core`, đặt ở `D:\Coding\commerce-core-java` (ngoài vault).
3. Thay `pom.xml` bằng bản ở mục *5. Gợi ý cấu trúc project*.
4. Maven có sẵn trong IntelliJ: chạy test bằng nút ▶ cạnh class test, hoặc *Maven* tool window → *Lifecycle* → `test`. (winget không có gói Maven; cần `mvn` ở terminal thì tải zip ở maven.apache.org.)

Bài 1–3 viết thẳng vào project (package ở mục 5), Bài 4 viết test.

## Phần đọc — đọc theo kiểu "khác C# ở đâu"

| Chương (tập I) | Đọc gì | Mức độ |
|---|---|---|
| Ch 3 *Fundamental Programming Structures in Java* | `String` (immutable, text block, so sánh bằng `equals`), `switch` mới (`->`, switch expression), mảng, `var`, `BigDecimal`; không có `unsigned`, không có `struct` | Lướt |
| Ch 4 *Objects and Classes* | package và import, classpath, JAR; `record` (ôn B.5); static factory method | Lướt — class/object đã học ở khối 0 |
| Ch 5 *Inheritance* | method của `Object` (`equals`, `hashCode`, `toString`), `ArrayList` cơ bản, wrapper và autoboxing (ôn A.4), `enum`, varargs, `sealed` (ôn C.2) | Lướt — bỏ reflection |
| *Exceptions, Assertions, and Logging* | checked và unchecked, `throws`, try-with-resources, chained exception | Đọc kỹ phần exception; lướt assertion, logging |
| JUnit User Guide (junit.org) | *Writing Tests*: annotation, assertion, parameterized test | Đọc mục cần cho Bài 4 |

Effective Java (đọc kèm): Item 10–11 (`equals`/`hashCode`), Item 17 (minimize mutability), Item 49 (check parameters), Item 69–72 (exception).

**API gom từ Ngày 1–3** — chưa luyện lúc hỏi–đáp OOP, luyện trong các bài dưới:
- `Collections.unmodifiableList` chỉ là view (list gốc đổi thì thấy); `List.copyOf` copy một lần và không sửa được (B.4) → Bài 2 yêu cầu 7.
- `Map.get` trả `null` khi không có key — unbox thẳng vào `int` thì `NullPointerException` (A.4) → Bài 2 yêu cầu 5.

**Lab hoãn từ Ngày 1–3** — ✅ xong (15/12, `D:\Coding\Java_Practice\LabB`, `LabC`, `LabD`):
- **Khối B (equality):** class `Money` (`BigDecimal amount`, `String currency`) chưa override gì: so sánh hai object cùng giá trị bằng `==` và `equals`. Override `equals`/`hashCode`, cho vào `HashSet<Money>`; rồi cố tình viết `hashCode` sai (trả số ngẫu nhiên) — `contains` còn đúng không? Viết lại thành `record Money(BigDecimal amount, String currency)`; so `new BigDecimal("1.0")` với `new BigDecimal("1.00")` trong hai `Money` — có `equals` không, sửa thế nào?
- **Khối C (dispatch):**
  1. Method `static` cùng chữ ký ở lớp cha và lớp con, gọi qua biến kiểu cha — chạy bản nào?
  2. In thứ tự `static { }`, field initializer, constructor của lớp cha và lớp con khi `new` lần 1 và lần 2.
  3. Constructor lớp cha gọi method overridable; lớp con override và dùng field được gán trong constructor của lớp con. Chạy — thấy gì?
  4. Downcast sai: so sánh `(Dog) animal` với `animal instanceof Dog d` khi object thật là `Cat`.
- **Khối D (abstraction):**
  1. `Square extends Rectangle`, cả hai có setter width/height. Viết hàm nhận `Rectangle`, đặt width 5, height 4, kiểm tra diện tích bằng 20, rồi truyền `Square` vào. Vì sao vỡ? Thiết kế lại.
  2. Đếm số phần tử từng được thêm bằng cách kế thừa `HashSet` (override `add` và `addAll`), thêm 3 phần tử bằng `addAll` — đếm ra mấy, vì sao? Làm lại bằng composition: bọc một `Set` bên trong.

## Bài 1. Product
Yêu cầu:
1. `Product` có `id` (`UUID`), `name`, `price` (`BigDecimal`), `stockQuantity`.
2. Bên ngoài đọc được tất cả nhưng không gán trực tiếp được.
3. `name` không rỗng; `price` và `stockQuantity` không âm — kiểm tra ngay trong constructor.
4. `changePrice(BigDecimal newPrice)`, `increaseStock(int quantity)`, `decreaseStock(int quantity)`; quantity phải > 0, không giảm quá tồn kho.
5. Dữ liệu sai → ném exception phù hợp: `IllegalArgumentException`, `IllegalStateException`; tham số `null` → `Objects.requireNonNull`.
6. Trong `main` của một class demo, thử cả trường hợp hợp lệ lẫn không hợp lệ; bắt exception và in message.

**Giải thích:** Vì sao không sinh setter cho mọi field? Khi nào ném `IllegalArgumentException`, khi nào ném `IllegalStateException`? `Product` nên là `class` hay `record` — vì sao?

## Bài 2. Cart
Yêu cầu:
1. `CartItem` gồm `Product` và `quantity`, chỉ đọc; `quantity` > 0. Dùng `record` được không?
2. `Cart` lưu item trong `private final Map<UUID, CartItem>` (key là id sản phẩm).
3. `addItem(Product product, int quantity)`: sản phẩm đã có thì cộng dồn (tạo `CartItem` mới thay vào); không thêm vượt quá `stockQuantity`. Thử viết bằng `Map.merge`.
4. `removeItem(UUID productId)` trả `boolean` cho biết có xóa được không.
5. `getQuantity(UUID productId)` trả 0 nếu chưa có — không để `null` lọt ra ngoài; thử 2 cách: `get` + kiểm `null`, và `Optional.ofNullable(...).map(...).orElse(0)`.
6. `subtotal()` = tổng `price × quantity` (`multiply`, `add` của `BigDecimal`), dùng vòng `for` (chưa dùng Stream).
7. Bên ngoài chỉ đọc danh sách item: thử trả `Collections.unmodifiableCollection(...)` và `List.copyOf(...)` — khác nhau thế nào khi cart thay đổi sau đó?
8. Viết `Optional<Product> findByName(List<Product> products, String name)`; chỗ gọi in kết quả bằng `map` / `orElse`, không gọi `get()` trần.

**Giải thích:** Vì sao không public thẳng `Map`? `map.get` khác indexer / `TryGetValue` của C# thế nào? `Optional` thay `?.` và `??` của C# ra sao, vì sao không dùng `Optional` làm field?

## Bài 3. Discount — đa hình & composition
**Bối cảnh:** Giỏ hàng cần áp dụng nhiều kiểu giảm giá. Thêm kiểu giảm giá mới không được sửa `Cart`.

Yêu cầu:
1. Interface `Discount` với `BigDecimal calculateDiscount(BigDecimal subtotal)` — trả số tiền được giảm.
2. Implement `NoDiscount`, `PercentageDiscount` (0–100%), `FixedAmountDiscount`.
3. Số tiền giảm không vượt quá subtotal; tổng sau giảm không âm.
4. `Cart` có `calculateTotal(Discount discount)`; `Cart` chỉ biết `Discount`, không biết lớp cụ thể.
5. Thêm `MinimumSpendDiscount` (giảm X khi subtotal ≥ Y) mà không sửa `Cart`.
6. Viết lại bằng `abstract class AbstractDiscount` gom phần dùng chung (ví dụ chặn số tiền giảm không vượt subtotal). So sánh với bản interface, ghi 3–5 dòng nhận xét.

**Câu hỏi thiết kế**
1. Vì sao `Cart` nhận `Discount` thay vì `if ("percent".equals(type)) ... else if ...`?
2. Interface hay abstract class hợp hơn cho Discount? Dùng cả hai cùng lúc được không?
3. Trong bài này, đâu là composition ("có một"), đâu là kế thừa ("là một")?
4. Lambda `subtotal -> BigDecimal.ZERO` thay được `NoDiscount` không — vì sao? Nếu đổi thành `sealed interface Discount permits …` thì yêu cầu 5 còn làm được không sửa code không?

## Bài 4. Unit test JUnit
1. Kiểm package: `Product` ở `com.commerce.domain.catalog`, `Cart`/`CartItem` ở `com.commerce.domain.ordering`, discount ở `com.commerce.domain.pricing`.
2. Test đặt ở `src/test/java`, cùng package với class được test.
3. Viết tests: happy path, dữ liệu sai (`assertThrows`), `@ParameterizedTest` + `@CsvSource` cho nhiều mức giảm giá.
4. Chạy test xanh.

**Câu hỏi:** `@Test` khác `@ParameterizedTest` thế nào (so với `[Fact]` / `[Theory]`)? Đặt tên test thế nào để đọc tên là hiểu đang kiểm tra gì? Vì sao test cùng package nhưng nằm ở thư mục `src/test/java` riêng?

**Nếu trễ:** bỏ lab hoãn khối D (đã làm bằng câu hỏi D.3, D.4) → bỏ yêu cầu 6 của Bài 3 → Bài 4 chỉ test `Product` và Discount.

## Kiểm tra nhanh cuối ngày
Claude ra 6–8 câu kiểu bài kiểm tra đầu vào, làm không tra cứu. Còn hổng mảng nào → dành 30' đầu Ngày 5 vá trước khi đọc sách.

**Deliverable:** `Lab.java` cho lab B, C, D; project `commerce-core` có `Product`, `Cart`, Discount (2 phiên bản), tests chạy xanh; ghi chú so sánh interface và abstract class.

---

# Ngày 5 — Generics, Collections, Lambda & Stream (12/12)

**Thời gian: ≈ 7h15**

| Hoạt động | Thời gian |
|---|---|
| Đọc *Interfaces, Lambda Expressions, and Inner Classes* (phần lambda, inner class) | 45' |
| Đọc *Generic Programming* | 45' |
| Đọc *Collections* | 45' |
| Đọc tập II Ch 1 *Streams* | 1h15 |
| Bài 1 — Generic Repository | 1h |
| Bài 2 — Product Query Engine | 1h30 |
| Bài 3 — Lazy Stream Lab | 45' |
| Ghi chú, trả lời câu hỏi | 30' |

## Mục tiêu
- Viết generic type/method, dùng bound và wildcard (`? extends`, `? super`); biết các giới hạn do erasure.
- Hiểu lambda, method reference và functional interface chuẩn: `Function`, `Predicate`, `Supplier`, `Consumer`, `BiFunction`.
- Chọn đúng collection (`ArrayList`, `HashMap`, `HashSet`, `TreeMap`, `ArrayDeque`); phân biệt view với bản copy.
- Dùng Stream API: `filter`, `map`, `flatMap`, `sorted`, `collect`, `groupingBy`; hiểu lazy evaluation và stream chỉ dùng được một lần.
- Tạo được API truy vấn sản phẩm có thể mở rộng.

## Phần đọc
- ***Interfaces, Lambda Expressions, and Inner Classes*** (tập I): đọc kỹ lambda, functional interface, method reference, biến bị capture (ôn A.2: chỉ capture biến effectively final); inner class — phân biệt inner class (giữ reference tới object bên ngoài) với static nested class. Phần interface đã học ở D.1 → lướt; anonymous class lướt.
- ***Generic Programming*** (tập I): đọc kỹ generic method, bound, wildcard, các hạn chế do erasure (không `new T()`, không `instanceof List<String>`, không tạo mảng generic — cơ chế đã học ở A.5). Lướt reflection và generics.
- ***Collections*** (tập I): đọc kỹ cây interface `Collection` / `List` / `Set` / `Queue` / `Deque` / `Map`, cách chọn implementation, view và wrapper (ôn B.4), sequenced collections (Java 21: `getFirst`, `reversed`). Lướt thuật toán, legacy collections (`Vector`, `Hashtable`).
- ***Streams*** (tập II, Ch 1): đọc kỹ tạo stream, `filter` / `map` / `flatMap`, `Optional`, `collect` + `Collectors` (`toMap`, `groupingBy`, `partitioningBy`), primitive stream (`IntStream`). Lướt parallel stream.

Ghi lại phần chưa rõ để hỏi.

Effective Java (đọc kèm): Item 26 (raw types), Item 28 (lists over arrays), Item 31 (bounded wildcards — PECS), Item 42–46 (lambda, method reference, functional interface chuẩn, dùng stream có chừng mực, hàm không side effect trong stream).

**Câu hỏi mang theo khi đọc**
1. Vì sao `List<String>` không gán được cho `List<Object>` nhưng gán được cho `List<? extends Object>`? C# khai báo variance ở interface (`IEnumerable<out T>`) — Java đặt variance ở đâu?
2. Stream pipeline thực sự chạy lúc nào? Gọi terminal operation lần 2 trên cùng một stream thì sao (C# enumerate lại `IEnumerable` được)?
3. Java không có expression tree như `Expression<Func<…>>` — `Predicate<Product>` có dịch được thành SQL không? Vậy JPA làm truy vấn động bằng cách nào (tìm hiểu tên: Criteria API, Spring Data `Specification`)?
4. Static field trong `Repo<T>` được chia sẻ hay tách riêng giữa `Repo<Order>` và `Repo<Product>`? C# thì sao, vì sao khác (A.5)?

## Phần 1 — Apply the theory

### Bài 1. Generic Repository in Memory
Tạo abstraction lưu và truy xuất object có định danh.

Yêu cầu:
1. Interface `Entity` với `UUID id()`.
2. Interface `Repository<T extends Entity>`.
3. Implement `InMemoryRepository<T extends Entity>`.
4. Có `add`, `findById` (trả `Optional<T>`), `findAll`, `remove`.
5. Không cho phép thêm hai entity trùng id.
6. Không tìm thấy: trả `Optional.empty()` hay ném exception — chọn và giải thích.
7. Viết một method dùng wildcard, ví dụ `addAll(Collection<? extends T> items)`.
8. Viết unit tests cho happy path và edge cases.

**Kiến thức cần vận dụng:** generic type và bound, `Optional`, `List.copyOf` cho `findAll`. Giải thích repository in-memory khác repository database thế nào.

### Bài 2. Product Query Engine
Mở rộng `Product` từ Ngày 4 thành gồm `id`, `name`, `category`, `price`, `stockQuantity`, `active`.

Implement:
1. Lọc theo category và khoảng giá.
2. Chỉ lấy sản phẩm active, còn hàng.
3. Sắp xếp theo giá tăng/giảm hoặc tên: `Comparator.comparing(...).thenComparing(...)`, `reversed()`.
4. Phân trang bằng `skip` / `limit`.
5. Java không có extension method → viết tiện ích dạng static method hoặc class `ProductQuery` gọi nối (fluent); so sánh với extension method của C#.
6. Đếm số sản phẩm theo category bằng `Collectors.groupingBy` + `counting()`.
7. Viết lại một truy vấn bằng vòng `for` thuần, so sánh độ dễ đọc.

**Kiến thức cần vận dụng:** `Predicate<T>` (cả `and` / `or` / `negate`), `Function`, `Comparator`, Stream API.

### Bài 3. Lazy Stream Lab
1. Tạo stream từ một `ArrayList` có `filter` + `map`, in log trong lambda, nhưng chưa gọi terminal operation — có dòng log nào không?
2. Thêm phần tử vào list nguồn rồi mới gọi terminal operation — stream có thấy phần tử mới không?
3. Gọi terminal operation lần 2 trên cùng stream — chuyện gì xảy ra?
4. So sánh với lưu kết quả bằng `toList()` rồi sửa list nguồn.
5. Java không có `yield return`: viết `Countdown implements Iterable<Integer>` (tự viết `Iterator`), rồi viết lại bằng `Stream.iterate(seed, hasNext, next)`.

**Câu hỏi:** Vì sao gọi là lazy? Stream khác `IEnumerable` + LINQ ở chỗ nào? Lazy có thể gây bug/performance issue trong trường hợp nào?

**Nếu trễ:** bỏ parallel stream và phần inner class → bỏ yêu cầu 6–7 của Bài 2 → bỏ yêu cầu 5 của Bài 3.

**Deliverable:** Generic repository, Product Query Engine có tests, lazy stream lab, ghi chú trả lời các câu hỏi.

---

# Ngày 6 — Concurrency, Virtual Threads & Java hiện đại (13/12)

**Thời gian: ≈ 7h15**

| Hoạt động | Thời gian |
|---|---|
| Đọc *Concurrency* (tập I) | 2h |
| Ôn Java hiện đại cho domain modeling: `record`, `enum`, `sealed`, `switch` pattern matching | 30' |
| Bài 1 — Async Product Service | 1h |
| Bài 2 — Concurrent Product Aggregator | 45' |
| Bài 3 — Bounded Concurrency | 1h |
| Bài 4 — Order Domain Model & `Result<T>` | 1h30 |
| Ghi chú | 30' |

## Mục tiêu
- Hiểu thread, race condition, `synchronized` / `ReentrantLock`, collection thread-safe (`ConcurrentHashMap`).
- Dùng `ExecutorService` thay vì tự tạo thread; `Future` và `CompletableFuture` (gần với `Task` của C#).
- Hiểu virtual thread (Java 21): viết code blocking mà vẫn chạy được rất nhiều tác vụ; bẫy pinning khi chặn trong `synchronized`.
- Java không có `async`/`await`, không có `CancellationToken`: huỷ bằng `Future.cancel(true)` / interrupt và code phải tự kiểm tra (cooperative); timeout bằng `orTimeout` / `get(timeout, unit)`.
- Giới hạn concurrency bằng `Semaphore`.
- Mô hình hoá domain bằng `record`, `enum`, `sealed interface` + `switch` pattern matching.

## Phần đọc
- ***Concurrency*** (tập I): đọc kỹ task và thread, race condition, lock / `synchronized`, thread-safe collections, `Callable` / `Future`, executor, `CompletableFuture`, virtual threads (nếu bản sách không có thì đọc JEP 444 *Virtual Threads*). Lướt `volatile`, `ThreadLocal`, phần về process.
- **Java hiện đại:** ôn note OOP B.5 (`record`), C.2 (`sealed`), C.3 và C.6 (`switch` theo kiểu, record pattern), phần `enum` ở Ch 5.
- Không dùng `StructuredTaskScope` (preview ở Java 21).

Effective Java (đọc kèm): Item 55 (`Optional`), Item 78 (synchronize shared mutable data), Item 80 (executors, tasks, streams thay thread), Item 81 (concurrency utilities thay `wait`/`notify`).

## Phần 1 — Apply the theory

### Bài 1. Async Product Service
Mô phỏng external catalog service:

```java
public interface ProductClient {
    CompletableFuture<Optional<Product>> getById(UUID productId);
}
```

Yêu cầu:
1. Fake client mô phỏng network latency (`CompletableFuture.supplyAsync` + `Thread.sleep`, hoặc `CompletableFuture.delayedExecutor`).
2. Tạo `ProductService` gọi client; xử lý not found, exception (`exceptionally` / `handle`) và timeout (`orTimeout`).
3. Huỷ: thử `future.cancel(true)` — fake client có dừng thật không? Viết thêm bản blocking `Optional<Product> getById(UUID id) throws InterruptedException` chạy trên virtual thread, huỷ bằng interrupt.
4. Viết tests cho success, not found, exception và timeout.

**Giải thích:** `CompletableFuture` so với `Task` của C#; exception nằm ở đâu khi một stage fail (`CompletionException`); vì sao tránh `join()` / `get()` trên thread platform đang phục vụ request (giống `.Result` của C#) — virtual thread thay đổi điều đó thế nào?

### Bài 2. Concurrent Product Aggregator
Một trang chi tiết sản phẩm cần lấy dữ liệu từ:
- Catalog Service — thông tin sản phẩm.
- Inventory Service — tồn kho.
- Pricing Service — giá hiện tại.

Yêu cầu:
1. Implement ba service giả lập với latency khác nhau.
2. Viết phiên bản gọi tuần tự.
3. Viết phiên bản song song bằng `CompletableFuture.allOf` (hoặc `thenCombine`).
4. Viết phiên bản song song bằng code blocking trên `Executors.newVirtualThreadPerTaskExecutor()` (`submit` 3 task rồi `get`).
5. Đo và so sánh thời gian ba cách.
6. Một service ném exception: hai service còn lại có tự dừng không?

**Giải thích:** `allOf` chờ gì; task chạy trên thread nào (common pool hay executor truyền vào); vì sao code blocking trên virtual thread dễ đọc hơn chuỗi `thenCompose`?

### Bài 3. Bounded Concurrency
Một job kiểm tra trạng thái 100 sản phẩm từ external service, nhưng phải giới hạn tối đa 5 request đồng thời.

Yêu cầu:
1. Tạo 100 task chạy trên virtual thread executor.
2. Dùng `Semaphore(5)` giới hạn concurrency (`acquire`, `release` trong `finally`).
3. Theo dõi số task chạy cùng lúc bằng `AtomicInteger`, ghi lại giá trị lớn nhất.
4. Xử lý lỗi từng item độc lập.
5. Hỗ trợ huỷ: `shutdownNow()` — task đang chờ `acquire` và task đang chạy phản ứng thế nào với interrupt?
6. Test xác nhận không vượt giới hạn.

**Giải thích:** concurrency và parallelism; vì sao với virtual thread thì giới hạn bằng `Semaphore` chứ không bằng pool 5 thread; vì sao đếm bằng `AtomicInteger` mà không dùng `count++` trên `int`?

### Bài 4. Order Domain Model & `Result<T>`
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
1. `OrderStatus` là `enum`; `OrderItem` là `record` (quantity > 0, `BigDecimal unitPrice`).
2. Tạo order từ danh sách items (giữ bằng `List.copyOf`); không cho phép order rỗng hoặc quantity <= 0.
3. Không sửa items sau khi order đã confirm.
4. Implement `confirm()`, `markAsPaid()`, `ship()`, `cancel()`; chuyển trạng thái sai → `IllegalStateException`. Dùng switch expression trên `OrderStatus`.
5. Tạo `sealed interface Result<T> permits Success, Failure` với `record Success<T>(T value)` và `record Failure<T>(String code, String message)`; áp dụng vào `confirm` hoặc reserve; bên gọi xử lý bằng `switch` pattern matching, không có `default`.
6. Tests cho transition hợp lệ / không hợp lệ và cho `Result`.

**Giải thích:** vì sao `switch` trên `sealed interface` không cần `default`, và được lợi gì khi sau này thêm loại kết quả mới; business error và technical exception; khi nào trả `Result<T>`, khi nào throw?

**Nếu trễ:** Bài 4 chuyển sang đầu Ngày 7 (Phần 2 cần `Result<T>`) → bỏ yêu cầu 4 của Bài 2 → bỏ phần blocking của Bài 1.

**Deliverable:** Async Product Service, Aggregator, bounded concurrency runner, Order domain, `Result<T>` và tests.

---

# Ngày 7 — Phần 2: Inventory Reservation Workflow (14/12)

**Thời gian: ≈ 6h**

| Hoạt động | Thời gian |
|---|---|
| Đọc lại yêu cầu, phác thiết kế (state transition, các class) | 45' |
| `InventoryReservation` + state transition + tests | 1h30 |
| `java.time.Clock`, expiry + tests | 45' |
| `InventoryReservationService` + lock + concurrency test | 1h30 |
| Câu hỏi thiết kế, ghi chú in-process vs multi-instance | 1h |
| Self-review | 30' |

Dùng lại: lock / `Semaphore` (Ngày 6), `Result<T>` (Ngày 6).

**Bối cảnh:** Tồn kho sản phẩm A chỉ còn 1. Hai khách hàng đồng thời đặt A. Hệ thống không được xác nhận cả hai đơn.

Yêu cầu nghiệp vụ:
1. Có thể kiểm tra và reserve số lượng.
2. Không reserve vượt quá tồn kho khả dụng.
3. Có thể release reservation khi đơn bị hủy/thanh toán thất bại.
4. Reservation có trạng thái `PENDING`, `CONFIRMED`, `RELEASED`, `EXPIRED`.
5. Không cho phép chuyển trạng thái sai.
6. Mô phỏng hai request cùng reserve item cuối cùng.

**Thiết kế đề xuất**
- `InventoryReservation`: entity bảo vệ state transition.
- `InventoryRepository`: abstraction truy cập tồn kho.
- `ReservationPolicy`: policy nếu có nhiều quy tắc reservation.
- `java.time.Clock`: inject qua constructor để test expiry (`Clock.fixed`, `Clock.offset`) — Java có sẵn, không cần tự viết `IClock` như bên C#.
- `InventoryReservationService`: điều phối use case.

**Pattern/khái niệm cần cân nhắc**
- **Strategy:** thay đổi reservation policy (ví dụ giữ hàng 10 hay 15 phút).
- **State Pattern:** cân nhắc nếu state behavior phức tạp; `enum` + methods có thể đủ nếu chỉ có vài transition.
- **Dependency Injection:** inject repository, clock, policy qua constructor.
- **Optimistic concurrency/locking:** hiểu vì sao check-then-update không an toàn.

**Phạm vi:** Đầu tiên mô phỏng trong một process bằng `synchronized` hoặc `ReentrantLock` (chạy trên virtual thread ở Java 21 thì nhớ bẫy pinning của `synchronized`). Concurrency test: hai task cùng chờ một `CountDownLatch` rồi cùng reserve đơn vị cuối, chạy lặp bằng `@RepeatedTest`. Sau đó ghi chú vì sao in-memory lock không bảo vệ được nhiều application instances; database transaction/concurrency control xử lý vấn đề ở shared storage. Chưa cần distributed lock hoặc database thật.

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
4. `Clock` giúp test expiry thế nào? Vì sao không gọi thẳng `Instant.now()` trong entity?
5. Nếu publish `InventoryReserved` qua RabbitMQ, vì sao không publish trước khi reservation được commit?

**Deliverable:** Inventory Reservation model/service, tests và ghi chú về giới hạn in-memory locking.

---

# Ngày 8 — Phần 2: Order Placement Use Case (15/12)

**Thời gian: ≈ 7h** (+ ≈ 3h nếu làm thêm Product Search)

| Hoạt động | Thời gian |
|---|---|
| Phác flow và sequence diagram | 45' |
| `Money` + `PricingService` + tests | 1h |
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

**Money + PricingService** (làm trước handler):
1. `record Money(BigDecimal amount, Currency currency)` (`java.util.Currency`): không âm, chuẩn hoá scale trong compact constructor để `equals` đúng (lab B, Ngày 4).
2. `PricingService` tính subtotal, áp dụng discount (`Discount` của Ngày 4), shipping fee, tax, grand total.
3. Tests cho edge cases (giảm quá subtotal, tiền âm, khác currency).

Yêu cầu use case:
1. Tạo `PlaceOrderCommand` (`record`).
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
| `OrderRepository` | Lưu/truy xuất Order |
| `Result<T>` | Biểu diễn business failure dự kiến |

**Pattern/khái niệm cần cân nhắc**
- **Application Service/Command Handler:** điều phối use case.
- **Repository:** lưu/truy xuất aggregate.
- **Factory Method:** chỉ dùng nếu quy tắc khởi tạo Order đủ phức tạp.
- **Domain Events:** ví dụ `OrderPlaced`, `InventoryReserved` (`record`); chỉ cần phát sinh event trong domain, chưa publish RabbitMQ.
- **Unit of Work/Transaction boundary:** tìm hiểu ranh giới commit.
- **Saga/Process Manager:** đọc tổng quan cho workflow nhiều bước; chưa cần implement distributed saga.

**Câu hỏi thiết kế**
1. Vì sao handler không nên tự thực hiện mọi business rule?
2. `Order` có nên gọi `InventoryReservationService` không?
3. Domain event khác integration event thế nào?
4. Nếu order và inventory nằm ở hai database/service khác nhau, transaction boundary thay đổi ra sao?
5. Vì sao Outbox Pattern hữu ích khi publish event sau khi lưu order?
6. Nếu client retry request do timeout, cần ý tưởng idempotency nào?

**Acceptance criteria**
- Handler chỉ điều phối, domain giữ business rules.
- Domain không phụ thuộc Spring, JPA hay RabbitMQ.
- Có thể thay fake dependencies trong unit tests.
- Không tạo order thành công nếu reserve thất bại.
- Có tests cho lỗi ở từng bước.
- Có ghi chú về transaction/compensation khi các bước không cùng transaction.

**Deliverable:** `Money`, `PricingService`, Place Order use case, unit tests và sequence diagram đơn giản.

## Bài thêm (nếu còn thời gian): Product Search & Discovery Module

**Thời gian: ≈ 3h.** Mở rộng từ Product Query Engine (Ngày 5). Bài này độc lập với các bài Phần 2 khác nên để cuối; có thể làm sau plan.

**Bối cảnh:** Catalog cần hỗ trợ tìm kiếm theo category, price, brand, tag, stock status và nhiều kiểu sắp xếp. Trong tương lai có thể có chính sách hiển thị khác nhau theo nhóm khách hàng.

Yêu cầu:
1. Tạo `ProductSearchCriteria` (`record`) gom điều kiện tìm kiếm.
2. Tạo `ProductQueryService` (interface) và implementation.
3. Tách logic lọc thành các phần có trách nhiệm rõ ràng.
4. Thử thiết kế `ProductSpecification` để biểu diễn/kết hợp điều kiện nếu thấy cần — so với dùng thẳng `Predicate<Product>` (đã có `and` / `or` / `negate`).
5. Dùng `Comparator<Product>` hoặc strategy object để thay đổi cách sắp xếp.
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
2. Có cần `ProductRepository` chỉ để phục vụ tìm kiếm không?
3. Nếu chuyển từ in-memory sang database, phần nào nên thay đổi?
4. Vì sao `Predicate<Product>` không chuyển được thành database query? Spring Data JPA `Specification` giải quyết thế nào (giai đoạn 3)?

**Deliverable:** `ProductSearchCriteria`, query service có tests, ghi chú ngắn về abstraction/pattern đã chọn.

---

# 4. Checklist hoàn thành

## Nền tảng
- [ ] Giải thích được kiểu nguyên thuỷ và reference type khi gán và khi truyền tham số (Java luôn truyền by value).
- [ ] Giải thích được boxing/unboxing: khi nào xảy ra, cache `Integer`, unbox `null`; vì sao không có `List<int>`.
- [ ] Viết đúng `equals`/`hashCode`; phân biệt identity với equality; bẫy `==` trên `String` và `Integer`.
- [ ] Giải thích static dispatch và dynamic dispatch; nguy cơ gọi method overridable trong constructor.
- [ ] Biết GC làm gì và không làm gì; dùng `AutoCloseable` + try-with-resources đúng chỗ.
- [ ] Viết class tự bảo vệ dữ liệu bằng constructor, field `private final` và exception.
- [ ] Dùng `Map` an toàn, không để `null` lọt ra ngoài; dùng `Optional` đúng chỗ.
- [ ] Phân biệt checked với unchecked exception; interface với abstract class.
- [ ] Dùng đa hình để thêm hành vi mới mà không sửa code đang dùng nó.
- [ ] Viết unit test JUnit với `@Test`, `@ParameterizedTest`, `assertThrows`.

## Java fundamentals
- [ ] Tự viết generic repository và giải thích bound, wildcard (PECS).
- [ ] Hiểu lambda, method reference, `Function`, `Predicate`, `Supplier`, `Consumer`.
- [ ] Dùng Stream API và giải thích lazy evaluation, stream chỉ dùng một lần.
- [ ] Giải thích vì sao `Predicate` không dịch được thành SQL (Java không có expression tree).
- [ ] Hiểu `ExecutorService`, `Future`, `CompletableFuture`, `allOf`.
- [ ] Huỷ tác vụ bằng interrupt / `cancel`; đặt timeout.
- [ ] Dùng virtual thread và biết bẫy pinning của `synchronized` ở Java 21.
- [ ] Giới hạn concurrency bằng `Semaphore`.
- [ ] Dùng `record`, `enum`, `sealed` + `switch` pattern matching hợp lý.

## OOP & design
- [ ] Entity tự bảo vệ invariant.
- [ ] Value object bất biến và có validation.
- [ ] Phân biệt Entity và Value Object.
- [ ] Dùng composition và constructor injection.
- [ ] Hiểu Strategy và Specification qua bài toán thực tế.
- [ ] Biết khi nào State Pattern cần thiết, khi nào `enum` + methods là đủ.
- [ ] Application service/handler chỉ điều phối.
- [ ] Phân biệt domain event và integration event ở mức khái niệm.
- [ ] Hiểu transaction boundary, idempotency và Outbox ở mức kiến trúc.

## Chất lượng bài làm
- [ ] Tests cho happy path, edge cases và invalid state.
- [ ] Tests cho huỷ (interrupt), timeout và exception.
- [ ] Test mô phỏng hai request cạnh tranh tồn kho.
- [ ] Giải thích được vì sao chọn từng abstraction/pattern.
- [ ] Có thể thay in-memory implementation bằng infrastructure thật mà không viết lại domain model.

---

# 5. Gợi ý cấu trúc project

```text
commerce-core/                         D:\Coding\commerce-core-java (ngoài vault)
├── pom.xml
└── src
    ├── main/java/com/commerce
    │   ├── domain
    │   │   ├── catalog
    │   │   ├── ordering
    │   │   ├── inventory
    │   │   ├── pricing
    │   │   └── shared
    │   ├── application
    │   │   ├── products
    │   │   ├── orders
    │   │   └── port              (interface repository, client…)
    │   └── infrastructure
    │       └── inmemory
    └── test/java/com/commerce
        ├── domain
        └── application
```

- Bên C# tách 3 project để compiler chặn phụ thuộc ngược; Java làm việc đó bằng Maven multi-module (`commerce-domain`, `commerce-application`…). Plan này dùng 1 module và giữ chiều phụ thuộc bằng package: `domain` không import `application` hay `infrastructure`. Tách module khi sang Spring Boot.
- Trong plan này `infrastructure` chỉ cần fake/in-memory implementations. Chưa cần Spring Boot, JPA, RabbitMQ hoặc Redis.

`pom.xml` (đã chạy thử 10/12: Maven 3.9.16 + JDK 21, test thường và parameterized test đều xanh):

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.commerce</groupId>
    <artifactId>commerce-core</artifactId>
    <version>0.1.0-SNAPSHOT</version>

    <properties>
        <maven.compiler.release>21</maven.compiler.release>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>

    <dependencyManagement>
        <dependencies>
            <dependency>
                <groupId>org.junit</groupId>
                <artifactId>junit-bom</artifactId>
                <version>6.1.3</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>
        </dependencies>
    </dependencyManagement>

    <dependencies>
        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-surefire-plugin</artifactId>
                <version>3.6.1</version>
            </plugin>
        </plugins>
    </build>
</project>
```

`maven.compiler.release` = 21 → javac chặn cú pháp và API sau Java 21, kể cả khi máy cài JDK mới hơn.

---

# 6. Self-review sau mỗi bài

Tự trả lời 5 câu hỏi:

1. **Correctness:** Business rule đúng ở happy path và edge cases chưa?
2. **Encapsulation:** Object có tự bảo vệ trạng thái hợp lệ không?
3. **Extensibility:** Thêm rule mới thì phải sửa bao nhiêu nơi?
4. **Testability:** Có thể test mà không cần database/network/message broker không?
5. **Trade-off:** Abstraction/pattern này giải quyết vấn đề thật hay chỉ làm code phức tạp hơn?

> **Tiêu chí thành công:** Không phải dùng được nhiều design patterns nhất. Mục tiêu là xây dựng Commerce Core có business rules rõ ràng, test được, có khả năng mở rộng và đủ sạch để sau này tích hợp Spring Boot, JPA/Hibernate, RabbitMQ, Redis, Outbox và idempotency.

---

# Hoãn

Phần bị cắt theo dòng **Nếu trễ** của từng ngày — ghi kèm ngày cắt.
