# Day 4 — Intro to the CLI

> Cisco IOS = hệ điều hành của router/switch Cisco, cấu hình qua **CLI** (dòng lệnh).
> Lệnh của bài (chuyển mode, lệnh theo mode, `do`, mẹo gõ lệnh, mật khẩu, lưu config): [[IOS-Basics]]

## Kết nối console

- Cắm vào **console port** của thiết bị: **RJ45** hoặc **USB mini-B**.
- Cáp: **rollover cable** (console cable) — một đầu RJ45, một đầu DB9 (cổng serial của PC), đảo ngược pin: 1↔8, 2↔7, 3↔6, 4↔5.
- Mở bằng terminal emulator (vd PuTTY, chọn Serial) với thông số mặc định:

| Thông số     | Giá trị      |
| ------------ | ------------ |
| Speed (baud) | **9600** bps |
| Data bits    | **8**        |
| Stop bits    | **1**        |
| Parity       | **None**     |
| Flow control | **None**     |

## Các mode của CLI

| Mode                     | Prompt        | Vào bằng                        | Làm được gì                                                 |
| ------------------------ | ------------- | ------------------------------- | ----------------------------------------------------------- |
| **User EXEC**            | `R1>`         | Mặc định khi mới vào            | Chỉ xem rất hạn chế                                         |
| **Privileged EXEC**      | `R1#`         | `enable`                        | Xem toàn bộ (`show`), lưu config — **chưa đổi config được** |
| **Global configuration** | `R1(config)#` | `configure terminal` (`conf t`) | Thay đổi cấu hình                                           |

- Lệnh chuyển mode và lệnh dùng ở từng mode: [[IOS-Basics#Di chuyển giữa các mode]]

## Running-config vs Startup-config

|          | Running-config         | Startup-config                              |
| -------- | ---------------------- | ------------------------------------------- |
| Là gì    | Cấu hình **đang chạy** | Cấu hình nạp khi thiết bị **khởi động lại** |
| Xem bằng | `show running-config`  | `show startup-config`                       |

- Lệnh cấu hình **có hiệu lực ngay** khi gõ (ghi thẳng vào running-config). Lưu chỉ để cấu hình **còn sau khi khởi động lại**:

|                              | Hiệu lực ngay? | Còn sau khi khởi động lại? |
| ---------------------------- | -------------- | -------------------------- |
| Cấu hình xong, chưa lưu      | ✅             | ❌                          |
| Cấu hình xong + lưu          | ✅             | ✅                          |

- Lệnh lưu và quy trình cấu hình → lưu: [[IOS-Basics#Lưu cấu hình]]

> ⭐ Sửa config xong mà không lưu → khởi động lại là mất hết thay đổi.
