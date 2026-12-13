# Objects_requireNonNull

Liên quan: [[core_java_practice_plan]] · [[B.2_Contract_equals_hashCode]]

```java
import java.math.BigDecimal;
import java.util.Objects;

class Lab {
    public static void main(String[] args) {
        new Money(null, "VND");
        // Exception in thread "main" java.lang.NullPointerException: amount
        //     at java.base/java.util.Objects.requireNonNull(Objects.java:259)
        //     at Money.<init>(Lab.java:15)
    }
}

class Money {
    private final BigDecimal amount;
    private final String currency;

    Money(BigDecimal amount, String currency) {
        this.amount = Objects.requireNonNull(amount, "amount");
        this.currency = Objects.requireNonNull(currency, "currency");
    }
}
```

## 1. Vì sao chặn null ở constructor
- Tham số reference type nhận được `null` → constructor không kiểm tra thì `new Money(null, null)` vẫn chạy.
- Lỗi nổ muộn: NPE khi gọi `equals` / `hashCode` (vd lúc `add` vào `HashSet`), xa chỗ tạo object → khó tìm.
- Field `private final` → constructor là chỗ duy nhất gán → chặn ở đây là đủ, method khác khỏi check null.

## 2. `Objects.requireNonNull` (`java.util.Objects`)
- `requireNonNull(x)`: `x` là `null` → ném `NullPointerException`; khác `null` → trả lại `x` → gán luôn trong 1 dòng.
- `requireNonNull(x, "amount")`: message của exception → biết field nào bị `null`.

## 3. Khi nào cho phép `null`
- Chỉ khi `null` có nghĩa thật ("không có giá trị").
- Khi đó so field bằng `Objects.equals(a, b)` (cả hai `null` → `true`), hash bằng `Objects.hash(...)` (`null` tính là `0`) → không NPE.
