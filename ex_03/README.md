# Bài 3 (SS13): Khám sức khỏe máy chủ với Node Exporter

## 1. File `docker-compose.yml` cho Node Exporter

Xem tệp đầy đủ tại: [`docker-compose.yml`](./docker-compose.yml)

```yaml
services:
  node_exporter:
    image: prom/node-exporter:latest
    container_name: node_exporter
    restart: unless-stopped
    command:
      - '--path.procfs=/host/proc'
      - '--path.rootfs=/rootfs'
      - '--path.sysfs=/host/sys'
      - '--collector.filesystem.mount-points-exclude=^/(sys|proc|dev|host|etc)($$|/)'
    volumes:
      - /proc:/host/proc:ro
      - /sys:/host/sys:ro
      - /:/rootfs:ro
    ports:
      - "127.0.0.1:9100:9100"
```

---

## 2. Các Volume đặc biệt của Linux cần Mount vào Node Exporter

Để Node Exporter thu thập đúng thông số phần cứng thật của máy chủ VPS thay vì thông số ảo bên trong container, bắt buộc phải mount 3 volume sau ở chế độ **chỉ đọc (`:ro`)**:

1. **`/proc:/host/proc:ro`** *(kèm cờ `--path.procfs=/host/proc`)*:
   - Cung cấp thông tin nhân Linux (Kernel), tải CPU (`loadavg`), bộ nhớ RAM/Swap (`meminfo`), lưu lượng mạng và thống kê tiến trình thực tế trên Host.
2. **`/sys:/host/sys:ro`** *(kèm cờ `--path.sysfs=/host/sys`)*:
   - Cung cấp thông tin phần cứng thiết bị hệ thống (I/O đĩa, card mạng, block devices, thông số sysfs) của Host.
3. **`/:/rootfs:ro`** *(kèm cờ `--path.rootfs=/rootfs`)*:
   - Cho phép Node Exporter đọc chính xác dung lượng ổ đĩa đã dùng / còn trống (`df`, inodes, filesystem mount points) của các phân vùng thực tế trên máy chủ Host.

---

## 3. Cấu hình `prometheus.yml` để scrape từ Node Exporter

Xem tệp đầy đủ tại: [`prometheus.yml`](./prometheus.yml)

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'node'
    static_configs:
      - targets: ['node_exporter:9100']
```
*(Lưu ý: Dùng `node_exporter:9100` khi Prometheus và Node Exporter chung Docker network; nếu tách riêng trên Host thì dùng `host.docker.internal:9100` hoặc IP nội bộ).*

---

## 4. Trả lời câu hỏi bẫy: Port mặc định & Rủi ro khi Public ra Internet

* **Port mặc định của Node Exporter:** **`9100`** (`http://<IP>:9100/metrics`).
* **Việc Public Port `9100` ra Internet mà không cài mật khẩu có rủi ro không?**
  - **RẤT NGUY HIỂM.** Node Exporter mặc định **không có cơ chế xác thực (No Authentication)**. Nếu mở port `9100` ra ngoài Internet (`0.0.0.0:9100`), bất kỳ ai cũng có thể truy cập đọc toàn bộ thông số nội bộ máy chủ (phiên bản Linux kernel, cấu hình CPU/RAM, tên các tiến trình, các phân vùng đĩa, lưu lượng mạng...), giúp kẻ tấn công thực hiện trinh sát (reconnaissance) để tìm điểm yếu khai thác hoặc làm rò rỉ thông tin hạ tầng.
* **Cách phòng tránh:** Không mở port `9100` trên Firewall/UFW, chỉ giao tiếp qua mạng nội bộ Docker (`expose: ["9100"]`), hoặc bind `127.0.0.1:9100:9100` (hoặc đặt sau Nginx Reverse Proxy có Basic Auth + HTTPS).
