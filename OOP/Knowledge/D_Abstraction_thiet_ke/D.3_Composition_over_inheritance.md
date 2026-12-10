# D.3 Composition over inheritance

Liên quan: [[oop_learning_plan]] · Trước: [[D.2_Da_ke_thua]] · Sau: [[D.4_Liskov_Substitution_Principle]] · Nền: [[C.5_Goi_virtual_method_trong_constructor]] (code lớp cha gọi virtual → rơi vào lớp con), [[D.1.1_Interface]] mục 5 (`this` là tham số) · Sơ đồ: [[C_Dispatch_mindmap.excalidraw|C_Dispatch_mindmap]] phần B (kế thừa), [[D.3_Composition_mindmap.excalidraw|D.3_Composition_mindmap]] (composition)

> - Code lớp cha gọi method virtual của **chính nó** (`add` trong `addAll`) → chạy bản override của lớp con.
> - `this` trong method lớp cha là tham số ẩn **khai báo kiểu lớp cha**; giá trị vẫn là object lớp con.
> - Lớp con đúng hay sai phụ thuộc vào chi tiết **bên trong** lớp cha ("`addAll` có gọi `add` không") → lớp cha đổi bên trong, lớp con vỡ âm thầm = **fragile base class**.
> - Java dễ dính hơn: mọi instance method mặc định virtual → mọi lời gọi `this.m()` trong lớp cha đều là chỗ lớp con chen vào được.
> - Lớp cha thêm method mới → lớp con có ngay method đó mà chưa override → invariant của lớp con bị lách.
> - Composition: giữ object lớp cha bên trong, tự làm phần của mình rồi chuyển lời gọi → 2 object riêng → code của mình chỉ chạy khi chính mình gọi.
> - Giá của composition: viết method chuyển tiếp; không còn "là" lớp cha → dùng chung interface.
> - Đây chính là ví dụ `InstrumentedHashSet` của Bloch (*Effective Java* Item 18); cách sửa của Bloch: forwarding class + wrapper (Decorator).

## 1. Ví dụ

```java
import java.util.*;

class Lab {
    public static void main(String[] args) {
        CountingBag bag = new CountingBag();
        bag.addAll(List.of("a", "b", "c"));
        System.out.println(bag.getAddCount());   // (a)
    }
}

class Bag {                                   // thư viện bên khác, bản 1.0
    private final List<String> items = new ArrayList<>();
    public void add(String x) { items.add(x); }
    public void addAll(Collection<String> xs) {
        for (String x : xs) {
            add(x);                           // addAll gọi lại add
        }
    }
}

class CountingBag extends Bag {               // đếm số phần tử đã thêm
    private int addCount;
    @Override public void add(String x) { addCount++; super.add(x); }
    @Override public void addAll(Collection<String> xs) { addCount += xs.size(); super.addAll(xs); }
    public int getAddCount() { return addCount; }
}
```

| Câu hỏi | Đáp |
| --- | --- |
| 1. (a) in gì? | `6`: `addAll` của `CountingBag` cộng 3, rồi `Bag.addAll` gọi `add` → chạy `CountingBag.add` thêm 3 lần |
| 2. `bag` khai báo kiểu gì? `this` trong `Bag.addAll` khai báo kiểu gì? | `bag`: `CountingBag`<br>`this` trong `Bag.addAll`: `Bag` — biến khác, cùng object (mục 2) |
| 3. Bỏ override `addAll`, thư viện bản 1.1 đổi `addAll` thành `items.addAll(xs)`: (a) in gì? | `0`: `Bag.addAll` không gọi `add` nữa → `CountingBag.add` không chạy (mục 3) |
| 4. Viết lại bằng composition? | Giữ một `Bag` bên trong, tự đếm rồi chuyển lời gọi (mục 4) |
## 2. `this` trong method lớp cha

- Instance method viết trong `Bag` = method có tham số ẩn đầu tiên **kiểu `Bag`**.
- Java còn cho viết rõ tham số đó ra (receiver parameter, Java 8 — vốn để gắn annotation); hai cách viết dưới đây là cùng một method (chỉ viết một trong hai):

```java
// Viết trong class Bag:
public void addAll(Collection<String> xs) { for (String x : xs) add(x); }

// Cùng method, viết rõ tham số this (cú pháp Java hợp lệ):
public void addAll(Bag this, Collection<String> xs) { for (String x : xs) this.add(x); }
```

- `super.addAll(xs)` trong `CountingBag` → gọi **thẳng** `Bag.addAll`, không qua vtable (C.1), truyền chính object `CountingBag` làm `this`.
  - Tham số `this` của `Bag.addAll` kiểu `Bag` → copy reference object `CountingBag` vào tham số kiểu `Bag` (upcast ngầm định, C.6).
- Kiểu tham số do **chữ ký method** quy định, không do thứ truyền vào — như truyền `Dog` vào `void feed(Animal a)`.
- `Bag.addAll` compile **một lần** trong thư viện, trước khi có `CountingBag` → `this` không thể khai báo `CountingBag`.
- `this.add(x)`:
  - compile: `this` kiểu `Bag`, `add` là method virtual (mọi instance method Java mặc định virtual) → chỗ gọi ghi "gọi `Bag.add`";
  - runtime: `this` trỏ object `CountingBag` → ô vtable `add` của `CountingBag` trỏ `CountingBag.add` → đếm thêm.
- 3 biến cùng trỏ 1 object khi chạy (a): `bag` (`CountingBag`), `this` trong `CountingBag.addAll` (`CountingBag`), `this` trong `Bag.addAll` (`Bag`).
- Cùng cơ chế C.5: code lớp cha gọi virtual trên `this` → rơi vào code lớp con.

## 3. Fragile base class

- Sửa (a) bằng cách bỏ override `addAll`, chỉ giữ override `add` → ra `3`.
- Thư viện bản 1.1 tối ưu: `addAll` → `items.addAll(xs)`, không gọi `add` → `CountingBag.add` không chạy → `getAddCount()` = `0`.
- ⭐ Kết quả đúng phụ thuộc vào chi tiết **bên trong** `Bag` ("`addAll` gọi lại `add`"):
  - không nằm trong contract công khai → thư viện đổi là hợp lệ;
  - lớp con vỡ **âm thầm**: không lỗi compile, không lỗi lúc chạy, chỉ sai số.
- = **fragile base class**: lớp cha đổi bên trong trông vô hại, lớp con vẫn vỡ.
- Lỗi (a) và (b) cùng gốc: lớp con phụ thuộc vào cách lớp cha **tự gọi các method virtual của chính nó** (self-use).
- JDK thật: `HashSet.addAll` kế thừa từ `AbstractCollection.addAll`, vốn lặp và gọi `add` cho từng phần tử.
  - Bloch đếm bằng `InstrumentedHashSet extends HashSet` (override `add` + `addAll`) → thêm 3 phần tử ra `6`, đúng như (a).
  - Chuyện `addAll` gọi `add` chỉ là implementation detail của `AbstractCollection`, không phải contract của `Set` → bản JDK khác đổi được.
- Bloch (Item 19): lớp cho phép kế thừa phải ghi rõ self-use trong Javadoc (thẻ `@implSpec`, hiện thành "Implementation Requirements"), không thì khoá bằng `final`.
- Java dễ dính hơn C#: mọi instance method mặc định virtual (C.2) → lớp cha nào không `final` cũng đầy chỗ cho lớp con chen vào.
  - C#: method mặc định không virtual → lời gọi nội bộ phần lớn không override được.

### Lớp cha thêm method mới

- Ví dụ 10/12: `UpperList extends TextList` override `add` để viết HOA; thư viện 1.2 thêm `addFirst` → `UpperList` chưa override → `addFirst("z")` lưu `z` thường (cùng bản 1.2 bỏ vòng lặp trong `addAll` → `[z, A, b, c]`).
- ⭐ Lớp con kế thừa mọi method public của lớp cha, cả method chưa có lúc viết lớp con → invariant của lớp con bị lách, không cần `this`.
- JDK thật (Bloch Item 18): `Hashtable` / `Vector` vào Collections Framework (Java 1.2) có thêm method mới → phải vá lỗ bảo mật.

### Self-use chỉ tính overridable method

- `this` đọc field, gọi method `private` / `static` / `final` → gọi thẳng code lớp cha, lớp con không chen vào được.
- Bloch Item 19: class cho kế thừa thì chuyển thân method sang private helper, nội bộ gọi helper → hết self-use.

## 4. Composition

```java
import java.util.*;

class Lab {
    public static void main(String[] args) {
        CountingBag bag = new CountingBag();
        bag.addAll(List.of("a", "b", "c"));
        System.out.println(bag.getAddCount());   // 3
    }
}

class CountingBag {                           // không kế thừa Bag
    private final Bag inner = new Bag();      // giữ một Bag bên trong
    private int addCount;
    public void add(String x) { addCount++; inner.add(x); }
    public void addAll(Collection<String> xs) { addCount += xs.size(); inner.addAll(xs); }
    public int getAddCount() { return addCount; }
}

class Bag {
    private final List<String> items = new ArrayList<>();
    public void add(String x) { items.add(x); }
    public void addAll(Collection<String> xs) { for (String x : xs) add(x); }
}
```

- Tránh lỗi (a): `inner` là object **`Bag` thật**, riêng với `CountingBag` → `add(x)` trong `Bag.addAll` chạy với `this` = `inner` → ô vtable `add` của `Bag` → `Bag.add`, không quay về code đếm.
- Tránh lỗi (b): việc đếm nằm trong code của mình, chạy **trước khi** chuyển lời gọi → `Bag` bên trong làm thế nào (1.0 hay 1.1) cũng không ảnh hưởng `addCount`.
- Tránh lỗi method mới (mục 3): class bọc ngoài chỉ có những method mình viết → `Bag` thêm `addFirst` thì bên ngoài vẫn không gọi được qua `CountingBag`, tới khi mình tự viết method chuyển tiếp (lúc đó tự đếm / tự viết HOA).
- ⭐ Cơ chế:
  - kế thừa: code lớp cha và lớp con chạy trên **cùng một object** → lời gọi virtual từ code cha rơi vào code con;
  - composition: **2 object riêng** → code của mình chỉ chạy khi chính mình gọi.
- Giá:
  - tự viết method chuyển tiếp cho mỗi method muốn cho bên ngoài dùng;
  - `CountingBag` không còn "là" `Bag` → không truyền vào chỗ cần `Bag` → cho cả hai cùng cài một interface, bên dùng chỉ cầm interface (như `Exporter` ở [[D.1_Interface_va_abstract_class]] mục 3).

### Cách của Bloch: forwarding class + wrapper

- Bloch (Item 18) tách 2 lớp:
  - `ForwardingSet<E> implements Set<E>`: giữ một `Set<E>` bên trong, mỗi method chỉ chuyển lời gọi sang nó — viết một lần, dùng lại;
  - `InstrumentedSet<E> extends ForwardingSet<E>`: override `add` / `addAll` để đếm rồi gọi `super`.
- Kế thừa `ForwardingSet` an toàn vì nó **không tự gọi** method của chính nó (không self-use): `addAll` chuyển thẳng sang `Set` bên trong, không gọi `this.add`.
- `InstrumentedSet` nhận `Set` qua constructor → bọc được mọi `Set` (`new InstrumentedSet<>(new TreeSet<>())`) = wrapper class.
- Class bọc ngoài cùng cài interface với object bên trong, thêm behavior rồi chuyển lời gọi = mẫu **Decorator** (GoF).
  - JDK: `new BufferedInputStream(new FileInputStream("a.txt"))` (`FilterInputStream` bọc stream khác), `Collections.unmodifiableList(list)`.
- Nguồn gốc:
  - GoF (1994): "Favor object composition over class inheritance";
  - Joshua Bloch, *Effective Java* Item 18 "Favor composition over inheritance": đúng ví dụ này (`InstrumentedHashSet` đếm phần tử thêm vào `HashSet`).
- Cũng là đường "simulated multiple inheritance" cho `Invoice` ở [[D.1_Interface_va_abstract_class]] mục 3: giữ object riêng, chuyển lời gọi.
