# Demo Spring MVC và Spring WebFlux

Dự án gồm hai ứng dụng Spring Boot nhỏ để minh họa xử lý blocking và reactive:

| Ứng dụng | Công nghệ | Cổng |
|---|---|---:|
| `demospringboot` | Spring MVC, JPA | `8081` |
| `demowebflux` | Spring WebFlux, R2DBC | `8080` |

Cả hai dùng H2 trong bộ nhớ và dữ liệu mẫu riêng. Yêu cầu Java 17 trở lên; mỗi ứng dụng có Maven Wrapper.

## Chạy ứng dụng

Mở hai terminal tại thư mục dự án.

**Terminal 1 — MVC**

```powershell
cd .\demospringboot
.\mvnw.cmd spring-boot:run
```

**Terminal 2 — WebFlux**

```powershell
cd .\demowebflux
.\mvnw.cmd spring-boot:run
```

## API demo

| Ứng dụng | Endpoint | Mô tả |
|---|---|---|
| MVC | `GET /api/demo/blocking` | Chờ khoảng 5 giây bằng `Thread.sleep`, rồi trả danh sách sản phẩm |
| MVC | `GET /api/demo/aggregate` | Tổng hợp dữ liệu tuần tự |
| WebFlux | `GET /api/demo/non-blocking` | Chờ reactive rồi trả danh sách qua R2DBC |
| WebFlux | `GET /api/demo/aggregate` | Ghép các tác vụ bằng `Mono.zip` |
| WebFlux | `GET /api/demo/stream` | Stream sản phẩm bằng SSE |

Ví dụ gọi API:

```powershell
curl.exe http://localhost:8081/api/demo/blocking
curl.exe http://localhost:8080/api/demo/non-blocking
curl.exe http://localhost:8080/api/demo/aggregate
curl.exe -N http://localhost:8080/api/demo/stream
```

Dùng `-N` để `curl` hiển thị SSE ngay khi nhận được.

## Tạo tải thử

### Postman

Import collection [WebFlux Load Test](./postman/WebFlux%20Load%20Test.postman_collection.json). Chọn folder **MVC - Blocking** hoặc **WebFlux - Non-blocking** để chạy Performance. Giữ cùng load profile và chỉ chạy một folder mỗi lần.

### k6

[benchmark.js](./benchmark.js) nhắm mục tiêu 300 iteration trong khoảng 1 giây; đây là virtual users của k6, không phải 300 OS thread. Các request có thể tiếp tục chạy sau giây đầu vì endpoint chờ khoảng 5 giây.

```powershell
# MVC
k6 run .\benchmark.js

# WebFlux
k6 run -e TARGET_URL=http://localhost:8080/api/demo/non-blocking .\benchmark.js
```

Kiểm tra lỗi và `dropped_iterations`. Chạy MVC và WebFlux lần lượt trong cùng điều kiện.

## Xem biểu đồ thread

Khởi động cả hai ứng dụng, sau đó tại thư mục gốc chạy:

```powershell
python -m http.server 5500
```

Mở [http://localhost:5500/thread-metrics.html](http://localhost:5500/thread-metrics.html). Dashboard hiển thị:

- `jvm.threads.live` của WebFlux: tổng thread đang sống trong JVM.
- `tomcat.threads.busy` của MVC: worker thread Tomcat đang bận.

Nút **Dừng biểu đồ / Tiếp tục biểu đồ** chỉ dừng hoặc tiếp tục lấy mẫu; nó không dừng ứng dụng hay bài load test. Trình duyệt cần Internet để tải Chart.js từ CDN.

## Kiểm thử

```powershell
cd .\demospringboot
.\mvnw.cmd test

cd ..\demowebflux
.\mvnw.cmd test
```

## Lưu ý

Các khoảng chờ trong demo được thêm để minh họa, không phải phép đo database thực tế. `jvm.threads.live` gồm cả thread rảnh và thread nền; không dùng riêng chỉ số này để suy ra số request đang xử lý. Xem thêm [TOM_TAT_VA_HUONG_DAN.md](./TOM_TAT_VA_HUONG_DAN.md) để đọc mã nguồn và hiểu các bước demo.
