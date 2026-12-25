# C.1.1 Bytecode: `invokevirtual` và `invokespecial`

Liên quan: [[oop_learning_plan]] · Tách từ: [[C.1_Static_dispatch_va_dynamic_dispatch]] · Nền: [[0.0.1_Doc_bytecode_may_stack]] · [[B.1.1_Bytecode_equality_va_Object]] (`invokevirtual Object.equals`)

> - JVM có 5 lệnh gọi method: `invokevirtual`, `invokespecial`, `invokestatic`, `invokeinterface`, `invokedynamic`.
> - Instance method của class → **`invokevirtual`**, kể cả method `final`, kể cả gọi trên `this`: kiểm tra receiver khác null → tra vtable theo object thật (method `final` thì gọi thẳng).
> - `invokespecial` **không** tra vtable theo object thật: constructor `<init>` (gọi đúng method ghi trong lệnh), `super.m()` (tìm từ lớp cha trực tiếp lần lên — method chạy có thể khác method ghi trong lệnh, mục 5).
> - javac ghi tham chiếu tượng trưng `Animal.sound:()Ljava/lang/String;`, class lấy theo **kiểu khai báo** của receiver; JVM resolve lần đầu ra `Method*` / chỉ số vtable rồi cache lại.
> - Có tra vtable hay không còn do **method**: `final` / `private` / `static` không có ô vtable riêng → JVM gọi thẳng.

## 1. 5 lệnh gọi

| Lệnh | Dùng cho | Kiểm tra receiver null | Tra vtable |
| --- | --- | --- | --- |
| `invokevirtual` | instance method của class (kể cả `final`, kể cả gọi trên `this`) | ✅ null → **NullPointerException** | ✅ theo klass pointer của object thật.<br>Method `final` → gọi thẳng |
| `invokespecial` | constructor `<init>`, `super.m()` | ✅ | ❌ không theo object thật.<br>`super.m()`: tìm từ lớp cha trực tiếp lần lên |
| `invokestatic` | `static` method | không có receiver | ❌ |
| `invokeinterface` | method gọi qua biến kiểu interface | ✅ | dùng itable (D.1.1) |
| `invokedynamic` | lambda, method reference, nối chuỗi `+` (JDK 9+) | — | lần đầu chạy "bootstrap method" để dựng điểm gọi, sau đó gọi thẳng |

```java
class Lab {
    public static void main(String[] args) {
        Animal a = new Dog();               // (a)
        Dog d = new Dog();
        Animal n = null;

        a.sound();                          // (b)
        d.sound();                          // (c)
        a.tag();                            // (d)
        n.kind();                           // (e) static qua biến null: không lỗi
        n.sound();                          // (f) NullPointerException
    }
}

class Animal {
    String name = "Animal";
    static String kind() { return "Animal"; }
    String sound() { return "..."; }
    final String tag() { return "#" + name; }
    void introduce() { System.out.println(name + " says " + sound()); }   // (g)
}

class Dog extends Animal {
    String name = "Dog";
    @Override String sound() { return "Woof"; }
    String callSuper() { return super.sound(); }                          // (h)
}
```

| Lời gọi | Lệnh | Vì sao |
| --- | --- | --- |
| (a) `new Dog()` | `new` + `dup` + `invokespecial Dog."<init>":()V` | constructor: gọi thẳng, không tra vtable |
| (b) `a.sound()` | `invokevirtual Animal.sound:()Ljava/lang/String;` | kiểm tra null + tra vtable |
| (c) `d.sound()`, khai báo `Dog` | `invokevirtual Dog.sound:()Ljava/lang/String;` | ghi class theo **kiểu khai báo** của receiver |
| (d) `a.tag()`, `tag` là `final` | `invokevirtual Animal.tag:()Ljava/lang/String;` | vẫn `invokevirtual`; JVM thấy `final` → gọi thẳng |
| (e) `n.kind()`, `n` = null | `invokestatic Animal.kind:()Ljava/lang/String;` | static: không cần object → không NPE |
| (f) `n.sound()`, `n` = null | `invokevirtual Animal.sound:()Ljava/lang/String;` | receiver null → **NullPointerException** |
| (g) `sound()` trong `introduce` | `invokevirtual Animal.sound:()Ljava/lang/String;` | gọi trên `this` vẫn phải tra vtable: object thật có thể là lớp con |
| (g) `name` trong `introduce` | `getfield Animal.name:Ljava/lang/String;` | field: chốt theo class ghi trong lệnh, không tra gì |
| (h) `super.sound()` | `invokespecial Animal.sound:()Ljava/lang/String;` | **không được** tra vtable của object thật (mục 5) |

## 2. (f) Gọi trên null

| Lệnh | Stack sau lệnh | Ghi chú |
| --- | --- | --- |
| `aload_3` | `[null]` | biến `n` (ô 0 là `args` của `main`, ô 1–2 là `a`, `d`) |
| `invokevirtual` `// Method Animal.sound:()Ljava/lang/String;` | | receiver null → ném **NullPointerException**; `Animal.sound` không chạy |

- Không có lệnh so null riêng: kiểm tra nằm trong chính lệnh gọi instance method.
- Code JIT thường để việc đọc klass pointer ở địa chỉ 0 gây lỗi trang → JVM bắt và đổi thành NPE (implicit null check).
- JDK 14+: thông báo NPE nêu rõ method được gọi và biến đang null (helpful NullPointerException, JEP 358).

## 3. (c) Virtual qua biến lớp con

| Lệnh | Stack sau lệnh | Ghi chú |
| --- | --- | --- |
| `aload_2` | `[d]` | receiver |
| `invokevirtual` `// Method Dog.sound:()Ljava/lang/String;` | `["Woof"]` | kiểm tra `d` khác null → klass pointer → `Klass` `Dog` → ô vtable `sound` → `Dog.sound` |
| `pop` | `[]` | bỏ kết quả không dùng |

- javac ghi `Dog.sound` (kiểu khai báo của `d`), không ghi class khai báo method gốc.
- Resolve lần đầu: tìm `sound:()Ljava/lang/String;` trong `Dog` → không thấy thì tìm lên `Animal`… → ra `Method*` + chỉ số vtable, lưu vào constant pool cache.
  - Vì vậy `Dog` không override `sound` thì bytecode vẫn ghi `Dog.sound`.
- Descriptor `()Ljava/lang/String;` = không tham số, trả `String` → đổi kiểu trả về cũng làm lời gọi cũ không resolve được (`NoSuchMethodError`, C.3 mục 6).

## 4. (g) Bên trong `introduce`

| Lệnh | Stack sau lệnh | Ghi chú |
| --- | --- | --- |
| `getstatic` `// Field java/lang/System.out:Ljava/io/PrintStream;` | `[out]` | |
| `aload_0` | `[out, this]` | |
| `getfield` `// Field Animal.name:Ljava/lang/String;` | `[out, "Animal"]` | field chốt theo class ghi trong lệnh → object `Dog` vẫn đọc ô `name` của `Animal` |
| `aload_0` | `[out, "Animal", this]` | |
| `invokevirtual` `// Method Animal.sound:()Ljava/lang/String;` | `[out, "Animal", "Woof"]` | object thật là `Dog` → `Dog.sound` |
| `invokedynamic` `// InvokeDynamic makeConcatWithConstants:(Ljava/lang/String;Ljava/lang/String;)Ljava/lang/String;` | `[out, "Animal says Woof"]` | nối chuỗi (JDK 9+), hằng `" says "` nằm sẵn trong công thức nối |
| `invokevirtual` `// Method java/io/PrintStream.println:(Ljava/lang/String;)V` | `[]` | |
| `return` | | |

- Field không có vtable: `getfield` chỉ đọc ô ở vị trí cố định của field `Animal.name` trong object → field không đa hình (C.1 mục 2).
- Nối chuỗi `+` từ JDK 9 không còn sinh `StringBuilder` mà dùng `invokedynamic` tới `StringConcatFactory`: lần đầu dựng cách nối, các lần sau gọi thẳng.

## 5. (h) `super.sound()` và `super()`

| Lệnh | Stack sau lệnh | Ghi chú |
| --- | --- | --- |
| `aload_0` | `[this]` | |
| `invokespecial` `// Method Animal.sound:()Ljava/lang/String;` | `["..."]` | chạy `Animal.sound`, không tra vtable của object `Dog` |
| `areturn` | | |

- ⭐ Mẫu hay gặp `@Override String sound() { return super.sound() + "!"; }` — nếu `super.sound()` là `invokevirtual`, tra vtable của object `Dog` → lại vào `Dog.sound` → **đệ quy vô hạn** (`StackOverflowError`).
  - Nên `super.m()` luôn là `invokespecial`.

### Lớp cha trực tiếp không tự viết method

```java
class A { void f() { System.out.println("A.f"); } }
class B extends A { }                                   // B không tự viết f
class C extends B { void g() { super.f(); } }           // invokespecial B.f:()V
class D extends C { @Override void f() { System.out.println("D.f"); } }

new D().g();   // A.f
```

- javac ghi cố định **lớp cha trực tiếp** `B.f` (vì `C extends B`), dù `B` không có `f`.
- JVM tìm `f` từ `B` lần lên → gặp `A.f` → chạy `A.f`; resolve lần đầu rồi cache, các lần sau gọi thẳng `A.f`.
- Object thật là `D`, có override `f`, nhưng không được chọn → kết quả không phụ thuộc kiểu thật, biết trước từ lúc compile.
- ⇒ "Gọi thẳng method ghi trong lệnh" chỉ đúng với constructor; với `super.m()` method ghi trong lệnh (`B.f`) có thể khác method chạy (`A.f`).

### Constructor `Dog()`: `super()` trước, field initializer sau

| Lệnh | Stack sau lệnh | Ghi chú |
| --- | --- | --- |
| `aload_0` | `[this]` | |
| `invokespecial` `// Method Animal."<init>":()V` | `[]` | constructor cha chạy **trước** (javac tự thêm `super()`) |
| `aload_0` | `[this]` | |
| `ldc` `// String Dog` | `[this, "Dog"]` | |
| `putfield` `// Field Dog.name:Ljava/lang/String;` | `[]` | field initializer `name = "Dog"` chạy **sau** `super()` (C.4) |
| `return` | | |

## 6. Cờ của method trong class file

```
// javap -v Animal (rút gọn)
java.lang.String sound();
  descriptor: ()Ljava/lang/String;
  flags: (0x0000)
final java.lang.String tag();
  descriptor: ()Ljava/lang/String;
  flags: (0x0010) ACC_FINAL
static java.lang.String kind();
  descriptor: ()Ljava/lang/String;
  flags: (0x0008) ACC_STATIC
```

- Không có cờ "virtual" hay "override": virtual là mặc định.
- Override do JVM tự ghép lúc dựng vtable `Dog`: cùng tên + descriptor, method cha không `private` / `static` và lớp con truy cập được.
- `@Override` có `@Retention(RetentionPolicy.SOURCE)` → không vào `.class`; javac kiểm tra xong là bỏ.
- Cờ quyết định có ô vtable hay không:
  - `ACC_STATIC`, `ACC_PRIVATE`, constructor → không có ô.
  - `ACC_FINAL` → không mở ô mới; chỉ dùng lại ô của cha nếu nó override method cha.

## 7. javac chọn lệnh nào

| Trường hợp | Lệnh |
| --- | --- |
| instance method của class, gọi trên biến hay `this`, kể cả `final` | `invokevirtual` |
| method khai báo trong interface, gọi qua biến kiểu interface | `invokeinterface` |
| constructor (`new X()`, `super(...)`, `this(...)`) | `invokespecial` |
| `super.m()` | `invokespecial` |
| `static` method (kể cả gọi qua biến) | `invokestatic` |
| method `private` gọi trong class | `invokevirtual` (từ JDK 11, nestmates); JVM vẫn gọi thẳng `Method*` vì method `private` không có ô vtable |
| lambda, method reference, nối chuỗi `+` | `invokedynamic` |
