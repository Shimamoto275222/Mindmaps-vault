# A.2.1 Lambda capture

Liên quan: [[oop_learning_plan]] · Tách từ: [[A.2_Stack_va_heap]] · Nền: [[A.1.1_Quy_tac_copy_gan_tham_so_return]] (lambda capture = copy) · Dùng ở: [[A.3_Truyen_tham_so]] (mảng 1 phần tử, holder)

> - Lambda / anonymous class **không** kéo biến cục bộ lên heap: chúng **copy giá trị** biến vào object lambda (heap).
> - Vì là bản copy → biến bị capture phải `final` hoặc **effectively final** (khai báo xong không gán lại lần nào).
> - Lỗi báo ở **chỗ lambda dùng biến**, không ở dòng gán lại.
> - Cần lambda sửa / thấy thay đổi → capture một **object** (copy reference) rồi sửa object đó.
> - Field không bị luật này: lambda capture `this`, đọc field lúc chạy.

```java
import java.util.function.*;

class Lab {
    public static void main(String[] args) {
        process();
    }

    static void process() {
        int count = 5;
        Supplier<Integer> getCount = () -> count;   // (1) lambda dùng count
        System.out.println(getCount.get());         // 5
    }
}
```

| Câu hỏi | Đáp |
| --- | --- |
| 1. Lambda (1) giữ gì? `count` có bị dời lên heap không? | ❌ Không dời: `count` vẫn ở frame `process`.<br>Object lambda (heap) giữ **bản copy giá trị `5`** |
| 2. Thêm `count = 10;` sau (1) thì sao? | ❌ compile: `error: local variables referenced from a lambda expression must be final or effectively final`<br>Lambda chỉ giữ bản copy → Java cấm gán lại để bản copy luôn khớp biến gốc |

## 1. Copy giá trị, không dời biến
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
  - Cùng mẹo "trả kết quả qua object trên heap" ở A.3.
- Field **không** bị luật này: lambda dùng field → capture `this` (copy reference `this`), đọc `this.field` lúc chạy → thấy giá trị mới nhất.
