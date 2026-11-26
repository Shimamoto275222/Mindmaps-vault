# HTTP header

Liên quan: [[Layer-5-Application]] · [[Port]] · [[OSI-layers]]

## 1. Header là gì
- **Metadata** đi kèm request/response: mô tả message (gửi tới website nào, body kiểu gì, dài bao nhiêu, ai đang gửi, được cache bao lâu...). Dữ liệu chính nằm ở **body**.
- Nằm giữa **start line** và **dòng trống**:

```
POST /api/orders HTTP/1.1\r\n             ← start line (request line)
Host: shop.example.com\r\n                ┐
Content-Type: application/json\r\n        │ header (field-line)
Content-Length: 26\r\n                    │ mỗi dòng 1 cặp  Tên: giá trị
Authorization: Bearer eyJhbGciOi...\r\n   ┘
\r\n                                      ← dòng trống: hết phần header
{"productId": 1, "qty": 2}                ← body (dài đúng 26 byte)
```

- Chia theo vai trò:

| Nhóm                      | Mô tả                               | Ví dụ                                           |
| ------------------------- | ----------------------------------- | ----------------------------------------------- |
| **Request header**        | Client nói về mình / điều mình muốn | Host, User-Agent, Accept, Authorization, Cookie |
| **Response header**       | Server nói về response / về server  | Location, Set-Cookie, Server, Retry-After       |
| **Representation header** | Mô tả **body**, dùng cả 2 chiều     | Content-Type, Content-Length, Content-Encoding  |
| Dùng cả 2 chiều           | Về kết nối hoặc cả message          | Date, Connection, Cache-Control                 |

## 2. Cú pháp & quy tắc (RFC 9110, RFC 9112)

```
field-line = field-name ":" OWS field-value OWS CRLF
                            └ OWS = khoảng trắng tuỳ chọn (space / tab)
```

- ⭐ Tên header **không phân biệt hoa/thường**: `Content-Type` = `content-type` = `CONTENT-TYPE`. Giá trị thì tuỳ header.
- ⭐ **Không được có khoảng trắng giữa tên và `:`** → `Host : example.com` là sai, server phải trả **400 Bad Request**.
- Khoảng trắng **trước/sau giá trị** bị bỏ qua: `Host:   example.com  ` = `Host: example.com`.
- Tên chỉ gồm ký tự **token**: chữ, số và ``!#$%&'*+-.^_`|~`` → không có space, không có `:`.
- Header **lặp lại** → được gộp thành 1, nối bằng `, ` theo đúng thứ tự:
  ```
  Accept: text/html          ┐
  Accept: application/json   ┘ = Accept: text/html, application/json
  ```
  - Ngoại lệ ⭐ `Set-Cookie`: không gộp được (giá trị `Expires=Wed, 21 Oct 2026 ...` có sẵn dấu phẩy) → mỗi cookie 1 dòng riêng.
  - `Host` chỉ được có **1**: thiếu Host hoặc có 2 dòng Host → 400.
- Mỗi dòng kết thúc bằng **CRLF** (`\r\n`). **Dòng trống** (`\r\n` đứng một mình) báo hết phần header.
- Header viết tràn nhiều dòng (dòng sau bắt đầu bằng space, gọi là *obs-fold*) **đã bị cấm** → server trả 400.
- Chuẩn không giới hạn độ dài, nhưng server tự giới hạn (thường ~8–16 KB tổng header) → vượt thì **431 Request Header Fields Too Large**.
- Header tự đặt hay có tiền tố `X-` (`X-Request-Id`, `X-Api-Key`). RFC 6648 khuyên **bỏ** `X-`, nhưng thực tế vẫn gặp rất nhiều.

## 3. Request header hay gặp

| Header             | Ví dụ                                                  | Ý nghĩa                                                                                         |
| ------------------ | ------------------------------------------------------ | ----------------------------------------------------------------------------------------------- |
| ⭐ **Host**         | `Host: www.example.com`                                | Website nào trên server. **Bắt buộc** từ HTTP/1.1 → 1 IP chạy được nhiều website (virtual host) |
| **User-Agent**     | `User-Agent: curl/8.4.0`                               | Browser / app / bot nào đang gửi                                                                |
| **Accept**         | `Accept: text/html, application/json;q=0.9, */*;q=0.8` | Muốn nhận kiểu dữ liệu nào. `q` = độ ưu tiên từ 0 → 1 (mặc định 1)                              |
| Accept-Encoding    | `Accept-Encoding: gzip, br, zstd`                      | Hiểu được kiểu nén nào → server nén body cho nhẹ                                                |
| Accept-Language    | `Accept-Language: vi-VN, vi;q=0.9, en;q=0.8`           | Ngôn ngữ ưa thích                                                                               |
| **Content-Type**   | `Content-Type: application/json`                       | Kiểu của body gửi lên (chỉ khi có body)                                                         |
| **Content-Length** | `Content-Length: 26`                                   | Body dài bao nhiêu **byte**                                                                     |
| **Authorization**  | `Authorization: Bearer eyJhbGciOi...`                  | Chứng minh "tôi là ai" (mục 8)                                                                  |
| **Cookie**         | `Cookie: session=abc123; theme=dark`                   | Gửi lại cookie server đã đặt (mục 6)                                                            |
| Referer            | `Referer: https://www.google.com/`                     | Đi từ trang nào tới. Viết sai chính tả (đúng là *referrer*) từ RFC gốc, giữ luôn tới giờ        |
| Origin             | `Origin: https://app.example.com`                      | Request xuất phát từ website nào (dùng cho CORS, mục 9)                                         |
| If-None-Match      | `If-None-Match: "33a64df5"`                            | "Bản tôi đang có mang ETag này, có gì mới không?" → **304** nếu chưa đổi (mục 7)                |
| If-Modified-Since  | `If-Modified-Since: Wed, 25 Nov 2026 08:00:00 GMT`     | Như trên nhưng so theo thời gian                                                                |
| Range              | `Range: bytes=0-1023`                                  | Chỉ lấy 1 đoạn → **206 Partial Content** (tải tiếp file, tua video)                             |
| Connection         | `Connection: close`                                    | HTTP/1.1 mặc định giữ kết nối (keep-alive). `close` = xong response thì đóng                    |
| Upgrade            | `Upgrade: websocket`                                   | Xin đổi giao thức → **101 Switching Protocols**                                                 |

## 4. Response header hay gặp

| Header             | Ví dụ                                          | Ý nghĩa                                                                |
| ------------------ | ---------------------------------------------- | ---------------------------------------------------------------------- |
| **Content-Type**   | `Content-Type: text/html; charset=utf-8`       | Kiểu body + bảng mã → browser biết hiển thị thế nào                    |
| **Content-Length** | `Content-Length: 1256`                         | Body dài bao nhiêu byte                                                |
| Content-Encoding   | `Content-Encoding: br`                         | Body đã nén bằng gì (chọn trong Accept-Encoding của client)            |
| Transfer-Encoding  | `Transfer-Encoding: chunked`                   | Gửi body thành từng khúc, chưa biết trước tổng độ dài (mục 5)          |
| **Set-Cookie**     | `Set-Cookie: session=abc123; HttpOnly; Secure` | Bảo browser lưu cookie (mục 6)                                         |
| **Location**       | `Location: /login`                             | URL cần tới: đi kèm **3xx** (redirect) và **201** (tài nguyên vừa tạo) |
| **Cache-Control**  | `Cache-Control: max-age=3600`                  | Được cache bao lâu, ai được cache (mục 7)                              |
| ETag               | `ETag: "33a64df5"`                             | "Dấu vân tay" của phiên bản tài nguyên: nội dung đổi → ETag đổi        |
| Last-Modified      | `Last-Modified: Wed, 25 Nov 2026 08:00:00 GMT` | Lần sửa cuối                                                           |
| Date               | `Date: Fri, 27 Nov 2026 10:00:00 GMT`          | Thời điểm server tạo response                                          |
| Server             | `Server: nginx/1.27.0`                         | Phần mềm server. Nên **giấu version** để kẻ tấn công khó dò lỗ hổng    |
| Allow              | `Allow: GET, HEAD`                             | Các method được phép, đi kèm **405 Method Not Allowed**                |
| WWW-Authenticate   | `WWW-Authenticate: Bearer`                     | Cách xác thực, **bắt buộc** đi kèm **401**                             |
| Retry-After        | `Retry-After: 120`                             | Bao nhiêu giây nữa hãy thử lại, đi kèm **429 / 503**                   |
| Accept-Ranges      | `Accept-Ranges: bytes`                         | Server hỗ trợ Range (tải tiếp được)                                    |

## 5. Body: Content-Type, Content-Length, Transfer-Encoding

### Content-Type (MIME type) hay gặp

| MIME type                               | Dùng cho                                                        |
| --------------------------------------- | --------------------------------------------------------------- |
| `text/html`                             | Trang web                                                       |
| `text/plain`                            | Text thuần                                                      |
| `text/css`                              | CSS                                                             |
| `text/javascript`                       | JavaScript (chuẩn hiện tại, `application/javascript` là tên cũ) |
| `application/json`                      | API, phổ biến nhất                                              |
| `application/x-www-form-urlencoded`     | Form HTML mặc định: `name=Viet&age=25`                          |
| `multipart/form-data`                   | Form có **upload file**                                         |
| `application/octet-stream`              | Dữ liệu nhị phân bất kỳ → browser tải về                        |
| `image/png`, `image/jpeg`, `image/webp` | Ảnh                                                             |

### Bên nhận biết body hết ở đâu?
TCP chỉ là một dòng byte liên tục → phải có cách báo body dài bao nhiêu:
1. **Content-Length**: đọc đúng N byte.
2. **Transfer-Encoding: chunked**: đọc từng khúc tới khi gặp khúc dài 0.
3. Không có cả 2:
   - Request → **không có body**.
   - Response (HTTP/1.x) → đọc tới khi server **đóng kết nối**.

- ⭐ Content-Length tính bằng **byte**, không phải số ký tự. Trong UTF-8, `ệ` chiếm 3 byte → `{"name":"Việt"}` có 15 ký tự nhưng dài **17 byte**.
- Sai Content-Length → bên nhận đọc thiếu (body bị cắt) hoặc đứng chờ mãi phần còn thiếu.

### Chunked

```
HTTP/1.1 200 OK
Content-Type: text/plain
Transfer-Encoding: chunked

7\r\n                    ← độ dài khúc, viết bằng HEX: 7 byte
Mozilla\r\n
11\r\n                   ← 0x11 = 17 byte
Developer Network\r\n
0\r\n                    ← khúc dài 0 = hết body
\r\n
```

- Dùng khi server **chưa biết trước tổng độ dài**: trang tạo dần, streaming, AI trả lời từng chữ...
- ⭐ Không gửi **cả** Content-Length lẫn Transfer-Encoding: proxy và backend có thể hiểu độ dài khác nhau → lỗ hổng **request smuggling**. Gặp cả 2 thì Transfer-Encoding thắng và nên coi là lỗi.
- Phân biệt: **Content-Encoding** = body được *nén* thế nào (gzip, br) · **Transfer-Encoding** = body được *chuyển* thế nào (chunked). Transfer-Encoding chỉ có ở HTTP/1.1, HTTP/2 và 3 đã tự chia body thành frame.

## 6. Cookie: Set-Cookie ↔ Cookie
HTTP stateless → cookie giúp server "nhớ" client giữa các request:

```
Browser                                       Server
  │  POST /login (user + pass)         ──►      │
  │                                    ◄──      │  200 OK
  │      Set-Cookie: session=abc123; HttpOnly; Secure; SameSite=Lax; Max-Age=86400
  │                                             │
  │  GET /profile                      ──►      │
  │  Cookie: session=abc123                     │  → tra session abc123 → biết là user nào
```

| Thuộc tính                             | Ý nghĩa                                                                                                                       |
| -------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| `Max-Age=86400` / `Expires=<ngày giờ>` | Sống bao lâu. Không có → **session cookie**, đóng browser là mất                                                              |
| `Domain=example.com`                   | Gửi cho cả các sub domain. Không có → chỉ gửi cho đúng host đã đặt                                                            |
| `Path=/`                               | Chỉ gửi kèm URL có path bắt đầu bằng giá trị này                                                                              |
| ⭐ `Secure`                             | Chỉ gửi qua **HTTPS**                                                                                                         |
| ⭐ `HttpOnly`                           | JavaScript **không đọc được** (`document.cookie`) → dính XSS cũng không bị lấy session                                        |
| ⭐ `SameSite=Strict / Lax / None`       | Có gửi cookie khi request đến từ **website khác** không → chống **CSRF**. Chrome mặc định `Lax`, `None` bắt buộc kèm `Secure` |

- Server đặt mỗi cookie bằng 1 dòng `Set-Cookie`. Browser gửi lên thì gộp tất cả vào **1** header `Cookie`, ngăn cách bằng `; `.
- Browser chỉ gửi cookie về đúng domain đã đặt nó → site A không đọc được cookie của site B.

## 7. Cache: Cache-Control, ETag, 304

| Directive      | Ý nghĩa                                                                       |
| -------------- | ----------------------------------------------------------------------------- |
| `max-age=3600` | Dùng bản cache trong 3600 giây, không cần hỏi server                          |
| ⭐ `no-cache`   | **Được** lưu, nhưng lần nào dùng cũng phải hỏi server trước (revalidate)      |
| ⭐ `no-store`   | **Không được** lưu (dữ liệu nhạy cảm: ngân hàng...)                           |
| `private`      | Chỉ browser được cache, CDN / proxy thì không                                 |
| `public`       | Cả CDN / proxy cũng được cache                                                |
| `immutable`    | Không bao giờ đổi → khỏi revalidate (file có hash trong tên: `app.3f9a1c.js`) |

- ⭐ `no-cache` **không** có nghĩa là "không cache". Muốn không lưu thì dùng `no-store`.

Conditional request (revalidate) với ETag:

```
Lần 1:     GET /logo.png
         ← 200 OK
           ETag: "33a64df5"
           Cache-Control: max-age=60           → browser lưu cache 60s

Trong 60s: dùng luôn bản cache, không gửi request nào

Sau 60s:   GET /logo.png
           If-None-Match: "33a64df5"            → "bản của tôi là 33a64df5"
         ← 304 Not Modified (không có body)     → dùng tiếp bản cache, đỡ tốn băng thông
           (ảnh đã đổi thì trả 200 OK + ảnh mới + ETag mới)
```

- `Last-Modified` ↔ `If-Modified-Since`: cùng cơ chế nhưng so theo thời gian (kém chính xác hơn ETag, chỉ tới giây).

## 8. Xác thực: Authorization

| Kiểu    | Ví dụ                                 | Ghi chú                                                                                                                                      |
| ------- | ------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| Basic   | `Authorization: Basic dXNlcjpwYXNz`   | = base64(`user:pass`). ⭐ base64 chỉ là **encode** (đổi cách viết), **không phải encrypt** → ai bắt được gói là đọc được → **bắt buộc HTTPS** |
| Bearer  | `Authorization: Bearer eyJhbGciOi...` | Token (thường là JWT) nhận được sau khi đăng nhập                                                                                            |
| API key | `X-Api-Key: sk_live_...`              | Header tự đặt, mỗi API một kiểu                                                                                                              |

- Thiếu hoặc sai thông tin xác thực → **401 Unauthorized** + `WWW-Authenticate: Basic realm="admin"` (hoặc `Bearer`).
- Đúng người nhưng không đủ quyền → **403 Forbidden**.

## 9. CORS: gọi API từ website khác
- **Origin** = scheme + host + port. Browser chặn JavaScript của `https://app.example.com` đọc response từ `https://api.other.com` (khác origin), trừ khi server cho phép bằng header.

```
Browser (trang app.example.com)                api.other.com
  OPTIONS /orders/42                    ──►    ← preflight: "có cho gọi không?"
  Origin: https://app.example.com
  Access-Control-Request-Method: DELETE
  Access-Control-Request-Headers: Authorization
                                        ◄──    204 No Content
                                               Access-Control-Allow-Origin: https://app.example.com
                                               Access-Control-Allow-Methods: GET, POST, DELETE
                                               Access-Control-Allow-Headers: Authorization
                                               Access-Control-Max-Age: 600   ← nhớ kết quả 600s
  DELETE /orders/42                     ──►    (request thật)
```

- Preflight xảy ra khi: method khác GET / HEAD / POST, có header như `Authorization`, hoặc `Content-Type: application/json`.
- ⭐ CORS do **browser** thực thi → curl, Postman, server gọi server **không bị** chặn. CORS không phải lớp bảo vệ cho API.
- `Access-Control-Allow-Origin: *` không dùng được khi request gửi kèm cookie (credentials).

## 10. Header bảo mật (response)

| Header                                                           | Tác dụng                                                                                               |
| ---------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| `Strict-Transport-Security: max-age=31536000; includeSubDomains` | **HSTS**: trong 1 năm, browser tự đổi `http://` → `https://`, không cho vào bản HTTP                   |
| `Content-Security-Policy: default-src 'self'`                    | Chỉ cho tải script / style / ảnh từ nguồn được phép → chặn **XSS**                                     |
| `X-Content-Type-Options: nosniff`                                | Cấm browser tự đoán Content-Type                                                                       |
| `X-Frame-Options: DENY`                                          | Cấm nhúng trang vào `<iframe>` của site khác → chống **clickjacking** (bản mới: CSP `frame-ancestors`) |
| `Referrer-Policy: strict-origin-when-cross-origin`               | Giới hạn thông tin gửi đi trong `Referer`                                                              |

## 11. Đi qua proxy / load balancer

```
Client 203.0.113.7 ──► Load balancer 10.0.0.5 ──► Backend
                                                  IP nguồn backend thấy = 10.0.0.5 (của LB),
                                                  không phải của client
```

| Header                                   | Ý nghĩa                                                                                                 |
| ---------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `X-Forwarded-For: 203.0.113.7`           | IP thật của client. Qua nhiều proxy → `client, proxy1, proxy2` (mỗi proxy nối IP nó nhận được vào cuối) |
| `X-Forwarded-Proto: https`               | Client dùng giao thức gì (LB nhận HTTPS, chuyển vào backend bằng HTTP)                                  |
| `X-Forwarded-Host: www.example.com`      | Host gốc client gọi                                                                                     |
| `X-Real-IP: 203.0.113.7`                 | IP client, kiểu hay dùng với nginx                                                                      |
| `Forwarded: for=203.0.113.7;proto=https` | Bản chuẩn (RFC 7239) gộp các header trên                                                                |

- ⭐ Client tự gửi `X-Forwarded-For` giả được → chỉ tin giá trị do **proxy của mình** thêm vào.

## 12. Header trong HTTP/2 và HTTP/3
- Header giữ nguyên ý nghĩa, chỉ đổi cách truyền: dạng nhị phân, nén bằng **HPACK** (HTTP/2) / **QPACK** (HTTP/3) → header lặp lại giữa các request (cookie, user-agent) không phải gửi lại nguyên văn.
- ⭐ Tên header **bắt buộc viết thường**: `content-type`, không phải `Content-Type`.
- Start line được thay bằng **pseudo-header** (bắt đầu bằng `:`):

| HTTP/1.1                   | HTTP/2, HTTP/3                                           |
| -------------------------- | -------------------------------------------------------- |
| `GET /products/1 HTTP/1.1` | `:method: GET` · `:path: /products/1` · `:scheme: https` |
| `Host: www.example.com`    | `:authority: www.example.com`                            |
| `HTTP/1.1 200 OK`          | `:status: 200` (bỏ luôn chữ "OK")                        |

- Các header về kết nối bị **cấm**: `Connection`, `Keep-Alive`, `Transfer-Encoding`, `Upgrade` (HTTP/2 tự quản lý kết nối và frame).

## 13. Xem header thực tế

```bash
curl -I https://example.com            # gửi HEAD → chỉ in response header
curl -v https://example.com            # in cả request (dòng >) lẫn response (dòng <)
curl -H "Accept: application/json" \
     -H "Authorization: Bearer xyz" \
     https://api.example.com/me        # tự thêm header vào request
```

- ⭐ Windows PowerShell 5.1: `curl` là **alias** của `Invoke-WebRequest` (lệnh khác hẳn) → gõ `curl.exe` để dùng curl thật.
- Browser: **F12 → Network** → bấm vào 1 request → tab **Headers**.
