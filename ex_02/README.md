# Bài 2 (SS13): Bật Radar cho Spring Boot (Actuator + Prometheus)

## 1. Cấu hình Dependencies trong `build.gradle`

Xem tệp đầy đủ tại: [`build.gradle`](./build.gradle)

```groovy
dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-web'
    // 1. Kích hoạt Spring Boot Actuator để thu thập health & metrics
    implementation 'org.springframework.boot:spring-boot-starter-actuator'
    // 2. Bắt buộc để xuất metrics ra định dạng text chuẩn cho Prometheus
    implementation 'io.micrometer:micrometer-registry-prometheus'
}
```

---

## 2. Cấu hình bảo mật Endpoint trong `application.yml`

Xem tệp đầy đủ tại: [`src/main/resources/application.yml`](./src/main/resources/application.yml)

```yaml
spring:
  application:
    name: ecommerce-api

server:
  port: 8080

management:
  endpoints:
    web:
      base-path: /actuator
      exposure:
        # Chỉ mở (whitelist) health, info, prometheus
        # Đóng hoàn toàn các endpoint nguy hiểm như shutdown, env, heapdump
        include: health,info,prometheus
        exclude: env,shutdown,heapdump,configprops
  endpoint:
    health:
      show-details: always
    shutdown:
      enabled: false
  metrics:
    tags:
      application: ${spring.application.name}
```

* **Lý do bảo mật:** Không bao giờ dùng `include: "*"` trên Production. Việc chỉ định rõ `include: health,info,prometheus` và `exclude: env,shutdown,heapdump,configprops` (cùng `shutdown.enabled: false`) ngăn chặn kẻ tấn công đọc biến môi trường/mật khẩu qua `/actuator/env` hoặc tắt ứng dụng qua `/actuator/shutdown`.

---

## 3. Trả lời câu hỏi bẫy: Dependency còn thiếu nếu chỉ dùng `spring-boot-starter-actuator`

* **Dependency còn thiếu:** **`io.micrometer:micrometer-registry-prometheus`**
* **Giải thích:**
  - Nếu chỉ cài `spring-boot-starter-actuator`, Spring Boot chỉ cung cấp các endpoint thông tin như `/actuator/metrics` dưới dạng **JSON** (dành cho người đọc hoặc công cụ khác), và endpoint `/actuator/prometheus` **sẽ không tồn tại (404 Not Found)**.
  - Prometheus không đọc được định dạng JSON của `/actuator/metrics`; nó yêu cầu định dạng **Plain-text Exposition Format** (`# HELP ... # TYPE ...`).
  - Khi thêm `io.micrometer:micrometer-registry-prometheus`, Micrometer tự động chuyển đổi toàn bộ chỉ số JVM (Heap Memory, GC, Threads), CPU, HTTP requests sang định dạng chuẩn Prometheus tại **`/actuator/prometheus`**.

---

## 4. Kiểm thử thực tế

```bash
./gradlew bootRun
# Hoặc chạy trong Docker:
curl -s http://localhost:8080/actuator/prometheus | head -n 15
# Các endpoint nguy hiểm phải trả về 404:
curl -I http://localhost:8080/actuator/env
curl -I -X POST http://localhost:8080/actuator/shutdown
```
