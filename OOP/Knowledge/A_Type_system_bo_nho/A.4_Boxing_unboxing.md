# A.4 Boxing và unboxing

Liên quan: [[oop_learning_plan]] · Trước: [[A.3_Truyen_tham_so]] · Sau: [[A.5_Boxing_va_generics]] · Nền: [[A.1_Value_type_va_reference_type]] · [[0.1_Class_va_object]] (header, klass pointer) · Bytecode: [[A.4.1_Bytecode_boxing_unboxing]]

> - **Boxing** xảy ra khi giá trị nguyên thuỷ đi vào chỗ cần object (`Object`, `List<Integer>`, varargs `Object...`) → javac **tự chèn** `Integer.valueOf(x)` (*autoboxing*).
>   - `valueOf` trả hộp **dùng chung** cho -128..127 (cache), ngoài khoảng đó tạo **hộp mới** trên heap.
> - **Unboxing**: javac chèn `x.intValue()` → copy giá trị ra.
>   - Từ `Object` phải ép **đúng wrapper** trước: `(long) o` với hộp `Integer` → `ClassCastException`.
>   - Hộp `null` → `NullPointerException`.
> - Giá: mỗi hộp mới = **1 object trên heap + việc cho GC**.
> - `==` giữa 2 wrapper so **reference** → chỉ "đúng" với số nhỏ nhờ cache; so giá trị dùng `equals`.

```java
import java.util.*;

class Lab {
    public static void main(String[] args) {
        int a = 500;
        Integer boxed = a;                   // (1)
        a = 10;
        System.out.println(boxed);           // (2) 500

        Object o = 42;                       // (3)
        int  b = (int) o;                    // (4) ✅
        long c = (int) o;                    // (5) ✅

        List<Integer> list = new ArrayList<>();
        list.add(a);                         // (6)
        int first = list.get(0);             // (7)

        Integer x = 127, y = 127;
        Integer p = 128, q = 128;
        System.out.println(x == y);          // (8)  true
        System.out.println(p == q);          // (9)  false
        System.out.println(p.equals(q));     // (10) true
        System.out.println(p == 128);        // (11) true

        // (12), (13) ném exception — thử từng dòng
        long d = (long) o;                   // (12) ❌ ClassCastException
        Integer missing = null;
        int n = missing;                     // (13) ❌ NullPointerException
    }
}
```

| Câu hỏi | Đáp |
| --- | --- |
| 1. (2) in gì? Dòng (1) làm gì trong bộ nhớ? | `500`<br>javac chèn `Integer.valueOf(a)` → tạo **hộp** `Integer` trên heap (header + `value = 500`, **bản copy**), `boxed` giữ reference |
| 2. (4), (5), (12) thì sao? | (4) ✅ `42` — ép `o` sang `Integer` rồi unbox<br>(5) ✅ `42` — unbox ra `int`, rồi `int` → `long`<br>(12) compile ✅, chạy ❌ `ClassCastException` — hộp là `Integer`, không phải `Long` |
| 3. (6), (7) có box / unbox không? | (6) box — `List<Integer>` chỉ chứa object<br>(7) unbox — `get` trả `Integer` |
| 4. (8)–(11) in gì? | `true` — 127 trong cache, cùng 1 hộp<br>`false` — 128 ngoài cache, 2 hộp, `==` so reference<br>`true` — `equals` so giá trị<br>`true` — `Integer == int` → unbox, so số |
| 5. (13)? | `NullPointerException` — unbox = gọi `intValue()` trên `null` |
| 6. `int n = 42; n.toString();`? | ❌ `error: int cannot be dereferenced` — nguyên thuỷ không có method |

## 1. Boxing / unboxing là gì
- `Object`, interface, tham số kiểu của generic đều là reference type → biến phải trỏ tới **object thật** có header (mark word + klass pointer).
- `int` chỉ là 4 byte trần, **không header** (A.1) → không có gì để trỏ.
- Mỗi kiểu nguyên thuỷ có một **wrapper class**: `Byte Short Integer Long Float Double Character Boolean`.
- **Boxing** — javac chèn `Integer.valueOf(a)`:
  1. Giá trị trong -128..127 → trả hộp **dựng sẵn** trong cache.
  2. Ngoài khoảng → `new Integer(a)`: object mới trên heap (header + field `final int value`).
  3. Trả reference tới hộp.
- **Unboxing** — javac chèn `boxed.intValue()`: đọc field `value`, **copy** ra.
- Bytecode từng lệnh, theo dõi stack: [[A.4.1_Bytecode_boxing_unboxing]].

```
STACK                HEAP
a     [ 10 ]  ← a = 10 chỉ ghi vào ô a
boxed [ ● ]──────► ┌ object Integer ──────────────────┐
                   │ mark word                         │
                   │ klass pointer → Klass Integer     │ ← cho biết "đây là Integer"
                   │ value = 500   (final)             │ ← bản copy lúc boxing
                   └───────────────────────────────────┘
```

- ⭐ Hộp chứa **bản copy** → sửa biến gốc sau đó không ảnh hưởng hộp.
- ⭐ Wrapper **immutable** (`value` là `final`): không sửa được giá trị trong hộp.
  - `boxed++` = unbox, cộng 1, **box ra hộp mới**, gán lại `boxed`.
- HotSpot 64-bit: hộp `Integer` = 16 byte (header 12 + `value` 4) để chở 4 byte dữ liệu.

## 2. Vì sao có boxing — cái giá
- Hệ thống kiểu Java **không thống nhất**: 8 kiểu nguyên thuỷ không phải object, không kế thừa `Object`, không có method.
- Nhưng `Object`, collection, generic chỉ làm việc với reference → cần wrapper.
  - `List<int>` → `error: unexpected type` (`required: reference`, `found: int`) → A.5.
- Java 5 thêm **autoboxing**: javac tự chèn `valueOf` / `xxxValue()`; trước đó phải viết tay.
- ⭐ Giá: mỗi lần box ngoài cache = **1 object trên heap + việc cho GC**, đọc giá trị phải đi theo reference.
  ```java
  Long sum = 0L;                             // ❌ Long, không phải long
  for (long i = 0; i < 1_000_000; i++) {
      sum += i;                              // unbox sum, cộng, box ra Long MỚI → ~1 triệu object
  }
  ```
  - Sửa: `long sum = 0L;`.
- C2 đôi khi bỏ được cặp box / unbox khi hộp không thoát khỏi method (escape analysis, A.2) — đừng dựa vào.

## 3. Unboxing phải đúng wrapper
`long d = (long) o;` — `o` đang chứa hộp `Integer`:
- **Compile ✅**: javac chỉ biết `o` là `Object`; ép `Object` → `long` hợp lệ (từ Java 7) = **ép reference sang `Long`** rồi unbox.
- **Chạy ❌ `ClassCastException`**: `class java.lang.Integer cannot be cast to class java.lang.Long …` — hộp là `Integer`.
- ⭐ Unboxing **không chuyển đổi số**: `Integer` chỉ unbox ra `int`.
  - Đổi `int` → `long` là bước **chuyển đổi** riêng, javac chỉ chèn khi **lúc compile biết chắc** nguồn là `int` — ở đây không biết.

```java
long c  = (int) o;                    // ép sang Integer, unbox ra int, rồi int → long ngầm
long c2 = ((Number) o).longValue();   // Integer, Long… đều là Number → linh hoạt
```

- Boxing cũng chỉ ra **đúng** wrapper của kiểu đó:
  - `Long x = 5;` → `error: incompatible types: int cannot be converted to Long` (phải viết `5L`).

### `(T)x` làm nhiều việc khác nhau
Cùng cú pháp, javac sinh lệnh khác nhau tuỳ **kiểu của `x` lúc compile**:

| `(T)x` khi… | Thực chất | Đổi dữ liệu? |
| --- | --- | --- |
| số → số (`(int) myLong`) | **chuyển đổi số** | ✅ đổi cách biểu diễn |
| `Object` → nguyên thuỷ (`(int) o`) | **ép reference sang wrapper** + **unboxing** | ❌ phải **đúng wrapper** |
| wrapper → nguyên thuỷ (`(long) boxed`, `boxed` là `Integer`) | unbox ra `int` + chuyển `int` → `long` | ✅ lúc compile biết chắc là `Integer` |
| reference → reference (`(Dog) animal`) | **ép kiểu reference** — kiểm tra kiểu, giữ nguyên reference | ❌ |

- ⭐ `(long) o` và `(long) boxed`: cùng cú pháp, khác **kiểu lúc compile** (`Object` vs `Integer`) → một cái ném exception, một cái chạy đúng.
- Chuyển đổi số (mở rộng / thu hẹp, tràn số) và ép kiểu reference: C.6.
- C#: unbox sai kiểu ném `InvalidCastException` — cùng bản chất.

## 4. Boxing ngầm — nhìn kiểu đích
| Chỗ | Box? | Vì sao |
| --- | --- | --- |
| `Object o = 42` | ✅ | đích kiểu `Object` |
| `list.add(a)` (`List<Integer>`) | ✅ | không có `List<int>`; sau erasure là `add(Object)` (A.5) |
| `map.put("k", a)` (`Map<String, Integer>`) | ✅ | key và value đều là object |
| `System.out.printf("%d%n", a)` | ✅ | varargs `Object...` → box từng giá trị + tạo mảng `Object[]` |
| `String.valueOf(a)`, `Integer.toString(a)` | ❌ | có overload nhận `int` |
| `System.out.println(a)` | ❌ | có `println(int)` |

| Chỗ | Unbox? | Vì sao |
| --- | --- | --- |
| `int first = list.get(0)` | ✅ | `get` trả `Integer` |
| `boxed + 1`, `boxed++` | ✅ | toán tử số chỉ làm trên nguyên thuỷ (`++` còn box lại hộp mới) |
| `boxed == 128` | ✅ | một vế là nguyên thuỷ → so số |
| `if (flag)` với `Boolean flag` | ✅ | điều kiện cần `boolean` |

- ⭐ Box / unbox xảy ra mỗi khi kiểu nguồn và kiểu đích lệch nhau — kể cả **tham số của method** mình gọi, không cần tự viết `Integer`.
- ⭐ Bẫy overload: javac chọn overload **không cần boxing** trước (C.3):
  ```java
  List<Integer> list = new ArrayList<>(List.of(10, 20, 30));
  list.remove(1);                     // remove(int index) → xoá phần tử ở vị trí 1 → [10, 30]
  list.remove(Integer.valueOf(10));   // remove(Object) → xoá giá trị 10 → [30]
  ```

## 5. Gọi method trên kiểu nguyên thuỷ
- `int` không phải object → **không có method nào**:
  ```java
  int n = 42;
  n.toString();       // ❌ error: int cannot be dereferenced
  n.getClass();       // ❌ error: int cannot be dereferenced
  ```
- Dùng **static method** của wrapper — không box: `Integer.toString(n)`, `Integer.compare(a, b)`, `Integer.hashCode(n)`, `Integer.parseInt("42")`.
- Cần object thật (gọi `getClass()`, đưa vào chỗ cần `Object`) → phải box:
  ```java
  Object o = n;
  System.out.println(o.getClass());   // class java.lang.Integer
  ```
- C#: `int` có method (`n.ToString()`) và gọi không cần box — Java không có khái niệm method trên nguyên thuỷ.

## 6. Mỗi lần box ngoài cache = một hộp mới
`Integer.valueOf` trong JDK (rút gọn):
```java
public static Integer valueOf(int i) {
    if (i >= IntegerCache.low && i <= IntegerCache.high)
        return IntegerCache.cache[i + (-IntegerCache.low)];   // hộp dựng sẵn, dùng chung
    return new Integer(i);                                     // hộp mới
}
```
- (8) `true`: 127 nằm trong cache → `x`, `y` cùng **một hộp**.
- (9) `false`: 128 ngoài cache → **2 hộp khác nhau**; `==` giữa 2 `Integer` so **reference**.
- (10) `true`: `equals` so **giá trị** (và kiểu).
- (11) `true`: `Integer == int` → unbox `p`, so số.
- ⭐ So sánh wrapper luôn dùng `equals` (hoặc unbox ra nguyên thuỷ).
  - `==` đúng với số nhỏ chỉ nhờ cache → bug chỉ lộ ra khi số > 127.
- Cache: `Byte`, `Short`, `Long` -128..127 · `Character` 0..127 · `Boolean` 2 hằng `TRUE` / `FALSE` · `Float`, `Double` không cache.
- Cận trên cache `Integer` nâng được (`-XX:AutoBoxCacheMax=…`) → càng không được dựa vào `==`.
- `new Integer(5)` luôn tạo hộp mới — deprecated từ Java 9, đánh dấu sẽ xoá (*forRemoval*) từ Java 16.
- Bẫy `equals` khác wrapper: `Long.valueOf(127).equals(127)` → `false` — `127` box thành `Integer`, `Long.equals` đòi đúng `Long`.
  - Cùng wrapper thì không sao: `Integer a = 127, b = 127; a.equals(b)` → `true` (cả hai đã box thành `Integer`).
  - Bug hay gặp: `Map<Long, String> map` có key `5L` mà `map.get(5)` → `null` (`5` box thành `Integer`) → viết `map.get(5L)`.
- Identity và equality: B.1.

## 7. Unbox `null` → `NullPointerException`
- Wrapper là reference → nhận được `null`; nguyên thuỷ thì không.
- Unbox = gọi `intValue()` trên hộp → hộp `null` → `NullPointerException` ngay chỗ unbox ngầm, dù code không thấy lời gọi method nào.
- Từ JDK 15 thông báo chỉ rõ chỗ hỏng (*helpful NPE*): `Cannot invoke "java.lang.Integer.intValue()" because … is null`.
- ⭐ Bẫy hay gặp:
  ```java
  Map<String, Integer> stock = new HashMap<>();
  int qty  = stock.get("apple");                // ❌ NPE: không có key → get trả null → unbox
  int qty2 = stock.getOrDefault("apple", 0);    // ✅

  boolean flag = false;
  Integer maybe = null;
  Integer r = flag ? 0 : maybe;                 // ❌ NPE: biểu thức ?: có kiểu int → unbox maybe
  ```
  - `?:` trộn `int` và `Integer` thì kết quả là `int` → nhánh `Integer` bị unbox, dù đích là `Integer`.
- C#: biến `int` không bao giờ null (muốn null phải `int?`) — Java đẩy rủi ro null sang mọi chỗ dùng wrapper.
