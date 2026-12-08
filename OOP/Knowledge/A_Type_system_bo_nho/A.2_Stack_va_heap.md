# A.2 Stack và heap

Liên quan: [[oop_learning_plan]] · Trước: [[A.1_Value_type_va_reference_type]] · Sau: [[A.3_Truyen_tham_so]] · Nền: [[0.1_Class_va_object]] (bản đồ vùng nhớ)

> - **Stack** chứa biến cục bộ và tham số (kiểu nào cũng được — biến kiểu reference thì chứa địa chỉ).
> - Gọi method → một **frame** đặt lên stack, huỷ ngay khi method return, không cần GC.
> - **Heap** chứa object: tạo khi `new`, GC dọn khi không còn ai trỏ tới.
> - "Value type nằm trên stack" là **sai**: value type nằm ngay trong chỗ chứa nó, và chỗ chứa ở đâu do **thời gian sống** quyết định:
>   - Field của object, phần tử mảng → heap cùng object.
>   - Biến cục bộ bị lambda capture phải sống lâu hơn method → cũng dời lên heap (closure).

```csharp
void Process()
{
    int count = 5;                        // (3)
    PointS p = new PointS();              // (4)
    Order order = new Order();            // (5) biến order, và object Order
    PointS[] points = new PointS[10];     // (6) biến points, và 10 phần tử PointS
    Func<int> getCount = () => count;     // (7) lambda dùng count
}

struct PointS { public int X; public int Y; }

class Order
{
    public int Id;              // (1)
    public PointS Location;     // (2) struct làm field của class
}
```

| Câu hỏi | Đáp |
| --- | --- |
| 1. (1)–(6) nằm ở stack hay heap? | (1) heap · (2) heap, **inline** trong `Order` · (3) stack · (4) stack · (5) biến: stack, object: heap · (6) biến: stack, mảng + **10 phần tử: heap, liền nhau trong mảng** |
| 2. Thêm (7): `count` còn trên stack không? | ❌ Compiler dời `count` thành **field của object closure trên heap** — lambda có thể chạy sau khi `Process` return |
| 3. "Value type luôn nằm trên stack" đúng không? Điều gì quyết định? | ❌ Sai.<br>Quyết định bởi **chỗ chứa** và **thời gian sống** của biến, không phải value hay reference type |

## 1. Stack
- Mỗi thread **1 stack riêng**.
- Mỗi lần gọi method → 1 **frame** (biến cục bộ + tham số) đặt lên đỉnh.
- Method return → frame bị bỏ (chỉ dời con trỏ stack) → biến biến mất ngay, **không cần GC**.

```
┌────────────────┐
│ frame Foo      │ ← đỉnh stack
├────────────────┤
│ frame Process  │   count, p, order, points
├────────────────┤
│ frame Main     │
└────────────────┘
```

|              | Stack                                          | GC heap                              |
| ------------ | ---------------------------------------------- | ------------------------------------ |
| Chứa         | biến cục bộ, tham số của method **đang chạy**  | object                               |
| Cấp phát     | dời con trỏ stack — gần như không tốn gì       | tìm chỗ trong heap + tạo việc cho GC |
| Thu hồi      | **tự động khi method return**                  | GC dọn khi không còn reference       |
| Sống bao lâu | **đúng bằng lần gọi method**                   | tới khi không còn reference          |

## 2. Câu 1: ai nằm ở đâu
```
STACK (frame của Process)        GC HEAP
count  [ 5 ]              (3)
p      [ X=0 | Y=0 ]      (4)
order  [ ● ]───────────────────► ┌ object Order ──────────┐
                          (5)    │ header                 │
                                 │ type pointer           │
                                 │ Id = 0            (1)  │
                                 │ Location.X = 0    (2)  │ ← struct nằm inline trong object
                                 │ Location.Y = 0         │
                                 └────────────────────────┘
points [ ● ]───────────────────► ┌ object PointS[] ───────┐
                          (6)    │ header                 │
                                 │ type pointer           │
                                 │ Length = 10            │
                                 │ [0] X=0 Y=0            │ ← 10 phần tử liền nhau
                                 │ …                      │   ngay trong mảng
                                 │ [9] X=0 Y=0            │
                                 └────────────────────────┘
```
- Field nằm **bên trong** object: object ở đâu, field ở đó.
- ⭐ Struct làm field = **inline**: các byte `X`, `Y` nằm ngay trong `Order`, không header, không phải object riêng.
  - Nếu `PointS` là class → ô `Location` chỉ là địa chỉ 8 byte trỏ sang object khác.
- ⭐ **Mảng luôn là reference type**, kể cả mảng value type → `PointS[]` nằm trên heap, phần tử nằm liền nhau trong mảng.
  - So với `Order[]`: mảng chỉ chứa 10 ô địa chỉ (ban đầu `null`), mỗi `Order` là object riêng ở chỗ khác.

## 3. Câu 2: lambda capture → closure trên heap
- Nếu `count` vẫn ở stack: `Process` return → frame bị bỏ → gọi `getCount()` đọc ô stack đã chết (C/C++ cho phép = bug *dangling pointer*).
- C# an toàn bộ nhớ ⇒ compiler **dời biến lên heap**:

```csharp
// Compiler sinh ra (ý tưởng; tên thật dạng <>c__DisplayClass0_0)
void Process()
{
    var closure = new Closure();         // object trên heap
    closure.count = 5;                   // mọi chỗ dùng count → closure.count
    Func<int> getCount = closure.Lambda; // delegate giữ reference tới closure
}

sealed class Closure
{
    public int count;                    // count giờ là FIELD của object
    public int Lambda() => count;
}
```

- ⭐ Lambda giữ **chính biến**, không phải giá trị lúc tạo lambda:
  ```csharp
  int count = 5;
  Func<int> f = () => count;
  count = 10;
  Console.WriteLine(f());   // 10 — cùng dùng closure.count
  ```
  - Gặp lại ở Ngày 3 (biến bị capture, Chapter 2).

## 4. Câu 3: điều gì quyết định nằm ở đâu
| Thứ                                              | Nằm ở                          | Vì sao                                    |
| ------------------------------------------------ | ------------------------------ | ----------------------------------------- |
| Object của reference type                        | heap                           | có thể sống lâu hơn method tạo ra nó      |
| Biến cục bộ, tham số (bình thường)               | stack, hoặc **thanh ghi CPU**  | chỉ sống trong 1 lần gọi                  |
| Field của class, phần tử mảng                    | heap, **inline** trong object  | object chứa nó ở heap                     |
| Field của struct                                 | **ở đâu struct ở đó**          | là một phần của struct                    |
| Biến cục bộ bị lambda capture                    | heap (closure)                 | phải sống lâu hơn method                  |
| Biến cục bộ trong `async` / iterator (`yield`)   | heap (state machine)           | method tạm dừng rồi chạy tiếp (Ngày 3–4)  |
| Value type bị boxing                             | heap                           | A.4                                       |

> - ⭐ **Value type nằm ngay trong chỗ chứa nó.**
>   - Chỗ chứa chỉ sống trong 1 lần gọi method → stack; cần sống lâu hơn → heap.

## 5. Stack chỉ là chi tiết cài đặt
- Eric Lippert — *The Stack Is An Implementation Detail*: **đặc tả C# không nhắc tới stack**.
  - Định nghĩa thật của value type là **copy theo giá trị** (A.1), không phải vị trí.
- Vị trí do compiler/JIT quyết định và có thể đổi:
  - Biến cục bộ thường nằm hẳn trong **thanh ghi CPU**.
  - .NET gần đây cho JIT đặt một số object nhỏ **lên stack** nếu chúng không thoát ra ngoài method.
- ⇒ Thiết kế: nghĩ theo **ngữ nghĩa copy + thời gian sống**.
  - Stack/heap chỉ quan trọng khi tối ưu hiệu năng.

## 6. So với ngôn ngữ khác
- Chung cho mọi ngôn ngữ: **mô hình frame trên stack** + **dữ liệu nằm ngay trong chỗ chứa nó**.
- Khác nhau ở: **ai quyết định** vị trí, và **biến cục bộ cần sống lâu hơn hàm thì sao**.

| Ngôn ngữ | Ai quyết định stack / heap                                                    | Biến cục bộ cần sống lâu hơn hàm                                                    |
| -------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| **C**    | **lập trình viên**: biến cục bộ → stack, `malloc` → heap, `static`/global → Data | không ai cứu — trả địa chỉ biến cục bộ = bug *dangling pointer*                    |
| **C++**  | lập trình viên.<br>**Object của class cũng ở stack được** (`Point p;`)        | lambda `[=]` (copy) an toàn · `[&]` (by reference) dangling nếu lambda sống lâu hơn |
| **Java** | runtime: object luôn heap (đặc tả), biến nguyên thuỷ cục bộ → stack           | ⭐ lambda chỉ capture biến **effectively final** → **copy giá trị**, không dời biến  |
| **C#**   | compiler + runtime theo quy tắc                                               | compiler **tự dời biến lên heap** (closure), lambda giữ **chính biến**              |
| **Go**   | compiler qua **escape analysis**                                              | trả con trỏ tới biến cục bộ vẫn hợp lệ — compiler tự dời lên heap                   |
| **Rust** | lập trình viên, compiler kiểm tra                                             | borrow checker **báo lỗi lúc compile** nếu biến không sống đủ lâu                   |

```java
// Java
int count = 5;
Supplier<Integer> f = () -> count;
count = 10;          // ❌ lỗi compile: count phải effectively final
```
```csharp
// C#
int count = 5;
Func<int> f = () => count;
count = 10;          // ✅ f() trả 10
```

- Java tránh chuyện "lambda và method dùng chung biến" bằng cách **cấm gán lại**; C# cho phép, trả giá bằng closure trên heap.
- Java cũng vậy: "object luôn ở heap" chỉ đúng ở mức đặc tả.
  - HotSpot *escape analysis* có thể tách object không thoát ra ngoài thành từng field trong thanh ghi / stack.
- ⭐ C/C++: **bạn** quyết định và tự chịu nếu sai · Java/C#/Go: compiler/runtime quyết định để an toàn · Rust: compiler bắt **chứng minh** an toàn lúc compile.
