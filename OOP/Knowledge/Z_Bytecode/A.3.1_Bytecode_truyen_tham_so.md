# A.3.1 Bytecode: truyền tham số

Liên quan: [[oop_learning_plan]] · Tách từ: [[A.3_Truyen_tham_so]] · Nền: [[0.0.1_Doc_bytecode_may_stack]] · [[0.1.1_Bytecode_this_va_static]]

> - Truyền tham số: bên gọi **đẩy giá trị** lên operand stack (`iload` cho `int`, `aload` cho reference), lệnh gọi (`invokestatic`, `invokevirtual`…) lấy ra và đặt vào **slot biến cục bộ** của frame mới.
> - Trong method, tham số chỉ là một slot: gán lại (`iinc`, `istore`, `astore`) chỉ ghi vào frame của chính nó → bên gọi không đổi.
> - JVM **không có lệnh lấy địa chỉ của biến** → không có `ref`.
> - Mô phỏng `ref` bằng mảng: `aload` reference mảng + chỉ số → `iaload` / `iastore` ghi vào **phần tử trên heap** → bên gọi thấy.

```java
class Lab {
    public static void main(String[] args) {
        int x = 1;
        bump(x);
        int[] cell = {1};
        bumpArr(cell);
        System.out.println(x + " " + cell[0]);   // 1 2
    }

    static void bump(int n) { n++; }

    static void bumpArr(int[] n) {
        n[0]++;                 // sửa object mảng → bên gọi thấy
        n = new int[] {99};     // gán lại tham số → chỉ đổi slot n
    }
}
```

`main`, `bump`, `bumpArr` là method `static` của class `Lab` → không có `this`, tham số đứng từ slot 0:
- `main`: 0 = `args`, 1 = `x`, 2 = `cell`.
- `bump`, `bumpArr`: 0 = `n`.
- Phần `println` bỏ qua (không liên quan).

## 1. Chỗ gọi
`int x = 1; bump(x);`:

| Lệnh | Stack sau lệnh | Ghi chú |
| --- | --- | --- |
| `iconst_1` | `[1]` | |
| `istore_1` | `[]` | `x` = 1 |
| `iload_1` | `[1]` | copy **giá trị** của `x` |
| `invokestatic // Method bump:(I)V` | `[]` | lấy 1 giá trị → frame mới của `bump`: slot 0 = `1` |

- Gọi instance method thì trước tham số có thêm lệnh đẩy receiver → receiver thành slot 0 (`this`) của method được gọi, cũng truyền by value (copy reference) — [[0.1.1_Bytecode_this_va_static]].

`int[] cell = {1}; bumpArr(cell);`:

| Lệnh | Stack sau lệnh | Ghi chú |
| --- | --- | --- |
| `iconst_1` | `[1]` | độ dài mảng |
| `newarray int` | `[mảng#1]` | tạo `int[1]` trên heap, phần tử = 0 |
| `dup` | `[mảng#1, mảng#1]` | 1 bản để ghi phần tử, 1 bản để cất vào `cell` |
| `iconst_0` | `[mảng#1, mảng#1, 0]` | chỉ số |
| `iconst_1` | `[mảng#1, mảng#1, 0, 1]` | giá trị |
| `iastore` | `[mảng#1]` | `mảng#1[0] = 1` |
| `astore_2` | `[]` | `cell` giữ reference |
| `aload_2` | `[mảng#1]` | copy **reference** trong `cell` — không phải địa chỉ ô `cell` |
| `invokestatic // Method bumpArr:([I)V` | `[]` | slot 0 của `bumpArr` = reference tới mảng#1 |

- ⭐ Hai lời gọi giống hệt nhau về cơ chế: đẩy **nội dung** slot (`iload` / `aload`) rồi gọi.
  - Khác nhau chỉ ở chỗ nội dung đó là số hay reference (A.1).

## 2. Bên trong method
`bump` — `n++`:

| Lệnh | Stack sau lệnh | Ghi chú |
| --- | --- | --- |
| `iinc 0, 1` | `[]` | cộng 1 thẳng vào **slot 0** (`n`) của frame `bump`, không qua stack.<br>`x` của `main` vẫn `1` |
| `return` | | frame `bump` bị bỏ cùng giá trị `2` |

`bumpArr` — `n[0]++`:

| Lệnh | Stack sau lệnh | Ghi chú |
| --- | --- | --- |
| `aload_0` | `[mảng#1]` | reference trong `n` |
| `iconst_0` | `[mảng#1, 0]` | chỉ số |
| `dup2` | `[mảng#1, 0, mảng#1, 0]` | nhân đôi cặp (mảng, chỉ số): cặp trên để đọc, cặp dưới để ghi |
| `iaload` | `[mảng#1, 0, 1]` | đọc `mảng#1[0]` |
| `iconst_1` | `[mảng#1, 0, 1, 1]` | |
| `iadd` | `[mảng#1, 0, 2]` | |
| `iastore` | `[]` | ghi `2` vào **phần tử 0 của mảng#1 trên heap** → `main` thấy |

`bumpArr` — `n = new int[] {99}`:

| Lệnh | Stack sau lệnh | Ghi chú |
| --- | --- | --- |
| `iconst_1` | `[1]` | |
| `newarray int` | `[mảng#2]` | mảng mới trên heap |
| `dup` | `[mảng#2, mảng#2]` | |
| `iconst_0` | `[mảng#2, mảng#2, 0]` | |
| `bipush 99` | `[mảng#2, mảng#2, 0, 99]` | |
| `iastore` | `[mảng#2]` | `mảng#2[0] = 99` |
| `astore_0` | `[]` | ghi vào **slot 0 của frame `bumpArr`** — `cell` của `main` vẫn trỏ mảng#1 |
| `return` | | mảng#2 không còn ai trỏ → GC dọn |

- ⭐ Cùng mẫu "đẩy chỗ để ghi trước, tính giá trị, rồi ghi" như `count++` trên field (`getfield` / `putfield`); ở mảng là `iaload` / `iastore`.
- ⭐ `astore_0` / `iinc 0, 1` chỉ đụng slot của **frame đang chạy** → gán lại tham số không bao giờ lan ra bên gọi.

## 3. Không có `ref`: chỉ có giá trị và reference
- Descriptor tham số chỉ có kiểu giá trị và reference: `I` (`int`), `J` (`long`), `Z` (`boolean`), `[I` (`int[]`), `Ljava/util/List;`…
  - Không có kiểu "địa chỉ của biến" (C#: `int32&` cho `ref` / `out` / `in`).
- Không có lệnh đẩy **địa chỉ** của slot, field hay phần tử mảng (C#: `ldloca`, `ldflda`, `ldelema`).
- Reference trên operand stack luôn trỏ tới **một object nguyên vẹn**.
- Slot của một frame chỉ đọc / ghi được bằng `iload` / `istore`… **trong chính frame đó**.
- ⇒ Không lệnh nào trong `bump` ghi được vào slot 1 của `main` → mọi đường "ref" phải đi qua object trên heap.
- Holder cũng vậy — `static void bump(AtomicInteger n) { n.incrementAndGet(); }`:

| Lệnh | Stack sau lệnh | Ghi chú |
| --- | --- | --- |
| `aload_0` | `[counter#1]` | reference tới object `AtomicInteger` |
| `invokevirtual // Method java/util/concurrent/atomic/AtomicInteger.incrementAndGet:()I` | `[2]` | bên trong ghi field `value` của object trên heap |
| `pop` | `[]` | kết quả không dùng → bỏ |
| `return` | | |

- `final` trên tham số không có trong descriptor — chỉ là luật javac.
