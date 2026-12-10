# D.6 SOLID tổng quan

Liên quan: [[oop_learning_plan]] · Trước: [[D.5_Coupling_va_cohesion]] · Sau: [[E.1_Garbage_collector]] · Nền: [[D.4_Liskov_Substitution_Principle]], [[D.5_Coupling_va_cohesion]]

> - SOLID = 5 principle để khi yêu cầu đổi thì sửa ít chỗ, không làm vỡ code khác.
> - O: thêm loại mới bằng cách thêm code (class mới), không sửa code cũ đã chạy.
> - I: interface nhỏ, tách theo nhu cầu client; không bắt class cài method nó không làm được.
> - S, L, D đã gặp ở D.4, D.5; D là DIP (Dependency **Inversion** Principle), không phải DI.
> - IoC (ai điều khiển luồng) ≠ DI (dependency đưa vào từ đâu) ≠ DIP (dependency trỏ về đâu) — mục 5.

## 1. Ví dụ

```java
class Lab {
    public static void main(String[] args) {
        System.out.println(fee("VIP", 1000));        // (a)
        Device d = new BasicPrinter();
        d.print("report.pdf");
        d.scan("photo.png");                         // (b)
    }

    static int fee(String customerType, int amount) {
        switch (customerType) {
            case "VIP":    return amount * 80 / 100;
            case "MEMBER": return amount * 90 / 100;
            default:       return amount;
        }
    }
}

interface Device {                                   // máy văn phòng
    void print(String file);
    void scan(String file);
    void fax(String number);
}

class BasicPrinter implements Device {               // máy chỉ in được
    public void print(String file)  { System.out.println("In " + file); }
    public void scan(String file)   { throw new UnsupportedOperationException("không có máy scan"); }
    public void fax(String number)  { throw new UnsupportedOperationException("không có fax"); }
}
```

| Câu hỏi | Đáp |
| --- | --- |
| 1. (a) in gì? Thêm `STUDENT` giảm 50% sửa ở đâu? 10 chỗ `switch` theo loại khách thì sao? | `800`; thêm `case` vào `fee`<br>Phải sửa cả 10 chỗ; sót một chỗ thì `default` lặng lẽ trả giá gốc (mục 2) |
| 2. (b) `d.scan(...)` ra gì? `Device` có vấn đề gì? | `UnsupportedOperationException`<br>`Device` bắt mọi máy làm đủ 3 việc → tách interface (mục 3) |
| 3. (c) 3 chữ đã gặp ở D.4, D.5? | S, L, D (mục 4) |

## 2. O — Open/Closed Principle

- Mở để mở rộng (thêm loại mới), đóng với việc sửa (không động vào code cũ đã test).
- `switch` theo loại rải nhiều nơi → thêm loại phải sửa mọi nơi; sót một chỗ thì javac không báo.
- Sửa bằng polymorphism: `interface Discount { int fee(int amount); }`, mỗi loại khách một class → thêm `STUDENT` = thêm class, dynamic dispatch chọn code.
- Cách khác: `enum` / `sealed` + switch expression không `default` → thêm loại thì mọi `switch` thiếu thành lỗi compile `error: the switch expression does not cover all possible input values`.
  - Vẫn sửa nhiều chỗ nhưng javac chỉ ra từng chỗ, không sót.
  - Hợp khi tập loại ít đổi, phép xử lý hay thêm; polymorphism hợp khi loại hay thêm.
- Nguồn gốc: Bertrand Meyer (1988); Robert C. Martin diễn giải lại theo abstraction + polymorphism.

## 3. I — Interface Segregation Principle

- Client không bị buộc phụ thuộc vào method nó không dùng → interface "béo" tách nhỏ theo nhu cầu.
- Tách `Printer`, `Scanner`, `Fax`: `BasicPrinter` chỉ cài `Printer`, `OfficeMachine` cài cả 3 → gọi `scan` trên máy chỉ in thành lỗi compile, không còn exception lúc chạy.
- Nối D.4: `BasicPrinter.scan` ném exception = phá contract của `Device` (LSP); ISP sửa từ gốc, ở bước thiết kế interface.
- JDK Collections chọn ngược lại: "optional operation" (weaker contract) để tránh bùng nổ interface.

## 4. Năm chữ SOLID

- **S** — Single Responsibility Principle (SRP): một class một lý do thay đổi (một nhóm người yêu cầu) — [[D.5_Coupling_va_cohesion#5. Cohesion]].
- **O** — Open/Closed Principle (OCP): mục 2.
- **L** — Liskov Substitution Principle (LSP): subtype giữ contract của supertype — [[D.4_Liskov_Substitution_Principle]].
- **I** — Interface Segregation Principle (ISP): mục 3.
- **D** — Dependency Inversion Principle (**DIP**, không phải DI): module cấp cao và chi tiết cùng phụ thuộc abstraction do phía cấp cao sở hữu → mũi tên phụ thuộc của chi tiết đổi chiều (mục 5).
- Nền cơ chế: dynamic dispatch (O, L), contract (L, I), coupling / cohesion (S, D).
- Nguồn gốc: Robert C. Martin, "Design Principles and Design Patterns" (2000); Michael Feathers đặt tên SOLID (khoảng 2004).

## 5. IoC, DI, DIP khác nhau

| | Loại | Trả lời câu hỏi | Ví dụ đã học |
| --- | --- | --- | --- |
| IoC | Principle chung | **Ai điều khiển luồng chạy?**<br>Framework / lớp cha gọi code của mình | `Exporter.run` gọi `load` / `write` (D.1)<br>`sort` gọi `Comparator`; JVM gọi `main` |
| DI | Kỹ thuật, một dạng IoC | **Dependency đưa vào từ đâu?**<br>Bên ngoài tạo rồi truyền vào, class không tự `new` | `Report` nhận store qua constructor (D.5) |
| DIP | Principle thiết kế, chữ D của SOLID | **Dependency trỏ về đâu?**<br>Về abstraction, không về chi tiết | `Report` phụ thuộc `AmountSource`, không phụ thuộc `MySqlStore` |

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
- DI container = công cụ tự động hoá DI: [[D.5_Coupling_va_cohesion#7. IoC, DI, DI container]].
