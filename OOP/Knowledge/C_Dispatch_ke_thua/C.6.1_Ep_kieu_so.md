# C.6.1 Ép kiểu số

Liên quan: [[oop_learning_plan]] · Tách từ: [[C.6_Ep_kieu_reference]] · Nền: [[A.4_Boxing_unboxing]]

> - Kiểu số: không mất dữ liệu (widening) → ngầm định; có thể mất dữ liệu (narrowing) → phải ép, thiếu thì `error: incompatible types: possible lossy conversion from long to int`.
> - javac xét theo **kiểu khai báo**, không theo giá trị: `long small = 5; int h = small;` vẫn lỗi; riêng hằng `int` vừa kiểu thì gán thẳng cho `byte` / `short` / `char`.
> - Ép số nguyên → số nguyên hẹp hơn: **giữ bit thấp**, tràn âm thầm thành số khác.
> - Ép số thực → số nguyên: cắt phần thập phân; quá lớn thì **kẹp** ở `Integer.MAX_VALUE` / `MIN_VALUE`, `NaN` → 0.
> - Muốn tràn là ném lỗi: `Math.addExact` / `Math.toIntExact`… ném `ArithmeticException`.
> - Unbox phải **đúng wrapper** trong hộp, sai → `ClassCastException`.

## 1. Ví dụ

```java
class Lab {
    public static void main(String[] args) {
        int max = Integer.MAX_VALUE;
        long big = max + 1L;                   // 2147483648

        int r1 = (int) big;                    // (1)
        int r2 = Math.toIntExact(big);         // (2)
        int r3 = (int) 3.99;                   // (3)
        int r4 = (int) 1e10;                   // (4)

        Object box = 42;
        long r5 = (long) box;                  // (5)
    }
}
```

| Câu hỏi | Đáp |
| --- | --- |
| 1. (1)–(5) ra gì? (xét riêng từng dòng) | (1) `-2147483648` · (2) `ArithmeticException: integer overflow` · (3) `3` · (4) `2147483647`<br>(5) `ClassCastException` |
| 2. `int h = big;` (không ép)? | ❌ `error: incompatible types: possible lossy conversion from long to int` → phải ép `(int)` |
| 3. (1) và (4) cùng là "số quá lớn ép về `int`", sao khác nhau? | (1) ép số nguyên: giữ 32 bit thấp → ra số âm.<br>(4) ép số thực: kẹp ở `Integer.MAX_VALUE` |

### Câu chốt

```java
class Lab {
    public static void main(String[] args) {
        long small = 5;
        int h = small;                         // (a)
    }
}
```

| Câu hỏi | Đáp |
| --- | --- |
| 4. (a) compile được không? `small` chỉ bằng 5 | ❌ `error: incompatible types: possible lossy conversion from long to int`<br>javac chưa biết giá trị, chỉ biết `small` khai báo `long` |

## 2. Kiểu số

| Chiều | Cách viết | Ví dụ |
| --- | --- | --- |
| Widening: `byte` → `short` → `int` → `long` → `float` → `double`, `char` → `int` | Ngầm định | `long big = max + 1L;` |
| Narrowing: ngược lại (`long` → `int`, `double` → `int`, `int` → `byte`) | Phải ép `(int)`, `(byte)` | Thiếu → `possible lossy conversion from … to …` |

- javac quyết định theo **kiểu khai báo**, không theo giá trị.
  - Lúc compile chưa có giá trị: biến có thể nhận giá trị nhập vào lúc chạy.
  - `long small = 5; int h = small;` → vẫn lỗi, dù 5 vừa `int`.
  - Giống C.3: lúc compile chỉ có kiểu khai báo.
- Riêng **hằng** kiểu `int` (hoặc nhỏ hơn) mà giá trị vừa kiểu đích → gán thẳng cho `byte` / `short` / `char`:
  - `byte b = 5;` ✅
  - `byte b = 200;` ❌ `possible lossy conversion from int to byte`
  - `final int k = 5; byte b2 = k;` ✅ (`k` là hằng compile-time)
  - Hằng `long` không được: `int h = 5L;` ❌
- ⚠️ Phép gán gộp có ép ngầm: `byte b = 10; b += 300;` compile được → `b` = 54 (tràn âm thầm); còn `b = b + 1;` ❌ (`b + 1` là `int`).
- Widening `int` / `long` → `float`, `long` → `double` vẫn ngầm định dù có thể **mất độ chính xác**: `float f = 123456789;` → in `1.23456792E8`.
- Ép số thực → số nguyên: **cắt bỏ phần thập phân** (về phía 0), không làm tròn: `(int) 3.99` = `3`, `(int) -2.7` = `-2`.
  - Quá lớn / quá nhỏ → kẹp: `(int) 1e10` = `2147483647`; `NaN` → `0`.
- Ép số nguyên → số nguyên hẹp hơn: **giữ bit thấp**, âm thầm ra số khác.
  - `(int) 2147483648L` = `-2147483648`; `(byte) 200` = `-56`.
  - Cộng tràn cũng vậy: `Integer.MAX_VALUE + 1` = `-2147483648`.
  - ⚠️ Không lỗi, không cảnh báo → bug khó thấy.
- Muốn tràn là ném lỗi → gọi `Math.addExact`, `Math.multiplyExact`, `Math.toIntExact`… → `ArithmeticException: integer overflow`.

## 3. Unboxing phải đúng kiểu

- Hộp `Integer` chỉ unbox ra `int` (A.4).
- `(Long) box` hoặc `(long) box` → `ClassCastException` (`Integer` không ép sang `Long` được), dù `int` → `long` bình thường đổi ngầm được.
  - `(long) box` = ép sang `Long` rồi unbox → hỏng ngay ở bước ép.
- Muốn `long`: unbox đúng kiểu rồi mới đổi số → `(long) (int) box`, hoặc `((Number) box).longValue()` (mọi wrapper số kế thừa `Number`).
- Boxing cũng chặt: `Long l = 42;` → ❌ `error: incompatible types: int cannot be converted to Long` → viết `42L`.
- Unbox `null` → `NullPointerException` (A.4).
