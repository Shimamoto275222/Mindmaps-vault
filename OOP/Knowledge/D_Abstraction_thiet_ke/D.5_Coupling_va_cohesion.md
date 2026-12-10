# D.5 Coupling và cohesion

Liên quan: [[oop_learning_plan]] · Trước: [[D.4_Liskov_Substitution_Principle]] · Sau: [[D.6_SOLID_tong_quan]] · Nền: [[C.3_Overloading_va_overriding]] (`.class` ghi method đã chọn), [[A.5_Boxing_va_generics]]

> - Coupling = mức một class phụ thuộc vào chi tiết của class khác; nằm ở **kiểu khai báo** (field, tham số, biến, kiểu trả về).
> - Program to an interface: khai báo bằng interface (contract), chỉ `new` concrete class ở chỗ tạo object.
> - DI (ai tạo dependency) khác program to an interface (khai báo kiểu gì) → cần cả hai.
> - Kiểu trả về concrete → đổi kiểu trả về làm vỡ bên gọi: lỗi compile, hoặc `NoSuchMethodError` nếu không compile lại.
> - Cohesion = mức các phần **bên trong một class** cùng phục vụ một mục đích; nhiều lý do thay đổi từ nhiều nhóm người → cohesion thấp.
> - Tách theo lý do thay đổi → cohesion tăng; số phụ thuộc tăng nhưng lộ rõ, lỏng qua interface → high cohesion, low coupling.
> - IoC là principle, DI là một cách áp dụng nó cho việc lấy dependency; DI container tự động hoá DI, không tự giảm coupling.
> - Principle (quy tắc đánh giá thiết kế) khác pattern (lời giải có tên, cấu trúc class cụ thể).

## 1. Ví dụ

```java
import java.util.*;

class Lab {
    public static void main(String[] args) {
        Report r = new Report(new MySqlStore());
        System.out.println(r.total());                // 400
    }
}

class MySqlStore {                                    // đọc đơn hàng từ MySQL (giả lập)
    ArrayList<Integer> loadAmounts() { return new ArrayList<>(List.of(100, 250, 50)); }
}

class Report {
    private final MySqlStore store;
    Report(MySqlStore store) { this.store = store; }
    int total() {
        ArrayList<Integer> amounts = store.loadAmounts();
        int sum = 0;
        for (int a : amounts) sum += a;
        return sum;
    }
}
```

| Câu hỏi | Đáp |
| --- | --- |
| 1. Test không cần MySQL / đổi sang CSV: sửa gì trong `Report`? | 3 kiểu khai báo: field, tham số constructor, biến `ArrayList` (mục 2) |
| 2. `loadAmounts()` đổi sang trả `List<Integer>`: compile lại `Report`? Không compile lại? | Lỗi compile / `NoSuchMethodError` (mục 3) |
| 3. Sửa theo "program to an interface"? | Interface `AmountSource`, `Report` khai báo bằng nó (mục 4) |
| 4. `ArrayList` khác gì `List`? | `List` là interface (contract), `ArrayList` là một implementation (mục 4) |
## 2. Coupling nằm ở kiểu khai báo

- `Report` gắn chặt `MySqlStore` ở field, tham số constructor; gắn chặt `ArrayList` ở biến `amounts`.
- Lời gọi `store.loadAmounts()` không cần đổi nếu kiểu mới có method đó.
- `Report` **đã có DI** (constructor injection: `Lab` tạo store rồi truyền vào) nhưng kiểu khai báo concrete → vẫn coupling.
  - IoC / DI / DIP và DI container: mục 7.
- Lách test bằng `TestStore extends MySqlStore`: chạy được (method mặc định virtual) nhưng kéo theo khởi tạo MySQL + fragile base class (D.3).

## 3. Kiểu trả về concrete

- `loadAmounts()` đổi từ `ArrayList<Integer>` sang `List<Integer>`:
  - compile lại `Report`: `error: incompatible types: List<Integer> cannot be converted to ArrayList<Integer>`;
  - không compile lại: `NoSuchMethodError: 'java.util.ArrayList MySqlStore.loadAmounts()'`.
- `.class` bên gọi ghi method đã chọn **cả kiểu trả về** (C.3) → JVM tìm đúng bản trả `ArrayList`, không thấy.
- Khai báo trả `List` từ đầu → bên trong đổi `ArrayList` / `List.of` / `LinkedList` tuỳ ý, bên gọi không vỡ.

## 4. Program to an interface

- `interface AmountSource { List<Integer> loadAmounts(); }`; `MySqlStore`, `CsvStore`, `TestStore` cùng cài; `Report` khai báo bằng `AmountSource`, giữ constructor injection.
- Kiểu khai báo chọn hẹp nhất bên gọi cần (`total()` chỉ duyệt → `Iterable` / `List`).
- Interface 1 abstract method (functional interface) → test truyền lambda: `new Report(() -> List.of(1, 2, 3))`.
- `List` là interface; `ArrayList` (mảng), `LinkedList` (node nối nhau), `List.of` (immutable, `add` ném `UnsupportedOperationException`) là implementation.
  - C#: `List<T>` là class ≈ `ArrayList`; interface là `IList<T>`.
  - Gọi qua `List` hay `ArrayList` tốc độ gần như nhau: JIT gọi thẳng khi chỉ gặp một class (C.2).
- Java không đặt tiền tố `I` cho interface, không có `IEnumerable` (C#).

## 5. Cohesion

```java
import java.util.*;

class Lab {
    public static void main(String[] args) {
        OrderService s = new OrderService();
        s.checkout("an@example.com", List.of(100, 250, 50));   // in "Tổng: 360"
    }
}

class OrderService {
    void checkout(String email, List<Integer> amounts) {
        int total = 0;
        for (int a : amounts) total += a;
        if (total > 300) total = total * 90 / 100;                 // giảm 10% cho đơn trên 300

        String body = "<h1>Cảm ơn!</h1><p>Tổng: " + total + "</p>";

        System.out.println("SMTP gửi tới " + email + ": " + body);  // giả lập gửi mail
        System.out.println("LOG checkout " + email + " " + total);   // giả lập ghi log
    }
}
```

| Câu hỏi | Đáp |
| --- | --- |
| 1. 3 yêu cầu từ 3 nhóm (giảm giá — kinh doanh, mẫu email — marketing, cách gửi mail / log — vận hành) sửa ở đâu? | Cùng **một method** `checkout` → conflict khi merge, đổi một việc phải test lại cả method |
| 2. Test riêng luật giảm giá (400 → 360) được không? | Không: mail + log luôn chạy, `checkout` trả `void` → không lấy được tổng |
| 3. Tách thế nào? Cohesion / coupling đổi ra sao? | Tách theo lý do thay đổi; cohesion tăng, phụ thuộc nhiều hơn nhưng lỏng |

- Nhiều lý do thay đổi từ nhiều nhóm người → cohesion thấp (= SRP, D.6).
- Tách theo lý do thay đổi: tính tiền (cộng + giảm giá chung một chỗ), soạn email, gửi mail, ghi log; `OrderService` chỉ điều phối.
  - Soạn email (marketing) và gửi email (vận hành) là 2 lý do → 2 class.
- Sau khi tách:
  - cohesion **tăng**: mỗi class một việc;
  - coupling: số phụ thuộc tăng nhưng lộ rõ, lỏng qua interface (`MailSender` → test truyền bản giả); trước khi tách coupling bị giấu trong một method.
- Bẫy: tách quá vụn → coupling bùng nổ; tách theo lý do thay đổi, không theo số dòng.
- Nguồn gốc: Larry Constantine, *Structured Design* (Yourdon & Constantine, 1979).

## 6. Principle và pattern

- Principle: quy tắc đánh giá thiết kế (composition over inheritance, LSP, coupling / cohesion, SOLID).
- Pattern: lời giải có tên cho bài toán hay gặp, cấu trúc class cụ thể (Decorator, Strategy, State…).
- GoF *Design Patterns* (1994) mở đầu bằng 2 principle: "Program to an interface, not an implementation" (D.5), "Favor object composition over class inheritance" (D.3).

## 7. IoC, DI, DI container

- IoC (principle): framework / lớp cha điều khiển luồng, gọi code của mình — "Don't call us, we'll call you" (Johnson & Foote, 1988).
  - Không cần DI: template method (`Exporter.run` gọi `load` / `write`, D.1), callback (`Comparator` truyền vào `sort`), JVM gọi `main`.
- DI: IoC áp dụng cho việc lấy dependency — bên ngoài tạo rồi đưa vào (thường qua constructor); tên do Martin Fowler đặt (2004).
- DIP (chữ D của SOLID, D.6): hướng phụ thuộc — module cấp cao và chi tiết cùng phụ thuộc abstraction.
- DI container tự động hoá **composition root** (chỗ duy nhất `new` và nối mọi thứ): wiring theo constructor, lifetime, dispose.
  - Không container vẫn DI được (Pure DI): `new Report(new MySqlStore())` trong `Lab.main`.
  - Lifetime: một instance cho cả app (singleton) / mỗi request (request, scoped) / mỗi lần cần (prototype, transient).
- Bẫy:
  - inject concrete class → container nối được, coupling vẫn còn;
  - captive dependency: object sống lâu giữ object sống ngắn;
  - service locator (inject chính container rồi tự lấy) → giấu dependency;
  - field injection → không `final`, khó test → dùng constructor injection.
- Giá: wiring ngầm → lỗi thiếu dependency / phụ thuộc vòng lộ lúc khởi động, không phải lúc compile (Dagger nối lúc compile).
