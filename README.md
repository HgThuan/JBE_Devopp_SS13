# Homework Session 13 - Monitoring với Prometheus, Spring Boot Actuator & Node Exporter

Kho lưu trữ bài tập thực hành **Session 13 - DevOps** (giám sát ứng dụng Spring Boot & hạ tầng Linux với Prometheus, Micrometer, Node Exporter và Docker Compose).

---

## Danh Mục Bài Tập

| Bài tập | Nội dung chính | Thư mục | Tệp nộp chính | Trạng thái |
| :--- | :--- | :--- | :--- | :---: |
| **Bài 1** | Khắc phục lỗi Scrape Metrics (`localhost` trong Docker & `metrics_path: /actuator/prometheus`) | [`ex_01/`](ex_01/) | [`prometheus.yml`](ex_01/prometheus.yml), [`README.md`](ex_01/README.md) | Hoàn thành |
| **Bài 2** | Bật Spring Boot Actuator + `micrometer-registry-prometheus` & đóng endpoint nhạy cảm | [`ex_02/`](ex_02/) | [`build.gradle`](ex_02/build.gradle), [`application.yml`](ex_02/src/main/resources/application.yml), [`README.md`](ex_02/README.md) | Hoàn thành |
| **Bài 3** | Triển khai Node Exporter (mount `/proc`, `/sys`, `/`) & bảo mật port `9100` | [`ex_03/`](ex_03/) | [`docker-compose.yml`](ex_03/docker-compose.yml), [`prometheus.yml`](ex_03/prometheus.yml), [`README.md`](ex_03/README.md) | Hoàn thành |
| **Bài 4** | Cụm Docker Compose (`ecommerce-api` + `prometheus`), bind mount & reload nóng `/-/reload` | [`ex_04/`](ex_04/) | [`docker-compose.yml`](ex_04/docker-compose.yml), [`prometheus.yml`](ex_04/prometheus.yml), [`README.md`](ex_04/README.md) | Hoàn thành |

---

## Tóm tắt trọng tâm từng bài

1. **Bài 1 ([`ex_01/`](ex_01/)):** Thay `localhost:8080` bằng `host.docker.internal:8080` (hoặc IP VPS/Docker bridge) và thêm `metrics_path: '/actuator/prometheus'`.
2. **Bài 2 ([`ex_02/`](ex_02/)):** Bổ sung `io.micrometer:micrometer-registry-prometheus` để sinh chuẩn plain-text thay vì JSON, và chỉ mở `health,info,prometheus` trong `application.yml`.
3. **Bài 3 ([`ex_03/`](ex_03/)):** Mount `/proc`, `/sys`, `/` (`:ro`) cho Node Exporter, scrape ở port mặc định `9100` qua mạng nội bộ / loopback thay vì public ra Internet.
4. **Bài 4 ([`ex_04/`](ex_04/)):** Dùng tên service `ecommerce-api:8080` trong Docker Compose network, mount `./prometheus.yml:/etc/prometheus/prometheus.yml:ro`, bật `--web.enable-lifecycle` và reload bằng `curl -X POST http://localhost:9090/-/reload`.
