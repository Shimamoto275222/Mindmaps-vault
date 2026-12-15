# E.4 `finalize()` và `Cleaner`

Liên quan: [[oop_learning_plan]] · Trước: [[E.3_AutoCloseable_va_try_with_resources]] · Sau: [[E.5_Memory_leak]] · Nền: [[E.2_GC_quan_ly_gi]]

> - Học lướt 15/12, quay lại sau.
> - `finalize()`: GC gọi trước khi thu object → đã bị đánh dấu sẽ xoá (Java 21 javac cảnh báo `[removal]`).
> - `Cleaner`: đăng ký object + hành động dọn; object không dò tới được → thread của `Cleaner` chạy hành động.
> - `Cleaner` chỉ là **lưới an toàn** khi quên `close()`, không thay `close()` (vẫn phải chờ GC).
> - Hành động dọn **không được giữ reference tới object** → nếu giữ, object không bao giờ được dọn.

## 1. `finalize()` — vì sao bị bỏ

- Method của `Object`; class override → GC gọi trước khi thu object.
- Vấn đề:
  - không biết lúc nào chạy, có chạy không (như E.2);
  - object có `finalize()` phải sống thêm ít nhất một vòng GC → tốn bộ nhớ;
  - trong `finalize()` gán `this` vào field static → object "sống lại";
  - exception ném trong `finalize()` bị nuốt.
- Override trên Java 21 (`javac -Xlint:all`):

```
warning: [removal] finalize() in Object has been deprecated and marked for removal
```

## 2. `Cleaner`

```java
import java.lang.ref.Cleaner;

class Lab {
    static final Cleaner CLEANER = Cleaner.create();

    public static void main(String[] args) throws Exception {
        try (Res a = new Res("A")) {
            System.out.println("dùng A");
        }
        new Res("B");            // quên close
        System.gc();
        Thread.sleep(500);
        System.out.println("hết main");
    }
}

class Res implements AutoCloseable {
    private final Cleaner.Cleanable cleanable;

    Res(String name) {
        cleanable = Lab.CLEANER.register(this, () -> System.out.println("dọn " + name));
    }

    @Override
    public void close() {
        cleanable.clean();
    }
}
```

| Câu hỏi | Đáp |
| --- | --- |
| In ra gì? | `dùng A` · `dọn A` · `dọn B` · `hết main` |
| `dọn A` chạy lúc nào? | Lúc `close()` gọi `clean()` — ngay khi rời `try` |
| `dọn B` chạy lúc nào? | Sau khi GC thấy `B` không dò tới được → thread của `Cleaner` chạy |

- Đã chạy JDK 21.
- `register(object, hànhĐộng)` trả `Cleanable`; `clean()` chạy hành động ngay, **đúng 1 lần** (GC sau đó không chạy lại).
- Pattern: class `implements AutoCloseable`, `close()` gọi `clean()` → người dùng đóng đúng thì dọn ngay, quên thì `Cleaner` dọn sau.
- `FileOutputStream` dùng đúng cơ chế này ([[E.2_GC_quan_ly_gi#4. Dự phòng của JDK: `Cleaner` đóng handle]]).
- Lambda chỉ capture `name`, không capture `this`: capture `this` → `Cleaner` giữ lambda → lambda giữ object → object luôn dò tới được → không bao giờ dọn.
