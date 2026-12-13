# HashSet

Liên quan: [[core_java_practice_plan]] · bên trong hash table: [[B.2_Contract_equals_hashCode]]

```java
import java.util.HashSet;
import java.util.Set;

class Lab {
    public static void main(String[] args) {
        Set<String> set = new HashSet<>();
        System.out.println(set.add("VND"));        // true
        System.out.println(set.add("VND"));        // false — đã có, không thêm
        System.out.println(set.contains("VND"));   // true
        System.out.println(set.size());            // 1
    }
}
```

## 1. Đặc điểm
- `Set` không chứa phần tử trùng, không giữ thứ tự; `add` / `contains` / `remove` gần O(1).
- "Trùng" xét bằng `hashCode` + `equals` của phần tử.
- `add` trả `boolean`: `false` khi phần tử đã có.

## 2. Tìm phần tử
- `hashCode()` chọn ngăn (bucket) → trong ngăn so hash trước, khớp mới gọi `equals`.
- Hash khác → không gọi `equals` → coi như không có.
- Hash tính và lưu lúc `add`, không tính lại.

## 3. Phần tử là class tự viết
- Override cả `equals` lẫn `hashCode`; `hashCode` dùng đúng các field `equals` so.
- Chỉ override `equals` → `contains` gần như luôn `false` (hash mặc định của `Object` theo identity, không đọc field).
- Field dùng trong hash không được đổi khi object đang ở trong set → nên để `final`.
