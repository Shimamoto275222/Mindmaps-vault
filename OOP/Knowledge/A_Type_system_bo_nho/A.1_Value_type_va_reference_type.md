# A.1 Kiểu nguyên thuỷ và reference type

Liên quan: [[oop_learning_plan]] · Trước: [[0.3_Access_modifier]] · Sau: [[A.2_Stack_va_heap]] · Nền: [[0.1_Class_va_object]] · Chi tiết: [[A.1.1_Quy_tac_copy_gan_tham_so_return]]

> - Java có 2 loại kiểu:
>   - **Kiểu nguyên thuỷ** (8 kiểu `byte short int long float double char boolean`) — ô nhớ của biến chứa chính giá trị.
>   - **Reference type** — ô nhớ chứa **reference** tới object trên heap (object có header: mark word + klass pointer).
> - Mọi thứ không thuộc 8 kiểu trên đều là reference type: `class`, `interface`, `enum`, `record`, mảng (kể cả `int[]`), `String`, `Integer`.
> - Java **không cho tự định nghĩa kiểu giá trị** (không có `struct`).
> - Phép gán `=` luôn copy **nội dung ô nhớ của biến**:
>   - Nguyên thuỷ copy giá trị.
>   - Reference type copy reference → 2 biến cùng trỏ 1 object.
> - Vì vậy **sửa object** qua một biến thì biến kia thấy, còn **gán lại** một biến thì không ảnh hưởng biến kia.

```java
import java.util.*;

class Lab {
    public static void main(String[] args) {
        int n1 = 1;
        int n2 = n1;
        n2 = 99;

        Point p1 = new Point();
        p1.x = 1;
        Point p2 = p1;
        p2.x = 99;

        Order o1 = new Order();
        o1.id = 1;
        o1.items.add("A");
        Order o2 = o1.copy();                         // object mới, copy từng field
        o2.id = 2;
        o2.items.add("B");
        o2.items = List.of("C");

        System.out.println(n1 + " " + p1.x);          // 1 99
        System.out.println(o1.id + " " + o1.items);   // 1 [A, B]
    }
}

class Point { int x; }

class Order {
    int id;
    List<String> items = new ArrayList<>();

    Order copy() {                                // copy nông (shallow copy)
        Order c = new Order();
        c.id = id;                                // nguyên thuỷ: copy giá trị
        c.items = items;                          // reference: copy reference → dùng chung List
        return c;
    }
}
```

| Câu hỏi | Đáp |
| --- | --- |
| 1. Output? | `1 99` · `1 [A, B]` |
| 2. `n1`, `p1`, `o1` thực sự chứa gì; `=` copy gì? | `n1`: chính giá trị `1` · `p1`: reference tới object `Point` · `o1`: reference tới object `Order` (object này chứa `id` + **reference** tới List).<br>`=` luôn copy **nội dung ô nhớ của biến** |
| 3. `o1.copy()` copy những gì? | Tạo object `Order` mới, mỗi field copy theo đúng quy tắc `=`.<br>`id` copy giá trị · `items` copy reference → 2 `Order` **dùng chung 1 List** (*shallow copy*) |

## 1. Kiểu nguyên thuỷ — Java không có struct
- 8 kiểu nguyên thuỷ, ô nhớ của biến **chứa thẳng giá trị**:

| Kiểu | Kích thước | Giá trị mặc định (field, phần tử mảng) |
| --- | --- | --- |
| `byte` · `short` · `int` · `long` | 1 · 2 · 4 · 8 byte | `0` |
| `float` · `double` | 4 · 8 byte | `0.0` |
| `char` | 2 byte (UTF-16) | `'\u0000'` |
| `boolean` | đặc tả JVM không ấn định (HotSpot: 1 byte trong field / mảng) | `false` |

- **Không có header, không có klass pointer** → biến `int` chỉ 4 byte.
  - So với `Point`: biến chỉ giữ 1 reference + object 16 byte trên heap (header 12 + `x` 4, HotSpot 64-bit).
  - Reference nằm trong heap (field, phần tử mảng) chỉ 4 byte nhờ *compressed oops* (mặc định khi heap < 32 GB).
- ⭐ Java **không cho tự định nghĩa kiểu giá trị**: mọi `class`, `record`, `enum` mình viết đều là reference type.
  - Value class (dự án **Valhalla**, JEP 401) còn ở dạng preview / bản thử, JDK 25 chưa có.
- ⇒ Muốn "copy cả object" phải **tự viết** (constructor copy, method `copy()`, `clone()`), như `Order.copy()` ở trên.
- C#: `struct` là value type tự định nghĩa — `=` copy cả khối field, Java không có.

## 2. Mỗi biến chứa gì
```
Ô nhớ của biến                       HEAP

n1 [ 1  ]   ← chứa thẳng giá trị
n2 [ 99 ]   ← bản copy riêng

p1 [ ● ]──┐
p2 [ ● ]──┴──►  ┌ object Point ─┐
                │ mark word     │
  ← chỉ chứa    │ klass pointer │
    reference   │ x = 99        │
                └───────────────┘

o1 [ ● ]─────►  ┌ Order #1 ─────┐
                │ header        │
                │ id = 1        │
                │ items [ ● ]───┼──►  List #1: "A", "B"
                └───────────────┘
o2 [ ● ]─────►  ┌ Order #2 ─────┐
                │ header        │
                │ id = 2        │
                │ items [ ● ]───┼──►  List #2: "C"
                └───────────────┘
```

## 3. Một quy tắc cho phép gán
> ⭐ **`=` luôn copy nội dung ô nhớ của biến** — không hơn không kém.

| Kiểu | Ô nhớ chứa | `=` copy |
| --- | --- | --- |
| Nguyên thuỷ (`int`) | giá trị | **giá trị** → 2 bản độc lập |
| Reference type (`Point`) | reference | **reference** → 2 biến cùng trỏ 1 object |
| Copy object có field reference (`o1.copy()`) | — (tạo object mới) | từng field theo 2 dòng trên.<br>Field reference copy **reference** → **dùng chung List** (*shallow copy*) |

- Java **không có** phép gán nào copy cả object: `Order o2 = o1;` chỉ copy reference → `o2.id = 2` thì `o1.id` cũng thành `2`.
- Muốn bản độc lập hoàn toàn (*deep copy*) phải copy cả object con: `c.items = new ArrayList<>(items);`.

## 4. Từng bước `o1` / `o2`
| Dòng | Chuyện gì xảy ra | `o1` |
| --- | --- | --- |
| `Order o2 = o1.copy();` | object mới; copy `id = 1` + **reference** List #1 → `o1.items`, `o2.items` cùng 1 List | `1`, List #1: A |
| `o2.id = 2;` | chỉ sửa field `id` của Order #2 | `1` |
| `o2.items.add("B");` | đi theo reference, **sửa object** List #1 | List #1: **A, B** ← thấy thay đổi |
| `o2.items = List.of("C");` | **ghi đè field `items` của Order #2** bằng reference List #2 | vẫn trỏ List #1, **không ảnh hưởng** |

⭐ Phân biệt quan trọng nhất khối A:
- **Sửa object qua reference** (`.add`, `.x = …`) → mọi biến trỏ tới object đó đều thấy.
- **Gán lại reference** (`x = new …`) → chỉ đổi ô nhớ của đúng biến đó.
- Gặp lại ở A.3 (truyền tham số).

## 5. Kiểu nào là gì
| Kiểu nguyên thuỷ | Reference type |
| --- | --- |
| `byte`, `short`, `int`, `long`, `float`, `double`, `char`, `boolean` — **chỉ 8 kiểu này** | `class`, `interface`, `enum`, `record`, **mảng** (kể cả `int[]`), `String`, `Object`, wrapper (`Integer`, `Long`…), `BigDecimal`, lambda |

- ⭐ `enum` là **class** đầy đủ, mỗi hằng là một object (C#: `enum` là value type).
- `record` là class → reference type, `=` copy reference (B.5).
- `BigDecimal` là class (C#: `decimal` là value type).
- Wrapper `Integer` ≠ `int`: `Integer` là reference type, có thể `null` (A.4).
- ⭐ "Chứa thẳng giá trị" **≠** "nằm trên stack": field `int` của object nằm trên heap, bên trong object đó (A.2).
