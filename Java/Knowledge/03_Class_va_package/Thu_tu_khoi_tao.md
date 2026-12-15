# Thu_tu_khoi_tao

Liên quan: [[core_java_practice_plan]] · chi tiết, `this(...)`, thời điểm khởi tạo class: [[C.4_Thu_tu_khoi_tao]] · static / instance: [[0.1_Class_va_object]] · Load / Link / Initialize: [[0.0_Tu_code_Java_toi_luc_chay]]

```java
class Lab {
    public static void main(String[] args) {
        new Child();
        System.out.println("--- lần 2 ---");
        new Child();
    }
}

class Parent {
    static int log(String msg) { System.out.println(msg); return 0; }   // in rồi trả 0

    static int s = log("Parent static field");
    static { log("Parent static block"); }
    int f = log("Parent field");
    Parent() { log("Parent constructor"); }
}

class Child extends Parent {
    static { log("Child static block"); }          // viết trước static field
    static int s = log("Child static field");
    int f = log("Child field");
    Child() { log("Child constructor"); }
}

// new Child() lần 1:            lần 2:
// Parent static field           Parent field
// Parent static block           Parent constructor
// Child static block            Child field
// Child static field            Child constructor
// Parent field
// Parent constructor
// Child field
// Child constructor
```

## 1. Khởi tạo class — 1 lần
- Static field initializer + `static { }` chạy **theo thứ tự viết** trong class, tối đa 1 lần, lúc dùng class lần đầu.
- Lớp cha khởi tạo trước lớp con.
- `static { }` là **static initializer**, không phải constructor.

## 2. Khởi tạo object — mỗi lần `new`
- Mỗi constructor chạy 3 bước:
  1. `super(...)` — gọi constructor lớp cha (lớp cha lại chạy đủ 3 bước, lên tới `Object`).
  2. Field initializer + instance block của class này, theo thứ tự viết.
  3. Phần còn lại của thân constructor.
- javac chèn bước 1, 2 vào đầu mỗi constructor — `Child()` sau khi compile tương đương:

```java
Child() {
    super();                         // 1. → chạy hết Parent() rồi mới quay lại
    f = log("Child field");          // 2. field initializer
    log("Child constructor");        // 3. thân viết trong code
}
```

- `new Child()` → constructor `Child()` được gọi trước, nhưng in ra theo thứ tự cha trước:

```
new Child()
└─ Child()
   ├─ 1. super() ─→ Parent()
   │               ├─ 1. super() ─→ Object()           (không in gì)
   │               ├─ 2. field     → "Parent field"
   │               └─ 3. thân      → "Parent constructor"
   ├─ 2. field     → "Child field"
   └─ 3. thân      → "Child constructor"
```

- ⇒ Field của một class luôn gán **trước** thân constructor của chính class đó; cả hai chạy từ cha xuống con.
- Constructor bắt đầu bằng `this(...)` bỏ bước 2 (constructor được gọi tới đã làm).

## 3. Toàn cảnh `new Child()` lần đầu

```
① Load        → tạo Klass của Parent, Child (cha nạp trước)
② Link        → verify…
③ Initialize  → <clinit>: static field initializer + static { }        (chỉ lần đầu — mục 1)
④ new         → cấp bộ nhớ, field = 0 / null / false, ghi klass pointer → Child
⑤ constructor → Child() → super() → Parent() …                         (mục 2)
```

- Klass có từ bước Load; Initialize chỉ chạy phần static, không tạo Klass. Mỗi class một Klass, mọi object trỏ chung.
- Klass pointer ghi ở ④, **trước** mọi constructor → trong `Parent()`, `this` đã là `Child`; constructor không đổi kiểu object.
- ⇒ `Parent()` gọi method bị `Child` override → chạy bản của `Child` (tra vtable của `Child`), lúc field của `Child` còn
  0 / `null` — kể cả field `final` và field có initializer. Chi tiết: [[C.5_Goi_virtual_method_trong_constructor]].
