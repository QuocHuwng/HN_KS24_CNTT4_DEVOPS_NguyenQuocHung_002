# Bài làm DevOps – ShopLite

Họ tên: Nguyễn Quốc Hưng
Mã sinh viên:
Lớp: HN_KS24_CNTT4
Repository: https://github.com/QuocHuwng/HN_KS24_CNTT4_DEVOPS_NguyenQuocHung_002

## Pha 1 (không dùng AI) – tự đánh dấu phần đã push trước mốc 1

- [x] 4.1.1 Git  - [x] 4.1.2 Nginx  - [x] 4.1.3 PostgreSQL
- [ ] 4.2.1 Dockerfile  - [ ] 4.2.2 docker-compose  - [ ] 4.2.3 CI

## Pha 2 (được dùng AI)

### Báo cáo sự cố hệ thống junior/

| # | Hiện tượng (lỗi gì, xem ở đâu) | Nguyên nhân | Cách sửa | Kiểm chứng bằng lệnh nào |
|---|---|---|---|---|
| 1 | `docker compose up --build` trong `junior/` thiếu file build cho `app` (`../app`) | Chưa có `app/Dockerfile` | Tạo `app/Dockerfile` multi-stage (JDK 17 build `bootJar`, runtime `alpine:3.20` + `jlink` JRE 17 ~204MB, user `shop`, hỗ trợ `ARG APP_VERSION`) | `docker build -t shoplite app && docker images shoplite` |
| 2 | `docker compose config` cảnh báo `POSTGRES_PASSWORD` và `DB_PASSWORD` không được đặt, giá trị rỗng `""` | Thiếu `junior/.env`, đồng thời `db` dùng `${POSTGRES_PASSWORD}` còn `app` dùng `${DB_PASSWORD}` | Đổi `db` sang `POSTGRES_PASSWORD: ${DB_PASSWORD}` và tạo `junior/.env` cục bộ (bỏ qua bởi `.gitignore`) | `cd junior && docker compose config` |
| 3 | `app` không kết nối được PostgreSQL (`DB_HOST: postgres`) | Tên service database trong `junior/docker-compose.yml` là `db`, không phải `postgres` | Sửa `DB_HOST: db` trong `junior/docker-compose.yml` | `docker compose logs app` thấy kết nối PostgreSQL thành công |
| 4 | Trên volume trống, `app` có thể khởi động trước khi `db` sẵn sàng nhận kết nối | `app` chỉ dùng `depends_on: - db`, thiếu `healthcheck` cho `db` và `app` | Thêm `healthcheck` cho `db` (`pg_isready`) và `app` (`/actuator/health`), dùng `depends_on` với `condition: service_healthy`, thêm `restart: unless-stopped` và `mem_limit: 512m` | `docker compose down -v && docker compose up -d --build && docker compose ps` (`db` và `app` đều `healthy`) |
| 5 | Nginx `proxy` lỗi cú pháp `"server" directive is not allowed here` khi khởi động | Mount `./nginx/default.conf` đè lên `/etc/nginx/nginx.conf` thay vì `/etc/nginx/conf.d/default.conf` | Sửa volume mount thành `./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro` và thêm `depends_on: app: condition: service_healthy` | `docker compose ps` (`proxy` chạy ổn định trên cổng `8080:80`) |
| 6 | Nginx báo `host not found in upstream "shop-app:8080"` khi proxy request | `junior/nginx/default.conf` dùng `http://shop-app:8080` trong khi tên service là `app` | Sửa `proxy_pass http://app:8080;` trong `junior/nginx/default.conf` | `curl -i http://localhost:8080/api/products` trả `200`, `curl -s http://localhost:8080/actuator/health` trả `UP` và `db` `UP` |

### Pipeline phát hành (release.yml): lỗi đã sửa

1. Trigger sửa từ `push.branches: ['release-*']` thành `push.tags: ['release-*']`.
2. Đổi `java-version` từ `'11'` sang `'17'` (khớp `app/build.gradle`) và bật `cache: gradle`.
3. Chạy `./gradlew test --no-daemon` với `working-directory: ./app` trước khi build/push image (sai thư mục cũ ở gốc không có `gradlew`).
4. Thêm `permissions: contents: read, packages: write` để workflow có quyền đẩy image lên `ghcr.io`.
5. Chuyển `github.repository_owner` sang chữ thường (`${OWNER,,}`) trước khi gắn tag GHCR (Docker không cho phép chữ hoa `QuocHuwng` trong tên repository image).
6. Sửa Docker build `context: ./app`, `file: ./app/Dockerfile`, truyền `build-args: APP_VERSION=${{ github.ref_name }}` để `/api/version` trả đúng tên tag, và gắn thêm tag `:latest`.

### Nhật ký dùng AI

| # | Bạn hỏi AI điều gì | AI gợi ý gì | Bạn giữ / sửa / bỏ, vì sao |
|---|---|---|---|
| 1 | Cách kết nối AI trực tiếp vào Codespace đang chạy | Cài `gh` trên Windows, `gh auth login -s codespace`, cài `openssh-server` trong Codespace để thao tác qua `gh codespace ssh` | Giữ nguyên và thực hiện vì cho phép kiểm tra, sửa file và chạy Docker trực tiếp trong Codespace |
| 2 | Cách tối ưu `app/Dockerfile` dưới 300 MB dùng JRE 17 và user `shop` | Gợi ý multi-stage với `eclipse-temurin:17-jre-alpine` (~365MB giải nén), sau đó đổi sang `alpine:3.20` + `jlink` JRE 17 (~204MB) | Giữ phương án `jlink` + `alpine:3.20` vì dung lượng giải nén 204MB đạt yêu cầu < 300 MB và có sẵn `wget` cho healthcheck |
| 3 | Phân tích và sửa lỗi hệ thống `junior/` | Chỉ ra các lỗi `DB_HOST`, biến `POSTGRES_PASSWORD`/`DB_PASSWORD`, mount `/etc/nginx/conf.d/default.conf`, `proxy_pass http://app:8080`, `healthcheck` + `service_healthy`, `mem_limit: 512m` | Giữ và kiểm chứng trực tiếp bằng `docker compose down -v && docker compose up -d --build` |
| 4 | Sửa `.github/workflows/release.yml` để build/push GHCR theo tag `release-*` | Sửa trigger `tags`, JDK 17, `working-directory: ./app`, `permissions`, lowercase owner, `APP_VERSION=${{ github.ref_name }}` và tag `:latest` | Giữ toàn bộ vì khớp yêu cầu 4.3.2 và 4.3.4; kiểm chứng `./gradlew test` xanh trước khi đẩy tag |