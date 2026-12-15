# E.3 `AutoCloseable` và try-with-resources

Liên quan: [[oop_learning_plan]] · Trước: [[E.2_GC_quan_ly_gi]] · Sau: [[E.4_finalize_va_Cleaner]]

> - `AutoCloseable`: interface có một method `close()`.
> - `try (R a = …; R b = …) { … }` → Java tự gọi `close()` khi rời khối `try`, kể cả khi có exception.
> - Việc đóng là **code javac sinh ra** (try/finally lồng nhau), không liên quan GC.
> - Đóng **ngược thứ tự khai báo**: resource khai báo sau có thể dùng resource khai báo trước → đóng nó trước.
> - Đóng **trước** `catch` / `finally`: resource chỉ có scope trong khối `try`.
> - Body và `close()` cùng ném:
>   - try/finally tự viết: lỗi `close` thay lỗi body → mất nguyên nhân gốc;
>   - try-with-resources: lỗi body là exception chính, lỗi `close` đính kèm thành **suppressed**.
> - Chỉ resource **mở thành công** mới được đóng; mở lỗi giữa chừng → đóng các resource đã mở trước đó.
> - Bọc nhiều tầng (`BufferedWriter` bọc `FileWriter`) → khai báo **mỗi tầng một resource** trong ngoặc.

## 1. Ví dụ: thứ tự mở / đóng

```java
class Lab {
    public static void main(String[] args) {
        try (Res a = new Res("A"); Res b = new Res("B")) {
            System.out.println("body");
            throw new IllegalStateException("lỗi body");
        } catch (Exception e) {
            System.out.println("catch: " + e.getMessage());
        } finally {
            System.out.println("finally");
        }
    }
}

class Res implements AutoCloseable {
    final String name;

    Res(String name) {
        this.name = name;
        System.out.println("open " + name);
    }

    @Override
    public void close() {
        System.out.println("close " + name);
    }
}
```

| Câu hỏi | Đáp |
| --- | --- |
| (a) In ra gì? | `open A` · `open B` · `body` · `close B` · `close A` · `catch: lỗi body` · `finally` |
| (b) Cái nào đóng trước, vì sao? | `B` trước `A`: ngược thứ tự khai báo (mục 2) |
| (c) `close()` trước hay sau `catch`? | Trước: `a`, `b` chỉ có scope trong `try` (mục 3) |

- Đã chạy JDK 21.

## 2. Đóng ngược thứ tự khai báo

- javac biến try-with-resources thành try/finally lồng nhau (ý tưởng):

```
mở A
try {
    mở B
    try { body } finally { đóng B }
} finally { đóng A }
```

- Khối của `B` nằm trong khối của `A` → `B` đóng trước.
- Lý do: trong ngoặc chỉ nhắc được biến đã khai báo phía trên → resource sau có thể dùng resource trước, không bao giờ ngược lại.
  - Vd `try (FileWriter fw = …; BufferedWriter w = new BufferedWriter(fw))`: đóng `w` trước → flush buffer xuống `fw` → rồi đóng `fw`.
  - Tự đóng ngược (`fw.close()` rồi `w.close()`) → `java.io.IOException: Stream closed`, file 0 byte (đã chạy JDK 21).

## 3. Đóng trước `catch` / `finally`

- Biến khai báo trong `try ( … )` chỉ có scope trong khối `try` → `catch` / `finally` không thấy → phải đóng ngay lúc rời `try`.
- Lúc xử lý lỗi tài nguyên đã được trả, kể cả khi `catch` chạy lâu (log, thử lại) hay ném tiếp.
- Không có `catch`: đóng xong rồi exception mới bay ra ngoài.

## 4. `close()` cũng ném: suppressed exception

```java
class Lab {
    public static void main(String[] args) {
        try {
            manual();
        } catch (Exception e) {
            System.out.println("manual: " + e.getMessage());
        }

        try {
            twr();
        } catch (Exception e) {
            System.out.println("twr: " + e.getMessage());
            for (Throwable s : e.getSuppressed()) {
                System.out.println("  suppressed: " + s.getMessage());
            }
        }
    }

    static void manual() {
        Res r = new Res("R1");
        try {
            throw new IllegalStateException("lỗi body");
        } finally {
            r.close();
        }
    }

    static void twr() {
        try (Res r = new Res("R2")) {
            throw new IllegalStateException("lỗi body");
        }
    }
}

class Res implements AutoCloseable {
    final String name;

    Res(String name) { this.name = name; }

    @Override
    public void close() {
        throw new IllegalStateException("lỗi close " + name);
    }
}
```

| Câu hỏi | Đáp |
| --- | --- |
| (a) In ra gì? | `manual: lỗi close R1` · `twr: lỗi body` · `  suppressed: lỗi close R2` |
| (b) `manual()`: exception nào bay ra, sao tệ? | Lỗi `close` (ném sau) thay lỗi body; nguyên nhân gốc mất |
| (c) `twr()`: exception nào là chính, sao hợp lý? | Lỗi body; lỗi `close` đính vào suppressed — gốc đứng đầu, không mất gì |

- `getSuppressed()`: mảng các exception đính kèm vào một exception (exception mới tạo → rỗng).
- Đã chạy JDK 21.

### try/finally tự viết: exception sau thay exception trước

- Body ném → exception đang bay ra; `finally` bắt buộc chạy trước khi rời method.
- `finally` ném exception mới → một thread một lúc chỉ ném được một → JVM bỏ exception cũ.
- Lỗi `close` thường là **hệ quả** (vd mạng rớt → ghi lỗi → đóng kết nối cũng lỗi) → stack trace chỉ còn hệ quả, nguyên nhân gốc không để lại dấu vết.

### try-with-resources: suppressed

- Code javac sinh (ý tưởng): bắt exception của body → đóng resource → `close()` ném thì gắn vào exception body (`addSuppressed`) → ném exception body.
- Stack trace in đủ cả hai:

```
Exception in thread "main" java.lang.IllegalStateException: lỗi body
	at Lab.main(Lab.java:4)
	Suppressed: java.lang.IllegalStateException: lỗi close
		at Res.close(Lab.java:12)
		…
```

- Body chạy bình thường, chỉ `close()` ném → lỗi `close` là exception chính (đã chạy JDK 21).

## 5. Mở resource bị lỗi

```java
class Lab {
    public static void main(String[] args) {
        try (Res a = new Res("A", false); Res b = new Res("B", true)) {
            System.out.println("body");
        } catch (Exception e) {
            System.out.println("catch: " + e.getMessage());
        }
    }
}

class Res implements AutoCloseable {
    final String name;

    Res(String name, boolean fail) {
        System.out.println("open " + name);
        if (fail) throw new IllegalStateException("mở " + name + " lỗi");
        this.name = name;
    }

    @Override
    public void close() {
        System.out.println("close " + name);
    }
}
```

| Câu hỏi | Đáp |
| --- | --- |
| (a) In ra gì? | `open A` · `open B` · `close A` · `catch: mở B lỗi` (không có `body`) |
| (b) `A`, `B` có được đóng? | `A` có, `B` không: khối `try` của `B` chưa được vào |

```
mở A                              ✓ xong, a được gán
try {
    mở B                          ✗ constructor ném, b chưa được gán
    try { body } finally { đóng B }   ← không chạy tới
} finally { đóng A }              ✓ chạy
```

- Resource mở hỏng: không có gì để đóng, cũng không có reference để gọi `close()`.
- Đã chạy JDK 21.

### Bọc nhiều tầng: mỗi tầng một resource

```java
try (BufferedWriter w = new BufferedWriter(new FileWriter("out.txt"), 0)) {
    w.write("hello");
}
```

| Câu hỏi | Đáp |
| --- | --- |
| (c) Constructor `BufferedWriter` ném, `FileWriter` có được đóng? | Không: chỉ `w` trong ngoặc, `w` chưa được gán → không `finally` nào đóng `FileWriter` → rò handle tới khi GC chạy |

- `new BufferedWriter(writer, 0)` ném `IllegalArgumentException: Buffer size <= 0` — dùng để giả lập constructor lỗi.
- Chạy JDK 21: sau `catch`, `delete()` trả `false` (handle còn mở).
- Sửa: khai báo từng tầng.

```java
try (FileWriter fw = new FileWriter("out.txt");
     BufferedWriter w = new BufferedWriter(fw)) { … }
```

- Constructor `BufferedWriter` ném → `fw` vẫn có `finally` riêng → đóng (`delete()` trả `true`).
- Chạy bình thường: `w` đóng trước → flush xuống `fw` → `fw` đóng; file 5 byte.
- `w.close()` cũng đóng `fw` bên trong → `fw` bị đóng 2 lần; `Writer` / stream của JDK đóng lần 2 không làm gì.
