# Bài 1 (SS13): Khắc phục lỗi Scrape Metrics

## 1. Giải thích nguyên nhân lỗi `State: DOWN` / `Error: connection refused`

Trong cấu hình ban đầu:
```yaml
scrape_configs:
  - job_name: 'backend'
    static_configs:
      - targets: ['localhost:8080']
```

* **Nếu Prometheus chạy bằng Docker (Container) còn Backend chạy trực tiếp trên máy chủ thật (Host), chữ `localhost` trỏ đi đâu?**
  - Mỗi Docker container có một không gian mạng (Network Namespace) độc lập. Do đó, `localhost` (`127.0.0.1`) bên trong container Prometheus **chỉ trỏ về chính container Prometheus đó**, hoàn toàn không trỏ về máy Host.
  - Bên trong container Prometheus chỉ có Prometheus chạy ở cổng `9090`, không có Backend nào chạy ở cổng `8080`, nên khi scrape tới `localhost:8080` hệ thống báo `State: DOWN` và `Error: connection refused`.

---

## 2. File cấu hình `prometheus.yml` đã sửa

Xem tệp cấu hình đầy đủ tại: [`prometheus.yml`](./prometheus.yml)

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: 'backend'
    # Chỉ định đường dẫn metrics của Spring Boot Actuator
    metrics_path: '/actuator/prometheus'
    static_configs:
      # Trỏ ra máy Host thay vì 'localhost' bên trong container
      - targets: ['host.docker.internal:8080']
```

> **Lưu ý khi chạy Prometheus Docker trên Linux Host:** Để `host.docker.internal` phân giải được về IP máy Host trên Linux, bổ sung cờ `--add-host=host.docker.internal:host-gateway` khi `docker run` (hoặc `extra_hosts: ["host.docker.internal:host-gateway"]` trong `docker-compose.yml`), hoặc dùng trực tiếp IP Docker bridge (`172.17.0.1:8080`) / IP VPS thật (`<IP_VPS>:8080`).

---

## 3. Trả lời câu hỏi bẫy: Endpoint mặc định của Spring Boot & chỉ thị `metrics_path`

* **Endpoint mặc định của Prometheus:** `/metrics`.
* **Đối với Spring Boot Actuator + Micrometer Prometheus:** Endpoint chứa metrics chuẩn Prometheus là **`/actuator/prometheus`**.
* **Có cần thêm `metrics_path` không?**
  - **CÓ (BẮT BUỘC).** Nếu không khai báo `metrics_path: '/actuator/prometheus'`, Prometheus sẽ tự động gọi vào `/metrics`, khiến Spring Boot trả về lỗi `404 Not Found` và target vẫn bị đánh dấu `DOWN`.
