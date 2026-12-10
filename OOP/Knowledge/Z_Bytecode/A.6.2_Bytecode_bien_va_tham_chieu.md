# A.6.2 Bytecode: field, phần tử mảng và tham chiếu

Liên quan: [[oop_learning_plan]] · Tách từ: [[A.6_Object_mutable_va_aliasing]] · [[A.6.1_Mang_va_List]] · Nền: [[0.0.1_Doc_bytecode_may_stack]] · [[A.5.1_Bytecode_generic_erasure]] (`checkcast`)

> - Stack của JVM chỉ chứa **primitive** hoặc **reference** — không có kiểu "địa chỉ ô nhớ", không có lệnh như `ldflda` / `ldelema` của C#.
> - Ghi field: `putfield` lấy **objectref** + giá trị từ stack, ghi thẳng vào object trên heap; đọc field: `getfield`.
> - Mảng có lệnh riêng theo kiểu phần tử: `iaload` / `iastore` (`int[]`), `aaload` / `aastore` (mảng reference)…
> - Lấy object qua đường nào (field, getter, `list.get`, ô mảng) thì stack cũng chỉ có **cùng một reference** → `putfield` luôn trúng object thật.
>   - ⇒ Không có chỗ nào sinh "bản copy" như struct C#.
> - `arr[0]++` = `iaload` + `iadd` + `iastore` trên **cùng một ô**; kết quả method thì không có lệnh nào để "ghi ngược" → `nums.get(0)++` bị javac chặn.

```java
import java.util.*;

class Lab {
    public static void main(String[] args) {
        var h = new Holder();
        h.field.x = 1;              // (1)
        h.getProp().x = 1;          // (2)

        List<Point> list = new ArrayList<>();
        list.add(new Point(0, 0));
        Point p = list.get(0);
        p.x = 5;                    // (3)

        Point[] arr = { new Point(0, 0) };
        Point q = arr[0];
        q.x = 7;                    // (4)
    }
}

class Point {
    int x, y;
    Point(int x, int y) { this.x = x; this.y = y; }
}

class Holder {
    Point field = new Point(0, 0);
    private Point prop = new Point(0, 0);
    Point getProp() { return prop; }
}
```

- Local: 0 = `args` (`main` là `static`), 1 = `h`, 2 = `list`, 3 = `p`, 4 = `arr`, 5 = `q`.
- Tên class rút gọn (`Point`, `Holder`); bỏ qua các lệnh tạo object (`new Point(0, 0)`).
- `pt` trong bảng = reference tới object `Point` đang xét.

## 1. (1) `h.field.x = 1` — `getfield` rồi `putfield`
| Lệnh | Stack sau lệnh | Ghi chú |
| --- | --- | --- |
| `aload_1` | `[h]` | |
| `getfield Holder.field:LPoint;` | `[pt]` | lấy `h`, đẩy **reference** đang nằm trong field `field` |
| `iconst_1` | `[pt, 1]` | |
| `putfield Point.x:I` | `[]` | lấy objectref + `1`, ghi vào field `x` của object trên heap → `1` |

- `putfield` cần **objectref** (reference tới object), không cần địa chỉ field — JVM tự tính vị trí field trong object.
- C#: struct cần **địa chỉ** field (`ldflda`) để gọi method / ghi field; Java không có lệnh đó.

## 2. (2)(3) getter và `list.get(0)` — method trả reference
(2) `h.getProp().x = 1`:

| Lệnh | Stack sau lệnh | Ghi chú |
| --- | --- | --- |
| `aload_1` | `[h]` | |
| `invokevirtual Holder.getProp:()LPoint;` | `[pt]` | getter trả **reference** (copy của reference, không copy object) |
| `iconst_1` | `[pt, 1]` | |
| `putfield Point.x:I` | `[]` | ghi thẳng vào object `prop` trong `h` → `1` |

(3) `Point p = list.get(0); p.x = 5;`:

| Lệnh | Stack sau lệnh | Ghi chú |
| --- | --- | --- |
| `aload_2` | `[list]` | |
| `iconst_0` | `[list, 0]` | |
| `invokeinterface List.get:(I)Ljava/lang/Object;` | `[pt]` | erasure → `get` trả `Object` |
| `checkcast Point` | `[pt]` | javac chèn (A.5.1) — chỉ kiểm kiểu, **không copy** |
| `astore_3` | `[]` | `p` giữ **cùng reference** với ô `elementData[0]` |
| `aload_3` | `[pt]` | |
| `iconst_5` | `[pt, 5]` | |
| `putfield Point.x:I` | `[]` | sửa object mà list cũng đang trỏ → `list.get(0).x` = `5` |

- ⭐ So (1), (2), (3): chỉ khác **lệnh lấy reference** (`getfield` / `invokevirtual` / `invokeinterface` + `checkcast`), lệnh ghi đều là `putfield` trên objectref → đều sửa thật.
- C#: (2), (3) trên struct phải `stloc temp` + `ldloca temp` → sửa bản copy.
- `list.get(0).x = 9` (A.6 dòng (5)) y hệt (3), chỉ bỏ cặp `astore_3` / `aload_3`.

## 3. (4) Phần tử mảng — lệnh riêng cho mảng
(4) `Point q = arr[0]; q.x = 7;`:

| Lệnh | Stack sau lệnh | Ghi chú |
| --- | --- | --- |
| `aload 4` | `[arr]` | local ≥ 4 không có dạng `aload_N` |
| `iconst_0` | `[arr, 0]` | chỉ số |
| `aaload` | `[pt]` | lấy mảng + chỉ số, đẩy **reference** trong ô |
| `astore 5` | `[]` | `q` |
| `aload 5` | `[pt]` | |
| `bipush 7` | `[pt, 7]` | hằng ngoài -1..5 không có `iconst_N` |
| `putfield Point.x:I` | `[]` | sửa object → `arr[0].x` = `7` |

Mảng `int[]` — `arr[0]++` (A.6.1, `int[] arr` ở local 1):

| Lệnh | Stack sau lệnh | Ghi chú |
| --- | --- | --- |
| `aload_1` | `[arr]` | |
| `iconst_0` | `[arr, 0]` | |
| `dup2` | `[arr, 0, arr, 0]` | nhân đôi cặp (mảng, chỉ số): một cặp để đọc, một cặp để ghi |
| `iaload` | `[arr, 0, 1]` | đọc `arr[0]` |
| `iconst_1` | `[arr, 0, 1, 1]` | |
| `iadd` | `[arr, 0, 2]` | |
| `iastore` | `[]` | ghi `2` vào **chính ô** `arr[0]` |

`nums.set(0, nums.get(0) + 1)` (A.6.1, `List<Integer> nums` ở local 2):

| Lệnh | Stack sau lệnh | Ghi chú |
| --- | --- | --- |
| `aload_2` | `[nums]` | |
| `iconst_0` | `[nums, 0]` | chỉ số cho `set` |
| `aload_2` | `[nums, 0, nums]` | |
| `iconst_0` | `[nums, 0, nums, 0]` | chỉ số cho `get` |
| `invokeinterface List.get:(I)Ljava/lang/Object;` | `[nums, 0, hộp1]` | |
| `checkcast java/lang/Integer` | `[nums, 0, hộp1]` | |
| `invokevirtual Integer.intValue:()I` | `[nums, 0, 1]` | unbox |
| `iconst_1` | `[nums, 0, 1, 1]` | |
| `iadd` | `[nums, 0, 2]` | |
| `invokestatic Integer.valueOf:(I)Ljava/lang/Integer;` | `[nums, 0, hộp2]` | box — hộp khác, hộp `1` không bị sửa |
| `invokeinterface List.set:(ILjava/lang/Object;)Ljava/lang/Object;` | `[hộp1]` | ghi reference mới vào ô; trả phần tử cũ |
| `pop` | `[]` | bỏ phần tử cũ |

- ⭐ Mảng là "biến" vì có cặp lệnh đọc / ghi **cùng một ô** (`xaload` / `xastore` với cùng mảng + chỉ số).
- `nums.get(0)++`: sau `invokeinterface get` stack chỉ có reference tới hộp — không có lệnh "ghi ngược vào kết quả method", và `Integer` không có field ghi được → javac báo `unexpected type`.
- `ArrayList` không có lệnh riêng: `get` / `set` chỉ là `invokeinterface` như mọi method.

| Kiểu mảng | Đọc ô | Ghi ô |
| --- | --- | --- |
| `int[]` | `iaload` | `iastore` |
| `long[]` | `laload` | `lastore` |
| `double[]` / `float[]` | `daload` / `faload` | `dastore` / `fastore` |
| `byte[]`, `boolean[]` | `baload` | `bastore` |
| `char[]` / `short[]` | `caload` / `saload` | `castore` / `sastore` |
| mảng reference (`Point[]`, `Object[]`) | `aaload` | `aastore` — kiểm kiểu phần tử lúc chạy, sai → `ArrayStoreException` |

- Tạo mảng: `newarray int` (primitive), `anewarray Point` (reference), `multianewarray` (nhiều chiều); độ dài: `arraylength`.

## 4. Vòng 3: `bump()` trên field `final`
```java
class Holder {
    final Counter ro = new Counter();
    void bump() { ro.increment(); }
}
```

| Lệnh | Stack sau lệnh | Ghi chú |
| --- | --- | --- |
| `aload_0` | `[this]` | object `Holder` |
| `getfield Holder.ro:LCounter;` | `[c]` | field `final` vẫn đọc như thường — đẩy **reference** |
| `invokevirtual Counter.increment:()V` | `[]` | `this` của `increment` = chính object `ro` trỏ tới → sửa thật |
| `return` | | |

- `final` chỉ là cờ `ACC_FINAL` trên field: javac chỉ cho `putfield Holder.ro` trong constructor.
  - JVM cũng chặn `putfield` vào field `final` ngoài constructor của chính class đó (`IllegalAccessError`).
- `final` không ảnh hưởng lệnh **đọc** (`getfield`) hay lệnh gọi method trên object → object vẫn sửa được.
- C#: field `readonly` kiểu struct → IL dùng `ldfld` (copy) thay `ldflda` → defensive copy; Java chỉ có một cách đọc field là `getfield` lấy reference.
