# A.1.1 Quy tắc copy: gán, truyền tham số, return

Liên quan: [[oop_learning_plan]] · Tách từ: [[A.1_Value_type_va_reference_type]] · Dùng ở: [[A.3_Truyen_tham_so]] · [[A.6_Struct_mutable]]

> - Gán `=`, truyền tham số (mặc định) và `return` đều làm **cùng một việc: copy nội dung ô nhớ**.
>   - Value type → copy **dữ liệu** (bản riêng, sửa bản này không ảnh hưởng bản kia).
>   - Reference type → copy **địa chỉ** (cùng trỏ 1 object).
> - Property, indexer là method → getter = `return` (copy ra), setter = tham số (copy vào).
> - Muốn **không** copy phải viết `ref` rõ ràng.

```csharp
struct Counter { public int Value; }

class Holder
{
    public Counter Prop { get; set; }
}

// Compiler sinh cho auto-property (ý tưởng):
private Counter <Prop>k__BackingField;
public Counter get_Prop()              => <Prop>k__BackingField;           // return struct → COPY ra
public void    set_Prop(Counter value) => <Prop>k__BackingField = value;   // value là bản copy → gán = COPY vào
```

| Câu hỏi | Đáp |
| --- | --- |
| 1. Getter `get_Prop()` trả ra bản copy à? Setter thì sao? | Đúng.<br>Setter nhận tham số **by value** (bản copy) rồi gán vào field ẩn → cũng copy |
| 2. `return` value type thì copy giá trị, reference type thì copy địa chỉ object? | Đúng — cùng quy tắc với `=` |

## 1. Một quy tắc, ba chỗ
| Chỗ                      | Viết          | Value type                 | Reference type                    | Muốn không copy                     |
| ------------------------ | ------------- | -------------------------- | --------------------------------- | ----------------------------------- |
| Gán (A.1)                | `b = a;`      | copy dữ liệu → bản riêng   | copy địa chỉ → cùng 1 object      | `ref var b = ref a;` (ref local)    |
| Truyền tham số (A.3)     | `M(a)`        | copy dữ liệu               | copy địa chỉ                      | tham số `ref` / `out` / `in`        |
| `return` (A.6)           | `return a;`   | copy dữ liệu               | copy địa chỉ                      | `ref` return                        |

## 2. Hệ quả
- **Value type**: mỗi lần đi qua 1 trong 3 chỗ là thêm một bản riêng → sửa bản copy thì bản gốc không đổi.
  - Struct lớn → copy tốn (lý do có `in`, A.3).
- **Reference type**: mọi bản copy cùng trỏ 1 object →
  - **Sửa object** thấy ở mọi nơi.
  - **Gán lại** chỉ đổi đúng ô đó.
- ⭐ **Property, indexer là method** → struct nằm sau property/indexer **không sửa tại chỗ được**, phải đọc–sửa–ghi lại:
  ```csharp
  var tmp = h.Prop;     // get: copy ra
  tmp.Value++;          // sửa bản copy
  h.Prop = tmp;         // set: copy ngược vào
  ```
  - Setter chỉ chạy khi gán thẳng `h.Prop = …`.
  - Viết `h.Prop.Xxx…` thì **chỉ gọi getter** (A.6).
- Đổi `Counter` thành `class` → getter vẫn trả bản copy, nhưng là copy **địa chỉ** → sửa qua getter có tác dụng.
- Java: cùng quy tắc, nhưng không có `ref` nào cả.
  - Chỉ 8 kiểu nguyên thuỷ copy giá trị, còn lại copy địa chỉ → không gặp bẫy struct.
