# E.1 Garbage collector

Liên quan: [[oop_learning_plan]] · Trước: [[D.6_SOLID_tong_quan]] · Sau: [[E.2_GC_quan_ly_gi]] · Nền: [[0.1.3_Static_field_va_static_initializer]] (static field nằm trong object `Class`), [[A.2_Stack_va_heap]]

> - GC dò từ **GC roots**: object dò tới được thì sống, còn lại là rác — không đếm reference.
> - Vòng tham chiếu (A ⇄ B) không root nào tới → vẫn bị thu.
> - GC roots chính: biến local / tham số trong các frame trên stack; field `static`.
>   - Field `static` nằm trong object `Class` trên **heap**, không phải Metaspace (Metaspace chứa Klass).
>   - Object `Class` do class loader giữ → object field `static` trỏ tới sống suốt chương trình (dạng leak hay gặp, E.5).
> - `list.add(c)` copy reference vào list; `c = null` chỉ ghi `null` vào biến → object còn đường từ root thì vẫn sống.
> - Heap chia young / old: đa số object chết trẻ → dọn young thường xuyên, rẻ.
> - G1 (mặc định, Java 21): heap chia region; object lớn hơn nửa region = humongous.

## 1. Ví dụ

```java
import java.util.*;

class Lab {
    static List<Node> cache = new ArrayList<>();

    public static void main(String[] args) {
        Node a = new Node("A");
        Node b = new Node("B");
        a.next = b;
        b.next = a;              // A và B trỏ vòng vào nhau
        a = null;
        b = null;                // (1)

        Node c = new Node("C");
        cache.add(c);
        c = null;                // (2)

        System.gc();             // gợi ý JVM chạy GC (không bắt buộc chạy ngay)
        System.out.println("xong");
    }
}

class Node {
    final String name;
    Node next;
    Node(String name) { this.name = name; }
}
```

| Câu hỏi | Đáp |
| --- | --- |
| 1. (1) A, B trỏ lẫn nhau: GC thu được không? | Được: không root nào dò tới A, B (mục 2) |
| 2. (2) `c = null`: C bị thu không? | Không: `static cache` → `ArrayList` → `Object[]` → C |
| 3. GC dựa vào đâu biết object còn dùng? | Dò từ GC roots (mục 2) |

- Đã kiểm bằng `WeakReference` + `System.gc()` (JDK 25 và Java 21, mỗi bản 3 lần): A, B bị thu, C không.

## 2. Reachability và GC roots

- GC roots:
  - biến local, tham số trong các frame đang chạy trên stack của mọi thread;
  - field `static` (nằm trong object `Class`, class loader giữ — [[0.1.3_Static_field_va_static_initializer]]);
  - thread đang sống, reference do code native giữ.
- Dò từ roots theo reference → đánh dấu object tới được = sống; không tới được = rác.
- Không dùng reference counting: đếm thì A, B mỗi cái còn 1 reference → không bao giờ thu (leak vòng).
- `c = null` chỉ xoá **một** đường tới C; còn đường khác từ root thì C vẫn sống.

```
ROOTS                      HEAP
main: a=null, b=null       A ⇄ B        ← không root nào tới → rác
main: c=null
static Lab.cache ───────►  ArrayList ──► Object[] ──► C   ← tới được → sống
```

## 3. Generation, G1, humongous

- Đa số object chết trẻ (biến tạm, chuỗi nối trong vòng lặp) → heap chia:
  - young: object mới; dọn thường xuyên, chỉ chép object còn sống đi, rác bỏ nguyên vùng → chi phí theo số object sống;
  - old: object sống qua vài lần dọn young được chuyển lên; dọn ít hơn.
- G1 (Garbage-First): mặc định từ JDK 9 cho máy cấu hình server (JEP 248); máy này (Java 21) dùng `UseG1GC`.
  - Heap chia **region** bằng nhau (máy này 4 MB — cờ `G1HeapRegionSize`); mỗi region đóng vai young / old / humongous.
  - Tên "Garbage-First": sau khi đánh dấu, dọn trước các region nhiều rác nhất (ít object sống) → thu được nhiều chỗ trống nhất.
- Humongous object: lớn hơn nửa region (thường là mảng lớn) → đặt thẳng vào các region liền nhau, bỏ qua young; G1 gần như không di chuyển nó.
  - Thử với region 1 MB: mảng 600 KB → log `Humongous regions: 1->1`; mảng 400 KB → `0->0`.
  - Nhiều humongous → tốn bộ nhớ hơn dự kiến; tăng `G1HeapRegionSize` hoặc heap để giảm.
