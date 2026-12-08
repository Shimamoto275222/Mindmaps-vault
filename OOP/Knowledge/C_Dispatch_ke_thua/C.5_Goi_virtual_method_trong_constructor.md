# C.5 Gọi virtual method trong constructor

Liên quan: [[oop_learning_plan]] · Trước: [[C.4_Thu_tu_khoi_tao]] · Sau: [[C.6_Ep_kieu]] · Nền: [[C.1_Static_dispatch_va_dynamic_dispatch#3. MethodTable và slot (vtable ở mức ý tưởng)]]

> - Type pointer ghi lúc cấp bộ nhớ, trước mọi constructor → trong constructor `Base`, object đã là `Derived`.
> - Constructor `Base` gọi method virtual → chạy bản override của `Derived` khi thân constructor `Derived` chưa chạy.
> - Field gán trong thân constructor `Derived` còn 0 / `null`; field có initializer thì đã có giá trị (C.4).
> - Quy tắc: **không gọi method virtual / abstract trong constructor**, kể cả gọi gián tiếp.

## 1. Ví dụ

```csharp
var d = new Derived("an");

class Base
{
    public Base()
    {
        Console.WriteLine("Base ctor");
        Describe();
    }

    public virtual void Describe() => Console.WriteLine("Base.Describe");
}

class Derived : Base
{
    string prefix = "Hello";
    readonly string name;

    public Derived(string name)
    {
        this.name = name;
        Console.WriteLine("Derived ctor");
    }

    public override void Describe() => Console.WriteLine($"Derived.Describe: prefix={prefix}, name=[{name}]");
}
```

```
Base ctor
Derived.Describe: prefix=Hello, name=[]    ← name còn null: thân Derived chưa chạy
Derived ctor
```

| Câu hỏi | Đáp |
| --- | --- |
| 1. `Base()` gọi `Describe()` → bản nào? | `Derived.Describe`: type pointer đã trỏ MethodTable `Derived` từ lúc cấp bộ nhớ → tra slot ra bản override (C.1) |
| 2. Vì sao `prefix = "Hello"`? | Field initializer chạy ở đầu `Derived(...)`, **trước** `base()` (C.4) |
| 3. Vì sao `name` còn `null`? | `this.name = name` nằm trong thân `Derived(...)`, chạy **sau** khi `Base()` xong |

## 2. Vì sao nguy hiểm

- Override chạy trên object **chưa khởi tạo xong**.
  - `Describe` viết `name.ToUpper()` → `NullReferenceException` ngay trong `new`.
  - `readonly` vẫn bị thấy 2 giá trị: `null` rồi `"an"`.
- Hai bên không biết nhau:
  - Người viết `Base` không biết override đụng field nào.
  - Người viết `Derived` không biết `Base` gọi method đó trong constructor.
- C# đặt field initializer trước `base()` để giảm rủi ro — chỉ cứu được field có initializer.
- Java: `super()` chạy trước field initializer → cả `prefix` cũng `null`.
- Cảnh báo của .NET analyzer: **CA2214** (*Do not call overridable methods in constructors*).

## 3. Cách tránh

- Không gọi virtual / abstract trong constructor; gọi qua method không virtual mà method đó gọi virtual → vẫn dính.
- Gọi an toàn: method `private`, không virtual, `sealed override`, mọi method của `sealed class`.
- Lớp con cần tùy biến lúc khởi tạo → truyền qua tham số constructor (`: base(x)`).
- Gán qua object initializer còn muộn hơn cả thân constructor → [[C.4_Thu_tu_khoi_tao#5. Object initializer chạy sau constructor]].
