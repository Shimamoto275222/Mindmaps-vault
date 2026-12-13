# Record_compact_constructor

Liên quan: [[core_java_practice_plan]] · nền `record`, compact constructor: [[B.5_Record]] · [[BigDecimal]] · [[Objects_requireNonNull]]

```java
import java.math.BigDecimal;
import java.util.Currency;
import java.util.Objects;

class Lab {
    public static void main(String[] args) {
        var a = new Money(new BigDecimal("1.0"), "USD");
        var b = new Money(new BigDecimal("1.00"), "USD");
        System.out.println(a.equals(b));                  // true
        System.out.println(a);                            // Money[amount=1.00, currency=USD]
        new Money(new BigDecimal("1.0002"), "VND");
        // IllegalArgumentException: VND allows 0 fraction digits: 1.0002
    }
}

record Money(BigDecimal amount, String currency) {
    Money {
        Objects.requireNonNull(amount, "amount");
        Objects.requireNonNull(currency, "currency");
        int scale = Currency.getInstance(currency).getDefaultFractionDigits();
        try {
            amount = amount.setScale(scale);              // gán lại tham số
        } catch (ArithmeticException e) {
            throw new IllegalArgumentException(currency + " allows " + scale + " fraction digits: " + amount, e);
        }
    }
}
```

## 1. Canonical và compact constructor
- Canonical: `Money(BigDecimal amount, String currency) { this.amount = ...; this.currency = ...; }` → tự gán đủ field.
- Compact: `Money { ... }` → không ghi tham số; javac tự gán field từ tham số ở **cuối** → ngắn hơn, không quên field.
- Trong compact chỉ gán lại **tham số** (`amount = ...`); gán `this.amount` → `error: cannot assign a value to final variable amount`.

## 2. Chuẩn hoá để `equals` sinh sẵn đúng
- Record so component bằng `equals` → `BigDecimal` khác scale (`1.0`, `1.00`) thì record khác nhau.
- Chuẩn hoá một lần trong compact constructor → `equals` / `hashCode` / `toString` / accessor sinh sẵn đều khớp, không phải override.
- Override `equals` / `hashCode` để so kiểu khác (vd `stripTrailingZeros`) → `equals` nói bằng nhưng accessor, `toString` vẫn khác.

## 3. Giá trị không hợp lệ → chặn lúc tạo
- Không chuẩn hoá được (vd `1.0002` VND) → ném `IllegalArgumentException` ngay trong constructor, không làm tròn âm thầm.
- Làm tròn (`RoundingMode`) là việc của chỗ tính toán (nhân, chia, tính %), không phải của constructor.
