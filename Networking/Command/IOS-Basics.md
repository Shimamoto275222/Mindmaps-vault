# IOS Basics — lệnh cơ bản của Cisco IOS

> Dùng cho cả router và switch Cisco. Prompt cho biết mode: `R1>` user EXEC · `R1#` privileged EXEC · `R1(config)#` global config.
> Lý thuyết (console, các mode, running/startup-config): [[4-Intro-to-the-CLI]] (Day 4).

## Di chuyển giữa các mode

| Lệnh             | Tác dụng                                                     |
| ---------------- | ------------------------------------------------------------ |
| `enable`         | `>` → `#`                                                    |
| `disable`        | `#` → `>`                                                    |
| `conf t`         | `#` → `(config)#`                                            |
| `exit`           | Lùi **1 mode** · gõ ở `#` hoặc `>` thì **thoát phiên** (log out) |
| `end` / `Ctrl+Z` | Từ **mọi** config mode về thẳng `#`                          |

```text
R1(config-if)# exit     → R1(config)#      (lùi 1 bậc)
R1(config-if)# end      → R1#              (về thẳng #)
```

> `(config-if)#` = mode cấu hình interface (học ở bài sau). Ở `R1(config)#` thì `exit` và `end` như nhau, đều về `R1#`.

## Lệnh theo từng mode

### `R1>` — User EXEC

```text
R1> enable                                 ! (en) lên privileged EXEC
```

### `R1#` — Privileged EXEC

```text
R1# show running-config                    ! (sh run) xem cấu hình đang chạy
R1# show startup-config                    ! xem cấu hình đã lưu
R1# write                                  ! lưu running-config → startup-config
R1# write memory                           ! như trên
R1# copy running-config startup-config     ! (copy run start) như trên
R1# configure terminal                     ! (conf t) vào global config
R1# disable                                ! về user EXEC
```

- `copy <nguồn> <đích>`: ghi **đè toàn bộ** startup-config bằng running-config. IOS hỏi `Destination filename [startup-config]?` → Enter.

> ⭐ Ở mode `#`, `enable` là lệnh khác (chuyển privilege level — `enable ?` chỉ có `<0-15>`, `view`, `<cr>`) → **không gõ `enable secret` ở `#` được**, phải `conf t` trước.

### `R1(config)#` — Global configuration

```text
Router(config)# hostname R1                ! đổi tên thiết bị → prompt thành R1(config)#
R1(config)# enable password cisco          ! mật khẩu vào mode #, lưu plaintext
R1(config)# enable secret Cisco123         ! mật khẩu vào mode #, lưu dạng MD5
R1(config)# service password-encryption    ! mã hoá các mật khẩu plaintext (type 7)
R1(config)# no <lệnh>                      ! huỷ một lệnh đã cấu hình
```

## Khi nào dùng `do`

> Quy tắc: lệnh của mode **`#`** mà đang đứng ở **config mode** → thêm `do` phía trước.

| Lệnh thuộc mode                              | Đang ở `R1#`                     | Đang ở `R1(config)#`             |
| -------------------------------------------- | -------------------------------- | -------------------------------- |
| `#` (`show`, `write`, `copy`…)               | Gõ thẳng: `sh run`               | Thêm `do`: `do sh run`, `do wr`  |
| `(config)#` (`hostname`, `enable secret`…)   | ❌ Không có cách tắt → `conf t` trước | Gõ thẳng                    |

```text
R1(config)# sh run              ← lỗi: % Invalid input
R1(config)# do sh run           ← chạy được, vẫn ở lại config mode
R1# enable secret Cisco123      ← lỗi: ở # thì enable không có tham số secret
```

> Đang cấu hình dở → dùng `do`, khỏi phải `exit` ra rồi `conf t` lại.
> Ở `R1>` thì không xem được `sh run`, phải `enable` lên `#` trước.

## Mẹo gõ lệnh

- `?`: xem các lệnh / tham số có thể dùng
  - `e?` (không cách) → các lệnh bắt đầu bằng `e`
  - `enable ?` (có cách) → các tham số tiếp theo của lệnh `enable`
  - `<cr>` → hết tham số, Enter để chạy lệnh
- `Tab`: tự hoàn thành lệnh
- Viết tắt được nếu không trùng lệnh khác: `en`, `conf t`, `sh run`, `copy run start`

## Mật khẩu & mã hoá

| Lệnh                           | Trong `show running-config` hiện dạng   | Ghi chú                                                 |
| ------------------------------ | --------------------------------------- | ------------------------------------------------------- |
| `enable password`              | Plaintext (bật mã hoá → **type 7**)     | Hiện rõ mật khẩu trong config                           |
| `enable secret`                | **Type 5** (MD5)                        | Luôn được mã hoá, an toàn hơn                           |
| `service password-encryption`  | Đổi mật khẩu plaintext thành **type 7** | Mã hoá yếu, crack được; không ảnh hưởng `enable secret` |

> ⭐ Đặt cả `enable password` và `enable secret` → **chỉ `enable secret` có hiệu lực**, `enable password` bị bỏ qua.
> ⭐ `no service password-encryption` **không giải mã** các mật khẩu đã mã hoá, chỉ là mật khẩu đặt *sau đó* sẽ để plaintext.

## Lưu cấu hình

- Lưu (ở mode `#`, 3 cách cùng kết quả): `write` · `write memory` · `copy running-config startup-config`
- Quy trình thường gặp: `conf t` → cấu hình → `do sh run` kiểm tra → `do wr` lưu
- Vì sao phải lưu: xem [[4-Intro-to-the-CLI#Running-config vs Startup-config]]
