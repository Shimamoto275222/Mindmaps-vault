# D.1 Interface và abstract class

Liên quan: [[oop_learning_plan]] · Trước: [[C.6_Ep_kieu]] · Sau: [[D.2_Da_ke_thua]] · Chi tiết: [[D.1.1_Interface]], [[D.1.2_Abstract_class]] · Sơ đồ: [[D.1_Interface_mindmap.excalidraw|D.1_Interface_mindmap]]

> - Interface: **contract** (danh sách method), không có dữ liệu trong object; một class `implements` được nhiều → [[D.1.1_Interface]].
> - Abstract class: **dữ liệu + code chung** trong chuỗi kế thừa; một class chỉ `extends` được một → [[D.1.2_Abstract_class]].
> - Chọn abstract class khi nhóm class cùng họ dùng chung **dữ liệu + code** (khung như `run()`), chỉ khác phần logic riêng.
> - Chọn interface khi chỉ cần **contract** (danh sách method), class khác họ / đã có lớp cha cũng cài được.
> - Class đã có lớp cha mà vẫn cần code chung → **interface + abstract class cài sẵn interface đó** (skeletal implementation, Bloch).
> - Khung không cần dữ liệu (như `run()`) → để thành default method trong interface.
> - Thêm method ở bản mới mà không vỡ code cũ: abstract class dùng method có thân, interface dùng **default method** (Java 8).

## 1. Ví dụ

```java
abstract class Exporter {
    protected final String fileName;
    protected Exporter(String fileName) { this.fileName = fileName; }

    public final void run() { String data = load(); write(data); }   // khung chung, lớp con dùng, không override
    protected abstract String load();
    protected abstract void write(String data);
}
```

| Câu hỏi | Đáp |
| --- | --- |
| 1. (a) `class Invoice extends Entity` kế thừa thêm `Exporter`? | ❌ `class Invoice extends Entity, Exporter` → `error: '{' expected`<br>Java chỉ `extends` được một class |
| 2. (b) Đổi sang `interface Exporter`: field `fileName`, constructor, `run()` có thân mang sang thế nào? | Field → method trừu tượng `String fileName()` (interface không có property)<br>Constructor → không có, class tự khởi tạo<br>`run()` → default method |
| 3. `Invoice inv = ...; inv.run();`? | ✅ Chạy: default method được kế thừa xuống class ([[D.1.1_Interface]] mục 2)<br>C#: lỗi compile, phải gọi qua biến interface |
| 4. (c) Bản 2.0 thêm `protected abstract boolean validate(String data);`? | Build lại → lỗi compile ở mọi lớp con chưa override, vd lớp con `CsvExporter`: `error: CsvExporter is not abstract and does not override abstract method validate(String) in Exporter`<br>Không build lại → `AbstractMethodError` lúc gọi `validate`<br>Không vỡ: `protected boolean validate(String data) { return true; }` ([[D.1.2_Abstract_class]] mục 3) |
| 5. Theo hướng viết thêm một abstract class thì code thế nào? | Interface + abstract class cài sẵn interface = skeletal implementation (mục 3) |

## 2. So sánh và chọn

| | Interface | Abstract class |
| --- | --- | --- |
| Field instance | ❌ chỉ có hằng: field ngầm `public static final`<br>Khai báo không gán → `error: = expected` | ✅ |
| Constructor | ❌ | ✅ |
| Method có thân | ✅ default method (Java 8), kế thừa xuống class<br>Không `final`, không `protected` được | ✅ kế thừa xuống lớp con<br>Mọi access modifier, `final` được |
| Access của method | ngầm `public` (trừ `private` method, Java 9) | `public` / `protected` / package-private / `private` |
| Một class | `implements` được nhiều | `extends` được một |
| Thêm method ở bản mới mà không vỡ code cũ | ✅ default method | ✅ method có thân (`abstract` mới → vỡ) |

- Chọn **abstract class** khi nhóm class cùng họ dùng chung **dữ liệu + code** (khung như `run()`), chỉ khác phần logic riêng.
  - Cần khoá khung (`final`) hoặc giấu bước riêng (`protected`) → chỉ abstract class làm được.
- Chọn **interface** khi chỉ cần **contract** (danh sách method, không dữ liệu).
  - Class khác họ, class đã có lớp cha, class cần đóng nhiều vai trò → chỉ interface cài được.
  - Code chung không cần dữ liệu → default method trong interface.
- Cần cả hai → interface làm contract + abstract class cài sẵn interface (mục 3).
- Bloch, *Effective Java* Item 20: "Prefer interfaces to abstract classes" — kiểu công khai nên là interface, abstract class chỉ để cài sẵn.

## 3. Class đã có lớp cha: kết hợp interface + abstract class

- `class Invoice extends Entity, Exporter` → ❌ `error: '{' expected`: Java chỉ `extends` được một class.
  - Viết thêm một abstract class khác cũng không giúp `Invoice`: vẫn vướng đúng luật đó.
- Đổi `Exporter` sang interface:
  - field `fileName` → method trừu tượng `String fileName()`, class tự cấp (interface không có field instance, không có property);
  - constructor → không có, mỗi class tự khởi tạo;
  - `run()` có thân → default method; `inv.run()` qua biến `Invoice` chạy được ([[D.1.1_Interface]] mục 2);
  - `load` / `write` đang `protected` → thành `public` (method của interface ngầm `public`, class cài để thấp hơn → lỗi compile).
- ⭐ Cách thường dùng: **skeletal implementation** (Bloch, Item 20) — interface làm contract + abstract class `AbstractX` cài sẵn interface, chứa dữ liệu + code chung.
  - JDK: `List` + `AbstractList`, `Collection` + `AbstractCollection`, `Map` + `AbstractMap`.

```java
import java.util.*;

class Lab {
    public static void main(String[] args) {
        List<Exporter> exporters = List.of(new CsvExporter("report.csv"), new Invoice(42));
        for (Exporter e : exporters) {
            e.run();
        }
        // report.csv: a,b,c
        // invoice-42.txt: Invoice #42
    }
}

interface Exporter {                                   // contract chung: bên dùng chỉ biết cái này
    String fileName();
    String load();
    void write(String data);
    default void run() { String data = load(); write(data); }   // khung không cần dữ liệu → default method
}

abstract class AbstractExporter implements Exporter {  // skeletal implementation: dữ liệu + code chung
    private final String fileName;
    protected AbstractExporter(String fileName) { this.fileName = fileName; }

    @Override public String fileName() { return fileName; }
    @Override public void write(String data) { System.out.println(fileName + ": " + data); }
}

class CsvExporter extends AbstractExporter {           // còn suất extends → dùng code chung
    CsvExporter(String fileName) { super(fileName); }
    @Override public String load() { return "a,b,c"; }
}

class Entity {
    protected int id;
}

class Invoice extends Entity implements Exporter {     // đã có lớp cha → cài thẳng interface
    Invoice(int id) { this.id = id; }
    @Override public String fileName() { return "invoice-" + id + ".txt"; }
    @Override public String load() { return "Invoice #" + id; }
    @Override public void write(String data) { System.out.println(fileName() + ": " + data); }
    // run() có sẵn: default method của Exporter
}
```

- `CsvExporter`: chỉ viết `load`; `fileName()`, `write`, constructor có sẵn từ `AbstractExporter`, `run()` có sẵn từ default method của `Exporter`.
- `AbstractExporter` giữ phần cần **dữ liệu** (field `fileName`, constructor) — thứ interface không giữ được.
  - Khung `run()` chỉ gọi method khác, không cần dữ liệu → để default method, mọi class cài `Exporter` đều có.
- `Invoice`: vướng `Entity` → cài thẳng `Exporter`, tự viết `fileName()`, `load`, `write` → cái giá của cách này.
  - Khung `run()` không phải lặp: default method được kế thừa xuống (C#: phải tự viết lại hoặc gọi qua biến interface).
  - Đỡ lặp thêm: `Invoice` giữ một object `private` thuộc lớp con của `AbstractExporter` rồi chuyển lời gọi sang nó = "simulated multiple inheritance" (Bloch) — chính là composition ([[D.3_Composition_over_inheritance]]).
- Đổi lại: default method không `final` được → class cài có thể override `run()` phá khung.
  - Abstract class khoá được bằng `public final void run()` (ví dụ mục 1).
- Bên dùng chỉ cầm `Exporter` → không cần biết object kế thừa `AbstractExporter` hay không.
  - Mỗi `e.run()` đi đường interface: itable của `CsvExporter` / `Invoice` đều trỏ (`Exporter`, `run`) về default `Exporter.run` ([[D.1.1_Interface]] mục 4).
  - Trong `run()`, `load()` / `write()` gọi trên `this` khai báo kiểu `Exporter` → tra itable lần nữa → ra bản của class thật.
