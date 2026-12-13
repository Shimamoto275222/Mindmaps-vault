# BigDecimal

Liên quan: [[core_java_practice_plan]]

```java
import java.math.BigDecimal;
import java.math.RoundingMode;

class Lab {
    public static void main(String[] args) {
        System.out.println(new BigDecimal("0.1"));     // 0.1
        System.out.println(new BigDecimal(0.1));       // 0.1000000000000000055511151231257827021181583404541015625
        System.out.println(new BigDecimal(10.00));     // 10
        System.out.println(0.1 + 0.2);                 // 0.30000000000000004
        System.out.println(new BigDecimal("0.1").add(new BigDecimal("0.2")));   // 0.3

        System.out.println(new BigDecimal("1.0").equals(new BigDecimal("1.00")));          // false
        System.out.println(new BigDecimal("1.0").compareTo(new BigDecimal("1.00")));       // 0
        System.out.println(new BigDecimal("1.0").setScale(2));                             // 1.00
        System.out.println(new BigDecimal("1.0002").setScale(0, RoundingMode.HALF_UP));    // 1
        System.out.println(new BigDecimal("2.5").setScale(0, RoundingMode.HALF_EVEN));     // 2
        System.out.println(new BigDecimal("10").stripTrailingZeros());                     // 1E+1
        new BigDecimal("1.0002").setScale(0);   // ArithmeticException: Rounding necessary
    }
}
```

## 1. Tạo từ chuỗi, không từ `double`
- Tiền dùng `BigDecimal`, tạo từ chuỗi: `new BigDecimal("10.00")`.
- `new BigDecimal(0.1)` lệch vì literal `0.1` là `double`, đã lệch từ lúc compile.
  - Constructor chỉ đổi chính xác giá trị đã lệch đó sang thập phân → lộ sai số.
- `new BigDecimal("0.1")` đọc từng ký tự → không đi qua `double`.

## 2. Vì sao `double` lệch
- `double` lưu phân số nhị phân: `0.1 = 1/10` (mẫu có thừa số 5) → lặp vô hạn ở hệ 2, giống `1/3` ở hệ 10.
- `println(0.1)` vẫn in `0.1`: Java in số ngắn nhất phân biệt được → che sai số.

## 3. Cách lưu: unscaled value + scale
- `0.1` = unscaled `1`, scale `1` (`1 × 10⁻¹`): hai số nguyên → chính xác.
- `"10.00"` và `"10.0"` cùng giá trị, khác scale (2 và 1).
- `double` không nhớ số chữ số đã viết → `new BigDecimal(10.00)` ra `10`.

## 4. `equals` so cả scale → chuẩn hoá bằng `setScale`
- `equals` so giá trị **và** scale → `1.0` khác `1.00`; `compareTo` chỉ so giá trị → `0`.
- `setScale(n)` đưa về đúng `n` chữ số lẻ: `1.0` → `1.00`.
  - Không truyền `RoundingMode` mà phải bỏ chữ số khác 0 → `ArithmeticException: Rounding necessary` (không tự làm tròn).
- `setScale(n, RoundingMode.X)` làm tròn (`java.math.RoundingMode`):
  - `HALF_UP`: làm tròn thông thường, `2.5` → `3`.
  - `HALF_EVEN`: làm tròn ngân hàng, về số chẵn gần nhất, `2.5` → `2`.
- Số chữ số lẻ theo loại tiền: `Currency.getInstance("USD").getDefaultFractionDigits()` → `2`, VND → `0`.
  - Mã không hợp lệ → `IllegalArgumentException`.
- `stripTrailingZeros()` bỏ số 0 ở cuối, nhưng `10` → `1E+1` (scale âm) → với tiền nên dùng `setScale`.
