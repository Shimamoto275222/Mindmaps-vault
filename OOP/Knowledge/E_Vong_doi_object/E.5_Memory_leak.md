# E.5 Memory leak trong Java

Liên quan: [[oop_learning_plan]] · Trước: [[E.4_finalize_va_Cleaner]] · Nền: [[E.1_Garbage_collector]]

> - Học lướt 15/12, quay lại sau.
> - Leak trong Java = object **không còn dùng nhưng vẫn dò tới được từ root** → GC đúng luật nên không thu.
> - Heap tăng dần → `java.lang.OutOfMemoryError: Java heap space`.
> - 3 dạng hay gặp: static collection, listener chưa gỡ, `ThreadLocal` trong thread pool.

## 1. Ví dụ: static collection

```java
import java.util.*;

class Lab {
    static List<byte[]> cache = new ArrayList<>();

    public static void main(String[] args) {
        while (true) {
            cache.add(new byte[1024 * 1024]);
        }
    }
}
```

| Câu hỏi | Đáp |
| --- | --- |
| Chạy `java -Xmx32m Lab.java` thì sao? | `Exception in thread "main" java.lang.OutOfMemoryError: Java heap space` |

- Đã chạy JDK 21.
- `cache` static → root sống suốt chương trình ([[E.1_Garbage_collector#2. Reachability và GC roots]]) → mọi mảng đã `add` đều dò tới được.

## 2. Ba dạng hay gặp

- **Static collection**: chỉ thêm, không bớt.
  - Sửa: xoá khi không dùng; giới hạn kích thước cache.
- **Listener chưa gỡ**: bên phát sự kiện giữ list listener → listener và mọi thứ nó trỏ tới sống theo bên phát.
  - Sửa: gỡ listener khi xong việc.
- **`ThreadLocal` trong thread pool**: giá trị gắn vào thread; thread trong pool không chết → giá trị không được thu.
  - Thêm lỗi: request sau đọc nhầm dữ liệu request trước trên cùng thread.
  - Sửa: `remove()` trong `finally`.
