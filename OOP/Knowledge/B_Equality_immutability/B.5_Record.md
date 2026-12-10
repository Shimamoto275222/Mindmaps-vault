# B.5 `record`

Liên quan: [[oop_learning_plan]] · Trước: [[B.4_Immutability]] · Sau: [[C.1_Static_dispatch_va_dynamic_dispatch]] · Nền: [[B.1_Identity_va_equality]], [[B.2_Contract_equals_hashCode]]

> - `record` (Java 16) = cách khai báo ngắn cho **class chỉ chứa dữ liệu**.
> - Một dòng `record Money(long amount, String currency) {}` → javac sinh:
>   - class **`final`** ngầm, lớp cha `java.lang.Record`.
>   - field **`private final`** + **canonical constructor** + accessor `amount()` / `currency()` (không phải `getAmount`).
>   - `equals` / `hashCode` theo **từng component** (đúng contract B.2), `toString`.
> - Vẫn là **reference type**: `equals` so giá trị, nhưng `==` **vẫn so identity** (B.1 — Java không overload toán tử).
> - Không có `with`: muốn "đổi" thì tạo record mới.
> - Immutable **nông**: component `List` mutable vẫn sửa được, và sửa thì **hash đổi theo** → copy ở compact constructor.
> - Dùng cho value object / DTO / message; không dùng cho entity (JPA).

```java
import java.util.*;

class Lab {
    public static void main(String[] args) {
        var a = new Money(10, "VND");
        var b = new Money(10, "VND");

        System.out.println(a == b);              // (1) false
        System.out.println(a.equals(b));         // (2) true

        var set = new HashSet<Money>();
        set.add(a);
        System.out.println(set.contains(b));     // (3) true

        System.out.println(a);                   // (4) Money[amount=10, currency=VND]
        System.out.println(a.amount());          // (5) 10

        var c = new Money(20, a.currency());     // không có with → tạo object mới
        System.out.println(a.amount());          // (6) 10
    }
}

record Money(long amount, String currency) {}
```

| Câu hỏi | Đáp |
| --- | --- |
| 1. (1)–(6) in gì? | `false` · `true` · `true` · `Money[amount=10, currency=VND]` · `10` · `10` |
| 2. Sao (1) vẫn `false`? | `==` trên reference luôn so identity (B.1); record chỉ sinh `equals` / `hashCode`, không đổi được `==`.<br>C#: record sinh cả `==` → ra `True` |
| 3. javac sinh gì để (2), (3) ra `true`? | override `equals` + `hashCode` theo từng component |
| 4. Muốn đổi `amount` thì sao? | Field `final`, không setter → tạo record mới: `new Money(20, a.currency())` hoặc tự viết method `withAmount(…)` trả record mới |

## 1. Bạn viết — javac sinh

| Bạn viết | javac sinh |
| --- | --- |
| `record Money(…)` | `final class Money extends java.lang.Record` |
| component `(long amount, String currency)` | field `private final long amount`, `private final String currency` |
| *(không viết)* | **canonical constructor** `Money(long amount, String currency)` — đủ component, đúng thứ tự |
| *(không viết)* | accessor `amount()`, `currency()` — trả thẳng field |
| *(không viết)* | `equals`, `hashCode` — so / băm **từng component** |
| *(không viết)* | `toString()` → `Money[amount=10, currency=VND]` |
| `Money { … }` (**compact constructor**) | thân chạy trước, javac tự gán `this.amount = amount; …` ở **cuối** — chỗ validate / chuẩn hoá |

Rút gọn (đúng ý, không đúng từng ký tự):

```java
final class Money extends Record {
    private final long amount;
    private final String currency;

    Money(long amount, String currency) {          // canonical constructor
        this.amount = amount;
        this.currency = currency;
    }

    public long amount() { return amount; }
    public String currency() { return currency; }

    // B.2: equals và hashCode đi cặp, dựa trên CÙNG các component
    @Override
    public boolean equals(Object o) {
        return o instanceof Money m                // record là final → instanceof = cùng class
            && amount == m.amount
            && Objects.equals(currency, m.currency);
    }

    @Override
    public int hashCode() { /* kết hợp hash của amount, currency */ }

    @Override
    public String toString() { return "Money[amount=" + amount + ", currency=" + currency + "]"; }
}
```

Compact constructor — validate một lần, invariant đúng mãi (B.4 mục 4):
```java
record Money(long amount, String currency) {
    Money {                                        // không ghi danh sách tham số
        if (amount < 0) throw new IllegalArgumentException("amount < 0");
        Objects.requireNonNull(currency);
        currency = currency.toUpperCase(Locale.ROOT);   // gán lại THAM SỐ, không phải field
    }                                              // javac gán field từ tham số ở đây
}
```

- Thêm được: method, field / method `static`, constructor khác (phải gọi `this(…)` về canonical), cài `interface`.
- Không thêm được field instance — state chỉ là các component.
- Tách component bằng **record pattern** (Java 21): `if (o instanceof Money(long amt, String cur)) { … }`.

## 2. `class` thường và `record`

| | `class` thường | `record` |
| --- | --- | --- |
| `==` | so **identity** (B.1) | **vẫn** so identity |
| `equals` / `hashCode` | identity (bản của `Object`) | so **giá trị** từng component |
| Field | tự khai, sửa được nếu không `final` | `private final` ngầm — immutable (nông) |
| Lớp cha | `extends` được 1 class | không `extends` được — đã ngầm `extends Record` |
| Lớp con | được, trừ khi `final` | không — record là `final` |
| `implements` interface | được | được |
| Reference type? | có | có — 2 lần `new` = 2 object trên heap |

- Record là `final` + so theo component → không có bẫy lớp con phá đối xứng `equals` (B.2 mục 5).
- Không có `with`: "sửa" = `new Money(20, a.currency())`.
  - Hay gặp: tự viết `Money withAmount(long amount) { return new Money(amount, currency); }`.

## 3. Khi nào dùng
- ✅ Object **chỉ là dữ liệu của nó** — cùng dữ liệu = coi như một:
  - Value object: `Money`, `Address`, `Point`.
  - DTO request / response, command, query, event — message chở dữ liệu giữa các tầng, tạo xong không đổi: `record CreateOrderCommand(String customerId, List<String> productIds)`.
  - Key ghép của `HashMap` (khi mọi component immutable).
  - Trả nhiều giá trị từ một method.
- ❌ **Entity** có danh tính riêng, state đổi theo thời gian: `Product`, `Order`.
  - 2 `Product` cùng tên, giá vẫn là 2 sản phẩm; `id` quyết định.
- ❌ Entity JPA (`@Entity`): JPA cần constructor không tham số, field gán được lúc nạp từ DB, tạo lớp con proxy cho lazy loading — record `final` + field `final` không đáp ứng.
  - Record vẫn hợp làm DTO / projection đọc ra từ query.

## 4. Cạm bẫy: nông
- Mỗi component so bằng `equals` **của kiểu component đó**:
  - Component `List` → `ArrayList.equals` so **nội dung** → `new Order("1", List.of("a")).equals(new Order("1", List.of("a")))` → `true` (với `record Order(String id, List<String> items)`).
  - Component **mảng** (`int[]`, `String[]`) → mảng không override `equals` → so **reference**; `toString` in kiểu `[I@1b6d3586` → tránh mảng trong record, dùng `List`.
- `final` khoá **field**, không khoá object `List` → `order.items().add(…)` vẫn chạy nếu list truyền vào là `ArrayList`.
  - ⚠️ Hash **đổi theo**: `ArrayList.hashCode` tính từ nội dung → record đang nằm trong `HashSet` thành **phần tử ma** (B.2 mục 4).
  - C#: `List<T>` so / băm theo reference nên hash không đổi khi sửa list — Java ngược lại.

```java
import java.util.*;

class Lab {
    public static void main(String[] args) {
        var items = new ArrayList<String>(List.of("a"));
        var order = new Order("1", items);
        var set = new HashSet<Order>();
        set.add(order);

        order.items().add("b");                      // final không khoá object List
        System.out.println(set.contains(order));     // false — hash đổi theo nội dung list
        System.out.println(set.size());              // 1
    }
}

record Order(String id, List<String> items) {}
```

- Sửa: copy ở compact constructor → accessor trả list không sửa được, bên ngoài giữ list gốc cũng không ảnh hưởng (B.4 mục 2):
  ```java
  record Order(String id, List<String> items) {
      Order {
          items = List.copyOf(items);
      }
  }
  ```
- ⇒ Value equality thật + immutable thật: **mọi component** phải immutable **và** tự so theo giá trị (`String`, `Integer`, `long`, record khác, `List.copyOf` chứa phần tử immutable).
