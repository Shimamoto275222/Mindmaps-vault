# B.4 Immutability

Liên quan: [[oop_learning_plan]] · Trước: [[B.3_String]] · Sau: [[B.5_Record]] · Nền: [[A.1_Value_type_va_reference_type]] (biến chỉ chứa địa chỉ)

> - **Immutable** = sau constructor không ai sửa được state, **kể cả object con** mà field trỏ tới.
> - `final` field / không có setter chỉ khoá **ô nhớ của field** (không gán lại được), **không khoá object** trên heap.
> - Field trỏ tới object mutable (`ArrayList`, mảng…) thì reference lọt **vào** (người gọi vẫn giữ list đã truyền vào constructor) và lọt **ra** (getter trả list nội bộ).
>   - Chặn cả 2 chiều bằng **defensive copy**: nhận vào thì `List.copyOf`, trả ra thì trả list không sửa được.
> - Trả list nội bộ dưới một kiểu "trông như chỉ đọc" chưa đủ: bên gọi ép về class thật (`ArrayList`) rồi sửa.
> - `Collections.unmodifiableList` là **view** — list gốc đổi thì view thấy; `List.copyOf` / `List.of` là **bản copy** không sửa được.

```java
import java.util.*;

class Lab {
    public static void main(String[] args) {
        var tags = new ArrayList<String>(List.of("sale"));
        var p = new Product("Áo thun", tags);

        tags.add("new");
        p.getTags().add("hot");
        System.out.println(p.getTags());   // (1) [sale, new, hot]
    }
}

class Product {
    private final String name;
    private final List<String> tags;

    Product(String name, List<String> tags) {
        this.name = name;
        this.tags = tags;
    }

    String getName() { return name; }
    List<String> getTags() { return tags; }
}
```

| Câu hỏi | Đáp |
| --- | --- |
| 1. (1) in gì? | `[sale, new, hot]` — `tags` và field `p.tags` trỏ cùng **một** `ArrayList` |
| 2. Field `private final`, không setter → immutable chưa? | Chưa — không gán lại được `tags`, nhưng sửa được object mà `tags` trỏ tới |
| 3. Sửa ở đâu? | Copy khi **nhận vào** (constructor) + không **trả ra** list nội bộ sửa được.<br>❌ thêm `final` / bỏ setter: chỉ khoá field |

```
STACK            HEAP
tags [●]────────────────────────┐
                                ▼
p [●]──► Product                ArrayList<String> [sale, new, hot]
         name ──► "Áo thun"     ▲
         tags [●]───────────────┘
```

## 1. `final` khoá gì
- `final` field: gán **đúng một lần** (lúc khai báo hoặc trong constructor); gán lại → `error: cannot assign a value to final variable tags`.
- Không có setter: bên ngoài không gán được, nhưng method trong class vẫn gán được nếu field không `final`.
- ⭐ Khoá **biến**, không khoá **object** — cùng lý do sửa object qua tham số thì bên ngoài vẫn thấy (A.3).
  - `final List<String> tags` → `tags = …` bị cấm, `tags.add(…)` vẫn chạy.
- C#: `readonly` / `{ get; }` cũng chỉ khoá field như `final`.

## 2. Defensive copy — 2 chiều

| Chiều | Lọt thế nào | Chặn |
| --- | --- | --- |
| Vào | người gọi vẫn giữ reference tới list truyền vào constructor | constructor tự copy: `List.copyOf(tags)` |
| Ra | getter trả reference tới list nội bộ | không trả list sửa được — chọn một cách ở bảng dưới |

| Cách trả ra | Bên gọi sửa được? | Ghi chú |
| --- | --- | --- |
| trả thẳng field `ArrayList` dưới kiểu `List` | ✅ **lọt** | `add` / `remove` có sẵn trên interface `List` |
| trả dưới kiểu "chỉ đọc" như `Iterable<String>` | ✅ **lọt** | kiểu khai báo chỉ giấu `add` **lúc compile**.<br>Object thật vẫn là `ArrayList` → `((List<String>) p.getTags()).add("hot")` chạy (B.1, C.6: kiểu khai báo ≠ class thật) |
| `Collections.unmodifiableList(tags)` | Không — `add` ném `UnsupportedOperationException`.<br>Ép `(ArrayList<String>)` → `ClassCastException` | **view** bọc list gốc, không copy.<br>Ai còn giữ list gốc sửa thì view thấy |
| copy mỗi lần get: `new ArrayList<>(tags)` | Không ảnh hưởng object | sửa được bản copy, nhưng tốn 1 lần copy mỗi lần đọc |
| ⭐ field đã là `List.copyOf(…)` → trả thẳng | Không — `UnsupportedOperationException` | copy **một lần** lúc nhận vào; trả ra an toàn sẵn |

- ⭐ Java không có interface collection chỉ đọc (như `IReadOnlyList` của C#) → **kiểu khai báo không bảo vệ gì**; phải là **object** không sửa được.
  - Bên gọi luôn ép được về class thật của object — giấu bằng kiểu khai báo chỉ chặn được người "ngoan".

```java
class Product {
    private final String name;
    private final List<String> tags;

    Product(String name, List<String> tags) {
        this.name = name;
        this.tags = List.copyOf(tags);   // copy vào; list này không sửa được → trả ra an toàn sẵn
    }

    String getName() { return name; }
    List<String> getTags() { return tags; }
}
// p.getTags().add("hot") → UnsupportedOperationException; tags.add("new") bên ngoài không ảnh hưởng p
```

### View và bản copy
```java
import java.util.*;

class Lab {
    public static void main(String[] args) {
        var tags = new ArrayList<String>(List.of("sale"));
        var view = Collections.unmodifiableList(tags);
        var copy = List.copyOf(tags);

        tags.add("new");
        System.out.println(view);   // [sale, new] — view nhìn xuyên vào list gốc
        System.out.println(copy);   // [sale]      — bản copy riêng
    }
}
```

| | `Collections.unmodifiableList(x)` | `List.copyOf(x)` / `List.of(…)` |
| --- | --- | --- |
| Bản chất | **view** bọc list gốc, không copy | **bản copy** riêng, không sửa được |
| `add` / `set` / `remove` | `UnsupportedOperationException` | `UnsupportedOperationException` |
| List gốc đổi sau đó | view **thấy** thay đổi | không ảnh hưởng |
| Phần tử `null` | cho phép | `NullPointerException` ngay lúc tạo |

- `List.copyOf(x)` mà `x` đã là list do `List.of` / `List.copyOf` tạo → trả lại chính `x`, **không copy** — immutable thì chia sẻ an toàn (như string pool, B.3).
- `Set.copyOf`, `Map.copyOf`, `Set.of`, `Map.of` — cùng cách.
- Dùng view khi: chính class giữ list gốc và **muốn** bên ngoài thấy thay đổi, nhưng không cho bên ngoài sửa.

## 3. Nông và sâu
- `List.copyOf` chỉ copy **reference tới phần tử**.
  - Phần tử `String` immutable → đủ.
- `List<Address>` mà `Address` có setter → `p.getAddresses().get(0).setCity(…)` vẫn sửa được.
  - ⇒ Immutable thật phải **mọi tầng** immutable (`Address` là `record` / class immutable).
- Mảng không có bản "không sửa được": field `final int[]` vẫn sửa được từng phần tử.
  - Nhận vào và trả ra đều `.clone()` (hoặc đổi sang `List.copyOf`).

## 4. Lợi ích — nối các mục trước
- Chia sẻ thay cho copy mà vẫn an toàn (string pool — B.3; `List.copyOf` không copy lại list đã immutable).
- Làm key `HashMap` / `HashSet` an toàn: hash không đổi (B.2 mục 5; key mutable bị sửa → phần tử ma).
- Chỉ đọc → thread-safe, không cần lock.
  - Thêm bảo đảm của Java Memory Model: constructor chạy xong (không để lộ `this` ra ngoài giữa chừng — C.5) thì thread khác thấy đúng giá trị mọi field `final`.
- Validate một lần trong constructor → invariant đúng mãi.
- Cái giá: mỗi lần "sửa" = object mới (`String` → `StringBuilder`, B.3).
- Công thức class immutable (*Effective Java* Item 17 — Minimize mutability):
  - Không setter, không method sửa state.
  - Class `final` (lớp con không thêm được state mutable / override method).
  - Mọi field `private final`.
  - Field trỏ tới object mutable → defensive copy cả 2 chiều (mục 2).
- Ngắn nhất cho class chỉ chứa dữ liệu: `record` (B.5) — nhưng vẫn **nông**, component `List` phải tự `List.copyOf`.
