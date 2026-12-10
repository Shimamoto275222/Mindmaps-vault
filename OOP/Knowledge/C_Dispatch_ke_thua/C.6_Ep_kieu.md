# C.6 Ép kiểu

Liên quan: [[oop_learning_plan]] · Trước: [[C.5_Goi_virtual_method_trong_constructor]] · Sau: [[D.1_Interface_va_abstract_class]] · Nền: [[A.4_Boxing_unboxing]]

> - Kiểu số: không mất dữ liệu (widening) → ngầm định; có thể mất dữ liệu (narrowing) → phải ép, thiếu thì `error: incompatible types: possible lossy conversion from long to int`.
> - javac xét theo **kiểu khai báo**, không theo giá trị: `long small = 5; int h = small;` vẫn lỗi; riêng hằng `int` vừa kiểu thì gán thẳng cho `byte` / `short` / `char`.
> - Ép số nguyên → số nguyên hẹp hơn: **giữ bit thấp**, tràn âm thầm thành số khác.
> - Ép số thực → số nguyên: cắt phần thập phân; quá lớn thì **kẹp** ở `Integer.MAX_VALUE` / `MIN_VALUE`, `NaN` → 0.
> - Không có `checked`: `Math.addExact` / `Math.toIntExact`… ném `ArithmeticException` khi tràn.
> - Unbox phải **đúng wrapper** trong hộp, sai → `ClassCastException`.
> - Reference: upcast ngầm định, object không đổi; downcast `(T) x` sai → `ClassCastException`; ép giữa 2 class không cùng nhánh → lỗi compile.
> - Không có `as`: kiểm tra + gán bằng `x instanceof T t` (Java 16); `(T) x` báo ngay tại chỗ sai (fail fast).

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

        Animal x = new Dog();
        Cat r6 = (Cat) x;                      // (6)
        if (x instanceof Dog dog) {            // (7)
            System.out.println("Dog: " + dog.name());
        }
    }
}

class Animal { }

class Dog extends Animal { String name() { return "Rex"; } }

class Cat extends Animal { }
```

| Câu hỏi | Đáp |
| --- | --- |
| 1. (1)–(7) ra gì? (xét riêng từng dòng) | (1) `-2147483648` · (2) `ArithmeticException: integer overflow` · (3) `3` · (4) `2147483647`<br>(5) `ClassCastException` · (6) `ClassCastException` · (7) in `Dog: Rex` |
| 2. `int h = big;` (không ép)? | ❌ `error: incompatible types: possible lossy conversion from long to int` → phải ép `(int)` |
| 3. (1) và (4) cùng là "số quá lớn ép về `int`", sao khác nhau? | (1) ép số nguyên: giữ 32 bit thấp → ra số âm.<br>(4) ép số thực: kẹp ở `Integer.MAX_VALUE` |
| 4. Java có `as` như C# không? | Không: dùng `x instanceof Cat c` — sai kiểu → `false`, không ném lỗi, không trả `null` |

### Câu chốt

```java
class Lab {
    public static void main(String[] args) {
        long small = 5;
        int h = small;                         // (a)

        Cat cat = new Cat();
        Dog d1 = (Dog) cat;                    // (b)

        Animal x = new Cat();
        Dog d2 = (Dog) x;                      // (c)
        System.out.println("Cast done");
        d2.bark();
    }
}

class Animal { }

class Dog extends Animal { void bark() { System.out.println("Woof"); } }

class Cat extends Animal { }
```

| Câu hỏi | Đáp |
| --- | --- |
| 5. (a) compile được không? `small` chỉ bằng 5 | ❌ `error: incompatible types: possible lossy conversion from long to int`<br>javac chưa biết giá trị, chỉ biết `small` khai báo `long` |
| 6. (b) compile được không? | ❌ `error: incompatible types: Cat cannot be converted to Dog`<br>`Cat` và `Dog` không cùng nhánh: không object nào vừa là `Cat` vừa là `Dog` |
| 7. Bỏ (a), (b), chạy: lỗi ở đâu? | `ClassCastException` ngay tại (c), thông báo nêu kiểu thật `Cat` và kiểu đích `Dog`.<br>Không in `Cast done` |
| 8. (c) compile được, (b) thì không — vì sao? | (c): kiểu khai báo `Animal` → object thật **có thể** là `Dog` → để runtime kiểm tra.<br>(b): kiểu khai báo `Cat` → chắc chắn không thể là `Dog` → javac chặn luôn |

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
- Java không có `checked` → muốn tràn là ném lỗi thì gọi `Math.addExact`, `Math.multiplyExact`, `Math.toIntExact`… → `ArithmeticException: integer overflow`.

## 3. Unboxing phải đúng kiểu

- Hộp `Integer` chỉ unbox ra `int` (A.4).
- `(Long) box` hoặc `(long) box` → `ClassCastException` (`Integer` không ép sang `Long` được), dù `int` → `long` bình thường đổi ngầm được.
  - `(long) box` = ép sang `Long` rồi unbox → hỏng ngay ở bước ép.
- Muốn `long`: unbox đúng kiểu rồi mới đổi số → `(long) (int) box`, hoặc `((Number) box).longValue()` (mọi wrapper số kế thừa `Number`).
- Boxing cũng chặt: `Long l = 42;` → ❌ `error: incompatible types: int cannot be converted to Long` → viết `42L`.
- Unbox `null` → `NullPointerException` (A.4).

## 4. Reference: upcast, downcast, `instanceof`

| Cách viết | Đúng kiểu | Sai kiểu |
| --- | --- | --- |
| Upcast `Animal a = dog;` | Ngầm định, luôn được | — |
| Downcast `(Cat) x` | Ra `Cat` | `ClassCastException` |
| `x instanceof Cat` | `true` | `false` |
| `x instanceof Cat c` (Java 16) | `true`, gán vào `c` | `false`, `c` không dùng được |
| `(Dog) cat` — 2 class không cùng nhánh | — | Lỗi compile `incompatible types: Cat cannot be converted to Dog` |

- `null`: `(Cat) null` → `null`, không ném lỗi; `null instanceof Cat` → `false`.
- Ép kiểu reference **không đổi object**: chỉ đổi kiểu khai báo — cách compiler nhìn object.
  - Kiểu khai báo thuộc về **biến**; object chỉ có một kiểu thật (klass pointer).
  - `var` lấy kiểu của vế phải: `var d = new Dog();` → `d` khai báo `Dog`.
  - Gọi method của lớp cha (`d.introduce()`, C.1) = upcast ngầm: `this` là chính object `Dog`, nhưng compiler nhìn nó như `Animal`.
- Kiểm tra kiểu lúc chạy = so `Klass` của object với kiểu đích: HotSpot tra bảng tổ tiên có sẵn trong `Klass`, không leo chuỗi cha (C.1 mục 3).
- Ép sang **interface**: compile được với mọi class không `final` (lớp con có thể implement), kể cả class chưa implement; class `final` không implement → lỗi compile.
- Ép sang kiểu generic `(List<String>) obj` chỉ kiểm tra được `List` (erasure) → lỗi sai kiểu phần tử dời tới chỗ dùng (A.5).
- Không có `as`: Java không có phép ép "sai thì trả `null`" → lỗi không bị đẩy đi xa thành `NullPointerException` ở chỗ khác.
  - C#: `x as Dog` sai kiểu trả `null`, lỗi nổ muộn ở chỗ dùng.
- Chọn cách nào:
  - `(Cat) x`: chắc chắn đúng kiểu; sai là bug → để ném lỗi đúng chỗ (fail fast), thông báo nêu rõ kiểu thật.
  - `x instanceof Cat c`: có thể không phải `Cat` và cả 2 trường hợp đều bình thường → kiểm tra và gán trong một bước, không có `null` lọt ra ngoài.
  - Nhiều kiểu cần rẽ nhánh → `switch` theo kiểu (Java 21, C.3 mục 5).
