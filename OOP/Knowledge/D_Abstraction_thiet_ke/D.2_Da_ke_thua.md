# D.2 Đa kế thừa

Liên quan: [[oop_learning_plan]] · Trước: [[D.1_Interface_va_abstract_class]] · Sau: [[D.3_Composition_over_inheritance]] · Nền: [[D.1.1_Interface]] (interface không có field, itable, "class wins"), [[C.1_Static_dispatch_va_dynamic_dispatch]] (chỉ số vtable giữ nguyên ở lớp con)

> - Java chỉ cho `extends` **một** class: chuỗi kế thừa một đường → offset mỗi field và chỉ số vtable mỗi method cố định.
> - Hai lớp cha thì field chung của lớp ông thành 2 ô hay 1 ô đều có vấn đề; hai lớp cha cùng override một method → một ô vtable, hai code.
> - Không có luật "đứng trước thì thắng": thứ tự trong danh sách kế thừa không quyết định gì.
> - Interface `implements` nhiều được: không có field, gọi qua itable chứ không qua chỉ số vtable cố định.
> - Java 8: đa kế thừa **behavior** (default method) được, đa kế thừa **state** (field) vẫn cấm.
> - Luật chọn default: class thắng → interface **cụ thể nhất** thắng → còn mơ hồ thì lỗi compile, class phải override (dùng lại bản muốn bằng `IA.super.hello()`).
> - Java gộp method theo **chữ ký** → hai interface **không liên quan** cùng có default `move()` cũng lỗi (C#: 2 method riêng, không lỗi).
> - Java **không có** explicit interface implementation → một chữ ký chỉ có một bản trong class; cần 2 behavior → composition (`asWalker()` / `asSwimmer()`).

## 1. Ví dụ

(a) Giả định Java cho kế thừa 2 class — thực tế lỗi cú pháp:

```java
class A { int x; void hello() { } }
class B extends A { @Override void hello() { System.out.println("B"); } }
class C extends A { @Override void hello() { System.out.println("C"); } }
class D extends B, C { }   // ❌ error: '{' expected
```

(b) Interface được kế thừa nhiều:

```java
class Lab {
    public static void main(String[] args) {
        IBase x = new D();
        x.hello();
    }
}

interface IBase { default void hello() { System.out.println("Base"); } }

interface IA extends IBase { @Override default void hello() { System.out.println("A"); } }   // IA override default của IBase

interface IB extends IBase { @Override default void hello() { System.out.println("B"); } }   // IB cũng override

class D implements IA, IB { }   // ❌ lỗi compile
```

| Câu hỏi | Đáp |
| --- | --- |
| 1. (a) Object `D` có mấy ô `x`? | 2 ô → `d.x` là của nhánh `B` hay `C`?<br>1 ô (C++ *virtual inheritance*) → offset của `x` không còn cố định<br>Cách nào cũng có vấn đề |
| 2. (a) `d.hello()` chạy bản nào? | Không có luật "ai trước thắng": `B`, `C` cùng override **một** ô vtable → mơ hồ<br>C++ báo lỗi, bắt `D` tự override |
| 3. (a) Vì sao Java cấm hẳn? | Chuỗi một đường → offset field, chỉ số vtable cố định → code compile một lần chạy đúng cho mọi lớp con (mục 2) |
| 4. (b) Compile được không? | ❌ `error: types IA and IB are incompatible;`<br>kèm dòng `class D inherits unrelated defaults for hello() from types IA and IB`<br>Không bản nào cụ thể hơn (mục 3); thứ tự `implements IA, IB` không quyết định gì |
| 5. (b) Sửa thế nào? | `D` tự override `public void hello()` → class thắng ([[D.1.1_Interface]] mục 6)<br>Muốn dùng lại bản của `IA`: trong đó gọi `IA.super.hello();` |

### Câu 2: `Robot`

```java
class Lab {
    public static void main(String[] args) {
        Robot r = new Robot();
        ((IWalker) r).move();    // (1)
        ((ISwimmer) r).move();   // (2)
        r.move();                // (3)
    }
}

interface IWalker  { default void move() { System.out.println("Walk"); } }

interface ISwimmer { default void move() { System.out.println("Swim"); } }

class Robot implements IWalker, ISwimmer { }
```

| Câu hỏi | Đáp |
| --- | --- |
| 6. (a) Compile được không? | ❌ `error: types IWalker and ISwimmer are incompatible;`<br>kèm dòng `class Robot inherits unrelated defaults for move() from types IWalker and ISwimmer`<br>Java gộp theo chữ ký: `Robot` chỉ có **một** `move()`, nhận 2 bản default (mục 4)<br>C#: 2 method khác nhau, compile được |
| 7. (b) `Robot` thêm `@Override public void move() { System.out.println("Robot"); }`? | Compile được; (1), (2), (3) đều in `Robot`<br>Một method `public` override cả hai default |
| 8. (c) Muốn qua `IWalker` in `Robot đi`, qua `ISwimmer` in `Robot bơi`? | Không làm được trên cùng một class: Java không có explicit interface implementation<br>Cách thay: composition, `r.asWalker().move()` / `r.asSwimmer().move()` (mục 5) |
| 9. Trong `Robot.move()` muốn chạy lại code default của `IWalker`? | `IWalker.super.move();` — chỉ gọi được với interface mà class cài **trực tiếp** |

## 2. Vì sao Java chỉ cho kế thừa một class

- Mọi cơ chế đã học dựa trên chuỗi kế thừa **một đường**:
  - offset field: field của cha giữ nguyên offset ở mọi lớp con, field của con xếp thêm vào → mỗi field một offset cố định ([[D.1.1_Interface]] mục 3);
  - chỉ số vtable: lớp con chép vtable của cha, giữ nguyên chỉ số (C.1) → mỗi method virtual một chỉ số vtable cố định.
- Nhờ vậy code của `B` compile **một lần** (và chỉ số vtable JVM resolve một lần) vẫn chạy đúng trên object của mọi lớp con viết sau.
- Hai lớp cha phá cả hai:
  - **Field:** code `B` giả định `x` ở offset cố định rồi tới field của `B`; code `C` cũng giả định `x` ở đó rồi tới field của `C` → trong object `D`, phần `B` và phần `C` không thể cùng nằm ở một chỗ → code của một bên đọc sai offset.
  - **Field của lớp ông:** 2 ô → `d.x` mơ hồ, hai nhánh cập nhật hai ô khác nhau; 1 ô → offset không cố định, mỗi lần truy cập phải tính lại.
  - **Ô vtable bị override:** `B`, `C` cùng override ô `hello` của `A` → vtable của `D` có một ô mà hai code muốn ghi vào.
  - **Ô vtable mới:** `B` thêm method mới ở chỉ số 5, `C` cũng thêm method khác ở chỉ số 5 → gọi qua biến `B` hiểu ô 5 là `B.foo`, qua biến `C` hiểu là `C.bar` → một vtable không đáp ứng được cả hai.
- C++ cho đa kế thừa nhưng trả giá: nhiều con trỏ bảng method trong một object, chỉnh `this` khi ép kiểu, *virtual inheritance* cho lớp ông dùng chung.
- Java (và C#) chọn đơn giản: một class cha + nhiều interface.
  - Java 8 thêm default method → đa kế thừa **behavior**; interface vẫn không có field instance → không có đa kế thừa **state**, nên vấn đề field ở trên không xuất hiện.
- ⚠️ Không có luật "đứng trước thì thắng" cho class cũng như interface.

## 3. Diamond với interface: bản cài cụ thể nhất

- Interface kế thừa nhiều được vì:
  - không có field → không có câu hỏi "mấy ô `x`";
  - gọi qua interface đi bằng **itable**, không dựa vào chỉ số vtable cố định ([[D.1.1_Interface]] mục 4).
- Chỉ còn câu hỏi **chạy code nào** → 3 luật theo thứ tự:
  1. **Class thắng**: class (hoặc lớp cha của nó) có method cùng chữ ký → dùng bản đó ([[D.1.1_Interface]] mục 6).
  2. **Interface cụ thể nhất thắng**: `IA extends IB`, cả hai có default `hello()` → bản của `IA` cụ thể hơn → in `A`.
  3. Còn **≥ 2** default không bên nào cụ thể hơn → lỗi compile, class phải tự override.
- Ví dụ (b): `IA`, `IB` anh em, cùng override `IBase.hello` → luật 3 → `error: types IA and IB are incompatible;` + `class D inherits unrelated defaults for hello() from types IA and IB`.
  - `D` chỉ cài `IA` → in `A`.
- Sửa: `D` tự override `public void hello()` → luật 1; trong đó chọn bản muốn dùng:

```java
class D implements IA, IB {
    @Override public void hello() {
        IA.super.hello();   // chạy default của IA → in A
    }
}
```

- `X.super.m()` chỉ dùng được với interface mà class (hoặc interface) đang viết **cài / kế thừa trực tiếp**.
- Biến thể lúc chạy: app build khi chỉ `IA` có default riêng; thư viện chứa `IB` lên bản mới thêm default riêng, chỉ thay `.jar` (như C.3) → không lỗi lúc nạp, lỗi lúc **gọi** `hello()`: `IncompatibleClassChangeError`.
  - HotSpot: lúc nạp `D` thấy 2 default tranh nhau → đặt vào ô `hello` một method thay thế chỉ để ném lỗi đó ("Conflicting default methods").

## 4. Hai interface không liên quan trùng method

- ⭐ Java gộp method theo **chữ ký** (tên + kiểu tham số), không theo interface khai báo nó.
  - `IWalker.move()` và `ISwimmer.move()` cùng chữ ký → trong `Robot` chỉ có **một** method `move()`.
  - Method đó nhận 2 bản default, không bên nào cụ thể hơn → luật 3 mục 3 → lỗi compile, **không cần** interface chung như diamond.
  - C#: CLR nhận diện method interface theo cặp (interface, method) → 2 method khác nhau, compile được.
- Lúc chạy JVM cũng nhận diện method bằng tên + descriptor → itable của `Robot` có ô (`IWalker`, `move`) và (`ISwimmer`, `move`) nhưng chỉ chọn được **một** `Method*` cho chữ ký đó.
- Hai bên đều là method trừu tượng (không thân) → không tranh code → không lỗi; một `public void move()` cài cho cả hai.
  - Một default + một abstract cùng chữ ký → vẫn lỗi, class phải override.
- Sửa: `Robot` override `move()` → cả hai ô itable cùng trỏ `Robot.move`:

```java
class Robot implements IWalker, ISwimmer {
    @Override public void move() {
        IWalker.super.move();    // Walk
        ISwimmer.super.move();   // Swim
    }
}
```

- Với bản trên, (1), (2), (3) cùng chạy `Robot.move` → mỗi lời gọi in `Walk` rồi `Swim`.
- Giá: 2 vai dùng chung 1 code → cần khác nhau thì dùng mục 5.

## 5. Java không có explicit interface implementation

- C# viết được bản riêng cho từng interface (`void IWalker.Move()`), Java thì không: một chữ ký trong class chỉ có **một** bản.
  - Qua `IWalker` in `Robot đi`, qua `ISwimmer` in `Robot bơi` trên **cùng một object** → không làm được.
- Cách thay 1: override một `move()`, tự chọn bên trong (`IWalker.super.move()`, mục 4) → vẫn một behavior cho mọi vai.
- ⭐ Cách thay 2: composition — `Robot` không cài cả hai, mà trả **object riêng** cho từng vai:

```java
class Lab {
    public static void main(String[] args) {
        Robot r = new Robot();
        r.asWalker().move();    // Robot đi
        r.asSwimmer().move();   // Robot bơi
    }
}

interface IWalker  { default void move() { System.out.println("Walk"); } }

interface ISwimmer { default void move() { System.out.println("Swim"); } }

class Robot {                                // không cài IWalker / ISwimmer
    IWalker asWalker() {
        return new IWalker() {               // anonymous class: object riêng cho vai IWalker
            @Override public void move() { System.out.println("Robot đi"); }
        };
    }
    ISwimmer asSwimmer() {
        return new ISwimmer() {
            @Override public void move() { System.out.println("Robot bơi"); }
        };
    }
}
```

- Mỗi vai một object → mỗi object một `move()` riêng → không còn tranh chữ ký.
- Giá: `Robot` không còn "là" `IWalker` → không truyền thẳng `r` vào chỗ cần `IWalker`, phải truyền `r.asWalker()`.
- JDK dùng đúng cách này: `HashMap` không cài `Set`, nhưng `keySet()` trả một `Set` (view) → mỗi vai một object.
- Java không ẩn được method interface khỏi phần `public` của class: cài interface là mọi method của nó thành `public` trên class (C# dùng explicit implementation để ẩn).
- Diamond ở mục 3: sửa bằng override + `IA.super.hello()`, không có cách viết bản riêng cho `IBase.hello`.
