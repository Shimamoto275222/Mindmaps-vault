# A.4.1 Bytecode: boxing và unboxing

Liên quan: [[oop_learning_plan]] · Tách từ: [[A.4_Boxing_unboxing]] · Nền: [[0.0.1_Doc_bytecode_may_stack]]

> - JVM **không có lệnh box / unbox riêng**: javac chèn lời gọi method của wrapper.
>   - Box: `invokestatic java/lang/Integer.valueOf:(I)Ljava/lang/Integer;` (dùng cache -128..127).
>   - Unbox: `invokevirtual java/lang/Integer.intValue:()I`.
> - Unbox từ `Object`: `checkcast` sang wrapper **trước**, rồi mới gọi `xxxValue()`.
>   - `(long) o` → `checkcast java/lang/Long` → hộp là `Integer` → `ClassCastException`.
>   - Đổi `int` → `long` là lệnh riêng `i2l`, sau unbox.
> - Unbox `null` = `invokevirtual` trên `null` → `NullPointerException`.
> - Nhìn **descriptor** của method được gọi là biết có box không: `(I)` nhận `int`, `(Ljava/lang/Object;)` nhận object.

```java
import java.util.*;

class Lab {
    public static void main(String[] args) {
        int a = 500;
        Integer boxed = a;          // (1) box
        Object o = 42;              // (3) box
        int  b = (int) o;           // (4) unbox
        long c = (int) o;           // (5) unbox ra int, rồi int → long

        List<Integer> list = new ArrayList<>();
        list.add(a);                // (6) box ngầm
        int first = list.get(0);    // (7) unbox ngầm

        long d = (long) o;          // (12) ❌ ClassCastException
        Integer missing = null;
        int n = missing;            // (13) ❌ NullPointerException
    }
}
```

Số (1)–(13) theo ví dụ ở [[A.4_Boxing_unboxing]].
Slot biến cục bộ (`main` là `static`): 0 = `args`, 1 = `a`, 2 = `boxed`, 3 = `o`, 4 = `b`, 5–6 = `c` (`long` chiếm 2 slot), 7 = `list`, 8 = `first`, 9–10 = `d`, 11 = `missing`, 12 = `n`.

## 1. (1), (3) box: `Integer.valueOf`
(1) `Integer boxed = a;` — `a` = 500:

| Lệnh | Stack sau lệnh | Ghi chú |
| --- | --- | --- |
| `iload_1` | `[500]` | copy **giá trị** của `a` |
| `invokestatic // Method java/lang/Integer.valueOf:(I)Ljava/lang/Integer;` | `[hộp 500]` | 500 ngoài cache → `new Integer(500)` trên heap |
| `astore_2` | `[]` | `boxed` giữ reference |

(3) `Object o = 42;`:

| Lệnh | Stack sau lệnh | Ghi chú |
| --- | --- | --- |
| `bipush 42` | `[42]` | |
| `invokestatic // Method java/lang/Integer.valueOf:(I)Ljava/lang/Integer;` | `[hộp 42]` | 42 trong cache → trả hộp **dựng sẵn** |
| `astore_3` | `[]` | `Integer` → `Object`: mở rộng reference, **không** cần lệnh nào |

- ⭐ `valueOf` là method Java bình thường (cache nằm trong code của nó) — không phải lệnh riêng của JVM.
- C#: CLR có lệnh `box` riêng, luôn tạo hộp mới.

## 2. (4), (5), (12) unbox: `checkcast` + `intValue`
(4) `int b = (int) o;`:

| Lệnh | Stack sau lệnh | Ghi chú |
| --- | --- | --- |
| `aload_3` | `[hộp 42]` | `o` có kiểu khai báo `Object` |
| `checkcast // class java/lang/Integer` | `[hộp 42]` | kiểm tra hộp đúng là `Integer` ✅, reference giữ nguyên |
| `invokevirtual // Method java/lang/Integer.intValue:()I` | `[42]` | đọc field `value`, đẩy **bản copy** |
| `istore 4` | `[]` | |

(5) `long c = (int) o;`:

| Lệnh | Stack sau lệnh | Ghi chú |
| --- | --- | --- |
| `aload_3` | `[hộp 42]` | |
| `checkcast // class java/lang/Integer` | `[hộp 42]` | ✅ |
| `invokevirtual // Method java/lang/Integer.intValue:()I` | `[42]` | |
| `i2l` | `[42L]` | `int` → `long`: lệnh **riêng**, sau unbox |
| `lstore 5` | `[]` | `long` chiếm slot 5 và 6 |

(12) `long d = (long) o;`:

| Lệnh | Stack sau lệnh | Ghi chú |
| --- | --- | --- |
| `aload_3` | `[hộp 42]` | |
| `checkcast // class java/lang/Long` | 💥 | hộp là `Integer`, không phải `Long` → `ClassCastException` |
| `invokevirtual // Method java/lang/Long.longValue:()J` | | không chạy tới |
| `lstore 9` | | |

- ⭐ Unbox chỉ **kiểm tra kiểu + đọc field**, không có bước chuyển đổi số.
  - javac chỉ chèn `i2l` khi **lúc compile biết chắc** giá trị là `int` (5).
  - `(long) o` thì javac chỉ biết `o` là `Object` → sinh thẳng `checkcast java/lang/Long` (12).
- `(int) myLong` (số → số): chỉ có `l2i`, không có `checkcast` / `intValue`.

## 3. (6), (7): box / unbox ngầm quanh `List`
(6) `list.add(a);` — `a` = 500:

| Lệnh | Stack sau lệnh | Ghi chú |
| --- | --- | --- |
| `aload 7` | `[list]` | receiver |
| `iload_1` | `[list, 500]` | |
| `invokestatic // Method java/lang/Integer.valueOf:(I)Ljava/lang/Integer;` | `[list, hộp 500]` | javac **chèn ngầm** vì tham số kiểu `Integer` |
| `invokeinterface // InterfaceMethod java/util/List.add:(Ljava/lang/Object;)Z` | `[1]` | sau erasure `add(E)` là `add(Object)`; trả `boolean` (`true` = 1) |
| `pop` | `[]` | kết quả không dùng → bỏ |

(7) `int first = list.get(0);`:

| Lệnh | Stack sau lệnh | Ghi chú |
| --- | --- | --- |
| `aload 7` | `[list]` | |
| `iconst_0` | `[list, 0]` | chỉ số |
| `invokeinterface // InterfaceMethod java/util/List.get:(I)Ljava/lang/Object;` | `[hộp 500]` | sau erasure trả `Object` |
| `checkcast // class java/lang/Integer` | `[hộp 500]` | javac chèn vì `E` = `Integer` (A.5) |
| `invokevirtual // Method java/lang/Integer.intValue:()I` | `[500]` | unbox |
| `istore 8` | `[]` | |

- Descriptor ghi `List.add:(Ljava/lang/Object;)Z` — không còn chữ `Integer` → generic bị **xoá kiểu** (erasure, A.5.1).
- So với `String.valueOf(a)`: `iload_1` + `invokestatic // Method java/lang/String.valueOf:(I)Ljava/lang/String;` — descriptor `(I)` nhận thẳng `int`, **không box**.

## 4. (13): unbox `null`
`Integer missing = null; int n = missing;`:

| Lệnh | Stack sau lệnh | Ghi chú |
| --- | --- | --- |
| `aconst_null` | `[null]` | |
| `astore 11` | `[]` | `missing` = `null` |
| `aload 11` | `[null]` | |
| `invokevirtual // Method java/lang/Integer.intValue:()I` | 💥 | receiver `null` → `NullPointerException` |
| `istore 12` | | không chạy tới |

- ⭐ Không có lệnh "kiểm tra null" nào được chèn: NPE đến từ chính `invokevirtual` trên receiver `null`.
- Helpful NPE (JDK 15+) đọc ngược bytecode để báo `Cannot invoke "java.lang.Integer.intValue()" because … is null`.
