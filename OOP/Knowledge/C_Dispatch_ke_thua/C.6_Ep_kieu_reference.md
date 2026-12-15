# C.6 Ép kiểu reference

Liên quan: [[oop_learning_plan]] · Trước: [[C.5_Goi_virtual_method_trong_constructor]] · Sau: [[D.1_Interface_va_abstract_class]] · Chi tiết: [[C.6.1_Ep_kieu_so]] (kiểu số, unboxing) · Nền: [[C.1_Static_dispatch_va_dynamic_dispatch]] (kiểu khai báo, klass pointer)

> - Upcast ngầm định, object không đổi.
> - Downcast `(T) x` sai kiểu → `ClassCastException` ngay tại chỗ ép (fail fast).
> - Ép giữa 2 class không cùng nhánh → lỗi compile.
> - Kiểm tra + gán trong một bước: `x instanceof T t` (Java 16); sai kiểu → `false`, không ném lỗi.
> - Ép kiểu reference chỉ đổi **kiểu khai báo**, không đổi object.

## 1. Ví dụ

```java
class Lab {
    public static void main(String[] args) {
        Animal x = new Dog();
        Cat r6 = (Cat) x;                      // (1)
        if (x instanceof Dog dog) {            // (2)
            System.out.println("Dog: " + dog.name());
        }
    }
}

class Animal { }

class Dog extends Animal { String name() { return "Rex"; } }

class Cat extends Animal { }
```

| Câu hỏi | Đáp |
| --- | --- |
| 1. (1), (2) ra gì? (xét riêng từng dòng) | (1) `ClassCastException` · (2) in `Dog: Rex` |
| 2. Muốn kiểm tra kiểu mà sai thì không ném lỗi? | `x instanceof Cat c` — sai kiểu → `false`, không ném lỗi, không trả `null` |

### Câu chốt

```java
class Lab {
    public static void main(String[] args) {
        Cat cat = new Cat();
        Dog d1 = (Dog) cat;                    // (a)

        Animal x = new Cat();
        Dog d2 = (Dog) x;                      // (b)
        System.out.println("Cast done");
        d2.bark();
    }
}

class Animal { }

class Dog extends Animal { void bark() { System.out.println("Woof"); } }

class Cat extends Animal { }
```

| Câu hỏi | Đáp |
| --- | --- |
| 3. (a) compile được không? | ❌ `error: incompatible types: Cat cannot be converted to Dog`<br>`Cat` và `Dog` không cùng nhánh: không object nào vừa là `Cat` vừa là `Dog` |
| 4. Bỏ (a), chạy: lỗi ở đâu? | `ClassCastException` ngay tại (b), thông báo nêu kiểu thật `Cat` và kiểu đích `Dog`.<br>Không in `Cast done` |
| 5. (b) compile được, (a) thì không — vì sao? | (b): kiểu khai báo `Animal` → object thật **có thể** là `Dog` → để runtime kiểm tra.<br>(a): kiểu khai báo `Cat` → chắc chắn không thể là `Dog` → javac chặn luôn |

## 2. Upcast, downcast, `instanceof`

| Cách viết | Đúng kiểu | Sai kiểu |
| --- | --- | --- |
| Upcast `Animal a = dog;` | Ngầm định, luôn được | — |
| Downcast `(Cat) x` | Ra `Cat` | `ClassCastException` |
| `x instanceof Cat` | `true` | `false` |
| `x instanceof Cat c` (Java 16) | `true`, gán vào `c` | `false`, `c` không dùng được |
| `(Dog) cat` — 2 class không cùng nhánh | — | Lỗi compile `incompatible types: Cat cannot be converted to Dog` |

- `null`: `(Cat) null` → `null`, không ném lỗi; `null instanceof Cat` → `false`.
- Ép kiểu reference **không đổi object**: chỉ đổi kiểu khai báo — cách compiler nhìn object.
  - Kiểu khai báo thuộc về **biến**; object chỉ có một kiểu thật (klass pointer).
  - `var` lấy kiểu của vế phải: `var d = new Dog();` → `d` khai báo `Dog`.
  - Gọi method của lớp cha (`d.introduce()`, C.1) = upcast ngầm: `this` là chính object `Dog`, nhưng compiler nhìn nó như `Animal`.
- Kiểm tra kiểu lúc chạy = so `Klass` của object với kiểu đích: HotSpot tra bảng tổ tiên có sẵn trong `Klass`, không leo chuỗi cha (C.1 mục 3).
- Ép sang **interface**: compile được với mọi class không `final` (lớp con có thể implement), kể cả class chưa implement; class `final` không implement → lỗi compile.
- Ép sang kiểu generic `(List<String>) obj` chỉ kiểm tra được `List` (erasure) → lỗi sai kiểu phần tử dời tới chỗ dùng (A.5).
- Java không có phép ép "sai thì trả `null`" → lỗi không bị đẩy đi xa thành `NullPointerException` ở chỗ khác.
- Chọn cách nào:
  - `(Cat) x`: chắc chắn đúng kiểu; sai là bug → để ném lỗi đúng chỗ (fail fast), thông báo nêu rõ kiểu thật.
  - `x instanceof Cat c`: có thể không phải `Cat` và cả 2 trường hợp đều bình thường → kiểm tra và gán trong một bước, không có `null` lọt ra ngoài.
  - Nhiều kiểu cần rẽ nhánh → `switch` theo kiểu (Java 21, C.3 mục 5).
