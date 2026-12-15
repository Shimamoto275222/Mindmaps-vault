# E.2 GC quản lý gì, không quản lý gì

Liên quan: [[oop_learning_plan]] · Trước: [[E.1_Garbage_collector]] · Sau: [[E.3_AutoCloseable_va_try_with_resources]]

> - GC quản lý **bộ nhớ heap**: thu vùng nhớ của object không còn dò tới được.
> - GC không quản lý:
>   - tài nguyên của hệ điều hành object đang giữ: file handle / file descriptor, kết nối DB, socket;
>   - **việc phải làm lúc đóng**: flush buffer, báo đóng kết nối.
> - GC thu object **không chạy method nào** của nó (không `flush()`, không `close()`).
> - `FileOutputStream` có dự phòng (`Cleaner`, E.4) đóng handle sau khi bị GC thu — nhưng phải chờ GC chạy, và không flush buffer tầng trên.
> - → Luôn tự `close()` (E.3: try-with-resources).

## 1. Ví dụ: quên `close()`

```java
import java.io.*;

class Lab {
    public static void main(String[] args) throws IOException {
        write();
        System.gc();
        System.out.println("length = " + new File("out.txt").length());
    }

    static void write() throws IOException {
        BufferedWriter w = new BufferedWriter(new FileWriter("out.txt"));
        w.write("hello");
        // quên w.close()
    }
}
```

| Câu hỏi | Đáp |
| --- | --- |
| (a) In ra gì? Chương trình kết thúc, `out.txt` có gì? | `length = 0`; sau khi kết thúc file vẫn 0 byte.<br>`"hello"` còn trong buffer, JVM tắt không tự flush |
| (b) GC thu `BufferedWriter`, sao `"hello"` không được ghi? | GC chỉ trả vùng nhớ, không gọi `flush()` / `close()` (mục 2) |
| (c) `FileWriter` còn xin hệ điều hành thứ gì? | File handle (Windows) / file descriptor (Linux), không phải thread (mục 3) |

- `BufferedWriter` gom chữ vào buffer `char[]` trong bộ nhớ; chỉ ghi ra file khi buffer đầy, `flush()` hoặc `close()`.
- Đã chạy JDK 21.

## 2. GC thu object nghĩa là gì

```
BufferedWriter ──► char[] buffer: ['h','e','l','l','o', …]
      └──────────► FileWriter ──► FileOutputStream ──► file handle (hệ điều hành)
```

- `write()` return → biến `w` mất cùng frame → cả cụm không còn root nào tới → rác.
- GC "thu" = đánh dấu vùng nhớ trống để object mới ghi đè; **không chạy code nào của object**.
  - Dọn young: chép object còn sống đi, bỏ nguyên vùng cũ ([[E.1_Garbage_collector#3. Generation, G1, humongous]]) → object chết không được đụng tới.
- Với GC, `char[]` chứa `"hello"` chưa ghi chỉ là byte rác → mất cùng mảng.

## 3. File handle

- Mở file → hệ điều hành cấp cho tiến trình một con số đại diện "file đang mở" (handle / descriptor); mỗi lần ghi đưa số đó cho hệ điều hành; `close()` mới trả lại.
- Việc ghi chạy trên thread đang gọi `write`, không có thread riêng.
- Không trông GC để trả handle:
  - GC chạy theo áp lực **heap**, không biết hệ điều hành còn bao nhiêu handle;
  - object `FileWriter` trên heap rất nhỏ → mở nhiều file không `close`, heap còn trống, GC chưa chạy;
  - số handle mỗi tiến trình có giới hạn → cạn trước → mở file mới bị lỗi.

## 4. Dự phòng của JDK: `Cleaner` đóng handle

```java
import java.io.*;

class Lab {
    public static void main(String[] args) throws Exception {
        write();
        File f = new File("out.txt");
        System.out.println("trước GC, xoá được? " + f.delete());
        System.gc();
        Thread.sleep(500);
        System.out.println("sau GC,  xoá được? " + f.delete());
    }

    static void write() throws IOException {
        BufferedWriter w = new BufferedWriter(new FileWriter("out.txt"));
        w.write("hello");
    }
}
```

| Câu hỏi | Đáp |
| --- | --- |
| `char[]` mất, file handle vẫn mở? | Trước GC: còn mở (`false` — Windows không cho xoá file đang mở).<br>Sau GC: đã đóng (`true`) — `Cleaner` đóng giúp |

- Chạy JDK 21 trên Windows, 3 lần đều `false` rồi `true`.
- `FileOutputStream` lúc tạo đăng ký với `Cleaner`; GC thấy nó không còn dò tới được → thread của `Cleaner` đóng handle (chi tiết E.4).
- Vẫn không trông vào được:
  - phải chờ GC chạy (lab phải gọi `System.gc()` mới thấy);
  - chỉ đóng handle ở tầng `FileOutputStream`, **không flush** buffer `BufferedWriter` tầng trên → dữ liệu vẫn mất.
