# D.6.1 IoC, DI, DIP và DI container

Liên quan: [[oop_learning_plan]] · Tách từ: [[D.6_SOLID_tong_quan]] · [[D.5_Coupling_va_cohesion]]

> - IoC (principle chung): **ai điều khiển luồng chạy** — framework / lớp cha gọi code của mình.
> - DI (kỹ thuật, một dạng IoC): **dependency đưa vào từ đâu** — bên ngoài tạo rồi truyền vào, class không tự `new`.
> - DIP (chữ D của SOLID): **dependency trỏ về đâu** — về abstraction do phía cấp cao sở hữu, không về chi tiết.
> - Đi chung nhưng tách được: DI mà không DIP (inject concrete), IoC mà không DI (template method, callback).
> - DI container tự động hoá DI ở composition root; không tự giảm coupling.

```java
import java.util.*;

class Lab {
    public static void main(String[] args) {
        Report r = new Report(new MySqlStore());   // composition root: tạo và nối ở đây
        System.out.println(r.total());             // 400
    }
}

interface AmountSource {                           // abstraction thuộc phía Report
    List<Integer> loadAmounts();
}

class MySqlStore implements AmountSource {         // chi tiết trỏ lên abstraction
    public List<Integer> loadAmounts() { return List.of(100, 250, 50); }
}

class Report {
    private final AmountSource source;
    Report(AmountSource source) { this.source = source; }   // nhận dependency qua constructor
    int total() {
        int sum = 0;
        for (int a : source.loadAmounts()) sum += a;
        return sum;
    }
}
```

| Câu hỏi | Đáp |
| --- | --- |
| 1. Đoạn trên có IoC, DI, DIP ở đâu? | DIP: `Report` khai báo `AmountSource`, không khai báo `MySqlStore`<br>DI: `Report` nhận store qua constructor, không tự `new`<br>IoC: `Lab.main` (hoặc container) tạo và nối, `Report` không điều khiển việc đó |
| 2. Đổi tham số thành `Report(MySqlStore store)` thì còn gì? | Còn DI, mất DIP → vẫn coupling vào chi tiết ([[D.5_Coupling_va_cohesion]] mục 2) |

## 1. IoC, DI, DIP khác nhau

| | Loại | Trả lời câu hỏi | Ví dụ đã học |
| --- | --- | --- | --- |
| IoC | Principle chung | **Ai điều khiển luồng chạy?**<br>Framework / lớp cha gọi code của mình | `Exporter.run` gọi `load` / `write` (D.1)<br>`sort` gọi `Comparator`; JVM gọi `main` |
| DI | Kỹ thuật, một dạng IoC | **Dependency đưa vào từ đâu?**<br>Bên ngoài tạo rồi truyền vào, class không tự `new` | `Report` nhận store qua constructor (D.5) |
| DIP | Principle thiết kế, chữ D của SOLID | **Dependency trỏ về đâu?**<br>Về abstraction, không về chi tiết | `Report` phụ thuộc `AmountSource`, không phụ thuộc `MySqlStore` |

- IoC: "Don't call us, we'll call you" (Johnson & Foote, 1988).
- DI: IoC áp dụng cho việc lấy dependency, thường qua constructor; tên do Martin Fowler đặt (2004).

Chữ "Inversion" trong DIP:

```
Lối cũ:   Report ──► MySqlStore                    (cấp cao trỏ xuống chi tiết)

DIP:      Report ──► AmountSource ◄── MySqlStore   (AmountSource thuộc phía Report)
```

- `AmountSource` do phía cấp cao định nghĩa (mô tả thứ `Report` cần) → `MySqlStore` phải trỏ lên để cài → mũi tên của chi tiết đổi chiều.
- 2 vế: module cấp cao không phụ thuộc module cấp thấp, cả hai phụ thuộc abstraction; abstraction không phụ thuộc chi tiết, chi tiết phụ thuộc abstraction.
- Đi chung nhưng tách được:
  - DI mà không DIP: inject concrete (`Report(MySqlStore store)`, D.5 ban đầu) → vẫn coupling;
  - IoC mà không DI: template method, callback.
- Đủ cả ba: `Report` khai báo `AmountSource` (DIP) + nhận qua constructor (DI) + container / `Lab.main` tạo và nối (IoC).

## 2. DI container

- DI container tự động hoá **composition root** (chỗ duy nhất `new` và nối mọi thứ): wiring theo constructor, lifetime, dispose.
  - Không container vẫn DI được (Pure DI): `new Report(new MySqlStore())` trong `Lab.main`.
  - Lifetime: một instance cho cả app (singleton) / mỗi request (request, scoped) / mỗi lần cần (prototype, transient).
- Bẫy:
  - inject concrete class → container nối được, coupling vẫn còn;
  - captive dependency: object sống lâu giữ object sống ngắn;
  - service locator (inject chính container rồi tự lấy) → giấu dependency;
  - field injection → không `final`, khó test → dùng constructor injection.
- Giá: wiring ngầm → lỗi thiếu dependency / phụ thuộc vòng lộ lúc khởi động, không phải lúc compile (Dagger nối lúc compile).
