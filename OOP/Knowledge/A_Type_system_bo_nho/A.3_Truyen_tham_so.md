# A.3 Truyền tham số

Liên quan: [[oop_learning_plan]] · Trước: [[A.2_Stack_va_heap]] · Sau: [[A.4_Boxing_unboxing]] · Nền: [[A.1_Value_type_va_reference_type]] (quy tắc `=`) · Bytecode: [[A.3.1_Bytecode_truyen_tham_so]]

> - Java **luôn truyền by value**: tham số là **ô mới** trong frame của method, chứa **bản copy** nội dung biến bên gọi.
>   - Nguyên thuỷ → copy giá trị · reference type → copy reference.
>   - ⇒ Bên gọi **thấy khi object bị sửa**, **không thấy khi tham số bị gán lại**.
> - Java **không có `ref` / `out` / `in`**: method không bao giờ gán lại được biến của bên gọi.
> - "Java truyền object by reference" là **sai** — **reference được truyền by value**.
> - Muốn method "trả ngược" qua tham số → đi vòng qua **object trên heap**: mảng 1 phần tử, holder (`AtomicInteger`), hoặc trả về `record`.

```java
import java.util.*;

class Lab {
    public static void main(String[] args) {
        var numbers = new ArrayList<>(List.of(1, 2, 3));
        change(numbers);
        System.out.println(numbers);       // (a) [1, 2, 3, 4]

        int x = 1;
        bump(x);
        System.out.println(x);             // (b) 1

        int[] cell = {1};
        bumpArr(cell);
        System.out.println(cell[0]);       // (c) 2

        String s1 = "X", s2 = "Y";
        swap(s1, s2);
        System.out.println(s1 + s2);       // (d) XY
    }

    static void change(List<Integer> list) {
        list.add(4);
        list = new ArrayList<>(List.of(99));
        list.add(100);
    }

    static void bump(int n) { n++; }

    static void bumpArr(int[] n) { n[0]++; }

    static void swap(String a, String b) {
        String t = a;
        a = b;
        b = t;
    }
}
```

| Câu hỏi | Đáp |
| --- | --- |
| 1. Output (a), (b), (c), (d)? | `[1, 2, 3, 4]` · `1` · `2` · `XY` |
| 2. `change(numbers)`: `list` chứa gì? Sao `list = new …` không ảnh hưởng `numbers`? | `list` là **ô mới** trong frame `change`, chứa **bản copy reference**.<br>Gán lại chỉ ghi vào ô `list` |
| 3. Sao `bumpArr` đổi được còn `bump` thì không? | `bump`: `n` là bản copy **giá trị** → `n++` chỉ đổi ô `n`.<br>`bumpArr`: `n` là bản copy **reference** → `n[0]++` **sửa object mảng** mà bên gọi cũng trỏ tới |
| 4. Java có `ref` / `out` không? Muốn method đổi được biến bên gọi thì sao? | Không có — luôn by value.<br>Không đổi được biến bên gọi; đi vòng: mảng 1 phần tử · holder (`AtomicInteger`) · trả về `record` |
| 5. "Java truyền object by reference" đúng không? | ❌ Sai → **reference được truyền by value** |

## 1. Luôn by value — tham số là ô mới
- Gọi `change(numbers)` → `change` có **ô nhớ mới** `list` trong frame của nó, gán bằng **bản copy nội dung** ô `numbers` (đúng quy tắc `=` của A.1, áp cho tham số).
- `numbers` và `list` là **2 ô riêng**, cùng trỏ 1 List → `add` thấy được, `list = new …` chỉ đổi ô `list`.

```
change(numbers)
frame main              frame change              HEAP
numbers [ ● ]─────────────────────────────────►  List#1: 1,2,3,4
                        list [ ● ]────────────►  (cùng List#1 — list là bản copy reference)
list = new …  → chỉ ghi vào ô list:   list [ ● ]──► List#2: 99,100
                                      numbers vẫn trỏ List#1  →  (a) = [1, 2, 3, 4]
change return → frame bị bỏ, List#2 không còn ai trỏ → GC dọn
```

| Dòng | Vì sao |
| --- | --- |
| (a) | `add(4)` sửa object chung.<br>`list = new …` chỉ đổi ô copy; `add(100)` vào List#2, ngoài `change` không ai thấy |
| (b) | `n` là bản copy giá trị → `x` vẫn `1` |
| (c) | `n` là bản copy reference → `n[0]++` sửa **phần tử của mảng chung** → `cell[0]` = `2` |
| (d) | `swap` chỉ gán lại 2 ô tham số (mục 5) |

## 2. Không có `ref`: không gán lại được biến bên gọi
- Bên gọi chỉ đưa được **giá trị** (số hoặc reference) vào ô tham số.
- JVM không có cách lấy **địa chỉ của một biến cục bộ** để đưa sang frame khác.
- Reference trong Java luôn trỏ tới **cả một object trên heap**, không trỏ vào ô biến, field hay phần tử mảng.
- ⇒ `bump(x)` không bao giờ đổi được `x`.
- ⭐ Method muốn ảnh hưởng bên gọi chỉ có **2 đường**: **sửa object dùng chung** hoặc **trả về giá trị**.
- Bytecode từng lệnh, theo dõi stack: [[A.3.1_Bytecode_truyen_tham_so]].
- C#: `ref` / `out` / `in` truyền địa chỉ của chính biến → tham số là bí danh, gán lại thì bên gọi thấy.

## 3. ⭐ Sửa object hay gán lại tham số
| | Sửa object (`list.add`, `n[0]++`) | Gán lại tham số (`list = new …`, `n++`) |
| --- | --- | --- |
| **Nguyên thuỷ** (`int n`) | — (không có object) | chỉ đổi ô `n` → bên gọi **không thấy** |
| **Reference type** (`List`, `int[]`) | bên gọi **thấy** | chỉ đổi ô tham số → bên gọi **không thấy** |

- Hai khái niệm hay bị trộn:
  - **Nguyên thuỷ / reference type** (A.1) = *ô nhớ của biến chứa gì*.
  - **By value / by reference** (A.3) = *tham số là ô mới hay chính ô của bên gọi*.
- Java cố định trục thứ hai là **by value** → chỉ còn trục thứ nhất quyết định bên gọi thấy gì.
- ⭐ "Java truyền object by reference" là **sai**: object **không bao giờ được truyền** — thứ được truyền là **reference**, và truyền **by value** (copy).
- `final` trên tham số (`void f(final int n)`) chỉ cấm **method** gán lại `n`, không liên quan bên gọi.
  - Gán vào: `error: final parameter n may not be assigned`.

## 4. Mô phỏng `ref` / `out`
### Cách 1: mảng 1 phần tử
```java
void bumpArr(int[] n) { n[0]++; }

int[] cell = {1};
bumpArr(cell);                  // cell[0] = 2
```
- Gán lại `n` vẫn vô dụng; chỉ **sửa phần tử** mới có tác dụng.
- Hay gặp trong lambda — cũng vì bị cấm gán lại biến (A.2).

### Cách 2: object chứa (holder)
```java
void bump(AtomicInteger n) { n.incrementAndGet(); }

var counter = new AtomicInteger(1);
bump(counter);                  // counter.get() = 2
```
- `AtomicInteger`, `AtomicReference<T>` là holder có sẵn (an toàn đa luồng — ở đây chỉ mượn làm "hộp").
- Tự viết: `class IntHolder { int value; }`.
- Bị coi là hack nếu dùng chỉ để trả thêm kết quả.

### Cách 3: trả về `record` — thay cho `out`
```java
record DivResult(int quotient, int remainder) {}

DivResult divide(int a, int b) {
    return new DivResult(a / b, a % b);
}

var r = divide(17, 5);          // r.quotient() = 3, r.remainder() = 2
```
- ⭐ Cách nên dùng: rõ ràng, không có tham số bị sửa ngầm.
- Mẫu `TryXxx` (C#: `int.TryParse(s, out n)`) → Java:
  - Trả `Optional` / `OptionalInt` (rỗng = thất bại).
  - Hoặc ném exception: `Integer.parseInt("abc")` ném `NumberFormatException`.
- Không cần `in`: Java không có struct lớn để copy, truyền reference vốn rẻ (1 word).

## 5. Ví dụ kinh điển: `swap`
```
frame main            frame swap              HEAP
s1 [ ● ]────────────────────────────────────► "X"
s2 [ ● ]────────────────────────────────────► "Y"
                      a [ ● ] → "X"   (bản copy của s1)
                      b [ ● ] → "Y"   (bản copy của s2)
sau hoán đổi:         a [ ● ] → "Y"
                      b [ ● ] → "X"   ← chỉ 2 ô copy bị đổi
swap return → frame bị bỏ; s1, s2 chưa từng bị đụng → "XY"
```
- `swap` chỉ **gán lại** tham số, không **sửa object** nào → bên ngoài không thấy (như `list = new …` ở (a)).
- `String` còn là immutable → không có cách nào "sửa" `"X"` thành `"Y"` (B.3).

### Java muốn swap thì sao
- Không đổi được biến cục bộ của bên gọi.
- Chỉ có 3 cách vòng:

```java
// 1. Hoán đổi phần tử trong mảng / list — phổ biến nhất (thuật toán sắp xếp dùng cách này)
void swap(String[] arr, int i, int j) {
    String t = arr[i];
    arr[i] = arr[j];            // SỬA object mảng, không gán lại tham số
    arr[j] = t;
}
Collections.swap(list, 0, 1);   // có sẵn cho List

// 2. Trả kết quả về, bên gọi tự gán lại (thực tế: viết thẳng 3 dòng tại chỗ)
record Pair(String first, String second) {}
Pair swap(String a, String b) { return new Pair(b, a); }

// 3. Bọc vào holder có thể sửa — tự làm lại `ref` bằng tay
void swap(AtomicReference<String> a, AtomicReference<String> b) {
    String t = a.get();
    a.set(b.get());
    b.set(t);
}
```
- ⭐ Không có `ref`, hàm chỉ ảnh hưởng được bên gọi qua **2 đường**: **sửa object dùng chung** (cách 1, 3) hoặc **trả về giá trị** (cách 2).
  - Không bao giờ **gán lại được biến** của bên gọi.
