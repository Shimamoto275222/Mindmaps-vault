# C.1 Static dispatch và dynamic dispatch

Liên quan: [[oop_learning_plan]] · Trước: [[B.5_Record]] · Sau: [[C.2_Virtual_mac_dinh_final_abstract]] · Nền: [[B.1_Identity_va_equality]] (`==` cố định, `equals` virtual) · Bytecode: [[C.1.1_Bytecode_invokevirtual_invokespecial]]

> - Gọi method gồm 2 bước:
>   - **Lúc compile**: javac tìm method theo **kiểu khai báo** của biến (không có thì leo lên lớp cha gần nhất) và chốt method đó (tên + kiểu tham số).
>   - Method **không virtual** (`static`, `private`, constructor) → xong, chính nó sẽ chạy (**static dispatch**).
>   - Method **virtual** — mặc định là mọi instance method không `static` / `private` / `final` → nó chỉ cho biết **ô vtable** nào; **lúc chạy** JVM theo klass pointer của **object thật** tới `Klass`, gọi method nằm trong ô đó (**dynamic dispatch**).
>   - Method `final`: không ai override được → JVM gọi thẳng như method không virtual (C.2).
> - Field **không đa hình**: `a.name` lấy field theo kiểu khai báo, giống `static` method.
> - Kiểu khai báo quyết định *gọi method nào*; object thật chỉ có tiếng nói khi method là virtual.

```java
class Lab {
    public static void main(String[] args) {
        Animal a = new Dog();
        Dog d = new Dog();

        System.out.println(a.name);      // (1) Animal
        System.out.println(a.sound());   // (2) Woof
        System.out.println(d.name);      // (3) Dog
        d.introduce();                   // (4) Animal says Woof
        System.out.println(a.kind());    // (5) Animal
    }
}

class Animal {
    String name = "Animal";
    static String kind() { return "Animal"; }                          // static: không virtual
    String sound() { return "..."; }                                   // instance: virtual mặc định
    void introduce() { System.out.println(name + " says " + sound()); }
}

class Dog extends Animal {
    String name = "Dog";                                               // field trùng tên: che field của Animal
    static String kind() { return "Dog"; }                             // static trùng chữ ký: che (hiding), không override
    @Override String sound() { return "Woof"; }
}
```

| Câu hỏi | Đáp |
| --- | --- |
| 1. (1)–(5) in gì? | `Animal` · `Woof` · `Dog` · `Animal says Woof` · `Animal` |
| 2. Mỗi dòng chọn lúc nào, dựa vào gì? | Field, `static` method → lúc compile, theo **kiểu khai báo**.<br>Instance method → lúc chạy, theo **klass pointer của object thật** |
| 3. Object `Dog` có mấy field `name`? | **2**: `Animal.name` và `Dog.name` nằm cạnh nhau trong object.<br>Biến khai báo `Animal` đọc ô của `Animal`, biến `Dog` đọc ô của `Dog` |
| 4. `Klass` của `Dog` có trỏ tới `Klass` của `Animal`? | Có (con trỏ **super**), nhưng gọi virtual **không** leo theo nó: vtable của cha đã chép sẵn vào `Dog` |
| 5. Bytecode có ghi sẵn chỉ số vtable? | Không: javac chỉ ghi tham chiếu tượng trưng (class + tên + descriptor).<br>JVM **resolve** lần đầu chạy ra chỉ số vtable rồi cache lại — [[C.1.1_Bytecode_invokevirtual_invokespecial]] |
| 6. Cha có method thường thì con bắt buộc override? | Không: không override thì ô giữ method của cha.<br>Muốn ép → `abstract` (mục 5) |
| 7. Cha khai báo `final String sound()`, con override được không? | Không: `error: sound() in Dog cannot override sound() in Animal` + `overridden method is final` |
| 8. `Animal n = null;` rồi `n.sound()` và `n.kind()`? | `n.sound()` → **NullPointerException**.<br>`n.kind()` → in `Animal`: `static` không cần object, chỉ dùng kiểu khai báo của `n` |
| 9. Method không virtual cất ở đâu? | Mọi method có một **`Method*`** (Metaspace, cạnh `Klass`).<br>Không virtual → không có ô vtable: resolve ra thẳng `Method*`, JIT gọi thẳng / inline — [[0.1_Class_va_object]] |

## 1. Chọn method: 2 bước
1. **Compile (mọi method, mọi field)**: tìm theo tên + tham số, bắt đầu từ **kiểu khai báo**; kiểu đó không khai báo thì leo lên cha **gần nhất** có khai báo.
   - Bước này chưa quan tâm method có virtual hay không.
   - Field dừng luôn ở bước này.
2. Method tìm được:
   - `static` / `private` / `final` → gọi đúng method đó. Object thật không ảnh hưởng.
   - instance method còn lại (virtual) → chỉ dùng để biết **ô vtable**; lúc chạy lấy ô đó trong `Klass` của **object thật**.

| Biểu thức | javac tìm được | Virtual? | Chạy / đọc |
| --- | --- | --- | --- |
| (1) `a.name` — khai báo `Animal` | field `Animal.name` | không (field) | `"Animal"` |
| (2) `a.sound()` — khai báo `Animal` | `Animal.sound` | có | ô `sound` của `Dog` → `Dog.sound` |
| (3) `d.name` — khai báo `Dog` | field `Dog.name` | không (field) | `"Dog"` |
| (5) `a.kind()` — khai báo `Animal` | `Animal.kind` (`static`) | không | `Animal.kind` |
| `d.kind()` — khai báo `Dog` | `Dog.kind` | không | `Dog.kind` |
| `d.name` nếu `Dog` **không** khai báo `name` | `Animal.name` (cha gần nhất) | không | `"Animal"` |

- (2) cùng cơ chế với `o1.equals(o2)` ở B.1: biến khai báo kiểu cha, method virtual → vẫn tới bản của object thật.
- Java chỉ "che" ở 2 chỗ: **field** và **`static` method** (hiding) → chọn theo kiểu khai báo.
  - Instance method trùng chữ ký ở lớp con luôn là override (C.2).
- Gọi `static` qua biến (`a.kind()`) compile được nhưng dễ đọc nhầm là đa hình → luôn gọi qua tên class (`Animal.kind()`).
- C#: method mặc định không virtual, lớp con che bằng `new`; Java không có instance method "không virtual để che".

## 2. Vì sao (4) ra `Animal says Woof`
- `introduce` nằm trong `Animal`, **compile một lần** cùng `Animal`. Lúc đó `this` có kiểu `Animal`:
  - `name` → field, chốt cứng `Animal.name`.
    - `Dog.name` là field **khác hẳn**, `Animal` không biết tới nó.
  - `sound()` virtual → tra ô vtable theo object thật → `Woof`.
- ⭐ Gọi qua biến `Dog` (`d.introduce()`) không đổi gì: **bên trong method của cha, `this` có kiểu khai báo là cha**.
- Muốn in tên theo object thật → đọc qua method (`name()` override được) thay vì đọc field: field không đa hình, method thì có.

## 3. Klass và vtable
```
vtable Object               vtable Animal                     vtable Dog
0 equals   → Object         0 equals    → Object              0 equals    → Object
1 hashCode → Object         1 hashCode  → Object              1 hashCode  → Object
2 toString → Object         2 toString  → Object              2 toString  → Object
3 clone    → Object         3 clone     → Object              3 clone     → Object
4 finalize → Object         4 finalize  → Object              4 finalize  → Object
                            5 sound     → Animal.sound        5 sound     → Dog.sound          ← override ghi đè
                            6 introduce → Animal.introduce    6 introduce → Animal.introduce
(chỉ số để minh họa)        (kind static → không có ô)
```

- ⭐ vtable do **JVM dựng lúc nạp / link class** — không phải javac.
  - javac chỉ ghi tên, descriptor, cờ (static, private, final…) vào `.class`.
- `Klass` (InstanceKlass) là **của class**, nằm trong **Metaspace**; mỗi object chỉ có klass pointer trong header trỏ tới nó.
- vtable nằm **ngay trong** `InstanceKlass` (gắn ở cuối), mỗi ô chứa một `Method*`.
- `introduce` cũng có ô: mọi instance method không `static` / `private` / `final` đều virtual, kể cả method không ai override.

Các bước dựng vtable của `Dog`:
1. Chép vtable của `Animal`, **giữ nguyên chỉ số**.
2. Method override (cùng tên + descriptor) → ghi đè vào ô cũ (ô 5 → `Dog.sound`).
3. Method virtual mới của `Dog` (nếu có) → nối ô 7, 8… vào cuối.

- ⭐ Một method virtual nằm ở **cùng chỉ số** trong mọi lớp con → code gọi `a.sound()` chỉ cần `object → klass pointer → Klass → ô 5 → gọi`.
  - Không cần biết object thật (kể cả lớp con viết sau, nạp sau).
  - Không leo chuỗi cha.
  - Chi phí như nhau dù kế thừa sâu tới đâu.
- Method `static`, `private`, constructor, method `final` không override gì → **không có ô**: lời gọi resolve thẳng ra `Method*`.
- ⭐ Tra vtable chỉ tốn vài lệnh; cái mất thật là **không inline** được. JIT của HotSpot gỡ bằng:
  - **CHA** (class hierarchy analysis): method chưa bị lớp con nào (trong các class đang nạp) override → gọi thẳng + inline; sau này nạp lớp con override → bỏ code đã dịch (deoptimize), dịch lại.
  - **Inline cache**: chỗ gọi nhớ klass gặp lần trước + method tương ứng → lần sau so klass rồi nhảy thẳng; gặp quá nhiều klass (megamorphic) mới tra vtable.
  - Vai trò của `final` trong chuyện này: C.2 mục 5.
- Con trỏ **super** dùng cho: reflection `Dog.class.getSuperclass()`, dựng vtable lớp con (bước 1).
  - **Không** dùng khi gọi virtual method.
  - Kiểm tra kiểu `instanceof` / ép kiểu (C.6) cũng không leo chuỗi: `Klass` giữ sẵn bảng tổ tiên theo độ sâu (`_primary_supers`, 8 tầng đầu) → so 1 ô; interface hoặc cây sâu hơn → dò danh sách phụ `_secondary_supers`.
- Gọi qua biến kiểu interface không dùng vtable mà dùng **itable** (D.1.1).

## 4. Gọi trên biến null
- ⭐ Gọi instance method trên biến `null` → **NullPointerException** ngay chỗ gọi, kể cả method `final`, không đọc field nào.
  - Lệnh gọi instance method của JVM luôn kiểm tra receiver khác null trước khi chạy.
- Từ JDK 14, thông báo nói rõ method nào được gọi và biến nào đang null (helpful NullPointerException).
- Gọi `static` method qua biến `null` (`n.kind()`) → **không** lỗi: static không cần object.
- Lợi ích:
  - Lỗi nổ đúng chỗ gây ra.
  - Sau này method đọc thêm field hay bị override, bên gọi vẫn ném lỗi như cũ.
- Code JIT thường không so null bằng lệnh riêng: cứ đọc klass pointer, địa chỉ 0 gây lỗi trang → JVM bắt và đổi thành NPE (implicit null check).
- Bytecode của các lời gọi: [[C.1.1_Bytecode_invokevirtual_invokespecial]].

## 5. Lớp con override được khi nào
| Method của lớp cha | Lớp con override? |
| --- | --- |
| instance method thường (không đánh dấu gì) | ✅ không bắt buộc.<br>Không override → ô giữ method cha |
| `abstract` | ✅ **bắt buộc** (lớp con không abstract).<br>Thiếu → `error: Cat is not abstract and does not override abstract method name() in Animal` |
| `final` | ❌ `error: … cannot override …` + `overridden method is final` |
| `static` | ❌ không override, chỉ che: lớp con viết `static` trùng chữ ký → method riêng, chọn theo kiểu khai báo.<br>Lớp con viết instance method trùng chữ ký → `error: … cannot override …` + `overridden method is static` |
| `private` | ❌ lớp con không thấy → method trùng tên ở lớp con là method **mới**.<br>Code trong lớp cha gọi method đó luôn chạy bản của cha |

```java
class Lab {
    public static void main(String[] args) {
        Animal c = new Cat();
        System.out.println(c.sound());   // "..." — Cat không override → ô giữ Animal.sound
        System.out.println(c.name());    // "Cat"
    }
}

abstract class Animal {
    String sound() { return "..."; }   // có thân, lớp con override hay không tùy
    abstract String name();            // không thân, lớp con bắt buộc override; class phải abstract
}

class Cat extends Animal {
    @Override String name() { return "Cat"; }   // bỏ dòng này → error: Cat is not abstract and does not override abstract method name() in Animal
}
```

- `@Override` không bắt buộc, chỉ để javac kiểm tra: viết sai tên / tham số mà có `@Override` → `error: method does not override or implement a method from a supertype` (C.2).
- ⭐ Java: **lớp con** override được mọi method cha không khóa → cha muốn giữ behavior phải tự ghi `final` (C.2).
- C#: lớp cha phải mở bằng `virtual` thì lớp con mới override được.
