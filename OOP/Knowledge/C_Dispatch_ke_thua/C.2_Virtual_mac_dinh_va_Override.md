# C.2 Virtual mặc định và `@Override`

Liên quan: [[oop_learning_plan]] · Trước: [[C.1_Static_dispatch_va_dynamic_dispatch]] · Sau: [[C.3_Overloading_va_overriding]] · Chi tiết: [[C.2.1_Final_class_va_sealed]] · [[C.2.2_Final_va_devirtualization]] · [[C.2.3_Abstract]] · Nền: [[C.1_Static_dispatch_va_dynamic_dispatch#3. Klass và vtable]]

> - Mọi instance method không `static` / `private` / `final` là **virtual mặc định**.
> - Lớp con viết method trùng chữ ký (tên + kiểu tham số) = **luôn override**, ghi đè cùng ô vtable; không có cách "che" instance method, chỉ `static` method và field bị che.
> - `@Override` không bắt buộc, chỉ để javac kiểm tra: sai chữ ký → `error: method does not override or implement a method from a supertype`.
> - Chỉ **lớp cha** tự khóa được: `final` method (cấm override), `final class` (cấm kế thừa), `sealed … permits` (chỉ các lớp con liệt kê).
> - Bẫy: thư viện bản mới thêm method trùng chữ ký method lớp con → lớp con **âm thầm override**, không lỗi, không cảnh báo, kể cả không build lại.
> - `final class`, `sealed`: [[C.2.1_Final_class_va_sealed]] · `final` và hiệu năng: [[C.2.2_Final_va_devirtualization]] · `abstract`: [[C.2.3_Abstract]].

## 1. Trùng chữ ký luôn là override

```java
class Lab {
    public static void main(String[] args) {
        A a = new D();
        B b = new D();
        C c = new D();

        System.out.println(a.f());   // (1) D
        System.out.println(b.f());   // (2) D
        System.out.println(c.f());   // (3) D
    }
}

class A { String f() { return "A"; } }

class B extends A { @Override String f() { return "B"; } }

class C extends B { String f() { return "C"; } }              // không ghi @Override: vẫn là override

class D extends C { @Override String f() { return "D"; } }
```

| Câu hỏi | Đáp |
| --- | --- |
| 1. (1)–(3) in gì? | `D` · `D` · `D` |
| 2. `C.f` không ghi `@Override`, vẫn là override? | Có: JVM ghép override theo **tên + descriptor** lúc dựng vtable.<br>`@Override` chỉ để javac kiểm tra, không vào `.class` |
| 3. Có cách nào để `C.f` là method **mới** cùng tên, không override `B.f`? | Không: trùng chữ ký luôn là override.<br>Muốn method riêng → đặt tên khác |
| 4. `C` viết `@Override String f(int x)` thì sao? | `error: method does not override or implement a method from a supertype`: khác tham số → overload, không phải override |
| 5. `A` có `private String h()`, `B` viết `String h()` — override? | Không: `B` không thấy `A.h` → method mới.<br>Code trong `A` gọi `h()` luôn chạy `A.h` |

```
vtable A        vtable B        vtable C        vtable D
5 f → A.f       5 f → B.f       5 f → C.f       5 f → D.f      ← cùng một ô, mỗi lớp ghi đè
(0–4 là method của Object, như C.1)
```

- Cả 3 biến cùng tra ô 5 trong vtable của object thật `D` → cùng ra `D`.
- Java chỉ có 2 kiểu "che", đều chọn theo kiểu khai báo (C.1): **field** và **`static` method**.
- ⭐ Bẫy kinh điển `@Override` bắt được: `public boolean equals(Money other)` → **overload**, không override `equals(Object)` → `HashSet` vẫn gọi `Object.equals` (so reference) — B.2.
  - Ghi `@Override` → javac báo lỗi ngay.
  - ⇒ Luôn ghi `@Override` khi định override.

## 2. Kiểu khai báo, object thật và vtable

```java
A a = new D();
// A        → kiểu khai báo của biến a (compile-time type): javac chỉ biết a là A
// new D()  → object thật kiểu D trên heap (runtime type), header có klass pointer trỏ tới Klass D
// a        → chỉ giữ reference (địa chỉ) tới object đó
```

| Bước | Dựa vào | Ví dụ |
| --- | --- | --- |
| Compile: được gọi gì, gọi method nào | kiểu khai báo `A` | `a.f()` → method `A.f` (→ ô 5).<br>Method chỉ có ở `D` thì `a.onlyInD()` lỗi `error: cannot find symbol` |
| Runtime: chạy code nào trong ô | object thật `D` | `a.getClass()` → `D`.<br>Ô 5 trong vtable `D` → `D.f` |

> ⭐ Câu để nhớ
> - **`Klass`** = bản mô tả kiểu trong Metaspace (một bản cho mỗi class, object chỉ giữ klass pointer).
> - **vtable** = mảng ô nằm trong `Klass`, mỗi ô là `Method*` của một method **virtual**.
> - Gọi virtual: **kiểu khai báo chọn method (→ chỉ số vtable), object thật chọn `Klass` để đọc ô đó.**

- "Static / dynamic dispatch" (C.1) lấy tên từ static type / runtime type: chọn method theo kiểu nào.
- Ô vtable chứa `Method*`, không chứa thẳng địa chỉ code: JVM nhảy tới điểm vào của method đó — code thông dịch hay code JIT tùy lúc.

## 3. Virtual mặc định: bẫy khi thư viện lên bản mới

- Thư viện bản 1.0: `Control` chưa có `validate`, `render` chỉ in `Control.render`.
- Bạn viết `MyButton.validate` để gửi form.
- Bản 2.0 thêm `validate()` (instance method → virtual sẵn) và gọi nó trong `render`.
- Nâng lên 2.0, không sửa dòng nào của mình:

```java
class Lab {
    public static void main(String[] args) {
        Control c = new MyButton();
        c.render();
    }
}

// Thư viện, bản 2.0 (bạn không sửa được)
class Control {
    public void render() {
        validate();                                    // 2.0 thêm: kiểm tra trước khi vẽ
        System.out.println("Control.render");
    }
    public void validate() { System.out.println("Control.validate"); }
}

// Code của bạn, viết từ thời 1.0 và không đụng tới khi nâng lên 2.0
class MyButton extends Control {
    public void validate() { System.out.println("MyButton.validate: submit form"); }
}
```

| Câu hỏi | Đáp |
| --- | --- |
| 1. Build lỗi, cảnh báo hay im lặng? `c.render()` in gì? | **Im lặng**: không lỗi, không cảnh báo.<br>In `MyButton.validate: submit form` rồi `Control.render` |
| 2. Không build lại `MyButton`, chỉ thay jar thư viện? | Vẫn vậy: JVM ghép override khi dựng vtable `MyButton` (cùng tên + descriptor), không cần javac |
| 3. `@Override` có cứu được không? | Không: `@Override` chỉ bắt chiều ngược lại (ghi `@Override` mà cha không có method đó).<br>Code viết từ 1.0 không thể có `@Override` cho method cha chưa tồn tại |

- (1): `MyButton.validate` cùng tên + descriptor + `public` → JVM coi là override → ghi đè ô `validate` trong vtable `MyButton`.
  - Trong `render`, `validate()` tra ô theo object thật `MyButton` → chạy code gửi form.
  - Mỗi lần vẽ nút lại gửi form; code của bạn không đổi một dòng.
- Đây là **fragile base class problem**: lớp cha đổi làm vỡ lớp con dù lớp con không làm gì sai (đào sâu ở D.3).
  - Thư viện gọi method của bạn với nghĩa "kiểm tra trước khi vẽ", trong khi method đó vốn để gửi form.
- javac chỉ cứu khi build lại **và** chữ ký lệch nhẹ:
  - Khác kiểu trả về → `error: validate() in MyButton cannot override validate() in Control` + `return type boolean is not compatible with void`.
  - Quyền truy cập hẹp hơn → `attempting to assign weaker access privileges; was public`.

| Thiết kế của Java | Hệ quả |
| --- | --- |
| Method **mặc định virtual** | Lớp con can thiệp được mọi chỗ cha không khóa.<br>Mỗi method không `final` là một **cam kết ngầm** tác giả lớp cha phải giữ (gọi khi nào, thứ tự nào) |
| Không có cách khai báo "method mới cùng tên" | Trùng chữ ký = override, kể cả trùng ngẫu nhiên |
| `@Override` tùy chọn | Chỉ bắt lỗi gõ sai / cha không có method đó |
| `final` method / `final class` / `sealed` | Cách duy nhất để lớp cha tự khóa |

- Vì sao: Java (1995) chọn đơn giản — mọi method override được, chi phí gọi virtual để JIT lo ([[C.2.2_Final_va_devirtualization]]).
- Cách phòng:
  - Tác giả thư viện: method không định cho override → `final`; class không định cho kế thừa → `final class` ("design and document for inheritance or else prohibit it" — Effective Java).
  - Bên dùng thư viện: ưu tiên composition thay vì kế thừa class của thư viện (D.3).

## 4. Tóm tắt C.2, C.2.1–C.2.3

| Khai báo | Ô vtable trong `Klass` | Ghi chú |
| --- | --- | --- |
| instance method thường | có ô; lớp con trùng chữ ký → ghi đè **cùng ô** | virtual mặc định; `@Override` chỉ để javac kiểm tra |
| `final` method | không mở ô mới (chỉ dùng lại ô nếu nó override method cha) | lớp con không override được (`overridden method is final`); JVM gọi thẳng |
| `final class` | — | không ai kế thừa (`cannot inherit from final`) → object thật luôn đúng kiểu đó |
| `sealed … permits` | — | chỉ các lớp con liệt kê được kế thừa; mỗi lớp con ghi `final` / `sealed` / `non-sealed` |
| `abstract` | có ô, **chưa có code** | lớp con concrete bắt buộc override; không `new` được |
| khai báo lại `abstract` method cha | giữ ô, bỏ code của cha | lớp con concrete bắt buộc viết lại |
| `static` method | không có ô | lớp con trùng chữ ký → che (hiding), chọn theo kiểu khai báo |
| `private` method | không có ô | lớp con không thấy; trùng tên ở lớp con = method mới |

- ⭐ vtable do **JVM** dựng lúc nạp / link class; javac chỉ ghi tên, descriptor, cờ (final, abstract…).
- ⭐ Gọi virtual: **javac chọn method theo kiểu khai báo**, JVM đọc ô tương ứng trong vtable của **object thật**.
- Java mặc định virtual + trùng chữ ký là override: linh hoạt, nhưng lớp cha phải chủ động khóa (`final`, `sealed`) và trùng tên ngẫu nhiên khi thư viện lên bản mới không có cảnh báo nào.
