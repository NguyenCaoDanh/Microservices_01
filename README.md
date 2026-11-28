# Microservices Project

Dự án mẫu quản lý tài khoản và hồ sơ người dùng, xây dựng bằng Spring Boot và Spring Cloud. Các dịch vụ đăng ký qua Eureka, lấy cấu hình từ Config Server và nhận request qua API Gateway.

## Kiến trúc

```text
Client
  |
  v
API Gateway :8080 ---- Eureka Server :8761
  |                         ^
  +-- /api/account/** ------+--> authservice :8081 --> MySQL service1
  |                                  |
  +-- /api/users/** -----------------+--> userservice :8082 --> MySQL service2

Config Server :8888 --> local-config/*.properties
```

| Thành phần | Port | Vai trò |
| --- | ---: | --- |
| `config-server` | 8888 | Cung cấp cấu hình trong `local-config/` theo tên ứng dụng. |
| `eureka-server` | 8761 | Service registry; các service đăng ký và tra cứu nhau qua Eureka. |
| `api-gateway` | 8080 | Cổng vào hệ thống, định tuyến request tới auth và user service. |
| `authservice` | 8081 | Đăng ký, đăng nhập, phát hành JWT và thao tác tài khoản. |
| `userservice` | 8082 | Tạo, cập nhật và truy vấn hồ sơ người dùng. |

Gateway định tuyến `/api/account/**` đến `AUTHSERVICE` và `/api/users/**` đến `USERSERVICE`. `authservice` gọi `userservice` để tạo/cập nhật hồ sơ. `service1` lưu tài khoản; `service2` lưu hồ sơ. `account_id` liên kết logic giữa hai DB, không phải foreign key xuyên database.

## Yêu cầu

- JDK 17.
- Maven 3.8+.
- MySQL 8.x, tạo hai database `service1` và `service2`.
- Truy cập được dependency Spring Boot 3.2.5 và Spring Cloud 2023.0.1 khi Maven build lần đầu.

## Cấu hình trước khi chạy

### Config Server

Config Server hiện trỏ thư mục cấu hình native bằng đường dẫn Windows tuyệt đối trong `config-server/src/main/resources/application.properties`:

```properties
spring.cloud.config.server.native.search-locations=file:///D:/Wisdom/Microservices_01/Microservices_01/local-config
```

Đổi giá trị này thành `file:///` URL tuyệt đối tới thư mục `local-config` trên máy của bạn. Ví dụ Linux/macOS: `file:///home/user/projects/Microservices_01/local-config`.

### MySQL

Import schema/dữ liệu mẫu từ thư mục gốc:

```bash
mysql -u root -p -e "CREATE DATABASE service1 CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci; CREATE DATABASE service2 CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;"
mysql -u root -p service1 < db_service1.sql
mysql -u root -p service2 < db_service2.sql
```

Các file SQL có lệnh `DROP TABLE IF EXISTS` và tạo dữ liệu mẫu. Nếu không muốn xóa bảng hiện có, hãy sao lưu và xem lại SQL trước khi import. Tài khoản kết nối mẫu trong `local-config/authservice.properties` và `local-config/userservice.properties` là `root` / `Admin@123`; cập nhật `spring.datasource.username` và `spring.datasource.password` cho môi trường của bạn. Không dùng thông tin mẫu trong môi trường thật. Hibernate được đặt `ddl-auto=update`.

### OAuth2 Google (tùy chọn)

OAuth2 client nằm trong `local-config/authservice.properties`, với callback `http://localhost:8080/login/oauth2/code/google`. Thay client ID/secret bằng credential của bạn và đăng ký callback này trong Google OAuth client. Không commit secret vào Git; dùng biến môi trường hoặc secret store khi triển khai. Cấu hình Google trong `userservice.properties` hiện là placeholder `xxx`.

## Khởi chạy local

Mở 5 terminal tại thư mục gốc và chạy theo thứ tự để các dependency nền sẵn sàng trước:

```bash
cd eureka-server
mvn spring-boot:run
```

```bash
cd config-server
mvn spring-boot:run
```

```bash
cd authservice
mvn spring-boot:run
```

```bash
cd userservice
mvn spring-boot:run
```

```bash
cd api-gateway
mvn spring-boot:run
```

Trên Windows PowerShell, có thể gọi `mvn.cmd spring-boot:run`. Chờ từng ứng dụng khởi động xong trước khi chạy service tiếp theo. Eureka dashboard: http://localhost:8761. Gateway: http://localhost:8080. Có thể build từng module bằng `mvn clean package` rồi chạy JAR trong `target/`.

## API chính

Gửi request qua Gateway (`http://localhost:8080`):

| Method | Đường dẫn | Mô tả |
| --- | --- | --- |
| `POST` | `/api/account/register` | Đăng ký account. Body theo entity `Account`, ví dụ `{"username":"alice","email":"alice@example.com","password":"..."}`. |
| `POST` | `/api/account/login` | Đăng nhập với `{"username":"alice","password":"..."}`; thành công trả JWT. |
| `POST` | `/api/account/create-user` | Tạo hồ sơ cho account đang đăng nhập; body có `fullName`. |
| `PUT` | `/api/account/update-profile` | Cập nhật hồ sơ của account đang đăng nhập; body có `fullName`. |
| `GET` | `/api/users` | Lấy danh sách hồ sơ. |
| `GET` | `/api/users/{id}` | Lấy hồ sơ theo `user_id`. |

Ví dụ đăng nhập:

```bash
curl -X POST http://localhost:8080/api/account/login \
  -H "Content-Type: application/json" \
  -d '{"username":"testuser","password":"<password>"}'
```

`db_service1.sql` chứa password hash BCrypt, không có password gốc để dùng trực tiếp. Hãy đăng ký account mới qua API hoặc tự tạo credential đã biết khi thử nghiệm. Một số endpoint hồ sơ được bảo vệ bởi Spring Security; lấy JWT từ login và gửi `Authorization: Bearer <token>` khi endpoint yêu cầu xác thực. Endpoint create/update của `authservice` gọi `userservice` qua OpenFeign.

## Cấu trúc thư mục

```text
api-gateway/       Gateway và route cấu hình từ Config Server
authservice/       Xác thực, tài khoản, JWT, OAuth2 và OpenFeign client
userservice/       Quản lý hồ sơ người dùng
config-server/     Spring Cloud Config Server (native profile)
eureka-server/     Eureka service registry
local-config/      Cấu hình external theo application name
db_service1.sql    Schema và dữ liệu mẫu cho database service1
db_service2.sql    Schema và dữ liệu mẫu cho database service2
```

## Gỡ lỗi nhanh

- **Config Server không đọc được cấu hình:** kiểm tra `search-locations`, tên file (`api-gateway.properties`, `authservice.properties`, `userservice.properties`) và truy cập `http://localhost:8888/authservice/default`.
- **Không đăng ký được Eureka:** kiểm tra Eureka chạy tại `http://localhost:8761` và `eureka.client.service-url.defaultZone`.
- **Lỗi kết nối MySQL:** xác nhận MySQL đang chạy, database đã tạo và thông tin đăng nhập trong `local-config` chính xác.
- **Gateway trả 503:** xác nhận service đích đã khởi động và xuất hiện trong Eureka; tên service trong route phải trùng service ID.
- **Google OAuth2 lỗi redirect:** xác nhận callback trong Google Console khớp `http://localhost:8080/login/oauth2/code/google`.

## Kiểm thử

Mỗi module có thể chạy test bằng lệnh sau trong thư mục module tương ứng:

```bash
mvn test
```

Một số kiểm thử tích hợp có thể cần cấu hình hạ tầng phù hợp.
