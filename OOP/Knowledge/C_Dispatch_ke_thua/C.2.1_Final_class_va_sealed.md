# C.2.1 `final class` và `sealed`

Liên quan: [[oop_learning_plan]] · Tách từ: [[C.2_Virtual_mac_dinh_va_Override]] · Sau: [[C.2.2_Final_va_devirtualization]] · Nền: [[B.2_Contract_equals_hashCode]] (hash đổi khi đang trong set)

> - Mọi method không `final` đều override được, kể cả method lớp cha đã override (`hashCode`) → lớp con vẫn đổi tiếp được.
> - `final class` → không ai kế thừa → object thật của biến kiểu đó **luôn đúng kiểu đó** (giữ được invariant).
> - Class immutable / value object → `final class` (`String`, `Integer`, `record`).
> - `sealed … permits` (Java 17) = chỉ các lớp con liệt kê được kế thừa; mỗi lớp con ghi `final` / `sealed` / `non-sealed`.

## 1. `final class`: giữ contract của kiểu khai báo

```java
import java.util.*;

class Lab {
    public static void main(String[] args) {
        var daThanhToan = new HashSet<Money>();
        Money m = new TaggedMoney(100, "VND");
        daThanhToan.add(m);

        ((TaggedMoney) m).tag = "USD";
        System.out.println(daThanhToan.contains(m));   // false
    }
}

// Của bạn: immutable (field private final, gán trong constructor)
class Money {
    private final int amount;
    Money(int amount) { this.amount = amount; }
    int amount() { return amount; }
    @Override public boolean equals(Object o) { return o instanceof Money other && other.amount == amount; }
    @Override public int hashCode() { return Integer.hashCode(amount); }
}

// Đồng nghiệp viết thêm
class TaggedMoney extends Money {
    String tag;
    TaggedMoney(int amount, String tag) { super(amount); this.tag = tag; }
    @Override public boolean equals(Object o) {
        return o instanceof TaggedMoney other && other.amount() == amount() && other.tag.equals(tag);
    }
    @Override public int hashCode() { return Objects.hash(amount(), tag); }
}
```

| Câu hỏi | Đáp |
| --- | --- |
| 1. `HashSet<Money>` gọi `hashCode` của class nào? | `TaggedMoney.hashCode`, cả lúc `add` lẫn `contains`.<br>Kiểu khai báo `Money` chọn method, object thật `TaggedMoney` chọn ô trong vtable |
| 2. `Money` đã override `hashCode`, lớp con còn override tiếp được? | **Còn**: mọi method không `final` đều override được.<br>Chỉ `final` mới khóa: `error: hashCode() in TaggedMoney cannot override hashCode() in Money` + `overridden method is final` |
| 3. `contains` in gì? | `false`: `tag` đổi → hash đổi khi object **đang trong set** (phá điều khoản B.2) → tìm ở ngăn khác |
| 4. Lỗ hổng ở đâu, chặn thế nào? | `Money` không `final` → object thật có thể là lớp con mutable.<br>Chặn: `final class Money` (tối thiểu: `final` cả `equals` lẫn `hashCode`) |

- ⭐ Bẫy: "`Money` override `hashCode` rồi thì chốt luôn" → sai.
  - Bằng chứng ngay trong code: `TaggedMoney` override tiếp vẫn compile.
- (3): cùng một object (cùng reference) nhưng `HashSet` tìm theo hash trước → không bao giờ tới bước so sánh.
  - Object vẫn trong set (`size() == 1`) nhưng **lạc**: không tìm được, không xóa được.
- ⭐ Lỗ hổng theo cơ chế: code cầm biến `Money` chỉ biết **kiểu khai báo**, tin rằng phần tử immutable.
  - `Money` immutable chỉ là contract về **field của chính `Money`**, không ràng buộc được lớp con: kiểu khai báo cam kết, object thật phá.

| Cách chặn | Chặn được | Còn hở |
| --- | --- | --- |
| `final` **cả** `equals` lẫn `hashCode` | Lớp con không đổi được cách so sánh / hash → `HashSet` an toàn | Lớp con vẫn kế thừa, vẫn thêm field mutable (không ảnh hưởng equality) |
| `final class Money` ✅ | Không ai kế thừa (`error: cannot inherit from final Money`) → object thật của biến `Money` **luôn đúng là `Money`** | Cần thêm `tag` → composition: `TaggedMoney` **chứa** một `Money` (D.3) |

- Chỉ khóa `hashCode` chưa đủ: lớp con override `equals` thì mất tính **đối xứng**:
  - `money.equals(tagged)` → `true` (`tagged` là `Money`, cùng `amount`).
  - `tagged.equals(money)` → `false` (`money` không phải `TaggedMoney`).
- ⭐ Class immutable / value object → **`final class`**.
  - `String`, `Integer`… đều `final`: không ai viết lớp con "String mutable" phá immutability, interning và việc làm key (B.3).
  - `record` ngầm `final` (B.5).

## 2. `sealed` … `permits` (Java 17): giới hạn lớp con

```java
abstract sealed class Shape permits Circle, Square { }
final class Circle extends Shape { }          // lớp con được phép phải ghi: final / sealed / non-sealed
non-sealed class Square extends Shape { }     // mở lại: ai cũng kế thừa Square được
// class Triangle extends Shape { }           // error: class is not allowed to extend sealed class: Shape (as it is not listed in its 'permits' clause)
```

- `sealed` = "chỉ những lớp này được kế thừa", không phải "cấm kế thừa".
  - Lớp con được phép thiếu `final` / `sealed` / `non-sealed` → `error: sealed, non-sealed or final modifiers expected`.
- Dùng khi tập lớp con **cố định và biết trước** (kiểu kết quả, cây cú pháp): `switch` theo kiểu trên `Shape` không cần nhánh `default` (javac biết đủ các trường hợp).
