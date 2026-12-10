# A.1.1 Quy tắc copy: gán, truyền tham số, return

Liên quan: [[oop_learning_plan]] · Tách từ: [[A.1_Value_type_va_reference_type]] · Dùng ở: [[A.3_Truyen_tham_so]] · [[A.6_Object_mutable_va_aliasing]]

> - Gán `=`, truyền tham số, `return` (và lambda capture) đều làm **cùng một việc: copy nội dung ô nhớ**.
>   - Nguyên thuỷ → copy **giá trị** (bản riêng, sửa bản này không ảnh hưởng bản kia).
>   - Reference type → copy **reference** (cùng trỏ 1 object).
> - Getter / setter là method bình thường → getter = `return` (copy ra), setter = tham số (copy vào).
>   - Field kiểu reference → getter đưa **chính object bên trong** ra ngoài, bên gọi sửa được.
> - Java **không có** cách nào "không copy" (không có `ref`).

```java
import java.util.*;

class Lab {
    public static void main(String[] args) {
        var h = new Holder();
        h.getCounter().value++;                  // (1)
        int v = h.getTotal();
        v++;                                     // (2)
        h.getItems().add("X");                   // (3)
        System.out.println(h.getCounter().value + " " + h.getTotal() + " " + h.getItems());   // 1 0 [X]
    }
}

class Counter { int value; }

class Holder {
    private final Counter counter = new Counter();
    private int total;
    private final List<String> items = new ArrayList<>();

    Counter getCounter()    { return counter; }   // return reference → copy REFERENCE ra
    int getTotal()          { return total; }     // return int → copy GIÁ TRỊ ra
    List<String> getItems() { return items; }     // copy reference → bên ngoài sửa được List bên trong
}
```

| Câu hỏi | Đáp |
| --- | --- |
| 1. Output? | `1 0 [X]` |
| 2. Getter `getCounter()` trả ra bản copy à? Sao (1) vẫn sửa được `counter` của `h`? | Đúng là bản copy — nhưng copy **reference**.<br>Bản copy trỏ **cùng object** `Counter` bên trong `h` → sửa thấy |
| 3. Sao (2) không đổi `total`? | `getTotal()` return `int` → copy **giá trị**, `v` là ô riêng |
| 4. `return` nguyên thuỷ copy giá trị, reference type copy reference? | Đúng — cùng quy tắc với `=` |
| 5. Setter `void setItems(List<String> items) { this.items = items; }` thì sao? | Tham số nhận bản copy reference, gán vào field → field và bên gọi **cùng trỏ 1 List**.<br>Bên gọi sửa List sau đó thì `Holder` đổi theo |

## 1. Một quy tắc, bốn chỗ
| Chỗ | Viết | Nguyên thuỷ | Reference type |
| --- | --- | --- | --- |
| Gán (A.1) | `b = a;` | copy giá trị → ô riêng | copy reference → cùng 1 object |
| Truyền tham số (A.3) | `m(a)` | copy giá trị | copy reference |
| `return` (A.6) | `return a;` | copy giá trị | copy reference |
| Lambda capture (A.2) | `() -> a` | copy giá trị lúc tạo lambda | copy reference |

- Java **không có** `ref` local / tham số `ref` / `ref` return → không có chỗ nào "không copy".
- Lambda capture đòi biến **effectively final** chính vì nó là bản copy (A.2).
- C#: có `ref` ở cả 3 chỗ để truyền chính biến thay cho bản copy.

## 2. Hệ quả
- **Nguyên thuỷ**: mỗi lần đi qua 1 trong 4 chỗ là thêm một bản riêng → sửa bản copy thì bản gốc không đổi.
- **Reference type**: mọi bản copy cùng trỏ 1 object →
  - **Sửa object** thấy ở mọi nơi.
  - **Gán lại** chỉ đổi đúng ô đó.
- ⭐ Getter `return` field kiểu reference = đưa **chính object bên trong** ra ngoài → bên gọi sửa được trạng thái của `Holder` mà không qua method nào của nó (A.6).
  - Chặn: trả bản copy (`new ArrayList<>(items)`) hoặc bản chỉ đọc.
  - `List.copyOf(items)` → bản copy chỉ đọc.
  - `Collections.unmodifiableList(items)` → view chỉ đọc, vẫn thấy thay đổi của `items`.
- ⭐ Setter / constructor nhận reference cũng vậy: lưu thẳng tham số → bên gọi vẫn giữ reference, sửa sau đó thì object bên trong đổi theo.
  - Chặn: copy phòng thủ khi nhận vào (`this.items = List.copyOf(items);`, B.4).
- `final` trên field chỉ cấm **gán lại** ô `items`, không cấm **sửa** List nó trỏ tới.
- C#: struct sau property là bản copy nên sửa không có tác dụng — Java không có struct, bẫy ngược lại là **lộ object mutable**.
