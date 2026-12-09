# A.5.1 Bytecode: generic và type erasure

Liên quan: [[oop_learning_plan]] · Tách từ: [[A.5_Boxing_va_generics]] · Nền: [[0.0.1_Doc_bytecode_may_stack]] · [[A.4.1_Bytecode_boxing_unboxing]] (`Integer.valueOf`, `intValue`)

> - Chữ ký generic bị xoá: `T` → `Object`, `T extends Comparable<T>` → `Comparable` (bound đầu tiên).
>   - Descriptor của `bigger` là `(Ljava/lang/Comparable;Ljava/lang/Comparable;)Z` — không còn chữ `Integer` nào.
> - Chỗ gọi box từng đối số `int` bằng `invokestatic Integer.valueOf`, giống hệt khi gọi method không generic.
> - Bên trong, `a.compareTo(b)` là `invokeinterface Comparable.compareTo:(Ljava/lang/Object;)I` → vào **bridge method** của `Integer`.
> - Ở chỗ lấy giá trị generic ra, javac chèn **`checkcast`** về kiểu khai báo — object sai kiểu nổ `ClassCastException` tại đây.
> - Thông tin generic chỉ còn trong attribute **`Signature`** — cho javac và reflection đọc, JVM không dùng khi chạy.

```java
import java.util.*;

class Lab {
    void main() {
        bigger(5, 3);                       // (1)
        biggerObj(5, 3);                    // (2)

        List<Integer> list = new ArrayList<>();
        list.add(5);                        // (3)
        int x = list.get(0);                // (4)
    }

    static <T extends Comparable<T>> boolean bigger(T a, T b) { return a.compareTo(b) > 0; }

    static boolean biggerObj(Comparable<Integer> a, Integer b) { return a.compareTo(b) > 0; }
}
```

## 1. Chỗ gọi
(1) `bigger(5, 3)`:

| Lệnh | Stack sau lệnh | Ghi chú |
| --- | --- | --- |
| `iconst_5` | `[5]` | |
| `invokestatic Integer.valueOf:(I)Ljava/lang/Integer;` | `[hộp5]` | box — javac suy ra `T = Integer` |
| `iconst_3` | `[hộp5, 3]` | |
| `invokestatic Integer.valueOf:(I)Ljava/lang/Integer;` | `[hộp5, hộp3]` | |
| `invokestatic bigger:(Ljava/lang/Comparable;Ljava/lang/Comparable;)Z` | `[1]` | descriptor đã xoá: `T` → `Comparable`<br>`boolean` nằm trên stack dạng `int` (`1` = true) |
| `pop` | `[]` | kết quả không dùng |

(2) `biggerObj(5, 3)`:

| Lệnh | Stack sau lệnh | Ghi chú |
| --- | --- | --- |
| `iconst_5` | `[5]` | |
| `invokestatic Integer.valueOf:(I)Ljava/lang/Integer;` | `[hộp5]` | tham số kiểu `Comparable<Integer>` → cần object |
| `iconst_3` | `[hộp5, 3]` | |
| `invokestatic Integer.valueOf:(I)Ljava/lang/Integer;` | `[hộp5, hộp3]` | tham số kiểu `Integer` |
| `invokestatic biggerObj:(Ljava/lang/Comparable;Ljava/lang/Integer;)Z` | `[1]` | |
| `pop` | `[]` | |

- ⭐ (1) và (2) chỉ khác nhau ở **descriptor** — trong lệnh không có `<Integer>` nào (C#: IL ghi rõ `Bigger<int32>`).
- `main` là instance method của `Lab`, nhưng `bigger` là `static` → `invokestatic`, không cần đẩy `this`.

## 2. Bên trong `bigger`
Erasure đổi kiểu thế nào:

| Khai báo | Sau erasure |
| --- | --- |
| `<T>` | `Object` |
| `<T extends Comparable<T>>` | `Comparable` |
| `<T extends Number & Comparable<T>>` | `Number` — bound **đầu tiên** |
| `List<String>` | `List` |

`return a.compareTo(b) > 0;` với `a` = hộp `5`, `b` = hộp `3`:

| Lệnh | Stack sau lệnh | Ghi chú |
| --- | --- | --- |
| `aload_0` | `[hộp5]` | method `static` → `a` ở local 0, `b` ở local 1 |
| `aload_1` | `[hộp5, hộp3]` | |
| `invokeinterface Comparable.compareTo:(Ljava/lang/Object;)I` | `[1]` | `compareTo(T)` đã xoá thành `compareTo(Object)`<br>Tìm method qua **itable** của object thật (`Integer`) |
| `ifle L1` | `[]` | `1 <= 0`? không → đi tiếp |
| `iconst_1` | `[1]` | |
| `goto L2` | `[1]` | |
| `L1: iconst_0` | | không chạy tới |
| `L2: ireturn` | | trả `1` (true) |

`Integer` chỉ viết `compareTo(Integer)`, nhưng lời gọi qua `Comparable` tìm `compareTo(Object)` → javac tự sinh trong `Integer` một **bridge method** (cờ `ACC_BRIDGE`, `ACC_SYNTHETIC`):

| Lệnh | Stack sau lệnh | Ghi chú |
| --- | --- | --- |
| `aload_0` | `[hộp5]` | `this` |
| `aload_1` | `[hộp5, hộp3]` | tham số kiểu tĩnh `Object` |
| `checkcast java/lang/Integer` | `[hộp5, hộp3]` | ép về `Integer` — sai kiểu → `ClassCastException` |
| `invokevirtual Integer.compareTo:(Ljava/lang/Integer;)I` | `[1]` | method thật: so 2 field `value` (`Integer.compare(int, int)`) |
| `ireturn` | | |

- Đường đi: `invokeinterface` → itable của `Integer` → bridge `compareTo(Object)` → `checkcast` → `compareTo(Integer)` → đọc field `value` của 2 hộp.
- C#: `constrained.` + JIT sinh bản riêng cho `int` → gọi thẳng `Int32.CompareTo(int)` trên địa chỉ biến, không có hộp nào.
- `biggerObj`: `a.compareTo(b)` cũng là `invokeinterface Comparable.compareTo:(Ljava/lang/Object;)I` — giống hệt `bigger`.

## 3. `checkcast` ở chỗ lấy ra
`List<Integer> list = new ArrayList<>();` — local 0 = `this` (`main` là instance method), local 1 = `list`:

| Lệnh | Stack sau lệnh | Ghi chú |
| --- | --- | --- |
| `new java/util/ArrayList` | `[ref]` | cấp object — không có `Integer` nào: object chỉ biết mình là `ArrayList` |
| `dup` | `[ref, ref]` | |
| `invokespecial ArrayList."<init>":()V` | `[ref]` | constructor |
| `astore_1` | `[]` | `list` = ref |

(3) `list.add(5)`:

| Lệnh | Stack sau lệnh | Ghi chú |
| --- | --- | --- |
| `aload_1` | `[list]` | |
| `iconst_5` | `[list, 5]` | |
| `invokestatic Integer.valueOf:(I)Ljava/lang/Integer;` | `[list, hộp5]` | box |
| `invokeinterface List.add:(Ljava/lang/Object;)Z` | `[1]` | `add(E)` đã xoá thành `add(Object)` — nhận mọi object, không kiểm tra kiểu |
| `pop` | `[]` | bỏ kết quả `boolean` |

(4) `int x = list.get(0);`:

| Lệnh | Stack sau lệnh | Ghi chú |
| --- | --- | --- |
| `aload_1` | `[list]` | |
| `iconst_0` | `[list, 0]` | |
| `invokeinterface List.get:(I)Ljava/lang/Object;` | `[hộp5]` | `get` trả kiểu `Object` |
| `checkcast java/lang/Integer` | `[hộp5]` | **javac chèn**: kiểm object thật là `Integer`, không đổi stack; sai → `ClassCastException` |
| `invokevirtual Integer.intValue:()I` | `[5]` | unbox |
| `istore_2` | `[]` | `x = 5` |

- `checkcast` chỉ kiểm tra, không tạo object mới.
- ⭐ Kiểm tra kiểu của generic nằm ở **bên dùng** (chỗ lấy ra), không ở chỗ thêm vào → nhét sai kiểu qua raw type thì lỗi nổ muộn (heap pollution — [[A.5_Boxing_va_generics#4. Hệ quả của erasure]]).
- javac chỉ chèn khi cần: `Object o = list.get(0);` không có `checkcast`.
- Bên trong `ArrayList.get` không có `checkcast`: `(E) elementData[index]` sau erasure là ép về `Object` → bỏ.

## 4. Attribute `Signature`
```
// javap -v Lab.class (rút gọn)
static <T extends java.lang.Comparable<T>> boolean bigger(T, T);
  descriptor: (Ljava/lang/Comparable;Ljava/lang/Comparable;)Z
  ...
  Signature: #…    // <T::Ljava/lang/Comparable<TT;>;>(TT;TT;)Z
```

| Phần | Ghi gì | Ai dùng |
| --- | --- | --- |
| descriptor | chữ ký **đã xoá** | JVM: resolve, link, chọn method khi chạy |
| attribute `Signature` | chữ ký **generic đầy đủ** | javac (compile code khác dùng class này)<br>reflection (`getGenericReturnType`, `getGenericSuperclass`…) |

- Có `Signature`: class / interface generic, method / field có kiểu generic.
- Không có: **object** lúc chạy (bước `new` ở mục 3 không ghi kiểu phần tử).
- Đọc cú pháp:
  - `<T::Ljava/lang/Comparable<TT;>;>` = tham số kiểu `T`, bound là interface `Comparable<T>` (hai dấu `:` vì không có bound class).
  - `TT;` = biến kiểu `T`.
- Mẹo "super type token" (Jackson `TypeReference`, Gson `TypeToken`): `new TypeReference<List<String>>() {}` tạo lớp con ẩn danh → `List<String>` nằm trong `Signature` của lớp cha → đọc được bằng `getGenericSuperclass()`.
