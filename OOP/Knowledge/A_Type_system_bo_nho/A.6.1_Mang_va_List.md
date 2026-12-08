# A.6.1 Mảng `T[]` và `List<T>`

Liên quan: [[oop_learning_plan]] · Tách từ: [[A.6_Struct_mutable]] · Nền: [[A.2_Stack_va_heap]] (mảng là reference type) · IL: [[A.6.2_IL_bien_va_ban_copy]]

> - `T[]` là kiểu **có sẵn trong CLR**, độ dài cố định.
>   - `arr[i]` là **biến** — compiler lấy được địa chỉ phần tử.
> - `List<T>` là **class bọc ngoài một `T[]`**, tự cấp phát mảng mới gấp đôi khi đầy.
>   - `list[i]` là **lời gọi indexer** → với struct trả bản copy.
> - Phần tử của cả hai đều nằm trên heap — khác nhau ở chỗ **biến** hay **lời gọi method**, không phải stack hay heap.

```csharp
var arr = new Counter[1];
arr[0].Increment();               // sửa thật → arr[0].Value = 1

var list = new List<Counter> { new Counter() };
list[0].Increment();              // sửa bản copy → list[0].Value = 0

struct Counter
{
    public int Value;
    public void Increment() => Value++;
}
```

| Câu hỏi | Đáp |
| --- | --- |
| 1. Mảng cũng ở heap? | ✅ Mảng **luôn là reference type**, phần tử struct nằm **liền nhau trong** object mảng.<br>Phần tử của `List<T>` cũng ở heap (trong mảng `_items`) |
| 2. `List<T>` khác `T[]` chỗ nào? | `List<T>` = class bọc `T[]` + tự quản lý độ dài.<br>Truy cập phần tử qua **indexer (method)** |

## 1. Ở heap không quyết định — biến hay method mới quyết định
```
STACK          HEAP
arr  [●]────►  Counter[]  [ header | type ptr | Length=1 | [0] Value=1 ]
                                                           ▲
                                     arr[0] = ĐỊA CHỈ ô này → sửa thật

list [●]────►  List<Counter>  [ header | type ptr | _items ● | _size=1 ]
                                                            │
                                                            ▼
               Counter[]  [ header | type ptr | Length=4 | [0] Value=0 | … ]
                                                            │
                                     list[0] = get_Item(0) → COPY ra biến tạm → sửa bản copy
```
- `_items` là `private` → chỉ chạm được phần tử **qua indexer** (method) → khác `arr[0]` dù cùng ở heap.

## 2. Bên trong `List<T>` (ý tưởng)
```csharp
public class List<T>
{
    private T[] _items;     // mảng thật chứa phần tử
    private int _size;      // số phần tử đang dùng = Count
    private int _version;   // tăng mỗi lần sửa → foreach phát hiện list bị sửa giữa chừng

    public T this[int index]                        // indexer = get_Item / set_Item
    {
        get { /* kiểm tra index < _size */ return _items[index]; }   // struct → trả COPY
        set { /* kiểm tra index < _size */ _items[index] = value; _version++; }
    }
}
```

|                         | `T[]`                                                        | `List<T>`                                                     |
| ----------------------- | ------------------------------------------------------------ | ------------------------------------------------------------- |
| Bản chất                | kiểu **có sẵn trong CLR**: tạo, đọc, lấy địa chỉ phần tử không qua method | **class bình thường** viết bằng C#, bọc 1 `T[]`  |
| Độ dài                  | cố định khi tạo                                              | động: `Count` (đang dùng) ≤ `Capacity` (= `_items.Length`)    |
| `x[0]` là               | **biến** — lấy được địa chỉ                                  | **lời gọi method** — trả bản copy                             |
| Sửa struct qua `x[0].M()` | ✅ sửa thật                                                | ❌ sửa bản copy                                               |
| Chi phí                 | không có tầng trung gian                                     | thêm 1 object bọc + gọi indexer mỗi lần truy cập              |

## 3. Tăng kích thước
- `Add` khi mảng đầy → **cấp phát mảng mới gấp đôi** (0 → 4 → 8 → 16…), **copy hết** phần tử sang, mảng cũ để GC dọn.
- Gấp đôi → trung bình mỗi `Add` vẫn O(1).
- Biết trước số lượng → `new List<T>(1000)` để khỏi cấp phát + copy nhiều lần.

## 4. Java
- `ArrayList<E>` cùng ý tưởng (bọc `Object[] elementData`), nhưng tăng **1,5 lần**.
- Type erasure → mảng bên trong luôn `Object[]` → phần tử số luôn bị box (A.5).
