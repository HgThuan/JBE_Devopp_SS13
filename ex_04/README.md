# Bài 4 (SS13): Liên minh Docker Compose (Prometheus + App)

## 1. File `docker-compose.yml` và `prometheus.yml`

* Xem `docker-compose.yml` tại: [`docker-compose.yml`](./docker-compose.yml)
* Xem `prometheus.yml` tại: [`prometheus.yml`](./prometheus.yml)

```yaml
services:
  ecommerce-api:
    build: ../ex_02
    image: ecommerce-api:latest
    container_name: ecommerce-api
    restart: unless-stopped
    # Không lộ cổng 8080 ra Internet, chỉ giao tiếp qua mạng nội bộ Docker Compose
    expose:
      - "8080"

  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    restart: unless-stopped
    ports:
      - "9090:9090"
    volumes:
      # Bind mount file cấu hình từ máy Host vào container Prometheus
      - ./prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - prometheus_data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.path=/prometheus'
      # Kích hoạt lifecycle API để hỗ trợ reload cấu hình không gián đoạn qua /-/reload
      - '--web.enable-lifecycle'
    depends_on:
      - ecommerce-api

volumes:
  prometheus_data:
```

### Lệnh nạp `prometheus.yml` từ Host & khởi chạy cụm:
```bash
# Cách 1: Dùng Docker Compose (đã cấu hình bind mount trong volumes)
docker compose up -d --build

# Cách 2: Chạy lẻ bằng docker run với cờ -v (Bind Mount)
docker run -d --name prometheus \
  -p 9090:9090 \
  -v "$(pwd)/prometheus.yml:/etc/prometheus/prometheus.yml:ro" \
  prom/prometheus:latest \
  --config.file=/etc/prometheus/prometheus.yml \
  --web.enable-lifecycle
```

---

## 2. Trả lời câu hỏi bẫy: Sửa `prometheus.yml` trên Host thì Prometheus có tự nhận cấu hình mới không?

* **KHÔNG.** Prometheus đang chạy **không tự động nạp lại** file `prometheus.yml` khi file trên Host thay đổi.
* **Giải pháp nạp lại cấu hình không cần Restart (Zero-downtime):**
  1. Đảm bảo container Prometheus được khởi chạy với cờ **`--web.enable-lifecycle`**.
  2. Gọi HTTP `POST` tới endpoint **`/-/reload`** của Prometheus:
     ```bash
     curl -X POST http://localhost:9090/-/reload
     ```
     *(Hoặc gửi tín hiệu `SIGHUP` vào container: `docker kill -s SIGHUP prometheus`)*.
  - Prometheus sẽ kiểm tra cú pháp file cấu hình mới; nếu hợp lệ thì áp dụng ngay lập tức mà **không làm tắt container hay mất dữ liệu đang scrape**.
