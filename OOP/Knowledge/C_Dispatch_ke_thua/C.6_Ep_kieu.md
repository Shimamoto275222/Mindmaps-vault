# C.6 Ép kiểu

Liên quan: [[oop_learning_plan]] · Trước: [[C.5_Goi_virtual_method_trong_constructor]] · Sau: [[D.1_Interface_va_abstract_class]] · Nền: [[A.4_Boxing_unboxing]]

> - Kiểu số: an toàn (không mất dữ liệu) → ngầm định; có thể mất dữ liệu → phải ép tường minh, thiếu thì lỗi compile CS0266.
> - Compiler xét theo **kiểu khai báo**, không theo giá trị: `long small = 5; int h = small;` vẫn CS0266.
> - Ép số **không làm tròn, không chặn**: `double` → `int` cắt phần thập phân; tràn số âm thầm thành số khác (mặc định unchecked).
> - `checked(...)` → tràn số ném `OverflowException`.
> - Unbox phải **đúng kiểu** trong hộp, sai → `InvalidCastException`.
> - Reference: upcast ngầm định, object không đổi; downcast `(T)x` sai → `InvalidCastException`, `x as T` sai → `null`.
> - `x is T t`: đúng kiểu thì gán luôn vào biến mới `t`.
> - `as` sai kiểu thì im lặng, lỗi bùng ra ở chỗ khác (`NullReferenceException`); `(T)x` báo ngay tại chỗ sai (fail fast).

## 1. Ví dụ

```csharp
int max = int.MaxValue;
long big = max + 1L;                 // 2147483648

int r1 = (int)big;                   // (1)
int r2 = checked((int)big);          // (2)
int r3 = (int)3.99;                  // (3)

object box = 42;
long r4 = (long)box;                 // (4)

Animal x = new Dog();
var r5 = x as Cat;                   // (5)
Cat r6 = (Cat)x;                     // (6)
if (x is Dog dog)                    // (7)
    Console.WriteLine(dog);

class Animal { }
class Dog : Animal { }
class Cat : Animal { }
```

| Câu hỏi | Đáp |
| --- | --- |
| 1. (1)–(7) ra gì? (xét riêng từng dòng) | (1) `-2147483648` · (2) `OverflowException` · (3) `3` · (4) `InvalidCastException`<br>(5) `null` · (6) `InvalidCastException` · (7) in `Dog` |
| 2. `int h = big;` (không ép)? | ❌ CS0266: `long` → `int` có thể mất dữ liệu → phải ép `(int)` |
| 3. `as` khác `(Cat)` ở đâu? | Sai kiểu: `as` → `null`, `(Cat)` → `InvalidCastException` |

### Câu chốt

```csharp
long small = 5;
int h = small;                       // (a)

Animal x = new Cat();
Dog d = x as Dog;                    // (b)
Console.WriteLine("Đã ép xong");
d.Bark();                            // (c)

class Animal { }
class Dog : Animal { public void Bark() => Console.WriteLine("Gâu"); }
class Cat : Animal { }
```

| Câu hỏi | Đáp |
| --- | --- |
| 4. (a) compile được không? `small` chỉ bằng 5 | ❌ CS0266<br>Compiler chưa biết giá trị, chỉ biết `small` khai báo `long` |
| 5. Bỏ (a), chạy: lỗi ở đâu? | (b) im lặng, `d = null` → in "Đã ép xong" → (c) `NullReferenceException` |
| 6. Đổi (b) thành `(Dog)x`? | `InvalidCastException` ngay tại (b), báo rõ không ép `Cat` sang `Dog` được<br>Không in "Đã ép xong" |
| 7. Cách nào tìm bug nhanh hơn? | `(Dog)x`: lỗi nằm đúng chỗ sai, nói rõ kiểu thật của object |

## 2. Kiểu số

| Chiều | Cách viết | Ví dụ |
| --- | --- | --- |
| Không mất dữ liệu (`int` → `long`, `int` → `double`) | Ngầm định | `long big = max + 1L;` |
| Có thể mất dữ liệu (`long` → `int`, `double` → `int`) | Phải ép `(int)` | Thiếu → CS0266 |

- Compiler quyết định theo **kiểu khai báo**, không theo giá trị.
  - Lúc compile chưa có giá trị: biến có thể nhận giá trị nhập vào lúc chạy.
  - `long small = 5; int h = small;` → vẫn CS0266, dù 5 vừa `int`.
  - Giống C.3: lúc compile chỉ có kiểu khai báo.
  - Riêng hằng số viết thẳng trong code thì compiler thấy giá trị: `byte b = 5;` được.
- `double` → `int`: **cắt bỏ phần thập phân** (về phía 0), không làm tròn: `(int)3.99` = `3`, `(int)-2.7` = `-2`.
- Tràn số mặc định **unchecked**: giữ phần bit vừa kiểu, âm thầm ra số khác.
  - `(int)2147483648` = `-2147483648`; `int.MaxValue + 1` (qua biến) = `-2147483648`.
  - ⚠️ Không lỗi, không cảnh báo → bug khó thấy.
- `checked(...)` → tràn số ném `OverflowException`.

## 3. Unboxing phải đúng kiểu

- Hộp chứa `int` → chỉ unbox được ra `int` (A.4).
- `(long)box` → `InvalidCastException`, dù `int` → `long` bình thường đổi ngầm được.
- Muốn `long`: unbox đúng kiểu rồi mới đổi số → `(long)(int)box`.

## 4. Reference: upcast, downcast, `as`, `is`

| Cách viết | Đúng kiểu | Sai kiểu |
| --- | --- | --- |
| Upcast `Animal a = dog;` | Ngầm định, luôn được | — |
| Downcast `(Cat)x` | Ra `Cat` | `InvalidCastException` |
| `x as Cat` | Ra `Cat` | `null` |
| `x is Cat c` | `true`, gán vào `c` | `false` |

- Ép kiểu reference **không đổi object**: chỉ đổi kiểu khai báo — cách compiler nhìn object.
  - Kiểu khai báo thuộc về **biến**; object chỉ có một kiểu thật (type pointer).
  - `var` lấy kiểu của vế phải: `var d = new Dog();` → `d` khai báo `Dog`.
  - Gọi method của lớp cha (`d.Introduce()`, C.1) = upcast ngầm: `this` là chính object `Dog`, nhưng compiler nhìn nó như `Animal`.
- Kiểm tra kiểu lúc chạy = so type pointer của object với kiểu đích (0.1).
- `as` sai kiểu thì **im lặng**: trả `null`, chương trình chạy tiếp.
  - Lỗi chỉ bùng ra khi dùng biến đó (`d.Bark()` → `NullReferenceException`), có thể cách xa chỗ ép cả trăm dòng hoặc ở method khác.
  - Thông báo lỗi chỉ nói "null", không nói kiểu thật → phải lần ngược tìm chỗ biến thành `null`.
- `(Cat)x` sai kiểu → ném lỗi **ngay tại chỗ ép** (fail fast), báo rõ kiểu thật của object.
- Chọn cách nào:
  - `(Cat)x`: chắc chắn đúng kiểu; sai là bug → để ném lỗi đúng chỗ.
  - `as` / `is`: có thể không phải `Cat` và cả 2 trường hợp đều bình thường → kiểm tra ngay dòng sau.
  - `is Cat c` gọn hơn `as` + kiểm tra `null`.
