# 0. Nền móng OOP

Liên quan: [[oop_learning_plan]]

## 0.0 Từ code C# tới lúc chạy

Ví dụ: file `Program.cs` một dòng `Console.WriteLine("Hi");` → `dotnet build` → `dotnet run`.

| Câu hỏi | Đáp |
| --- | --- |
| 1. Từ lúc gõ lệnh tới khi in `Hi`: ai tham gia, nhận gì, tạo ra gì? | Roslyn (C# → IL + metadata trong `.dll`) → Host (chọn bản .NET, nạp CLR) → CLR (nạp kiểu, JIT IL → mã máy) → CPU |
| 2. `.dll` build trên Windows x64 copy sang Mac ARM có chạy không? `.exe` C++ thì sao? | `.dll` ✅ (IL không gắn CPU/OS, JIT trên Mac ra ARM64) · `.exe` C++ ❌ (mã máy x64, định dạng file Windows) |

> Dev viết C#, CPU không hiểu được. Nếu dịch thẳng ra mã máy thì chỉ chạy được trên một kiến trúc, nên **Roslyn** (trong **SDK**)
> dịch C# ra **IL + metadata** và cất trong `.dll`. Ở máy chạy, **CLR** (trong **runtime**) nạp `.dll` và quản lý toàn bộ việc chạy.
> Bộ phận **JIT** của CLR dịch từng method từ IL ra mã máy của đúng CPU đó, ngay trước lần gọi đầu tiên.

### Ví dụ thực tế: xuất bản sách
| Thực tế                | Ví dụ                                                                                         |
| ---------------------- | --------------------------------------------------------------------------------------------- |
| Code C#                | Viết sách bằng tiếng Việt                                                                     |
| Roslyn (compiler)      | Nhà xuất bản dịch sang một **ngôn ngữ trung gian** chung                                      |
| **IL** trong `.dll`    | Sách bản trung gian: gửi đi nước nào cũng được, nhưng không người dân nào đọc thẳng được       |
| **CLR**                | Văn phòng đại diện ở mỗi nước: nhận sách, quản lý kho, dọn dẹp…                               |
| **JIT**                | Phiên dịch viên trong văn phòng: ai cần **chương nào** thì dịch chương đó, dịch 1 lần rồi giữ bản dịch |
| Mã máy x64 / ARM64     | Bản tiếng Anh / tiếng Nhật mà người dân (CPU) đọc được                                        |

### Hai giai đoạn
```
BUILD — máy dev, 1 lần                     RUN — máy đích, mỗi lần chạy
Program.cs                                 Host (dotnet.exe / Program.exe)
   │ Roslyn (trong SDK)                       │ đọc runtimeconfig.json → chọn bản .NET → nạp CLR
   ▼                                          ▼
bin\Debug\net10.0\                         CLR (trong runtime)
├── Program.dll    IL + metadata + manifest   ├─ nạp assembly (.dll)
├── *.runtimeconfig.json  cần runtime nào     ├─ type loader: metadata → MethodTable
├── *.deps.json    thư viện phụ thuộc         ├─ JIT: IL → mã máy, từng method
├── Program.exe    launcher (chỉ Windows)     └─ GC, exception, thread, kiểm tra ép kiểu
└── Program.pdb    thông tin debug            ▼
                                           CPU chạy mã máy
```
- ⭐ `.dll` chỉ chứa **code (IL) + mô tả code (metadata)**. Config môi trường nằm ở **file đi kèm**, không nằm trong `.dll`.
- `dotnet run` = build (nếu code đổi) + chạy. `dotnet run lab.cs` (.NET 10) tự dựng project ẩn.

### Các thành phần
| Tên | Là gì | Nằm ở |
| --- | --- | --- |
| **IL** (CIL, MSIL) | Lệnh của một máy ảo kiểu stack. Không CPU nào chạy trực tiếp. Mọi ngôn ngữ .NET (C#, F#, VB) ra cùng IL | trong `.dll` |
| **CLR** | Môi trường chạy: nạp kiểu, JIT, GC, exception, thread. Java: **JVM** | `coreclr.dll` |
| **JIT** | Bộ phận của CLR, dịch IL → mã máy **từng method, ngay trước lần gọi đầu**. Ngược lại: **AOT** (dịch hết lúc build) | `clrjit.dll` |
| **Runtime** | Host + CLR + thư viện chuẩn → chỉ **chạy** app | `dotnet\shared\Microsoft.NETCore.App\<version>\` |
| **SDK** | Runtime + Roslyn + MSBuild + NuGet + template → **build** app (`new`, `build`, `run`, `test`, `publish`) | `dotnet\sdk\` |

IL trông thế nào — `Console.WriteLine("Hi");`:
```
ldstr  "Hi"
call   void [System.Console]System.Console::WriteLine(string)
ret
```

### JIT: lazy, từng method
1. Ô địa chỉ code của method trong MethodTable lúc đầu trỏ vào **stub**.
2. Lần gọi đầu: stub → JIT dịch IL → mã máy.
3. Ô địa chỉ được **sửa** trỏ thẳng vào mã máy → từ lần 2 không qua JIT nữa.
- Method không bao giờ gọi thì không bao giờ bị JIT.
- **Tiered compilation**: lần đầu dịch nhanh, ít tối ưu (tier 0); method gọi nhiều được dịch lại kỹ hơn ở nền (tier 1).
- Lợi ích của dịch lúc chạy: biết chính xác CPU ⇒ dùng được lệnh riêng (AVX…). C++ dịch trước phải chọn tập lệnh chung.

### Vì sao cần IL
- Chính: **một `.dll` chạy nhiều kiến trúc / OS**. `.dll` build trên Windows x64 → `dotnet Program.dll` chạy trên Mac ARM (JIT ra ARM64).
  `.exe` C++ thì không: sai tập lệnh CPU, sai định dạng file (Mac dùng Mach-O), gọi API Windows.
- Phụ: các ngôn ngữ .NET dùng chung thư viện · GC biết ô nào là reference · reflection · runtime kiểm tra ép kiểu.
- Lưu ý: code gọi API riêng Windows (Registry…) vẫn lỗi lúc chạy trên OS khác.

### Compile-time và runtime
Trong .NET có **2 lần dịch**. Nói "compile" không kèm gì thì là **Roslyn: C# → IL**.

| Cách gọi             | Ai làm        | Dịch           | Khi nào                    |
| -------------------- | ------------- | -------------- | -------------------------- |
| **compile**          | Roslyn        | C# → IL        | lúc build                  |
| **JIT** compile      | JIT trong CLR | IL → mã máy    | lúc chạy, từng method      |
| AOT compile          | Native AOT    | IL → mã máy    | lúc publish (nếu bật)      |

|           | Compile-time (Roslyn)                                    | Runtime (CLR)                                                  |
| --------- | -------------------------------------------------------- | -------------------------------------------------------------- |
| Ví dụ     | `count = 0;` trong static method → **CS0120**; truy cập `private` sai | `c.Increment()` với `c = null` → **NullReferenceException** |
| Hậu quả   | không ra `.dll`, chương trình **chưa hề chạy**           | build thành công, chạy tới dòng đó mới vỡ                      |
| Nhận diện | mã lỗi `CSxxxx` (CS = C# compiler)                       | exception                                                      |

- Gặp lại ở C.3: *overloading chọn lúc compile* (Roslyn quyết khi ra IL), *overriding chọn lúc runtime* (CLR quyết khi chạy).

### SDK và runtime
- ⭐ **Phiên bản C# do SDK quyết định** (SDK 10 kèm C# 14), không phải runtime.
- SDK mới build được cho runtime cũ (SDK 10 → `net8.0`); ngược lại thì không.
- Docker multi-stage: build bằng image `dotnet/sdk`, image chạy chỉ dùng `dotnet/aspnet` (runtime) → nhỏ, không có compiler.

### So với Java
| | C# / .NET | Java |
| --- | --- | --- |
| Compiler | Roslyn → `.dll` (IL) | `javac` → `.class` (bytecode) |
| Runtime | CLR | JVM |
| Lần đầu gọi method | JIT luôn (tier 0), không thông dịch | **thông dịch** trước, method chạy nhiều mới JIT (HotSpot) |
| Dịch sẵn ra mã máy | ReadyToRun, Native AOT | GraalVM native-image |
| Bộ dev / bộ chạy | SDK / Runtime | JDK / JRE |

## 0.1 Class và object

> Class là định nghĩa kiểu; lúc chạy CLR tạo một bản mô tả chung cho kiểu đó (MethodTable). Mỗi object tạo bằng `new` chỉ chứa
> **field instance + một type pointer**; field static và code method có **một bản cho mỗi kiểu**, dùng chung. Instance method có
> tham số ẩn `this` (compiler thêm vào) trỏ tới object, nhờ đó code dùng chung vẫn sửa đúng field của từng object. Static method
> không có `this`, nên chỉ truy cập được field / method instance khi có object được truyền vào.

### Ví dụ xuyên suốt
```csharp
class Counter
{
    static int total;   // static: mỗi kiểu 1 bản
    int count;          // instance: mỗi object 1 bản

    public void Increment()
    {
        count++;
        total++;
    }

    public static void Reset()
    {
        total = 0;
        count = 0;   // (*) ❌ CS0120
    }

    public static void Reset(Counter c)   // biến thể ở câu 4
    {
        c.count = 0; // ✅ dù count là private
    }
}

var a = new Counter();
var b = new Counter();
a.Increment();   // a.count = 1, total = 1
b.Increment();   // b.count = 1, total = 2
```

| Câu hỏi | Đáp |
| --- | --- |
| 1. Dòng `(*)` compile không? | ❌ CS0120 — static method không có `this` (xem mục `this` bên dưới) |
| 2. 1 triệu object → bao nhiêu bản `count`, `total`, code `Increment`? | 1 triệu · 1 · 1 |
| 3. Code `Increment` chỉ 1 bản, sao biết tăng `count` của object nào? | Địa chỉ object truyền vào qua tham số ẩn `this` |
| 4. `Reset(Counter c)` gán `c.count` (private) có compile không? | ✅ Có object `c`; `private` tính theo class, không theo object |
| 5. Static method gọi được instance method không? | ❌ gọi thẳng `Increment()` (thiếu `this`) · ✅ qua object `c.Increment()` |
| 6. Type pointer là gì? | 8 byte runtime tự đặt trong mỗi object, trỏ tới MethodTable của **kiểu thật** |
| 7. Static field nằm ở đâu? | Vùng static riêng của kiểu, **không** trong object; code truy cập bằng địa chỉ cố định |
| 8. Mọi thứ trong sơ đồ đều nằm trên heap? | Không: object → GC heap · biến `a`, `b` → stack · MethodTable, static, mã máy → bộ nhớ riêng của runtime |

### Instance và static
- Field instance: **mỗi object một bản**. Field static: **mỗi kiểu một bản**.
- Code của method (cả instance lẫn static): **mỗi kiểu một bản**, mọi object dùng chung.
  - 1 triệu object `Counter` ⇒ 1 triệu `count`, 1 `total`, 1 bản code `Increment`.

### `this` — tham số ẩn của instance method
- Code `Increment` chỉ 1 bản nhưng `a.Increment()` tăng `a.count`, `b.Increment()` tăng `b.count`:
  - code chỉ biết **offset** của field (giống nhau cho mọi object, vì layout cố định theo kiểu);
  - **địa chỉ object được truyền vào mỗi lần gọi** qua tham số ẩn **`this`**.
- ⇒ **Field instance = `this` + offset. Field static = một địa chỉ cố định**, không dính object nào.

```csharp
a.Increment();                       // bạn viết
Counter.Increment(a);                // compiler hiểu theo kiểu (ý tưởng)
static void Increment(Counter this)  // this: tham số ẩn compiler tự thêm
{
    this.count++;                    // "count" thực chất là "this.count"
    total++;                         // static: không cần this
}
```

Mã máy x64 (ý tưởng): `inc dword ptr [rcx+8]` (rcx = this, +8 = count) · `inc dword ptr [<địa chỉ total>]`.

#### IL: có static và không có static
```
.method public instance void Increment()   // "instance" → có this ẩn ở arg.0
{
  ldarg.0                          // this (để ghi)
  ldarg.0                          // this (để đọc)
  ldfld   int32 Counter::count     // đọc this.count   — ldfld cần object trên stack
  ldc.i4.1
  add
  stfld   int32 Counter::count     // ghi this.count
  ldsfld  int32 Counter::total     // static field     — ldsfld KHÔNG cần object
  ldc.i4.1
  add
  stsfld  int32 Counter::total
  ret
}

.method public static void Reset()           // 0 tham số, không có this
{
  ldc.i4.0
  stsfld  int32 Counter::total     // total = 0 → OK, không cần object
  ret                              // count = 0 cần stfld + object, mà không có object nào → CS0120
}

.method public static void Reset(class Counter c)   // 1 tham số: c
{
  ldarg.0                          // c — tham số khai báo, đứng đúng chỗ của this
  ldc.i4.0
  stfld   int32 Counter::count     // c.count = 0 → OK
  ret
}
```

Chỗ gọi:
```
ldloc.0                                     // a.Increment(): a thành this
callvirt instance void Counter::Increment() // callvirt: kiểm tra null trước khi gọi

ldloc.0                                     // Counter.Reset(a): a thành c
call     void Counter::Reset(class Counter) // call: static, không kiểm tra gì
```

| Method                          | Tham số thật lúc chạy | `arg.0`              | Truy cập field instance |
| ------------------------------- | --------------------- | -------------------- | ----------------------- |
| `static void Reset()`           | 0                     | —                    | ❌ không có object       |
| `static void Reset(Counter c)`  | 1                     | `c` (tự khai báo)    | ✅ qua `c`               |
| `void Increment()`              | 1                     | `this` (compiler thêm) | ✅ qua `this`          |

- IL phân biệt sẵn 2 loại field: `ldfld`/`stfld` (instance, **cần object trên stack**) và `ldsfld`/`stsfld` (static, không cần).
- ⭐ **Instance method = hàm có tham số đầu là object, chỉ là bị giấu.** Ở mức IL, `Increment()` và `static Reset(Counter c)` gần như giống nhau.
  Khác ở chỗ: `this` ẩn và gọi kiểu `a.Increment()`; chỉ instance method mới `virtual`/`override` được (khối C).
- ⭐ CS0120 (*An object reference is required*) = **thiếu tham số object**, không phải "chưa có bộ nhớ": heap có sẵn 1 triệu object thì vẫn lỗi.
- `c.Increment()` với `c = null` → `NullReferenceException`: `callvirt` kiểm tra `this` null ngay tại chỗ gọi.
- Python viết `this` công khai: `def increment(self)`. Extension method (Ngày 3) dựa đúng ý này: static method gọi kiểu `a.Reset()`.

### `private` tính theo class, không theo object
- Code trong class `Counter` truy cập được `private` của **mọi** object `Counter`, không chỉ `this`:
  `public bool SameCount(Counter other) => count == other.count;` ✅
- Static method không bị cấm đụng field instance — nó chỉ **không có sẵn** object. Đưa object vào (`Reset(Counter c)`) là truy cập được.
- C#/Java: ranh giới đóng gói là **class**. Ruby, Scala `private[this]` thì private theo **từng object**.

### Static và instance gọi nhau
Quy tắc cho method giống hệt field: gọi instance method = phải **đưa cho nó một `this`**.
Instance method có sẵn `this` để chuyền tiếp; static method không có gì để chuyền.

```csharp
public static void Bump()           { Increment(); }    // ❌ CS0120: = this.Increment(), không có this
public static void Bump(Counter c)  { c.Increment(); }  // ✅ c được truyền làm this
public void IncrementTwice()
{
    Increment();                    // ✅ = this.Increment(): IL ldarg.0 rồi gọi → chuyền this hiện tại
    Reset();                        // ✅ instance gọi static: luôn được
}
```

| Bên gọi ↓ / bên được gọi →  | Field / method **static** | Field / method **instance**                         |
| --------------------------- | ------------------------- | --------------------------------------------------- |
| **Instance method**         | ✅ luôn được               | ✅ qua `this` (ngầm)                                 |
| **Static method**           | ✅ luôn được               | ❌ CS0120, **trừ khi có object** (`c.Increment()`)   |

- Lỗi kinh điển: `static void Main()` gọi hàm phụ không `static` → CS0120. Sửa: thêm `static` cho hàm phụ, hoặc tạo object rồi gọi qua nó.
- Factory method: static method tạo object rồi gọi instance method trên object đó — hợp lệ vì đã có object.
  ```csharp
  public static Counter StartAt(int n)
  {
      var c = new Counter();
      for (int i = 0; i < n; i++) c.Increment();
      return c;
  }
  ```

### Object trong bộ nhớ
```
Heap
              ┌──────────────────┐
         -8   │ object header    │
reference ─►0 │ type pointer ────┼──► MethodTable của Counter (1 bản / kiểu)
         +8   │ count            │
              └──────────────────┘
```
- Reference trỏ thẳng vào ô **type pointer**; header nằm ngay **phía trước** ⇒ field đầu tiên ở offset **+8**.
- Object **chỉ chứa field + một type pointer**, không chứa method ⇒ thêm method không làm object to ra.
  `Counter` ≈ 24 byte trên 64-bit (header 8 + type pointer 8 + `int` 4 + padding).
- ⭐ Class C#/Java **không phải prototype** kiểu JavaScript: object không copy từ class, lúc chạy cũng không tra member theo tên.

### Type pointer
**8 byte runtime tự đặt vào mỗi object**, chứa **địa chỉ MethodTable** của **kiểu thật** của object.
Không khai báo; CLR ghi ở bước 3 của `new`; không đổi suốt đời object.

```
┌ object a ──────┐
│ header         │
│ type pointer ──┼──────────────────►  MethodTable của Counter
│ count = 2      │               ┌──►    size = 24, code Increment, Reset…
└────────────────┘               │
┌ object b ──────┐               │     a, b cùng kiểu → cùng trỏ 1 chỗ
│ type pointer ──┼───────────────┘
│ count = 1      │
└────────────────┘
┌ object s ──────┐
│ type pointer ──┼──────────────────►  MethodTable của String
│ "Hi"           │
└────────────────┘
```

Ví dụ thực tế: kho hàng — mỗi **thùng** (object) chứa hàng riêng (field) + dán **mã vạch** (type pointer);
quét mã vạch ra **hồ sơ sản phẩm** (MethodTable), dùng chung cho mọi thùng cùng loại.

**Vì sao cần:** object chỉ là dãy byte, tự nó không biết mình là gì; kiểu khai báo của biến có thể khác kiểu thật
(`object o = new Counter();` — compiler chỉ biết `o` là `object`). Lúc chạy muốn biết thật → đọc type pointer.

| Việc                                  | Type pointer giúp gì                                                       | Học ở |
| ------------------------------------- | -------------------------------------------------------------------------- | ----- |
| `o.GetType()`                         | đọc type pointer → `Counter`                                               |       |
| `o is Counter`, `(Counter)o`          | so type pointer với MethodTable của `Counter`; sai → `InvalidCastException` | C.6   |
| GC dọn heap                           | biết object to bao nhiêu, field nào là reference                           | E.1   |
| `animal.Speak()` với method `virtual` | Dog hay Cat? đọc type pointer → tìm `Speak` của đúng kiểu                  | C.1   |

- ⭐ Object **không** chứa địa chỉ của field static hay của method — chỉ có **một** type pointer.
  - Field static: JIT ghi cứng địa chỉ vào mã máy (`ldsfld`), không đi qua object.
  - Method thường (non-virtual): JIT biết chắc code nào → **gọi thẳng địa chỉ**, không qua type pointer.
    Chỉ method **`virtual`** mới cần đi qua type pointer (C.1).
- `int`, `struct` nằm trong biến bình thường **không có** header lẫn type pointer — chỉ có dữ liệu. Khi nào được thêm vào: boxing (A.4).
- Java: **klass pointer** trong header mỗi object, trỏ tới Klass.

### Thông tin kiểu (CLR)
| Nơi                    | Chứa                                                                                                      | Ai dùng                       |
| ---------------------- | --------------------------------------------------------------------------------------------------------- | ----------------------------- |
| **MethodTable** (hot)  | size instance, địa chỉ code method, kiểu cha, interface, GC map (offset nào là reference). Không có tên field | `new`, gọi method **virtual**, ép kiểu, GC |
| **EEClass** (cold)     | mô tả từng field: kiểu, offset, static/instance                                                           | JIT, runtime                  |
| **Metadata** (`.dll`)  | tên, kiểu, access modifier, attribute                                                                     | reflection, compiler          |

- MethodTable là **bản mô tả**, không phải bản mẫu để copy.
- Tách hot/cold để MethodTable nhỏ, nằm vừa CPU cache (đọc liên tục khi gọi virtual, ép kiểu, GC).
- Java: tương đương **Klass** trong *metaspace* (gộp cả mô tả field, vtable, GC map).

### Từ kiểu tới object
```
① Lần đầu cần kiểu       (1 lần / kiểu)   đọc metadata → tính layout → tạo EEClass + MethodTable
② JIT dịch method có new (1 lần / method) ghi cứng địa chỉ MethodTable vào machine code
③ Mỗi lần new Counter()                   1. lấy size từ MethodTable
                                          2. cấp vùng nhớ trên heap, đã xoá về 0
                                          3. ghi type pointer
                                          4. chạy field initializer + constructor
                                          5. trả về reference
```
- **Default value = bộ nhớ toàn bit 0** (`0`, `false`, `null`), không gán từng field.
- ⭐ JIT dịch `a.count` thành "đọc ở offset cố định tính từ địa chỉ `a`" — lúc chạy không tra tên field
  ⇒ C# không thêm field vào object lúc runtime được (JS thì được).
- Kế thừa: layout xếp field lớp cha trước, lớp con sau ⇒ object lớp con chứa đủ cả hai.
  MethodTable lớp con trỏ tới MethodTable lớp cha.

### Static field: ở đâu, khởi tạo khi nào
```
Object                            Thông tin kiểu Counter (mỗi kiểu 1 bản)
┌ object a ──────┐                ┌───────────────────────────────┐
│ type pointer ──┼───────────────►│ MethodTable                   │
│ count = 2      │          ┌────►│   size, code method, kiểu cha │
└────────────────┘          │     │   biết vùng static ở đâu ─┐   │
┌ object b ──────┐          │     └───────────────────────────┼───┘
│ type pointer ──┼──────────┘                                 ▼
│ count = 1      │                Vùng static của Counter
└────────────────┘                ┌───────────────────────────────┐
                                  │ total = 3                     │ ← static kiểu số
                                  ├───────────────────────────────┤
                                  │ cache ────────────────────────┼──► object List<int> trên heap
                                  └───────────────────────────────┘ ← static kiểu reference

total++  ──►  ghi thẳng vào địa chỉ cố định của total (JIT ghi sẵn vào mã máy; không qua a, b hay type pointer)
```
(`cache` = ví dụ thêm: `static List<int> cache = new();`)

- ⭐ **Object không có đường nào nối tới static field.** Static nằm trong **vùng static riêng của kiểu**; MethodTable biết vùng đó ở đâu (cho JIT, reflection).
- Truy cập bằng **địa chỉ cố định** ⇒ `Counter.total` dùng được **không cần object** (khớp `ldsfld`/`stsfld`).
- Hai loại: **kiểu số** (`int`, `bool`…) GC không cần để ý · **kiểu reference** GC phải theo dõi.
- ⭐ Static kiểu reference là **GC root**: object nó trỏ tới sống **tới hết chương trình**
  ⇒ `static List<T>` thêm mãi không xoá = memory leak (E.5).
- Vùng static xoá về 0 trước; initializer + static constructor chạy **lazy, đúng 1 lần, thread-safe**.
- Nạp kiểu (①) ≠ khởi tạo static: hai sự kiện lazy khác nhau. Chi tiết ở C.4.
- Cách CLR sắp xếp vùng static đổi theo bản .NET; ý tưởng không đổi.
- Java: static nằm trong object `java.lang.Class` của kiểu đó, trên heap; cũng là GC root.

### Bản đồ vùng nhớ
```
STACK                  GC HEAP                        BỘ NHỚ RIÊNG CỦA RUNTIME
(biến cục bộ)          (GC cấp phát và dọn)           (GC không dọn)

┌──────────┐           ┌ object Counter ──┐           ┌ MethodTable Counter ──┐
│ a ───────┼──────────►│ header           │           │ size, code method,    │
│          │           │ type pointer ────┼──────────►│ kiểu cha…             │
│ b ───────┼─────┐     │ count = 2        │     ┌────►│                       │
└──────────┘     │     └──────────────────┘     │     └───────────────────────┘
                 │     ┌ object Counter ──┐     │     ┌ Vùng static Counter ──┐
                 └────►│ header           │     │     │ total = 3             │
                       │ type pointer ────┼─────┘     │ cache ──────────┐     │
                       │ count = 1        │           └─────────────────┼─────┘
                       └──────────────────┘                             │
                       ┌ object List<int> ┐◄───────────────────────────┘
                       └──────────────────┘
                                                      ┌ Mã máy do JIT tạo ────┐
                                                      │ Increment, Reset…     │
                                                      └───────────────────────┘
```

| Thứ                                            | Nằm ở đâu                                           | Ai dọn / sống bao lâu                                      |
| ---------------------------------------------- | --------------------------------------------------- | ---------------------------------------------------------- |
| **Object** (`Counter`, `List<int>`, `"Hi"`)    | **GC heap**                                         | GC dọn khi không còn ai trỏ tới                             |
| **Biến** `a`, `b` (reference 8 byte)           | thường là **stack** (biến cục bộ)                   | tự mất khi method kết thúc                                 |
| **MethodTable, EEClass**                       | **loader heap** — bộ nhớ riêng của runtime          | GC không dọn; sống tới khi kiểu bị gỡ (thường suốt chương trình) |
| **Static kiểu số** (`total`)                   | bộ nhớ runtime gắn với kiểu                         | suốt chương trình                                          |
| **Static kiểu reference** (ô `cache`)          | chỗ GC theo dõi được (GC root)                      | ô sống suốt chương trình, **giữ object nó trỏ tới sống theo** |
| **Mã máy JIT**                                 | vùng code (CPU được phép thực thi)                  | suốt chương trình                                          |

- ⭐ **Biến ≠ object.** `a` là ô 8 byte trên stack chứa địa chỉ; object `a` trỏ tới mới nằm trên heap (A.1–A.2).
- ⭐ GC chỉ quản lý **GC heap**. Thông tin kiểu và mã máy thuộc runtime, sống suốt chương trình.
- Dev C# nói "nằm trên heap" = **GC heap** (chỉ chứa object).
