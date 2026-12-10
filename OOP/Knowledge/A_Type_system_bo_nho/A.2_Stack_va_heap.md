# A.2 Stack và heap

Liên quan: [[oop_learning_plan]] · Trước: [[A.1_Value_type_va_reference_type]] · Sau: [[A.3_Truyen_tham_so]] · Nền: [[0.1_Class_va_object]] (bản đồ vùng nhớ) · Sơ đồ: [[A_Bo_nho_mindmap.excalidraw|A_Bo_nho_mindmap]]

> - Mỗi thread có một **Java stack** chứa các **frame**.
>   - Frame = biến cục bộ + tham số (kiểu nào cũng được — biến reference chứa reference) + operand stack.
> - Gọi method → đặt một frame lên đỉnh; method return → bỏ frame ngay, không cần GC.
> - **Heap** chứa mọi object (kể cả mảng, `String`, `Integer`): tạo khi `new`, GC dọn khi không còn ai trỏ tới.
> - "Kiểu nguyên thuỷ nằm trên stack" là **sai**: giá trị nằm ngay trong chỗ chứa nó, chỗ chứa ở đâu do **thời gian sống** quyết định.
>   - Field của object, phần tử mảng → heap cùng object.
> - ⭐ Lambda / anonymous class **không** kéo biến cục bộ lên heap: chúng **copy giá trị** biến vào object lambda → biến phải **effectively final**.
> - Escape analysis của C2 có thể **xoá hẳn** object không thoát khỏi method (*scalar replacement*) — không phải "đặt object lên stack".

```java
import java.util.function.*;

class Lab {
    public static void main(String[] args) {
        process();
    }

    static void process() {
        int count = 5;                              // (3)
        Point p = new Point();                      // (4) biến p, và object Point
        Order order = new Order();                  // (5) biến order, và object Order
        Point[] points = new Point[10];             // (6) biến points, và mảng 10 ô
        int[] scores = new int[10];                 // (7) biến scores, và mảng 10 số
        Supplier<Integer> getCount = () -> count;   // (8) lambda dùng count
        System.out.println(getCount.get());         // 5
    }
}

class Point { int x; int y; }

class Order {
    int id;            // (1)
    Point location;    // (2) field kiểu class
}
```

| Câu hỏi | Đáp |
| --- | --- |
| 1. (1)–(7) nằm ở stack hay heap? | (1) heap, trong object `Order`<br>(2) heap, trong `Order` — chỉ là **ô reference** (đang `null`), không phải object `Point`<br>(3) stack<br>(4), (5) biến: stack · object: heap<br>(6) biến: stack · mảng: heap, chứa **10 ô reference `null`**, chưa có `Point` nào<br>(7) biến: stack · mảng + **10 số `int`: heap, liền nhau trong mảng** |
| 2. Thêm (8): lambda giữ gì? `count` có bị dời lên heap không? | ❌ Không dời: `count` vẫn ở frame `process`.<br>Object lambda (heap) giữ **bản copy giá trị `5`** |
| 3. Thêm `count = 10;` sau (8) thì sao? | ❌ compile: `error: local variables referenced from a lambda expression must be final or effectively final`<br>Lambda chỉ giữ bản copy → Java cấm gán lại để bản copy luôn khớp biến gốc |
| 4. "Kiểu nguyên thuỷ luôn nằm trên stack" đúng không? Điều gì quyết định? | ❌ Sai — (1) là `int` nhưng ở heap.<br>Quyết định bởi **chỗ chứa** và **thời gian sống** của biến, không phải nguyên thuỷ hay reference |

## 1. Stack
- Mỗi thread **1 Java stack riêng**.
- Mỗi lần gọi method → 1 **frame** đặt lên đỉnh:
  - **Mảng biến cục bộ** (slot): instance method thì slot 0 là `this`, rồi tới tham số, rồi biến cục bộ.
  - **Operand stack**: chỗ bytecode tính toán tạm ([[0.0.1_Doc_bytecode_may_stack]]).
- Method return → frame bị bỏ → biến biến mất ngay, **không cần GC**.

```
┌──────────────────────────────────────────┐
│ frame foo                                │ ← đỉnh stack
├──────────────────────────────────────────┤
│ frame process                            │
│   biến cục bộ: count, p, order, points,  │
│                scores, getCount          │
│   operand stack                          │
├──────────────────────────────────────────┤
│ frame main                               │
└──────────────────────────────────────────┘
```

| | Java stack | Heap |
| --- | --- | --- |
| Chứa | frame của các method **đang chạy** | mọi object (kể cả mảng, `String`, `Integer`) |
| Cấp phát | đẩy frame — gần như không tốn gì | HotSpot: dời con trỏ trong **TLAB** (vùng riêng của thread) — cũng nhanh.<br>Cái giá nằm ở GC |
| Thu hồi | **tự động khi method return** | GC dọn khi không còn reference |
| Sống bao lâu | **đúng bằng lần gọi method** | tới khi không còn reference |
| Đầy thì | `StackOverflowError` (đệ quy quá sâu; cỡ stack đặt bằng `-Xss`) | `OutOfMemoryError` |

## 2. Câu 1: ai nằm ở đâu
```
STACK (frame process)            HEAP
count    [ 5 ]          (3)
p        [ ● ]──────────────────► ┌ object Point ───────┐
                        (4)       │ header │ x=0 │ y=0  │
                                  └─────────────────────┘
order    [ ● ]──────────────────► ┌ object Order ───────┐
                        (5)       │ mark word           │
                                  │ klass pointer       │
                                  │ id = 0          (1) │
                                  │ location = null (2) │ ← chỉ là ô reference
                                  └─────────────────────┘
points   [ ● ]──────────────────► ┌ object Point[] ─────┐
                        (6)       │ header, length = 10 │
                                  │ [0] null            │ ← 10 ô reference,
                                  │ …                   │   CHƯA có Point nào
                                  │ [9] null            │
                                  └─────────────────────┘
scores   [ ● ]──────────────────► ┌ object int[] ───────┐
                        (7)       │ header, length = 10 │
                                  │ [0] 0 … [9] 0       │ ← 10 số int liền nhau
                                  └─────────────────────┘   ngay trong mảng
```
- Field nằm **bên trong** object: object ở đâu, field ở đó.
- ⭐ Field kiểu class (`location`) chỉ là **ô reference** (4 hoặc 8 byte); `Point` nếu có là object riêng ở chỗ khác.
  - Java không có cách nhúng cả object vào trong object khác (C#: struct làm field nằm inline).
- ⭐ **Mảng luôn là object trên heap**, header có thêm `length`.
  - `int[]`: phần tử là **giá trị**, nằm liền nhau trong mảng.
  - `Point[]`: chỉ là 10 ô reference (ban đầu `null`), mỗi `Point` phải `new` riêng và là object riêng.

## 3. Câu 2–3: lambda capture → copy giá trị, không dời biến
- Lambda có thể chạy **sau khi** `process` return (đưa cho thread khác, lưu vào field…).
- Nếu lambda trỏ thẳng vào ô `count` trong frame: frame bị bỏ → đọc ô stack đã chết (C/C++: bug *dangling pointer*).
- ⭐ Java chọn: lúc tạo lambda, **copy giá trị** `count` vào object lambda trên heap.
  - Từ đó lambda và method có **2 bản riêng**.
  - Gán lại `count` sau đó thì 2 bản lệch nhau → Java **cấm gán lại**: biến bị capture phải `final` hoặc **effectively final** (khai báo xong không gán lại lần nào).

```java
// javac + JVM sinh ra (ý tưởng)
void process() {
    int count = 5;
    Supplier<Integer> getCount = new Lambda$1(count);   // truyền GIÁ TRỊ 5 vào
}

private static Integer lambda$process$0(int count) {    // thân lambda thành method, count là THAM SỐ
    return count;                                       // autobox → Integer (A.4)
}

final class Lambda$1 implements Supplier<Integer> {      // lớp ẩn JVM tạo lúc chạy (LambdaMetafactory)
    private final int count;                             // bản copy giá trị
    Lambda$1(int count) { this.count = count; }
    public Integer get() { return lambda$process$0(count); }
}
```

- ⭐ Lỗi báo ở **chỗ lambda dùng biến**, không ở dòng gán lại:
  ```java
  int count = 5;
  Supplier<Integer> f = () -> count;   // ❌ error: local variables referenced from a lambda expression must be final or effectively final
  count = 10;                          // nguyên nhân thật nằm ở đây
  ```
  - Gán lại **trước** lambda (`count = 10;` rồi mới tạo lambda) cũng lỗi — biến đã không còn effectively final.
- Anonymous class cùng luật, cùng cơ chế copy (javac thêm field `val$count`, truyền qua constructor).
  - Câu báo: `error: local variables referenced from an inner class must be final or effectively final`.
- ⭐ Bẫy vòng lặp:
  ```java
  List<Supplier<Integer>> tasks = new ArrayList<>();
  for (int i = 0; i < 3; i++) {
      tasks.add(() -> i);              // ❌ i bị i++ gán lại → không effectively final
  }
  for (int i = 0; i < 3; i++) {
      int k = i;                       // mỗi vòng một biến k mới, không gán lại
      tasks.add(() -> k);              // ✅
  }
  for (int x : new int[] {1, 2, 3}) {
      tasks.add(() -> x);              // ✅ for-each: mỗi vòng một biến x mới
  }
  ```
- Cần lambda **sửa** được / thấy thay đổi → capture một **object** (copy reference) rồi sửa object đó:
  ```java
  int[] total = {0};                   // hoặc AtomicInteger
  List.of(1, 2, 3).forEach(n -> total[0] += n);   // ✅ total không bị gán lại, chỉ sửa phần tử mảng
  ```
  - Cùng mẹo "mô phỏng `ref`" ở A.3.
- Field **không** bị luật này: lambda dùng field → capture `this` (copy reference `this`), đọc `this.field` lúc chạy → thấy giá trị mới nhất.
- C#: compiler dời biến bị capture lên heap (closure), lambda và method dùng **chung một biến**, gán lại thoải mái → `f()` trả `10`.

## 4. Câu 4: điều gì quyết định nằm ở đâu
| Thứ | Nằm ở | Vì sao |
| --- | --- | --- |
| Object (mọi class, mảng, `String`, `Integer`…) | heap | có thể sống lâu hơn method tạo ra nó |
| Biến cục bộ, tham số (nguyên thuỷ hay reference) | frame trên stack, hoặc **thanh ghi CPU** sau khi JIT | chỉ sống trong 1 lần gọi |
| Field của object, phần tử mảng | heap, **inline** trong object | object chứa nó ở heap |
| Field `static` | heap (HotSpot: trong object `Class` của class đó, 0.1) | sống cùng class |
| Biến cục bộ bị lambda / anonymous class capture | biến vẫn ở stack.<br>Lambda giữ **bản copy** (field của object lambda, heap) | Java không dời biến |
| Frame của virtual thread đang tạm dừng (Java 21+) | heap (HotSpot chép frame ra object *stack chunk*) | thread nhả carrier thread, chạy tiếp sau |
| Giá trị nguyên thuỷ bị boxing | heap (object `Integer`…) | A.4 |

> - ⭐ **Giá trị nằm ngay trong chỗ chứa nó.**
>   - Chỗ chứa chỉ sống trong 1 lần gọi method → stack; cần sống lâu hơn → object trên heap.
> - Java không bao giờ dời biến cục bộ lên heap: cần dùng sau khi method return thì **copy giá trị** đi.

## 5. Stack chỉ là chi tiết cài đặt
- Đặc tả JVM chỉ mô tả frame (biến cục bộ + operand stack) và "mọi object, mảng cấp phát trên heap".
  - Ngữ nghĩa thật là **copy giá trị / copy reference** (A.1), không phải vị trí.
- JIT quyết định vị trí thật:
  - Biến cục bộ thường nằm hẳn trong **thanh ghi CPU**; operand stack biến mất sau khi JIT.
  - ⭐ **Escape analysis** (C2): object **không thoát** khỏi method → **scalar replacement**: không tạo object nữa, mỗi field thành một biến cục bộ.

```java
int lengthSquared(int x, int y) {
    var v = new Vec(x, y);                  // v không thoát ra khỏi method
    return v.x() * v.x() + v.y() * v.y();
}

record Vec(int x, int y) {}

// C2 sau scalar replacement (ý tưởng): không còn object Vec
int lengthSquared(int x, int y) {
    int vx = x, vy = y;                     // mỗi field thành 1 biến → thanh ghi
    return vx * vx + vy * vy;
}
```
- "Thoát" (*escape*) = reference ra khỏi method: `return`, gán vào field / mảng, truyền cho method mà JIT không inline được, đưa cho thread khác.
- ⭐ Không phải "cấp phát object trên stack": object **không tồn tại** — không header, không cấp phát.
- Chỉ xảy ra khi C2 đã biên dịch method (code nóng); chạy bằng interpreter / C1 vẫn `new` trên heap bình thường.
- Cùng phân tích đó còn bỏ được `synchronized` trên object không thoát (*lock elision*).
- C#: .NET gần đây cho JIT đặt hẳn một số object nhỏ lên stack — HotSpot thì tách object thành biến.
- ⇒ Thiết kế: nghĩ theo **ngữ nghĩa copy + thời gian sống**.
  - Stack/heap chỉ quan trọng khi tối ưu hiệu năng.

## 6. So với ngôn ngữ khác
- Chung cho mọi ngôn ngữ: **mô hình frame trên stack** + **dữ liệu nằm ngay trong chỗ chứa nó**.
- Khác nhau ở: **ai quyết định** vị trí, và **biến cục bộ cần sống lâu hơn hàm thì sao**.

| Ngôn ngữ | Ai quyết định stack / heap | Biến cục bộ cần sống lâu hơn hàm |
| --- | --- | --- |
| **C** | **lập trình viên**: biến cục bộ → stack, `malloc` → heap, `static`/global → Data | không ai cứu — trả địa chỉ biến cục bộ = bug *dangling pointer* |
| **C++** | lập trình viên.<br>**Object của class cũng ở stack được** (`Point p;`) | lambda `[=]` (copy) an toàn · `[&]` (by reference) dangling nếu lambda sống lâu hơn |
| **Java** | runtime: object luôn ở heap theo đặc tả (C2 có thể xoá object không thoát) | ⭐ lambda chỉ capture biến **effectively final** → **copy giá trị**, không dời biến (mục 3) |
| **C#** | compiler + runtime theo quy tắc | compiler **tự dời biến lên heap** (closure), lambda giữ **chính biến** |
| **Go** | compiler qua **escape analysis** | trả con trỏ tới biến cục bộ vẫn hợp lệ — compiler tự dời lên heap |
| **Rust** | lập trình viên, compiler kiểm tra | borrow checker **báo lỗi lúc compile** nếu biến không sống đủ lâu |

- Java tránh chuyện "lambda và method dùng chung biến" bằng cách **cấm gán lại**; C# cho phép, trả giá bằng closure trên heap.
- ⭐ C/C++: **bạn** quyết định và tự chịu nếu sai · Java/C#/Go: compiler/runtime quyết định để an toàn · Rust: compiler bắt **chứng minh** an toàn lúc compile.
