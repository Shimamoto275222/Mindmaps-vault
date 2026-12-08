# B.4 Immutability

Liên quan: [[oop_learning_plan]] · Trước: [[B.3_String]] · Sau: [[B.5_Record]] · Nền: [[A.1_Value_type_va_reference_type]] (biến chỉ chứa địa chỉ)

> - **Immutable** = sau constructor không ai sửa được state, **kể cả object con** mà field trỏ tới.
> - `readonly` / `{ get; }` / `private set` chỉ khóa **ô nhớ của field** (không gán lại được), **không khóa object** trên heap.
> - Field trỏ tới object mutable (`List<T>`…) thì reference lọt **vào** (người gọi vẫn giữ list đã truyền vào ctor) và lọt **ra** (getter trả list nội bộ).
>   - Chặn cả 2 chiều bằng **defensive copy**, hoặc dùng kiểu immutable (`ImmutableArray<T>`).

```csharp
var tags = new List<string> { "sale" };
var p = new Product("Áo thun", tags);

tags.Add("new");
p.Tags.Add("hot");
Console.WriteLine(string.Join(",", p.Tags));   // (1) sale,new,hot

class Product
{
    public string Name { get; }
    public List<string> Tags { get; }

    public Product(string name, List<string> tags)
    {
        Name = name;
        Tags = tags;
    }
}
```

| Câu hỏi | Đáp |
| --- | --- |
| 1. (1) in gì? | `sale,new,hot` — `tags` và `p.Tags` trỏ cùng **một** `List` |
| 2. Chỉ có `{ get; }` → immutable chưa? | Chưa — không gán lại được `Tags`, nhưng sửa được object mà `Tags` trỏ tới |
| 3. Sửa ở đâu? | Copy khi **nhận vào** (ctor) + không **trả ra** list nội bộ.<br>❌ `readonly` / `private set`: chỉ khóa field |

```
STACK            HEAP
tags [●]────────────────────────┐
                                ▼
p [●]──► Product                List<string> ["sale","new","hot"]
         Name ──► "Áo thun"     ▲
         Tags [●]───────────────┘
```

## 1. `readonly` khóa gì
- `{ get; }` (auto-property chỉ có getter) đã sinh backing field `readonly` → chỉ gán được trong ctor.
  - `private set` còn **lỏng hơn**: method nào trong class cũng gán lại được.
- ⭐ Khóa **biến**, không khóa **object** — cùng lý do sửa object qua tham số thì bên ngoài vẫn thấy (A.3).

## 2. Defensive copy — 2 chiều

| Chiều | Lọt thế nào | Chặn |
| --- | --- | --- |
| Vào | người gọi vẫn giữ reference tới list truyền vào ctor | ctor tự copy: `new List<string>(tags)` |
| Ra | getter trả reference tới list nội bộ | không trả thẳng `_tags` — chọn một cách ở bảng dưới |

| Cách trả ra | Ép về `List<T>` sửa được? | Ghi chú |
| --- | --- | --- |
| `_tags` khai báo kiểu `IReadOnlyList<T>` | ❌ **lọt** | interface chỉ giấu `Add` **lúc compile**.<br>Object thật vẫn là `List` (B.1: kiểu khai báo ≠ kiểu runtime) |
| `_tags.AsReadOnly()` | Không — `InvalidCastException` | **vỏ bọc** `ReadOnlyCollection<T>`.<br>`Add` qua `IList<T>` ném `NotSupportedException` |
| copy mỗi lần get: `_tags.ToList()` | Không | tốn 1 lần copy mỗi lần đọc |
| ⭐ `ImmutableArray<T>` | Không | chính kiểu đảm bảo.<br>`Add` trả về **object mới** |

```csharp
using System.Collections.Immutable;

class Product
{
    public string Name { get; }
    public ImmutableArray<string> Tags { get; }

    public Product(string name, IEnumerable<string> tags)
    {
        Name = name;
        Tags = tags.ToImmutableArray();   // copy vào; trả ra thì an toàn sẵn
    }
}
// p.Tags.Add("hot") → trả về mảng MỚI; p.Tags không đổi
```

Đầu vào đã là `ImmutableArray` thì `ToImmutableArray()` **không copy** — immutable thì chia sẻ an toàn (như interning, B.3).

## 3. Nông và sâu
- Copy list chỉ copy **reference tới phần tử**.
  - Phần tử `string` immutable → đủ.
- `List<Address>` mà `Address` có setter → `p.Addresses[0].City = …` vẫn sửa được.
  - ⇒ Immutable thật phải **mọi tầng** immutable.

## 4. Lợi ích — nối các mục trước
- Chia sẻ thay cho copy mà vẫn an toàn (interning — B.3).
- Làm key `Dictionary` / `HashSet` an toàn: hash không đổi (B.2 điều khoản 3; key mutable bị sửa → phần tử ma).
- Chỉ đọc → thread-safe, không cần lock.
- Validate một lần trong ctor → invariant đúng mãi.
- Cái giá: mỗi lần "sửa" = object mới (`string` → `StringBuilder`, B.3).
