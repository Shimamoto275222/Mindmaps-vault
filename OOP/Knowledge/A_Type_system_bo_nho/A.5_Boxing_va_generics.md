# A.5 Boxing và generics

Liên quan: [[oop_learning_plan]] · Trước: [[A.4_Boxing_unboxing]] · Sau: [[A.6_Object_mutable_va_aliasing]] · Bytecode: [[A.5.1_Bytecode_generic_erasure]]

> - Generics của Java dùng **type erasure**: javac dùng tham số kiểu để **kiểm tra lúc compile**, rồi **xoá** nó khỏi bytecode.
>   - `T` thành `Object` (hoặc bound đầu tiên); ở chỗ lấy giá trị ra, javac chèn **ép kiểu** ngầm.
>   - Lúc chạy `ArrayList<Integer>` và `ArrayList<String>` là **cùng một class** `ArrayList`.
> - Tham số kiểu chỉ nhận **reference type** → `List<int>` lỗi compile, phải dùng `List<Integer>` → mỗi phần tử số là **một hộp**.
> - Generic **không** tránh được boxing — muốn tránh thì dùng API riêng cho primitive (`int[]`, `IntStream`, `Integer.compare`).
> - Hệ quả của erasure: không `new T()`, không `T.class`, không `instanceof List<String>`, không overload chỉ khác tham số kiểu.
> - Ngược với erasure là **reified** (C#): kiểu generic còn nguyên tới lúc chạy.

```java
import java.util.*;

class Lab {
    public static void main(String[] args) {
        System.out.println(bigger(5, 3));       // (1) box mấy lần?
        System.out.println(biggerObj(5, 3));    // (2) box mấy lần?

        var a = new ArrayList<Integer>();
        var b = new ArrayList<String>();
        System.out.println(a.getClass() == b.getClass());   // (3)

        List<int> c = new ArrayList<>();        // (4) ❌
    }

    static <T extends Comparable<T>> boolean bigger(T a, T b) { return a.compareTo(b) > 0; }

    static boolean biggerObj(Comparable<Integer> a, Integer b) { return a.compareTo(b) > 0; }
}
```
```java
// Vòng 2: hệ quả của erasure

import java.util.*;

class Lab {
    public static void main(String[] args) {
        Object o = new ArrayList<String>();
        System.out.println(o instanceof List<String>);   // (5)
        System.out.println(o instanceof List<?>);        // (6)
    }
}

class Box<T> {
    T make()        { return new T(); }              // (7)
    Class<T> type() { return T.class; }              // (8)
    T[] array()     { return new T[10]; }            // (9)
}

class Printer {
    void print(List<String> xs)  { }
    void print(List<Integer> xs) { }                 // (10)
}
```

| Câu hỏi | Đáp |
| --- | --- |
| 1. (1), (2) box mấy lần? | (1) **2** — javac suy ra `T = Integer` (tham số kiểu phải là reference) → box `5`, `3` trước khi gọi<br>(2) **2** — tham số kiểu `Comparable<Integer>` / `Integer`<br>⭐ Generic không bớt được lần box nào |
| 2. (3) in gì? (4) compile không? | `true` — **type erasure**: `<Integer>`, `<String>` bị xoá, lúc chạy chỉ còn 1 class `ArrayList`<br>(4) ❌ `error: unexpected type` (`required: reference`, `found: int`) |
| 3. Vòng 2: dòng nào lỗi compile? | (5), (7), (8), (9), (10) ❌ — lúc chạy không còn `T` / `<String>` để kiểm tra hay tạo object<br>(6) ✅ in `true` — `List<?>` không hỏi gì về tham số kiểu |

## 1. (1) Compiler tự suy ra `T`
- Không viết `<Integer>` không có nghĩa là `T` không có kiểu: javac **suy ra `T` từ đối số** (type inference) → `Lab.<Integer>bigger(5, 3)`.
- Tham số kiểu chỉ nhận **reference type** → `5` là `int` nên javac chọn `T = Integer` và **box** `5`, `3` (`Integer.valueOf`) **trước khi gọi**.
  - `5`, `3` nằm trong cache `Integer` (-128..127) → `valueOf` trả hộp có sẵn, không cấp phát mới (A.4); số ngoài khoảng đó mỗi lần box là một hộp mới.
- Không có gì để suy ra (vd `var xs = new ArrayList<>();`) → javac chọn `Object` (`ArrayList<Object>`), không báo lỗi.
- Bên trong `bigger`, sau erasure `T` là `Comparable` → `a.compareTo(b)` là lời gọi **qua interface** trên object `Integer` đã box, rồi `Integer` đọc số `int` bên trong ra để so.
- ⭐ Chỉ có **một** bản bytecode `bigger` cho mọi `T`, đối số luôn là reference → không có tối ưu kiểu `constrained.` của C# (C#: JIT sinh bản riêng cho `T = int`, 0 box).
- JIT C2 đôi khi inline được và bỏ được hộp nhờ escape analysis — đó là tối ưu may rủi, không phải cam kết của ngôn ngữ.
- Bytecode từng lệnh: [[A.5.1_Bytecode_generic_erasure]].

## 2. (2) Không generic — cũng box 2 lần
- `Comparable<Integer> a` là biến **reference** → `5` phải box thành `Integer` rồi mới gán được vào kiểu interface.
- `Integer b` → box `3`.
- ⭐ (1) và (2) **giống hệt nhau** về boxing: generic Java chỉ thêm kiểm tra kiểu lúc compile, không đổi cách lưu dữ liệu.
- Tránh boxing trong Java = dùng **API viết riêng cho primitive**:
  - `Integer.compare(int, int)`, `Math.max(int, int)`.
  - `int[]` thay `List<Integer>`.
  - `IntStream` (`list.stream().mapToInt(Integer::intValue).sum()`), `Comparator.comparingInt`, `IntFunction`.
- JDK phải nhân bản API cho `int` / `long` / `double` (`IntStream`, `LongStream`, `DoubleStream`…) chính vì erasure không cho viết `Stream<int>`.

## 3. (3)(4) Type erasure — xoá kiểu sau khi compile
- **Erasure** = "xoá": tham số kiểu chỉ sống **lúc compile**.
  - javac dùng `<Integer>` để kiểm tra: `add("a")` vào `List<Integer>` → lỗi compile.
  - Kiểm tra xong, javac **xoá**: `T` → `Object`, `T extends Comparable<T>` → `Comparable`, `List<Integer>` → `List`.
  - Ở chỗ lấy giá trị ra, javac **chèn ép kiểu** về kiểu đã khai báo.
- ⭐ Nhớ theo cặp: **erasure** = kiểu generic **bị xoá** sau compile (Java) ↔ **reified** ("reify" = biến thành vật thật) = kiểu generic **còn thật** lúc chạy.
  - C#: reified — `List<int>`, `List<string>` là 2 kiểu khác nhau lúc chạy, `List<int>` chứa `int[]` thật, không box.

```
Lúc compile (javac kiểm tra)          Sau erasure (bytecode, lúc chạy)
List<Integer> nums;                   List nums;
nums.add(5);                          nums.add(Integer.valueOf(5));
int x = nums.get(0);                  int x = ((Integer) nums.get(0)).intValue();

ArrayList<Integer> ┐
ArrayList<String>  ┴────────────────► 1 class ArrayList, bên trong Object[] elementData
```

- (3) `true`: `getClass()` trả class **lúc chạy** — chỉ còn `ArrayList`.
- (4) `List<int>` → `error: unexpected type` (`required: reference`, `found: int`):
  - Sau erasure phần tử có kiểu `Object` → chỉ chứa được **reference**, primitive không có chỗ.
  - ⇒ Phải dùng `List<Integer>` → **luôn box** (A.4).
  - Mỗi phần tử = 1 object `Integer` + 1 reference trong mảng → tốn gấp nhiều lần `int[]` (A.6.1).
- Vì sao Java chọn erasure: Java 5 (2004) thêm generics mà **không sửa JVM** → bytecode và thư viện cũ (raw `ArrayList`) chạy tiếp, code mới dùng chung class cũ (migration compatibility).
  - C#: 2.0 chọn sửa CLR để runtime hiểu generic → reified.
- Tương lai: Project Valhalla (value class + specialized generics) hướng tới `List<int>` không box — chưa có trong JDK 25.

## 4. Hệ quả của erasure
| Dòng | javac báo | Vì sao | Làm thay bằng |
| --- | --- | --- | --- |
| (5) `o instanceof List<String>` | `error: Object cannot be safely cast to List<String>` | object chỉ biết mình là `ArrayList`, không biết `<String>` | `instanceof List<?>` rồi kiểm từng phần tử |
| (7) `new T()` | `error: unexpected type`<br>`required: class`, `found: type parameter T` | sau erasure `T` là `Object` → không biết tạo class nào | nhận `Supplier<T>` từ người gọi → `factory.get()` |
| (8) `T.class` | `error: cannot select from a type variable` | không có `Class` riêng cho `T` | nhận `Class<T> type` từ người gọi (`new Box<>(String.class)`) |
| (9) `new T[10]` | `error: generic array creation` | mảng phải biết kiểu phần tử lúc chạy (A.6.1), `T` thì không | `(T[]) new Object[10]` (như `ArrayList` dùng `Object[]`) hoặc `Array.newInstance(type, 10)` |
| (10) 2 overload `print` | `error: name clash: print(List<Integer>) and print(List<String>) have the same erasure` | sau erasure cả hai là `print(List)` → trùng chữ ký trong `.class` | đặt tên khác: `printNames`, `printIds` |

- Kiểm tra kiểu của generic nằm ở **chỗ lấy ra**, không ở chỗ thêm vào → nhét sai kiểu qua raw type thì lỗi nổ muộn (**heap pollution**):
  ```java
  List<String> names = new ArrayList<>();
  List raw = names;            // raw type — javac chỉ cảnh báo unchecked
  raw.add(42);                 // lọt: lúc chạy list chỉ là ArrayList chứa Object
  String s = names.get(0);     // ❌ ClassCastException — nổ ở chỗ LẤY RA (ép kiểu javac chèn)
  ```
- Kiểu generic **khai báo** (field, tham số, lớp cha `extends ArrayList<String>`) vẫn đọc được bằng reflection (`getGenericType`, `getGenericSuperclass`) — còn **object** thì không biết `T` của nó.
  - javac giữ thông tin này ở đâu: [[A.5.1_Bytecode_generic_erasure]] mục 4.
