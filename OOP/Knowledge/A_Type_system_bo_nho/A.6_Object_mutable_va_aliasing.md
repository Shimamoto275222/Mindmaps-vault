# A.6 Object mutable và aliasing

Liên quan: [[oop_learning_plan]] · Trước: [[A.5_Boxing_va_generics]] · Sau: [[B.1_Identity_va_equality]] · Nền: [[A.3_Truyen_tham_so]] · Chi tiết: [[A.1.1_Quy_tac_copy_gan_tham_so_return]] · [[A.6.1_Mang_va_List]] · Sâu hơn: [[B.4_Immutability]] · [[B.5_Record]] · Bytecode: [[A.6.2_Bytecode_bien_va_tham_chieu]]

> - Java không có struct → biến kiểu class, phần tử mảng, phần tử list chỉ giữ **reference**; gán / truyền / return đều copy **reference**, không bao giờ copy object.
> - Bẫy "sửa nhầm bản copy" của struct C# biến mất; bẫy của Java là ngược lại — **aliasing**: nhiều biến trỏ **một** object mutable → sửa qua biến này thấy ở biến kia.
>   - `Point p = list.get(0); p.x = 5;` sửa luôn phần tử trong list.
> - `final` chỉ khoá **biến** (không cho trỏ sang object khác), không khoá **object** nó trỏ tới.
> - Cần bản độc lập → **copy** (copy constructor; class tự copy khi nhận vào / đưa ra = defensive copy).
> - Chữa tận gốc: object **immutable** (`String`, `LocalDate`, `record` — record chỉ immutable **nông**) → chia sẻ an toàn như copy.

```java
import java.util.*;

class Lab {
    public static void main(String[] args) {
        var h = new Holder();
        h.field.x = 1;                                         // (1)
        h.getProp().x = 1;                                     // (2)
        System.out.println(h.field.x + " " + h.getProp().x);   // (A)

        List<Point> list = new ArrayList<>();
        list.add(new Point(0, 0));
        Point p = list.get(0);
        p.x = 5;                                               // (3)
        System.out.println(list.get(0).x);                     // (B)

        Point[] arr = { new Point(0, 0) };
        Point q = arr[0];
        q.x = 7;                                               // (4)
        System.out.println(arr[0].x);                          // (C)

        list.get(0).x = 9;                                     // (5) compile?
    }
}

class Point {
    int x, y;
    Point(int x, int y) { this.x = x; this.y = y; }
}

class Holder {
    Point field = new Point(0, 0);                         // field
    private Point prop = new Point(0, 0);
    Point getProp() { return prop; }                       // getter
}
```
```java
// Vòng 2: object đi qua interface và tham số

class Lab {
    public static void main(String[] args) {
        var c = new Counter();
        Counting i = c;                                        // (6)
        i.increment();
        i.increment();
        c.increment();
        System.out.println(c.value() + " " + i.value());       // (D)

        Counting j = i;                                        // (7)
        bump(j);
        System.out.println(c.value() + " " + j.value());       // (E)
    }

    static void bump(Counting x) { x.increment(); }
}

interface Counting {
    int value();
    void increment();
}

class Counter implements Counting {
    private int value;
    public int value()      { return value; }
    public void increment() { value++; }
}
```
```java
// Vòng 3: field final (Counting, Counter như vòng 2)

class Lab {
    public static void main(String[] args) {
        var h = new Holder();
        h.bump();
        h.bump();
        System.out.println(h.ro.value());                      // (F)
    }
}

class Holder {
    final Counter ro = new Counter();
    void bump() { ro.increment(); }                        // (8) compile?
}

interface Counting {
    int value();
    void increment();
}

class Counter implements Counting {
    private int value;
    public int value()      { return value; }
    public void increment() { value++; }
}
```

| Câu hỏi | Đáp |
| --- | --- |
| 1. (A), (B), (C) in gì? | `1 1` · `5` · `7`<br>Field, getter, `list.get(0)`, `arr[0]` đều cho ra **reference** tới cùng một object → sửa thật |
| 2. (5) compile không? Còn `nums.get(0)++` với `List<Integer> nums`? | (5) ✅ — sửa thật<br>`nums.get(0)++` ❌ `error: unexpected type` — kết quả method là **giá trị**, `Integer` immutable → `nums.set(0, nums.get(0) + 1)` |
| 3. (D), (E) in gì? | `3 3` — `Counting i = c` copy **reference**, không box → `c`, `i` cùng một object<br>`4 4` — `bump(j)` nhận bản copy của reference → sửa object của người gọi |
| 4. (8) compile không? (F) in gì? | ✅ compile<br>`2` — `final` khoá **biến** `ro`, không khoá object `Counter` |
| 5. Muốn sửa bản này mà bản kia không đổi thì làm sao? | Cần bản riêng → **copy** (copy constructor, defensive copy)<br>Tận gốc: object **immutable** / `record` — "sửa" = trả object **mới** (như `LocalDate.plusDays`) |

## 1. Câu 1: biến nào cũng chỉ giữ reference
- Java có 2 loại giá trị: **primitive** (`int`, `double`…) và **reference**. Object luôn nằm trên heap, không biến nào chứa object trực tiếp.
- Gán, truyền tham số, return đều copy **reference** (A.1.1) → không bao giờ tự sinh bản copy của object.

| Dòng | Biểu thức cho ra | Kết quả |
| --- | --- | --- |
| (1) `h.field` | reference đọc từ field | sửa object thật → `1` |
| (2) `h.getProp()` | method trả **bản copy của reference** | vẫn trỏ object thật trong `h` → `1` |
| (3) `list.get(0)` | method trả reference lấy từ mảng bên trong list | `p` và phần tử list là **một** object → `5` |
| (4) `arr[0]` | reference trong ô mảng | `q` và `arr[0]` là **một** object → `7` |

```java
// (2) chạy như (ý tưởng):
Point tmp = h.getProp();   // copy REFERENCE, không copy object
tmp.x = 1;                 // tmp và h.prop cùng trỏ 1 object → sửa thật
```
```
STACK           HEAP
h    [●]─────►  Holder [ header | field ● | prop ● ]
                                       │        │
                                       ▼        ▼
                              Point [x=1]    Point [x=1] ◄── getProp() trả copy của reference này

list [●]─────►  ArrayList [ elementData ● ] ──► Object[] [ ● ]──┐
p    [●]────────────────────────────────────────────────────────┴──► Point [x=5]

arr  [●]─────►  Point[] [ ● ]──┐
q    [●]───────────────────────┴──► Point [x=7]
```

- **Aliasing** = 2 biến (field, phần tử…) trở lên cùng trỏ **một** object → mỗi biến là một "bí danh" của object đó.
- ⭐ Sửa qua bí danh nào cũng thấy ở mọi bí danh khác — đúng thứ ta muốn khi cố ý chia sẻ, là bug khi tưởng mình đang cầm bản riêng.
- `h.getProp().x = 1` chỉ gọi **getter**, không gọi setter — nhưng vẫn sửa được ruột `Holder` vì getter để lộ reference (cách chặn: Câu 4).
- C#: với struct, getter / indexer trả **bản copy** → (2), (3) sửa bản copy rồi mất.
- Bytecode từng lệnh, theo dõi stack: [[A.6.2_Bytecode_bien_va_tham_chieu]].

## 2. Câu 2: không có "bản copy tạm" — trừ primitive và wrapper
- (5) `list.get(0).x = 9;` ✅: `get(0)` trả reference, `.x` là field của object trên heap → là **biến** → gán được, sửa thật.
- Kết quả của method luôn là **giá trị**: primitive, hoặc reference trỏ tới object thật → không có "object tạm" nào để sửa nhầm.
- C#: struct mutable sau property / indexer gây lỗi compile hoặc bug âm thầm — Java không có struct nên không có lỗi này.

| Dòng | Compile? | Vì sao |
| --- | --- | --- |
| `h.field.x = 5` | ✅ sửa thật | field giữ reference |
| `h.getProp().x = 5` | ✅ sửa thật ⚠️ | getter để lộ reference → người ngoài sửa được trạng thái bên trong (Câu 4) |
| `list.get(0).x = 5` | ✅ sửa thật | |
| `arr[0].x = 5` | ✅ sửa thật | |
| `nums.get(0)++` (`List<Integer>`) | ❌ `error: unexpected type`<br>`required: variable`, `found: value` | kết quả method là **giá trị**, không phải biến → không có chỗ để ghi lại |

- "Giá trị tạm" chỉ còn gặp ở **primitive** và object **immutable** (`Integer`, `String`):
  - Không method nào sửa được hộp `Integer` → muốn đổi phải ghi lại: `nums.set(0, nums.get(0) + 1)` (A.6.1).
- Bẫy "quên gán lại" với object immutable — javac không cảnh báo:
  ```java
  LocalDate d = LocalDate.now();
  d.plusDays(1);         // ❌ bug kinh điển: plusDays trả LocalDate MỚI, kết quả bị bỏ
  d = d.plusDays(1);     // ✅ gán lại
  ```

## 3. Câu 3: object đi qua interface và tham số
| Dòng | `c.value()` | `i`, `j` |
| --- | --- | --- |
| `var c = new Counter()` | 0 | — |
| `Counting i = c` → copy **reference**, không box | 0 | cùng object với `c` |
| `i.increment()` ×2 | 2 | 2 |
| `c.increment()` | 3 | 3 |
| **(D)** | `3 3` | |
| `Counting j = i` → copy **reference** | 3 | cùng object |
| `bump(j)` — tham số `x` là copy của reference (A.3) | 4 | 4 |
| **(E)** | `4 4` | |

```
STACK                 HEAP
c [●]──┐
i [●]──┼────────────► Counter [ header (mark word + klass ptr) | value = 4 ]
j [●]──┤
x [●]──┘  (tham số của bump, chỉ sống trong lúc bump chạy)
```

- Gán object vào biến kiểu interface chỉ đổi **kiểu khai báo** (biến được gọi method nào), không tạo object mới, không copy.
- C#: struct gán vào interface → **box bản copy** → `c` và hộp tách rời → `1 2`.
- ⭐ Bẫy thật: method nhận object mutable rồi sửa → người gọi bị đổi dữ liệu "từ xa":
  ```java
  void normalize(List<String> names) { names.replaceAll(String::trim); }   // sửa luôn list của người gọi
  ```
- Java truyền tham số luôn **by value** (A.3): giá trị được copy là reference.
  - `x.increment()` → sửa object chung → người gọi thấy.
  - `x = new Counter()` → chỉ đổi biến `x` trong method → người gọi không thấy.

## 4. Câu 4: `final` không phải immutable — defensive copy tự viết
- (8) ✅ compile, (F) in `2`.
- `final` khoá **biến**: field `ro` trỏ object nào lúc khởi tạo thì trỏ mãi — **không** khoá object đó.

| Viết | Kết quả |
| --- | --- |
| `ro = new Counter();` | ❌ `error: cannot assign a value to final variable ro` |
| `ro.increment();` | ✅ sửa object thật — `final` không bảo vệ ruột object |

- C#: field `readonly` kiểu struct → compiler tạo **defensive copy** ngầm rồi gọi method trên bản copy → `0`.
- Java cũng có **defensive copy**, nhưng là **lập trình viên tự viết** để class giữ trạng thái riêng:

```java
class Lab {
    public static void main(String[] args) {
        var p = new Point(1, 1);
        var h = new Holder(p);
        p.x = 99;                              // sửa object của người gọi
        h.getProp().x = 99;                    // sửa bản copy getter trả ra
        System.out.println(h.getProp().x);     // 1 — ruột Holder không bị đụng
    }
}

class Holder {
    private final Point prop;
    Holder(Point p) { this.prop = new Point(p); }    // copy khi NHẬN vào
    Point getProp() { return new Point(prop); }      // copy khi ĐƯA ra
}

class Point {
    int x, y;
    Point(int x, int y) { this.x = x; this.y = y; }
    Point(Point other)  { this(other.x, other.y); }  // copy constructor
}
```

- Không copy khi nhận vào → người gọi vẫn giữ alias, sửa sau khi đưa vào là phá trạng thái bên trong.
- Không copy khi đưa ra → như (2) ở Câu 1: `h.getProp().x = 1` sửa thẳng ruột `Holder`.
- Copy constructor thường là copy **nông**: field reference chỉ copy reference.
  - `new ArrayList<>(points)` → list mới, nhưng các `Point` bên trong vẫn chung → cần độc lập tới đâu thì copy sâu tới đó.
- `clone()` / `Cloneable` là thiết kế lỗi (Effective Java) → dùng copy constructor hoặc static factory (`List.copyOf`).
- Trả collection ra ngoài:
  - `Collections.unmodifiableList(xs)` — **view** chỉ đọc, vẫn là alias: `xs` đổi thì view đổi theo.
  - `List.copyOf(xs)` — bản copy immutable, tách hẳn khỏi `xs`.

## 5. Câu 5: object immutable và `record`
```java
class Lab {
    public static void main(String[] args) {
        var p = new Point(0, 0);
        var q = p.withX(5);                    // p không đổi, q là object MỚI
        System.out.println(p + " " + q);       // Point[x=0, y=0] Point[x=5, y=0]
    }
}

record Point(int x, int y) {
    Point withX(int newX) { return new Point(newX, y); }
}
```
- Class immutable cần đủ:
  - mọi field `private final`, không setter, không method nào sửa trạng thái;
  - class `final` (lớp con không thêm được trạng thái mutable);
  - field kiểu mutable thì copy khi nhận vào và không để lộ ra (Câu 4).
- JDK: `String`, `Integer`, `LocalDate`, `BigDecimal`, `List.of(…)` — "sửa" = nhận object mới: `d = d.plusDays(1)`.
- ⭐ **Dữ liệu immutable → chia sẻ không còn khác copy.**
  - Mọi bẫy aliasing đều đến từ việc **sửa**.
  - ⇒ Chia sẻ một object immutable cho nhiều nơi là an toàn và rẻ (B.3, B.4).
- `record` (Java 16) = immutable **nông**: field `private final`, không setter — nhưng field kiểu mutable vẫn sửa được từ bên trong:
  ```java
  record Team(String name, List<String> members) {
      Team {                                   // compact constructor
          members = List.copyOf(members);      // copy + khoá → immutable thật
      }
  }
  ```
  - Không copy → `team.members().add("x")` sửa được, và người gọi còn giữ list gốc thì sửa từ ngoài cũng lọt vào.
  - Có `List.copyOf` → `team.members().add("x")` ném `UnsupportedOperationException`.

| Bẫy | Với object immutable |
| --- | --- |
| Câu 1–2: sửa qua biến này lộ ở biến kia | không ai sửa được → chia sẻ hay copy như nhau |
| Câu 3: method nhận tham số sửa đồ của người gọi | method chỉ trả object mới, đồ của người gọi nguyên vẹn |
| Câu 4: field `final` vẫn bị sửa ruột, getter để lộ ruột | trả thẳng reference vẫn an toàn, không cần defensive copy |

- Rủi ro còn lại: quên gán kết quả (`d.plusDays(1);`) — dễ thấy hơn vì có giá trị trả về bị bỏ.
- Tương lai: **value class** (JEP 401, Project Valhalla — preview, chưa có trong JDK 25) — object không có identity, JVM được phép copy / trải phẳng như struct, nhưng bắt buộc immutable nên không mang theo bẫy sửa bản copy của C#.

## 6. Aliasing ngoài thực tế
- Ví dụ `Point` / `Counter` dựng ra để luyện cơ chế — nhưng bẫy aliasing gặp thật ngay trong JDK:

| Gặp ở | Là gì | Bẫy |
| --- | --- | --- |
| `java.util.Date`, `Calendar` | class mutable (`setTime`, `set`) | lưu `Date` nhận vào mà không copy → người gọi `setTime` là object của bạn đổi theo.<br>Lý do Java 8 thêm `java.time` immutable (`LocalDate`, `Instant`) |
| `Arrays.asList(arr)` | **view** bọc chính mảng `arr` | sửa `arr[0]` thấy ở list và ngược lại; `add` ném `UnsupportedOperationException` |
| `list.subList(a, b)` | view trên list gốc | sửa view là sửa list gốc; đổi cấu trúc list gốc → dùng view ném `ConcurrentModificationException` |
| `Arrays.fill(grid, new int[3])` | điền **cùng một** reference vào mọi ô | mọi hàng là một mảng → sửa hàng 0 thấy ở mọi hàng |
| Object mutable làm key `HashMap` / phần tử `HashSet` | sửa field làm đổi `hashCode` | sửa xong không tìm lại được (`contains` → `false`) — B.2 |

- ⭐ Mặc định thiết kế class **immutable** (Effective Java: *Minimize mutability*).
- Cần mutable (builder, collection, entity) → không để lộ reference tới trạng thái bên trong; nhận / trả thì copy.
