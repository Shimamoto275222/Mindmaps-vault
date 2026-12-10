# B.3 `String`

Liên quan: [[oop_learning_plan]] · Trước: [[B.2_Contract_equals_hashCode]] · Sau: [[B.4_Immutability]] · Nền: [[B.1_Identity_va_equality]] (`==` so reference) · Bytecode: [[B.1.1_Bytecode_equality_va_Object]] (mục 5: literal, `new String`, nối chuỗi)

> - `String` là class `final`, **immutable**: mọi phép "sửa" (`+=`, `replace`, `toUpperCase`…) tạo object mới.
> - `==` trên `String` so **reference** như mọi object (B.1) — so nội dung phải `equals`.
> - Immutable ⇒ chia sẻ an toàn như copy ⇒ JVM gom literal và hằng lúc compile vào **string pool**: cùng nội dung → cùng một object.
>   - Chuỗi tạo lúc chạy (`new String`, nối có biến, đọc từ input) **không** vào pool → `==` ra `false`.
> - Bên trong: mảng `byte[]` + cờ mã hoá (**compact strings**, JDK 9) + `hash` cache sẵn.
> - `switch` trên `String` = `hashCode` chọn nhánh + `equals` chốt — dựa đúng contract B.2.

```java
class Lab {
    public static void main(String[] args) {
        String a = "hello";
        String b = "hello";
        String c = new String("hello");
        String d = "hel" + "lo";             // hằng lúc compile
        String part = "hel";
        String e = part + "lo";              // nối lúc chạy

        System.out.println(a == b);            // (1) true
        System.out.println(a == c);            // (2) false
        System.out.println(a.equals(c));       // (3) true
        System.out.println(a == d);            // (4) true
        System.out.println(a == e);            // (5) false
        System.out.println(a == c.intern());   // (6) true

        String s = a;
        s += " world";
        System.out.println(a);                 // (7) hello
    }
}
```

| Câu hỏi | Đáp |
| --- | --- |
| 1. (1)–(7) in gì? | `true` · `false` · `true` · `true` · `false` · `true` · `hello` |
| 2. String pool có giống cache `Integer` (B.1 mục 4)? | Cùng ý tưởng — chia sẻ 1 object cho giá trị giống nhau (**Flyweight**), an toàn nhờ immutable.<br>Khác chỗ áp dụng: pool cho literal / hằng, cache `Integer` cho `valueOf(-128..127)` |
| 3. `"hel" + "lo"` khác `part + "lo"` chỗ nào? | `"hel" + "lo"` là **hằng lúc compile** → javac gộp sẵn thành literal `"hello"` → vào pool.<br>`part` là biến thường → nối lúc chạy → object mới |

```
STACK          HEAP
a [●]──┬────►  "hello"         ← string pool (literal / hằng) ◄── c.intern() trả về object này
b [●]──┤
d [●]──┘
c [●]───────►  "hello"         ← object mới (new String)
e [●]───────►  "hello"         ← object mới (nối lúc chạy)
s [●]───────►  "hello world"   ← object mới do +=
```

| Dòng | Vì sao |
| --- | --- |
| (1) | literal nằm trong **string pool** → `a`, `b` cùng một object |
| (2) | `new String(…)` luôn tạo object mới, không vào pool → `==` so reference → `false` |
| (3) | `String.equals` so **nội dung** |
| (4) | `"hel" + "lo"` gộp lúc compile → chính literal `"hello"` |
| (5) | nối có biến → chạy lúc runtime → object mới |
| (6) | `intern()` tra pool **theo nội dung** → trả object đã có (chính `a`) |
| (7) | `s += …` → `s = s + …` → object mới, **gán lại** `s`.<br>`a` không đổi (A.3) |

## 1. String pool (interning)
- Lúc chạy, lần đầu dùng một literal, JVM tra **string pool** (bảng `StringTable` của HotSpot) theo nội dung:
  - Có rồi → trả object cũ.
  - Chưa có → tạo object `String`, cất vào pool.
  - ⇒ Mọi chỗ dùng cùng một literal (kể cả ở class khác) đều nhận **cùng một object**.
- Hằng lúc compile cũng được gộp sẵn rồi vào pool: `"a" + "b"`, `static final String X = "a"; X + "b"`.
- Chuỗi tạo lúc chạy (input, DB, `new String`, nối có biến, `StringBuilder.toString()`) **không** tự vào pool.
  - `intern()` thủ công — hiếm khi nên dùng.
- Pool nằm trên heap (từ JDK 7); chuỗi trong pool không còn ai trỏ thì GC vẫn dọn được.
- javac ghi gì cho literal, `new String`, nối chuỗi: [[B.1.1_Bytecode_equality_va_Object]] mục 5.
- ⭐ Pool chỉ là **tối ưu bộ nhớ** — `==` ra `true` là **trùng hợp identity**.
  - So nội dung luôn dùng `equals`.

## 2. Bên trong `String` — vì sao immutable
- `public final class String` — không ai viết được lớp con "String mutable" phá immutability (C.2).
- Field chính (JDK 9+):

| Field | Vai trò |
| --- | --- |
| `private final byte[] value` | ký tự đã mã hoá |
| `private final byte coder` | `LATIN1` (1 byte / ký tự) hoặc `UTF16` (2 byte / ký tự) |
| `private int hash` | cache `hashCode`, tính lần đầu gọi |

- **Compact strings** (JDK 9): chuỗi toàn ký tự Latin-1 (`"hello"`) lưu 1 byte / ký tự; có ký tự ngoài Latin-1 (`"Hiếu"`) thì cả chuỗi lưu UTF-16, 2 byte / ký tự.
  - Trước JDK 9: luôn `char[]`, 2 byte / ký tự.
- `final` chỉ khoá biến `value`, không khoá mảng (B.4) → immutable thật nhờ thêm:
  - Mảng `private`, không method nào sửa nó.
  - Nhận vào thì copy (`new String(char[])`), trả ra cũng copy (`toCharArray()`, `getBytes()`) — defensive copy (B.4).
  - `new String("hello")` tạo vỏ mới nhưng dùng chung mảng `value` với bản gốc — an toàn vì không ai sửa được.
- Immutable → chia sẻ 1 object **an toàn như copy** (kết luận A.6). Nhờ vậy:
  - String pool an toàn.
  - **Làm key `HashMap` an toàn** (hash không đổi — B.2 mục 5), cache được `hash`.
  - Thread-safe không cần lock.
  - Tên file, URL, tên class truyền vào API không bị đổi sau khi đã kiểm tra quyền.
- Cái giá: mỗi lần "sửa" = object mới.
  - `+=` trong vòng lặp → mỗi vòng copy cả chuỗi sang object mới → O(n²) → dùng **`StringBuilder`** (mảng `byte[]` tự nới khoảng gấp đôi; `ArrayList` thì 1,5 lần — A.6.1).
  - `+` ngoài vòng lặp: javac (JDK 9+) dịch sang cơ chế nối chuỗi tối ưu của JVM → không cần tự viết `StringBuilder`.
  - `StringBuilder` không thread-safe; `StringBuffer` có `synchronized` (bản cũ, chậm hơn).

## 3. So sánh chuỗi thực tế
- `equals` so **từng ký tự**, phân biệt hoa thường.
- Không phân biệt hoa thường: `a.equalsIgnoreCase(b)`.
  - Key không phân biệt hoa thường: `HashMap` không nhận comparator → chuẩn hoá key (`toLowerCase(Locale.ROOT)`) hoặc dùng `new TreeMap<>(String.CASE_INSENSITIVE_ORDER)`.
- `toLowerCase()` / `toUpperCase()` không truyền `Locale` → theo locale của máy (bẫy chữ `I` tiếng Thổ Nhĩ Kỳ) → so key / mã thì truyền `Locale.ROOT`.
- So thứ tự: `compareTo` (theo mã UTF-16 từng ký tự), không theo bảng chữ cái tiếng Việt → sắp xếp tên người dùng `Collator`.
- Biến có thể `null`: `"admin".equals(role)` hoặc `Objects.equals(a, b)` (B.1 mục 2).
- `String.hashCode` có **công thức cố định** trong Javadoc: `s[0]*31^(n-1) + s[1]*31^(n-2) + … + s[n-1]` → cùng chuỗi ra cùng hash ở mọi lần chạy, mọi máy.
  - Nhờ vậy javac dùng được hash làm hằng trong `switch` (mục 4).
  - Đổi lại, kẻ xấu tính trước được các chuỗi trùng hash (`"Aa"` và `"BB"` cùng `2112`) → `HashMap` đỡ bằng cây hoá ngăn (B.2 mục 1).
  - C#: hash `string` random theo process.

## 4. `switch` trên `String`
```java
class Lab {
    public static void main(String[] args) {
        String cmd = "stop";
        switch (cmd) {
            case "start" -> System.out.println("Bắt đầu");
            case "stop"  -> System.out.println("Dừng");
            default      -> System.out.println("?");
        }
    }
}
```
javac dịch thành 2 lần `switch` trên `int` (ý tưởng):
```java
int idx = -1;
switch (cmd.hashCode()) {                                    // 1. hash chọn nhánh
    case 109757538: if (cmd.equals("start")) idx = 0; break;   // 2. equals chốt
    case 3540994:   if (cmd.equals("stop"))  idx = 1; break;
}
switch (idx) {
    case 0 -> System.out.println("Bắt đầu");
    case 1 -> System.out.println("Dừng");
    default -> System.out.println("?");
}
```
- ⭐ Đúng contract B.2: `equals` bằng ⇒ hash bằng → chỉ cần thử `equals` trong nhánh có hash khớp.
  - Vẫn phải `equals`: chuỗi khác có thể trùng hash (`"Aa"` / `"BB"`).
- Hash ghi cứng làm hằng được vì công thức `String.hashCode` cố định (mục 3).
- `cmd` là `null` → gọi `hashCode()` trên `null` → `NullPointerException`.
  - Muốn nhận `null` thì thêm `case null ->` (Java 21).
