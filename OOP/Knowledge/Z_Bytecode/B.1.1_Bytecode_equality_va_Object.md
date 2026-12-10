# B.1.1 Bytecode: `==`, `equals` và lớp cha `Object`

Liên quan: [[oop_learning_plan]] · Tách từ: [[B.1_Identity_va_equality]] · Nền: [[0.0.1_Doc_bytecode_may_stack]] · [[0.1.1_Bytecode_this_va_static]] (slot 0 = `this`)

> - `==` trên reference → javac sinh một lệnh so 2 địa chỉ (`if_acmpne` / `if_acmpeq`) — không gọi method nào, không có gì để chọn lúc chạy.
>   - `==` trên `int` → `if_icmpne` / `if_icmpeq`.
> - `equals` → `invokevirtual` kèm tham chiếu tượng trưng `Money.equals:(Ljava/lang/Object;)Z` (class lấy theo **kiểu khai báo** của receiver) hoặc `java/lang/Object.equals:(Ljava/lang/Object;)Z`.
>   - Lúc chạy JVM resolve ra **chỉ số vtable**, rồi theo klass pointer của object thật lấy code trong ô đó.
> - Class không ghi `extends` → javac ghi `super_class` = `java/lang/Object`.
>   - Constructor nào cũng `invokespecial java/lang/Object."<init>":()V` trước thân constructor.
> - Autobox `Integer` = `invokestatic Integer.valueOf`; literal = `ldc`; nối chuỗi có biến = `invokedynamic` → giải thích bẫy `==` của B.1 mục 4.

```java
class Lab {
    public static void main(String[] args) {
        var m1 = new Money(10);
        var m2 = new Money(10);
        Object o1 = m1, o2 = m2;

        System.out.println(m1 == m2);          // (1) false
        System.out.println(m1.equals(m2));     // (2) true
        System.out.println(o1 == o2);          // (3) false
        System.out.println(o1.equals(o2));     // (4) true
    }
}

class Money {
    final int amount;
    Money(int amount) { this.amount = amount; }

    @Override
    public boolean equals(Object obj) {
        return obj instanceof Money m && m.amount == amount;
    }

    @Override
    public int hashCode() { return Integer.hashCode(amount); }
}
```

Đọc bằng `javap -c -p`, bỏ chỉ số constant pool.
- `main` là `static` → slot 0 = `args`, `m1` = slot 1, `m2` = 2, `o1` = 3, `o2` = 4.

## 1. (1), (3): `==` → `if_acmpne`
(1) `System.out.println(m1 == m2)`:

| Lệnh | Stack sau lệnh | Ghi chú |
| --- | --- | --- |
| `getstatic // Field java/lang/System.out:Ljava/io/PrintStream;` | `[out]` | receiver của `println` đẩy trước |
| `aload_1` | `[out, m1]` | |
| `aload_2` | `[out, m1, m2]` | |
| `if_acmpne L_false` | `[out]` | lấy 2 reference, so **địa chỉ**: khác → nhảy `L_false`.<br>Ở đây 2 object khác nhau → nhảy |
| `iconst_1` | — | nhánh "bằng" — bị nhảy qua |
| `goto L_end` | — | bị nhảy qua |
| `L_false: iconst_0` | `[out, 0]` | `false` — JVM biểu diễn `boolean` bằng `int` 0 / 1 |
| `L_end: invokevirtual // Method java/io/PrintStream.println:(Z)V` | `[]` | `Z` = `boolean` |

(3) `o1 == o2` ra **đúng các lệnh đó** (`aload_3`, `aload 4`, `if_acmpne`) dù khai báo `Object`.

- ⭐ `==` không phụ thuộc kiểu khai báo: reference nào cũng ra lệnh so địa chỉ, không có method nào được gọi.
  - C#: class có `operator ==` thì IL ghi `call op_Equality` — Java không bao giờ gọi method cho `==`.
- javac sinh điều kiện **ngược**: `==` → `if_acmpne` (nhảy sang nhánh `false`), đi thẳng là nhánh `true`.
  - `if (m1 != m2)` thì ngược lại → `if_acmpeq`.

| `a == b` khi `a`, `b` là | Lệnh javac sinh |
| --- | --- |
| reference | `if_acmpne` / `if_acmpeq` |
| `int`, `short`, `byte`, `char`, `boolean` | `if_icmpne` / `if_icmpeq` |
| `long` | `lcmp` rồi `ifne` / `ifeq` |
| `double` / `float` | `dcmpl` / `fcmpl` rồi `ifne` / `ifeq` |
| một bên là `null` | `ifnonnull` / `ifnull` |
| `Integer` và `int` | `invokevirtual Integer.intValue:()I` (unbox) rồi `if_icmpne` |

## 2. (2), (4): `equals` → `invokevirtual`
(4) `System.out.println(o1.equals(o2))`:

| Lệnh | Stack sau lệnh | Ghi chú |
| --- | --- | --- |
| `getstatic // Field java/lang/System.out:Ljava/io/PrintStream;` | `[out]` | |
| `aload_3` | `[out, o1]` | receiver → thành `this` (slot 0) của `equals` |
| `aload 4` | `[out, o1, o2]` | tham số `obj` |
| `invokevirtual // Method java/lang/Object.equals:(Ljava/lang/Object;)Z` | `[out, 1]` | lúc chạy: klass pointer của `o1` → `Klass` `Money` → ô vtable `equals` → `Money.equals` → `1` (true) |
| `invokevirtual // Method java/io/PrintStream.println:(Z)V` | `[]` | |

(2) `m1.equals(m2)`:

| Lệnh | Stack sau lệnh | Ghi chú |
| --- | --- | --- |
| `getstatic // Field java/lang/System.out:Ljava/io/PrintStream;` | `[out]` | |
| `aload_1` | `[out, m1]` | |
| `aload_2` | `[out, m1, m2]` | |
| `invokevirtual // Method Money.equals:(Ljava/lang/Object;)Z` | `[out, 1]` | class lấy theo **kiểu khai báo** của `m1` (`Money`).<br>Descriptor vẫn `(Ljava/lang/Object;)Z` — method thật nhận `Object` |
| `invokevirtual // Method java/io/PrintStream.println:(Z)V` | `[]` | |

- ⭐ Lần đầu chạy, JVM **resolve** `Money.equals:(…)Z` hay `Object.equals:(…)Z` đều ra **cùng một chỉ số vtable** — ô do `Object` tạo, `Money` ghi đè — rồi cache lại.
  - Mỗi lần chạy: lấy code ở ô đó trong vtable của **class thật** (C.1).
- Method thừa kế nguyên từ `Object` (không override) → javac ghi `java/lang/Object` thay vì kiểu khai báo.
  - Vd `m1.getClass()` → `invokevirtual // Method java/lang/Object.getClass:()Ljava/lang/Class;`.
- Overload `equals(Point)` (B.2 mục 6) có descriptor `(LPoint;)Z` → method khác, ô vtable mới.
  - Code của `HashMap` ghi `java/lang/Object.equals:(Ljava/lang/Object;)Z` → không bao giờ tới `equals(Point)`.
- `Objects.equals(a, b)` → `invokestatic // Method java/util/Objects.equals:(Ljava/lang/Object;Ljava/lang/Object;)Z` — gọi thẳng, bên trong mới `invokevirtual equals`.
- So sánh: `==` chỉ 1 lệnh so, không gọi gì; `equals` luôn đi qua vtable.

Bên trong `Money.equals` — `obj instanceof Money m && m.amount == amount` (slot 1 = `obj`, slot 2 = `m`):

| Lệnh | Stack sau lệnh | Ghi chú |
| --- | --- | --- |
| `aload_1` | `[obj]` | |
| `instanceof // class Money` | `[1]` | `obj` là `Money` (hoặc lớp con) → `1`; `null` → `0` |
| `ifeq L_false` | `[]` | `0` → trả `false` |
| `aload_1` | `[obj]` | |
| `checkcast // class Money` | `[obj]` | kiểu trên stack thành `Money` (C.6) |
| `astore_2` | `[]` | `m = obj` |
| `aload_2` | `[m]` | |
| `getfield // Field amount:I` | `[10]` | `m.amount` |
| `aload_0` | `[10, this]` | |
| `getfield // Field amount:I` | `[10, 10]` | `this.amount` |
| `if_icmpne L_false` | `[]` | `==` trên `int` → so **giá trị** |
| `iconst_1` | `[1]` | |
| `goto L_end` | `[1]` | |
| `L_false: iconst_0` | — | bị nhảy qua (chỉ chạy khi một điều kiện sai) |
| `L_end: ireturn` | | trả `1` = `true` |

## 3. Lớp cha ngầm
`javap -v Money` (rút gọn):
```
class Money
  major version: 65                        // Java 21
  flags: (0x0020) ACC_SUPER
  this_class: // Money
  super_class: // java/lang/Object         ← javac tự ghi
  ...
  public boolean equals(java.lang.Object);
    descriptor: (Ljava/lang/Object;)Z
    flags: (0x0001) ACC_PUBLIC              // không có cờ "virtual" / "override"
```
- Không có `ACC_PUBLIC` ở class: `class Money` không ghi `public` → package-private (0.3).
- `ACC_SUPER`: javac luôn bật cho class — cờ lịch sử, JVM hiện đại coi như luôn có.
- Không có cờ nào nghĩa là "virtual" hay "override":
  - Method không `static` / `private` / `final` (và không phải constructor) là virtual sẵn.
  - Lúc link class, HotSpot thấy method cùng **tên + descriptor** với một ô vtable của lớp cha (và được phép truy cập) → ghi code mới vào **đúng chỉ số đó**; method mới thì nối ô mới ở cuối (C.1).
- `@Override` không có trong `.class` — annotation `@Retention(SOURCE)`, chỉ javac dùng để kiểm tra.

## 4. Constructor gọi `Object."<init>"` trước
`Money(int amount) { this.amount = amount; }`:

| Lệnh | Stack sau lệnh | Ghi chú |
| --- | --- | --- |
| `aload_0` | `[this]` | |
| `invokespecial // Method java/lang/Object."<init>":()V` | `[]` | constructor cha chạy **trước** thân constructor (C.4).<br>`invokespecial` = gọi thẳng, không tra vtable |
| `aload_0` | `[this]` | |
| `iload_1` | `[this, 10]` | slot 1 = `amount`, vì slot 0 là `this` |
| `putfield // Field amount:I` | `[]` | `this.amount = 10` |
| `return` | | |

Bên gọi `new Money(10)` (trong `main`):

| Lệnh | Stack sau lệnh | Ghi chú |
| --- | --- | --- |
| `new // class Money` | `[ref]` | cấp phát object, field = giá trị mặc định (`0`), **chưa** chạy constructor |
| `dup` | `[ref, ref]` | 1 bản làm `this` cho constructor, 1 bản giữ lại |
| `bipush 10` | `[ref, ref, 10]` | |
| `invokespecial // Method Money."<init>":(I)V` | `[ref]` | `<init>` = tên constructor trong bytecode, `V` = `void` |
| `astore_1` | `[]` | `m1 = ref` |

## 5. Bẫy `==` của `Integer` và `String`
```java
class Lab {
    public static void main(String[] args) {
        Integer a = 127, b = 127;
        System.out.println(a == b);       // true
        String s = "hello";
        String t = new String("hello");
        String part = "hel";
        String u = part + "lo";
        String v = "hel" + "lo";
    }
}
```
Slot: 0 = `args`, `a` = 1, `b` = 2, `s` = 3, `t` = 4, `part` = 5, `u` = 6, `v` = 7.

| Lệnh | Stack sau lệnh | Ghi chú |
| --- | --- | --- |
| `bipush 127` | `[127]` | `Integer a = 127` |
| `invokestatic // Method java/lang/Integer.valueOf:(I)Ljava/lang/Integer;` | `[hộp127]` | autobox = gọi `valueOf` → -128..127 lấy hộp có sẵn trong cache (A.4) |
| `astore_1` | `[]` | `b` y hệt → `valueOf(127)` trả **cùng hộp** |
| … `aload_1`, `aload_2`, `if_acmpne` … | | `a == b` so reference như mục 1 → cùng hộp → `true`.<br>Với `128`: mỗi `valueOf` tạo hộp mới → `false` |
| `ldc // String hello` | `["hello"]` | `String s = "hello"`: literal → object trong **string pool** |
| `astore_3` | `[]` | |
| `new // class java/lang/String` | `[ref]` | `new String("hello")`: object **mới** |
| `dup` | `[ref, ref]` | |
| `ldc // String hello` | `[ref, ref, "hello"]` | đối số là chính literal trong pool |
| `invokespecial // Method java/lang/String."<init>":(Ljava/lang/String;)V` | `[ref]` | |
| `astore 4` | `[]` | `t` ≠ `s` về identity |
| `ldc // String hel` | `["hel"]` | |
| `astore 5` | `[]` | `part` |
| `aload 5` | `[part]` | |
| `invokedynamic // InvokeDynamic #0:makeConcatWithConstants:(Ljava/lang/String;)Ljava/lang/String;` | `[ref mới]` | `part + "lo"`: nối **lúc chạy** (JDK 9+), mẫu `"\u0001lo"` (`\u0001` = chỗ chèn `part`) → object mới, không vào pool |
| `astore 6` | `[]` | `u` |
| `ldc // String hello` | `["hello"]` | `"hel" + "lo"`: javac **gộp hằng** lúc compile → chính literal `"hello"` |
| `astore 7` | `[]` | `v` cùng object với `s` |
| `return` | | |

- ⭐ `==` vẫn chỉ là `if_acmpne` — "lúc `true` lúc `false`" do **cách tạo object** (cache, pool, `new`, nối lúc chạy), không do `==`.
- `invokedynamic`: lần đầu chạy, JVM gọi `StringConcatFactory` dựng sẵn code nối cho đúng mẫu này, các lần sau gọi thẳng code đó.
