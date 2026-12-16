# Kế hoạch phát triển Core Java – Spring Boot: từ Core mono đến Core microservice

| Mục | Nội dung |
|---|---|
| Mục đích | Lộ trình từng bước dựng một core dùng chung (Microservice Chassis) bằng Java – Spring Boot: Level 1 cho ứng dụng mono (modular monolith), Level 2 cho hệ microservice |
| Phiên bản tham chiếu | Java 25 LTS (hoặc 21 LTS), Spring Boot 4.2 (phát hành 19/11/2026), Spring Framework 7, Hibernate 7, Jackson 3 |
| Repo tham khảo | Đã kiểm tồn tại + đường dẫn / tên class ngày 16/12/2026. Đường dẫn có thể đổi theo phiên bản → tìm theo tên class / thư mục |
| Góc nhìn xuất phát | Core .NET DAS hiện tại (fork nopCommerce 4.x — `DAS.Core.V3`); mỗi bước có dòng đối chiếu DAS / .NET |
| Cách theo dõi | Đánh dấu `- [x]` từng tính năng khi xong; mỗi lựa chọn công nghệ ghi một ADR (xem Phần C) |
| Cập nhật | 16/12/2026: tạo tài liệu; bổ sung Dev Services + không làm wizard cài đặt (bước 1), migration core / service + bảng hệ thống (bước 3), module nghiệp vụ dùng chung (bước 7) |

---

## 0. Cách đọc

Mỗi bước gồm:

- **Mục tiêu** — bước này giải quyết vấn đề gì.
- **Tính năng** — danh sách việc cần làm (checkbox).
- **Kỹ thuật & tên gọi lý thuyết** — tên pattern / nguyên lý kèm nguồn gốc, để tra cứu và nói cùng ngôn ngữ với tài liệu bên ngoài.
- **Công nghệ chọn** — phương án mặc định đề xuất.
- **Nên tìm hiểu thêm** — phương án khác và khi nào nó hơn phương án mặc định.
- **Repo tham khảo — tập trung vào** — repo + thư mục / class cụ thể cần đọc, đọc để lấy gì.
- **Xong khi** — tiêu chí nghiệm thu.
- **Đối chiếu DAS / .NET** — thứ tương đương bạn đã biết.

Viết tắt nguồn:

| Viết tắt | Nguồn |
|---|---|
| GoF | *Design Patterns* — Gamma, Helm, Johnson, Vlissides (1994) |
| PoEAA | *Patterns of Enterprise Application Architecture* — Martin Fowler (2002) |
| EIP | *Enterprise Integration Patterns* — Hohpe & Woolf (2003) |
| DDD | *Domain-Driven Design* — Eric Evans (2003) |
| MSP | *Microservices Patterns* — Chris Richardson + trang microservices.io |
| Release It! | *Release It!* — Michael Nygard |
| SRE | *Site Reliability Engineering* — Google |

### Lộ trình tổng thể

| Bước | Level | Trọng tâm | Kết quả khi xong |
|---|---|---|---|
| 0 | Mono | Khung dự án, BOM, starter | App mẫu chạy chỉ với BOM + 1 starter |
| 1 | Mono | Cấu hình ngoài, Dev Services | Đổi môi trường bằng 1 biến; sai cấu hình → dừng ngay lúc khởi động; dev clone về chạy được ngay |
| 2 | Mono | Tầng Web / API | Lỗi, validate, phân trang, tài liệu API thống nhất |
| 3 | Mono | Tầng dữ liệu | BaseEntity, migration core + service, seed idempotent, lọc động an toàn, Id toàn cục |
| 4 | Mono | Bảo mật & phân quyền | Mặc định chặn; quyền chức năng + quyền dữ liệu tự áp |
| 5 | Mono | Thành phần dùng chung | i18n, cache, event, job, khoá, file, xuất file, mail |
| 6 | Mono | Quan sát (observability) | Log có cấu trúc, metrics, health, trace |
| 7 | Mono | Ranh giới module, module nghiệp vụ dùng chung, test, sinh code | Sample app 2–3 module — **mốc xong Level 1** |
| 8 | Microservice | Chiến lược tách service & dữ liệu | 1 module thành service riêng, DB riêng |
| 9 | Microservice | Config nóng, discovery, gateway | Đổi cấu hình không restart; dev chạy lẫn local + môi trường dev |
| 10 | Microservice | Gọi đồng bộ + chịu lỗi | Một service chết không kéo sập service khác |
| 11 | Microservice | Gọi bất đồng bộ + nhất quán dữ liệu | Outbox, consumer idempotent, saga |
| 12 | Microservice | Quan sát phân tán | 1 trace id xuyên mọi service; SLO + cảnh báo |
| 13 | Microservice | Hợp đồng API + phát hành core | Contract test; core phát hành theo semver |
| 14 | Microservice | Triển khai & vận hành | Deploy không gián đoạn, rollback 1 lệnh — **mốc xong Level 2** |

**Tên gọi của cả kế hoạch:** thứ gọi là "core" ở đây chính là **Microservice Chassis** (MSP) — khung lo các mối quan tâm cắt ngang (cấu hình, log, health, tracing, bảo mật) để service chỉ viết nghiệp vụ. Service mới được sinh từ một **Service Template** (MSP). Ở Level 1 core phục vụ một **Modular Monolith**.

---

# GIAI ĐOẠN A — CORE MONO (MODULAR MONOLITH)

## Bước 0 — Khung dự án & quy ước

**Mục tiêu.** Có bộ khung để mọi phần sau cắm vào; service mới chỉ cần khai báo BOM + starter là chạy.

**Tính năng**

- [ ] Build nhiều module: `core-dependencies` (BOM chốt phiên bản), `core-common` (tiện ích thuần Java, không phụ thuộc Spring), các `core-starter-*` (mỗi mảng một starter), `sample-app`.
- [ ] Mỗi starter = 1 module auto-configuration + khai báo trong `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`; mọi bean dùng `@ConditionalOnMissingBean` để service ghi đè được; bật / tắt bằng property `core.<mảng>.enabled`.
- [ ] Quy ước package, đặt tên; format code tự động (Spotless); kiểm tĩnh (Error Prone / SpotBugs / Checkstyle); null-safety bằng JSpecify (Spring Framework 7 đã dùng).
- [ ] CI: build + test + publish artifact lên registry nội bộ (GitLab Package Registry / Nexus).
- [ ] Thư mục `docs/adr/` ghi quyết định kiến trúc.

**Kỹ thuật & tên gọi lý thuyết**

- **Microservice Chassis**, **Service Template** (MSP) — core lo phần cắt ngang; template tạo service mới.
- **Bill of Materials (BOM)** (Maven) — một nơi chốt phiên bản cho mọi service.
- **Auto-configuration + Conditional beans** (Spring Boot) — hiện thực **Convention over Configuration**: có mặc định hợp lý, ghi đè khi cần.
- **Inversion of Control / Dependency Injection** (Martin Fowler, bài "Inversion of Control Containers and the Dependency Injection pattern", 2004).
- **Architecture Decision Record — ADR** (Michael Nygard, 2011).
- **Semantic Versioning** (semver.org) — đánh số phiên bản core.

**Công nghệ chọn.** Java 25 LTS, Spring Boot 4.2, Maven (đa số repo tham khảo dùng Maven) hoặc Gradle Kotlin DSL; JUnit + AssertJ.

**Nên tìm hiểu thêm**

| Phương án | Hơn phương án mặc định khi nào |
|---|---|
| Gradle (Kotlin DSL) + convention plugins | Core nhiều module, cần build nhanh nhờ cache, logic build tái sử dụng; chính Spring Boot build bằng Gradle |
| Kotlin thay Java | Team muốn null-safety ở ngôn ngữ, code ngắn hơn; Spring hỗ trợ chính thức |
| Spring Initializr (start.spring.io) | Xem bộ dependency chuẩn cho từng tính năng trước khi tự chọn |

**Repo tham khảo — tập trung vào**

- `spring-projects/spring-boot`
  - `starter/` — mỗi starter chỉ là file build khai báo phụ thuộc (vd `spring-boot-starter-webmvc`, `spring-boot-starter-data-jpa`) → học cách chia starter mỏng.
  - `module/spring-boot-*` — Boot 4 tách mỗi công nghệ một module chứa auto-config → học cách viết `@AutoConfiguration` + `@Conditional*`.
  - Docs `documentation/spring-boot-docs/.../reference/pages/features/developing-auto-configuration.adoc` (mục *Creating Your Own Auto-configuration*) — **đọc trước khi viết starter đầu tiên**.
- `YunaiV/yudao-cloud` — thư mục `yudao-framework/`: core chia thành ~18 starter (`yudao-spring-boot-starter-web`, `-mybatis`, `-security`, `-redis`, `-mq`, `-job`, `-excel`, `-biz-tenant`, `-biz-data-permission`, `-protection`, `-env`…) + `yudao-common`; `yudao-dependencies/pom.xml` là BOM. Đây là ví dụ thật gần nhất của "core = tập starter" — đọc cấu trúc, chưa cần đọc code.
- `alibaba/COLA` — `cola-components/` (các starter nhỏ: `exception`, `dto`, `catchlog-starter`, `statemachine`…) + `cola-components-bom`.

**Xong khi.** Tạo app mới chỉ khai báo BOM + 1 starter, khởi động được; tắt một starter bằng property thì bean của nó biến mất; CI xanh và phát hành được artifact.

**Đối chiếu DAS / .NET.** DAS.Core.V3 là một gói NuGet gồm 6 DLL nạp hết cho mọi service (cả Store, Customer, Plugin của nopCommerce). Cơ chế đăng ký: `IUngDungVNStartup` + `IDependencyRegistrar` + quét assembly lúc chạy (`AppDomainTypeFinder`). Spring thay bằng auto-configuration khai báo tĩnh + điều kiện.

---

## Bước 1 — Cấu hình ngoài (Externalized Configuration)

**Mục tiêu.** Một bản build chạy được mọi môi trường; dev đổi môi trường bằng một biến môi trường; sai / thiếu cấu hình thì dừng ngay lúc khởi động.

**Tính năng**

- [ ] Profile theo môi trường (`local`, `dev`, `staging`, `prod`), chọn bằng `SPRING_PROFILES_ACTIVE`.
- [ ] Cấu hình có kiểu: `@ConfigurationProperties` + `@Validated` — thiếu / sai thì app không khởi động, báo rõ key.
- [ ] Nguồn cấu hình từ xa (etcd hoặc phương án khác) cắm qua `spring.config.import`, có tiền tố `optional:` để dev chạy offline bằng file local.
- [ ] Phân tầng: chung toàn hệ thống → riêng service → riêng profile; ghi rõ thứ tự ưu tiên.
- [ ] Secret (mật khẩu DB, khoá thanh toán, client secret) tách khỏi cấu hình thường.
- [ ] Xem cấu hình đang hiệu lực + nguồn của từng key (Actuator `/env`, `/configprops` — chỉ admin, che giá trị secret).
- [ ] Sinh metadata cho IDE gợi ý key (`spring-boot-configuration-processor`).
- [ ] **Dev Services**: dev clone repo về chạy được ngay — chưa có DB / Redis / broker thì Spring Boot tự bật container và tự nối kết nối, không phải nhập gì.
- [ ] **Không làm wizard cài đặt trong app** (form nhập chuỗi kết nối ở lần chạy đầu như DAS). Nếu sau này bán bản cài tại chỗ cho khách: làm công cụ cài đặt riêng (CLI, hoặc trang chỉ mở ở chế độ cài đặt) sinh file cấu hình / giá trị etcd — app không tự ghi cấu hình vào chính nó.

**Kỹ thuật & tên gọi lý thuyết**

- **Dev Services** (tên do Quarkus đặt; Spring Boot dùng cùng tên trong docs) — hạ tầng cho dev tự bật theo nhu cầu, kết nối tự nối qua `ConnectionDetails` / `@ServiceConnection`.
- **Setup wizard / first-run installer** (nopCommerce gọi là *Installation*) — cách DAS đang làm; trái với Externalized Configuration và 12-Factor mục III (Config), V (Build–release–run: không đổi cấu hình lúc chạy), VI (tiến trình không giữ trạng thái trên đĩa).
- **Externalized Configuration** (MSP) — 2 mô hình: *push* (hạ tầng đẩy cấu hình vào: biến môi trường, file mount) và *pull* (service tự kéo từ config server).
- **The Twelve-Factor App — mục III Config** (Adam Wiggins / Heroku, 2011) — cấu hình nằm ngoài code, theo môi trường.
- **Fail-fast** (Jim Shore, IEEE Software 2004) — sai cấu hình phải lộ lúc khởi động, không phải lúc dùng.
- **Options pattern** — tên phía .NET (`IOptions<T>`), tương đương `@ConfigurationProperties`.
- **Config Data API** (Spring Boot 2.4+) — `ConfigDataLocationResolver` + `ConfigDataLoader`: cơ chế cắm nguồn cấu hình mới. **Bootstrap Registry** — chia sẻ client (vd client etcd) giữa lúc nạp cấu hình và lúc ứng dụng chạy.

**Công nghệ chọn (theo góc nhìn DAS hiện tại).** etcd + client chính thức `jetcd`; tự viết loader cho `spring.config.import=optional:etcd:`. Dev Services: `spring-boot-docker-compose` (đọc `compose.yaml` ở gốc repo, tự bật container khi chạy app) hoặc Testcontainers lúc phát triển (`SpringApplication.from(App::main).with(DevContainersConfig.class)`).

Thiết kế etcd cần lưu ý:

- **Profile và địa chỉ etcd lấy từ biến môi trường** (`SPRING_PROFILES_ACTIVE`, `ETCD_ENDPOINTS`), KHÔNG lấy từ etcd — vòng gà–trứng: phải biết môi trường nào mới biết đọc key nào.
- Khoá dạng `/config/application/{profile}/…` (chung) và `/config/{app}/{profile}/…` (riêng); riêng ghi đè chung.
- Dev ghi đè cục bộ bằng biến môi trường / tham số dòng lệnh (luôn ưu tiên hơn file + import). Thứ tự ưu tiên còn lại rất dễ nhầm → đọc kỹ docs `external-config.adoc`.
- etcd không có UI, lịch sử sửa, review → phải tự làm công cụ hoặc chấp nhận dùng `etcdctl`.
- Đổi nóng (watch + refresh) để sang Bước 9.

**Nên tìm hiểu thêm**

| Phương án | Hơn etcd khi nào |
|---|---|
| Kubernetes ConfigMap / Secret + `spring.config.import=configtree:` (có sẵn trong Spring Boot) | Deploy trên K8s: không thêm hạ tầng, phân quyền theo namespace. Đổi nóng cần Spring Cloud Kubernetes hoặc rollout lại |
| Spring Cloud Config Server (backend Git) | Muốn mọi thay đổi cấu hình đi qua Git: review bằng merge request, có lịch sử, rollback |
| Consul KV (Spring Cloud Consul) | Có sẵn loader + watch + UI, kèm service discovery cho Bước 9. ⚠ License BSL từ 2023 |
| Nacos (Spring Cloud Alibaba) | Cần UI quản lý cấu hình theo namespace / nhóm, có lịch sử + rollback, kèm discovery; yudao-cloud, RuoYi-Cloud dùng |
| HashiCorp Vault / OpenBao (fork mã nguồn mở của Vault) + Spring Cloud Vault | Secret: mật khẩu DB cấp động, xoay vòng khoá. Dùng kèm phương án nào cũng được |

**Repo tham khảo — tập trung vào**

- `spring-projects/spring-boot`
  - `core/spring-boot/src/main/java/org/springframework/boot/context/config/ConfigTreeConfigDataLoader.java` — loader ngắn nhất, học khung `ConfigDataLoader`.
  - `smoke-test/spring-boot-smoke-test-bootstrap-registry/` — **ví dụ chính thức một loader tự viết**: `external/svn/SubversionConfigDataLoader` + `META-INF/spring.factories` + dùng Bootstrap Registry chia sẻ client. Chép khung này để viết loader etcd.
  - Docs `reference/pages/features/external-config.adoc` — thứ tự ưu tiên các nguồn cấu hình, `spring.config.import`, `configtree:`.
  - Docs `reference/pages/features/dev-services.adoc` — Docker Compose + Testcontainers lúc phát triển, `@ServiceConnection`.
- `spring-cloud/spring-cloud-consul` — module `spring-cloud-consul-config`: `ConsulConfigDataLocationResolver` (phân tích `consul:` + ghép khoá theo app / profile), `ConsulConfigDataLoader`, `ConsulPropertySource`, `ConfigWatch` (theo dõi thay đổi). Bản thiết kế hoàn chỉnh — thay Consul bằng etcd là ra loader của bạn.
- `etcd-io/jetcd` — README + module `jetcd-core`: đọc theo prefix (`KV.get` với `GetOption` prefix), `Watch`; chú ý vòng đời kết nối.

**Xong khi.** Đổi `SPRING_PROFILES_ACTIVE` là đổi môi trường; thiếu key bắt buộc thì app dừng kèm tên key; `/actuator/env` (quyền admin) cho thấy key lấy từ etcd hay file; tắt etcd thì dev vẫn chạy được bằng file local; máy dev mới clone repo + chạy là có DB, không phải nhập gì.

**Đối chiếu DAS / .NET.** DAS dùng `dotnet-etcd` (có trong tham chiếu của DLL core) + `GlobalAPIConfig` trong `App_Data/appsettings.json`. Khi chưa có chuỗi kết nối, DAS bật màn cài đặt của nopCommerce: `InstallUrlMiddleware` chuyển mọi request về `/install`; `InstallController` + `InstallModel` (`ServerName`, `DatabaseName`, `Username`, `Password`, `CreateDatabaseIfNotExists`…); `DataSettingsManager.SaveSettings` ghi lại cấu hình (suy luận: vào `App_Data/appsettings.json`); rồi `IInstallationService` + `IInstallRequiredDataBU` nạp dữ liệu và khởi động lại. .NET: `IConfiguration` providers + `IOptions<T>` + `ValidateOnStart()`; Dev Services tương đương bên .NET là .NET Aspire.

---

## Bước 2 — Tầng Web / API

**Mục tiêu.** Mọi API cùng một cách trả lỗi, validate, phân trang, tài liệu.

**Tính năng**

- [ ] Xử lý lỗi tập trung: exception nghiệp vụ mang mã lỗi → HTTP status + thông báo theo ngôn ngữ người dùng.
- [ ] Chọn **một** khuôn response và giữ nhất quán: (a) envelope `{code, data, message}` như DAS / yudao `CommonResult`; hoặc (b) trả thẳng dữ liệu, lỗi theo `ProblemDetail` (RFC 9457).
- [ ] Validation dữ liệu vào bằng Jakarta Validation, nhóm create / update; gom mọi lỗi trả một lần.
- [ ] Validation nghiệp vụ (cần đọc DB) tách thành lớp validator riêng.
- [ ] Phân trang + sắp xếp + lọc động, có **whitelist** trường được lọc / sắp xếp.
- [ ] Tài liệu OpenAPI tự sinh; API versioning.
- [ ] Chống request lặp (idempotency key) cho thao tác tạo / thanh toán.
- [ ] Correlation id: nhận hoặc sinh `X-Request-Id`, đưa vào MDC để mọi dòng log có.

**Kỹ thuật & tên gọi lý thuyết**

- **Front Controller** (PoEAA) — `DispatcherServlet`.
- **Problem Details for HTTP APIs — RFC 9457** (thay RFC 7807).
- **Notification pattern** (Fowler, bài "Replacing Throwing Exceptions with Notification in Validations") — gom lỗi thay vì ném lỗi đầu tiên.
- **Bean Validation** (Jakarta Validation 3.x, gốc JSR 380).
- **Specification** (Evans & Fowler) / **Query Object** (PoEAA) — lọc động.
- **Keyset pagination / seek method** (Markus Winand, use-the-index-luke.com) — so với offset pagination.
- **Idempotency Key** (cách làm của Stripe; IETF draft "The Idempotency-Key HTTP Header Field").
- **Correlation Identifier** (EIP).
- **Tolerant Reader** (Fowler) — client bỏ qua trường lạ để giữ tương thích ngược.
- Chiến lược versioning: URI path / header / query param / media type.

**Công nghệ chọn.** Spring MVC (`spring-boot-starter-webmvc`) + virtual threads (`spring.threads.virtual.enabled=true`); `@RestControllerAdvice` + `ProblemDetail`; springdoc-openapi; API versioning có sẵn từ Spring Framework 7.

**Nên tìm hiểu thêm**

| Phương án | Hơn khi nào |
|---|---|
| Spring WebFlux (reactive) | Streaming / SSE / websocket số lượng lớn. Với virtual threads, MVC đủ cho đa số CRUD và dễ debug hơn nhiều |
| Spring for GraphQL | FE cần tự chọn trường, gộp nhiều nguồn trong một truy vấn |
| RSQL (`jirutka/rsql-parser` + `perplexhub/rsql-jpa-specification`) | Lọc động bằng chuỗi gọn (`ten==*abc*;trangThai=in=(1,2)`), chuyển thẳng sang JPA Specification |
| Querydsl (bản bảo trì hiện nay: `OpenFeign/querydsl`) | Truy vấn type-safe sinh từ entity |
| JSON filter tự định nghĩa kiểu Kendo `DataSourceRequest` | Giữ tương thích với FE Angular DAS đang gửi dạng này |

**Repo tham khảo — tập trung vào**

- `jhipster/jhipster-sample-app`
  - `src/main/java/.../web/rest/errors/ExceptionTranslator.java` — map exception → `ProblemDetail` kèm mã lỗi i18n.
  - `src/main/java/.../web/rest/*Resource.java` — controller CRUD, phân trang qua header.
- `YunaiV/yudao-cloud`
  - `yudao-framework/yudao-spring-boot-starter-web/.../web/core/handler/GlobalExceptionHandler.java` — map từng loại exception (validate, nghiệp vụ, hệ thống).
  - `yudao-framework/yudao-common/.../common/exception/ServiceException.java` + `ErrorCode.java` + `enums/GlobalErrorCodeConstants.java` — mô hình mã lỗi.
  - `yudao-common/.../common/pojo/CommonResult.java`, `PageParam.java`, `PageResult.java` — envelope + phân trang.
  - `yudao-spring-boot-starter-protection/.../idempotent/` (`@Idempotent`) — chống request lặp bằng annotation.

**Xong khi.** Ném `ServiceException(ErrorCode)` ở bất kỳ đâu → client nhận đúng status + thông báo theo ngôn ngữ; validate sai → trả đủ danh sách lỗi; lọc trường ngoài whitelist → 400; Swagger UI hiển thị đúng.

**Đối chiếu DAS / .NET.** `BaseAPIController`, `ErrorHandlerStartup`, FluentValidation + `DynamicValidator`, DynamicLinq + Kendo `DataSourceRequest`, Swashbuckle. .NET: `ProblemDetails`, `IExceptionHandler`.

---

## Bước 3 — Tầng dữ liệu

**Mục tiêu.** Entity mới chỉ cần khai báo; audit, xoá mềm, khoá lạc quan, migration tự động; truy vấn động an toàn; Id không bao giờ trùng giữa các DB.

**Tính năng**

- [ ] **Chốt chiến lược Id NGAY TỪ ĐẦU** (kể cả khi mới là mono): UUIDv7 hoặc TSID — để sau này tách service / gộp DB không trùng.
- [ ] Base entity: `id`, `createdBy`, `createdAt`, `updatedBy`, `updatedAt`, `deleted`, `version`.
- [ ] Audit tự động (người dùng hiện tại lấy từ Bước 4).
- [ ] Xoá mềm có lọc mặc định.
- [ ] Optimistic locking (`@Version`) — chặn hai người sửa đè nhau.
- [ ] Migration schema + seed theo phiên bản, chạy lúc khởi động.
- [ ] Base repository / service **mỏng**: CRUD + phân trang + lọc động; hook trước / sau lưu.
- [ ] Sinh mã tự tăng theo mẫu (vd `KH-2026-0001`) an toàn khi chạy song song.
- [ ] Lịch sử thay đổi bản ghi (audit trail).
- [ ] Ranh giới transaction rõ ràng ở tầng service.
- [ ] **Tạo DB thuộc hạ tầng** (IaC / DBA / script khởi tạo container dev); app chỉ chạy migration trên DB đã có — không tạo DB lúc chạy.
- [ ] **Seed idempotent**: chạy lại không nhân đôi dữ liệu; có khoá khi nhiều instance cùng khởi động; dữ liệu mẫu chỉ ở dev (thư mục seed theo profile qua `spring.flyway.locations`); DB có sẵn dùng `spring.flyway.baseline-on-migrate`.
- [ ] **Migration của core starter + của service**: mỗi starter mang script trong jar (vd `classpath:db/migration/core/<starter>`) và chỉ tạo bảng của chính nó; chốt cách tránh trùng version — Flyway instance + bảng lịch sử riêng cho core, hoặc Liquibase gom changelog.
- [ ] **Tắt tự tạo bảng của thư viện ở production** (Quartz, Spring Modulith events, JobRunr, Flowable…) — chép script của thư viện vào migration để có version + review.

**Kỹ thuật & tên gọi lý thuyết**

- **Schema initialization** (thuật ngữ trong docs Spring Boot) — thư viện tự tạo bảng của nó lúc khởi động.
- **Database Seeding**; **Baseline** (Flyway) — đưa DB có sẵn vào quản lý migration; **Repeatable migration** (`R__…`, Flyway) — script chạy lại mỗi khi nội dung đổi (view, seed danh mục).
- **Repository** (DDD; PoEAA).
- **Data Mapper** (PoEAA) — cách Hibernate làm; đối lập **Active Record** (PoEAA).
- **Unit of Work** + **Identity Map** (PoEAA) — chính là persistence context của JPA.
- **Lazy Load** (PoEAA) → bẫy **N+1 select**.
- **Optimistic Offline Lock** (PoEAA) — `@Version`.
- **Specification** (Evans & Fowler) — `JpaSpecificationExecutor`.
- **Layer Supertype** (PoEAA) — BaseEntity.
- **Template Method** (GoF) — hook trong base service; ưu tiên **Composition over Inheritance** (GoF).
- **Interface Segregation Principle** (SOLID — Robert C. Martin) — tránh base interface béo.
- **Evolutionary Database Design** (Fowler & Sadalage) — migration theo phiên bản.
- **Soft Delete**, **Audit Trail**.

**Công nghệ chọn.** Spring Data JPA + Hibernate 7, Flyway, Hibernate Envers (lịch sử), `@SQLRestriction` (xoá mềm), JPA Auditing; DB: SQL Server (như DAS) hoặc PostgreSQL. Id: UUIDv7 (RFC 9562) qua `f4b6a3/uuid-creator`, hoặc TSID qua `vladmihalcea/hypersistence-tsid` (vừa cột `bigint`, sắp theo thời gian).

**Nên tìm hiểu thêm**

| Phương án | Hơn khi nào |
|---|---|
| jOOQ | SQL phức tạp, báo cáo, thống kê; type-safe, không lazy / proxy nên dễ đoán SQL. ⚠ Bản mã nguồn mở chỉ hỗ trợ DB mã nguồn mở — SQL Server cần bản trả phí |
| MyBatis-Plus | Team quen viết SQL; yudao / RuoYi dùng nên đọc code tham khảo dễ; có sẵn interceptor tenant / phân quyền dữ liệu / phân trang |
| Spring Data JDBC | Aggregate DDD đơn giản, không lazy loading, không dirty checking — ít "phép thuật" hơn JPA |
| Liquibase | Cần rollback, nhiều loại DB; **hợp core chia module**: changeSet định danh bằng id + author + file, không cần thứ tự version toàn cục như Flyway (JHipster dùng). Flyway đơn giản hơn với SQL thuần |
| PostgreSQL | Mã nguồn mở, có Row-Level Security (Bước 4), JSONB; jOOQ bản mở hỗ trợ |
| JaVers | Lịch sử thay đổi mức object (diff), không phụ thuộc Hibernate |

**Bảng hệ thống — DAS so với Spring**

| Bảng ở DAS | Spring có sẵn? | Ở core mới |
|---|---|---|
| `MigrationVersionInfo` | ✅ Flyway tự tạo `flyway_schema_history` (Liquibase: `DATABASECHANGELOG` + `DATABASECHANGELOGLOCK`) | Có ngay khi thêm `spring-boot-starter-flyway` |
| `Log` | ❌ | Không ghi log kỹ thuật vào DB — log ra stdout → Loki (bước 6) |
| `ActivityLog`, `ActivityLogType` | ❌ (Actuator `auditevents` mặc định chỉ giữ trong bộ nhớ) | Bảng audit log của core (bước 4) |
| `Setting` | ❌ | etcd / ConfigMap (bước 1); thiết lập người dùng sửa được → bảng của starter |
| `Language`, `LocaleStringResource`, `LocalizedProperty` | ❌ (`MessageSource` mặc định đọc file) | `MessageSource` đọc DB (bước 5) |
| `PermissionRecord` + mapping | ❌ | Danh mục quyền đồng bộ từ annotation (bước 4) |
| `Customer`, `Store`, `UrlRecord`, `GenericAttribute` | ❌ | Bỏ — đồ thừa của nopCommerce |
| `PhieuGuiDuyet` (service Requests) | ❌ | Module nghiệp vụ dùng chung (bước 7) hoặc Flowable (tự tạo bảng `ACT_*`) |
| Bảng nghiệp vụ (`TableFor<Entity>`) | ⚠️ `spring.jpa.hibernate.ddl-auto=update` tạo từ entity — chỉ để thử | Migration Flyway (sinh bản nháp từ entity rồi review) |

Thư viện tự mang bảng, bật tự tạo bằng property: Quartz `spring.quartz.jdbc.initialize-schema`, Spring Batch `spring.batch.jdbc.initialize-schema`, Spring Session JDBC `spring.session.jdbc.initialize-schema`, Spring Modulith `spring.modulith.events.jdbc.schema-initialization.enabled`, Flowable `flowable.database-schema-update`, JobRunr tự tạo mặc định; ShedLock không tự tạo — phải viết migration.

**Repo tham khảo — tập trung vào**

- `jhipster/jhipster-sample-app`
  - `src/main/java/.../domain/AbstractAuditingEntity.java` — audit bằng JPA Auditing.
  - `src/main/resources/config/liquibase/` (`master.xml` gom nhiều changelog, `changelog/`, `data/`, `fake-data/`) — tổ chức migration + seed, tách dữ liệu mẫu.
- `YunaiV/yudao-cloud` — `yudao-framework/yudao-spring-boot-starter-mybatis/`
  - `core/dataobject/BaseDO.java` — base entity (người tạo / sửa, xoá mềm).
  - `core/handler/DefaultDBFieldHandler.java` — tự điền người / lúc tạo-sửa.
  - `core/mapper/BaseMapperX.java` — CRUD + phân trang mỏng (so với `IRepository<T>` 41 hàm của DAS).
- `vladmihalcea/hypersistence-utils` — kiểu JSON / mảng cho Hibernate; blog vladmihalcea.com là nguồn tốt nhất về hiệu năng JPA (N+1, batch, fetch).
- **Không làm theo:** `YunaiV/yudao-cloud` → `sql/<loại DB>/ruoyi-vue-pro.sql`, `quartz.sql` — schema là file SQL tĩnh chạy tay, không có Flyway / Liquibase.

**Xong khi.** Entity mẫu chỉ `extends BaseEntity` là có đủ audit / xoá mềm / version; test Testcontainers chạy migration trên DB thật; hai request sửa cùng bản ghi → request sau nhận 409; sinh mã song song 100 luồng không trùng; khởi động 3 instance cùng lúc trên DB trống → migration + seed chạy đúng một lần; thêm một starter có bảng riêng không làm vỡ thứ tự migration của service.

**Đối chiếu DAS / .NET.** `IRepository<T>` (41 tên hàm, họ `Default*`), `SetDefaultEntityPropsAsync`, FluentMigrator, linq2db, `AutoGenerateCodeAsync`, `DefaultCloneToHistory`. Migration có hai loại cài mới / cập nhật (`MigrationProcessType.Installation`, `SkipMigrationOnInstall` / `SkipMigrationOnUpdate`); seed chạy lúc khởi động (`MigartionSeedDataWithApplicationStartedStartupTask` — ai-apis gotchas §12: chạy song song). Core sinh 16 bảng hệ thống nopCommerce (gồm `MigrationVersionInfo`) vào mọi DB service — kiểm `DaoTao_Hieu` @108 ngày 16/12/2026: `Log` 8.688 dòng, `Customer` 34, `Store` 1; `Setting`, `LocaleStringResource`, `UrlRecord` rỗng. .NET: EF Core (`DbContext` = Unit of Work), global query filter.

---

## Bước 4 — Bảo mật & phân quyền

**Mục tiêu.** Mặc định chặn; quyền chức năng khai báo ngay tại code; phân quyền dữ liệu theo đơn vị tự áp, không phụ thuộc việc dev nhớ.

**Tính năng**

- [ ] Xác thực: JWT từ SSO (OIDC) — ứng dụng là resource server.
- [ ] Ngữ cảnh người dùng hiện tại (id, đơn vị, quyền, tenant) truy cập được ở mọi tầng.
- [ ] Quyền chức năng: annotation trên endpoint → lúc khởi động quét + đồng bộ danh mục quyền vào DB; endpoint thiếu annotation → test đỏ (deny by default).
- [ ] Phân quyền dữ liệu (row-level): lọc theo đơn vị / người tạo tự áp vào truy vấn; có cách tắt có kiểm soát cho job hệ thống.
- [ ] Multi-tenant (nếu là SaaS nhiều khách hàng).
- [ ] Chống IDOR / BOLA: getById / update / delete cũng đi qua lọc dữ liệu, không chỉ danh sách.
- [ ] CORS, CSRF (nếu dùng cookie), security headers, chống XSS lưu trữ (sanitize HTML đầu vào).
- [ ] Nhật ký thao tác (ai làm gì, lúc nào, trên bản ghi nào).
- [ ] Giới hạn tần suất (rate limit) cho đăng nhập / API nhạy cảm.

**Kỹ thuật & tên gọi lý thuyết**

- **OAuth 2.0** (RFC 6749), **OpenID Connect**, **JWT** (RFC 7519); **Access Token** pattern (MSP).
- **RBAC** (mô hình NIST), **ABAC**, **ReBAC** (bài báo Google *Zanzibar*, 2019).
- **Row-Level Security**.
- **BOLA — Broken Object Level Authorization** (OWASP API Security Top 10 2023, mục API1) — tên mới của IDOR.
- **Deny by default**, **Principle of Least Privilege**, **Defense in Depth**.
- **Chain of Responsibility** (GoF) — security filter chain.
- **Proxy** (GoF) / AOP — method security `@PreAuthorize`.
- Multi-tenancy: **shared schema + discriminator** / **schema-per-tenant** / **database-per-tenant**.
- **Audit Logging** (MSP).
- **Token bucket** — thuật toán rate limit.

**Công nghệ chọn.** Spring Security 7 (`spring-boot-starter-security-oauth2-resource-server`), method security; phân quyền dữ liệu bằng Hibernate `@Filter` hoặc Specification tiêm tự động; Bucket4j cho rate limit.

**Nên tìm hiểu thêm**

| Phương án | Hơn khi nào |
|---|---|
| Keycloak | IdP mã nguồn mở đầy đủ (SSO, MFA, liên kết AD / Google) — khi không muốn tự duy trì SSO riêng như DAS |
| Spring Authorization Server | Tự dựng IdP bằng Spring khi cần tuỳ biến sâu |
| PostgreSQL Row-Level Security | Lọc dữ liệu ở tầng DB — truy vấn native / báo cáo cũng không lọt |
| OpenFGA / SpiceDB (ReBAC kiểu Zanzibar) | Quyền theo quan hệ phức tạp: chia sẻ tài liệu, phân cấp thư mục, kế thừa quyền |
| jCasbin / OPA | Chính sách ABAC tách khỏi code, đổi không cần deploy |

**Repo tham khảo — tập trung vào**

- `spring-projects/spring-security-samples` — `servlet/spring-boot/java/oauth2/resource-server/`: `static` (JWT khoá tĩnh — chạy local không cần IdP), `multi-tenancy` (nhiều issuer), `opaque`; `servlet/spring-boot/java/oauth2/authorization-server/` nếu tự dựng IdP.
- `YunaiV/yudao-cloud`
  - `yudao-spring-boot-starter-biz-data-permission/`: `core/rule/DataPermissionRule.java` (giao diện luật), `core/rule/dept/DeptDataPermissionRule.java` (lọc theo phòng ban — tương đương `DefaultFiltersWithDonVi`), `core/db/DataPermissionRuleHandler.java` (gắn luật vào SQL).
  - `yudao-spring-boot-starter-biz-tenant/`: `TenantContextHolder`, `TenantBaseDO`, `config/YudaoTenantAutoConfiguration.java`.
  - `yudao-spring-boot-starter-protection/.../ratelimiter/` (`@RateLimiter`).
- `yangzongzhuan/RuoYi-Vue` — `ruoyi-common/.../annotation/DataScope.java` + `ruoyi-framework/.../aspectj/DataScopeAspect.java`: cách đơn giản nhất (AOP nối chuỗi SQL). Đọc để hiểu ý tưởng, **không chép** — nối chuỗi SQL khó kiểm, dễ lỗi.
- `jhipster/jhipster-sample-app` — `security/SecurityUtils.java` (lấy người dùng hiện tại).

**Xong khi.** Người dùng đơn vị A gọi list / getById / update bản ghi đơn vị B → không thấy / 404; endpoint mới không khai báo quyền → test đỏ; danh mục quyền tự có trong DB sau khi deploy; đăng nhập sai liên tục bị chặn tạm.

**Đối chiếu DAS / .NET.** SSO riêng (`das.core.sso`), `IWorkContext`, `DangKyQuyenChucNangStartupTask`, `DefaultFiltersWithDonVi`, `IDORStartup`, `StoredXSSStartup`. .NET: `[Authorize(Policy=…)]`, EF Core global query filter (≈ Hibernate `@Filter`).

---

## Bước 5 — Thành phần dùng chung

**Mục tiêu.** Các tiện ích hạ tầng mọi module cần, mỗi cái một starter bật / tắt được.

**Tính năng**

- [ ] **i18n thông báo**: `MessageSource` tự viết đọc bản dịch từ DB + cache; thiếu khoá → log cảnh báo + trả khoá.
- [ ] **Cache**: local (Caffeine) + phân tán (Redis); quy ước khoá `{module}:{entity}:{id}`; TTL; xoá cache khi dữ liệu đổi; công cụ xoá cache cho admin.
- [ ] **Event trong tiến trình**: `ApplicationEventPublisher` + `@TransactionalEventListener`; lưu bền event để không mất khi crash.
- [ ] **Job định kỳ** không chạy trùng khi có nhiều instance; job nền có retry.
- [ ] **Khoá phân tán** cho thao tác không được chạy song song.
- [ ] **Lưu file**: interface `FileStorage` + nhiều adapter (local / S3 / MinIO).
- [ ] **Xuất Excel / Word**: Excel dữ liệu lớn; Word theo file mẫu.
- [ ] **Gửi email / thông báo**: template, gửi nền, retry.

**Kỹ thuật & tên gọi lý thuyết**

- **Cache-Aside** (Microsoft Azure Architecture Center); **Cache Stampede / Thundering Herd**; câu nổi tiếng "There are only two hard things in Computer Science: cache invalidation and naming things" (Phil Karlton).
- **Observer** (GoF) / **Domain Event** (DDD; Vaughn Vernon — *Implementing DDD*).
- **Event Publication Registry** của Spring Modulith ≈ **Transactional Outbox** (MSP) thu nhỏ trong một tiến trình.
- **Distributed Lock** + **fencing token** (Martin Kleppmann, "How to do distributed locking", 2016 — phê bình Redlock).
- **Leader Election** — chỉ một instance chạy job.
- **Strategy** (GoF) + **Ports & Adapters** — `FileStorage` nhiều nơi lưu.
- **Template Method** (GoF) — khung xuất file chung.

**Công nghệ chọn.** Spring Cache + Caffeine + Redis (Lettuce / Redisson); Spring Modulith events; `@Scheduled` + ShedLock; Redisson lock; AWS SDK v2 (S3 / MinIO); Apache POI (SXSSF cho file lớn); poi-tl (Word theo mẫu); Spring Mail + Thymeleaf / FreeMarker.

**Nên tìm hiểu thêm**

| Phương án | Hơn khi nào |
|---|---|
| JobRunr | Job nền lưu DB, có dashboard, retry — gọn hơn Quartz cho job một lần / định kỳ; Spring Modulith có tích hợp (`spring-modulith-events-jobrunr`) |
| Quartz cluster | Lịch phức tạp (cron + calendar); DAS đang dùng nên quen |
| Valkey | Fork mã nguồn mở (BSD) của Redis sau khi Redis đổi license năm 2024 |
| docx4j | Thao tác Word sâu hơn poi-tl (sửa cấu trúc, trộn tài liệu) |

**Repo tham khảo — tập trung vào**

- `spring-projects/spring-modulith` — `spring-modulith-events/` (`-core`, `-jpa` / `-jdbc` lưu event, `-amqp` / `-kafka` đẩy ra ngoài) + docs mục *Working with Application Events*.
- `lukas-krecan/ShedLock` — README: `@SchedulerLock`, chọn lock provider JDBC / Redis.
- `jobrunr/jobrunr` — README + ví dụ Spring Boot.
- `YunaiV/yudao-cloud`
  - `yudao-module-infra/yudao-module-infra-server/.../framework/file/core/client/`: `FileClient` + `S3FileClient`, `LocalFileClient`, `FtpFileClient`, `SftpFileClient`, `DBFileClient` — Strategy chọn nơi lưu theo cấu hình.
  - `yudao-spring-boot-starter-protection/`: `idempotent`, `lock4j`, `ratelimiter` — chống lặp / khoá / giới hạn tần suất bằng annotation.
  - `yudao-spring-boot-starter-redis`, `-job`, `-excel`.
- `Sayi/poi-tl` — README: cú pháp thẻ trong file Word mẫu (`{{bien}}`, bảng lặp, ảnh).
- `jhipster/jhipster-sample-app` — `config/CacheConfiguration.java`, `config/AsyncConfiguration.java`.

**Xong khi.** Thêm bản dịch vào DB → hiện sau khi xoá cache bằng công cụ admin; 3 instance chạy cùng job → job chạy đúng 1 lần; crash giữa chừng → event chưa xử lý được phát lại khi khởi động; đổi nơi lưu file chỉ bằng cấu hình.

**Đối chiếu DAS / .NET.** `ILocalizationService` (bản dịch trong DB), `IStaticCacheManager`, `IEventPublisher` + `IConsumer<T>`, Quartz + DistributedLock, `das.core.files`, ClosedXML / EPPlus, xuất báo cáo theo biểu mẫu Word.

---

## Bước 6 — Quan sát (observability) trong mono

**Mục tiêu.** Lỗi production truy được từ một request id; có số đo để biết hệ thống khoẻ hay không.

**Tính năng**

- [ ] Log có cấu trúc (JSON) + correlation id / trace id trên mọi dòng.
- [ ] Health check tách liveness / readiness; kiểm DB, Redis, broker.
- [ ] Metrics: HTTP (lưu lượng, lỗi, độ trễ), JVM, pool kết nối DB, số liệu nghiệp vụ (số đơn, số bài nộp).
- [ ] Tracing — bật ngay ở mono để thấy truy vấn chậm (chuẩn bị cho Bước 12).
- [ ] Theo dõi exception tập trung (gom nhóm lỗi, cảnh báo).
- [ ] Nhật ký nghiệp vụ (audit log) tách khỏi log kỹ thuật.

**Kỹ thuật & tên gọi lý thuyết**

- Nhóm **Observability patterns** (MSP): **Log Aggregation**, **Application Metrics**, **Distributed Tracing**, **Exception Tracking**, **Health Check API**, **Audit Logging**.
- **Four Golden Signals** (SRE): latency, traffic, errors, saturation.
- **RED method** (Tom Wilkie) cho service; **USE method** (Brendan Gregg) cho tài nguyên.
- **Correlation Identifier** (EIP); **W3C Trace Context**.

**Công nghệ chọn.** Structured logging có sẵn trong Spring Boot (định dạng ECS / Logstash / GELF), Actuator, Micrometer + Prometheus + Grafana, `spring-boot-starter-opentelemetry`.

**Nên tìm hiểu thêm**

| Phương án | Hơn khi nào |
|---|---|
| `grafana/otel-lgtm` (Loki + Grafana + Tempo + Mimir trong 1 container) | Môi trường quan sát cho dev chạy bằng 1 lệnh |
| OpenTelemetry Java agent | Không sửa code, tự instrument nhiều thư viện — so với Micrometer (cách của Spring) |
| Sentry | Exception tracking có UI, gom nhóm lỗi, gắn release |
| SigNoz | Nền tảng quan sát all-in-one mã nguồn mở |

**Repo tham khảo — tập trung vào**

- `spring-projects/spring-boot` — docs `reference/pages/features/logging.adoc` (structured logging), `actuator/observability.adoc`, `actuator/tracing.adoc`, `actuator/endpoints.adoc` (probe liveness / readiness).
- `grafana/docker-otel-lgtm` — README + `examples/java/` (gửi log / metric / trace từ app Java).
- `spring-petclinic/spring-petclinic-microservices` — `docker/` (cấu hình Prometheus, dashboard Grafana có sẵn) + `docker-compose.yml`.

**Xong khi.** Từ một lỗi người dùng báo (kèm request id) tìm được toàn bộ log + trace; Grafana có dashboard golden signals; probe dùng được cho K8s.

**Đối chiếu DAS / .NET.** DAS có MiniProfiler. .NET: OpenTelemetry .NET, Serilog.

---

## Bước 7 — Ranh giới module, kiểm thử, sinh code (đóng Level 1)

**Mục tiêu.** App mono chia module nghiệp vụ rõ ràng, có test bảo vệ ranh giới — sẵn sàng tách service về sau mà không phải viết lại.

**Tính năng**

- [ ] Module nghiệp vụ = package cấp 1 (`catalog`, `organization`, `training`…); chỉ lộ API công khai, module khác không đụng entity / repository nội bộ.
- [ ] Giao tiếp giữa module: gọi interface công khai hoặc event — **không join chéo bảng của module khác**.
- [ ] Test kiến trúc: ranh giới module, phân tầng, quy ước đặt tên, "endpoint phải có annotation quyền".
- [ ] Chiến lược test: unit (luật nghiệp vụ thuần), slice test (`@WebMvcTest`, `@DataJpaTest`), integration với Testcontainers.
- [ ] Sinh code CRUD (BE + FE Angular + migration) từ định nghĩa entity.
- [ ] Tài liệu module tự sinh (sơ đồ module / C4).
- [ ] **Module nghiệp vụ dùng chung** (gửi duyệt / phê duyệt, thông báo, đính kèm): module riêng có API + event công khai; module nghiệp vụ chỉ khai báo "đối tượng này cần duyệt", không tự làm bảng duyệt. Trạng thái duyệt dùng máy trạng thái + bảng lịch sử duyệt. Không đặt trong core hạ tầng.
- [ ] **Sample app 2–3 module mẫu chạy đủ mọi starter → mốc hoàn thành Level 1.**

**Kỹ thuật & tên gọi lý thuyết**

- **Generic / Supporting Subdomain** (DDD) — nghiệp vụ không cốt lõi nhưng nhiều nơi cần (gửi duyệt / phê duyệt) → module dùng chung hoặc sản phẩm có sẵn (BPM), không nhét vào core hạ tầng.
- **State** (GoF) / **State Machine** — trạng thái duyệt và các chuyển trạng thái hợp lệ.
- **Modular Monolith** (Simon Brown — talk "Modular Monoliths"; Kamil Grzybek).
- **Bounded Context** (DDD).
- **Hexagonal Architecture / Ports & Adapters** (Alistair Cockburn, 2005); **Clean Architecture** (Robert C. Martin); **Package by Feature** (so với Package by Layer).
- **Architecture Fitness Function** (Ford, Parsons, Kua — *Building Evolutionary Architectures*) — test tự động bảo vệ kiến trúc.
- **Test Pyramid** (Mike Cohn).
- **C4 model** (Simon Brown) — sơ đồ kiến trúc 4 mức.
- **Scaffolding / Code generation**.

**Công nghệ chọn.** Spring Modulith (`ApplicationModules.of(App.class).verify()`, `@ApplicationModuleTest`, `Documenter`), ArchUnit, Testcontainers + `@ServiceConnection`, `spring-boot-docker-compose`; generator tự viết (template FreeMarker) hoặc JHipster.

**Nên tìm hiểu thêm**

| Phương án | Hơn khi nào |
|---|---|
| JHipster JDL | Sinh entity + CRUD + FE Angular từ một file JDL; FE Angular gần stack DAS — dùng thẳng hoặc học cách tổ chức template |
| Generator của yudao (`yudao-module-infra`, `CodegenServiceImpl` + `resources/codegen/`) | Sinh BE + FE + SQL từ bảng DB có sẵn, chạy trong admin |
| jMolecules | Annotation DDD (`@AggregateRoot`, `@ValueObject`…) + rule ArchUnit tương ứng; Spring Modulith hỗ trợ |
| Flowable (BPMN) cho gửi duyệt / phê duyệt | Quy trình duyệt nhiều bước, rẽ nhánh, người duyệt xác định lúc chạy, vẽ được; tự tạo bảng `ACT_*`. Tự viết máy trạng thái đủ khi luồng duyệt cố định |
| `cola-component-statemachine` (COLA) | Máy trạng thái nhẹ, khai báo bằng code — đủ cho luồng duyệt cố định |

**Repo tham khảo — tập trung vào**

- `spring-projects/spring-modulith` — `spring-modulith-examples/spring-modulith-example-full` (module order / inventory, test `verify()`, `Documenter`); readme của `spring-modulith-examples/`.
- `ddd-by-examples/library` — `src/main/java/io/pillopl/library/lending/` (aggregate, domain event, policy — module nghiệp vụ phức tạp) so với `catalogue/` (module CRUD đơn giản); README (event storming → code). Học cách đối xử khác nhau với module phức tạp và module CRUD.
- `thombergs/buckpal` — Hexagonal trên Spring (đi kèm sách *Get Your Hands Dirty on Clean Architecture*); cập nhật lần cuối 2024 → đọc cấu trúc package, không chép phiên bản thư viện.
- `alibaba/COLA` — `cola-archetypes/cola-archetype-service` + `cola-archetype-web` (khung adapter / app / domain / infrastructure).
- `kgrzybek/modular-monolith-with-ddd` — **viết bằng C# / .NET** (quen với bạn): README dài và kỹ nhất về modular monolith (module, integration event, outbox / inbox, test kiến trúc) — đọc khái niệm, áp sang Spring.
- `jhipster/jhipster-sample-app` — `src/test/java/.../TechnicalStructureTest.java` (ArchUnit kiểm phân tầng); file `.jhipster/` (định nghĩa entity để sinh code).
- `YunaiV/yudao-cloud` — `yudao-module-bpm/` (gửi duyệt / phê duyệt bằng Flowable: định nghĩa quy trình, việc chờ tôi duyệt, lịch sử duyệt) — đối chiếu với Trung tâm phê duyệt của DAS.
- `alibaba/COLA` — `cola-components/cola-component-statemachine` (máy trạng thái nhẹ).

**Xong khi.** Thêm một phụ thuộc trái ranh giới → `verify()` đỏ; sample app 2–3 module chạy đủ starter; sinh một màn CRUD mới (BE + FE) trong dưới 30 phút; một module mẫu gắn gửi duyệt chỉ bằng khai báo, không tạo bảng duyệt riêng.

**Đối chiếu DAS / .NET.** FE das.iso.web có `pnpm deps:check` (cùng ý tưởng fitness function); BE DAS chia theo repo service, trong một service không có kiểm ranh giới. Gửi duyệt / phê duyệt ở DAS là service Requests (`das.core.requests.api`, bảng `PhieuGuiDuyet`, entity ở `das.shared.common`); FE đăng ký Trung tâm phê duyệt ở 12 chỗ; trạng thái CommonStatus 1–9.

---

# GIAI ĐOẠN B — CORE MICROSERVICE

> **Điều kiện sang giai đoạn B:** có lý do thật để tách — team riêng, tải / scale riêng, chu kỳ deploy riêng, yêu cầu cô lập lỗi / bảo mật. Xem **Monolith First** và **Microservice Premium** (Martin Fowler, 2015). Tách khi chưa cần dễ thành **distributed monolith** — tệ hơn cả monolith.

## Bước 8 — Chiến lược tách service & dữ liệu

**Mục tiêu.** Tách từng module thành service mà hệ thống vẫn chạy liên tục — không "big bang".

**Tính năng** (phần lớn là quyết định + quy ước, ít code)

- [ ] Tiêu chí chọn module tách đầu tiên: ít phụ thuộc, có lý do scale / deploy riêng. Module nghiệp vụ dùng chung (bước 7: gửi duyệt / phê duyệt, thông báo) thường là ứng viên tách sớm — nhiều module gọi tới, ít phụ thuộc ngược (như service Requests ở DAS).
- [ ] Mỗi service sở hữu DB riêng; nơi khác chỉ truy cập qua API / event (kiểm bằng phân quyền DB).
- [ ] Dữ liệu cần đọc chéo: gọi API (API Composition) hoặc giữ bản sao chỉ-đọc cập nhật qua event (CQRS read model).
- [ ] Lớp chống "ô nhiễm" khi gọi hệ thống cũ (vd hệ .NET DAS nếu chạy song song).
- [ ] Kiểm lại Id toàn cục (đã chốt ở Bước 3) — tham chiếu chéo DB không trùng.

**Kỹ thuật & tên gọi lý thuyết**

- **Strangler Fig Application** (Fowler, 2004) — thay dần hệ cũ từ rìa vào.
- **Branch by Abstraction** (Paul Hammant); **Parallel Run** — chạy song song cũ / mới để so kết quả.
- **Database per Service** vs **Shared Database** (MSP) — DB dùng chung là anti-pattern khi đã tách.
- **API Composition**, **CQRS** (Greg Young; MSP).
- **Anti-Corruption Layer** (DDD).
- **Decompose by Business Capability / by Subdomain** (MSP).
- **Conway's Law** / **Inverse Conway Maneuver** — ranh giới service theo cấu trúc team.

**Công nghệ chọn.** Không thêm mới — dùng công cụ của Bước 9–11.

**Nên tìm hiểu thêm.** Sách *Monolith to Microservices* (Sam Newman) — các pattern tách dữ liệu; Debezium (CDC) để đồng bộ dữ liệu trong lúc tách dở.

**Repo tham khảo — tập trung vào**

- `YunaiV/ruoyi-vue-pro` ↔ `YunaiV/yudao-cloud` — **cùng tác giả, cùng `yudao-framework`, cùng module** (`yudao-module-system`, `-infra`, `-bpm`, `-pay`…) ở 2 dạng mono / cloud → so sánh để thấy phần core nào giữ nguyên, phần nào chỉ cloud mới có (`yudao-gateway`, starter `-rpc`, `-env`).
- `macrozheng/mall` ↔ `macrozheng/mall-swarm` — thương mại điện tử (gần nopCommerce) ở 2 dạng; ở bản swarm xem `mall-common` (phần dùng chung), `mall-auth`, `mall-gateway`, `mall-monitor`.
- `microservices-patterns/ftgo-application` — mỗi `ftgo-*-service` một DB; đọc `ftgo-order-service` (domain + API) và docker-compose để thấy ranh giới.

**Xong khi.** Một module chạy thành service riêng với DB riêng; các phần còn lại không còn truy cập trực tiếp DB của nó.

---

## Bước 9 — Cấu hình nóng, service discovery, API gateway

**Mục tiêu.** Đổi cấu hình không restart; service tìm nhau theo tên; một cửa ngõ duy nhất cho client; dev chạy một service ở máy mình mà vẫn dùng chung các service khác trên môi trường dev.

**Tính năng**

- [ ] Watch nguồn cấu hình → refresh bean (`@RefreshScope`) / rebind `@ConfigurationProperties` không restart.
- [ ] Phân tầng global → service → profile → instance, có công cụ xem giá trị hiệu lực + nguồn.
- [ ] Service discovery.
- [ ] API Gateway: định tuyến, xác thực token tại cửa ngõ, rate limit, CORS, log truy cập.
- [ ] Cách ly môi trường cho dev: request mang "tag" của dev được định tuyến về instance chạy ở máy dev.

**Kỹ thuật & tên gọi lý thuyết**

- **Externalized Configuration** (dạng pull + refresh).
- **Service Registry**; **Client-side Discovery** vs **Server-side Discovery**; **Self Registration** vs **3rd Party Registration** (MSP).
- **API Gateway** (MSP); **Backends for Frontends — BFF** (Sam Newman; gốc từ SoundCloud) — mỗi loại client (web, mobile) một gateway riêng.
- **Edge Service**; **Rate Limiting** (token bucket / leaky bucket).

**Công nghệ chọn (theo DAS hiện tại).** etcd watch (jetcd) + Spring Cloud Context (`ContextRefresher`, `@RefreshScope`); gateway: nginx (DAS đang dùng) hoặc Spring Cloud Gateway.

**Nên tìm hiểu thêm**

| Phương án | Hơn khi nào |
|---|---|
| Kubernetes Service + DNS | Chạy trên K8s thì discovery là của nền tảng (server-side) — không cần Eureka / Consul |
| Spring Cloud Kubernetes | Đọc ConfigMap + tự reload, discovery qua API K8s |
| Kubernetes Gateway API + Envoy Gateway / Kong / APISIX | Gateway ở tầng hạ tầng, cấu hình khai báo. Spring Cloud Gateway khi cần logic Java (token relay, gộp API) |
| Spring Cloud Bus | Phát lệnh refresh cấu hình tới mọi instance qua RabbitMQ / Kafka |
| Consul / Nacos | Discovery + config một chỗ khi không chạy K8s |

**Repo tham khảo — tập trung vào**

- `spring-petclinic/spring-petclinic-microservices` — `spring-petclinic-config-server` (config tập trung), `spring-petclinic-discovery-server` (Eureka), `spring-petclinic-api-gateway` (Spring Cloud Gateway + gộp API), `charts/` (Helm cho K8s).
- `spring-cloud/spring-cloud-consul` — `spring-cloud-consul-config/.../ConfigWatch.java`: theo dõi thay đổi + bắn sự kiện refresh → chép cơ chế cho etcd.
- `YunaiV/yudao-cloud`
  - `yudao-gateway/.../gateway/filter/` — `security` (xác thực tại gateway), `cors`, `logging`, `grey` (định tuyến bản thử nghiệm).
  - `yudao-framework/yudao-spring-boot-starter-env/` — `EnvEnvironmentPostProcessor`, `EnvWebFilter`, `EnvLoadBalancerClient`, `EnvRequestInterceptor`: gắn tag cho instance và request để định tuyến về đúng máy dev. Đây là lời giải cho bài toán "dev dễ chuyển môi trường" ở mức microservice — đọc code để nắm cách chọn instance theo tag.

**Xong khi.** Sửa một khoá trên nguồn cấu hình → service nhận giá trị mới trong vài giây, không restart; dev chạy một service ở máy mình mà gọi được các service khác trên môi trường dev qua gateway.

**Đối chiếu DAS / .NET.** Gateway nginx `apidev.idasonline.com`; `GlobalAPIConfig` trỏ URL từng service; Etcd riêng từng service ghi đè cấu hình chung.

---

## Bước 10 — Gọi đồng bộ giữa service & khả năng chịu lỗi

**Mục tiêu.** Service gọi nhau gọn, có kiểu; một service chậm / chết không kéo sập service khác.

**Tính năng**

- [ ] HTTP client khai báo bằng interface cho từng service; tự gắn token + correlation id + ngôn ngữ.
- [ ] Timeout cho **mọi** lời gọi; retry có backoff cho lỗi tạm thời; circuit breaker; bulkhead; fallback.
- [ ] Xác thực service-to-service (client credentials) và chuyển tiếp token người dùng.
- [ ] Chuẩn hoá lỗi từ service khác (`ProblemDetail` → exception nghiệp vụ).

**Kỹ thuật & tên gọi lý thuyết**

- **Remote Procedure Invocation** (MSP).
- Nhóm **stability patterns** của *Release It!* (Nygard): **Circuit Breaker** (Fowler có bài bliki), **Bulkhead**, **Timeout**, **Fail Fast**.
- **Retry with Exponential Backoff and Jitter** (AWS Architecture Blog).
- **Graceful Degradation / Fallback**.
- **Idempotency** — gọi lại an toàn.
- **OAuth 2.0 Client Credentials**; **Token Exchange** (RFC 8693).
- **Proxy** (GoF) — HTTP Interface sinh proxy từ interface.

**Công nghệ chọn.** Spring HTTP Interface (`@HttpExchange`) + `RestClient` + HTTP Service Client registry (Spring Framework 7 / Boot 4, `spring-boot-starter-restclient`); Resilience4j; Spring Security OAuth2 Client.

**Nên tìm hiểu thêm**

| Phương án | Hơn khi nào |
|---|---|
| gRPC (dự án Spring gRPC) | Gọi nội bộ tần suất cao, hợp đồng protobuf chặt, streaming hai chiều |
| Service mesh (Istio / Linkerd) | mTLS, retry, timeout, circuit breaking ở tầng hạ tầng thay vì trong code |
| Spring Cloud OpenFeign | Gặp nhiều trong repo cũ (yudao `-rpc`, RuoYi-Cloud); đã ở chế độ bảo trì — dự án mới dùng HTTP Interface |

**Repo tham khảo — tập trung vào**

- `resilience4j/resilience4j-spring-boot3-demo` — cấu hình circuit breaker / retry / bulkhead / time limiter bằng YAML + endpoint Actuator xem trạng thái (cập nhật lần cuối 01/2025 — đọc cấu hình, đối chiếu phiên bản hiện tại).
- `spring-projects/spring-security-samples` — `servlet/spring-boot/java/oauth2/restclient/` (RestClient tự gắn token OAuth2), `oauth2/resource-server/restclient` (resource server gọi tiếp service khác).
- `spring-projects/spring-boot` — docs `reference/pages/io/rest-client.adoc` (RestClient, HTTP Service Client).
- `YunaiV/yudao-cloud` — `yudao-spring-boot-starter-rpc`: cách truyền ngữ cảnh (tenant, người dùng) qua lời gọi giữa service. Lấy ý tưởng, không cần dùng Feign.

**Xong khi.** Tắt service B → service A trả lỗi có kiểm soát trong thời gian timeout, circuit mở; bật lại B → tự phục hồi; không lời gọi nào thiếu timeout (kiểm bằng test kiến trúc).

**Đối chiếu DAS / .NET.** DAS gọi service khác bằng Flurl (có trong tham chiếu core). .NET: `IHttpClientFactory` + Refit + Polly.

---

## Bước 11 — Gọi bất đồng bộ & nhất quán dữ liệu

**Mục tiêu.** Event không mất, không xử lý trùng; nghiệp vụ trải nhiều service vẫn nhất quán (cuối cùng).

**Tính năng**

- [ ] Message broker + chuẩn message (envelope: id, loại, phiên bản, correlation id, tenant, thời điểm).
- [ ] Outbox: ghi DB + phát event trong cùng transaction — không mất, không phát khi rollback.
- [ ] Consumer idempotent (bảng inbox / khoá theo message id); DLQ + công cụ phát lại.
- [ ] Saga cho nghiệp vụ trải nhiều service (vd đơn hàng → thanh toán → ghi danh khoá học) có bước bù trừ.
- [ ] Quản lý phiên bản schema event.

**Kỹ thuật & tên gọi lý thuyết**

- **Messaging** (MSP); **Publish–Subscribe Channel**, **Dead Letter Channel**, **Idempotent Receiver**, **Correlation Identifier** (EIP).
- **Transactional Outbox**, **Polling Publisher**, **Transaction Log Tailing** (MSP).
- **Saga** (Garcia-Molina & Salem, 1987) — **Orchestration** vs **Choreography**; **Compensating Transaction**.
- **Eventual Consistency**; **At-least-once delivery**.
- **Event Notification** vs **Event-Carried State Transfer** vs **Event Sourcing** (Fowler, bài "What do you mean by Event-Driven?").
- **CQRS**.

**Công nghệ chọn.** RabbitMQ (DAS đang dùng) + Spring AMQP; outbox bằng Spring Modulith Event Publication Registry + event externalization (`@Externalized`).

**Nên tìm hiểu thêm**

| Phương án | Hơn khi nào |
|---|---|
| Kafka (Spring Kafka) | Event streaming, lưu lâu, phát lại, nhiều consumer đọc độc lập — hơn RabbitMQ khi cần replay / phân tích luồng sự kiện |
| Debezium (CDC) | Outbox kiểu Transaction Log Tailing — đọc log DB, không cần polling |
| Temporal | Saga / quy trình dài (ngày, tuần) có retry + trạng thái bền ("durable execution"), thay vì tự viết state machine |
| Eventuate Tram | Thư viện outbox + saga của Chris Richardson (dùng trong FTGO) |
| Axon Framework | Khi chọn CQRS + Event Sourcing toàn phần |
| Flowable (BPMN) | Quy trình duyệt có người tham gia, vẽ được (yudao `bpm` dùng). Camunda 7 bản cộng đồng đã hết vòng đời, Camunda 8 có điều kiện license riêng — kiểm kỹ trước khi chọn |

**Repo tham khảo — tập trung vào**

- `spring-projects/spring-modulith` — `spring-modulith-examples/spring-modulith-example-outbox`, `spring-modulith-example-kafka`; `spring-modulith-events/spring-modulith-events-amqp` (đẩy event ra RabbitMQ).
- `microservices-patterns/ftgo-application` — `ftgo-order-service/.../sagas/createorder/CreateOrderSaga.java` + `CreateOrderSagaState.java` (saga orchestration: các bước + bù trừ) và `CreateOrderSagaTest.java` (cách test saga).
- `eventuate-tram/eventuate-tram-examples-customers-and-orders` — saga choreography + outbox, chạy được bằng docker-compose.
- `temporalio/samples-java` — `core/.../samples/hello/HelloSaga.java` (saga tối giản), `core/.../samples/bookingsaga/` (đặt chỗ nhiều bước có bù trừ).
- `YunaiV/yudao-cloud` — `yudao-spring-boot-starter-mq/.../mq/rabbitmq` + `mq/redis`: lớp bọc message đơn giản.

**Xong khi.** Tắt broker giữa chừng → không mất event (outbox phát lại); gửi trùng message → chỉ xử lý một lần; saga lỗi ở bước 3 → bước 1–2 được bù trừ; message lỗi vào DLQ và phát lại được.

**Đối chiếu DAS / .NET.** EasyNetQ + RabbitMQ (chuông thông báo, sinh file chứng chỉ). .NET: MassTransit / NServiceBus (có outbox + saga sẵn).

---

## Bước 12 — Quan sát phân tán & vận hành theo SLO

**Mục tiêu.** Nhìn thấy một request đi qua mọi service; biết hệ thống đạt cam kết chất lượng hay không.

**Tính năng**

- [ ] Trace xuyên service: gateway → A → B → broker → C.
- [ ] Log tập trung, tìm theo trace id.
- [ ] Dashboard + cảnh báo theo golden signals.
- [ ] SLO cho các API quan trọng + error budget.

**Kỹ thuật & tên gọi lý thuyết**

- **Distributed Tracing** (bài báo Google *Dapper*, 2010); **W3C Trace Context**.
- **Log Aggregation** (MSP).
- **SLI / SLO / Error Budget** (SRE); **Four Golden Signals**.

**Công nghệ chọn.** Micrometer Tracing / OpenTelemetry → OpenTelemetry Collector → Tempo hoặc Jaeger; Loki; Prometheus / Mimir; Grafana + Alertmanager.

**Nên tìm hiểu thêm**

| Phương án | Hơn khi nào |
|---|---|
| OpenTelemetry Collector (tail-based sampling) | Lưu lượng lớn — chỉ giữ trace lỗi / chậm |
| ELK / OpenSearch | Cần tìm kiếm full-text log mạnh |
| SigNoz | Một sản phẩm thay cả bộ Grafana |

**Repo tham khảo — tập trung vào**

- `spring-petclinic/spring-petclinic-microservices` — `docker/` + `docker-compose.yml` (tracing + Prometheus + Grafana), `spring-petclinic-admin-server` (Spring Boot Admin xem trạng thái các service).
- `grafana/docker-otel-lgtm` — README + `examples/java/`.

**Xong khi.** Một trace id cho thấy đủ các chặng qua gateway, 2 service, broker; có cảnh báo khi tỉ lệ lỗi vượt SLO.

---

## Bước 13 — Hợp đồng API, tương thích ngược & phát hành core

**Mục tiêu.** Đổi một service không làm vỡ service khác / app mobile; core nâng cấp có kiểm soát trên nhiều service.

**Tính năng**

- [ ] OpenAPI là hợp đồng; client sinh từ OpenAPI — **không chia sẻ jar DTO** giữa các service.
- [ ] Contract test giữa consumer – provider chạy trong CI.
- [ ] Quy tắc đổi API: chỉ thêm, không đổi / xoá trường; thay đổi phá vỡ → version mới + thời hạn bỏ bản cũ.
- [ ] Core phát hành theo semver, có changelog + hướng dẫn nâng cấp; bot tự mở merge request nâng phiên bản core ở các service.
- [ ] Chính sách hỗ trợ: tối đa N phiên bản core chạy song song.

**Kỹ thuật & tên gọi lý thuyết**

- **Consumer-Driven Contracts** (Ian Robinson, bài trên martinfowler.com).
- **Tolerant Reader** (Fowler).
- **Parallel Change / Expand–Contract** (Fowler bliki) — đổi theo 3 pha: mở rộng → chuyển → thu hẹp.
- **API-first**; **Semantic Versioning**; **Deprecation policy**.
- **Inner Source**; **Paved Road / Golden Path** (Netflix / Spotify — platform engineering).

**Công nghệ chọn.** springdoc-openapi + OpenAPI Generator; Spring Cloud Contract hoặc Pact; Renovate.

**Nên tìm hiểu thêm**

| Phương án | Hơn khi nào |
|---|---|
| Pact | Đa ngôn ngữ — FE Angular / app mobile cũng viết contract được |
| Spring Cloud Contract | Thuần JVM, provider viết contract, sinh stub cho consumer |
| AsyncAPI | Hợp đồng cho message / event (tương đương OpenAPI cho broker) |
| Backstage | Developer portal: danh mục service, chủ sở hữu, template tạo service mới |

**Repo tham khảo — tập trung vào**

- `spring-cloud-samples/spring-cloud-contract-samples` — cặp producer / consumer mẫu.
- `pact-foundation/pact-jvm` — README module JUnit 5 + Spring.
- `OpenAPITools/openapi-generator` — tài liệu generator `java` (thư viện `restclient`) và `typescript-angular` (sinh client cho FE).

**Xong khi.** Provider đổi tên một trường → CI của provider đỏ trước khi merge; nâng core trên 3 service bằng merge request tự động.

**Đối chiếu DAS / .NET.** Không đổi được URL action vì app mobile đã phát hành; `das.shared.common` chia sẻ model giữa các service nên đổi model là build / deploy kéo theo.

---

## Bước 14 — Triển khai & vận hành (đóng Level 2)

**Mục tiêu.** Deploy thường xuyên, không gián đoạn, rollback nhanh.

**Tính năng**

- [ ] Image container chuẩn, nhỏ, có SBOM.
- [ ] Probe liveness / readiness + graceful shutdown.
- [ ] Cấu hình theo môi trường dùng lại Bước 1.
- [ ] CI/CD tự động tới từng môi trường.
- [ ] Triển khai không gián đoạn (rolling / blue-green / canary); feature flag.
- [ ] Autoscale; tối ưu thời gian khởi động.

**Kỹ thuật & tên gọi lý thuyết**

- **Immutable Infrastructure**; **Service per Container** (MSP).
- **Blue-Green Deployment**, **Canary Release** (Fowler bliki).
- **Feature Toggles** (Pete Hodgson, bài trên martinfowler.com).
- **GitOps**; **Sidecar**.
- **Health Check API** (MSP).

**Công nghệ chọn.** Cloud Native Buildpacks (`spring-boot:build-image` / `bootBuildImage`), Helm hoặc Kustomize, Argo CD, virtual threads.

**Nên tìm hiểu thêm**

| Phương án | Hơn khi nào |
|---|---|
| Jib | Build image không cần Docker daemon, chia layer tối ưu |
| GraalVM Native Image | Khởi động mili-giây, ít RAM — đổi lại build lâu, hạn chế reflection |
| CRaC | Snapshot JVM đã khởi động, khôi phục rất nhanh |
| Project Leyden (AOT cache, JDK 24+) | Tăng tốc khởi động mà vẫn là JVM thường; Spring Boot hỗ trợ CDS / AOT cache |
| OpenFeature / Unleash | Feature flag tập trung, bật / tắt theo nhóm người dùng |

**Repo tham khảo — tập trung vào**

- `spring-petclinic/spring-petclinic-microservices` — `charts/` (Helm), `docker-compose.buildpacks.yml` (image build bằng Buildpacks).
- `YunaiV/yudao-cloud` — `yudao-gateway/.../filter/grey/` (định tuyến canary theo phiên bản).

**Xong khi.** Deploy phiên bản mới không rớt request; rollback một lệnh; canary 10% người dùng trước khi mở hết.

---

# PHẦN C — CÁC ĐIỂM CẦN LƯU Ý

## C1. Bài học từ core DAS hiện tại — áp ngay từ đầu

| Vấn đề ở DAS | Hệ quả đã gặp | Cách tránh ở core mới | Bước |
|---|---|---|---|
| Core đóng: DLL làm rối mã, không có source | Muốn biết hành vi phải decompile (skill `soi-core-das`) | Công khai source nội bộ; mỗi starter có doc + ví dụ | 0 |
| Id tự tăng của từng DB dùng làm tham chiếu chéo DB | Trùng EntityId: KetNoiThanhToan dùng chung nhiều DB đào tạo (mua khoá bỏ qua thanh toán); Files apidev (hồ sơ chuyên gia hiện CV người khác) | UUIDv7 / TSID ngay từ Bước 3 | 3, 8 |
| Ghi đè cấu hình theo tầng mà không ai thấy | Etcd riêng của DaoTaos `Enabled = false` vô hiệu cấu hình chung lọc theo đơn vị | Công cụ xem giá trị hiệu lực + nguồn từng khoá; test cấu hình | 1, 9 |
| Interface béo: `IRepository<T>` 41 tên hàm, họ `Default*` | Khó biết hàm nào làm gì, phải soi DLL | Base mỏng (ISP); hành vi đặc thù viết rõ ở service | 3 |
| Service Locator `EngineContext.Current.Resolve` (từ nopCommerce) | Phụ thuộc ẩn, dễ captive dependency | Chỉ constructor injection | 0 |
| Thư viện model dùng chung (`das.shared.common`) | Đổi model phải build / deploy nhiều service | Client sinh từ OpenAPI | 13 |
| Engine thừa của nopCommerce (Store, Customer, UrlRecord, Plugin) | Khái niệm thừa, khởi động nặng | Chỉ nạp starter service khai báo | 0 |
| Wizard cài đặt của nopCommerce: thiếu chuỗi kết nối thì app mở form rồi tự ghi cấu hình vào `App_Data` | Chuỗi kết nối nằm trong file riêng từng máy → phải mở `App_Data` mới biết service dùng DB nào (`DaoTao_Hieu` hay `DaoTao_Hieu_19102026`); mật khẩu chữ trơn; `/install` mở khi chưa cấu hình | Fail-fast + Dev Services; cài tại chỗ → công cụ cài đặt riêng | 1 |
| Core sinh 16 bảng hệ thống nopCommerce vào mọi DB service, kể cả `Log` | Bảng thừa / rỗng (`Store`, `Customer`, `UrlRecord`, `Setting`…); log kỹ thuật nằm chung DB nghiệp vụ | Mỗi starter chỉ mang bảng của nó, qua migration; log ra stdout → Loki | 3, 6 |
| Lưu dữ liệu dẫn xuất (tên) vào DB | Bản sao chết khi đổi tên ở nguồn | Chỉ lưu id; tên tra lúc chạy (quy tắc vàng 15 của das.iso.web) | 3 |
| Bản dịch / menu trong DB + cache | Sửa DB xong quên xoá cache (vd Nav @108) | Công cụ xoá cache + event tự xoá cache khi sửa qua API | 5 |
| URL endpoint app mobile đã phát hành | Không đổi tên được action | Versioning + Parallel Change từ đầu | 2, 13 |

## C2. Bẫy kỹ thuật Spring hay gặp

- **`@Transactional` gọi từ trong cùng class** (self-invocation) không đi qua proxy → không có transaction.
- **`@TransactionalEventListener(AFTER_COMMIT)`**: ghi DB trong listener sẽ không được commit nếu không dùng `Propagation.REQUIRES_NEW`; exception ném ra bị log rồi bỏ qua.
- **`spring.jpa.open-in-view` mặc định bật** → core tắt sẵn; gặp `LazyInitializationException` thì sửa bằng fetch join / `@EntityGraph` / DTO projection, không bật lại.
- **N+1 select** khi duyệt quan hệ lazy — bật log SQL / đếm câu lệnh trong test.
- **`ThreadLocal` / MDC / SecurityContext không tự sang thread khác** (`@Async`, executor) → `TaskDecorator` hoặc Micrometer Context Propagation.
- **Virtual threads + `synchronized`** bị ghim carrier thread trên JDK 21–23 (JEP 491 sửa từ JDK 24) → dùng JDK 25; pool kết nối DB vẫn là giới hạn thật dù có virtual threads.
- **Spring Boot 4**: tách module + đổi tên starter (`spring-boot-starter-webmvc`…), Jackson 3 (package `tools.jackson`), Hibernate 7 → đọc *Spring Boot 4.0 Migration Guide*. Phần lớn repo tham khảo còn ở Boot 3 → học ý tưởng, **đừng chép nguyên dependency**.
- **Khoá phân tán bằng Redis không an toàn tuyệt đối** (Kleppmann) → nghiệp vụ liên quan tiền dùng ràng buộc DB (unique / `@Version`) làm chốt cuối.
- **Cache dữ liệu đã lọc theo quyền bằng khoá chung** → lộ dữ liệu giữa người dùng; khoá cache phải chứa phạm vi quyền hoặc không cache.
- **`@ConfigurationProperties` không có `@Validated`** → sai cấu hình chỉ lộ lúc dùng.
- **Để thư viện tự tạo bảng ở production** (`*.initialize-schema=always`, `ddl-auto=update`): không có version, không review được, nhiều instance khởi động cùng lúc đua nhau tạo → production tắt, dùng migration.
- **Script migration trong jar core trùng số version với script của service** (Flyway đánh số tuyến tính) → chốt quy ước ngay từ bước 3.
- **Thứ tự ưu tiên nguồn cấu hình** (import, profile, biến môi trường) dễ nhầm → viết test cho các tình huống ghi đè quan trọng.

## C3. Kiến trúc & cách tổ chức

- **Monolith First** — làm xong Level 1 (có ranh giới module được kiểm) rồi mới tách; tách khi có lý do thật.
- **Core không chứa nghiệp vụ.** Chỉ đưa vào core khi ít nhất 2–3 service cần (**Rule of Three** — Don Roberts, trích trong *Refactoring* của Fowler).
- Mỗi lựa chọn công nghệ ghi **ADR**: bối cảnh, phương án đã cân nhắc, lý do chọn, điều kiện xem lại.
- Ranh giới module trước, tách service sau; đừng tách theo tầng kỹ thuật (service "DB", service "validate").
- Nâng Spring Boot theo nhịp 6 tháng / bản minor (tháng 5, tháng 11) — mỗi bản minor chỉ được hỗ trợ miễn phí trong thời gian giới hạn; core lệch quá xa thì nâng cấp rất đau.

## C4. License & hệ sinh thái

- **Redis** đổi license năm 2024 (RSAL / SSPL; Redis 8 thêm lựa chọn AGPL) → cân nhắc **Valkey** (fork BSD).
- **HashiCorp** (Consul, Vault, Terraform) chuyển sang BSL năm 2023 → **OpenBao** (fork Vault), **OpenTofu** (fork Terraform).
- **jOOQ** bản mã nguồn mở không hỗ trợ SQL Server.
- **iText** (PDF) là AGPL — sản phẩm đóng mã cần bản thương mại → dùng **OpenPDF** hoặc **Apache PDFBox**.
- **Camunda**: bản 7 cộng đồng đã hết vòng đời; bản 8 có điều kiện license riêng.
- Repo Trung Quốc (RuoYi, yudao, mall, JeecgBoot): tài liệu chủ yếu tiếng Trung, gắn Nacos + MyBatis-Plus + Spring Cloud Alibaba → học cách tổ chức tính năng, không chép nguyên stack; kiểm license từng repo trước khi chép code.

## C5. Tài liệu nên đọc song song

| Tài liệu | Dùng cho bước |
|---|---|
| Spring Boot reference — *Creating Your Own Auto-configuration*, *Externalized Configuration* | 0, 1 |
| *High-Performance Java Persistence* — Vlad Mihalcea | 3 |
| Spring Security reference — *Servlet Applications → OAuth2 Resource Server* | 4 |
| Spring Modulith reference | 5, 7, 11 |
| *Building Evolutionary Architectures* — Ford, Parsons, Kua | 7 |
| *Monolith to Microservices*, *Building Microservices* (2nd ed.) — Sam Newman | 8 |
| *Microservices Patterns* + microservices.io — Chris Richardson | 8–14 |
| *Release It!* (2nd ed.) — Michael Nygard | 10 |
| *Enterprise Integration Patterns* — Hohpe & Woolf | 11 |
| *Designing Data-Intensive Applications* — Martin Kleppmann | 5, 11 |
| *Site Reliability Engineering* — Google (đọc miễn phí tại sre.google) | 6, 12 |
