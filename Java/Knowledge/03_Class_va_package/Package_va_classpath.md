# Package_va_classpath

Liên quan: [[core_java_practice_plan]] · quyền truy cập theo package: [[0.3_Access_modifier]] · class loader: [[0.0_Tu_code_Java_toi_luc_chay]]

```java
// main/shop/core/Base.java
package shop.core;
public class Base {
    int b = 1;                          // package-private
    public static class Inner { }
}

// test/shop/core/BaseTest.java       ← khác thư mục gốc, cùng package
package shop.core;
public class BaseTest {
    public static void main(String[] args) {
        System.out.println(new Base().b);                          // 1
        System.out.println(Base.Inner.class.getName());            // shop.core.Base$Inner
        System.out.println(Base.Inner.class.getPackageName());     // shop.core
    }
}

// java -cp "out/test-classes;out/classes" shop.core.BaseTest     (Linux / macOS: dấu ':')
```

## 1. Package
- Package = phần **họ** của tên class: tên đầy đủ = `<package>.<Class>` → `labb.Lab` ≠ `labc.Lab`, không trùng.
- `import` chỉ để viết tắt tên đầy đủ.
- File không có dòng `package` → thuộc *default package* (package không tên).

## 2. Cùng package
- Package của class = chuỗi trong dòng `package ...;` của file chứa nó → **cùng package = chuỗi đó giống hệt nhau**.
- Không có package cha / con: `shop.core` ≠ `shop.core.impl`.
  - `impl` đọc package-private của `shop.core` → `error: b is not public in Base; cannot be accessed from outside package`.
- Mẹo "bỏ phần sau dấu `.` cuối" chỉ đúng với class ngoài cùng.
  - Class lồng: viết trong code là `shop.core.Base.Inner`, nhưng package vẫn là `shop.core` (tên thật `shop.core.Base$Inner`).

## 3. Classpath
- Classpath = **danh sách thư mục gốc / file `.jar`** để class loader tìm `.class`; truyền lúc chạy: `java -cp <a>;<b> …`.
- Tìm class `shop.core.Base`: đổi thành `shop/core/Base.class` → thử ghép với từng mục của classpath theo thứ tự → gặp file đầu tiên thì nạp.
  - Không mục nào có → `NoClassDefFoundError: shop/core/Base` (Caused by: `ClassNotFoundException: shop.core.Base`).
- Thư mục chứa file = đường dẫn **tính từ thư mục gốc**, phải khớp dòng `package` → không phải "cùng thư mục trên ổ đĩa".
  - Maven: `src/main/java/shop/core/` và `src/test/java/shop/core/` là 2 thư mục khác nhau, cùng package `shop.core`.
  - Lúc chạy test, classpath có cả `target/test-classes` lẫn `target/classes` → test thấy package-private của code chính.
- `.jar` = file zip chứa cây thư mục `shop/core/...` → dùng làm 1 mục của classpath như thư mục gốc.
- Lúc chạy, cùng package = cùng tên package **+ cùng class loader** (classpath thường do 1 loader nạp hết).
