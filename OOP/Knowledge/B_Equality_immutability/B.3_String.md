# B.3 `string`

Liên quan: [[oop_learning_plan]] · Trước: [[B.2_Hop_dong_Equals_GetHashCode]] · Sau: [[B.4_Immutability]] · Nền: [[B.1_Identity_va_equality]] (`==` chọn lúc compile)

> - `string` là **reference type** nhưng cư xử như value:
>   - **Overload `==`** để so nội dung.
>   - **Immutable** — mọi phép "sửa" (`+=`, `Replace`…) tạo object mới.
> - Immutable ⇒ chia sẻ an toàn như copy ⇒ runtime **intern** literal: mỗi literal chỉ một object trong process.
> - Ép về `object` thì `==` lại so reference (B.1).

```csharp
string a = "hello";
string b = "hello";
string c = new string("hello".ToCharArray());

Console.WriteLine(a == c);                                  // (1) True
Console.WriteLine(ReferenceEquals(a, b));                   // (2) True
Console.WriteLine(ReferenceEquals(a, c));                   // (3) False
Console.WriteLine((object)a == (object)c);                  // (4) False
Console.WriteLine(ReferenceEquals(a, string.Intern(c)));    // (5) True

string s = a;
s += " world";
Console.WriteLine(a);                                       // (6) hello
```

| Câu hỏi | Đáp |
| --- | --- |
| 1. (1)–(6) in gì? | `True` · `True` · `False` · `False` · `True` · `hello` |
| 2. Runtime giữ pool cho literal, giống `Integer` cache của Java? | Cùng ý tưởng — chia sẻ 1 object cho giá trị giống nhau (**Flyweight**), an toàn nhờ immutable |

```
STACK          HEAP
a [●]──┬────►  "hello"         ← intern pool (literal) ◄── string.Intern(c) trả về object này
b [●]──┘
c [●]───────►  "hello"         ← object mới, tạo lúc chạy
s [●]───────►  "hello world"   ← object mới do +=
```

| Dòng | Vì sao |
| --- | --- |
| (1) | `String.op_Equality` so **nội dung** — kiểu khai báo `string` → compiler chọn (B.1) |
| (2) | literal được **intern** → 1 object duy nhất trong process |
| (3) | `new string(...)` → object mới lúc chạy, không intern |
| (4) | khai báo `object` → `==` của `object` → so reference (bẫy B.1) |
| (5) | `Intern` tra pool **theo nội dung** → trả object đã có (chính `a`) |
| (6) | `s += …` → `s = string.Concat(s, …)` → object mới, **gán lại** `s`.<br>`a` không đổi (A.3) |

## 1. Interning
- Compiler cất literal vào `.dll`.
- Lúc chạy, mọi chỗ dùng cùng một literal đều được CLR trả về **cùng một object** từ intern pool (IL: [[0.0.1_Doc_IL_may_stack]], ví dụ `"Hi"`).
- Chuỗi tạo lúc chạy (input, DB, `Concat`, `new string`) **không** tự intern.
  - `string.Intern` thủ công — object trong pool sống tới hết process → hiếm khi nên dùng.
- C# **không cache boxing** → `(object)5 == (object)5` luôn `False` (A.4).
- ⭐ Pool chỉ là **tối ưu bộ nhớ** — `ReferenceEquals` ra `true` là **trùng hợp identity**.
  - So giá trị luôn dùng `==` (kiểu `string`) / `Equals`.

## 2. Vì sao reference type mà cư xử như value
- **Reference type**:
  - Độ dài thay đổi, có thể rất lớn → không nằm inline cố định như struct.
  - Copy cả chuỗi mỗi lần gán quá tốn.
- **Immutable** → chia sẻ 1 object **an toàn như copy** (kết luận A.6 áp vào reference type). Nhờ vậy:
  - Interning an toàn.
  - **Làm key `Dictionary` an toàn** (hash không đổi — B.2 điều khoản 3).
  - Thread-safe không cần lock.
- Cái giá: mỗi lần "sửa" = object mới → `+=` trong vòng lặp tạo n object rác, O(n²) copy → **`StringBuilder`** (mảng `char[]` tăng gấp đôi như `List<T>` — A.6.1).

## 3. So sánh chuỗi thực tế
- `==` / `Equals` so **ordinal** — từng ký tự, phân biệt hoa thường.
- Không phân biệt hoa thường: `string.Equals(a, b, StringComparison.OrdinalIgnoreCase)`.
  - Key `Dictionary`: `new Dictionary<string, T>(StringComparer.OrdinalIgnoreCase)` — truyền comparer riêng vào hash table (B.2).
- Hash `string` **random theo process** (chống hash flooding) → không lưu `GetHashCode()` xuống DB/file.
