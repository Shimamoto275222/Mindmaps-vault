# A.6.1 Mảng và `ArrayList`

Liên quan: [[oop_learning_plan]] · Tách từ: [[A.6_Object_mutable_va_aliasing]] · Nền: [[A.2_Stack_va_heap]] (mảng là object trên heap) · [[A.5_Boxing_va_generics]] (erasure) · Bytecode: [[A.6.2_Bytecode_bien_va_tham_chieu]]

> - Mảng (`int[]`, `Point[]`) là kiểu **có sẵn trong JVM** (có lệnh bytecode riêng), độ dài cố định.
>   - `arr[i]` là **biến** — đọc và ghi thẳng vào ô mảng (`arr[i]++`, `arr[i] = …`).
> - `ArrayList<E>` là **class bình thường bọc một `Object[] elementData`**, đầy thì cấp mảng mới lớn hơn ~1,5 lần.
>   - `list.get(i)` là **lời gọi method** → trả **giá trị** (một reference), không phải biến.
> - Phần tử là object mutable → sửa qua `get(i)` là sửa object thật; phần tử `Integer` immutable → phải `list.set(i, …)`.
> - `int[]` chứa số thật liền nhau; `ArrayList<Integer>` chứa reference tới các hộp `Integer` (A.5).

```java
import java.util.*;

class Lab {
    public static void main(String[] args) {
        int[] arr = {1, 2, 3};
        arr[0]++;                                         // (1)

        List<Integer> nums = new ArrayList<>(List.of(1, 2, 3));
        nums.set(0, nums.get(0) + 1);                     // (2)
        nums.get(0)++;                                    // (3) ❌

        List<Point> pts = new ArrayList<>();
        pts.add(new Point(0, 0));
        pts.get(0).x++;                                   // (4)

        System.out.println(arr[0] + " " + nums.get(0) + " " + pts.get(0).x);   // (A)
    }
}

class Point {
    int x, y;
    Point(int x, int y) { this.x = x; this.y = y; }
}
```

| Câu hỏi | Đáp |
| --- | --- |
| 1. Mảng cũng ở heap? | ✅ Mảng **luôn là object** trên heap (header + `length` + các ô).<br>`int[]` chứa số thật liền nhau; `Point[]` chứa **reference**.<br>Phần tử của `ArrayList` cũng ở heap (trong mảng `elementData`) |
| 2. `ArrayList` khác mảng chỗ nào? | `ArrayList` = class bọc `Object[]` + tự quản lý `size`, tự nới mảng khi đầy.<br>Truy cập phần tử qua **method** `get` / `set` |
| 3. (3) compile không? (A) in gì (bỏ dòng (3))? | (3) ❌ `error: unexpected type` (`required: variable`, `found: value`) — `get(0)` trả **giá trị**, không phải biến<br>`2 2 1` — `arr[0]` là ô mảng (biến); `pts.get(0)` trả reference → `.x` là field của object thật |

## 1. Ở heap không quyết định — biến hay method mới quyết định
```
STACK          HEAP
arr  [●]────►  int[]  [ header | length=3 | 2 | 2 | 3 ]
                                           ▲
                         arr[0]++ đọc + ghi thẳng ô này

nums [●]────►  ArrayList [ header | elementData ● | size=3 ]
                                               │
                                               ▼
               Object[] [ header | length=3 | ● | ● | ● ]
                                             │
                                             ▼
                                Integer [ header | value=2 ]  ◄── get(0) trả COPY của reference này
```
- **Biến** (biến cục bộ, field, phần tử mảng) đứng được bên trái `=`, dùng được với `++`, `+=`.
- **Kết quả method** (`get(0)`) chỉ là giá trị → `nums.get(0)++` không có chỗ để ghi lại → lỗi compile.
- `elementData` không `public` → code ngoài `java.util` chỉ chạm được phần tử qua `get` / `set` → khác `arr[0]` dù cùng ở heap.
- Biến hay không **không phụ thuộc** immutable: `Integer[] boxes = {1}; boxes[0]++;` ✅ — unbox, cộng 1, box hộp mới, ghi lại vào **ô mảng**.
- (4) `pts.get(0).x++` ✅: `get(0)` là giá trị (reference), nhưng `.x` là **field** của object trên heap → là biến.
- C#: `list[i]` trên struct trả bản copy → sửa mất; Java không có struct nên chỉ vướng ở primitive / wrapper.

## 2. Bên trong `ArrayList` (ý tưởng)
```java
// ý tưởng, rút gọn từ java.util.ArrayList
public class ArrayList<E> extends AbstractList<E> implements List<E> {
    transient Object[] elementData;    // mảng thật chứa phần tử — luôn Object[] vì erasure (A.5)
    private int size;                  // số phần tử đang dùng = size()
    // modCount (khai báo ở AbstractList): tăng mỗi lần thêm / xoá → iterator phát hiện list bị đổi giữa chừng

    public E get(int index) {
        Objects.checkIndex(index, size);
        return (E) elementData[index];             // trả REFERENCE trong ô, không copy object
    }

    public E set(int index, E element) {
        Objects.checkIndex(index, size);
        E old = (E) elementData[index];
        elementData[index] = element;              // ghi reference mới vào ô
        return old;                                // trả phần tử cũ
    }
}
```
- `set` không tăng `modCount` (không đổi cấu trúc); `add` / `remove` thì tăng → thêm / xoá trong vòng `for-each` ném `ConcurrentModificationException`.

|                          | Mảng `T[]`                                                         | `ArrayList<E>`                                            |
| ------------------------ | ------------------------------------------------------------------ | --------------------------------------------------------- |
| Bản chất                 | kiểu **có sẵn trong JVM**: tạo, đọc, ghi ô bằng **lệnh bytecode riêng** (A.6.2) | **class bình thường** viết bằng Java, bọc 1 `Object[]` |
| Độ dài                   | cố định khi tạo (`arr.length`)                                     | động: `size()` ≤ capacity (= `elementData.length`)        |
| Phần tử số               | `int[]` chứa `int` thật                                            | chỉ có `ArrayList<Integer>` → mỗi phần tử một hộp (A.5)   |
| `arr[i]` / `get(i)` là   | **biến** — `arr[i]++`, `arr[i] = …`                                | **lời gọi method** — trả giá trị                          |
| Sửa field phần tử mutable | ✅ `arr[i].x = 5` sửa thật                                         | ✅ `get(i).x = 5` sửa thật (reference)                    |
| Tăng phần tử `Integer`   | `boxes[i]++` ✅                                                    | `get(i)++` ❌ → `set(i, get(i) + 1)`                      |
| Kiểu phần tử lúc chạy    | mảng **nhớ** kiểu phần tử → ghi sai kiểu ném `ArrayStoreException` | erasure → không nhớ; sai kiểu nổ lúc lấy ra (`ClassCastException`, A.5) |
| Chi phí                  | không có tầng trung gian                                           | thêm 1 object bọc + gọi method (JIT thường inline)        |

- `ArrayStoreException` vì mảng Java **covariant**: `Object[] objs = new String[1]; objs[0] = 1;` compile ✅, chạy ❌.

## 3. Tăng kích thước
- `new ArrayList<>()` chưa cấp mảng: `elementData` trỏ một mảng rỗng dùng chung; lần `add` **đầu tiên** mới cấp **10** ô (cấp lười).
- `add` khi mảng đầy → `grow`: dung lượng mới = `old + (old >> 1)` ≈ **1,5 lần** (10 → 15 → 22 → 33 → 49…).
  - `Arrays.copyOf` copy hết phần tử sang mảng mới, mảng cũ để GC dọn.
- Tăng theo cấp số nhân → trung bình mỗi `add` vẫn O(1) (amortized).
- Biết trước số lượng → `new ArrayList<>(1000)` hoặc `ensureCapacity(1000)` để khỏi cấp phát + copy nhiều lần.
- C#: `List<T>` tăng **gấp đôi** (0 → 4 → 8 → 16…).

## 4. Phần tử số: `int[]` hay `ArrayList<Integer>`
- `ArrayList<Integer>`: mỗi phần tử = 1 reference trong `Object[]` + 1 object `Integer` riêng (header + 4 byte giá trị).
  - Tốn bộ nhớ gấp mấy lần `int[]` (4 byte / phần tử), đọc phải nhảy qua reference → kém cache CPU.
  - Số trong -128..127 dùng chung hộp có sẵn trong cache của `Integer.valueOf` (A.4).
- Nhiều số + cần hiệu năng → `int[]` hoặc `IntStream`.
- Bẫy overload `remove` trên `List<Integer>`:
  ```java
  List<Integer> nums = new ArrayList<>(List.of(10, 20, 30));
  nums.remove(1);                       // remove(int index) → xoá VỊ TRÍ 1 → [10, 30]
  nums.remove(Integer.valueOf(10));     // remove(Object o)  → xoá PHẦN TỬ 10 → [30]
  ```
  - javac ưu tiên overload **không cần box** (`remove(int)`) trước — C.3.
