# B.2 Contract `equals` / `hashCode`

Liên quan: [[oop_learning_plan]] · Trước: [[B.1_Identity_va_equality]] · Sau: [[B.3_String]] · Nền: [[A.6.1_Mang_va_List]] (bên trong `ArrayList`)

> - **Hash table** (`HashMap`, `HashSet`) chia phần tử vào các **ngăn (bucket)** → tìm gần O(1) thay vì duyệt cả list O(n).
>   - `hashCode()` **chọn ngăn**, `equals` **chốt kết quả** trong ngăn.
>   - `HashSet` chạy trên một `HashMap` (phần tử là key).
> - `hashCode` mặc định của `Object` dựa trên **identity** (không đọc field) → override `equals` mà quên `hashCode` thì 2 object bằng nhau nằm 2 ngăn → `HashSet` / `HashMap` **không tìm thấy**.
>   - javac mặc định không báo gì.
> - Contract bắt buộc: **`equals` bằng ⇒ `hashCode` bằng**.
>   - Chiều ngược lại không cần (collision hợp lệ, chỉ chậm).
> - Hash được **lưu lúc `add`**, không tính lại → sửa field dùng trong hash khi object đang ở trong set / làm key thì thành **phần tử ma**.
>   - ⇒ `equals` / `hashCode` chỉ dựa trên **field không đổi**, key nên immutable.
> - Bẫy kinh điển: viết `equals(Money)` thay vì `equals(Object)` → thành **overload**, collection không bao giờ gọi tới → `@Override` bắt lỗi này lúc compile.

```java
import java.util.*;

class Lab {
    public static void main(String[] args) {
        var list = new ArrayList<Money>();
        list.add(new Money(10));
        System.out.println(list.contains(new Money(10)));   // (1) true

        var set = new HashSet<Money>();
        set.add(new Money(10));
        System.out.println(set.contains(new Money(10)));    // (2) false (gần như luôn)
    }
}

class Money {
    int amount;
    Money(int amount) { this.amount = amount; }

    @Override
    public boolean equals(Object obj) {
        return obj instanceof Money m && m.amount == amount;
    }
    // không override hashCode — javac vẫn compile bình thường
}
```
```java
// Vòng 2: Money override ĐỦ equals + hashCode, rồi sửa khi đang trong set

import java.util.*;

class Lab {
    public static void main(String[] args) {
        var m = new Money(10);
        var set = new HashSet<Money>();
        set.add(m);

        m.amount = 20;

        System.out.println(set.contains(m));               // (3) false
        System.out.println(set.contains(new Money(20)));   // (4) false
        System.out.println(set.contains(new Money(10)));   // (5) false
        System.out.println(set.size());                    // (6) 1
    }
}

class Money {
    int amount;
    Money(int amount) { this.amount = amount; }

    @Override
    public boolean equals(Object obj) {
        return obj instanceof Money m && m.amount == amount;
    }

    @Override
    public int hashCode() { return Integer.hashCode(amount); }
}
```
```java
// Vòng 3: equals nhận Point (overload), không phải equals(Object)

import java.util.*;

class Lab {
    public static void main(String[] args) {
        var a = new Point(1, 2);
        var b = new Point(1, 2);
        Object ob = b;

        System.out.println(a.equals(b));      // (7) true
        System.out.println(a.equals(ob));     // (8) false

        var set = new HashSet<Point>();
        set.add(a);
        System.out.println(set.contains(b));  // (9) false
    }
}

class Point {
    final int x, y;
    Point(int x, int y) { this.x = x; this.y = y; }

    public boolean equals(Point other) {              // thiếu @Override — chữ ký khác equals(Object)
        return other != null && x == other.x && y == other.y;
    }

    @Override
    public int hashCode() { return Objects.hash(x, y); }
}
```

| Câu hỏi | Đáp |
| --- | --- |
| 1. (1), (2) in gì? | `true` — `ArrayList` duyệt hết, gọi `equals`.<br>`false` — 2 object khác identity → 2 hash khác → `equals` **không được gọi** |
| 2. 2 object `equals` bằng nhau có được nằm 2 ngăn khác nhau? | **Có thể xảy ra nhưng không được phép** → set mất phần tử, chứa trùng lặp.<br>⇒ `equals` bằng ⇒ hash bằng |
| 3. 2 object khác nhau trùng hash? | Cùng ngăn — **hợp lệ** (collision), `equals` phân biệt, chỉ chậm hơn |
| 4. Vòng 2: (3)–(6) in gì? | `false` · `false` · `false` · `1`<br>Hash **lưu lúc `add`** (`10`), không tính lại → chính `m` cũng không tìm lại được `m` |
| 5. Vòng 3: (7)–(9) in gì? | `true` · `false` · `false`<br>`equals(Point)` là method **mới** (overload); ai gọi qua `Object` — kể cả `HashMap` — vẫn tới `Object.equals` (identity) |
| 6. Thêm `@Override` lên `equals(Point)` thì sao? | Không compile: `error: method does not override or implement a method from a supertype` → lộ bẫy ngay |

## 1. Hash table chạy thế nào
```
add(x):       h = hash(x)  (x.hashCode() trộn thêm bit cao)  →  ngăn = h & (số_ngăn − 1)  →  cất node {hash = h, key = x}
contains(y):  h = hash(y)  →  ngăn = h & (số_ngăn − 1)  →  CHỈ lục ngăn đó:
                                                           so hash đã lưu trước, khớp mới xét == / equals
```
```
HashSet<String>, 4 ngăn
ngăn 0: [ ]
ngăn 1: [ "An" ]
ngăn 2: [ "Bình", "Hiếu" ]   ← khác nhau nhưng cùng ngăn (collision) → equals phân biệt
ngăn 3: [ ]
```
```java
// HashMap.getNode (rút gọn, source JDK)
if (e.hash == hash && ((k = e.key) == key || (key != null && key.equals(k))))   // hash khác → bỏ qua, không gọi equals
```
- ⭐ **`hashCode` chọn ngăn, `equals` chốt trong ngăn.**
- `HashSet<E>` bên trong là `HashMap<E, Object>`: `add(e)` = `map.put(e, PRESENT)` — phần tử là **key**, value là một object giả dùng chung.
- Số ngăn luôn là lũy thừa của 2 (mặc định 16) → chọn ngăn bằng `&` thay vì `%`.
  - Số phần tử vượt 0.75 × số ngăn (load factor) → **resize** gấp đôi, chia lại các node.
- Mỗi ngăn là một **list liên kết**; ngăn dài quá 8 node (`TREEIFY_THRESHOLD`) và bảng ≥ 64 ngăn → **cây hoá** thành cây đỏ-đen → tìm trong ngăn O(log n) thay vì O(n).
  - Bảng còn < 64 ngăn thì resize thay vì cây hoá; ngăn co lại ≤ 6 node thì về lại list.
  - Cây hoá là lưới an toàn cho hash tệ / cố tình gây trùng hash, không thay được `hashCode` tốt.
- Dùng hash: key `HashMap`, `HashSet`, `stream().distinct()`, `Collectors.groupingBy` / `toMap` (mặc định tạo `HashMap`).

## 2. (1) `ArrayList.contains` — duyệt tuyến tính
- `contains(o)` → `indexOf(o)` → vòng lặp `o.equals(es[i])` → `equals(Object)` virtual → `Money.equals` → `true`.
- Đúng nhưng O(n).

## 3. (2) `HashSet.contains` — `hashCode` mặc định
- `Object.hashCode()` **không đọc field**: HotSpot sinh một số cho object lần đầu được hỏi, cất vào **mark word** của header → hỏi lại vẫn ra số đó (**identity hash**).
  - `System.identityHashCode(x)` luôn trả số này, kể cả khi class đã override `hashCode`.
  - `String`, `Integer`, `List`, `record`… **override** → tính từ giá trị.
- `new Money(10)` × 2 → 2 identity hash khác → thường sai ngăn.
  - Trùng ngăn thì vế `e.hash == hash` cũng loại → `equals` không được gọi.
- Chỉ khi 2 identity hash **trùng y hệt** (rất hiếm) mới ra `true` → **gần như luôn `false`, không đảm bảo** → bug khó tái hiện.

```java
var set = new HashSet<Money>();
set.add(new Money(10));
set.add(new Money(10));
System.out.println(set.size());                   // 2 — "set" chứa 2 phần tử bằng nhau

var map = new HashMap<Money, String>();
map.put(new Money(10), "mười");
System.out.println(map.get(new Money(10)));       // null — không tìm thấy (Java trả null, không ném lỗi)
```

- javac **không** báo khi override `equals` mà thiếu `hashCode`; IDE và `javac -Xlint:overrides` mới cảnh báo.

## 4. Vòng 2: sửa object khi đang ở trong set → phần tử ma
`HashSet` **không biết** object bị sửa — hash tính **một lần lúc `add`**, lưu vào node (field `final int hash`), không bao giờ tính lại:
```
16 ngăn, Integer.hashCode(10) = 10 → ngăn 10 · Integer.hashCode(20) = 20 → ngăn 20 & 15 = 4

Lúc add(m), amount = 10:
ngăn 10: [ Node { hash = 10, key ● } ]──► object m { amount = 10 }

Sau m.amount = 20 — set giữ ĐỊA CHỈ m nên thấy 20, nhưng node vẫn ghi hash 10, vẫn ở ngăn 10:
ngăn 10: [ Node { hash = 10, key ● } ]──► object m { amount = 20 }
ngăn 4:  [ ]
```

| Dòng | Tính hash | Kết quả |
| --- | --- | --- |
| (3) `contains(m)` | `20` → ngăn 4 | ngăn rỗng → `false`.<br>Tình cờ cùng ngăn thì `20 ≠ 10` đã lưu → vẫn `false` |
| (4) `contains(new Money(20))` | `20` | như (3) → `false` |
| (5) `contains(new Money(10))` | `10` → đúng ngăn, hash khớp | `== m`? không · `equals(m{20})` → `false` |
| (6) `size()` | | `1` — phần tử vẫn nằm đó |

- ⭐ `HashMap` có so identity (`k == key`) nhưng **sau** khi hash khớp → hash lệch là dừng → **chính `m` cũng không tìm lại được `m`**.
- Phần tử ma: vẫn đếm trong `size()`, không tra bằng hash được nữa:
  ```java
  set.stream().anyMatch(x -> x.amount == 20);   // true  — duyệt tuần tự vẫn thấy
  set.remove(m);                                // false — không xoá được
  set.add(m);                                   // true  — size = 2, CÙNG MỘT object nằm 2 lần trong "set"
  ```
- Buộc phải sửa → `remove` → sửa → `add` lại.
- Tốt hơn: key **immutable** (`String`, `Integer`, `UUID`, `record` có component immutable, class có field `final`) → B.4.
- Doc `java.util.Map`: *"Great care must be exercised if mutable objects are used as map keys. The behavior of a map is not specified if the value of an object is changed in a manner that affects equals comparisons while the object is a key in the map."*

## 5. Contract
| Điều khoản (Javadoc `Object.hashCode`) | Bắt buộc? | Vi phạm → |
| --- | --- | --- |
| `a.equals(b)` ⇒ `a.hashCode() == b.hashCode()` | ✅ | **sai kết quả**: mất phần tử, trùng lặp |
| hash **không đổi** khi field dùng trong `equals` không đổi → object đang ở trong set / làm key thì không được sửa các field đó | ✅ | **phần tử ma**: không tìm thấy, không xoá được, `add` trùng |
| hash bằng ⇒ `equals` bằng | ❌ — collision hợp lệ | chỉ chậm |
| hash phân tán đều | nên | nhiều collision → chậm |

- Phát biểu tương đương: **hash khác ⇒ chắc chắn không `equals`** → lý do `HashMap` được phép bỏ qua `equals` khi hash khác.
- Cực đoan: `hashCode() { return 0; }` — **đúng contract** nhưng mọi phần tử chung 1 ngăn → `HashSet` thành list, O(n).
  - Cây hoá chỉ đỡ được khi key cài `Comparable`.
- Bản thân `equals` cũng có contract (Javadoc `Object.equals`): **reflexive** (`a.equals(a)`), **symmetric**, **transitive**, **consistent** (gọi lại ra cùng kết quả), `a.equals(null)` → `false`.
  - Dễ vỡ đối xứng khi lớp con thêm field mà vẫn dùng `instanceof`: `cha.equals(con)` true nhưng `con.equals(cha)` false.
  - So chặt bằng `getClass() != obj.getClass()` thì lớp con không bao giờ bằng lớp cha — chọn một trong hai, ghi rõ ý định.
- ⭐ Cách viết: `hashCode` dùng **đúng các field `equals` so** (không thêm field), nhiều field → `Objects.hash`:
  ```java
  @Override
  public boolean equals(Object obj) {
      return obj instanceof Money m && m.amount == amount && m.currency.equals(currency);
  }

  @Override
  public int hashCode() { return Objects.hash(amount, currency); }
  ```
  - `Objects.hash(…)` nhận varargs → tạo mảng + box primitive mỗi lần gọi; chỗ nóng thì tự viết `31 * Integer.hashCode(amount) + currency.hashCode()`.
- *Effective Java* Item 11: *"Always override hashCode when you override equals"*.
- `record` (B.5) sinh sẵn cặp `equals` / `hashCode` đúng contract.

## 6. Vòng 3: `equals(Point)` — overload thay vì override
- `Object.equals` có chữ ký `equals(Object)`; viết `equals(Point)` = method **mới** cùng tên (**overload**, C.3), không ghi đè ô `equals` trong vtable.
  - `Point` có 2 method `equals`: `equals(Object)` thừa kế nguyên từ `Object` (identity) và `equals(Point)` tự viết.

| Lời gọi | Kiểu khai báo của đối số | javac chọn | Kết quả |
| --- | --- | --- | --- |
| (7) `a.equals(b)` | `Point` | `equals(Point)` — sát kiểu hơn | `true` |
| (8) `a.equals(ob)` | `Object` | `equals(Object)` → ô vtable vẫn là code của `Object` | `false` (identity) |
| (9) `set.contains(b)` | trong `HashMap`: `key.equals(k)`, `k` khai báo `Object` | `equals(Object)` | `false` |

- ⭐ Collection viết sẵn (`HashMap`, `ArrayList.contains`, `stream().distinct()`…) chỉ gọi `equals(Object)`.
  - Generic bị **erasure** (A.5): lúc chạy key chỉ là `Object` → không có cách gọi `equals(Point)`.
  - C#: `IEquatable<T>.Equals(T)` được collection gọi thật (generic reified) → Java không có interface tương đương.
- (9) dù `hashCode` đúng (cùng ngăn, hash khớp) vẫn `false` — `equals` thật sự chạy là bản identity.
- Chặn bằng `@Override`: javac kiểm tra method có ghi đè method nào của lớp cha không → báo `error: method does not override or implement a method from a supertype`.
  - ⭐ Luôn ghi `@Override` trên `equals` / `hashCode` / `toString`.
- Sửa: tham số kiểu `Object` + pattern `instanceof`:
  ```java
  @Override
  public boolean equals(Object obj) {
      return obj instanceof Point p && x == p.x && y == p.y;
  }
  ```
- Ngắn nhất: `record Point(int x, int y) {}` — javac sinh đúng chữ ký (B.5).
