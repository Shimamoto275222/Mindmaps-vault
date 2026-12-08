# A.1 Value type và reference type

Liên quan: [[oop_learning_plan]] · Trước: [[0.3_Access_modifier]] · Sau: [[A.2_Stack_va_heap]] · Nền: [[0.1_Class_va_object]] · Chi tiết: [[A.1.1_Quy_tac_copy_gan_tham_so_return]]

> - C# có 2 loại kiểu:
>   - **Value type** — ô nhớ của biến chứa chính dữ liệu.
>   - **Reference type** — ô nhớ chứa địa chỉ của object trên heap (object có header + type pointer).
> - Value type: `bool`, `char`, các kiểu số (kể cả `decimal`), `enum`, `DateTime`, `Guid`, `struct`.
> - Reference type: `class`, `string`, `object`, mảng… (khác Java: `enum` của Java là class).
> - Phép gán `=` luôn copy **nội dung ô nhớ của biến**:
>   - Value type copy dữ liệu.
>   - Reference type copy địa chỉ → 2 biến cùng trỏ 1 object.
> - Vì vậy **sửa object** qua một biến thì biến kia thấy, còn **gán lại** một biến thì không ảnh hưởng biến kia.

```csharp
var s1 = new PointS { X = 1 };
var s2 = s1;
s2.X = 99;

var c1 = new PointC { X = 1 };
var c2 = c1;
c2.X = 99;

var o1 = new Order { Id = 1, Items = new List<string> { "A" } };
var o2 = o1;
o2.Id = 2;
o2.Items.Add("B");
o2.Items = new List<string> { "C" };

Console.WriteLine($"{s1.X} {c1.X}");                          // 1 99
Console.WriteLine($"{o1.Id} {string.Join(",", o1.Items)}");   // 1 A,B

struct PointS { public int X; }
class  PointC { public int X; }

struct Order                       // struct có field kiểu reference
{
    public int Id;
    public List<string> Items;
}
```

| Câu hỏi | Đáp |
| --- | --- |
| 1. Output? | `1 99` · `1 A,B` |
| 2. `s1`, `c1`, `o1` thực sự chứa gì; `=` copy gì? | `s1`: chính dữ liệu `X` · `c1`: địa chỉ object · `o1`: `Id` + **địa chỉ** List.<br>`=` luôn copy **nội dung ô nhớ của biến** |

## 1. Struct
- **Value type do mình tự định nghĩa**, cùng họ `int`, `double`, `bool`.
- Ô nhớ của biến struct **chứa thẳng dữ liệu** (các field), không chứa địa chỉ.
- **Không có header, không có type pointer** → `PointS` chỉ 4 byte; `Order` = 16 byte (`int` 4 + padding 4 + reference 8).
  - So với class: biến 8 byte (địa chỉ) + object 24 byte trên heap.

## 2. Mỗi biến chứa gì
```
Ô nhớ của biến                                GC HEAP

s1 ┌ X = 1  ┐   ← chứa thẳng dữ liệu
s2 ┌ X = 99 ┐   ← bản copy riêng

c1 ┌ ●──────┼──┐
c2 ┌ ●──────┼──┴──►  ┌ object PointC ┐
                     │ header        │
   ← chỉ chứa        │ type pointer  │
     địa chỉ         │ X = 99        │
                     └───────────────┘

o1 ┌ Id = 1          ┐
   │ Items ●─────────┼────►  List #1: "A", "B"
o2 ┌ Id = 2          ┐
   │ Items ●─────────┼────►  List #2: "C"
```

## 3. Một quy tắc cho phép gán
> ⭐ **`=` luôn copy nội dung ô nhớ của biến** — không hơn không kém.

| Kiểu                                  | Ô nhớ chứa                    | `=` copy                                                                 |
| ------------------------------------- | ----------------------------- | ------------------------------------------------------------------------ |
| Value type (`PointS`)                 | dữ liệu                       | **dữ liệu** → 2 bản độc lập                                              |
| Reference type (`PointC`)             | địa chỉ                       | **địa chỉ** → 2 biến cùng trỏ 1 object                                   |
| Struct có field reference (`Order`)   | dữ liệu, trong đó có địa chỉ  | copy hết field.<br>Field reference copy **địa chỉ** → **dùng chung List** (*shallow copy*) |

## 4. Từng bước `o1` / `o2`
| Dòng                       | Chuyện gì xảy ra                                                          | `o1`                                   |
| -------------------------- | ------------------------------------------------------------------------- | -------------------------------------- |
| `var o2 = o1;`             | copy `Id = 1` + **địa chỉ** List #1 → `o1.Items`, `o2.Items` cùng 1 List   | `1`, List #1: A                        |
| `o2.Id = 2;`               | chỉ sửa ô `Id` của `o2`                                                   | `1`                                    |
| `o2.Items.Add("B");`       | đi theo địa chỉ, **sửa object** List #1                                   | List #1: **A, B** ← thấy thay đổi      |
| `o2.Items = new List…`     | **ghi đè ô `Items` của `o2`** bằng địa chỉ List #2                        | vẫn trỏ List #1, **không ảnh hưởng**   |

⭐ Phân biệt quan trọng nhất khối A:
- **Sửa object qua reference** (`.Add`, `.X = …`) → mọi biến trỏ tới object đó đều thấy.
- **Gán lại reference** (`x = new …`) → chỉ đổi ô nhớ của đúng biến đó.
- Gặp lại ở A.3 (truyền tham số).

## 5. Kiểu nào là gì
| Value type                                                                                         | Reference type                                                                       |
| -------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| `int`, `double`, `decimal`, `bool`, `char`, `enum`, `DateTime`, `Guid`, `struct`, `record struct`, tuple `(int, string)` | `class`, `record`, `string`, **mảng** (kể cả `int[]`), `object`, delegate, biến kiểu interface |

- Java:
  - Chỉ 8 kiểu nguyên thuỷ là value type.
  - Không tự định nghĩa được (dự án **Valhalla** đang làm).
  - `struct` là thứ C# có, Java chưa có.
- ⭐ Khác Java:
  - `decimal` C# là value type (Java không có; `BigDecimal` là class).
  - `enum` C# là value type (số nguyên bên dưới), `enum` Java là **class** đầy đủ, mỗi hằng là một object.
- ⭐ "Chứa thẳng dữ liệu" **≠** "nằm trên stack": struct làm field của class thì nằm trên heap, bên trong object đó (A.2).
