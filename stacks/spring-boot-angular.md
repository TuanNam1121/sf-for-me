# Stack profile — Spring Boot + Angular

> Bản đầu tiên: structure khởi điểm, sẽ chốt dần qua sử dụng thật.
> Database không gắn cứng vào profile; hỏi chủ dự án ở phỏng vấn khởi động.

## Cấu trúc thư mục

```text
backend/   Spring Boot (Java)
  src/main/java/<package>/
    controller/  service/ (interface) + service/impl/  repository/
    entity/<domain>/  dto/<domain>/ + dto/common/  mapper/  config/
    exception/business/ + exception/common/ + GlobalExceptionHandler.java
  src/test/java/<package>/
frontend/  Angular + TypeScript
  src/app/
    pages/  components/  layouts/  services/  models/  styles/
docker-compose.yml
```

## Mặc định công nghệ

Bootstrap chỉ hỏi khi chủ dự án muốn khác mặc định:

- Backend: Java 21, Spring Boot 3.x, Maven, Lombok giảm boilerplate (getter/setter/constructor). Database quan hệ dùng
  Spring Data JPA + Flyway migration; MongoDB dùng Spring Data MongoDB.
  MapStruct (`@Mapper(componentModel = "spring")`) cho chuyển đổi DTO ↔ Entity, không viết mapper tay. JWT dùng Nimbus JOSE + JWT (`com.nimbusds:nimbus-jose-jwt`), không dùng thư viện JWT khác. Test: JUnit 5 + Mockito.
- Frontend: Angular bản mới nhất ổn định + TypeScript, Tailwind CSS,
  gọi API qua lớp `services/` riêng. Test: test mặc định của Angular.
- Có thư viện hỗ trợ tốt thì import về dùng, không tự code lại.

## Quy ước

- Service tách interface + implementation: `service/` chứa interface, `service/impl/` chứa impl; inject qua interface, không inject thẳng impl.
- Package gom theo domain: `entity/<domain>/`, `dto/<domain>/`, phần dùng chung ở `dto/common/`; không để class phẳng trong `entity/`/`dto/`.
- DTO dùng `class` + Lombok, không dùng Java `record` cho DTO.
- Exception tách `exception/business/` (lỗi nghiệp vụ) và `exception/common/` (lỗi dùng chung), xử lý tập trung ở `GlobalExceptionHandler.java`.
- Dependency dùng chung (ví dụ `PasswordEncoder`) khai báo `@Bean` trong `config/` và inject qua DI; không `new` trực tiếp trong `*ServiceImpl`.
- Đặt tên theo chuẩn của từng ngôn ngữ/framework; một file một trách nhiệm.
- API tổ chức theo resource; lỗi trả về một format thống nhất
  (mã lỗi, thông điệp, chi tiết nếu có), xử lý tập trung một chỗ.
- Mọi thành phần tương tác của từng module (thanh search, bộ lọc, nút thao tác CRUD, bảng, phân trang) nằm hoàn toàn trong vùng content chính, không đặt lên header/sidebar/footer; shell chỉ làm điều hướng dùng chung.
- Giao diện bám `style.md` của dự án; layout sidebar/header/footer
  là component dùng chung, không lặp lại ở từng trang.
- Secrets chỉ trong `.env`, mẫu ở `.env.example`.

## Chạy local

Backend: `./mvnw spring-boot:run` (hoặc Gradle tương đương). Frontend: `npm install && npm start`. Database chạy bằng Docker Compose nếu đã thống nhất ở phỏng vấn.

## Build / test

Backend: `./mvnw test`. Frontend: `npm run build` và test của project nếu có.
