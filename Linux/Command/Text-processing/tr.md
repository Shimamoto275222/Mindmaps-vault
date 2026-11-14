Thay thế, xoá hoặc gộp ký tự lặp trong dữ liệu đọc từ stdin rồi in ra stdout (translate characters).

```bash
# tr [options] SET1 [SET2]
# chỉ đọc từ stdin, không nhận tham số file → dùng < file hoặc pipe
tr 'a-z' 'A-Z' < file.txt      # đổi chữ thường thành chữ hoa
```

## 1. Thay thế ký tự (không option)

```bash
# SET1 SET2 : ký tự thứ i của SET1 → ký tự thứ i của SET2
# a-z / 0-9 : khoảng ký tự
# [:lower:] [:upper:] [:digit:] [:alpha:] [:alnum:] [:space:] [:punct:] : class ký tự
# \n \t \r  : xuống dòng, TAB, carriage return
echo 'hello world' | tr 'a-z' 'A-Z'               # → HELLO WORLD
echo 'Hello World' | tr '[:upper:]' '[:lower:]'   # → hello world
echo 'a,b,c' | tr ',' '\n'                        # → a, b, c mỗi giá trị 1 dòng
echo "$PATH" | tr ':' '\n'                        # in PATH mỗi thư mục 1 dòng
```

⚠️ `tr` thay **từng ký tự**, không thay chuỗi: `echo 'cat category' | tr 'cat' 'dog'` → `dog dogegory` (đổi c→d, a→o, t→g ở mọi chỗ) → thay chuỗi dùng `sed`.
⚠️ SET2 ngắn hơn SET1 → GNU `tr` lặp ký tự cuối của SET2: `echo 'abcd' | tr 'abcd' 'xy'` → `xyyy`.

## 2. ⭐ Xoá ký tự với `-d`

```bash
# -d: xoá (delete) mọi ký tự thuộc SET1, chỉ cần SET1
echo 'abc123def' | tr -d '0-9'         # → abcdef
echo 'a b  c' | tr -d ' '              # → abc
tr -d '\r' < windows.txt > unix.txt    # đổi xuống dòng CRLF (Windows) → LF (Linux)
```

## 3. Gộp ký tự lặp với `-s`

```bash
# -s          : gộp (squeeze) chuỗi ký tự lặp liền nhau thuộc SET1 thành 1 ký tự
# -s SET1 SET2: thay SET1 → SET2 trước, rồi gộp ký tự lặp thuộc SET2
echo 'a    b   c' | tr -s ' '          # → a b c
echo 'aaabbbccc' | tr -s 'a-c'         # → abc
echo 'a   b  c' | tr -s ' ' ','        # → a,b,c
tr -s '\n' < file.txt                  # bỏ dòng trống (gộp nhiều \n liền nhau)
```

⚠️ `tr -s '\n'` không bỏ được dòng trống ở **đầu file** (`\n` đầu tiên vẫn giữ lại 1).

## 4. ⭐ Lấy phần bù với `-c`

```bash
# -c: complement - SET1 thành mọi ký tự KHÔNG thuộc SET1, thường đi cùng -d hoặc -s
echo 'hello, world!' | tr -c 'a-z\n' '_'             # → hello__world_
echo 'Phone: 090-123-4567' | tr -cd '0-9\n'          # → 0901234567 (chỉ giữ chữ số)
echo 'The cat, the dog.' | tr -cs '[:alpha:]' '\n'   # tách mỗi từ 1 dòng
```

Output của lệnh cuối (`, ` và `.\n` đều bị đổi thành `\n` rồi gộp lại):

```text
The
cat
the
dog
```

⚠️ Phần bù chứa cả `\n` → `tr -cd '0-9'` xoá luôn xuống dòng, output dính vào prompt → thêm `\n` vào SET1 (`'0-9\n'`).

## 5. Kết hợp với lệnh khác

Gộp / tách ký tự để chuẩn bị dữ liệu cho [[cut]], [[sort]], [[uniq]].

```bash
# gộp khoảng trắng trước khi cut (cut chỉ nhận 1 ký tự delimiter, không tự gộp)
ps aux | tr -s ' ' | cut -d ' ' -f2,11    # PID và command

# top 10 từ xuất hiện nhiều nhất trong file
tr -cs '[:alpha:]' '\n' < file.txt | tr 'A-Z' 'a-z' | sort | uniq -c | sort -nr | head -n 10

# sinh chuỗi ngẫu nhiên 16 ký tự (password)
tr -dc 'A-Za-z0-9' < /dev/urandom | head -c 16; echo
```

⚠️ `tr` không nhận tham số file: `tr 'a' 'b' file.txt` → lỗi `extra operand 'file.txt'` → dùng `tr 'a' 'b' < file.txt`.
⚠️ Luôn đặt SET trong nháy đơn: `tr [a-z] [A-Z]` không nháy có thể bị shell glob thành tên file 1 ký tự trong thư mục hiện tại.
