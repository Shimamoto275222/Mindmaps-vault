# A.5 Boxing và generics

Liên quan: [[oop_learning_plan]] · Trước: [[A.4_Boxing_unboxing]] · Sau: [[A.6_Struct_mutable]] · IL: [[A.5.1_IL_generic_constrained]]

```csharp
static bool Bigger<T>(T a, T b) where T : IComparable<T> => a.CompareTo(b) > 0;
static bool BiggerObj(IComparable a, object b)           => a.CompareTo(b) > 0;

Bigger(5, 3);       // (1) không box
BiggerObj(5, 3);    // (2) box 2 lần

Console.WriteLine(typeof(List<int>) == typeof(List<string>));   // (3) False
```
```java
// Java
System.out.println(new ArrayList<Integer>().getClass()
                == new ArrayList<String>().getClass());          // (4) true
```

| Câu hỏi | Đáp |
| --- | --- |
| 1. (1), (2) box mấy lần? | (1) **0** — compiler suy ra `T = int`<br>(2) **2** — `a` kiểu interface, `b` kiểu `object` |
| 2. (3), (4) in gì? | `False` — C# **reified**: 2 kiểu khác nhau lúc chạy<br>`true` — Java **type erasure**: chỉ còn 1 class `ArrayList` |

## 1. (1) Compiler tự suy ra `T`
- Không viết `<int>` ≠ `T` là `object`: compiler **suy ra `T` từ đối số** (type inference) → `Bigger<int>(5, 3)`.
  - Không suy ra được → lỗi **CS0411**, không bao giờ tự chọn `object`.
- `T = int` → `a`, `b` là `int` thật.
- `a.CompareTo(b)`: JIT biết `T = int` → gọi thẳng `Int32.CompareTo(int)` trên địa chỉ biến, không tạo hộp.
- IL từng lệnh: [[A.5.1_IL_generic_constrained]].

## 2. (2) Implement interface vẫn box
- `Int32` implement `IComparable`, nhưng **biến kiểu interface là reference** → phải trỏ tới object → box `5`.
- `b` kiểu `object` → box `3`.
- ⭐ Tránh boxing bằng **generic có ràng buộc** (`where T : IComparable<T>`), không phải bằng interface.

## 3. (3)(4) Reified (C#) và type erasure (Java)
```
C#: reified                                     Java: type erasure
List<int>    → MethodTable riêng, mảng int[]       ArrayList<Integer> ┐
List<string> → MethodTable riêng, mảng string[]    ArrayList<String>  ┴→ 1 class ArrayList, mảng Object[]
```

|                | C# — **reified** (giữ kiểu tới lúc chạy)                 | Java — **type erasure** (xoá kiểu sau khi compile)        |
| -------------- | -------------------------------------------------------- | --------------------------------------------------------- |
| Lúc chạy       | `List<int>`, `List<string>` là **2 kiểu khác nhau**      | `<Integer>` bị xoá, chỉ còn `ArrayList`                   |
| Bên trong      | `List<int>` chứa `int[]` thật                            | luôn `Object[]`                                           |
| Value type     | `List<int>` được, **không box**                          | không có `List<int>` → `List<Integer>` → **luôn box**     |
| Hệ quả khác    | `typeof(T)`, `new T()`, `is List<int>` dùng được         | không `T.class`, không `new T()`, không `instanceof List<String>` |

- Java box ở đâu: compiler **chèn ngầm**:
  - `list.add(5)` → `list.add(Integer.valueOf(5))`.
  - `int x = list.get(0)` → `((Integer) list.get(0)).intValue()`.
- C# `List<int>`: `T = int` giữ nguyên tới tận mã máy → không có chỗ nào cần hộp.
- JIT sinh **mã riêng cho mỗi value type** (`List<int>`, `List<long>`…).
- Mọi reference type (`List<string>`, `List<Order>`) **dùng chung một bản mã** (reference nào cũng là địa chỉ 8 byte).
  - Nhưng mỗi kiểu vẫn có MethodTable riêng.
- Lịch sử:
  - Java 5 (2004) chọn erasure để **bytecode cũ chạy được, không sửa JVM**.
  - C# 2.0 (2005) **sửa CLR** (runtime 2.0) để runtime hiểu generic → .NET có 2 bộ collection: `System.Collections` (`ArrayList`, cũ) và `System.Collections.Generic` (`List<T>`).
