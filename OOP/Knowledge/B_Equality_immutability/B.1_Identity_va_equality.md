# B.1 Identity và equality

Liên quan: [[oop_learning_plan]] · Trước: [[A.6_Object_mutable_va_aliasing]] · Sau: [[B.2_Contract_equals_hashCode]] · Nền: [[A.4_Boxing_unboxing]] (cache `Integer`) · Bytecode: [[B.1.1_Bytecode_equality_va_Object]]

> - **Identity** = cùng một object (cùng địa chỉ).
> - **Equality** = hai object được coi là bằng nhau theo nghĩa nghiệp vụ.
> - Java có 2 cách so:
>   - `==` trên reference **luôn** so identity — Java không cho overload toán tử.
>   - `equals` là method **virtual** của `Object` → chọn code lúc chạy theo **class thật** của object; bản mặc định của `Object` so identity.
> - Vì vậy 2 object `Money` cùng số tiền: `==` ra `false`, `equals` ra `true` — khai báo `Money` hay `Object` đều vậy.
> - Gọi `a.equals(b)` khi `a` là `null` → `NullPointerException`; `Objects.equals(a, b)` an toàn null.
> - Bẫy: `==` trên `Integer` (cache -128..127) và `String` (string pool) đôi khi ra `true` — trùng hợp identity, không phải so giá trị.
> - C#: `==` overload được và chọn theo kiểu khai báo — Java không có chuyện đó.

```java
import java.util.*;

class Lab {
    public static void main(String[] args) {
        var m1 = new Money(10);
        var m2 = new Money(10);
        Object o1 = m1, o2 = m2;

        System.out.println(m1 == m2);                  // (1) false
        System.out.println(m1.equals(m2));             // (2) true
        System.out.println(o1 == o2);                  // (3) false
        System.out.println(o1.equals(o2));             // (4) true
        System.out.println(o1 == m1);                  // (5) true

        Money none = null;
        System.out.println(Objects.equals(none, m1));  // (6) false
        System.out.println(none.equals(m1));           // (7) NullPointerException
    }
}

class Money {
    final int amount;
    Money(int amount) { this.amount = amount; }

    @Override
    public boolean equals(Object obj) {
        return obj instanceof Money m && m.amount == amount;
    }

    @Override
    public int hashCode() { return Integer.hashCode(amount); }
}
```

| Câu hỏi | Đáp |
| --- | --- |
| 1. (1)–(7) in gì? | `false` · `true` · `false` · `true` · `true` · `false` · `NullPointerException`<br>(1), (3): 2 object khác nhau → `==` so địa chỉ.<br>(5): `o1` và `m1` trỏ cùng một object |
| 2. (4) khai báo `Object` mà vẫn chạy `Money.equals`? | Có — `equals` virtual, chọn theo **klass pointer** của object thật, không theo kiểu khai báo |
| 3. Sao không cho `m1 == m2` so `amount` như C#? | Java không có operator overloading → `==` trên reference luôn so địa chỉ, so giá trị phải gọi `equals` |
| 4. `Money` không `extends` gì sao override được `equals`? | javac tự ghi lớp cha là `java.lang.Object` — mọi class đều có gốc `Object` |

## 1. `==` so identity, `equals` chọn lúc chạy
| | `==` | `equals` |
| --- | --- | --- |
| Bản chất | **toán tử** của ngôn ngữ, không overload được | **instance method virtual** của `Object` |
| Trên reference so gì | 2 địa chỉ (identity) — luôn vậy | do class tự viết.<br>Không override → bản của `Object`: `this == obj` |
| Chọn lúc | không có gì để chọn — javac sinh sẵn lệnh so 2 reference | **runtime**, theo **klass pointer** của object thật → vtable |
| (1) `m1 == m2`, (3) `o1 == o2` | so địa chỉ → `false` | |
| (2) `m1.equals(m2)`, (4) `o1.equals(o2)` | | `Money.equals` → `true` |

Bytecode từng lệnh, theo dõi stack: [[B.1.1_Bytecode_equality_va_Object]].

- ⭐ Kiểu khai báo **không** làm đổi `==`: biến `Money` hay `Object` đều so reference.
- ⭐ `equals` có polymorphism: biến khai báo `Object` vẫn chạy `Money.equals` (vtable — C.1).
- Code generic (`<T> boolean same(T a, T b)`) cũng vậy: `a == b` so reference, so giá trị → `a.equals(b)` / `Objects.equals(a, b)`.
- `==` trên primitive (`int`, `double`…) so **giá trị** — primitive không có identity.
- `==` an toàn và đúng khi: so với `null`, so hằng `enum` (mỗi hằng một object duy nhất), cố ý so identity.

## 2. `equals` tự viết và `null`
- Gọi method trên biến `null` → `NullPointerException` → (7) `none.equals(m1)` nổ trước khi vào `equals`.
- `Objects.equals(a, b)` (JDK 7) xử lý null giúp:
  ```java
  // java.util.Objects.equals — source JDK
  return (a == b) || (a != null && a.equals(b));
  // cùng object / cả 2 null → true · a null, b không → false · còn lại → a.equals(b) (virtual)
  ```
- So với hằng: đặt hằng đứng trước — `"admin".equals(role)` không nổ khi `role` là `null`.
- Viết `equals` chuẩn: tham số **`Object`**, kiểm tra kiểu bằng `instanceof` (pattern `obj instanceof Money m`, Java 16).
  - `null instanceof Money` → `false` → tự xử lý trường hợp `obj` null.
- `@Override` chỉ để javac kiểm tra chữ ký — ghi sai (`equals(Money)`) thì báo lỗi thay vì âm thầm thành overload (bẫy ở B.2 mục 6).
- Override `equals` thì phải override `hashCode` đi cặp (B.2).
- `record` (B.5) sinh sẵn `equals`, `hashCode`, `toString` khớp nhau.

## 3. Mọi class ngầm kế thừa `Object`
- Class không ghi `extends` → javac tự ghi lớp cha là `java.lang.Object`.
  - Constructor nào cũng gọi constructor của `Object` trước (C.4).
  - Bytecode: [[B.1.1_Bytecode_equality_va_Object]].

| Viết | Lớp cha javac ghi |
| --- | --- |
| `class Money` | `java.lang.Object` |
| `enum Color` | `java.lang.Enum<Color>` (→ `Object`) |
| `record Point(int x, int y)` | `java.lang.Record` (→ `Object`) — B.5 |
| `int[]`, `String[]` | `Object` — mảng là object, JVM tự tạo class mảng |
| `interface Shape` | không có lớp cha.<br>Nhưng object cài nó luôn là `Object` → biến `Shape` vẫn gọi được `equals` / `toString` |

| Member của `Object` | Override? |
| --- | --- |
| `equals(Object)`, `hashCode()`, `toString()` | ✅ |
| `clone()` (`protected`) | ✅ — kèm `implements Cloneable` |
| `finalize()` | ✅ nhưng deprecated (sắp bỏ) |
| `getClass()`, `wait(…)`, `notify()`, `notifyAll()` | ❌ `final` |

- `Klass` của `Money` **chép vtable của `Object`** (các method virtual: `equals`, `hashCode`, `toString`…).
  - Override `equals` → ô `equals` trỏ sang code của `Money` → gọi qua biến `Object` vẫn tới đúng `Money.equals` (vtable — C.1).

## 4. Bẫy `==`: cache `Integer` và `String`
- `Integer` là object → `==` so reference như mọi object.
- Autobox `Integer a = 127` chạy `Integer.valueOf(127)` — **cache sẵn hộp -128..127** (A.4):
  ```java
  Integer a = 127, b = 127;
  System.out.println(a == b);       // true  — cùng hộp trong cache
  Integer c = 128, d = 128;
  System.out.println(c == d);       // false — 2 hộp mới
  System.out.println(c.equals(d));  // true
  int e = 128;
  System.out.println(c == e);       // true  — 1 bên là int → unbox c, so giá trị
  ```
  - `Long`, `Short`, `Byte` cũng cache -128..127, `Character` cache 0..127; `Double` / `Float` không cache.
  - Test với số nhỏ thì pass, lên production số lớn thì sai → bug khó thấy.
- `String`: literal được **intern** (string pool) → 2 literal giống nhau là cùng object (B.3):
  ```java
  String s = "hi";
  System.out.println(s == "hi");              // true  — cùng object trong pool
  System.out.println(s == new String("hi"));  // false — object mới
  String part = "h";
  System.out.println(s == part + "i");        // false — nối lúc chạy → object mới
  ```
- ⭐ Quy tắc: so giá trị object (kể cả `Integer`, `String`) **luôn** dùng `equals` / `Objects.equals`.
  - `==` chỉ cho primitive, `null`, `enum`, hoặc khi cố ý so identity.
